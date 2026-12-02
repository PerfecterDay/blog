# mysql 锁实战
{docsify-updated}

以 MySQL 8.0 + InnoDB 为例，通过两个 MySQL Session 并发执行
SQL，观察锁等待和阻塞现象。

## 一、MySQL 锁的粒度

  -----------------------------------------------------------------------------------------
  锁类型                  锁定范围                典型场景
  ----------------------- ----------------------- -----------------------------------------
  全局锁                  整个数据库实例          全库逻辑备份

  表级锁                  整张表                  `LOCK TABLES`

  意向锁                  表级锁标记              配合行锁与表锁

  行级锁                  索引记录或索引范围      `UPDATE`、`DELETE`、`SELECT FOR UPDATE`
  -----------------------------------------------------------------------------------------

InnoDB
的行锁本质上是加在索引记录上的，而不是直接加在数据行上的。因此，SQL
是否使用索引、使用什么索引，会直接影响锁的范围。

常见行锁类型：

-   **记录锁（Record Lock）**：锁住某条索引记录。
-   **间隙锁（Gap Lock）**：锁住索引记录之间的间隙，防止其他事务插入。
-   **临键锁（Next-Key Lock）**：记录锁 + 间隙锁。
-   **插入意向锁（Insert Intention
    Lock）**：插入数据时使用的特殊间隙锁。

## 二、准备测试环境

创建账户表：

``` sql
CREATE TABLE account (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL,
    balance DECIMAL(10, 2) NOT NULL,
    INDEX idx_user_id (user_id)
) ENGINE = InnoDB;

INSERT INTO account (user_id, balance) VALUES
(1001, 1000),
(1002, 2000),
(1003, 3000),
(1005, 5000),
(1008, 8000);
```

初始数据：

    id   user_id   balance
  ---- --------- ---------
     1      1001      1000
     2      1002      2000
     3      1003      3000
     4      1005      5000
     5      1008      8000

打开两个 MySQL 客户端窗口：

-   Session A：事务 A
-   Session B：事务 B

以下实验中，两个窗口分别执行 SQL，观察相互之间的影响。可以使用 `BEGIN`
开启事务。

## 三、行锁（Record Lock）

行锁是 InnoDB 最常见的锁。

### 示例 1：两个事务修改不同的行

**Session A：**

``` sql
BEGIN;

UPDATE account
SET balance = balance - 100
WHERE id = 1;
```

事务 A 修改 id=1 的记录，但暂时不提交。

**Session B：**

``` sql
BEGIN;

UPDATE account
SET balance = balance - 200
WHERE id = 2;
```

Session B 可以正常执行，不会等待。

原因：

-   A 锁住 id=1 对应的聚簇索引记录。
-   B 锁住 id=2 对应的聚簇索引记录。
-   两个事务锁定的记录不同，因此可以并发执行。

分别提交：

``` sql
-- Session A
COMMIT;

-- Session B
COMMIT;
```

### 示例 2：两个事务修改同一行

**Session A：**

``` sql
BEGIN;

UPDATE account
SET balance = balance - 100
WHERE id = 1;
```

此时 A 持有 id=1 的排他锁（X Lock）。

**Session B：**

``` sql
BEGIN;

UPDATE account
SET balance = balance - 200
WHERE id = 1;
```

Session B 会等待。因为 A 已经持有 id=1 的排他锁，而 B
也想获取同一条记录的排他锁。

执行顺序：

1.  A 更新 id=1，成功但尚未提交。
2.  B 更新 id=1，等待 A 释放锁。
3.  A 执行 `COMMIT`。
4.  A 释放锁，B 获得锁并继续执行。

这就是典型的行锁竞争。

**实际开发中的应用：账户转账**

``` sql
BEGIN;

UPDATE account
SET balance = balance - 100
WHERE id = 1;

UPDATE account
SET balance = balance + 100
WHERE id = 2;

COMMIT;
```

两个事务如果同时操作同一个账户，就可能发生行锁竞争。

## 四、表锁（Table Lock）

表锁以整张表为单位进行加锁。InnoDB 支持显式表锁。

### 示例 3：显式加表级读锁

**Session A：**

``` sql
LOCK TABLES account READ;
```

此时 A 对 account 表加了读锁。

**Session B：**

