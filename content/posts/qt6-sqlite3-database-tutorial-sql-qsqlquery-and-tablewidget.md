---
title: "Qt 6 + SQLite 3 数据库实战教程：从 SQL 语法、QSqlQuery 到 QTableWidget 界面闭环"
description: "一份从零上手的 Qt 6 数据库开发教程：厘清内存结构、嵌入式 SQLite 与服务端 PostgreSQL 的选型定位，梳理 SQLite 3 命令行实操与核心 SQL 约束、模糊查询及静默陷阱，并分步在 CMake 工程中通过 QSqlDatabase、QSqlQuery、参数绑定与 QTableWidget 搭建实时刷新的学生信息管理程序。"
date: 2026-12-24
tag: "Qt"
tags:
  - "Qt"
  - "C++"
  - "SQLite"
  - "SQL"
  - "CMake"
---

写完链表、顺序表和文件读写之后，桌面程序很快会遇到一个绕不开的问题：业务数据既需要持久落盘、断电不丢，又需要按姓名模糊搜索、按成绩区间筛选和排序。如果自己用 C++ 手搓二进制文件格式和索引逻辑，代码量会迅速膨胀；接入嵌入式数据库 SQLite 3 只需几条 SQL 就能解决，但真正从零写进 Qt 6 界面工程时，新手几乎会在四个位置接连踩坑：

- 在 SQLite 里按 C++ 习惯用双引号写字符串，或者在 `UPDATE ... SET` 里用 `AND` 连接多个字段，结果语句既不报错、界面也不崩溃，只是名字那一列莫名其妙被改成了 `"0"`。
- 写带价格区间和关键字的查询时，把 `AND` 和 `OR` 混在一起，或者把包含匹配写成单边 `%`，筛选结果和预期完全对不上。
- 在 Qt 6 里先构造 `QSqlQuery` 再调 `m_database.open()`，或者用 `QString::arg()` 拼 SQL、用 `lineEdit == nullptr` 判空输入，程序表面能编过，一到真实输入就静默失效。
- 把查到的数据塞进 `QTableWidget` 时随手调了 `clear()`，结果表头一起消失；每次增删改之后还得手动点一次查询，界面和数据库总是不同步。

这四个问题看似分散在 SQL 语法、Qt 类生命周期、参数传递和表格控件四个层面，其实共享同一条工程主线：**数据库开发横跨了“SQL 语义层 → Qt 驱动连接层 → 安全参数绑定层 → UI 状态刷新层”四道关口**，只要在任何一层混淆了规则，错误往往不会在编译期暴露，而是以静默异常的形式浮现在运行结果里。

本教程按照从底层概念到完整桌面程序的顺序，分六个步骤带你走通整条链路：

1. **明确数据库定位与选型，搭好 SQLite 3 终端环境**：对比内存结构、本地嵌入式 SQLite 与服务端 PostgreSQL 的边界，完成命令行安装、版本确认与表格化输出配置。
2. **在终端练透核心 SQL 语法与约束**：从建表（`IF NOT EXISTS`、`NOT NULL`、`UNIQUE`）到增删改查、`LIKE` 模糊匹配与 `ORDER BY` 排序，亲手验证每一类语句的行为。
3. **拆解四类高频 SQL 静默陷阱**：逐条剖析单双引号规则、`AND`/`OR` 优先级、`LIKE '%kw%'` 写法，以及 `UPDATE SET` 误用 `AND` 把字符串写成 `"0"` 的求值机制。
4. **用 CMake 接入 `Qt6::Sql` 并走通连接五步法**：配置 `CMakeLists.txt`，理清驱动名（`QSQLITE`）、连接名、`open()` 与 `QSqlQuery` 的构造顺序，以及 `QVariant` 取值与 `lastError()` 排错。
5. **用 `prepare()` 与 `bindValue()` 写出安全的增删改逻辑**：对比字符串拼接与参数绑定的差异，防止单引号破坏语法和 SQL 注入，同时修正输入框判空方式。
6. **接入 `QTableWidget` 并封装 `refreshTable()` 闭环**：区分 `setRowCount(0)` 与 `clear()`，把查询渲染和表单清空抽离为私有成员函数，实现启动加载与增删改实时同步。

## 一、为什么用 SQLite，以及怎么搭好本地练习环境

理解数据库之前，可以先拿它和最熟悉的内存数据结构做一次对照。链表和顺序表把数据存放在内存中，增删改查都要程序员手写指针和遍历逻辑；一旦程序崩溃或电脑断电，内存里的记录就会全部丢失。

数据库把数据以磁盘文件的形式持久化到硬盘中，容量远大于内存且掉电不丢。更重要的是，所有主流关系型数据库都支持统一的 **SQL（结构化查询语言）**，增删改查与排序筛选只需要声明“要什么结果”，底层检索和落盘细节全部交给数据库引擎完成。

不过，实际工程里的数据库并非只有一种形态。对于桌面客户端、移动端或嵌入式 Linux 来说，**SQLite** 是最轻便的本地存储引擎，整个库就是一个 `.db` 文件，无需启动独立后台服务。如果业务升级到多机并发读写、服务端后端或 AI 向量检索，则需要独立的客户端-服务器架构数据库，例如 **PostgreSQL** 或 **MySQL**。

