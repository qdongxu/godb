# GoDB 特性需求列表

## 项目定位

纯 Go 实现的单线程 SQL 数据库，面向时间序列数据场景。抛弃 MySQL 的历史包袱，保留核心数据库能力，设计简洁、接口现代、测试覆盖完善。

## 核心哲学

1. **Durability First**：事务成功返回即保证落盘，崩溃/断电后正常恢复
2. **Single-Threaded Simplicity**：无并发、无 MVCC，但代码结构预留扩展位置
3. **Time-Series Optimized**：有序插入、范围查询为主，随机更新少
4. **Test-Driven**：每个模块都有完善的单元测试和集成测试

---

## Phase 1: 基础存储层 (Foundation)

### 1.1 页管理器 (Pager)
- **需求编号**: ST-001
- **描述**: 管理数据库文件的页式存储，每页 4KB
- **功能点**:
  - 打开/关闭 `.db` 数据文件
  - 按页号读写页（`ReadPage(pageID)`, `WritePage(pageID, data)`）
  - 页分配与回收（freelist 管理）
  - 页缓存（LRU 策略，可配置缓存大小）
  - 页校验（每个页 header 包含 pageID + checksum）
- **验收标准**: `pager_test.go` 全部通过，1000 页随机读写无数据损坏

### 1.2 WAL 引擎 (Write-Ahead Logging)
- **需求编号**: ST-002
- **描述**: 所有修改先写 WAL 再写数据页，保证崩溃恢复
- **功能点**:
  - WAL 文件格式：magic(4B) + checksum(4B) + type(1B) + table_id(4B) + data_len(4B) + data
  - WAL 顺序写入，每条记录带 CRC32 校验
  - COMMIT 时 fsync WAL 到磁盘，再返回成功
  - 启动时回放 WAL 到内存状态
  - 定期 checkpoint：将已提交的 WAL 应用到数据页，清理旧 WAL
  - 处理写了一半的 WAL 记录（checksum 失败则截断）
- **验收标准**: `wal_test.go` 通过；模拟 kill -9 后重启，未提交事务回滚，已提交数据不丢

### 1.3 B+ Tree 索引
- **需求编号**: ST-003
- **描述**: 磁盘持久化的 B+ Tree，支持点查和范围扫描
- **功能点**:
  - 每个节点占一页（4KB）
  - 内部节点：key + 子页指针
  - 叶子节点：key + value（行数据），叶子间双向链表
  - 操作：插入、查找、范围扫描（`RangeScan(start, end)`）
  - 页分裂：节点满时分裂，中间 key 提升到父节点
  - 页合并：节点低于填充因子时合并（可选，Phase 1 可先不做）
  - 时间序列优化：顺序插入时减少不必要的页分裂
- **验收标准**: `btree_test.go` 通过；插入 100 万行，主键查找 < 10ms，范围扫描有序返回

### 1.4 存储引擎 (Storage Engine)
- **需求编号**: ST-004
- **描述**: 组合 Pager + WAL + B+ Tree，提供统一 Engine 接口
- **功能点**:
  - `Open(path)` / `Close()`
  - `Put(key, value)` / `Get(key)` / `Delete(key)` / `RangeScan(start, end)`
  - 集成 WAL：Put/Delete 先写 WAL 再改 B+ Tree
  - 集成 Checkpoint：定期 flush 脏页到磁盘
  - 崩溃恢复：启动时回放 WAL
- **验收标准**: `engine_test.go` 通过；完整 IO 流程覆盖

---

## Phase 2: SQL 解析层 (SQL Parser)

### 2.1 词法分析器 (Lexer)
- **需求编号**: SQL-001
- **描述**: 将 SQL 字符串转为 token 序列
- **功能点**:
  - 支持的关键字：CREATE, TABLE, INSERT, INTO, VALUES, SELECT, FROM, WHERE, ORDER, BY, ASC, DESC, LIMIT, OFFSET, UPDATE, SET, DELETE, DROP, BEGIN, COMMIT, ROLLBACK, TRANSACTION, INDEX, ON, PRIMARY, KEY, INT, INTEGER, FLOAT, DOUBLE, TEXT, VARCHAR, BOOL, TIMESTAMP, AND, OR, NOT, NULL, AS, GROUP, HAVING, COUNT, SUM, AVG, MAX, MIN
  - 支持的 token 类型：Keyword, Identifier, Number, String, Operator, Punctuation, EOF
  - 字符串字面量支持单引号，支持转义
  - 数字支持整数和浮点数
  - 忽略注释（`--` 行注释）
  - 标识符支持反引号包裹
- **验收标准**: `lexer_test.go` 通过；覆盖所有关键字和边界情况

