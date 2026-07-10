# GoDB 工单规划与 PR 路线图

## 规划原则

- 每个工单代码量不超过 1000 行（含测试）
- 每天最多推进 3 个 PR
- 按 Phase 依赖关系顺序推进（Phase 1 -> Phase 2 -> Phase 3 -> Phase 4 -> Phase 5）
- 每个 PR 包含：代码实现 + 单元测试 + 必要文档
- 验收标准：CI 通过（go build, go test, go vet）

---

## Phase 1: 基础存储层 (Foundation)

### PR-001: Pager 页管理器
- **对应需求**: ST-001
- **代码量预估**: 400 行（实现）+ 300 行（测试）= 700 行
- **文件**: `pkg/storage/pager.go`, `pkg/storage/pager_test.go`
- **内容**:
  - 数据文件 header（magic, version, pageSize, pageCount, freelistPage）
  - `Open/Close/ReadPage/WritePage/AllocatePage/FreePage/Flush`
  - LRU 页缓存（`container/list` + map）
  - 页校验（CRC32）
- **验收**: 1000 页随机读写无数据损坏，缓存命中率测试
- **依赖**: 无

### PR-002: WAL 预写日志引擎
- **对应需求**: ST-002
- **代码量预估**: 350 行（实现）+ 350 行（测试）= 700 行
- **文件**: `pkg/storage/wal.go`, `pkg/storage/wal_test.go`
- **内容**:
  - WAL 文件格式（header + records）
  - 记录结构（magic + checksum + type + tableID + data）
  - `WriteRecord/Replay/Checkpoint/Truncate`
  - 崩溃恢复（截断损坏记录）
- **验收**: kill -9 模拟后重启，未提交事务回滚，已提交数据不丢
- **依赖**: PR-001（Pager 提供基础文件操作）

### PR-003: B+ Tree 索引（基础操作）
- **对应需求**: ST-003
- **代码量预估**: 500 行（实现）+ 400 行（测试）= 900 行
- **文件**: `pkg/storage/btree.go`, `pkg/storage/btree_test.go`
- **内容**:
  - B+ Tree 节点结构（isLeaf, keys, values, children, next/prev）
  - 节点序列化/反序列化到 4KB 页
  - 查找（Search）和插入（Insert）
  - 叶子节点双向链表（RangeScan 基础）
- **验收**: 插入 100 万行，主键查找 < 10ms，范围扫描有序
- **依赖**: PR-001（Pager）

### PR-004: B+ Tree 页分裂与删除
- **对应需求**: ST-003（续）
- **代码量预估**: 400 行（实现）+ 300 行（测试）= 700 行
- **文件**: `pkg/storage/btree.go`（补充）, `pkg/storage/btree_test.go`（补充）
- **内容**:
  - 页分裂算法（叶子分裂 + 内部节点分裂）
  - 删除操作（Delete）
  - 页合并（可选，简单实现）
  - 时间序列优化（预分配右兄弟）
- **验收**: 大量插入后树高度正确，删除后查询正确
- **依赖**: PR-003

### PR-005: 存储引擎 Engine（组合层）
- **对应需求**: ST-004
- **代码量预估**: 300 行（实现）+ 350 行（测试）= 650 行
- **文件**: `pkg/storage/engine.go`, `pkg/storage/engine_test.go`
- **内容**:
  - `Engine` 结构体（组合 Pager + BTree + WAL）
  - `Open/Close`（初始化所有子组件）
  - `Put/Get/Delete/RangeScan` 接口
  - 集成 WAL：写操作先写 WAL 再改 BTree
  - 崩溃恢复流程
- **验收**: 完整 IO 流程覆盖，put -> get -> delete -> rangeScan
- **依赖**: PR-001, PR-002, PR-003, PR-004

---

## Phase 2: SQL 解析层

