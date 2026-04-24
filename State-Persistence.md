# State Persistence

## Manual Export/Import

### Export State

```csharp
using var bigtable = InMemoryBigtable.Create("users", new[] { "profile" });
var setup = bigtable.SetupTable("users");

// Seed some data
await bigtable.Client.MutateRowAsync(bigtable.TableName("users"), "row1",
    Mutations.SetCell("profile", "name", "Alice"));

// Export to JSON string
string json = setup.ExportState();
```

### Import State

Import performs a **full replacement** — all existing rows are cleared first.

```csharp
// Import from JSON string
setup.ImportState(json);
```

### File-Based

```csharp
// Export to file
setup.ExportStateToFile("test-data/users-snapshot.json");

// Import from file
setup.ImportStateFromFile("test-data/users-snapshot.json");
```

## Automatic Persistence Between Test Runs

Configure `StatePersistenceDirectory` to automatically save and load state:

```csharp
using var bigtable = InMemoryBigtable.Builder()
    .AddTable("users", new[] { "profile" })
    .StatePersistenceDirectory("./test-state")
    .Build();
```

### Lifecycle

1. **On create**: If `./test-state/users.json` exists, it is loaded automatically
2. **During test**: All mutations happen in-memory as normal
3. **On dispose**: Current state is saved to `./test-state/users.json`

### File Naming

Each table gets its own file: `{StatePersistenceDirectory}/{tableName}.json`

### DI Pattern

```csharp
services.UseInMemoryBigtable(options =>
{
    options.AddTable("users", new[] { "profile" });
    options.StatePersistenceDirectory = "./test-state";
});
```

## JSON Format

The state file is JSON with base64-encoded byte values:

```json
{
  "items": [
    {
      "rowKey": "dXNlci0x",
      "cells": [
        {
          "family": "profile",
          "qualifier": "bmFtZQ==",
          "timestampMicros": 1700000000000000,
          "value": "QWxpY2U="
        }
      ]
    }
  ]
}
```

| Field | Encoding | Description |
|-------|----------|-------------|
| `rowKey` | Base64 | Row key bytes |
| `family` | Plain string | Column family name |
| `qualifier` | Base64 | Column qualifier bytes |
| `timestampMicros` | Integer | Cell timestamp in microseconds |
| `value` | Base64 | Cell value bytes |

## Notes

- `ImportState()` is a **full replacement** — existing rows are cleared before importing
- Change feed history is **not persisted** across Export/Import — only current cell values
- State files are human-readable JSON — you can edit them manually for test fixtures
- `ExportState()` / `ImportState()` operate on a single table's data
