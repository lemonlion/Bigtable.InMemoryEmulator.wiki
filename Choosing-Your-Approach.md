# Choosing Your Approach

## At a Glance

The InMemoryEmulator.Bigtable offers two integration layers. Each has different trade-offs.

| Feature | Layer 1: InMemoryBigtableClient | Layer 3: In-Process gRPC (TestServer) |
|---------|--------------------------------|---------------------------------------|
| **ReadRows (streaming)** | :x: Broken (`ReadRowsStream` has internal ctor) | :white_check_mark: Full support |
| **MutateRows retry logic** | :x: Skipped | :white_check_mark: Real SDK retry |
| **Row assembly (CellChunk → Row)** | :x: Skipped | :white_check_mark: Real SDK pipeline |
| **Production code changes** | None | None |
| **Setup complexity** | Minimal | Moderate (TestServer lifecycle) |
| **Fault injection** | :x: | :white_check_mark: |
| **Speed** | Fastest (no transport) | Very fast (in-memory HTTP, sub-ms) |
| **Fidelity** | Low | High |

## Decision Flowchart

```mermaid
flowchart TD
    A[Do you need ReadRows?] -->|Yes| B[Use Layer 3: In-Process gRPC]
    A -->|No, only MutateRow / CheckAndMutateRow| C[Do you need retry fidelity?]
    C -->|Yes| B
    C -->|No| D[Use Layer 1: InMemoryBigtableClient]
    B --> E[Zero prod changes ✓\nFull SDK pipeline ✓\nFault injection ✓]
    D --> F[Simplest setup ✓\nNo ReadRows ✗\nNo retry logic ✗]
```

## Layer 3: In-Process gRPC TestServer (Recommended)

This is the **primary and recommended** approach. It works in exactly the same way as `FakeCosmosHandler` in the CosmosDB emulator — intercept at the transport layer, let the real SDK handle its internal types.

```csharp
// In your test setup / WebApplicationFactory
services.UseInMemoryBigtable(options =>
{
    options.AddTable("my-table", new[] { "cf1", "cf2" });
});
```

Under the hood:
1. An ASP.NET Core `TestServer` hosts a gRPC service (`BigtableGrpcService`)
2. The service is backed by `InMemoryBigtableStore` (pure-memory row storage)
3. A real `BigtableClient` is created via `BigtableClientBuilder` with a `CallInvoker` pointing at the TestServer
4. The real SDK's `BigtableClientImpl` handles all the complex internal logic:
   - **Row assembly**: CellChunk → Row state machine (internal `RowAsyncEnumerator`)
   - **ReadRows retry-with-resume**: Reconnects on `Unavailable`/`Aborted`
   - **MutateRows per-entry retry**: Retries only failed entries
   - **AppProfileId propagation**: Auto-applied to every request

**No port allocation needed** — the TestServer uses pure in-memory HTTP.

## Layer 1: InMemoryBigtableClient (Lightweight)

For quick unit tests where you only need `MutateRow`, `CheckAndMutateRow`, `ReadModifyWriteRow`, or `ReadRow` (single row).

```csharp
var store = new InMemoryBigtableStore();
store.CreateTable("my-table", new[] { "cf1", "cf2" });
var client = new InMemoryBigtableClient(store, "my-project", "my-instance");

// Works fine:
await client.MutateRowAsync(table, "row1", Mutations.SetCell("cf1", "col", "value"));

// BROKEN - ReadRowsStream has internal constructor:
// await foreach (var row in client.ReadRows(...)) { ... }
```

**Known limitation**: `ReadRows()` returns `ReadRowsStream`, which has an `internal` constructor in the Google SDK. Layer 1 cannot create this type, so streaming reads are not supported.

## When to Use Each

| Scenario | Recommended Layer |
|----------|------------------|
| Full integration tests | **Layer 3** |
| Testing mutation logic only | Layer 1 or **Layer 3** |
| Testing ReadRows / streaming | **Layer 3** (only option) |
| Testing retry behavior | **Layer 3** |
| Fault injection testing | **Layer 3** |
| Quick unit test, no ReadRows | Layer 1 |
| CI parity with Go emulator | **Layer 3** |