### PR-006: 词法分析器 Lexer
- **对应需求**: SQL-001
- **代码量预估**: 350 行（实现）+ 400 行（测试）= 750 行
- **文件**: `pkg/sql/lexer.go`, `pkg/sql/lexer_test.go`, `pkg/sql/token.go`
- **内容**:
  - Token 类型定义（Keyword, Identifier, Number, String, Operator, Punctuation, EOF）
  - 关键字表（CREATE, TABLE, SELECT, INSERT, ...）
  - 状态机 tokenizer
  - 字符串字面量（单引号、转义）
  - 数字（整数、浮点数）
  - 注释（`--` 行注释）
  - 错误位置信息
- **验收**: 所有关键字和边界情况测试通过
- **依赖**: 无

### PR-007: AST 定义
- **对应需求**: SQL-002
- **代码量预估**: 300 行（实现）+ 200 行（测试）= 500 行
- **文件**: `pkg/sql/ast.go`, `pkg/sql/ast_test.go`
- **内容**:
  - 所有 Stmt 接口和实现
  - CreateTableStmt, DropTableStmt, InsertStmt, SelectStmt, UpdateStmt, DeleteStmt
  - BeginStmt, CommitStmt, RollbackStmt
  - CreateIndexStmt, DropIndexStmt
  - 表达式节点：BinaryExpr, UnaryExpr, Literal, ColumnRef, FuncCall
  - 数据类型定义：IntType, FloatType, TextType, BoolType, TimestampType
- **验收**: 能构建所有 SQL 语句的 AST，序列化/反序列化测试
- **依赖**: PR-006（Token 类型）

### PR-008: 语法分析器 Parser（DDL 语句）
- **对应需求**: SQL-003（上）
- **代码量预估**: 400 行（实现）+ 300 行（测试）= 700 行
- **文件**: `pkg/sql/parser.go`, `pkg/sql/parser_test.go`
- **内容**:
  - `parseCreateTable()`（列定义、类型、约束、主键）
  - `parseDropTable()`
  - `parseCreateIndex()` / `parseDropIndex()`
  - `parseInsert()`（VALUES 列表）
  - `parseDelete()`
  - 错误恢复和清晰错误信息
- **验收**: 所有 DDL 语句正确解析，错误信息包含行号列号
- **依赖**: PR-006, PR-007

### PR-009: 语法分析器 Parser（DQL/DML 语句）
- **对应需求**: SQL-003（下）
- **代码量预估**: 450 行（实现）+ 350 行（测试）= 800 行
- **文件**: `pkg/sql/parser.go`（补充）, `pkg/sql/parser_test.go`（补充）
- **内容**:
  - `parseSelect()`（SELECT, FROM, WHERE, ORDER BY, LIMIT, OFFSET, GROUP BY, HAVING）
  - `parseUpdate()`（SET 列表, WHERE）
  - `parseExpression()`（运算符优先级，Pratt Parser）
  - 聚合函数（COUNT, SUM, AVG, MAX, MIN）
  - `parseBegin/Commit/Rollback()`
- **验收**: 所有查询语句正确解析，表达式优先级测试
- **依赖**: PR-008

---

## Phase 3: 执行引擎层

### PR-010: Catalog 元数据目录
- **对应需求**: EXE-001
- **代码量预估**: 350 行（实现）+ 300 行（测试）= 650 行
- **文件**: `pkg/catalog/catalog.go`, `pkg/catalog/catalog_test.go`
- **内容**:
  - TableMeta, ColumnMeta, IndexMeta 定义
  - 系统表存储（用 B+ Tree 存储）
  - `CreateTable/DropTable/GetTable/ListTables`
  - `CreateIndex/DropIndex/ListIndexes`
  - 序列化/反序列化元数据
- **验收**: 元数据持久化后重启不丢失，DDL 操作正确
- **依赖**: PR-005（Engine）

