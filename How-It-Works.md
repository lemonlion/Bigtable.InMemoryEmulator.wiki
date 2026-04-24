# How It Works

## Architecture Overview

The Bigtable.InMemoryEmulator works by hosting an **in-process gRPC server** that implements the `Bigtable.BigtableBase` gRPC service. A real `BigtableClient` (from the Google Cloud .NET SDK) is created with a `GrpcChannel` pointing at an ASP.NET Core `TestServer` — so the entire real SDK pipeline is exercised, including row assembly, retry logic, and streaming.

```
Your Production Code
        │
        ▼
  BigtableClient (real SDK)
        │
        ▼
  BigtableClientImpl (real SDK internal)
   ├── Row assembly (CellChunk → Row)
   ├── ReadRows retry-with-resume
   ├── MutateRows per-entry retry
   └── AppProfileId propagation
        │
        ▼
  GrpcChannel → ASP.NET TestServer (in-process, no TCP)
        │
        ▼
  BigtableGrpcService (our gRPC service)
        │
        ▼
  InMemoryBigtableStore (in-memory storage)
```

## Why gRPC Instead of Subclassing?

The Google Cloud Bigtable .NET SDK has several **`internal` and `sealed`** types that cannot be extended:

| Type | Issue |
|------|-------|
| `ReadRowsStream` | **`internal` constructor** — cannot be created from outside the assembly |
| `RowAsyncEnumerator` | **`internal sealed`** — the CellChunk → Row state machine is inaccessible |
| `BigtableReadRowsRequestManager` | **`internal`** — retry-with-resume logic |
| `BigtableClientImpl` | **`sealed`** — cannot extend it |

If we simply subclassed `BigtableClient` (Layer 1), we'd have no way to return a valid `ReadRowsStream` — the most important operation would be broken.

By going through the gRPC service, the real `BigtableClientImpl` creates the real `ReadRowsStream` internally — exactly like how `FakeCosmosHandler` in the CosmosDB emulator lets the real SDK create the real `FeedIterator`.

## Zero Production Code Changes

Your production code just injects `BigtableClient`:

```csharp
public class MyService
{
    private readonly BigtableClient _client;
    public MyService(BigtableClient client) => _client = client;
}
```

In tests, you replace the `BigtableClient` registration with one backed by the in-process gRPC server. No interfaces to define, no abstractions to create.

## Performance

- **Instant startup** — no Docker, no network, no gRPC port allocation
- **Sub-millisecond per operation** — thousands of test operations are trivial
- **Thread-safe** — concurrent tests writing to the same store work correctly
- The in-process `TestServer` uses pure in-memory HTTP, so there's zero collision risk in parallel CI

## Comparison with CosmosDB.InMemoryEmulator

This project follows the same architectural pattern as [CosmosDB.InMemoryEmulator](https://github.com/lemonlion/CosmosDB.InMemoryEmulator):

| CosmosDB | Bigtable |
|----------|----------|
| `FakeCosmosHandler` (HTTP handler) | `BigtableGrpcService` (gRPC service) |
| `InMemoryContainer` (JSON documents) | `InMemoryBigtableStore` (byte-oriented rows) |
| `.ToFeedIterator()` internal ctor problem | `ReadRowsStream` internal ctor problem |
| `HttpMessageHandler` injection | `GrpcChannel` via `TestServer` |
| HTTP REST API | gRPC (HTTP/2) |

The solution is the same: intercept at the transport layer, let the real SDK handle its internal types.
