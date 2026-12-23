# innoDB引擎：

**innoDB 一张表通常对应一个 `.ibd` 表空间文件（开启独立表空间时）。`.ibd` 文件不是简单的数据文件，而是由大量 Page 组成，里面包含表的数据、聚簇索引、二级索引以及 InnoDB 用于管理空间和索引的内部信息。**

**InnoDB 默认 Page 大小为 16KB，多个 Page 组成 Extent，一个 Extent 默认约 1MB；多个 Extent 又组成 Segment。**

**InnoDB 的聚簇索引叶子节点存放完整的行数据，二级索引叶子节点存放索引列和主键值。**

```vega-lite
user.ibd
                   │
              TableSpace
                   │
              ┌────┴────┐
              ↓         ↓
           Segment    Segment
              │         │
              ↓         ↓
            Extent     Extent
              │
       ┌──────┼──────┐
       ↓      ↓      ↓
     Page    Page    Page
       │
       ↓
    B+Tree节点
       │
       ├── 非叶子节点 → 索引键
       │
       └── 叶子节点
              │
              └── 聚簇索引 → 完整数据
```

### 1、逻辑存储结构：

![](./png/Snipaste_2026-08-12_14-07-18.png)

### 2、架构：

MySQL5.5 版本开始，默认使用InnoDB存储引擎，下面是InnoDB架构图，左侧为内存结构，右侧为磁盘结构。

![](./png/Snipaste_2026-08-12_14-10-21.png "架构图")

##### 1）左侧内存结构：

1. Buffer Pool:
   缓冲池 Buffer Pool，是主内存中的一个区域，里面可以缓存磁盘上经常操作的真实数据，在执行增删改查操作时，先操作缓冲池中的数据（若缓冲池没有数据，则从磁盘加载并缓存），然后再以一定频率刷新到磁盘，从而减少磁盘IO，加快处理速度。
   缓冲池以Page页为单位，底层采用链表数据结构管理Page。根据状态，将Page分为三种类型：
   
   - free page：空闲page，未被使用。
   
   - clean page：被使用page，数据没有被修改过。
   
   - dirty page：脏页，被使用page，数据被修改过，也中数据与磁盘的数据产生了不一致。

2. Change Buffer:
   Change Buffer，更改缓冲区（针对于非唯一二级索引页），在执行DML语句时，如果这些数据Page没有在Buffer Pool中，不会直接操作磁盘，而会将数据变更存在更改缓冲区 Change Buffer中，在未来数据被读取时，再将数据合并恢复到Buffer Pool中，再将合并后的数据刷新到磁盘中。
   下图：二级索引结构图
   ![](./png/Snipaste_2026-08-12_14-20-35.png)
   与聚集索引不同，二级索引通常是非唯一的，并且以相对随机的顺序插入二级索引。同样，删除和更新可能会影响索引树中不相邻的二级索引页，如果每一次都操作磁盘，会造成大量的磁盘IO。有了ChangeBuffer之后，我们可以在缓冲池中进行合并处理，减少磁盘IO。 

3. Adaptive Hash Index:
   自适应hash索引，用于优化对Buffer Pool数据的查询。MySQL的innoDB引擎中虽然没有直接支持hash索引，但是给我们提供了一个功能就是这个自适应hash索引。
   InnoDB存储引擎会监控对表上各索引页的查询，如果观察到在特定的条件下hash索引可以提升速度，则建立hash索引，称之为自适应hash索引。
   **自适应哈希索引，无需人工干预，是系统根据情况自动完成。**

4. Log Buffer:
   Log Buffer：日志缓冲区，用来保存要写入到磁盘中的log日志数据（redo log 、undo log），默认大小为 16MB，日志缓冲区的日志会定期刷新到磁盘中。如果需要更新、插入或删除许多行的事务，增加日志缓冲区的大小可以节省磁盘 I/O。

##### 2）右侧磁盘结构：

1. System Tablespace：
   系统表空间是更改缓冲区的存储区域。如果表是在系统表空间而不是每个表文件或通用表空间中创建的，它也可能包含表和索引数据。
2. File-Per-Table Tablespaces：
   如果开启了innodb_file_per_table开关 ，则每个表的文件表空间包含单个InnoDB表的数据和索引 ，并存储在文件系统上的单个数据文件中。
3. General Tablespaces：
   通用表空间，需要通过 CREATE TABLESPACE 语法创建通用表空间，在创建表时，可以指定该表空间。
4. Undo Tablespaces：
   撤销表空间，MySQL实例在初始化时会自动创建两个默认的undo表空间（初始大小16M），用于存储undo log日志。
5. Temporary Tablespaces：
   InnoDB 使用会话临时表空间和全局临时表空间。存储用户创建的临时表等数据。
6. Doublewrite Buffer Files：
   双写缓冲区，innoDB引擎将数据页从Buffer Pool刷新到磁盘前，先将数据页写入双写缓冲区文件中，便于系统异常时恢复数据。
7. Redo Log：
   重做日志，是用来实现事务的持久性。该日志文件由两部分组成：重做日志缓冲（redo logbuffer）以及重做日志文件（redo log）,前者是在内存中，后者在磁盘中。当事务提交之后会把所有修改信息都会存到该日志中, 用于在刷新脏页到磁盘时,发生错误时, 进行数据恢复使用。
   
   

##### 3）后台线程：

![](./png/Snipaste_2026-08-12_14-35-03.png)

1. Master Thread：
   核心后台线程，负责调度其他线程，还负责将缓冲池中的数据异步刷新到磁盘中, 保持数据的一致性，还包括脏页的刷新、合并插入缓存、undo页的回收 。

2. IO Thread：
   在InnoDB存储引擎中大量使用了AIO来处理IO请求, 这样可以极大地提高数据库的性能，而IOThread主要负责这些IO请求的回调。

| 线程类型         | 默认个数 | 职责             |
| ------------ | ---- | -------------- |
| Read thread  | 4    | 负责读操作          |
| Write thread | 4    | 负责写操作          |
| Log thread   | 1    | 负责将日志缓冲区刷新到磁盘  |
| Log thread   | 1    | 负责将写缓冲区内容刷新到磁盘 |

3. Purge Thread:
   主要用于回收事务已经提交了的undo log，在事务提交之后，undo log可能不用了，就用它来回收。

4. Page Cleaner Thread:
   协助 Master Thread 刷新脏页到磁盘的线程，它可以减轻 Master Thread 的工作压力，减少阻塞。