```sketch title="内存结构、嵌入式 SQLite 与服务端数据库的架构边界对比" note="SQLite 直接以库形式嵌入应用进程并读写单个 .db 文件；PostgreSQL/MySQL 运行独立服务进程，通过网络协议响应多客户端并发。"
<svg viewBox="0 0 704 206">
  <rect class="panel" x="0" y="0" width="222" height="206" rx="12"/>
  <text class="caps" x="18" y="26">IN-MEMORY (RAM)</text>
  <g class="node plain"><rect x="18" y="46" width="186" height="36" rx="4"/><text class="mid" x="111" y="64">链表 / 顺序表 / vector</text></g>
  <path class="edge" d="M111 82 V106" marker-end="url(#arrow)"/>
  <g class="node clay"><rect x="18" y="110" width="186" height="44" rx="4"/><text class="mid" x="111" y="127">进程内存空间</text><text class="small mid" x="111" y="143">掉电易失 · 手写查询逻辑</text></g>
  <text class="small mute mid" x="111" y="182">适合运行期临时状态</text>

  <rect class="panel" x="241" y="0" width="222" height="206" rx="12"/>
  <text class="caps" x="259" y="26">EMBEDDED (SQLITE 3)</text>
  <g class="node blue"><rect x="259" y="46" width="186" height="36" rx="4"/><text class="mid" x="352" y="64">Qt 进程 + QSQLITE</text></g>
  <path class="edge" d="M352 82 V106" marker-end="url(#arrow)"/>
  <g class="node teal"><rect x="259" y="110" width="186" height="44" rx="4"/><text class="mid" x="352" y="127">本地单文件 practice.db</text><text class="small mid" x="352" y="143">零配置 · 掉电持久 · 标准 SQL</text></g>
  <text class="small mute mid" x="352" y="182">桌面端 / 嵌入式首选</text>

  <rect class="panel" x="482" y="0" width="222" height="206" rx="12"/>
  <text class="caps" x="500" y="26">CLIENT-SERVER</text>
  <g class="node orange"><rect x="500" y="46" width="186" height="36" rx="4"/><text class="mid" x="593" y="64">多客户端 (TCP / Socket)</text></g>
  <path class="edge" d="M593 82 V106" marker-end="url(#arrow)"/>
  <g class="node violet"><rect x="500" y="110" width="186" height="44" rx="4"/><text class="mid" x="593" y="127">PostgreSQL / MySQL</text><text class="small mid" x="593" y="143">独立服务 · 高并发 · 事务隔离</text></g>
  <text class="small mute mid" x="593" y="182">服务端主力与多端共享</text>
</svg>
<svg viewBox="0 0 340 376">
  <rect class="panel" x="0" y="0" width="340" height="114" rx="12"/>
  <text class="caps" x="16" y="24">IN-MEMORY (RAM)</text>
  <g class="node plain"><rect x="16" y="36" width="144" height="42" rx="4"/><text class="mid" x="88" y="57">链表 / vector</text></g>
  <path class="edge" d="M160 57 H178" marker-end="url(#arrow)"/>
  <g class="node clay"><rect x="182" y="36" width="142" height="42" rx="4"/><text class="mid" x="253" y="52">进程内存</text><text class="small mid" x="253" y="68">掉电易失</text></g>
  <text class="small mute" x="16" y="98">需手写增删改查，仅适合临时数据</text>

  <rect class="panel" x="0" y="130" width="340" height="114" rx="12"/>
  <text class="caps" x="16" y="154">EMBEDDED (SQLITE 3)</text>
  <g class="node blue"><rect x="16" y="166" width="144" height="42" rx="4"/><text class="mid" x="88" y="187">Qt + QSQLITE</text></g>
  <path class="edge" d="M160 187 H178" marker-end="url(#arrow)"/>
  <g class="node teal"><rect x="182" y="166" width="142" height="42" rx="4"/><text class="mid" x="253" y="182">单文件 .db</text><text class="small mid" x="253" y="198">零配置持久</text></g>
  <text class="small mute" x="16" y="228">桌面软件、移动端与嵌入式开发首选</text>

  <rect class="panel" x="0" y="260" width="340" height="116" rx="12"/>
  <text class="caps" x="16" y="284">CLIENT-SERVER</text>
  <g class="node orange"><rect x="16" y="296" width="144" height="42" rx="4"/><text class="mid" x="88" y="317">多客户端网络</text></g>
  <path class="edge" d="M160 317 H178" marker-end="url(#arrow)"/>
  <g class="node violet"><rect x="182" y="296" width="142" height="42" rx="4"/><text class="mid" x="253" y="312">PG / MySQL</text><text class="small mid" x="253" y="328">独立数据库服务</text></g>
  <text class="small mute" x="16" y="358">适合高并发写入与多端共享数据</text>
</svg>
```

从学习路线看，SQLite、PostgreSQL 和 MySQL 在标准 SQL 语法、表约束与事务模型上高度相通。最省力的顺序是先用 SQLite 零部署把 SQL 语法和 Qt 接口练熟，再在需要服务端能力时平滑切换到 PostgreSQL（原生支持 `JSONB` 与 `pgvector` 等扩展，对 SQL 标准也最严谨）：

```data title="常见数据库选型与 Qt 驱动速查" note="Redis 属于内存键值缓存而非关系型数据库，通常与 PostgreSQL 或 MySQL 搭配使用。"
数据库 | 部署形态 | Qt 驱动名 | 核心定位与适用场景
SQLite 3 | 嵌入式单文件 | QSQLITE | 零运维，桌面客户端、移动端、IoT 与嵌入式设备首选
PostgreSQL | 独立服务端 | QPSQL | 开源全能主力，标准 SQL 严谨，支持 JSONB 与向量检索
MySQL | 独立服务端 | QMYSQL | 传统 Web 后端存量庞大，InnoDB 事务与索引生态成熟
Redis | 内存缓存服务 | 无（走网络客户端） | 高速热点缓存、会话状态与轻量消息队列
```

在把 SQL 写进 C++ 代码之前，最稳妥的做法是先在终端里用 `sqlite3` 命令行把语法敲熟。在 Ubuntu 上有三种获取或启动方式：

1. **包管理器快速安装（桌面开发推荐）**：直接获得带方向键历史编辑能力的原生命令行工具。
   ```bash
   sudo apt update && sudo apt install -y sqlite3
   sqlite3 --version
   ```
2. **源码编译移植（嵌入式或自定义版本场景）**：先装 `libreadline-dev` 保证交互终端支持方向键，再解压官网的 `sqlite-autoconf-*.tar.gz` 源码包编译。
   ```bash
   sudo apt install -y libreadline-dev
   tar -zxf sqlite-autoconf-3420000.tar.gz
   cd sqlite-autoconf-3420000
   ./configure && make
   sudo cp sqlite3 /usr/local/bin/
   ```
3. **借用 Python 3.12+ 零安装体验**：如果机器上暂时没装 `sqlite3` 命令，Python 自带交互终端可直接跑标准 SQL（但不含 `.mode box` 等原生扩展命令）。
   ```bash
   python3 -m sqlite3 practice.db
   ```

使用原生 `sqlite3` 打开或新建一个数据库文件后，建议先敲两条格式化内置命令，让后续所有查询都以带表头的表格框输出：

```bash
sqlite3 practice.db
```

```sql
.headers on
.mode box
SELECT sqlite_version();
```

下面把终端练习最常用的内置命令与数据类型集中整理，方便随时查阅：

```data title="SQLite 3 常用内置命令与字段类型" note="以点号开头的内置命令末尾不加分号；普通 SQL 语句末尾必须加分号才会执行。"
分类 | 关键字 / 命令 | 作用说明
内置命令 | .help / .version | 查看全部内置命令帮助，或查看 SQLite 引擎版本号
内置命令 | .tables / .schema 表名 | 列出当前库全部表名，或查看指定表的完整建表语句
内置命令 | .headers on / .mode box | 显示字段表头并以框线表格对齐打印查询结果
内置命令 | .dump / .quit | 导出整库建表与数据 SQL，或退出交互终端
数据类型 | INT / INTEGER | 整数类型（常见写法还兼容 TINYINT、SMALLINT）
数据类型 | REAL / FLOAT | 浮点数类型，适合成绩、价格、坐标等小数
数据类型 | TEXT | 变长字符串文本类型，UTF-8 编码
```