``` sql
UPDATE account
SET balance = 900
WHERE id = 1;
```

Session B 会被阻塞，因为 Session A 持有表级读锁，其他 Session
不能修改这张表。

但是其他 Session 可以读取：

``` sql
SELECT * FROM account;
```

**Session A：**

``` sql
UNLOCK TABLES;
```

释放锁之后，Session B 才能继续执行。

### 示例 4：显式加表级写锁

**Session A：**

``` sql
LOCK TABLES account WRITE;
```

此时 A 持有 account 表的写锁。

**Session B：**

``` sql
SELECT * FROM account;
```

也会被阻塞。

``` sql
UPDATE account
SET balance = 900
WHERE id = 1;
```

同样会被阻塞。

因为表级写锁具有排他性，其他 Session 不能读取或修改这张表。

### 表锁总结

  锁类型   当前 Session   其他 Session
  -------- -------------- ----------------
  READ     可以读         可以读，不能写
  WRITE    可以读写       不能读写

注意：这里讨论的是显式 `LOCK TABLES` 的行为，不要和 InnoDB
内部的意向锁混淆。

## 五、间隙锁（Gap Lock）

间隙锁不是锁住某条记录，而是锁住索引记录之间的一个范围，目的是**防止其他事务在这个范围内插入数据**。

默认情况下，MySQL 8.0 InnoDB 使用 `REPEATABLE READ`
隔离级别，范围查询可能使用间隙锁。

### 示例 5：通过范围查询产生间隙锁

`user_id` 索引数据为：

``` text
1001, 1002, 1003, 1005, 1008
```

Session A 执行：

``` sql
BEGIN;

SELECT *
FROM account
WHERE user_id = 1004
FOR UPDATE;
```

注意：1004 这条记录不存在。但是在默认 RR 隔离级别下，InnoDB 仍然可能对
`idx_user_id` 中 1003 和 1005 之间的间隙加锁。

可以把索引理解为：

``` text
1001 -- 1002 -- 1003 -- [间隙被锁定] -- 1005 -- 1008
                               (1003, 1005)
```

**Session B：**

``` sql
BEGIN;

INSERT INTO account (user_id, balance)
VALUES (1004, 4000);
```

Session B 会被阻塞。

原因是 1004 虽然不存在，但它属于 Session A 锁定的间隙。Session B 插入
1004 时需要获取插入意向锁，而插入意向锁与 A 持有的间隙锁发生冲突。

**Session A：**

``` sql
COMMIT;
```

提交后，Session B 才能继续插入。

### 间隙锁的特点

1.  不需要存在实际记录，也可以加锁。
2.  主要用于阻止其他事务向指定间隙插入数据。
3.  普通间隙锁之间通常不冲突，多个事务可以同时持有同一个间隙的 Gap
    Lock。
4.  不同隔离级别下行为不同。

特别注意：如果改成：

``` sql
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
```

在 READ COMMITTED
隔离级别下，普通搜索和索引扫描通常不使用间隙锁（外键检查、重复键检查等特殊场景除外）。

## 六、临键锁（Next-Key Lock）

临键锁是间隙锁和记录锁的组合：

``` text
Next-Key Lock = Record Lock + Gap Lock
```

它锁住的是某条索引记录之前的间隙，以及该索引记录本身。

### 示例 6：范围查询锁定多个索引区间

Session A：

``` sql
BEGIN;

SELECT *
FROM account
WHERE user_id >= 1002
  AND user_id <= 1005
FOR UPDATE;
```

假设使用 `idx_user_id` 索引，在默认 RR 隔离级别下，InnoDB
会根据扫描到的索引记录及边界情况加锁。

简化理解，可能涉及以下区间：

``` text
(1001, 1002]
(1002, 1003]
(1003, 1005]
```

其中：

-   `1002`、`1003`、`1005` 是记录锁涉及的记录。
-   记录之间的间隙也受到保护。

Session B 分别尝试：

``` sql
-- 插入 1004
INSERT INTO account (user_id, balance)
VALUES (1004, 4000);
```

会发生阻塞。

``` sql
-- 插入 1006
INSERT INTO account (user_id, balance)
VALUES (1006, 6000);
```

在这个例子中，1006 位于扫描范围之外的间隙，通常可以正常插入。

