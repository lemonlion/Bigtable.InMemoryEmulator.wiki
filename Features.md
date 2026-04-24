# Features

## Feature Status

| Feature | Status | Notes |
|---------|--------|-------|
| **Mutations** | | |
| SetCell | :white_check_mark: | Timestamp validation, server-assigned timestamps |
| DeleteFromColumn | :white_check_mark: | With TimestampRange support |
| DeleteFromFamily | :white_check_mark: | |
| DeleteFromRow | :white_check_mark: | |
| AddToCell (Aggregation) | :white_check_mark: | Sum, Min, Max aggregators |
| MergeToCell (Aggregation) | :white_check_mark: | Pre-computed state merge |
| HyperLogLogPlusPlusUniqueCount | :warning: | Admin API table creation supported; AddToCell/MergeToCell returns UNIMPLEMENTED |
| **Read Operations** | | |
| ReadRows (streaming) | :white_check_mark: | Full CellChunk protocol |
| ReadRows reversed | :white_check_mark: | Descending row key order |
| ReadRow (single) | :white_check_mark: | |
| ReadModifyWriteRow | :white_check_mark: | Atomic increment/append |
| CheckAndMutateRow | :white_check_mark: | Atomic compare-and-swap |
| SampleRowKeys | :white_check_mark: | Synthetic split points |
| MutateRow | :white_check_mark: | Single-row atomic |
| MutateRows (bulk) | :white_check_mark: | Per-entry status codes |
| **RowFilters** | | |
| RowKeyRegexFilter | :white_check_mark: | RE2 approximated via .NET Regex |
| FamilyNameRegexFilter | :white_check_mark: | |
| ColumnQualifierRegexFilter | :white_check_mark: | |
| ColumnRangeFilter | :white_check_mark: | All bound types |
| ValueRegexFilter | :white_check_mark: | |
| ValueRangeFilter | :white_check_mark: | |
| TimestampRangeFilter | :white_check_mark: | |
| CellsPerColumnLimitFilter | :white_check_mark: | |
| CellsPerRowLimitFilter | :white_check_mark: | |
| CellsPerRowOffsetFilter | :white_check_mark: | |
| RowSampleFilter | :white_check_mark: | Probabilistic |
| PassAllFilter | :white_check_mark: | |
| BlockAllFilter | :white_check_mark: | |
| StripValueTransformer | :white_check_mark: | |
| ApplyLabelTransformer | :white_check_mark: | ≤15 chars, `[a-z0-9\-]+` |
| Sink | :white_check_mark: | Go emulator unsupported |
| Chain (composite) | :white_check_mark: | |
| Interleave (composite) | :white_check_mark: | |
| Condition (composite) | :white_check_mark: | Fully atomic (differs from prod) |
| **GoogleSQL (ExecuteQuery)** | | |
| SELECT / FROM / WHERE | :white_check_mark: | |
| GROUP BY / HAVING | :white_check_mark: | |
| ORDER BY | :white_check_mark: | |
| LIMIT / OFFSET | :white_check_mark: | |
| Pipe syntax (`\|>`) | :white_check_mark: | WHERE, SELECT, EXTEND, etc. |
| MAP subscript | :white_check_mark: | `family['qualifier']` |
| CAST / SAFE_CAST | :white_check_mark: | |
| Window functions | :white_check_mark: | ROW_NUMBER, RANK, LAG, etc. |
| Parameterized queries | :white_check_mark: | `@paramName` |
| Built-in functions (100+) | :white_check_mark: | Math, string, array, map, etc. |
| **Change Feed** | | |
| ReadChangeStream | :white_check_mark: | Go emulator unsupported (panics) |
| DataChange messages | :white_check_mark: | USER / GARBAGE_COLLECTION types |
| Heartbeat messages | :white_check_mark: | Configurable interval |
| CloseStream messages | :white_check_mark: | |
| Continuation tokens | :white_check_mark: | Resume from checkpoint |
| GenerateInitialChangeStreamPartitions | :white_check_mark: | Single partition |
| **GC Rules** | | |
| MaxNumVersions | :white_check_mark: | Per-family |
| MaxAge | :white_check_mark: | Per-family, read-time filtering |
| Intersection (all rules must agree) | :white_check_mark: | |
| Union (any rule may trigger) | :white_check_mark: | |
| Nested GC rules | :white_check_mark: | Arbitrary depth |
| **Table Admin** | | |
| CreateTable | :white_check_mark: | Supports aggregate families (Sum, Min, Max, HllppUniqueCount) |
| GetTable | :white_check_mark: | |
| DeleteTable | :white_check_mark: | |
| ListTables | :white_check_mark: | |
| ModifyColumnFamilies | :white_check_mark: | Add/modify/delete families |
| **Concurrency** | | |
| Thread-safe store | :white_check_mark: | ReaderWriterLockSlim + row locks |
| Single-row atomicity | :white_check_mark: | All single-row mutations |
| Bulk MutateRows | :white_check_mark: | Per-entry independent |
| **Integration** | | |
| DI: UseInMemoryBigtable() | :white_check_mark: | |
| DI: UseInMemoryBigtableAdmin() | :white_check_mark: | |
| Direct instantiation | :white_check_mark: | InMemoryBigtable.Create() |
| Builder API | :white_check_mark: | InMemoryBigtable.Builder() |
| Fault injection | :white_check_mark: | Layer 3 only |
| RPC diagnostics (RpcLog) | :white_check_mark: | Records all gRPC calls |
| Query diagnostics (QueryLog) | :white_check_mark: | Records SQL queries |
| State persistence | :white_check_mark: | Export/Import + auto-persist |
| gRPC trailing metadata | :white_check_mark: | Synthetic `server-timing`, `ResponseParams` (zone/cluster) |
| PingAndWarm | :white_check_mark: | No-op stub |
| **Validation** | | |
| Row key limits (4 KiB) | :white_check_mark: | INVALID_ARGUMENT |
| Cell value limits (100 MiB) | :white_check_mark: | INVALID_ARGUMENT |
| Column qualifier limits (16 KiB) | :white_check_mark: | INVALID_ARGUMENT |
| Family name validation | :white_check_mark: | Regex + 64 char limit |
| Timestamp alignment | :white_check_mark: | Must be ms-aligned |
| Filter nesting (max 20) | :white_check_mark: | INVALID_ARGUMENT |
| Filter serialized size (max 20 KiB) | :white_check_mark: | INVALID_ARGUMENT |
| **Not Supported** | | |
| Instance/Cluster admin | :x: | Out of scope |
| IAM / Auth enforcement | :x: | No auth emulation |
| Analytical store | :x: | |
| Backups | :x: | |
| Snapshots | :x: | |
| Authorized views | :x: | Returns `UNIMPLEMENTED` if `authorized_view_name` is set |
| Materialized views | :x: | Not yet in SDK 3.15.0 |
| HBase shell compatibility | :x: | Out of scope |