如果按下回车后提示符变成 `...>`，说明上一条 SQL 忘了写分号 `;`，或者字符串单引号没有闭合，补齐再回车即可。

## 二、在终端练透核心 SQL 增删改查

搭好终端环境后，接下来用一张表把建表约束、插入、查询、修改和删除五类核心 SQL 全部跑通。SQL 语句对关键字大小写不敏感，但工程上习惯把关键字写成大写（如 `SELECT`、`WHERE`），字段名和表名用小写，读起来更清晰。

### 1. 建表与三类常用约束

同一个 `.db` 文件里不允许出现重名表。为了防止程序每次启动重复建表报错，应当始终带上 `IF NOT EXISTS`。

默认情况下，SQLite 允许向任意列插入 `NULL` 空值，也允许同一列出现重复数据。实际建表时，可以按业务规则加上 `NOT NULL`（非空）与 `UNIQUE`（唯一）约束：

```sql
-- 示例 1：带非空与唯一约束的图书表
CREATE TABLE IF NOT EXISTS books (
    isbn   TEXT NOT NULL UNIQUE,
    name   TEXT NOT NULL,
    author TEXT,
    price  REAL
);

-- 示例 2：后文 Qt 界面直接使用的学生表
CREATE TABLE IF NOT EXISTS stu (
    name  TEXT NOT NULL,
    age   INT,
    score REAL
);
```

建完表后，可以故意往 `books` 里插两条违规数据测试约束是否生效：一条把 `isbn` 设为 `NULL`，另一条连续插两次相同的 `isbn`。看到引擎明确拒绝写入，就能直观理解数据库约束带来的保护作用。

### 2. 插入数据（`INSERT INTO`）

按表字段顺序插入完整一行时，使用 `INSERT INTO 表名 VALUES (...);`。字符串必须使用**单引号**包裹，数字直接书写：

```sql
INSERT INTO books VALUES ('978-1', 'Qt6实战', '张三', 59.5);
INSERT INTO books VALUES ('978-2', '深入理解Qt', '李四', 88.0);
INSERT INTO books VALUES ('978-3', 'C++入门', '王五', 25.0);
INSERT INTO books VALUES ('978-4', 'Qt网络编程', '赵六', 120.0);
```

如果只需要给其中几个字段赋值，或者希望代码不受后续加列影响，建议在表名后显式列出字段名：

```sql
INSERT INTO stu (name, age, score) VALUES ('LongGuan', 21, 98.0);
```

### 3. 查询、模糊匹配与排序（`SELECT`）

查询是业务里变化最多的操作，可以在 `SELECT ... FROM 表名` 后面按顺序组合 `WHERE` 条件与 `ORDER BY` 排序：

- **查全部列或指定列**：`SELECT * FROM books;` 返回所有列，`SELECT name, price FROM books;` 只取需要的列。
- **范围与逻辑组合**：用 `AND`、`OR` 组合条件，例如 `WHERE price >= 30 AND price <= 100`。
- **模糊匹配（`LIKE`）**：`%` 通配任意长度（含 0 个）字符。`'Qt%'` 匹配以 `Qt` 开头，`'%Qt'` 匹配以 `Qt` 结尾，`'%Qt%'` 匹配任意位置包含 `Qt`。
- **排序（`ORDER BY`）**：`ASC` 为升序（默认），`DESC` 为降序。

把这几项组合起来，查询价格在 30 到 100 之间、书名包含 `Qt` 的图书并按价格从高到低排列，只需要一条语句：

```sql
SELECT * FROM books
WHERE price >= 30 AND price <= 100 AND name LIKE '%Qt%'
ORDER BY price DESC;
```

### 4. 修改与删除（`UPDATE` / `DELETE` / `DROP`）

修改单列或多列数据时，使用 `UPDATE 表名 SET 列1 = 值1, 列2 = 值2 WHERE 条件;`；删除行记录使用 `DELETE FROM 表名 WHERE 条件;`；彻底删除整张表结构与数据才用 `DROP TABLE 表名;`：

```sql
-- 修改指定图书的价格和作者（多字段用逗号分隔）
UPDATE books SET price = 49.9, author = '张三丰' WHERE isbn = '978-1';

-- 按条件删除记录（切忌漏写 WHERE，否则会清空整张表）
DELETE FROM books WHERE author = '王五' AND price < 50;
```

还要留意执行顺序对结果的影响：如果先把 `'978-1'` 的价格从 `59.5` 改为 `49.9`，再执行 `DELETE FROM books WHERE price < 50;`，这条记录会被删掉；反之先删后改，则会保留下来。

## 三、四类高频 SQL 静默陷阱拆解

在终端里跑通基础语法后，把这些语句搬进 C++ 字符串时，有四个极易混淆的细节值得单独拎出来看清原理。其中两个不会触发任何语法报错，却会悄悄污染数据。

### 陷阱一：`UPDATE ... SET` 里误用 `AND`，把字段静默写成 `"0"`

更新多个字段时，很容易顺手照着 `WHERE` 子句的习惯，用 `AND` 把赋值串起来：

```sql
-- 错误写法：SET 子句中误用 AND 连接多个字段
UPDATE stu SET name = 'LongGuan' AND age = 22 AND score = 95 WHERE name = 'Tom';
```

SQLite 遇到这条语句**不会报语法错误**。它把整个 `SET` 当成只修改 `name` 一列，并把等号右边一整段当成布尔逻辑与表达式来求值：

```sql
SET name = ( ('LongGuan') AND (age = 22) AND (score = 95) )
```

在 SQLite 的布尔求值规则里，纯文本 `'LongGuan'` 转为数值时是 `0`（假），`0 AND ...` 的结果恒为 `0`。于是 SQLite 把 `name` 改成了 `"0"`，而 `age` 和 `score` 完全没有被更新。

