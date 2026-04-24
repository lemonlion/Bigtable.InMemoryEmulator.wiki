# Seeding Data

## Seeding via Dependency Injection Callbacks

When using `UseInMemoryBigtable()`, you can seed data in the `OnClientCreated` callback:

```csharp
services.UseInMemoryBigtable(options =>
{
    options.AddTable("users", new[] { "profile", "settings" });
    options.OnClientCreated = async (client, store) =>
    {
        var table = new TableName("test-project", "test-instance", "users");
        await client.MutateRowAsync(table, "user-1",
            Mutations.SetCell("profile", "name", "Alice"),
            Mutations.SetCell("profile", "email", "alice@example.com"),
            Mutations.SetCell("settings", "theme", "dark"));

        await client.MutateRowAsync(table, "user-2",
            Mutations.SetCell("profile", "name", "Bob"));
    };
});
```

## Seeding via SDK Methods

In any test, you can seed data directly through the `BigtableClient`:

```csharp
[Fact]
public async Task My_test()
{
    using var bigtable = InMemoryBigtable.Create("users", new[] { "profile" });
    var client = bigtable.Client;
    var table = bigtable.TableName("users");

    // Seed data
    await client.MutateRowAsync(table, "user-1",
        Mutations.SetCell("profile", "name", "Alice"));

    // Bulk seed with MutateRows
    var entries = Enumerable.Range(1, 100).Select(i =>
        Mutations.CreateEntry($"user-{i:D4}",
            Mutations.SetCell("profile", "name", $"User {i}")));
    await client.MutateRowsAsync(table, entries);

    // ... test assertions
}
```

## Seeding from a File or Snapshot

### Manual Export / Import

```csharp
using var bigtable = InMemoryBigtable.Create("users", new[] { "profile" });
var setup = bigtable.SetupTable("users");

// Export current state to JSON
string json = setup.ExportState();

// Import state (full replacement — existing rows are cleared)
setup.ImportState(json);
```

### File-Based Export / Import

```csharp
// Export to a file
setup.ExportStateToFile("test-data/users-seed.json");

// Import from a file
setup.ImportStateFromFile("test-data/users-seed.json");
```

### Automatic Persistence

Configure `StatePersistenceDirectory` to automatically save state on dispose and load on create:

```csharp
using var bigtable = InMemoryBigtable.Builder()
    .AddTable("users", new[] { "profile" })
    .StatePersistenceDirectory("./test-state")
    .Build();

// State is auto-loaded from ./test-state/users.json if it exists

// ... run tests ...

// State is auto-saved to ./test-state/users.json on dispose
```

## Resetting Data Between Tests

### ClearRows

```csharp
// Clear all rows in a table
bigtable.ClearRows("users");
```

### Fresh Instance Per Test

The simplest isolation strategy is creating a new `InMemoryBigtable` per test:

```csharp
public class MyTests
{
    [Fact]
    public async Task Test1()
    {
        using var bigtable = InMemoryBigtable.Create("my-table", new[] { "cf1" });
        // ... completely isolated
    }

    [Fact]
    public async Task Test2()
    {
        using var bigtable = InMemoryBigtable.Create("my-table", new[] { "cf1" });
        // ... completely isolated
    }
}
```

### Shared Fixture with Reset

For tests that share an expensive fixture, reset between tests:

```csharp
public class MyTests : IAsyncLifetime
{
    private InMemoryBigtableResult _bigtable;

    public async Task InitializeAsync()
    {
        _bigtable = InMemoryBigtable.Create("my-table", new[] { "cf1" });
    }

    public async Task DisposeAsync()
    {
        _bigtable?.Dispose();
    }

    [Fact]
    public async Task Test1()
    {
        _bigtable.ClearRows("my-table"); // Reset before each test
        // ...
    }
}
```

## State Persistence JSON Format

The exported JSON format uses base64-encoded byte values:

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

All `rowKey`, `qualifier`, and `value` fields are base64-encoded `ByteString` values.
