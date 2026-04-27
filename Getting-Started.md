# Getting Started

## Installation

Install the NuGet package:

```bash
dotnet add package InMemoryEmulator.Bigtable
```

**Requirements:**
- .NET 8.0 or later
- Google.Cloud.Bigtable.V2 3.15.0 or later

## Quick Start — Integration Tests with Dependency Injection

If your production code injects `BigtableClient` via DI, you can replace it with the in-memory version in your `WebApplicationFactory`:

```csharp
public class MyWebApplicationFactory : WebApplicationFactory<Program>
{
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureTestServices(services =>
        {
            services.UseInMemoryBigtable(options =>
            {
                options.AddTable("my-table", new[] { "cf1", "cf2" });
            });
        });
    }
}
```

That's it. Your production code continues to use `BigtableClient` as normal — all gRPC calls are intercepted and served from the in-memory store.

## Quick Start — Unit Tests (No Dependency Injection)

For simple unit tests without a DI container:

```csharp
[Fact]
public async Task Can_Write_And_Read_Row()
{
    using var bigtable = InMemoryBigtable.Create("my-table", new[] { "cf1" });
    var table = bigtable.TableName("my-table");

    // Write a cell
    await bigtable.Client.MutateRowAsync(table, "row1",
        Mutations.SetCell("cf1", "name", "Alice"));

    // Read it back
    var row = await bigtable.Client.ReadRowAsync(table, "row1");
    var value = row["cf1"]["name"][0].Value.ToStringUtf8();

    Assert.Equal("Alice", value);
}
```

## Seeding Test Data

### Via SDK Methods

```csharp
var table = bigtable.TableName("my-table");

await bigtable.Client.MutateRowAsync(table, "user-1",
    Mutations.SetCell("profile", "name", "Alice"),
    Mutations.SetCell("profile", "email", "alice@example.com"));

await bigtable.Client.MutateRowAsync(table, "user-2",
    Mutations.SetCell("profile", "name", "Bob"));
```

### Via DI Callbacks

```csharp
services.UseInMemoryBigtable(options =>
{
    options.AddTable("my-table", new[] { "profile" });
    options.OnClientCreated = async client =>
    {
        var table = new TableName("my-project", "my-instance", "my-table");
        await client.MutateRowAsync(table, "seed-row",
            Mutations.SetCell("profile", "name", "Seed Data"));
    };
});
```

### Via Import

```csharp
bigtable.ImportState(jsonString);
```

See [Seeding Data](Seeding-Data) for more options.

## Next Steps

- [Unit Testing](Unit-Testing) — Write tests without DI
- [Choosing Your Approach](Choosing-Your-Approach) — Layer 1 vs Layer 3
- [Setup Guide](Setup-Guide) — All DI and configuration patterns
- [RowFilter Reference](RowFilter-Reference) — Query with filters
- [GoogleSQL Queries](GoogleSQL-Queries) — SQL queries via ExecuteQuery