```sketch title="UPDATE SET 逗号分隔与误用 AND 的底层解析对比" note="正确写法中逗号分隔三个独立赋值；错误写法中 AND 把整段右侧合并为布尔表达式并赋给 name。"
<svg viewBox="0 0 704 244">
  <rect class="panel" x="0" y="0" width="704" height="106" rx="12"/>
  <text class="caps" x="20" y="24">CORRECT: SET USE COMMA (,)</text>
  <g class="node blue"><rect x="20" y="42" width="128" height="38" rx="4"/><text class="mono mid" x="84" y="61">UPDATE stu SET</text></g>
  <path class="edge" d="M148 61 H172" marker-end="url(#arrow)"/>
  <g class="node teal"><rect x="176" y="42" width="154" height="38" rx="4"/><text class="mono mid" x="253" y="61">name = 'LongGuan'</text></g>
  <text class="b mid" x="342" y="61">,</text>
  <g class="node teal"><rect x="354" y="42" width="104" height="38" rx="4"/><text class="mono mid" x="406" y="61">age = 22</text></g>
  <text class="b mid" x="470" y="61">,</text>
  <g class="node teal"><rect x="482" y="42" width="112" height="38" rx="4"/><text class="mono mid" x="538" y="61">score = 95</text></g>
  <text class="small mute" x="20" y="96">结果：name、age、score 三列分别写入各自的新值</text>

  <rect class="panel" x="0" y="122" width="704" height="122" rx="12"/>
  <text class="caps" x="20" y="146">BUG: SET MISUSE AND (SILENT BOOLEAN EVAL)</text>
  <g class="node plain"><rect x="20" y="164" width="96" height="44" rx="4"/><text class="mono mid" x="68" y="186">SET name =</text></g>
  <path class="edge hot" d="M116 186 H140" marker-end="url(#arrow)"/>
  <g class="node clay"><rect x="144" y="164" width="336" height="44" rx="4"/><text class="mono mid" x="312" y="179">('LongGuan') AND</text><text class="mono mid" x="312" y="195">(age = 22) AND (score = 95)</text></g>
  <path class="edge hot" d="M480 186 H504" marker-end="url(#arrow)"/>
  <g class="node clay"><rect x="508" y="164" width="176" height="44" rx="4"/><text class="mid" x="596" y="179">name 变成 "0"</text><text class="small mid" x="596" y="196">age / score 未改</text></g>
  <text class="small accent" x="20" y="228">铁律：SET 后多个赋值用逗号「,」，WHERE 后多个条件才用 AND / OR</text>
</svg>
<svg viewBox="0 0 340 312">
  <rect class="panel" x="0" y="0" width="340" height="136" rx="12"/>
  <text class="caps" x="16" y="24">CORRECT: USE COMMA</text>
  <g class="node teal"><rect x="16" y="38" width="308" height="34" rx="4"/><text class="mono mid" x="170" y="55">SET name='LongGuan', age=22, score=95</text></g>
  <path class="edge" d="M170 72 V86" marker-end="url(#arrow)"/>
  <g class="node plain"><rect x="16" y="90" width="308" height="32" rx="4"/><text class="mid" x="170" y="106">三列各自正确更新</text></g>

  <rect class="panel" x="0" y="150" width="340" height="162" rx="12"/>
  <text class="caps" x="16" y="174">BUG: MISUSE AND</text>
  <g class="node clay"><rect x="16" y="188" width="308" height="44" rx="4"/><text class="mono mid" x="170" y="204">SET name = ('LongGuan'</text><text class="mono mid" x="170" y="220">AND age=22 AND score=95)</text></g>
  <path class="edge hot" d="M170 232 V246" marker-end="url(#arrow)"/>
  <g class="node clay"><rect x="16" y="250" width="308" height="44" rx="4"/><text class="mid" x="170" y="266">求值为布尔假 0 -&gt; name 变 "0"</text><text class="small mid" x="170" y="282">age 与 score 完全未被修改</text></g>
</svg>
```

### 陷阱二：用双引号表示字符串，以及在小数里误敲逗号

C++ 字符串字面量用双引号，于是不少人顺手在 `exec(...)` 里写 `\"LongGuan\"`。在 SQL 标准和新版 SQLite 中，**单引号 `'...'` 才是字符串值，双引号 `"..."` 用于引用表名或列名**。写成双引号要么直接报 `no such column: LongGuan`，要么在碰巧撞到列名时变成把列值抄给自己。

在 C++ 双引号字符串里直接写单引号 `'LongGuan'` 根本不需要反斜杠转义，既简洁又符合规范。此外，数字的小数点是英文句点 `.`（`91.5`），如果手误敲成逗号（`91,5`），SQL 会把它拆成两列值，报列数不匹配错误。

### 陷阱三：`AND` 优先级高于 `OR`，以及不完整的模糊条件

想查找“价格在 30 到 100 且书名包含 `Qt`”的记录，容易写出下面这条语句：

```sql
-- 错误写法：一处漏字段，一处缺括号，一处缺中间匹配
SELECT * FROM books
WHERE price >= 30 AND price <= 100 AND name LIKE 'Qt%' OR '%Qt';
```

这里同时埋了三个雷：

1. **只查开头和结尾会漏掉中间**：比如 `'学Qt编程'` 既不匹配 `'Qt%'` 也不匹配 `'%Qt'`，包含匹配直接写成 `name LIKE '%Qt%'` 即可。
2. **`OR` 右侧不能省略字段和运算符**：不能写 `OR '%Qt'`，必须写完整条件 `OR name LIKE '%Qt'`。
3. **`AND` 的优先级高于 `OR`**：不加括号时，上面会被解析为 `(price >= 30 AND price <= 100 AND name LIKE 'Qt%') OR (...)`，导致价格过滤条件被彻底绕过。

```sketch title="AND 高于 OR 优先级导致的过滤失效与正确写法对比" note="混用 AND 与 OR 时必须给 OR 子句显式加括号；包含子串优先直接写单个 LIKE '%Qt%'。"
<svg viewBox="0 0 704 196">
  <rect class="panel" x="0" y="0" width="342" height="196" rx="12"/>
  <text class="caps" x="18" y="26">BUG: WITHOUT PARENTHESES</text>
  <g class="node plain"><rect x="18" y="46" width="306" height="36" rx="4"/><text class="mono mid" x="171" y="64">(price 30..100 AND name LIKE 'Qt%')</text></g>
  <text class="b accent mid" x="171" y="100">OR</text>
  <g class="node clay"><rect x="18" y="114" width="306" height="36" rx="4"/><text class="mono mid" x="171" y="132">右侧条件直接放行，绕过价格限制</text></g>
  <text class="small accent mid" x="171" y="176">价格 120 元甚至不合条件的记录也会漏进来</text>

  <rect class="panel" x="362" y="0" width="342" height="196" rx="12"/>
  <text class="caps" x="380" y="26">CORRECT: SINGLE CONTAINS PATTERN</text>
  <g class="node blue"><rect x="380" y="46" width="306" height="36" rx="4"/><text class="mono mid" x="533" y="64">price &gt;= 30 AND price &lt;= 100</text></g>
  <text class="b mid" x="533" y="100">AND</text>
  <g class="node teal"><rect x="380" y="114" width="306" height="36" rx="4"/><text class="mono mid" x="533" y="132">name LIKE '%Qt%'</text></g>
  <text class="small mute mid" x="533" y="176">同时满足价格区间与任意位置包含 Qt</text>
</svg>
<svg viewBox="0 0 340 314">
  <rect class="panel" x="0" y="0" width="340" height="150" rx="12"/>
  <text class="caps" x="16" y="24">BUG: AND BINDS TIGHTER THAN OR</text>
  <g class="node plain"><rect x="16" y="38" width="308" height="34" rx="4"/><text class="mono mid" x="170" y="55">(price 30..100 AND name LIKE 'Qt%')</text></g>
  <text class="b accent mid" x="170" y="88">OR</text>
  <g class="node clay"><rect x="16" y="100" width="308" height="34" rx="4"/><text class="mid" x="170" y="117">右侧条件独立成立，价格过滤失效</text></g>

  <rect class="panel" x="0" y="164" width="340" height="150" rx="12"/>
  <text class="caps" x="16" y="188">CORRECT: USE '%Qt%'</text>
  <g class="node blue"><rect x="16" y="202" width="308" height="34" rx="4"/><text class="mono mid" x="170" y="219">price &gt;= 30 AND price &lt;= 100</text></g>
  <text class="b mid" x="170" y="252">AND</text>
  <g class="node teal"><rect x="16" y="264" width="308" height="34" rx="4"/><text class="mono mid" x="170" y="281">name LIKE '%Qt%'</text></g>
</svg>
```

