# How Does ReadRowsStream Work?

## The Problem

The Google Cloud Bigtable .NET SDK has several types with **`internal` or `sealed`** visibility that cannot be constructed or extended from outside the assembly:

| Type | Visibility | Issue |
|------|-----------|-------|
| `ReadRowsStream` | `internal` constructor | Cannot be instantiated outside the SDK |
| `RowAsyncEnumerator` | `internal sealed` | The CellChunk → Row state machine |
| `BigtableReadRowsRequestManager` | `internal` | Retry-with-resume logic |
| `BigtableClientImpl` | `sealed` | Cannot be subclassed |

This means if you try to subclass `BigtableClient` and override `ReadRows()`, you have **no way to return a valid `ReadRowsStream`**. This is the single most important operation in Bigtable, and it's broken for simple subclassing.

This is exactly the same problem as `.ToFeedIterator()` in the CosmosDB SDK, which returns `FeedIterator` with an **`internal` constructor**.

## The Solution: In-Process gRPC

Instead of trying to construct SDK-internal types, we **intercept at the transport layer**:

```
Your Test Code
      │
      ▼
BigtableClient (real SDK)
      │  ← real BigtableClientImpl handles:
      │     • CellChunk → Row assembly (RowAsyncEnumerator)
      │     • ReadRows retry-with-resume
      │     • MutateRows per-entry retry
      │     • AppProfileId propagation
      ▼
GrpcChannel → ASP.NET TestServer (in-memory, no TCP)
      │
      ▼
BigtableGrpcService (our code)
      │
      ▼
InMemoryBigtableStore (our code)
```

Because the real `BigtableClientImpl` sits between your code and our gRPC service, it constructs `ReadRowsStream` internally — using its own `internal` constructor. We never need to touch it.

## How ASP.NET TestServer Works

The `TestServer` is a fully in-memory HTTP server with zero TCP overhead:

```csharp
var builder = WebApplication.CreateBuilder();
builder.WebHost.UseTestServer();
builder.Services.AddGrpc();
builder.Services.AddSingleton<InMemoryBigtableStore>();

var app = builder.Build();
app.MapGrpcService<BigtableGrpcService>();
await app.StartAsync();

// Get the in-memory HTTP handler
var handler = app.GetTestServer().CreateHandler();

// Create a GrpcChannel pointing at the in-memory handler
var channel = GrpcChannel.ForAddress("http://localhost", new GrpcChannelOptions
{
    HttpHandler = new ResponseVersionHandler(handler)
});

// Create a real BigtableClient using this channel
var client = new BigtableClientBuilder
{
    CallInvoker = channel.CreateCallInvoker()
}.Build();
```

The `ResponseVersionHandler` is a thin wrapper that adjusts the HTTP response version for gRPC compatibility:

```csharp
// gRPC requires HTTP/2 responses, but TestServer sends HTTP/1.1
internal class ResponseVersionHandler : DelegatingHandler
{
    public ResponseVersionHandler(HttpMessageHandler inner) : base(inner) { }

    protected override async Task<HttpResponseMessage> SendAsync(
        HttpRequestMessage request, CancellationToken ct)
    {
        var response = await base.SendAsync(request, ct);
        response.Version = request.Version;
        return response;
    }
}
```

## Key Benefits

- **No TCP port allocation** — zero collision risk in parallel CI
- **Sub-millisecond per call** — pure in-memory HTTP
- **Full SDK fidelity** — every internal retry, row assembly, and timeout mechanism is exercised
- **Zero production code changes** — your code just injects `BigtableClient`

## Comparison with CosmosDB Emulator

| CosmosDB | Bigtable | Purpose |
|----------|----------|---------|
| `FakeCosmosHandler` (HTTP handler) | `BigtableGrpcService` (gRPC service) | Transport interception |
| `HttpClient(handler)` | `GrpcChannel.ForAddress(..., httpHandler)` | SDK injection point |
| `FeedIterator` internal ctor | `ReadRowsStream` internal ctor | The problem being solved |
| `CosmosClient(httpClientFactory)` | `BigtableClientBuilder { CallInvoker }` | Client construction |

The architectural pattern is identical — only the protocol differs (HTTP REST vs gRPC).
