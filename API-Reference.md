# API Reference

## Core Classes

### `InMemoryBigtable`

Static factory for creating in-memory Bigtable instances.

| Member | Returns | Description |
|--------|---------|-------------|
| `Create(tableName, families)` | `InMemoryBigtableResult` | Create a single-table instance |
| `Create(tableName, families, gcConfig)` | `InMemoryBigtableResult` | Create with GC rules |
| `Builder()` | `InMemoryBigtableBuilder` | Start the fluent builder |

### `InMemoryBigtableBuilder`

Fluent builder for multi-table configurations.

| Member | Returns | Description |
|--------|---------|-------------|
| `AddTable(name, families)` | `InMemoryBigtableBuilder` | Add a table |
| `AddTable(name, families, gcConfig)` | `InMemoryBigtableBuilder` | Add a table with GC rules |
| `ProjectId(id)` | `InMemoryBigtableBuilder` | Set GCP project ID |
| `InstanceId(id)` | `InMemoryBigtableBuilder` | Set Bigtable instance ID |
| `OnClientCreated(callback)` | `InMemoryBigtableBuilder` | Set creation callback |
| `StatePersistenceDirectory(path)` | `InMemoryBigtableBuilder` | Enable auto-persistence |
| `Build()` | `InMemoryBigtableResult` | Build the instance |

### `InMemoryBigtableResult`

The return object from `InMemoryBigtable.Create()` or `.Build()`. Implements `IDisposable`.

| Member | Type | Description |
|--------|------|-------------|
| `Client` | `BigtableClient` | The in-memory backed client |
| `TableName(string)` | `TableName` | Get `TableName` for a registered table |
| `SetupTable(string)` | `ITableTestSetup` | Get test setup interface for a table |
| `ExportState(string?)` | `string` | Export state as JSON (optional table name) |
| `ImportState(string, string?)` | `void` | Import state from JSON |
| `ClearRows(string?)` | `void` | Remove all rows (optional table name) |
| `SetFaultInjector(Action<FaultContext>?)` | `void` | Set/clear fault injector (Layer 3 only) |
| `Dispose()` | `void` | Stop TestServer, auto-persist state |

### `ITableTestSetup`

Test-only operations for a single table.

| Member | Type | Description |
|--------|------|-------------|
| `ExportState()` | `string` | Export table state as JSON |
| `ImportState(string)` | `void` | Import table state (full replace) |
| `ClearRows()` | `void` | Remove all rows |
| `RowCount` | `int` | Current number of rows |
| `ColumnFamilies` | `IReadOnlyList<string>` | Configured column families |
| `GcRules` | per-family config | MaxVersions / MaxAge configuration |
| `StateFilePath` | `string?` | Auto-persist file path |

## Storage Layer

### `InMemoryBigtableStore`

The in-memory storage engine. Thread-safe via `ReaderWriterLockSlim` and per-row locks.

| Member | Description |
|--------|-------------|
| `CreateTable(name, families)` | Register a table with column families |
| `CreateTable(name, families, gcRules)` | Register with GC rules |
| `DeleteTable(name)` | Remove a table |
| `GetTable(name)` | Get table metadata |
| `ListTables()` | List all registered tables |
| `ModifyColumnFamilies(table, modifications)` | Add/modify/delete column families |

### `TableConfig`

Configuration for a single table.

| Member | Type | Description |
|--------|------|-------------|
| `Name` | `string` | Table name |
| `ColumnFamilies` | `IReadOnlyList<string>` | Configured families |
| `GcRules` | `IReadOnlyDictionary<string, GcRule>` | Per-family GC rules |

## gRPC Service

### `BigtableGrpcService`

Implements `Bigtable.BigtableBase` gRPC service. Backed by `InMemoryBigtableStore`.

Handles all RPCs:
- `ReadRows` — Streaming read with CellChunk emission
- `MutateRow` — Single-row atomic mutations
- `MutateRows` — Bulk mutations with per-entry status
- `CheckAndMutateRow` — Atomic compare-and-swap
- `ReadModifyWriteRow` — Atomic increment/append
- `SampleRowKeys` — Synthetic split points
- `ExecuteQuery` — GoogleSQL queries
- `ReadChangeStream` — Change feed streaming
- `PingAndWarm` — No-op stub

## DI Extension Methods

### `ServiceCollectionExtensions`

| Method | Description |
|--------|-------------|
| `UseInMemoryBigtable(Action<InMemoryBigtableOptions>)` | Replace `BigtableClient` with in-memory |
| `UseInMemoryBigtableAdmin(Action<InMemoryBigtableAdminOptions>)` | Replace `BigtableTableAdminClient` with in-memory |

### `InMemoryBigtableOptions`

| Property | Type | Description |
|----------|------|-------------|
| `AddTable(name, families)` | method | Register a table |
| `ProjectId` | `string` | GCP project ID |
| `InstanceId` | `string` | Bigtable instance ID |
| `OnClientCreated` | `Action<BigtableClient, InMemoryBigtableStore>?` | Creation callback |
| `StatePersistenceDirectory` | `string?` | Auto-persist directory |

## Fault Injection

### `FaultContext`

Context passed to fault injector delegates.

| Property | Type | Description |
|----------|------|-------------|
| `Method` | `string` | gRPC method name |
| `TableName` | `string?` | Target table name |
| `CallCount` | `int` | Call count for this method |

## Diagnostics

### `RpcLog`

Records all gRPC calls made through the in-process server.

| Member | Type | Description |
|--------|------|-------------|
| `Entries` | `IReadOnlyList<RpcLogEntry>` | All logged RPC calls |
| `Clear()` | `void` | Clear the log |

### `RpcLogEntry`

| Property | Type | Description |
|----------|------|-------------|
| `Method` | `string` | gRPC method name |
| `TableName` | `string?` | Target table |
| `Timestamp` | `DateTimeOffset` | When the call was made |
| `DurationMs` | `double` | Call duration |
| `StatusCode` | `StatusCode` | gRPC status code |

### `QueryLog`

Records GoogleSQL queries executed via `ExecuteQuery`.

| Member | Type | Description |
|--------|------|-------------|
| `Entries` | `IReadOnlyList<QueryLogEntry>` | All logged queries |
| `Clear()` | `void` | Clear the log |