重要细节：InnoDB
的实际加锁范围取决于执行计划、索引结构、扫描终止位置和隔离级别。上面是帮助理解的简化模型，不应该把
SQL 的 `BETWEEN` 边界直接等同于实际锁的边界。

## 七、为什么没有索引会导致锁范围扩大？

这是实际开发中容易导致性能问题的地方。

### 示例 7：没有索引的 UPDATE

先创建一张没有 `user_id` 索引的表：

``` sql
CREATE TABLE account_no_index (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL,
    balance DECIMAL(10, 2) NOT NULL
) ENGINE = InnoDB;

INSERT INTO account_no_index (user_id, balance)
SELECT user_id, balance FROM account;
```

Session A：

``` sql
BEGIN;

UPDATE account_no_index
SET balance = 900
WHERE user_id = 1002;
```

由于 `user_id` 没有索引，MySQL 需要扫描聚簇索引，逐条判断是否满足条件。

在这个过程中，InnoDB
可能锁定大量扫描到的索引记录。即使最终只修改了一条记录，也不意味着只锁住这一条记录。

Session B：

``` sql
BEGIN;

UPDATE account_no_index
SET balance = 700
WHERE user_id = 1005;
```

即使两个事务修改的是不同的 user_id，也可能发生阻塞。

这并不是说没有索引就一定锁整张表，而是可能扫描并锁住大量记录；具体还与执行计划、隔离级别、锁释放策略有关。

**实际开发建议：**

``` sql
EXPLAIN
UPDATE account_no_index
SET balance = 900
WHERE user_id = 1002;
```

重点关注：

-   `type`：是否为 ALL。
-   `key`：是否使用索引。
-   `rows`：预计扫描多少行。

对于高并发更新场景，合理建立索引非常重要。

## 八、意向锁（Intention Lock）

意向锁是一种表级锁，但它不是为了直接阻止其他事务修改数据，而是为了协调表锁和行锁。

InnoDB 主要有两种意向锁：

-   **IS**：Intention Shared Lock，意向共享锁。
-   **IX**：Intention Exclusive Lock，意向排他锁。

例如：

Session A：

``` sql
BEGIN;

UPDATE account
SET balance = 900
WHERE id = 1;
```

A 对 id=1 加了行级 X 锁。同时，InnoDB 会在 account 表上加 IX 意向锁。

Session B：

``` sql
LOCK TABLES account READ;
```

由于表级 READ 锁与 IX 意向排他锁不兼容，因此需要等待。

意向锁的价值在于：如果没有意向锁，事务想对整张表加排他锁，就需要检查表中每一条记录，判断是否有其他事务持有行锁。有了意向锁之后，只需要检查表级意向锁，就可以快速判断是否存在冲突。

锁兼容关系：

  已持有锁       IS     IX      S      X
  ---------- ------ ------ ------ ------
  IS           兼容   兼容   兼容   冲突
  IX           兼容   兼容   冲突   冲突
  S            兼容   冲突   兼容   冲突
  X            冲突   冲突   冲突   冲突

这里的 S、X 指表级共享锁和排他锁。意向锁是表级协调机制，不等同于行级锁。

## 九、全局锁（Global Lock）

全局锁的粒度最大，锁定整个 MySQL
实例。典型场景是数据库逻辑备份，需要保证备份期间数据的一致性。

### 示例 8：使用全局读锁

Session A：

``` sql
FLUSH TABLES WITH READ LOCK;
```

此时获取全局读锁（FTWRL）。

Session B：

``` sql
UPDATE account
SET balance = 900
WHERE id = 1;
```

写操作会被阻塞，但是普通查询仍然可以执行：

``` sql
SELECT * FROM account;
```

Session A：

``` sql
UNLOCK TABLES;
```

释放全局读锁。

**实际应用：** 对于全部使用 InnoDB
的数据库，`mysqldump --single-transaction`
通常通过一致性快照完成备份，不需要整个备份过程持续持有全局读锁：

``` bash
mysqldump \
  --single-transaction \
  -uroot -p \
  database_name > backup.sql
```

不过它不能保证备份期间没有 DDL 修改，因此备份期间仍应避免影响一致性的
DDL 操作。

## 十、元数据锁（MDL）

Metadata Lock 是保护表结构元数据的锁，不是传统意义上的数据行锁。

