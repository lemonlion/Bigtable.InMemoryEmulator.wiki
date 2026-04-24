# Unit Testing

## Basic Setup

For simple unit tests, use `InMemoryBigtable.Create()` — no DI container needed:

```csharp
using var bigtable = InMemoryBigtable.Create("my-table", new[] { "cf1", "cf2" });
var table = bigtable.TableName("my-table");
var client = bigtable.Client;
```

## CRUD Mutations

### SetCell

```csharp
[Fact]
public async Task SetCell_Stores_Value()
{
    using var bigtable = InMemoryBigtable.Create("test", new[] { "cf" });
    var table = bigtable.TableName("test");

    await bigtable.Client.MutateRowAsync(table, "row1",
        Mutations.SetCell("cf", "col1", "hello"));

    var row = await bigtable.Client.ReadRowAsync(table, "row1");
    row["cf"]["col1"][0].Value.ToStringUtf8().Should().Be("hello");
}
```

### DeleteFromColumn

```csharp
[Fact]
public async Task DeleteFromColumn_Removes_Specific_Column()
{
    using var bigtable = InMemoryBigtable.Create("test", new[] { "cf" });
    var table = bigtable.TableName("test");

    await bigtable.Client.MutateRowAsync(table, "row1",
        Mutations.SetCell("cf", "keep", "value1"),
        Mutations.SetCell("cf", "remove", "value2"));

    await bigtable.Client.MutateRowAsync(table, "row1",
        Mutations.DeleteFromColumn("cf", "remove"));

    var row = await bigtable.Client.ReadRowAsync(table, "row1");
    row["cf"].Should().ContainKey("keep");
    row["cf"].Should().NotContainKey("remove");
}
```

### DeleteFromRow

```csharp
[Fact]
public async Task DeleteFromRow_Removes_Entire_Row()
{
    using var bigtable = InMemoryBigtable.Create("test", new[] { "cf" });
    var table = bigtable.TableName("test");

    await bigtable.Client.MutateRowAsync(table, "row1",
        Mutations.SetCell("cf", "col", "value"));

    await bigtable.Client.MutateRowAsync(table, "row1",
        Mutations.DeleteFromRow());

    var row = await bigtable.Client.ReadRowAsync(table, "row1");
    row.Should().BeNull();
}
```

## RowFilter Queries

```csharp
[Fact]
public async Task ReadRows_With_RowKeyRegex_Filter()
{
    using var bigtable = InMemoryBigtable.Create("test", new[] { "cf" });
    var table = bigtable.TableName("test");

    await bigtable.Client.MutateRowAsync(table, "user-1", Mutations.SetCell("cf", "name", "Alice"));
    await bigtable.Client.MutateRowAsync(table, "user-2", Mutations.SetCell("cf", "name", "Bob"));
    await bigtable.Client.MutateRowAsync(table, "order-1", Mutations.SetCell("cf", "name", "Order1"));

    var rows = bigtable.Client.ReadRows(table,
        filter: RowFilters.RowKeyRegex("user-.*"));

    var results = await rows.ToListAsync();
    results.Should().HaveCount(2);
}
```

## Test Isolation

Each `InMemoryBigtable.Create()` call creates a completely independent store. Tests are automatically isolated:

```csharp
[Fact]
public async Task Test_A()
{
    using var bigtable = InMemoryBigtable.Create("test", new[] { "cf" });
    // This data is only visible to this test
    await bigtable.Client.MutateRowAsync(bigtable.TableName("test"), "row1",
        Mutations.SetCell("cf", "col", "value"));
}

[Fact]
public async Task Test_B()
{
    using var bigtable = InMemoryBigtable.Create("test", new[] { "cf" });
    // This is a fresh, empty store — Test_A's data is not visible
    var row = await bigtable.Client.ReadRowAsync(bigtable.TableName("test"), "row1");
    row.Should().BeNull();
}
```

For shared fixture scenarios, use `ClearRows()` between tests:

```csharp
bigtable.SetupTable("test").ClearRows();
```