### 2.2 AST 定义 (Abstract Syntax Tree)
- **需求编号**: SQL-002
- **描述**: 定义 SQL 语句的 AST 节点类型
- **功能点**:
  - `CreateTableStmt`：表名、列定义列表（名、类型、约束）
  - `DropTableStmt`：表名
  - `InsertStmt`：表名、列名列表、值列表
  - `SelectStmt`：列选择、FROM、WHERE、ORDER BY、LIMIT、OFFSET、GROUP BY、HAVING、聚合函数
  - `UpdateStmt`：表名、SET 列表、WHERE
  - `DeleteStmt`：表名、WHERE
  - `BeginStmt` / `CommitStmt` / `RollbackStmt`
  - `CreateIndexStmt` / `DropIndexStmt`
  - 表达式节点：BinaryExpr, UnaryExpr, Literal, ColumnRef, FuncCall
  - 数据类型节点：IntType, FloatType, TextType, BoolType, TimestampType
- **验收标准**: AST 结构完整，能表达所有支持的 SQL 语句

### 2.3 语法分析器 (Parser)
- **需求编号**: SQL-003
- **描述**: 递归下降语法分析，token 序列 -> AST
- **功能点**:
  - `parseCreateTable()` → `CreateTableStmt`
  - `parseInsert()` → `InsertStmt`
  - `parseSelect()` → `SelectStmt`
  - `parseUpdate()` → `UpdateStmt`
  - `parseDelete()` → `DeleteStmt`
  - `parseExpression()` → 支持运算符优先级（`AND` > `OR` > `=` / `!=` / `<` / `>` / `<=` / `>=` > `+` / `-` > `*` / `/` > `NOT` > 字面量/列引用）
  - 支持括号分组
  - 支持 `funcName(col)` 聚合函数调用
  - 支持 `*` 通配符选择
  - 支持 `ORDER BY col ASC|DESC`
  - 支持 `LIMIT n OFFSET m`
  - 支持 `GROUP BY col1, col2`
  - 支持 `HAVING expr`
  - 清晰的错误信息（行号、列号、预期 token）
- **验收标准**: `parser_test.go` 通过；覆盖所有 SQL 语句类型和错误路径

---

## Phase 3: 执行层 (Execution Engine)

### 3.1 元数据目录 (Catalog)
- **需求编号**: EXE-001
- **描述**: 管理表结构、列定义、索引信息，持久化到磁盘
- **功能点**:
  - 表元数据：表名、列列表（名、类型、是否 nullable、默认值、是否主键）
  - 索引元数据：索引名、所属表、列列表
  - 序列化到系统表（用 B+ Tree 存储系统表数据）
  - `CreateTable` / `DropTable` / `GetTable` / `ListTables`
  - `CreateIndex` / `DropIndex` / `ListIndexes`
- **验收标准**: `catalog_test.go` 通过；元数据持久化后重启不丢失

### 3.2 查询计划器 (Planner)
- **需求编号**: EXE-002
- **描述**: 将 AST 转为执行计划
- **功能点**:
  - 简单规则：如果有 WHERE 条件包含主键等式 → 索引扫描
  - 否则 → 全表扫描
  - 生成计划节点：TableScan, IndexScan, Filter, Project, Sort, Limit, Aggregate, Insert, Update, Delete
  - 统计信息（Phase 3 先用固定估算，不实现实时统计）
- **验收标准**: `planner_test.go` 通过；主键查询选择 IndexScan，其他选择 TableScan

### 3.3 执行器与算子 (Executor + Operators)
- **需求编号**: EXE-003
- **描述**: 执行查询计划，产生结果
- **功能点**:
  - **TableScan**：遍历表的所有行（通过 B+ Tree 叶子节点链表）
  - **IndexScan**：根据主键索引查找特定行或范围
  - **Filter**：根据 WHERE 条件过滤行
  - **Project**：选择特定列，支持 `*` 通配符
  - **Sort**：根据 ORDER BY 排序（内存排序，使用 `sort.Slice`）
  - **Limit**：限制返回行数，支持 OFFSET
  - **Aggregate**：支持 COUNT(*), COUNT(col), SUM(col), AVG(col), MAX(col), MIN(col)，支持 GROUP BY
  - **Insert**：将行数据插入表和索引
  - **Update**：根据 WHERE 更新行
  - **Delete**：根据 WHERE 删除行
  - 算子组合：火山模型（Volcano Model），每个算子实现 `Next()` 接口
- **验收标准**: `executor_test.go` 和 `operators_test.go` 通过；所有 SQL 语句正确执行

---

## Phase 4: 事务与 CLI (Transaction & Interface)

### 4.1 事务管理器 (Transaction Manager)
- **需求编号**: TX-001
- **描述**: 单线程事务管理
- **功能点**:
  - `BEGIN`：写入 WAL BEGIN 记录，标记 tx active，创建事务 buffer
  - DML 操作：写入 WAL 记录，修改保存到事务 buffer（不直接修改 btree）
  - `COMMIT`：写入 WAL COMMIT 记录，fsync WAL，将 buffer 应用到 btree，fsync 数据页
  - `ROLLBACK`：清空 buffer，写入 WAL ROLLBACK 记录（可选），丢弃修改
  - 崩溃恢复：回放 WAL，遇到 BEGIN 无 COMMIT 的事务丢弃
  - 单线程保证：同一时间只有一个活跃事务（用状态机校验，代码留锁位置）