例如 SELECT、UPDATE、DELETE、INSERT 等操作通常会获取表级 MDL
共享锁；而：

``` sql
ALTER TABLE account ADD COLUMN remark VARCHAR(100);
```

需要获取 MDL 排他锁。

### 示例 9：为什么 ALTER TABLE 会一直等待？

Session A：

``` sql
BEGIN;

SELECT *
FROM account
WHERE id = 1;
```

执行后不要提交事务。

虽然只是一个 SELECT，但事务仍然持有对应的 MDL 共享锁。

Session B：

``` sql
ALTER TABLE account
ADD COLUMN remark VARCHAR(100);
```

此时可能一直等待。因为 Session A 尚未结束事务，持有的 MDL
共享锁尚未释放，而 ALTER TABLE 需要 MDL 排他锁。

Session A：

``` sql
COMMIT;
```

Session B 才能继续执行。

这也是生产环境中经常遇到的一类问题：一个看似普通的查询事务没有及时提交，导致后续
DDL 长时间等待。

查看元数据锁：

``` sql
SELECT
    OBJECT_TYPE,
    OBJECT_SCHEMA,
    OBJECT_NAME,
    LOCK_TYPE,
    LOCK_DURATION,
    LOCK_STATUS
FROM performance_schema.metadata_locks
WHERE OBJECT_NAME = 'account';
```

## 十一、如何查看当前 MySQL 到底持有哪些锁？

实际排查数据库锁等待时，不能只靠猜测。MySQL 8.0 可以使用以下视图。

### 1. 查看当前事务

``` sql
SELECT
    trx_id,
    trx_state,
    trx_started,
    trx_wait_started,
    trx_mysql_thread_id,
    trx_query
FROM information_schema.innodb_trx;
```

重点关注：

-   `trx_state`：事务状态。
-   `trx_started`：事务开始时间。
-   `trx_wait_started`：开始等待锁的时间。
-   `trx_mysql_thread_id`：对应的 MySQL 连接 ID。
-   `trx_query`：当前正在执行的 SQL。

### 2. 查看锁等待关系

``` sql
SELECT
    waiting_pid,
    waiting_query,
    blocking_pid,
    blocking_query,
    locked_table,
    locked_index,
    wait_age
FROM sys.innodb_lock_waits;
```

这是比较推荐的排查入口。它可以帮助定位：

-   哪个事务正在等待？
-   哪个事务阻塞了它？
-   阻塞的 SQL 是什么？
-   被锁定的是哪张表、哪个索引？

### 3. 查看当前持有的锁

``` sql
SELECT
    ENGINE_TRANSACTION_ID,
    OBJECT_SCHEMA,
    OBJECT_NAME,
    INDEX_NAME,
    LOCK_TYPE,
    LOCK_MODE,
    LOCK_STATUS,
    LOCK_DATA
FROM performance_schema.data_locks;
```

字段含义：

  字段          含义
  ------------- --------------------
  OBJECT_NAME   表名
  INDEX_NAME    索引名称
  LOCK_TYPE     TABLE / RECORD
  LOCK_MODE     锁模式
  LOCK_STATUS   GRANTED / WAITING
  LOCK_DATA     锁定的索引记录信息

例如可能看到：

``` text
OBJECT_NAME  INDEX_NAME   LOCK_TYPE  LOCK_MODE
account      PRIMARY      RECORD     X,REC_NOT_GAP
account      idx_user_id  RECORD     X,GAP
```

其中：

-   `X,REC_NOT_GAP`：不包含间隙的记录排他锁。
-   `X,GAP`：间隙排他锁。
-   `X`：排他锁。
-   `S`：共享锁。

`LOCK_MODE` 的具体显示形式取决于锁的类型和 MySQL 版本。

## 十二、不同锁粒度的整体对比

  锁              粒度              主要用途                   InnoDB
  --------------- ----------------- -------------------------- --------
  Global Lock     全实例            全库备份                   支持
  Table Lock      表                显式表级读写锁             支持
  MDL             表元数据          保护表结构                 支持
  IS / IX         表                协调表锁与行锁             支持
  Record Lock     索引记录          防止记录并发修改           支持
  Gap Lock        索引间隙          防止幻读插入               支持
  Next-Key Lock   索引记录 + 间隙   防止范围内并发插入和修改   支持

## 十三、面试中最容易被问到的几个问题

