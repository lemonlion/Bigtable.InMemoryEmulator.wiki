# Feature Comparison

## vs Go Emulator

The [Google Cloud Bigtable Go emulator](https://cloud.google.com/bigtable/docs/emulator) (`gcloud beta emulators bigtable start`) is the official local development tool from Google.

| Feature | In-Memory Emulator | Go Emulator |
|---------|-------------------|-------------|
| **Startup time** | Instant (in-process) | 1-3 seconds (Docker) |
| **Network** | None (in-memory HTTP) | localhost TCP |
| **Parallel test isolation** | Per-instance | Shared process (port collisions) |
| **CRUD (MutateRow, ReadRows)** | :white_check_mark: | :white_check_mark: |
| **All RowFilters** | :white_check_mark: | :white_check_mark: (Interleave has known TODO) |
| **Sink filter** | :white_check_mark: | :x: Not supported |
| **CheckAndMutateRow** | :white_check_mark: | :white_check_mark: |
| **ReadModifyWriteRow** | :white_check_mark: | :white_check_mark: |
| **GC Rules** | :white_check_mark: | :white_check_mark: (timing-sensitive) |
| **Table Admin** | :white_check_mark: | :white_check_mark: |
| **ExecuteQuery / GoogleSQL** | :white_check_mark: | :x: `UNIMPLEMENTED` |
| **ReadChangeStream** | :white_check_mark: | :x: Panics |
| **Aggregation cells** | :white_check_mark: | Varies by version |
| **Fault injection** | :white_check_mark: | :x: |
| **Request/query logging** | :white_check_mark: | :x: |
| **State persistence** | :white_check_mark: | :x: |
| **Authorized views** | :x: | :x: |
| **Backups / Snapshots** | :x: | :x: |
| **Instance/Cluster admin** | :x: | :x: |

### When to Use the Go Emulator

- **Parity validation**: Run the same tests against both to verify behavioral correctness
- **SDK compatibility**: Validate against the official emulator for production confidence
- **CI parity workflow**: Weekly automated comparison catching divergences

### When to Use the In-Memory Emulator

- **Speed**: Sub-millisecond per operation, no startup overhead
- **Isolation**: Each test gets its own instance, no shared state
- **Features**: GoogleSQL, change feed, fault injection, state persistence
- **CI**: Primary test runner for fast feedback

## vs Real GCP Bigtable

| Feature | In-Memory Emulator | Real GCP Bigtable |
|---------|-------------------|-------------------|
| **Latency** | Sub-millisecond | 4-10ms (network) |
| **Cost** | Free | Per-node + storage + network |
| **Isolation** | Per-instance | Per-table (shared infrastructure) |
| **Consistency** | Strong (always) | Strong (single-cluster) or eventual (multi-cluster) |
| **RU throttling** | No simulation | Real quota enforcement |
| **Row size limits** | Enforced (validation) | Enforced (server) |
| **IAM / Auth** | Not enforced | Fully enforced |
| **Replication** | Not simulated | Multi-cluster replication |
| **Compaction** | Not simulated | Background compaction |
| **Hot-spotting** | Not simulated | Real tablet splitting |
| **All RPCs** | :white_check_mark: | :white_check_mark: |
| **SDK retry logic** | :white_check_mark: Exercised (Layer 3) | :white_check_mark: |
| **Materialized views** | :x: | :white_check_mark: |
| **Authorized views** | :x: | :white_check_mark: |
| **Backups** | :x: | :white_check_mark: |

### Known Behavioral Differences

- **Condition filter atomicity**: The in-memory emulator evaluates condition filters atomically. Real Bigtable may not (per API docs: "does not execute atomically with the true and false filters").
- **GC timing**: The in-memory emulator applies GC eagerly on write and as read-time filter. Real Bigtable compacts asynchronously.
- **RE2 regex**: Approximated with .NET `Regex`. Covers 99%+ of patterns, but `\C` (byte-at-a-time) is not supported.
- **Continuation tokens**: Opaque position markers in the in-memory emulator. Real Bigtable uses different token formats.
- **Error messages**: gRPC error messages may differ in wording, but status codes match.

## vs Testcontainers

[Testcontainers](https://www.testcontainers.com/) can run the Go emulator in Docker.

| Feature | In-Memory Emulator | Testcontainers + Go Emulator |
|---------|-------------------|------------------------------|
| **Startup** | Instant | 3-10 seconds (Docker pull + start) |
| **Docker required** | No | Yes |
| **Windows support** | Full | Docker Desktop required |
| **CI overhead** | None | Docker-in-Docker or DinD service |
| **Instance isolation** | Per-test (free) | Per-container (costly) |
| **GoogleSQL** | :white_check_mark: | :x: (`UNIMPLEMENTED` in Go emulator) |
| **ReadChangeStream** | :white_check_mark: | :x: (Go emulator panics) |
| **Fault injection** | :white_check_mark: | :x: |
| **State persistence** | :white_check_mark: | :x: (ephemeral container) |

### Recommendation

Use the in-memory emulator as your primary test runner for speed and feature coverage. Use Testcontainers (or the Go emulator directly) in a separate CI parity job for validation against Google's implementation.
