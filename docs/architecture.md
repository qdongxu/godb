# GoDB 架构设计

## 1. 总体架构

```
+-------------------------------------------------------------+
|                         客户端层                             |
|  +----------------+  +----------------+  +----------------+  |
|  | 交互式 CLI     |  | GORM Driver    |  | (未来)网络协议  |  |
|  +----------------+  +----------------+  +----------------+  |
+-------------------------------------------------------------+
                            |
                            v
+-------------------------------------------------------------+
|                         SQL 层                             |
|  +----------+    +----------+    +----------+               |
|  | Lexer    | -> | Parser   | -> | AST      |               |
|  | 词法分析  |    | 语法分析  |    | 抽象语法树 |               |
|  +----------+    +----------+    +----------+               |
+-------------------------------------------------------------+
                            |
                            v
+-------------------------------------------------------------+
|                       执行引擎层                           |
|  +----------+    +----------+    +----------+               |
|  | Planner  | -> | Executor | -> | Operators|               |
|  | 查询计划  |    | 执行器    |    | 算子      |               |
|  +----------+    +----------+    +----------+               |
|                            ^                                  |
|                            |                                  |
|  +--------------------------------------------------------+  |
|  | Catalog (元数据目录)                                    |  |
|  | 表结构、列定义、索引信息、持久化到系统表                   |  |
|  +--------------------------------------------------------+  |
+-------------------------------------------------------------+
                            |
                            v
+-------------------------------------------------------------+
|                       事务层                               |
|  +--------------------------------------------------------+  |
|  | Transaction Manager (单线程)                              |  |
|  | BEGIN -> [buffer] -> COMMIT/ROLLBACK                     |  |
|  +--------------------------------------------------------+  |
+-------------------------------------------------------------+
                            |
                            v
+-------------------------------------------------------------+
|                       存储引擎层                           |
|  +----------+    +----------+    +----------+               |
|  | WAL      |    | B+ Tree  |    | Pager    |               |
|  | 预写日志  |    | 索引      |    | 页管理    |               |
|  +----------+    +----------+    +----------+               |
|                            ^                                  |
|                            |                                  |
|  +--------------------------------------------------------+  |
|  | 磁盘文件 (.db 数据文件 + .wal 日志文件)                   |  |
|  +--------------------------------------------------------+  |
+-------------------------------------------------------------+
```

---

## 2. 各层详细设计

### 2.1 存储引擎层 (Storage Engine)

这是整个数据库的基石，所有上层功能都依赖它。

#### 2.1.1 页管理器 (Pager)

```go
type Pager interface {
    Open(path string, pageSize int) error
    Close() error
    ReadPage(pageID uint64) (*Page, error)
    WritePage(pageID uint64, data []byte) error
    AllocatePage() (uint64, error)
    FreePage(pageID uint64) error
    Flush() error
}

type Page struct {
    ID       uint64
    Data     []byte        // 4KB
    IsDirty  bool
    Checksum uint32
}
```

- 数据文件格式：header（magic + pageSize + pageCount + freelistPage）+ 数据页数组
- 页缓存：LRU 策略，使用 `container/list` 实现。缓存大小可配置（默认 1000 页 = 4MB）
- 页校验：写入时计算 CRC32，读取时验证。校验失败返回错误，不自动修复（修复由 WAL 回放处理）
- 页分配：从 freelist 中回收，没有则追加到文件末尾

#### 2.1.2 B+ Tree

```go
type BTree struct {
    rootPageID uint64
    pager      *Pager
    degree     int  // 每个节点最大键数
}

type BTreeNode struct {
    IsLeaf   bool
    Keys     []Value
    Values   []Row   // 仅叶子节点
    Children []uint64 // 仅内部节点，pageID 列表
    Next     uint64   // 仅叶子节点，下一个叶子页ID
    Prev     uint64   // 仅叶子节点，上一个叶子页ID
}
```

- 页内布局：节点 header（isLeaf, keyCount, pageID）+ keys 数组 + 子节点/值数组 + next/prev 指针
- 序列化：将节点结构打包到 4KB 页中，考虑对齐和紧凑性
- 插入算法：
  1. 从根节点向下找到合适的叶子节点
  2. 如果叶子节点未满，直接插入
  3. 如果叶子节点已满，分裂为两个节点，中间 key 提升到父节点
  4. 如果父节点也满，递归分裂