- **验收标准**: `transaction_test.go` 通过；commit 后数据持久化，rollback 后数据回滚，崩溃恢复正确

### 4.2 交互式 CLI (Command Line Interface)
- **需求编号**: CLI-001
- **描述**: 命令行 SQL 客户端
- **功能点**:
  - 读取用户输入的 SQL 语句（支持多行，分号结尾）
  - 调用 SQL 解析 -> 计划 -> 执行流程
  - 格式化输出结果（表格形式，类似 mysql 客户端）
  - 支持 `.tables` 命令列出所有表
  - 支持 `.schema [table]` 命令查看表结构
  - 支持 `.exit` / `.quit` 退出
  - 错误提示清晰（语法错误、运行时错误）
- **验收标准**: 手动测试：建表、插入、查询、更新、删除、事务、退出流程完整

---

## Phase 5: GORM Driver

### 5.1 GORM Dialector (v2)
- **需求编号**: GORM-001
- **描述**: 实现 GORM v2 的 Dialector 接口
- **功能点**:
  - 实现 `gorm.Dialector` 接口：`Name()`, `Initialize()`, `Migrate()`, `DataTypeOf()`, `DefaultValueOf()`, `BindVarTo()`, `QuoteTo()`, `Explain()`
  - 连接层：直接调用 GoDB Engine API（进程内），实现 `database/sql/driver` 接口
  - 单线程适配：`db.SetMaxOpenConns(1)`，用 `sync.Mutex` 序列化
  - 类型映射：Go 类型 -> GoDB SQL 类型（INT, FLOAT, TEXT, BOOL, TIMESTAMP, BLOB）
  - 事务透传：GORM `Transaction` -> GoDB `Begin/Commit/Rollback`
- **验收标准**: `gorm_driver_test.go` 通过；`gorm.Open()` 成功

### 5.2 GORM Migrator
- **需求编号**: GORM-002
- **描述**: 支持 AutoMigrate 和基本 DDL 操作
- **功能点**:
  - `CreateTable` / `DropTable` / `HasTable`
  - `AddColumn` / `DropColumn` / `HasColumn`
  - `CreateIndex` / `DropIndex` / `HasIndex`
  - `AutoMigrate`：自动根据模型定义创建/更新表结构
- **验收标准**: `gorm_migrator_test.go` 通过；AutoMigrate 能正确建表和索引

### 5.3 GORM CRUD + 聚合 + 事务测试
- **需求编号**: GORM-003
- **描述**: 完整 GORM API 功能测试
- **功能点**:
  - Create / Find / First / Last / Take / Update / Delete
  - Where / Order / Limit / Offset 查询
  - Count / Sum / Avg / Max / Min 聚合
  - Transaction (Begin/Commit/Rollback)
  - 关联查询（Phase 5 先不做外键，支持基本 JOIN 语法）
  - 类型测试：NULL 值处理、时间类型、浮点数精度
- **验收标准**: `gorm_integration_test.go` 通过；所有 GORM 基础 API 正确工作

---

## 高级特性（Phase 6+，可选）

### 6.1 查询优化器增强
- 基于成本的优化器（CBO）
- Join 算法：Nested Loop Join, Hash Join, Merge Join
- 子查询优化（半连接、反连接）
- 谓词下推

### 6.2 并发与 MVCC
- 读写锁（表级锁或页级锁）
- 快照隔离（MVCC）
- 多版本数据存储

### 6.3 网络层
- MySQL wire protocol 兼容
- 网络连接池
- 权限验证（RBAC 模型）

### 6.4 复制与高可用
- 逻辑日志复制（binlog）
- 异步主从复制
- 基于 Raft 的共识复制（参考 ScyllaDB）

### 6.5 备份与恢复
- 在线备份（基于 checkpoint 的 LSN 快照）
- 逻辑备份（SQL dump）
- 时间点恢复（PITR）

### 6.6 工具生态
- `mysqldump` 兼容导出
- `pt-query-digest` 风格慢查询分析
- Prometheus 指标暴露
- pprof 性能分析

---

## 非功能性需求

### 性能
- 主键查询：基于 B+ Tree，< 10ms（100 万行数据）
- 范围扫描：时间有序返回，< 100ms（100 万行数据）
- 插入吞吐量：> 1000 行/秒（单线程）
- 支持 T 级数据量：B+ Tree 高度可控，页式存储友好

### 可靠性
- 崩溃恢复：kill -9 后重启，数据不丢失，未提交事务回滚
- 数据校验：每页 CRC32，WAL 记录 CRC32
- 磁盘损坏检测：checksum 失败时标记页为损坏，尝试 WAL 修复

### 代码质量
- 测试覆盖率：> 60%
- 每个模块有 `_test.go`
- 代码注释清晰（关键算法和接口）
- 错误信息明确（避免 `error: unknown`）
- 遵循 Go 代码规范（gofmt, go vet, golint 无警告）

### 文档
- README.md（已有）
- 每个包的接口文档
- 设计文档（存储引擎、事务、恢复流程）
- 使用示例和快速入门
