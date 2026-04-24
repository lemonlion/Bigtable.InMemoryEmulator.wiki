# Troubleshooting

## Common Issues

### Empty ReadRows Results

**Symptom**: `ReadRows` returns no rows even though data exists.

**Possible causes**:
1. **Column family mismatch**: The family name in your query doesn't match what was used when writing. Family names are case-sensitive.
2. **Row key mismatch**: Row keys are bytes. Ensure consistent encoding (UTF-8) between writes and reads.
3. **RowRange bounds**: Check your `start_key_closed` / `end_key_open` values. Remember that end is exclusive.
4. **RowFilter too restrictive**: A `Chain` of filters narrows at each step. If any filter produces zero cells, the row is excluded.

### INVALID_ARGUMENT on MutateRow

**Symptom**: `RpcException` with `StatusCode.InvalidArgument`.

**Possible causes**:
1. **Empty row key**: Row key must be 1–4096 bytes.
2. **Timestamp not aligned**: `SetCell.timestamp_micros` must be divisible by 1000 (millisecond-aligned).
3. **Invalid family name**: Must match `[-_.a-zA-Z0-9]+` and be ≤ 64 characters.
4. **Family not registered**: The table was created without this column family.
5. **Mutations list empty**: Must contain at least one mutation.
6. **Too many mutations**: Maximum 100,000 per `MutateRow` request.

### NOT_FOUND Error

**Symptom**: `RpcException` with `StatusCode.NotFound`.

**Cause**: The table referenced in the request doesn't exist in the in-memory store.

**Fix**: Ensure you've registered the table:
```csharp
// Via builder
InMemoryBigtable.Create("my-table", new[] { "cf1" });

// Via DI
options.AddTable("my-table", new[] { "cf1" });
```

### ReadRowsStream Doesn't Work (Layer 1)

**Symptom**: `ReadRows()` throws or returns unusable results with `InMemoryBigtableClient`.

**Cause**: `ReadRowsStream` has an `internal` constructor in the Google SDK. Layer 1 cannot construct it.

**Fix**: Use Layer 3 (in-process gRPC TestServer). See [Choosing Your Approach](Choosing-Your-Approach).

### SetCell on Aggregate Family Rejected

**Symptom**: `INVALID_ARGUMENT` when using `SetCell` on a column family configured with aggregation.

**Cause**: Aggregate families only accept `AddToCell` / `MergeToCell` mutations, not `SetCell`.

**Fix**: Use `Mutations.AddToCell(...)` instead of `Mutations.SetCell(...)`.

### Change Feed Doesn't Fire

**Symptom**: `ReadChangeStream` returns no data.

**Possible causes**:
1. **start_time too late**: The `start_time` must be before the mutations you want to observe.
2. **Partition mismatch**: Ensure the partition key range covers the modified rows.
3. **Go emulator**: The Go emulator does **not** support `ReadChangeStream` (it panics). Use the in-memory emulator.

### State Import Clears Existing Data

**Symptom**: After `ImportState()`, previously written data is gone.

**Cause**: `ImportState()` is a **full replacement** — it clears all existing rows before importing.

**Fix**: This is by design. If you need to append data, use `MutateRowAsync()` instead.

### Serialization Issues with Byte Values

**Symptom**: Values look wrong after export/import or when comparing across emulators.

**Cause**: All values in Bigtable are raw bytes. The state persistence format uses base64 encoding.

**Fix**: Ensure consistent encoding:
```csharp
// Writing string values
Mutations.SetCell("cf1", "name", "Alice"); // UTF-8 encoded

// Reading back - you get ByteString, decode it
string value = cell.Value.ToStringUtf8();
```

### Filter Nesting Too Deep

**Symptom**: `INVALID_ARGUMENT` with filter-related error.

**Cause**: RowFilter nesting exceeds the maximum depth of 20, or the serialized filter exceeds 20,480 bytes.

**Fix**: Simplify your filter tree. Consider using fewer nested Chain/Interleave/Condition combinations.

## Getting Help

If your issue isn't listed here:
1. Check the [Known Limitations](Known-Limitations) page
2. Search existing [GitHub Issues](https://github.com/your-org/Bigtable.InMemoryEmulator/issues)
3. Open a new issue with:
   - The operation that fails
   - The error message / status code
   - A minimal reproduction (code snippet)
   - Whether it works against the Go emulator or real GCP