- 查找算法：从根节点向下比较 key，直到叶子节点
- 范围扫描：从 start key 对应的叶子节点开始，沿 Next 指针遍历
- 时间序列优化：
  - 如果 key 是时间戳（递增），优先插入到最右叶子节点
  - 预分配右兄弟节点（避免频繁分裂）
  - 使用更大的填充因子（如 80%）减少分裂频率

#### 2.1.3 WAL (Write-Ahead Logging)

```go
type WAL struct {
    file       *os.File
    path       string
    lsn        uint64  // 当前日志序列号
    records    []WALRecord
}

type WALRecord struct {
    Magic     [4]byte   // "GODB"
    Checksum  uint32    // CRC32(magic + type + tableID + data)
    Type      RecordType // INSERT, UPDATE, DELETE, BEGIN, COMMIT, ROLLBACK, CHECKPOINT
    TableID   uint32
    DataLen   uint32
    Data      []byte
}

type RecordType byte
const (
    RecordInsert     RecordType = 1
    RecordUpdate     RecordType = 2
    RecordDelete     RecordType = 3
    RecordBegin      RecordType = 4
    RecordCommit     RecordType = 5
    RecordRollback   RecordType = 6
    RecordCheckpoint RecordType = 7
)
```

- WAL 文件格式：顺序追加的记录数组，每条记录前有长度前缀
- 写入流程：
  1. 构造 WALRecord
  2. 计算 CRC32（覆盖 magic + type + tableID + dataLen + data）
  3. 写入文件（长度前缀 + 完整记录）
  4. `fdatasync`（只 sync 数据，不 sync metadata，更快）
- 回放流程：
  1. 顺序读取 WAL 文件
  2. 验证 CRC32，失败则截断此处之后的记录（认为是崩溃时的部分写入）
  3. 根据记录类型重放操作到内存状态
- Checkpoint 流程：
  1. 暂停新写（单线程天然不需要锁）
  2. 将内存中所有脏页 flush 到磁盘
  3. 写入 CHECKPOINT 记录，记录当前 LSN
  4. `fsync` 数据文件
  5. 截断 WAL 文件中 CHECKPOINT 之前的记录

#### 2.1.4 存储引擎接口 (Engine)

```go
type Engine interface {
    Open(path string) error
    Close() error
    
    // 表操作
    CreateTable(name string, cols []Column) error
    DropTable(name string) error
    
    // 行操作
    Insert(table string, row Row) error
    Delete(table string, key Value) error
    Update(table string, key Value, row Row) error
    Select(table string, cond Condition, proj []string) (Rows, error)
    RangeScan(table string, start, end Value) (Rows, error)
    
    // 索引
    CreateIndex(table, col string) error
    DropIndex(table, name string) error
    
    // 事务
    Begin() error
    Commit() error
    Rollback() error
}
```

- 内部持有 Pager、BTree、WAL 的实例
- 所有写操作通过 WAL 保证持久性
- 查询操作直接读 BTree（不经过 WAL）

---

### 2.2 SQL 层

#### 2.2.1 词法分析 (Lexer)

- 基于状态机的 tokenizer
- 一次读取一个 rune，根据当前状态和字符决定下一个 token 类型
- 关键字用 map 查找，快速识别
- 错误处理：非法字符时返回位置信息和错误描述

#### 2.2.2 语法分析 (Parser)

- 递归下降解析器（Recursive Descent Parser）
- 每个 SQL 语句类型一个 parse 函数
- 表达式解析用 Pratt Parser（Top-Down Operator Precedence）处理优先级
- 清晰的错误恢复：遇到语法错误时跳过到下一个语句边界，继续解析（如果有多条语句）

#### 2.2.3 AST (Abstract Syntax Tree)

```go
type Stmt interface {
    stmtNode()
}

type CreateTableStmt struct {
    Name   string
    Columns []ColumnDef
}

type ColumnDef struct {
    Name       string
    Type       DataType
    IsNullable bool
    IsPrimary  bool
    Default    *Literal
}

type SelectStmt struct {
    Columns    []Expr       // 可以是 *、列名、聚合函数
    From       string
    Where      Expr
    OrderBy    []OrderByExpr
    Limit      *int
    Offset     *int
    GroupBy    []string
    Having     Expr
}

type Expr interface {
    exprNode()
}

type BinaryExpr struct {
    Left  Expr
    Op    Operator
    Right Expr
}

type Literal struct {
    Type  DataType
    Value interface{}
}

type ColumnRef struct {
    Name string
    Table string // 可选
}

type FuncCall struct {
    Name string
    Args []Expr
}
```

---

### 2.3 执行引擎层

#### 2.3.1 火山模型 (Volcano Model)

