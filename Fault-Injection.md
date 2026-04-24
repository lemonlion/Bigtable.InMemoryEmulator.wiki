# Fault Injection

Fault injection allows you to simulate gRPC errors for testing retry logic, error handling, and resilience patterns. This feature is only available with **Layer 3** (in-process gRPC TestServer).

## Overview

The `SetFaultInjector` API lets you configure a delegate that intercepts gRPC calls and optionally throws `RpcException` with a specified status code.

```csharp
using var bigtable = InMemoryBigtable.Create("my-table", new[] { "cf1" });

// Simulate UNAVAILABLE on every ReadRows call
bigtable.SetFaultInjector(context =>
{
    if (context.Method == "ReadRows")
        throw new RpcException(new Status(StatusCode.Unavailable, "Service unavailable"));
});
```

## FaultInjector Context

The fault injector delegate receives a context object with information about the incoming request:

| Property | Type | Description |
|----------|------|-------------|
| `Method` | `string` | The gRPC method name (e.g., `ReadRows`, `MutateRow`) |
| `TableName` | `string?` | The target table name, if applicable |
| `CallCount` | `int` | Number of calls to this method (for intermittent faults) |

## Common Patterns

### Simulate Transient Errors

```csharp
int callCount = 0;
bigtable.SetFaultInjector(context =>
{
    if (context.Method == "MutateRow" && Interlocked.Increment(ref callCount) <= 2)
        throw new RpcException(new Status(StatusCode.Unavailable, "Transient failure"));
});

// First two calls fail, third succeeds
// Tests that your retry logic works correctly
```

### Simulate Deadline Exceeded

```csharp
bigtable.SetFaultInjector(context =>
{
    if (context.Method == "ReadRows")
        throw new RpcException(new Status(StatusCode.DeadlineExceeded, "Deadline exceeded"));
});
```

### Simulate Resource Exhaustion

```csharp
bigtable.SetFaultInjector(context =>
{
    if (context.Method == "MutateRows")
        throw new RpcException(new Status(StatusCode.ResourceExhausted, "Quota exceeded"));
});
```

### Per-Table Targeting

```csharp
bigtable.SetFaultInjector(context =>
{
    if (context.TableName == "my-table" && context.Method == "ReadRows")
        throw new RpcException(new Status(StatusCode.Unavailable, "Table unavailable"));
});
```

### Clear Fault Injector

```csharp
bigtable.SetFaultInjector(null);
```

## Useful gRPC Status Codes

| Status Code | Use Case |
|-------------|----------|
| `Unavailable` | Service temporarily down, triggers retry |
| `DeadlineExceeded` | Request timeout |
| `ResourceExhausted` | Quota/rate limiting |
| `Aborted` | Transaction conflict, triggers retry for ReadRows |
| `Internal` | Internal server error |
| `PermissionDenied` | Auth failure |
| `NotFound` | Table/resource not found |

## Limitations

- Fault injection is only available with Layer 3 (in-process gRPC TestServer)
- Layer 1 (`InMemoryBigtableClient`) does not support fault injection
- The fault injector runs synchronously before the actual operation
- Faults injected at the gRPC level are subject to the SDK's built-in retry logic