### 问题 1：InnoDB 明明支持行锁，为什么还需要表锁？

因为有些操作需要针对整张表进行协调，例如：

-   显式锁定整张表。
-   DDL 修改表结构。
-   通过意向锁协调表级锁和行级锁。

行锁和表锁并不是互相替代的关系。

### 问题 2：UPDATE 一定会加行锁吗？

对于 InnoDB，UPDATE
会对实际扫描和修改涉及的索引记录加锁，但锁定范围不一定只有最终修改的记录。

例如：

``` sql
UPDATE account
SET balance = 100
WHERE user_id = 1002;
```

如果 `user_id`
有索引，通常能够缩小锁定范围。如果没有索引，可能扫描并锁定大量记录，造成锁竞争。

### 问题 3：SELECT 会加锁吗？

普通查询：

``` sql
SELECT * FROM account WHERE id = 1;
```

通常是 MVCC 一致性读，不会加普通记录锁。

但是：

``` sql
SELECT * FROM account
WHERE id = 1
FOR UPDATE;
```

会加排他锁。

``` sql
SELECT * FROM account
WHERE id = 1
FOR SHARE;
```

会加共享锁。

### 问题 4：行锁锁定的是数据行还是索引？

准确答案是：InnoDB 行锁锁定的是索引记录。

-   主键索引：锁定聚簇索引记录。
-   二级索引：锁定二级索引记录，必要时还会锁定对应的聚簇索引记录。
-   没有合适索引：可能扫描并锁定大量聚簇索引记录。

### 问题 5：为什么两个 UPDATE 修改不同记录也可能发生死锁？

例如：

``` sql
-- 事务 A
BEGIN;
UPDATE account SET balance = 900 WHERE id = 1;
UPDATE account SET balance = 800 WHERE id = 2;
```

``` sql
-- 事务 B
BEGIN;
UPDATE account SET balance = 700 WHERE id = 2;
UPDATE account SET balance = 600 WHERE id = 1;
```

执行过程：

1.  A 获得 id=1 的锁。
2.  B 获得 id=2 的锁。
3.  A 等待 B 释放 id=2。
4.  B 等待 A 释放 id=1。

形成循环等待，产生死锁。

解决思路：尽量按照统一的顺序获取锁，例如始终按照主键从小到大更新。

## 十四、建议亲自完成的实验

建议按照这个顺序在两个 MySQL Session 中操作：

1.  两个事务修改不同主键，观察并发执行。
2.  两个事务修改同一个主键，观察行锁等待。
3.  对不存在的索引值执行 `SELECT FOR UPDATE`，观察间隙锁。
4.  执行范围查询，观察临键锁。
5.  删除二级索引，再执行 UPDATE，观察锁范围变化。
6.  开启长事务，再执行 ALTER TABLE，观察 MDL 等待。
7.  使用 `sys.innodb_lock_waits` 查看真实的阻塞关系。

**最值得深入掌握的是第 3、4、5 项。** 它们能帮助你理解为什么某条 SQL
明明只修改一条记录，却可能导致其他事务大量等待，这也是生产环境数据库锁问题的常见根源。


## data_locks 表
`performance_schema.data_locks` 是 MySQL 8.0+ 中的一个非常有用的诊断系统表，用于查看当前数据库中哪些事务持有哪些锁、等待哪些锁，从而帮助你分析：
+ 死锁（deadlock）
+ 锁等待（lock wait）
+ 并发冲突（如阻塞、事务等待）
+ 行级锁状态（InnoDB）

通常与 `performance_schema.data_lock_waits` 和 `performance_schema.threads` 联用，用于分析阻塞链.


1. 查看	mysql 锁信息
```
select * from performance_schema.data_locks;
```