### 陷阱四：关键字手误（`INFO` / `FORM` / `UPDATA` / `no full`）

把 SQL 写进 C++ 双引号字符串后，编译器只检查 C++ 语法，不会检查 SQL 拼写。`INSERT INFO`（应为 `INTO`）、`DELETE FORM`（应为 `FROM`）、`UPDATA`（应为 `UPDATE`）、`no full`（应为 `NOT NULL`）这类笔误在编码时非常常见。解决办法很直接：在 Qt 里每次调用 `exec()` 失败时，都把 `query.lastError().text()` 打印出来，让 SQLite 引擎第一时间指出错在哪个词。

## 四、Qt 6 接入 `Qt6::Sql` 与标准连接五步法

SQL 语法过关后，就可以进入 Qt 6 工程了。Qt 6 对所有主流数据库做了一层统一抽象：**业务代码一律面对 `QSqlDatabase` 和 `QSqlQuery`，不同厂商的数据库只靠切换驱动名字符串来区分**。

```data title="Qt 6 常用数据库驱动名速查" note="Qt 6 官方发行包默认内置 QSQLITE 驱动（libqsqlite.so），无需额外编译即可直接运行。"
驱动名 | 对应数据库软件 | 典型用途
QSQLITE | SQLite 3 及以上 | 桌面客户端、嵌入式与离线单文件存储
QPSQL | PostgreSQL | 现代服务端与多用户网络应用
QMYSQL | MySQL / MariaDB | 传统服务端项目接入
QODBC | ODBC（含 SQL Server） | Windows 企业数据库通用桥接
QOCI | Oracle | 大型企业级 Oracle 接入
QDB2 | IBM DB2 | IBM 数据库系统接入
```

### 1. 配置 `CMakeLists.txt`

在 Qt 6 的 CMake 工程中，引入 `Sql` 模块只需在 `find_package` 的 `COMPONENTS` 中追加 `Sql`（不带 `Qt6` 前缀），并在 `target_link_libraries` 中链接 `Qt6::Sql`：

```cmake
cmake_minimum_required(VERSION 3.19)
project(Data-Operate LANGUAGES CXX)

find_package(Qt6 6.5 REQUIRED COMPONENTS Core Widgets Sql)

qt_standard_project_setup()

qt_add_executable(Data-Operate
    WIN32 MACOSX_BUNDLE
    main.cpp
    mainwindow.cpp
    mainwindow.h
    mainwindow.ui
)

target_link_libraries(Data-Operate
    PRIVATE
        Qt::Core
        Qt::Widgets
        Qt6::Sql
)
```

### 2. 走通 Qt 数据库操作五步法

在头文件中声明成员变量 `QSqlDatabase m_database;`（引入 `<QSqlDatabase>`），然后在 `MainWindow` 构造函数和析构函数中严格按五步顺序管理数据库连接：

```sketch title="Qt 6 操作 SQLite 的五步生命周期与 QSqlQuery 构造时序" note="QSqlQuery 必须在 m_database.open() 返回 true 之后构造，否则可能绑定到未打开的连接句柄。"
<svg viewBox="0 0 704 202">
  <rect class="panel" x="0" y="0" width="704" height="202" rx="12"/>
  <text class="caps" x="20" y="26">QT 6 SQL LIFECYCLE (5 STEPS)</text>

  <g class="node blue"><rect x="20" y="50" width="122" height="50" rx="4"/><text class="mid" x="81" y="67">1. 加载驱动</text><text class="mono mid" x="81" y="85">addDatabase</text></g>
  <path class="edge" d="M142 75 H160" marker-end="url(#arrow)"/>
  <g class="node plain"><rect x="164" y="50" width="126" height="50" rx="4"/><text class="mid" x="227" y="67">2. 指定路径</text><text class="mono mid" x="227" y="85">setDatabaseName</text></g>
  <path class="edge" d="M290 75 H308" marker-end="url(#arrow)"/>
  <g class="node orange"><rect x="312" y="50" width="106" height="50" rx="4"/><text class="mid" x="365" y="67">3. 打开库</text><text class="mono mid" x="365" y="85">open()</text></g>
  <path class="edge" d="M418 75 H436" marker-end="url(#arrow)"/>
  <g class="node teal"><rect x="440" y="50" width="128" height="50" rx="4"/><text class="mid" x="504" y="67">4. 执行查询</text><text class="mono mid" x="504" y="85">QSqlQuery</text></g>
  <path class="edge" d="M568 75 H586" marker-end="url(#arrow)"/>
  <g class="node violet"><rect x="590" y="50" width="94" height="50" rx="4"/><text class="mid" x="637" y="67">5. 关闭</text><text class="mono mid" x="637" y="85">close()</text></g>

  <rect class="window" x="304" y="122" width="272" height="60" rx="8"/>
  <text class="small b mid" x="440" y="144">关键时序边界：先 open() 成功，再构造 QSqlQuery</text>
  <text class="small mute mid" x="440" y="166">查询结果用 next() 逐行推进，value() 返回 QVariant</text>
</svg>
<svg viewBox="0 0 340 354">
  <rect class="panel" x="0" y="0" width="340" height="354" rx="12"/>
  <text class="caps" x="16" y="24">QT 6 SQL 5-STEP LIFECYCLE</text>
  <g class="node blue"><rect x="16" y="40" width="308" height="38" rx="4"/><text class="mid" x="170" y="59">1. addDatabase("QSQLITE") 加载驱动</text></g>
  <path class="edge" d="M170 78 V94" marker-end="url(#arrow)"/>
  <g class="node plain"><rect x="16" y="98" width="308" height="38" rx="4"/><text class="mid" x="170" y="117">2. setDatabaseName(".../practice.db")</text></g>
  <path class="edge" d="M170 136 V152" marker-end="url(#arrow)"/>
  <g class="node orange"><rect x="16" y="156" width="308" height="38" rx="4"/><text class="mid" x="170" y="175">3. m_database.open() 打开数据库文件</text></g>
  <path class="edge" d="M170 194 V210" marker-end="url(#arrow)"/>
  <g class="node teal"><rect x="16" y="214" width="308" height="50" rx="4"/><text class="mid" x="170" y="232">4. 构造 QSqlQuery(m_database)</text><text class="small mid" x="170" y="248">exec() + next() + value() -&gt; QVariant</text></g>
  <path class="edge" d="M170 264 V280" marker-end="url(#arrow)"/>
  <g class="node violet"><rect x="16" y="284" width="308" height="38" rx="4"/><text class="mid" x="170" y="303">5. 析构时 m_database.close() 释放</text></g>
  <text class="small mute mid" x="170" y="340">多库并存时在 addDatabase 第二参数指定连接名</text>
</svg>
```

