# Setup Guide

## Pattern 1: UseInMemoryBigtable()

The simplest and most common pattern. Replaces `BigtableClient` registrations in your DI container with an in-memory backed client.

### ASP.NET Core Integration Tests (WebApplicationFactory)

```csharp
public class MyAppFactory : WebApplicationFactory<Program>
{
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureTestServices(services =>
        {
            services.UseInMemoryBigtable(options =>
            {
                options.AddTable("my-table", new[] { "profile", "activity" });
                options.ProjectId = "test-project";
                options.InstanceId = "test-instance";
            });
        });
    }
}
```

### What Happens Under the Hood

1. Your existing `BigtableClient` service registration is replaced
2. An in-process gRPC `TestServer` is started, hosting `BigtableGrpcService`
3. A real `BigtableClient` is created via `BigtableClientBuilder` with a `CallInvoker` pointing at the TestServer
4. The specified tables and column families are created in the in-memory store
5. The original service lifetime is preserved

### Configuration Options

```csharp
services.UseInMemoryBigtable(options =>
{
    // Required: at least one table
    options.AddTable("users", new[] { "profile", "settings" });

    // Optional: multiple tables
    options.AddTable("events", new[] { "data" });

    // Optional: table with GC rules
    options.AddTable("logs", new[] { "entries" }, opts =>
    {
        opts.MaxVersions("entries", 5);
        opts.MaxAge("entries", TimeSpan.FromDays(30));
    });

    // Optional: project/instance IDs (defaults provided)
    options.ProjectId = "my-project";
    options.InstanceId = "my-instance";

    // Optional: callback when client is created (for seeding)
    options.OnClientCreated = (client, store) =>
    {
        // Seed test data here
    };

    // Optional: state persistence
    options.StatePersistenceDirectory = "test-state/";
});
```

## Pattern 2: UseInMemoryBigtableAdmin()

For code that also uses `BigtableTableAdminClient` for table management operations.

```csharp
services.UseInMemoryBigtableAdmin(options =>
{
    options.AddTable("my-table", new[] { "cf1", "cf2" });
});
```

This replaces the `BigtableTableAdminClient` registration with an in-memory stub that shares state with the data store. Table creation, deletion, and column family modification are all supported.

## Pattern 3: Direct Instantiation

For unit tests without a DI container.

### Quick Create (Single Table)

```csharp
using var bigtable = InMemoryBigtable.Create("my-table", new[] { "cf1", "cf2" });
BigtableClient client = bigtable.Client;
TableName table = bigtable.TableName("my-table");

// Use the client
await client.MutateRowAsync(table, "row1",
    Mutations.SetCell("cf1", "name", "Alice"));
```

### Multiple Tables

```csharp
using var bigtable = InMemoryBigtable.Builder()
    .AddTable("users", new[] { "profile", "activity" })
    .AddTable("events", new[] { "data" })
    .ProjectId("my-project")
    .InstanceId("my-instance")
    .Build();

BigtableClient client = bigtable.Client;
```

## Pattern 4: InMemoryBigtable Builder

The builder pattern provides the most control.

```csharp
using var bigtable = InMemoryBigtable.Builder()
    .AddTable("users", new[] { "profile", "activity" }, opts =>
    {
        opts.MaxVersions("profile", 1);     // keep latest only
        opts.MaxAge("activity", TimeSpan.FromDays(90));
    })
    .AddTable("events", new[] { "data" }, opts =>
    {
        opts.MaxVersions("data", 10);
    })
    .ProjectId("my-project")
    .InstanceId("my-instance")
    .OnClientCreated((client, store) =>
    {
        // Seed data
    })
    .StatePersistenceDirectory("./test-state")
    .Build();
```

## Configuration Options

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `AddTable(name, families)` | method | — | Register a table with column families |
| `AddTable(name, families, gcConfig)` | method | — | Register a table with GC rules |
| `ProjectId` | `string` | `"test-project"` | GCP project ID |
| `InstanceId` | `string` | `"test-instance"` | Bigtable instance ID |
| `OnClientCreated` | `Action<BigtableClient, InMemoryBigtableStore>` | `null` | Callback after client creation |
| `StatePersistenceDirectory` | `string?` | `null` | Auto-save on dispose, auto-load on create |