每个算子实现统一接口：

```go
type Operator interface {
    Init() error
    Next() (*Row, error)  // 返回 nil 表示无更多数据
    Close() error
}
```

算子类型：

| 算子 | 职责 | 输入 | 输出 |
|------|------|------|------|
| TableScan | 全表扫描 | 无（持有表引用） | 表的每一行 |
| IndexScan | 索引扫描 | 无（持有索引引用） | 匹配索引条件的行 |
| Filter | 条件过滤 | 1 个子算子 | 满足条件的行 |
| Project | 列选择 | 1 个子算子 | 只包含选定列的行 |
| Sort | 排序 | 1 个子算子 | 排序后的行（内存中排序） |
| Limit | 限制行数 | 1 个子算子 | 前 N 行 |
| Aggregate | 聚合计算 | 1 个子算子 | 聚合结果行 |
| Insert | 插入数据 | 无（持有数据） | 插入的行数 |
| Update | 更新数据 | 1 个子算子（提供待更新行） | 更新的行数 |
| Delete | 删除数据 | 1 个子算子（提供待删除行） | 删除的行数 |

#### 2.3.2 查询计划器 (Planner)

```go
type PlanNode interface {
    planNode()
}

type Plan struct {
    Root PlanNode
}
```

简单规则引擎：
1. 解析 WHERE 条件
2. 如果 WHERE 包含 `column = value` 且 column 是主键 → 选择 IndexScan
3. 否则 → 选择 TableScan
4. 在扫描节点上添加 Filter 节点（处理剩余条件）
5. 添加 Project 节点（选择列）
6. 如果有 ORDER BY → 添加 Sort 节点
7. 如果有 LIMIT → 添加 Limit 节点
8. 如果有聚合函数 → 添加 Aggregate 节点

#### 2.3.3 Catalog

```go
type Catalog struct {
    tables  map[string]*TableMeta
    indexes map[string]*IndexMeta
    engine  *Engine
}

type TableMeta struct {
    Name    string
    Columns []ColumnMeta
    PrimaryKey string
}

type ColumnMeta struct {
    Name       string
    Type       DataType
    IsNullable bool
    IsPrimary  bool
    Default    Value
}

type IndexMeta struct {
    Name   string
    Table  string
    Columns []string
}
```

- 系统表：用 B+ Tree 存储，表名作为 key，序列化的元数据作为 value
- 启动时加载所有系统表到内存（元数据量小，全内存管理）
- DDL 操作（CREATE TABLE, DROP TABLE, CREATE INDEX）时更新系统表和内存缓存

---

### 2.4 事务层

#### 2.4.1 事务管理器（单线程简化版）

```go
type TransactionManager struct {
    engine      *Engine
    wal         *WAL
    state       TxState
    buffer      map[string][]Row  // 表名 -> 待提交行
    deletedKeys map[string][]Value // 表名 -> 待删除 key
}

type TxState int
const (
    TxIdle TxState = iota
    TxActive
    TxCommitted
    TxAborted
)
```

事务流程：
1. **BEGIN**: 
   - 写入 WAL BEGIN 记录
   - 状态设为 TxActive
   - 初始化 buffer 和 deletedKeys

2. **DML (INSERT/UPDATE/DELETE)**:
   - INSERT: 行数据写入 buffer（表名 -> 行列表）
   - UPDATE: 先查找旧行，标记删除旧行，写入新行到 buffer
   - DELETE: key 写入 deletedKeys
   - 写入对应的 WAL 记录（INSERT/UPDATE/DELETE）

3. **COMMIT**:
   - 写入 WAL COMMIT 记录
   - `fdatasync` WAL 文件
   - 将 buffer 中的行插入 B+ Tree
   - 将 deletedKeys 中的行从 B+ Tree 删除
   - `fsync` 数据文件（或等待 checkpoint）
   - 清空 buffer 和 deletedKeys
   - 状态设为 TxCommitted

4. **ROLLBACK**:
   - 写入 WAL ROLLBACK 记录（可选）
   - 清空 buffer 和 deletedKeys
   - 状态设为 TxAborted

5. **崩溃恢复**:
   - 回放 WAL 中所有记录
   - 找到 BEGIN 但没有 COMMIT 的事务，丢弃其修改
   - 找到 BEGIN + COMMIT 的事务，重放其修改

#### 2.4.2 单线程保证

- 同一时间只有一个事务活跃（状态机检查）
- 代码中显式检查：`if state != TxIdle { return ErrTxnActive }`
- 为未来并发预留：`sync.Mutex` 保护共享状态（即使单线程也加锁，养成习惯）