落地到初始化代码如下（注意 `QSqlQuery` 必须在 `open()` 成功之后再构造，且必须检查 `m_database.lastError()` 与 `query.lastError()`）：

```cpp
#include <QSqlDatabase>
#include <QSqlQuery>
#include <QSqlError>
#include <QDebug>

// 1. 注册驱动（如果同一程序要连多个不同 .db 文件，需传第二个参数 connectionName 区分）
m_database = QSqlDatabase::addDatabase("QSQLITE");

// 2. 设置数据库文件路径（若文件不存在，open 时会自动新建；但所在父目录必须已存在）
m_database.setDatabaseName("./practice.db");

// 3. 打开数据库
if (!m_database.open()) {
    qDebug() << "DB open failed:" << m_database.lastError().text();
    return;
}

// 4. 在 open() 成功后再构造 QSqlQuery 并建表
QSqlQuery query(m_database);
if (!query.exec("CREATE TABLE IF NOT EXISTS stu ("
                "name TEXT NOT NULL, "
                "age INT, "
                "score REAL);")) {
    qDebug() << "Create table failed:" << query.lastError().text();
    return;
}
```

程序退出时，在 `~MainWindow()` 中完成第 5 步释放连接：

```cpp
MainWindow::~MainWindow()
{
    if (m_database.isOpen()) {
        m_database.close();
    }
    delete ui;
}
```

### 3. 遍历查询结果与 `QVariant` 通用类型

`exec("SELECT ...")` 成功之后，查询游标停在**第一条记录之前**。每次调用 `query.next()` 会把游标向前推进一行：有数据返回 `true`，遍历结束返回 `false`。

读取当前行字段有两种方式：按从 `0` 开始的列索引 `query.value(0)`，或按字段名 `query.value("name")`。两者的返回值都是 Qt 的通用容器类型 **`QVariant`**，它可以把任意基础类型统一封装起来，再按需要通过 `toString()`、`toInt()`、`toDouble()` 取出目标类型：

```cpp
QSqlQuery query(m_database);
if (!query.exec("SELECT name, age, score FROM stu;")) {
    qDebug() << "Query failed:" << query.lastError().text();
    return;
}

while (query.next()) {
    QString name = query.value(0).toString();
    int age      = query.value(1).toInt();
    double score = query.value("score").toDouble();
    qDebug() << "Name:" << name << "Age:" << age << "Score:" << score;
}
```

## 五、告别字符串拼接：参数绑定与输入判空

能跑通 `exec()` 之后，马上就要处理来自界面的用户输入（如 `QLineEdit` 里的姓名、年龄和成绩）。很多初学者会直接用 `QString::arg()` 拼出一条 SQL 字符串：

```cpp
// 隐患写法：直接字符串拼接
QString cmd = QString("INSERT INTO stu VALUES ('%1', %2, %3);")
                  .arg(name).arg(age).arg(score);
query.exec(cmd);
```

只要遇到稍微真实一点的输入，这种拼接写法就会暴露两个问题：

1. **特殊字符直接破坏语法**：如果学生姓名是 `O'Neil`，拼出来的 SQL 变成 `VALUES ('O'Neil', ...)`，中间的单引号会提前闭合字符串，导致语法报错。
2. **存在 SQL 注入风险**：如果恶意输入把单引号和分号拼进条件里，就可能改写整条语句的语义。

工程里的标准做法是 **预编译 + 参数绑定（`prepare()` + `bindValue()`）**。先用命名占位符（如 `:name`）把 SQL 骨架交给数据库解析，再把 C++ 变量安全地绑定到占位符上。驱动层会自动区分“SQL 语法骨架”和“纯数据值”，彻底隔离引号冲突和注入风险：

```sketch title="QString::arg 字符串拼接与 prepare/bindValue 参数绑定的差异" note="当输入包含单引号（例如 O'Neil）时，字符串拼接会破坏 SQL 语法树；参数绑定将输入值与语法结构彻底隔离。"
<svg viewBox="0 0 704 218">
  <rect class="panel" x="0" y="0" width="704" height="100" rx="12"/>
  <text class="caps" x="20" y="24">UNSAFE: QSTRING::ARG STRING CONCATENATION</text>
  <g class="node plain"><rect x="20" y="40" width="136" height="42" rx="4"/><text class="mono mid" x="88" y="61">name = "O'Neil"</text></g>
  <path class="edge hot" d="M156 61 H180" marker-end="url(#arrow)"/>
  <g class="node clay"><rect x="184" y="40" width="316" height="42" rx="4"/><text class="mono mid" x="342" y="55">INSERT INTO stu VALUES</text><text class="mono mid" x="342" y="71">('O'Neil', 21, 91.5)</text></g>
  <path class="edge hot" d="M500 61 H524" marker-end="url(#arrow)"/>
  <g class="node clay"><rect x="528" y="40" width="156" height="42" rx="4"/><text class="mid" x="606" y="61">单引号截断 · 报错</text></g>

  <rect class="panel" x="0" y="116" width="704" height="102" rx="12"/>
  <text class="caps" x="20" y="140">SAFE: PREPARE + BINDVALUE</text>
  <g class="node blue"><rect x="20" y="156" width="268" height="42" rx="4"/><text class="mono mid" x="154" y="171">prepare("INSERT INTO stu</text><text class="mono mid" x="154" y="187">VALUES (:n, :a, :s)")</text></g>
  <path class="edge" d="M288 177 H312" marker-end="url(#arrow)"/>
  <g class="node violet"><rect x="316" y="156" width="194" height="42" rx="4"/><text class="mono mid" x="413" y="177">bindValue(":n", "O'Neil")</text></g>
  <path class="edge" d="M510 177 H534" marker-end="url(#arrow)"/>
  <g class="node teal"><rect x="538" y="156" width="146" height="42" rx="4"/><text class="mid" x="611" y="177">原样入库 · 无注入</text></g>
</svg>
<svg viewBox="0 0 340 286">
  <rect class="panel" x="0" y="0" width="340" height="128" rx="12"/>
  <text class="caps" x="16" y="24">UNSAFE: QSTRING::ARG</text>
  <g class="node clay"><rect x="16" y="38" width="308" height="34" rx="4"/><text class="mono mid" x="170" y="55">VALUES ('O'Neil', 21, 91.5)</text></g>
  <path class="edge hot" d="M170 72 V84" marker-end="url(#arrow)"/>
  <g class="node clay"><rect x="16" y="88" width="308" height="28" rx="4"/><text class="mid" x="170" y="102">单引号截断字符串，语法报错或被注入</text></g>

  <rect class="panel" x="0" y="142" width="340" height="144" rx="12"/>
  <text class="caps" x="16" y="166">SAFE: PREPARE + BINDVALUE</text>
  <g class="node blue"><rect x="16" y="180" width="308" height="34" rx="4"/><text class="mono mid" x="170" y="197">prepare("... VALUES (:n, :a, :s)")</text></g>
  <path class="edge" d="M170 214 V228" marker-end="url(#arrow)"/>
  <g class="node teal"><rect x="16" y="232" width="308" height="38" rx="4"/><text class="mid" x="170" y="251">bindValue 隔离纯数据，exec() 无参执行</text></g>
</svg>
```

