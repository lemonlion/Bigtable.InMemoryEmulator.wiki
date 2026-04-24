# RowFilter Reference

RowFilters are the primary query mechanism in Bigtable. They operate on a **stream of cells** within each row, independently testing each cell against the filter criteria.

## Leaf Filters

### RowKeyRegexFilter

Matches rows whose key matches the given RE2 regex (applied to the raw bytes).

```csharp
var filter = RowFilters.RowKeyRegex("user-.*");
```

### FamilyNameRegexFilter

Matches cells whose column family name matches the RE2 regex.

```csharp
var filter = RowFilters.FamilyNameRegex("profile|settings");
```

### ColumnQualifierRegexFilter

Matches cells whose column qualifier matches the RE2 regex (applied to raw bytes).

```csharp
var filter = RowFilters.ColumnQualifierRegex("name|email");
```

### ColumnRangeFilter

Matches cells whose column qualifier falls within the specified range within a single family.

```csharp
var filter = RowFilters.ColumnRange(
    ColumnRange.ClosedOpen("family", "col_a", "col_z"));
```

| Bound Type | Description |
|-----------|-------------|
| `ClosedOpen(family, start, end)` | `start <= qualifier < end` |
| `ClosedClosed(family, start, end)` | `start <= qualifier <= end` |
| `OpenOpen(family, start, end)` | `start < qualifier < end` |
| `OpenClosed(family, start, end)` | `start < qualifier <= end` |
| Unset start | From beginning |
| Unset end | To end |

### ValueRegexFilter

Matches cells whose value matches the RE2 regex.

```csharp
var filter = RowFilters.ValueRegex("Alice|Bob");
```

### ValueRangeFilter

Matches cells whose value falls within the specified byte range.

```csharp
var filter = RowFilters.ValueRange(
    ValueRange.ClosedOpen("start_value", "end_value"));
```

### TimestampRangeFilter

Matches cells whose timestamp (in microseconds) falls within the range `[start, end)`.

```csharp
var filter = RowFilters.TimestampRange(
    startTimestamp, endTimestamp);
```

- Timestamps must be microsecond-aligned to millisecond boundaries (i.e., `timestamp_micros % 1000 == 0`)
- Start is inclusive, end is exclusive

### CellsPerColumnLimitFilter

Returns the first N cells (by descending timestamp) for each column within each family.

```csharp
var filter = RowFilters.CellsPerColumnLimit(3);
```

### CellsPerRowLimitFilter

Returns the first N cells in the row (ordered by family, then qualifier, then descending timestamp).

```csharp
var filter = RowFilters.CellsPerRowLimit(10);
```

### CellsPerRowOffsetFilter

Skips the first N cells in the row, then returns all remaining cells.

```csharp
var filter = RowFilters.CellsPerRowOffset(5);
```

### RowSampleFilter

Randomly includes rows with the given probability (0.0 to 1.0).

```csharp
var filter = RowFilters.RowSample(0.1); // ~10% of rows
```

### PassAllFilter

Matches all cells — passes everything through unchanged.

```csharp
var filter = RowFilters.PassAllFilter();
```

### BlockAllFilter

Matches no cells — blocks everything.

```csharp
var filter = RowFilters.BlockAllFilter();
```

### StripValueTransformer

Passes all cells through but replaces their values with empty bytes. Useful for counting cells without transferring values.

```csharp
var filter = RowFilters.StripValueTransformer();
```

### ApplyLabelTransformer

Adds a string label to all cells passing through this filter. Labels appear in `CellChunk.labels[]`.

```csharp
var filter = RowFilters.ApplyLabelTransformer("matched");
```

**Constraints:**
- Label must be ≤ 15 characters
- Label must match `[a-z0-9\-]+`
- A `Chain` may have **at most one** sub-filter containing `ApplyLabelTransformer`
- An `Interleave` may have multiple (they apply to separate copies of the cell stream)

### Sink

Outputs all cells directly to the final output, bypassing any parent filters. Used for introspection.

```csharp
var filter = RowFilters.Sink();
```

> **Note**: The Go emulator does NOT support the Sink filter. Tests using Sink are tagged `InMemoryOnly`.

## Composite Filters

### Chain

Applies filters sequentially — the output of one filter becomes the input of the next.

```csharp
var filter = RowFilters.Chain(
    RowFilters.FamilyNameRegex("profile"),
    RowFilters.ColumnQualifierRegex("name"),
    RowFilters.CellsPerColumnLimit(1));
```

```
Input cells → Filter 1 → Filter 2 → Filter 3 → Output cells
```

The chain narrows the cell stream at each step. If any filter outputs zero cells, the chain produces zero cells for that row.

### Interleave

Applies each sub-filter to a **copy** of the input cells, then merges (unions) the results. Duplicate cells are preserved.

```csharp
var filter = RowFilters.Interleave(
    RowFilters.FamilyNameRegex("profile"),
    RowFilters.FamilyNameRegex("settings"));
```

```
              ┌→ Filter 1 →┐
Input cells ──┤             ├── Merge → Output cells
              └→ Filter 2 →┘
```

### Condition

If the predicate filter matches any cells in the row, apply the true filter; otherwise apply the false filter.

```csharp
var filter = RowFilters.Condition(
    predicateFilter: RowFilters.ValueRegex("premium"),
    trueFilter: RowFilters.PassAllFilter(),
    falseFilter: RowFilters.BlockAllFilter());
```

> **Atomicity caveat**: Per the API docs, "The predicate filter does not execute atomically with the true and false filters, which may lead to inconsistent or unexpected results." The in-memory implementation is fully atomic (simpler). This is a documented known behavioral difference that favors correctness.

## Filter Semantics

### Cell Stream Model

Filters operate on a **stream of cells**, not on whole rows. Each cell is independently evaluated. A row is included in results if it has at least one cell after filtering.

The cell stream within a row is ordered:
1. **Family**: unspecified order
2. **Qualifier**: ascending within each family
3. **Timestamp**: descending within each (family, qualifier)

### Filter Nesting Limits

- **Maximum depth**: 20 levels of filter nesting
- **Maximum serialized size**: 20,480 bytes
- Exceeding either limit returns `INVALID_ARGUMENT`

### RE2 Regex Approximation

Bigtable uses Google's RE2 regex engine. The in-memory emulator approximates this with .NET `Regex`, which covers 99%+ of patterns. Known differences:

- `\C` (match any byte, including newline byte-at-a-time) is not supported in .NET
- RE2 does not support backreferences or lookahead/lookbehind

If you encounter a regex that works in production but not in the emulator (or vice versa), please open an issue.