---

### 2.5 客户端层

#### 2.5.1 CLI

```go
func main() {
    engine := NewEngine()
    engine.Open("test.db")
    defer engine.Close()
    
    repl := NewREPL(engine)
    repl.Run()
}
```

REPL 循环：
1. 读取用户输入（支持多行，以分号结束）
2. 如果是 `.tables` 命令 → 直接调用 Catalog.ListTables()
3. 如果是 `.schema` 命令 → 调用 Catalog.GetTable()
4. 如果是 `.exit` 命令 → 退出
5. 否则调用 SQL 解析 -> 计划 -> 执行
6. 格式化输出结果

---

### 2.6 类型系统

```go
type DataType int
const (
    TypeNull DataType = iota
    TypeInt
    TypeFloat
    TypeText
    TypeBool
    TypeTimestamp
    TypeBlob
)

type Value struct {
    Type  DataType
    Data  interface{}  // 实际值，根据 Type 断言
}

type Row struct {
    Values []Value
}
```

- 列值用 `interface{}` 存储实际数据，类型检查在写入时做
- NULL 用 `TypeNull` 表示，Data 为 nil
- 比较操作：根据类型调用对应比较函数，类型不匹配返回错误
- 序列化：定义 `Serialize(Value) []byte` 和 `Deserialize([]byte, DataType) (Value, error)`

---

## 3. 数据流图

### 3.1 INSERT 数据流

```
客户端 SQL
  -> Lexer (tokenize)
  -> Parser (生成 InsertStmt AST)
  -> Planner (生成 Insert 计划节点)
  -> Executor (Insert 算子)
     -> TransactionManager.Begin()?
     -> Catalog.GetTable() (获取表结构)
     -> TypeCheck (校验值类型)
     -> Engine.Insert()
        -> WAL.Write(INSERT record)
        -> WAL.fsync()
        -> BTree.Insert(key, value)
     -> TransactionManager.Commit()?
        -> WAL.Write(COMMIT record)
        -> WAL.fsync()
        -> Pager.Flush()
```

### 3.2 SELECT 数据流

```
客户端 SQL
  -> Lexer
  -> Parser (生成 SelectStmt AST)
  -> Planner (生成计划：IndexScan/TableScan -> Filter -> Project -> Sort -> Limit)
  -> Executor
     -> IndexScan/TableScan (从 BTree 读取行)
     -> Filter (应用 WHERE 条件)
     -> Project (选择列)
     -> Sort (内存排序)
     -> Limit (限制行数)
  -> 格式化输出
```

### 3.3 崩溃恢复数据流

```
启动
  -> Engine.Open()
     -> Pager.Open()
     -> WAL.Replay()
        -> 顺序读取 WAL 文件
        -> 验证 CRC32
        -> 截断损坏记录
        -> 重放 COMMIT 事务
        -> 丢弃未 COMMIT 事务
     -> Catalog.Load()
        -> 从系统表读取所有表元数据
```

---

## 4. 文件格式

### 4.1 数据文件 (.db)

```
[Database Header] 1 page (4KB)
  - Magic: 4 bytes "GODB"
  - Version: 4 bytes (uint32)
  - PageSize: 4 bytes (uint32, default 4096)
  - PageCount: 8 bytes (uint64)
  - FreeListPage: 8 bytes (uint64, freelist 链表头页ID)
  - CatalogPage: 8 bytes (uint64, 系统表根页ID)
  - Reserved: 填充到 4KB

[Page 1] (系统表 - Catalog)
  B+ Tree 根节点，存储所有表和索引的元数据

[Page 2..N] (用户数据)
  B+ Tree 节点和数据页
```

### 4.2 WAL 文件 (.wal)

```
[WAL Header]
  - Magic: 4 bytes "GODB"
  - Version: 4 bytes (uint32)
  - CheckpointLSN: 8 bytes (uint64)

[WAL Record 1]
  - Length: 4 bytes (uint32, 包含 header + data)
  - Magic: 4 bytes "GODB"
  - Checksum: 4 bytes (CRC32)
  - Type: 1 byte (RecordType)
  - TableID: 4 bytes (uint32)
  - DataLen: 4 bytes (uint32)
  - Data: variable

[WAL Record 2]
  ...

[WAL Record N]
  ...
```

---

## 5. 关键设计决策

### 5.1 为什么单线程？