另外，在槽函数开头校验输入框内容时，有一个非常隐蔽的指针误区：`if (ui->lineEdit_name_add == nullptr)` 判断的是控件对象有没有创建（在 `setupUi` 之后它永远不是 `nullptr`），根本拦不住空文本。判断用户有没有输入有效文字，必须调用 **`text().trimmed().isEmpty()`**（同时过滤掉纯空格输入），而且在更新槽里要核对的是“修改区”的输入框，不要误写成“添加区”的控件名。

把参数绑定和正确判空结合起来，插入、删除、更新三个槽函数的规范写法如下：

```cpp
// 1. 插入学生
connect(ui->btn_stu_insert, &QPushButton::clicked, this, [this]() {
    QString name  = ui->lineEdit_name_add->text().trimmed();
    QString ageTx = ui->lineEdit_age_add->text().trimmed();
    QString scTx  = ui->lineEdit_score_add->text().trimmed();
    if (name.isEmpty() || ageTx.isEmpty() || scTx.isEmpty()) {
        qDebug() << "Insert input is empty";
        return;
    }

    QSqlQuery query(m_database);
    query.prepare("INSERT INTO stu (name, age, score) VALUES (:name, :age, :score);");
    query.bindValue(":name", name);
    query.bindValue(":age", ageTx.toInt());
    query.bindValue(":score", scTx.toDouble());

    if (!query.exec()) { // 注意：prepare 之后 exec() 不再传 SQL 字符串
        qDebug() << "Insert failed:" << query.lastError().text();
        return;
    }
    refreshTable();
    clearText();
});

// 2. 按姓名删除学生
connect(ui->btn_stu_del, &QPushButton::clicked, this, [this]() {
    QString name = ui->lineEdit_name_del->text().trimmed();
    if (name.isEmpty()) {
        qDebug() << "Delete name is empty";
        return;
    }

    QSqlQuery query(m_database);
    query.prepare("DELETE FROM stu WHERE name = :name;");
    query.bindValue(":name", name);

    if (!query.exec()) {
        qDebug() << "Delete failed:" << query.lastError().text();
        return;
    }
    refreshTable();
    clearText();
});

// 3. 更新学生信息（注意校验的是 old/new 输入框，且 SET 用逗号分隔）
connect(ui->btn_stu_updata, &QPushButton::clicked, this, [this]() {
    QString oldName = ui->lineEdit_name_old->text().trimmed();
    QString newName = ui->lineEdit_name_new->text().trimmed();
    QString ageTx   = ui->lineEdit_age_new->text().trimmed();
    QString scTx    = ui->lineEdit_score_new->text().trimmed();
    if (oldName.isEmpty() || newName.isEmpty() || ageTx.isEmpty() || scTx.isEmpty()) {
        qDebug() << "Update input is empty";
        return;
    }

    QSqlQuery query(m_database);
    query.prepare("UPDATE stu SET name = :name, age = :age, score = :score WHERE name = :old_name;");
    query.bindValue(":name", newName);
    query.bindValue(":age", ageTx.toInt());
    query.bindValue(":score", scTx.toDouble());
    query.bindValue(":old_name", oldName);

    if (!query.exec()) {
        qDebug() << "Update failed:" << query.lastError().text();
        return;
    }
    refreshTable();
    clearText();
});
```

留意一个小细节：使用 `prepare()` 绑定参数之后，最后执行时调用的是无参的 **`query.exec()`**，不能再把 SQL 字符串传进去，否则会清空已绑定的参数。

## 六、接入 `QTableWidget` 与 `refreshTable()` 界面闭环

数据库层面的增删改查全部打通后，最后一步是把查出来的数据直观地展示在界面的表格控件（`QTableWidget`）中，并让表格随每一次操作自动刷新。

### 1. 初始化表头与只读拉伸样式

在 Qt Designer 中拖入一个 `QTableWidget`（`columnCount` 设为 `3`，`rowCount` 设为 `0`），然后在构造函数中设置列标题和显示体验：

```cpp
#include <QTableWidgetItem>
#include <QHeaderView>

ui->tableWidget->setHorizontalHeaderLabels({"姓名", "年龄", "成绩"});
ui->tableWidget->horizontalHeader()->setSectionResizeMode(QHeaderView::Stretch); // 3 列等宽铺满
ui->tableWidget->setEditTriggers(QAbstractItemView::NoEditTriggers);             // 禁止双击直接改单元格
```

### 2. 在头文件中声明 `refreshTable()` 与 `clearText()`

如果在插入、删除、更新和查询按钮里各复制一遍“查库 + 填表格”的代码，不仅冗长，改一个字段还得改四处。更干净的做法是在 `mainwindow.h` 的 `private:` 区声明两个辅助成员函数：

```cpp
private:
    void refreshTable();
    void clearText();

    Ui::MainWindow *ui;
    QSqlDatabase m_database;
```

Qt 6 的函数指针版 `connect` 可以直接连接普通 `private` 成员函数，无需额外声明 `private slots:`。因此查询按钮直接写成一行即可：

```cpp
connect(ui->btn_stu_inquiry, &QPushButton::clicked, this, &MainWindow::refreshTable);
```

### 3. `refreshTable()` 的核心细节：用 `setRowCount(0)` 而不是 `clear()`

实现 `refreshTable()` 时，每次重新查询前必须清掉上一次显示的旧行，否则点一次查询就会把同样的数据重复追加一遍。这里最容易踩的坑是误用 `ui->tableWidget->clear()`：`clear()` 会连同水平表头 `"姓名 / 年龄 / 成绩"` 一起清掉。

