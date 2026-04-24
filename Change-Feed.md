# Change Feed (ReadChangeStream)

The in-memory emulator supports Bigtable's `ReadChangeStream` RPC for observing mutations as they happen.

> **Note**: The Go emulator does **NOT** support `ReadChangeStream` (it panics). Change feed tests are tagged `InMemoryOnly` or `GcpOnly`.

## Overview

`ReadChangeStream` is a server-streaming RPC that returns a stream of mutation events. Every write to the in-memory store is recorded in an append-only mutation log, which the change stream reads from.

## Message Types

### DataChange

Reports a mutation to a row.

| Field | Type | Description |
|-------|------|-------------|
| `type` | enum | `USER` (client write), `GARBAGE_COLLECTION` (GC rule eviction), `CONTINUATION` |
| `row_key` | `ByteString` | The affected row key |
| `commit_timestamp` | `Timestamp` | When the mutation was committed |
| `tiebreaker` | `int32` | Disambiguates mutations at the same timestamp |
| `chunks` | `MutationChunk[]` | The actual mutations (SetCell values, deletes) |
| `done` | `bool` | `true` on the last DataChange for this logical entry |
| `token` | `string` | Continuation token for resuming |
| `estimated_low_watermark` | `Timestamp` | All mutations before this time have been delivered |

### Heartbeat

Sent periodically when the stream is idle, to confirm the connection is alive.

| Field | Type | Description |
|-------|------|-------------|
| `continuation_token` | `StreamContinuationToken` | Current position for resuming |
| `estimated_low_watermark` | `Timestamp` | All mutations before this time have been delivered |

The heartbeat interval is configurable via `heartbeat_duration` in the request (default: 5 seconds).

### CloseStream

Signals the end of the stream for a partition (e.g., due to split/merge).

| Field | Type | Description |
|-------|------|-------------|
| `status` | `Status` | Reason for closing |
| `continuation_tokens` | `StreamContinuationToken[]` | Resume tokens for new partitions |
| `new_partitions` | `StreamPartition[]` | New partition key ranges |

## Request Fields

| Field | Description |
|-------|-------------|
| `start_time` | Start reading from this timestamp (inclusive) |
| `end_time` | Stop when all mutations past this time are delivered (stream ends with OK) |
| `continuation_tokens` | Resume from a previous checkpoint |
| `heartbeat_duration` | How often to send heartbeats when idle |
| `partition` | Key range to observe (default: entire table) |

## Usage Example

```csharp
// Start watching for changes
var request = new ReadChangeStreamRequest
{
    TableName = tableName.ToString(),
    Partition = new StreamPartition
    {
        RowRange = new RowRange
        {
            StartKeyClosed = ByteString.CopyFromUtf8(""),
            EndKeyOpen = ByteString.Empty
        }
    },
    StartTime = Timestamp.FromDateTimeOffset(DateTimeOffset.UtcNow)
};

using var stream = bigtableClient.ReadChangeStream(request);
await foreach (var response in stream.GetAsyncEnumerator())
{
    if (response.DataChange != null)
    {
        Console.WriteLine($"Row {response.DataChange.RowKey} changed");
    }
    else if (response.Heartbeat != null)
    {
        // Save checkpoint for resumability
        var token = response.Heartbeat.ContinuationToken;
    }
}
```

## Resuming a Stream

```csharp
// Resume from a saved token
var resumeRequest = new ReadChangeStreamRequest
{
    TableName = tableName.ToString(),
    ContinuationTokens = new StreamContinuationTokens
    {
        Tokens = { savedToken }
    }
};
```

## Partitions

For the in-memory emulator, there is a single partition covering the entire key space `["", "")`. Use `GenerateInitialChangeStreamPartitions` to get the initial partition set:

```csharp
var partitions = bigtableClient.GenerateInitialChangeStreamPartitions(tableName);
```

## Implementation Notes

- Mutations are recorded in an append-only log within `InMemoryBigtableStore`
- GC rule evictions generate `GARBAGE_COLLECTION` type DataChange entries
- Continuation tokens are opaque strings encoding position in the mutation log
- The partition model is simplified (single partition) since there's only one in-memory "tablet"
- Change feed history is **not persisted** across Export/Import — only current cell values