### PR-011: 查询计划器 Planner
- **对应需求**: EXE-002
- **代码量预估**: 300 行（实现）+ 250 行（测试）= 550 行
- **文件**: `pkg/execution/planner.go`, `pkg/execution/planner_test.go`, `pkg/execution/plan.go`
- **内容**:
  - PlanNode 接口和具体实现
  - 简单规则引擎：主键等式 -> IndexScan，其他 -> TableScan
  - 计划节点生成：TableScan, IndexScan, Filter, Project, Sort, Limit, Aggregate
  - 计划树构建逻辑
- **验收**: 主键查询选择 IndexScan，其他选择 TableScan，复杂查询计划正确
- **依赖**: PR-007（AST）, PR-010（Catalog）

### PR-012: 算子实现（扫描 + 过滤 + 投影）
- **对应需求**: EXE-003（上）
- **代码量预估**: 400 行（实现）+ 350 行（测试）= 750 行
- **文件**: `pkg/execution/operators.go`, `pkg/execution/operators_test.go`
- **内容**:
  - Operator 接口（Init, Next, Close）
  - TableScan：遍历 B+ Tree 叶子节点
  - IndexScan：主键查找
  - Filter：WHERE 条件求值
  - Project：列选择（支持 * 通配符）
  - 表达式求值器（Literal, ColumnRef, BinaryExpr, UnaryExpr 求值）
- **验收**: 每个算子独立测试，组合测试（Scan -> Filter -> Project）
- **依赖**: PR-003（BTree）, PR-010（Catalog）

### PR-013: 算子实现（排序 + 限制 + 聚合）
- **对应需求**: EXE-003（下）
- **代码量预估**: 350 行（实现）+ 300 行（测试）= 650 行
- **文件**: `pkg/execution/operators.go`（补充）, `pkg/execution/operators_test.go`（补充）
- **内容**:
  - Sort 算子：内存排序（`sort.Slice`），支持多列 ASC/DESC
  - Limit 算子：限制返回行数，支持 OFFSET
  - Aggregate 算子：COUNT, SUM, AVG, MAX, MIN，支持 GROUP BY
  - HAVING 条件过滤（在 Aggregate 后）
- **验收**: 排序正确性、聚合结果正确、GROUP BY 分组正确
- **依赖**: PR-012

### PR-014: 执行器 Executor（DQL）
- **对应需求**: EXE-003（整合）
- **代码量预估**: 300 行（实现）+ 300 行（测试）= 600 行
- **文件**: `pkg/execution/executor.go`, `pkg/execution/executor_test.go`
- **内容**:
  - Executor 结构体（组合 Planner + Catalog + Engine）
  - `ExecuteSelect()`：AST -> Plan -> 算子执行 -> 结果格式化
  - SELECT 完整流程：解析 -> 计划 -> 执行 -> 输出 Rows
- **验收**: 各种 SELECT 查询正确执行，结果与预期一致
- **依赖**: PR-011, PR-012, PR-013

### PR-015: 执行器 Executor（DML）
- **对应需求**: EXE-003（DML）
- **代码量预估**: 350 行（实现）+ 300 行（测试）= 650 行
- **文件**: `pkg/execution/executor.go`（补充）, `pkg/execution/executor_test.go`（补充）
- **内容**:
  - `ExecuteInsert()`：解析 -> 类型检查 -> 插入表 + 索引
  - `ExecuteUpdate()`：解析 WHERE -> 查找行 -> 更新 -> 同步索引
  - `ExecuteDelete()`：解析 WHERE -> 查找行 -> 删除 -> 同步索引
  - `ExecuteCreateTable()` / `ExecuteDropTable()`
  - `ExecuteCreateIndex()` / `ExecuteDropIndex()`
- **验收**: DML 操作正确，表和索引同步
- **依赖**: PR-014, PR-010（Catalog）

---

## Phase 4: 事务与 CLI