正确的做法是调用 **`ui->tableWidget->setRowCount(0);`**，它只销毁数据行、完整保留表头设置。随后在 `while (query.next())` 中逐行 `insertRow` 并填入 `new QTableWidgetItem(...)`：

```cpp
void MainWindow::refreshTable()
{
    QSqlQuery query(m_database);
    if (!query.exec("SELECT name, age, score FROM stu;")) {
        qDebug() << "Inquiry stu failed:" << query.lastError().text();
        return;
    }

    // 清空旧数据行，保留表头
    ui->tableWidget->setRowCount(0);

    while (query.next()) {
        int row = ui->tableWidget->rowCount();
        ui->tableWidget->insertRow(row);
        ui->tableWidget->setItem(row, 0, new QTableWidgetItem(query.value(0).toString()));
        ui->tableWidget->setItem(row, 1, new QTableWidgetItem(query.value(1).toString()));
        ui->tableWidget->setItem(row, 2, new QTableWidgetItem(query.value(2).toString()));
    }
}

void MainWindow::clearText()
{
    ui->lineEdit_name_add->clear();
    ui->lineEdit_age_add->clear();
    ui->lineEdit_score_add->clear();
    ui->lineEdit_name_del->clear();
    ui->lineEdit_name_old->clear();
    ui->lineEdit_name_new->clear();
    ui->lineEdit_age_new->clear();
    ui->lineEdit_score_new->clear();
}
```

把 `refreshTable()` 放进“程序启动建表成功后”和“增、删、改成功分支”里，整个桌面端就形成了完整的单向数据闭环：数据库是唯一真实数据源，任何写操作完成后立即重查并重绘表格。

```sketch title="以 refreshTable() 为核心的 Qt 6 数据库界面刷新闭环" note="所有写操作先落盘 SQLite，再统一调用 refreshTable() 从库中重读渲染表格，保证界面与磁盘数据始终一致。"
<svg viewBox="0 0 704 224">
  <rect class="panel" x="0" y="0" width="704" height="224" rx="12"/>
  <text class="caps" x="20" y="26">SINGLE SOURCE OF TRUTH UI LOOP</text>

  <g class="node blue"><rect x="20" y="48" width="132" height="34" rx="4"/><text class="mid" x="86" y="65">启动建表完成</text></g>
  <g class="node orange"><rect x="20" y="94" width="132" height="34" rx="4"/><text class="mid" x="86" y="111">增 / 删 / 改按钮</text></g>
  <g class="node plain"><rect x="20" y="140" width="132" height="34" rx="4"/><text class="mid" x="86" y="157">手动查询按钮</text></g>

  <path class="edge" d="M152 65 H188 V111 H206" marker-end="url(#arrow)"/>
  <path class="edge" d="M152 111 H206" marker-end="url(#arrow)"/>
  <path class="edge" d="M152 157 H378 V136" marker-end="url(#arrow)"/>

  <g class="node violet"><rect x="210" y="88" width="118" height="46" rx="4"/><text class="mid" x="269" y="106">SQLite .db</text><text class="small mid" x="269" y="122">落盘唯一数据源</text></g>
  <path class="edge" d="M328 111 H352" marker-end="url(#arrow)"/>

  <g class="node teal"><rect x="356" y="88" width="136" height="46" rx="4"/><text class="mono mid" x="424" y="106">refreshTable()</text><text class="small mid" x="424" y="122">SELECT 全量重读</text></g>
  <path class="edge" d="M492 111 H516" marker-end="url(#arrow)"/>

  <g class="node plain"><rect x="520" y="76" width="164" height="70" rx="4"/><text class="mid" x="602" y="96">QTableWidget</text><text class="small mid" x="602" y="114">setRowCount(0) 留表头</text><text class="small mid" x="602" y="132">insertRow + setItem</text></g>

  <text class="small mute" x="20" y="204">写操作成功后顺手调用 clearText() 清空表单输入，避免误触重复提交</text>
</svg>
<svg viewBox="0 0 340 330">
  <rect class="panel" x="0" y="0" width="340" height="330" rx="12"/>
  <text class="caps" x="16" y="24">REFRESH TABLE UI LOOP</text>
  <g class="node orange"><rect x="16" y="40" width="308" height="36" rx="4"/><text class="mid" x="170" y="58">启动 / 插入 / 删除 / 更新按钮</text></g>
  <path class="edge" d="M170 76 V92" marker-end="url(#arrow)"/>
  <g class="node violet"><rect x="16" y="96" width="308" height="40" rx="4"/><text class="mid" x="170" y="116">prepare + bindValue 写入 SQLite .db</text></g>
  <path class="edge" d="M170 136 V152" marker-end="url(#arrow)"/>
  <g class="node teal"><rect x="16" y="156" width="308" height="42" rx="4"/><text class="mono mid" x="170" y="172">refreshTable()</text><text class="small mid" x="170" y="188">setRowCount(0) 保留表头 + SELECT 重读</text></g>
  <path class="edge" d="M170 198 V214" marker-end="url(#arrow)"/>
  <g class="node plain"><rect x="16" y="218" width="308" height="44" rx="4"/><text class="mid" x="170" y="235">QTableWidget 逐行渲染最新记录</text><text class="small mid" x="170" y="251">insertRow + setItem(row, col, item)</text></g>
  <path class="edge dash" d="M170 262 V278" marker-end="url(#arrow)"/>
  <g class="node blue"><rect x="16" y="282" width="308" height="32" rx="4"/><text class="mono mid" x="170" y="298">clearText() 清空输入框</text></g>
</svg>
```

## 小结

回到开头那四个看似零散的故障点，它们其实恰好对应着 Qt 6 数据库程序里的四条基础守则：

1. **SQL 语法守则**：字符串一律用单引号，`UPDATE ... SET` 多字段赋值用逗号分隔，`WHERE` 混用 `AND`/`OR` 时显式加括号，包含匹配直接写 `LIKE '%kw%'`。
2. **连接时序守则**：遵循 `addDatabase` → `setDatabaseName` → `open()` → `QSqlQuery` → `close()` 的顺序，每次 `exec()` 失败必打 `lastError().text()`。
3. **参数安全守则**：面对界面输入一律采用 `prepare()` + `bindValue()` 替代字符串拼接，并使用 `text().trimmed().isEmpty()` 校验空输入。
4. **界面同步守则**：把查询和渲染收拢到 `refreshTable()`，用 `setRowCount(0)` 替代 `clear()` 保留表头，所有增删改成功后统一刷新视图。

把这套单表闭环跑稳之后，后续无论是给界面加上实时模糊搜索框、按成绩排序按钮、点击表格行自动回填输入框，还是把驱动名从 `QSQLITE` 切换成 `QPSQL` 对接远程 PostgreSQL 服务，都可以直接沿着同一套代码骨架平滑扩展。