- **简单性**：避免死锁、锁粒度、并发控制等复杂问题
- **时间序列场景**：通常单线程写入足够（IoT 设备数据，批量插入）
- **正确性优先**：先保证正确性，再考虑性能
- **扩展路径**：代码结构预留锁位置和 MVCC 接口，未来可以并行化

### 5.2 为什么 4KB 页？

- 对齐操作系统页大小
- 时间序列数据通常较小（ID + timestamp + 几个值），一页能放多行
- 平衡缓存效率和磁盘 IO（4KB 是 SSD 最友好的块大小）
- 可配置（初始化时指定），未来可改为 16KB

### 5.3 为什么火山模型？

- **简单**：每个算子只关心自己的输入和输出
- **可组合**：算子可以自由组合（Filter + Project + Sort + Limit）
- **内存友好**：流式处理，不需要一次性加载所有数据
- **扩展性**：未来添加新算子（Join、NestedLoop）只需实现接口

### 5.4 为什么手动管理内存？

- Go 有 GC，但数据库需要控制内存分配和释放时机
- 页缓存、BTree 节点等生命周期明确，用 `sync.Pool` 或对象池复用
- 大内存（WAL buffer、排序 buffer）手动分配，避免 GC 停顿

### 5.5 事务隔离级别？

- 单线程天然实现 Serializable（串行化）
- 不需要 Read Committed、Repeatable Read 等中间级别
- 没有幻读、脏读、不可重复读的问题

---

## 6. 测试策略

### 6.1 单元测试

每个模块独立的 `_test.go`：
- `pager_test.go`：页读写、分配、回收、缓存
- `btree_test.go`：插入、查找、删除、范围扫描、页分裂
- `wal_test.go`：写入、回放、校验、截断、checkpoint
- `engine_test.go`：完整 IO 流程
- `lexer_test.go`：所有 token 类型、边界情况
- `parser_test.go`：所有 SQL 语句类型、错误路径
- `executor_test.go`：所有算子、组合查询
- `transaction_test.go`：begin/commit/rollback、崩溃恢复

### 6.2 集成测试

- `integration_test.go`：端到端流程
  - 建表 -> 插入 -> 查询 -> 更新 -> 删除 -> 事务 -> 崩溃恢复
  - 大量数据（100 万行）插入和查询性能
  - 时间范围扫描正确性

### 6.3 崩溃恢复测试

- 使用 `kill -9` 模拟进程崩溃
- 使用 `sync` 文件系统状态
- 验证重启后数据完整性

### 6.4 模糊测试 (Fuzzing)

- SQL 解析器：随机生成 SQL 语法，确保不 panic
- 序列化/反序列化：随机数据确保不崩溃

---

## 7. 性能设计

### 7.1 缓存策略

- 页缓存：LRU，固定大小（可配置，默认 1000 页）
- 元数据缓存：启动时加载所有表和索引元数据到内存，DDL 时更新
- 排序缓存：在内存中完成，不溢写到磁盘（时间序列数据通常范围查询结果有限）

### 7.2 时间序列优化

- 主键通常是时间戳，插入天然有序
- 预分配右兄弟节点（减少页分裂）
- 批量插入时预计算页分配，减少 IO
- 范围查询直接走叶子节点链表，不需要回溯内部节点

### 7.3 磁盘 IO 优化

- WAL 顺序写（磁盘友好）
- 数据文件随机读写（通过页缓存减少实际磁盘 IO）
- Checkpoint 批量 flush 脏页，减少 fsync 次数
- 使用 `O_DIRECT` 或 `mmap`（可选，先实现标准 IO）

---

## 8. 扩展路径

### 8.1 并发（Phase 6）

- 添加读写锁（`sync.RWMutex`）
- 多连接：每个连接一个 goroutine，但同一时间只有一个事务
- 或完全串行化：所有请求排队到一个 goroutine 处理

### 8.2 MVCC（Phase 6）

- 每行添加 `txID` 和 `deletedTxID` 字段
- 事务读取时只看到 `txID <= 当前txID` 且 `deletedTxID == 0 || deletedTxID > 当前txID` 的行
- 垃圾回收：后台 goroutine 清理过期版本

### 8.3 网络层（Phase 6）

- 实现 MySQL wire protocol（兼容 mysql 客户端）
- 或自定义协议（更轻量，但生态不兼容）
- 使用 `net.Conn` + goroutine 处理每个连接

### 8.4 复制（Phase 7）

- 逻辑复制：binlog 格式（类似 MySQL）
- 异步复制：主库写 binlog，从库读取并重放
- 共识复制：Raft 协议（参考 etcd）