### PR-016: 事务管理器 Transaction Manager
- **对应需求**: TX-001
- **代码量预估**: 350 行（实现）+ 350 行（测试）= 700 行
- **文件**: `pkg/transaction/manager.go`, `pkg/transaction/manager_test.go`
- **内容**:
  - 事务状态机（Idle, Active, Committed, Aborted）
  - `Begin()`：写 WAL BEGIN，创建 buffer
  - DML 缓冲：buffer map + deletedKeys map
  - `Commit()`：写 WAL COMMIT，fsync，应用 buffer，fsync 数据
  - `Rollback()`：清空 buffer，写 WAL ROLLBACK
  - 崩溃恢复：回放 WAL，丢弃未提交事务
- **验收**: commit 持久化，rollback 回滚，崩溃恢复正确
- **依赖**: PR-002（WAL）, PR-005（Engine）

### PR-017: 交互式 CLI
- **对应需求**: CLI-001
- **代码量预估**: 300 行（实现）+ 200 行（测试）= 500 行
- **文件**: `cmd/godb/main.go`, `cmd/godb/repl.go`, `cmd/godb/repl_test.go`
- **内容**:
  - REPL 循环（读取 -> 解析 -> 执行 -> 输出）
  - 多行 SQL 输入（分号结束）
  - 结果表格格式化输出
  - 命令：`.tables`, `.schema [table]`, `.exit`
  - 错误提示（语法错误、运行时错误）
- **验收**: 手动测试：建表 -> 插入 -> 查询 -> 更新 -> 删除 -> 事务 -> 退出
- **依赖**: PR-014, PR-015, PR-016

### PR-018: 集成测试与崩溃恢复测试
- **对应需求**: 全系统
- **代码量预估**: 200 行（实现）+ 400 行（测试）= 600 行
- **文件**: `tests/integration_test.go`, `tests/crash_recovery_test.go`
- **内容**:
  - 端到端测试：完整 SQL 流程
  - 100 万行数据插入和查询性能测试
  - 时间范围扫描正确性测试
  - 崩溃恢复测试（kill -9 模拟）
  - 压力测试（大量随机操作）
- **验收**: 所有测试通过，性能指标达标
- **依赖**: PR-001 到 PR-017

---

## Phase 5: GORM Driver

### PR-019: GORM Dialector 接口与连接层
- **对应需求**: GORM-001
- **代码量预估**: 400 行（实现）+ 300 行（测试）= 700 行
- **文件**: `gorm/driver.go`, `gorm/conn.go`, `gorm/driver_test.go`
- **内容**:
  - 实现 `gorm.Dialector` 接口
  - `database/sql/driver` 接口实现（Conn, Stmt, Tx, Result, Rows）
  - 单线程连接池（`SetMaxOpenConns(1)` + `sync.Mutex`）
  - 类型映射（Go 类型 -> GoDB SQL 类型）
- **验收**: `gorm.Open()` 成功，连接池正确限制为 1
- **依赖**: PR-005（Engine 接口）, PR-017（CLI 验证接口）

### PR-020: GORM Migrator
- **对应需求**: GORM-002
- **代码量预估**: 350 行（实现）+ 300 行（测试）= 650 行
- **文件**: `gorm/migrator.go`, `gorm/migrator_test.go`
- **内容**:
  - `CreateTable/DropTable/HasTable`
  - `AddColumn/DropColumn/HasColumn`
  - `CreateIndex/DropIndex/HasIndex`
  - `AutoMigrate`：根据模型定义自动创建/更新表
- **验收**: AutoMigrate 正确建表和索引，模型变更后增量更新
- **依赖**: PR-019, PR-010（Catalog）

### PR-021: GORM 集成测试（CRUD + 聚合 + 事务）
- **对应需求**: GORM-003
- **代码量预估**: 300 行（实现）+ 400 行（测试）= 700 行
- **文件**: `gorm/integration_test.go`
- **内容**:
  - Create / Find / First / Last / Take / Update / Delete 测试
  - Where / Order / Limit / Offset 测试
  - Count / Sum / Avg / Max / Min 聚合测试
  - Transaction（Begin/Commit/Rollback）测试
  - 类型测试（NULL、时间、浮点）