`data_locks` 表字段详解：
| 字段名                  | 含义说明                                                                                         |
|--------------------------|--------------------------------------------------------------------------------------------------|
| ENGINE                   | 锁所属的存储引擎，通常为 InnoDB。                                                               |
| ENGINE_LOCK_ID           | 存储引擎内部生成的锁 ID，与 ENGINE 组合后唯一，用于锁的关联。ID 格式内部定义，不要依赖其结构。   |
| ENGINE_TRANSACTION_ID    | 请求锁的事务 ID，若事务仅读，则可能不是正式 ID；用于关联 `INFORMATION_SCHEMA.INNODB_TRX.TRX_ID` 查看该事务详情。    |
| THREAD_ID                | 发起此锁请求的线程 ID，可连接 `performance_schema.threads` 获取线程/会话信息。                    |
| EVENT_ID                 | 创建此锁数据结构的事件 ID。可用于关联 `performance_schema.events_*` 等表（如 `events_statements_...`）。              |
| OBJECT_SCHEMA            | 锁所作用的数据库名称。                                                                           |
| OBJECT_NAME              | 被锁定的表名称。                                                                                 |
| PARTITION_NAME           | 被锁定的分区名（若表分区），无分区则为 `NULL` 。                                                  |
| SUBPARTITION_NAME        | 被锁定的子分区名（若存在），否则为 `NULL` 。                                                      |
| INDEX_NAME               | 所用索引的名称。InnoDB 至少会有 `GEN_CLUST_INDEX` （聚簇索引）。                                   |
| OBJECT_INSTANCE_BEGIN    | 内存中此锁对象的地址，可用于唯一识别锁实例。                                                    |
| LOCK_TYPE                | 锁类型，如 `RECORD`（行锁）或 `TABLE`（表锁）。                                                     |
| LOCK_MODE                | 锁模式，如 `S, X, IS, IX, AUTO_INC` 等。`GAP` 后缀表示间隙锁。                                   |
| LOCK_STATUS              | 锁状态：`GRANTED` 表示已获取，`WAITING` 表示正在等待获取。                                          |
| LOCK_DATA                | 仅在 `RECORD` 锁时显示所锁定的数据内容（如主键或聚簇键值），其他锁该字段为 `NULL`。                 |

### LOCK_TYPE
1. `RECORD` : 行锁（Row Lock）：表示锁定了某一行或一组记录。大多数事务锁都是这个类型。基于索引进行的行级加锁。
2. `TABLE` : 表锁：表示锁定了整个表，例如在 DDL 操作、意向锁、metadata 锁 等场景中出现。InnoDB 支持的表级锁类型较少。
3. `AUTO_INC` : 自增锁（Auto Increment Lock）：用于保护带有 AUTO_INCREMENT 的列，防止多个事务同时生成相同的 ID。是一种内部表级特殊锁。
4. `INTENTION` : 意向锁：如 IS（意向共享锁）、IX（意向排他锁）都属于这一类。标明某事务想要获取表中某行的某种锁，但并不直接阻塞其他操作。
5. `METADATA` : 元数据锁（Metadata Lock）：锁定表的结构信息，常出现在 DDL 与查询/事务并发时。严格来说这是 metadata locking 层的锁，有时能通过 `INFORMATION_SCHEMA.METADATA_LOCKS` 观察。并不一定出现在 `data_locks` 中。

### LOCK_MODE
| 锁模式 (LOCK_MODE)         | 含义说明                                                                                       |
|----------------------------|------------------------------------------------------------------------------------------------|
| S (Shared)                 | **共享锁**。允许多个事务同时读同一数据，但不能写。常见于：`SELECT ... FOR SHARE`。     |
| X (Exclusive)              | **排他锁**。仅允许当前事务访问该数据，其他事务不能读写。常见于：`SELECT ... FOR UPDATE`、`UPDATE`、`DELETE`。 |
| IS (Intention Shared)      | **意向共享锁**。事务打算在某个表的某些行上加 S 锁，提前在表级做标记，不会阻塞行锁。              |
| IX (Intention Exclusive)   | **意向排他锁**。事务打算在某个表的某些行上加 X 锁。                                          |
| S,GAP                      | **共享间隙锁**。锁定一个范围（gap），防止插入；多个事务可共享。                               |
| X,GAP                      | **排他间隙锁**。锁定一个范围，仅允许当前事务访问；用于避免幻读。                              |
| IS,GAP、IX,GAP             | **意向锁与间隙锁结合**，用于更复杂的间隙场景。                                                |
| X_REC_NOT_GAP              | **记录锁**。锁定确切的一条记录，不影响间隙（极少见，某些 `INSERT IGNORE` 场景会用到）。        |
| AUTO_INC                   | **自增锁**。用于锁住 `AUTO_INCREMENT` 的计数器，防止并发冲突。表级锁。                        |

