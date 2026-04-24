# Known Limitations

## Regex Engine

- Bigtable uses Google's **RE2** regex engine. The in-memory emulator approximates this with .NET `Regex`.
- **99%+ pattern compatibility** — most patterns work identically.
- **`\C`** (match any byte, byte-at-a-time) is not supported in .NET.
- RE2 does **not** support backreferences (`\1`), lookahead (`(?=...)`), or lookbehind (`(?<=...)`). .NET does. If you use these in tests, they will work in-memory but fail in production.

## Go Emulator Gaps

The Google Go emulator (`gcloud beta emulators bigtable start`) does not support:

| Feature | Go Emulator Behavior | In-Memory Behavior |
|---------|---------------------|-------------------|
| `ExecuteQuery` (GoogleSQL) | `UNIMPLEMENTED` | Fully supported |
| `ReadChangeStream` | **Panics** | Fully supported |
| Sink filter | Not supported | Supported |
| Interleave filter | Has `TODO: is this correct?` in source | Fully supported |
| Authorized views | Not supported | Not supported |
| Aggregation cells | Varies by version | Supported (Sum/Min/Max) |

Tests for these features are tagged `InMemoryOnly` to skip Go emulator runs.

## Missing Features (Not Simulated)

| Feature | Status | Notes |
|---------|--------|-------|
| **Instance/Cluster admin** | Not implemented | Out of scope — use table admin only |
| **IAM / Auth enforcement** | Not enforced | All operations succeed without auth |
| **RU throttling / Quotas** | Not simulated | No rate limiting or quota enforcement |
| **Replication** | Not simulated | Always single-cluster strong consistency |
| **Compaction** | Not simulated | GC rules are applied eagerly or as read-time filter |
| **Hot-spotting / Tablet splitting** | Not simulated | Single in-memory "tablet" per table |
| **Analytical store** | Not implemented | |
| **Backups** | Not implemented | |
| **Snapshots** | Not implemented | |
| **Authorized views** | Not implemented | Future consideration |
| **Materialized views** | Not implemented | `UNIMPLEMENTED` status returned |
| **HBase shell compatibility** | Not implemented | Out of scope |
| **HyperLogLogPlusPlusUniqueCount** | Partial | Admin API supports creating aggregate families; AddToCell/MergeToCell still `UNIMPLEMENTED` |

## Behavioral Differences

### Condition Filter Atomicity

Per the API docs: "The predicate filter does not execute atomically with the true and false filters, which may lead to inconsistent or unexpected results."

The in-memory implementation is **fully atomic** — predicate evaluation and filter application happen as a single operation. This favors correctness but means you can't test for the race conditions that may occur in production.

### GC Rule Timing

- **Production**: GC happens asynchronously during compaction. Cells may be visible after their MaxAge expires, until the next compaction.
- **In-memory**: GC is applied eagerly on write (when a new cell pushes past MaxVersions) and as a read-time filter (for MaxAge). Cells are never visible past their expiry.

### Continuation Tokens

- **Production**: Opaque JSON tokens with internal Bigtable-specific fields
- **In-memory**: Simple position markers (integers or similar)
- Tokens from one target are **not compatible** with another

### ReadRows Request Stats

- **Production**: `ReadIterationStats` reflects real work done (cells scanned, returned, etc.)
- **In-memory**: Stats are tracked and reported accurately for the in-memory store, but represent different performance characteristics

### Error Messages

gRPC error **status codes** match production (e.g., `INVALID_ARGUMENT`, `NOT_FOUND`). Error **messages** (detail strings) may differ in wording.

## Concurrency Caveats

- `MutateRows` (bulk) entries are processed **sequentially** in the in-memory store. Production processes them with more parallelism at the tablet level.
- `CheckAndMutateRow` holds a row lock during predicate evaluation + mutation. Production implements this at the tablet level with different internal locking.
- Multi-row writes are **not transactional** — same as production (Bigtable has no cross-row transactions).

## Documentation Requirements

When you discover a new limitation or behavioral difference:

1. Add it to this page
2. If it's a Go emulator divergence, add a `[Trait(TestTraits.Target, TestTraits.KnownDivergence)]` test
3. If it's a feature gap, add to the [Features](Features) page with the appropriate status icon