- **验收**: 所有 GORM 基础 API 正确工作，测试覆盖率 > 60%
- **依赖**: PR-019, PR-020

---

## 总览日历

| 日期 | PR-1 | PR-2 | PR-3 | 累计 |
|------|------|------|------|------|
| Day 1 | PR-001 Pager | PR-002 WAL | PR-003 B+ Tree Insert | 3/21 |
| Day 2 | PR-004 B+ Tree Split/Delete | PR-005 Engine | PR-006 Lexer | 6/21 |
| Day 3 | PR-007 AST | PR-008 Parser DDL | PR-009 Parser DQL | 9/21 |
| Day 4 | PR-010 Catalog | PR-011 Planner | PR-012 Scan/Filter/Project | 12/21 |
| Day 5 | PR-013 Sort/Limit/Aggregate | PR-014 Executor DQL | PR-015 Executor DML | 15/21 |
| Day 6 | PR-016 Transaction | PR-017 CLI | PR-018 Integration Test | 18/21 |
| Day 7 | PR-019 GORM Driver | PR-020 GORM Migrator | PR-021 GORM Integration | 21/21 |

**总计 7 天，21 个 PR，约 13,000 行代码（含测试）**

---

## 代码量预估汇总

| PR | 代码 | 测试 | 合计 |
|----|------|------|------|
| PR-001 | 400 | 300 | 700 |
| PR-002 | 350 | 350 | 700 |
| PR-003 | 500 | 400 | 900 |
| PR-004 | 400 | 300 | 700 |
| PR-005 | 300 | 350 | 650 |
| PR-006 | 350 | 400 | 750 |
| PR-007 | 300 | 200 | 500 |
| PR-008 | 400 | 300 | 700 |
| PR-009 | 450 | 350 | 800 |
| PR-010 | 350 | 300 | 650 |
| PR-011 | 300 | 250 | 550 |
| PR-012 | 400 | 350 | 750 |
| PR-013 | 350 | 300 | 650 |
| PR-014 | 300 | 300 | 600 |
| PR-015 | 350 | 300 | 650 |
| PR-016 | 350 | 350 | 700 |
| PR-017 | 300 | 200 | 500 |
| PR-018 | 200 | 400 | 600 |
| PR-019 | 400 | 300 | 700 |
| PR-020 | 350 | 300 | 650 |
| PR-021 | 300 | 400 | 700 |
| **合计** | **6,800** | **6,200** | **13,000** |

---

## 依赖关系图

```
PR-001 (Pager)
   |
   +---> PR-002 (WAL)
   |        |
   |        +---> PR-016 (Transaction)
   |        |
   +---> PR-003 (BTree Insert)
   |        |
   |        +---> PR-004 (BTree Split/Delete)
   |                 |
   +-----------------+---> PR-005 (Engine)
                               |
                               +---> PR-010 (Catalog)
                               |        |
                               |        +---> PR-011 (Planner)
                               |        |        |
                               |        |        +---> PR-014 (Executor DQL)
                               |        |        |        |
                               |        |        |        +---> PR-015 (Executor DML)
                               |        |        |        |        |
                               |        |        |        |        +---> PR-017 (CLI)
                               |        |        |        |        |
                               |        |        |        |        +---> PR-018 (Integration)
                               |        |        |        |
                               |        |        +---> PR-012 (Scan/Filter/Project)
                               |        |        |        |
                               |        |        +---> PR-013 (Sort/Limit/Aggregate)
                               |        |
                               +---> PR-019 (GORM Driver)
                                        |
                                        +---> PR-020 (GORM Migrator)
                                        |        |
                                        +--------+---> PR-021 (GORM Integration)

PR-006 (Lexer)
   |
   +---> PR-007 (AST)
   |        |
   |        +---> PR-008 (Parser DDL)
   |        |        |
   |        |        +---> PR-009 (Parser DQL)
   |        |                 |
   |        |                 +---> PR-011 (Planner)
   |        |
   |        +---> PR-010 (Catalog) [间接依赖]
```
