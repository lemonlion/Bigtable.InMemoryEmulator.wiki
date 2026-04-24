# GoogleSQL Queries

Bigtable supports a subset of GoogleSQL for querying data via the `ExecuteQuery` RPC. The in-memory emulator implements a GoogleSQL parser built with [Superpower](https://github.com/datalust/superpower) parser combinators.

> **Note**: The Go emulator returns `UNIMPLEMENTED` for `ExecuteQuery`. GoogleSQL tests run against in-memory and real GCP Bigtable only.

## Clauses

### SELECT

```sql
SELECT _key, cf1['name'], cf1['email']
FROM my_table
```

- `_key` is a pseudo-column for the row key
- Column families are accessed as MAP types: `family['qualifier']`
- `SELECT *` returns all families as MAP columns plus `_key`

### WHERE

```sql
SELECT _key, cf1['name']
FROM my_table
WHERE _key >= b'user-001' AND _key < b'user-100'
```

- Standard comparison operators: `=`, `!=`, `<`, `>`, `<=`, `>=`
- Logical operators: `AND`, `OR`, `NOT`
- `BETWEEN`, `IN`, `IS NULL`, `IS NOT NULL`
- `LIKE` with `%` and `_` wildcards

### GROUP BY / HAVING

```sql
SELECT cf1['region'], COUNT(*) as cnt
FROM my_table
GROUP BY cf1['region']
HAVING COUNT(*) > 10
```

### ORDER BY

```sql
SELECT _key, cf1['name']
FROM my_table
ORDER BY _key ASC
```

> In standard (non-pipe) syntax, only `ORDER BY _key ASC` is supported. For arbitrary ordering, use pipe syntax.

### LIMIT / OFFSET

```sql
SELECT _key, cf1['name']
FROM my_table
LIMIT 100
OFFSET 50
```

## Pipe Syntax

GoogleSQL's pipe syntax uses `|>` to chain transformations sequentially:

```sql
FROM my_table
|> WHERE _key >= b'user-001'
|> EXTEND CAST(cf1['name'] AS STRING) AS name
|> WHERE name LIKE '%Alice%'
|> ORDER BY name ASC
|> LIMIT 10
```

### Pipe Operators

| Operator | Description |
|----------|-------------|
| `WHERE` | Filter rows |
| `SELECT` | Project columns |
| `EXTEND` | Add computed columns |
| `SET` | Replace column values |
| `DROP` | Remove columns |
| `RENAME` | Rename columns |
| `ORDER BY` | Sort rows |
| `LIMIT` | Truncate result set |
| `AGGREGATE` | Group and aggregate |

## MAP Subscript

Column families in Bigtable SQL are typed as `MAP<BYTES, BYTES>`. Access individual columns with subscript notation:

```sql
-- Access a column (returns BYTES)
cf1['name']

-- Cast to a usable type
CAST(cf1['name'] AS STRING)
CAST(cf1['age'] AS INT64)
```

## CAST / SAFE_CAST

Type conversions are pervasive in Bigtable SQL because cells are stored as bytes:

```sql
-- CAST throws on conversion failure
CAST(cf1['age'] AS INT64)

-- SAFE_CAST returns NULL on failure
SAFE_CAST(cf1['age'] AS INT64)
```

| Target Type | Description |
|-------------|-------------|
| `STRING` | UTF-8 decode |
| `BYTES` | Raw bytes |
| `INT64` | 8-byte big-endian integer |
| `FLOAT64` | 8-byte IEEE 754 |
| `BOOL` | Boolean |
| `TIMESTAMP` | Microsecond timestamp |

## Built-in Functions

### String Functions

| Function | Description |
|----------|-------------|
| `CONCAT(s1, s2, ...)` | Concatenate strings |
| `LENGTH(s)` | String length |
| `LOWER(s)` | Lowercase |
| `UPPER(s)` | Uppercase |
| `TRIM(s)` | Strip whitespace |
| `LTRIM(s)` / `RTRIM(s)` | Left/right trim |
| `SUBSTR(s, pos, len)` | Substring |
| `REPLACE(s, old, new)` | String replacement |
| `REVERSE(s)` | Reverse string |
| `LPAD(s, len, pad)` / `RPAD(s, len, pad)` | Pad string |
| `LEFT(s, n)` / `RIGHT(s, n)` | First/last N characters |
| `STARTS_WITH(s, prefix)` | Prefix check |
| `ENDS_WITH(s, suffix)` | Suffix check |
| `STRPOS(s, sub)` / `INSTR(s, sub)` | Find substring position |
| `REGEXP_CONTAINS(s, pattern)` | Regex match test |
| `REGEXP_EXTRACT(s, pattern)` | First regex match |
| `REGEXP_EXTRACT_ALL(s, pattern)` | All regex matches |
| `REGEXP_REPLACE(s, pattern, replacement)` | Regex replace |
| `REGEXP_INSTR(s, pattern)` | Position of regex match |

### Math Functions

| Function | Description |
|----------|-------------|
| `ABS(x)` | Absolute value |
| `CEIL(x)` / `CEILING(x)` | Ceiling |
| `FLOOR(x)` | Floor |
| `ROUND(x, d)` | Round to d decimal places |
| `TRUNC(x, d)` | Truncate to d decimal places |
| `SIGN(x)` | Sign (-1, 0, 1) |
| `SQRT(x)` | Square root |
| `POWER(x, y)` / `POW(x, y)` | Exponentiation |
| `EXP(x)` | e^x |
| `LOG(x)` / `LN(x)` | Natural logarithm |
| `LOG10(x)` | Base-10 logarithm |
| `LOG(x, base)` | Logarithm with base |
| `MOD(x, y)` | Modulo |
| `GREATEST(a, b, ...)` | Maximum of values |
| `LEAST(a, b, ...)` | Minimum of values |
| `SIN`, `COS`, `TAN`, `ASIN`, `ACOS`, `ATAN`, `ATAN2` | Trigonometric |

### Aggregate Functions

| Function | Description |
|----------|-------------|
| `COUNT(*)` / `COUNT(expr)` | Count rows/non-null values |
| `SUM(expr)` | Sum |
| `AVG(expr)` | Average |
| `MIN(expr)` | Minimum |
| `MAX(expr)` | Maximum |
| `APPROX_COUNT_DISTINCT(expr)` | Approximate distinct count |

### Window Functions

| Function | Description |
|----------|-------------|
| `ROW_NUMBER()` | Sequential row number |
| `RANK()` | Rank with gaps |
| `DENSE_RANK()` | Rank without gaps |
| `NTILE(n)` | Divide into n buckets |
| `LAG(expr, offset)` | Previous row value |
| `LEAD(expr, offset)` | Next row value |
| `FIRST_VALUE(expr)` | First value in window |
| `LAST_VALUE(expr)` | Last value in window |
| `NTH_VALUE(expr, n)` | Nth value in window |

Window functions require an `OVER` clause:

```sql
FROM my_table
|> EXTEND ROW_NUMBER() OVER (ORDER BY _key) AS row_num
```

### Conversion Functions

| Function | Description |
|----------|-------------|
| `CAST(expr AS type)` | Type conversion (throws on error) |
| `SAFE_CAST(expr AS type)` | Type conversion (returns NULL on error) |
| `FROM_BASE64(s)` | Base64 decode |
| `TO_BASE64(b)` | Base64 encode |
| `FROM_HEX(s)` | Hex decode |
| `TO_HEX(b)` | Hex encode |
| `CODE_POINTS_TO_BYTES(arr)` | Code points to bytes |

### Array Functions

| Function | Description |
|----------|-------------|
| `ARRAY_LENGTH(arr)` | Array length |
| `ARRAY_CONCAT(a1, a2)` | Concatenate arrays |
| `ARRAY_FILTER(arr, lambda)` | Filter array elements |
| `ARRAY_TRANSFORM(arr, lambda)` | Transform array elements |
| `GENERATE_ARRAY(start, end, step)` | Generate integer array |

### Map Functions

| Function | Description |
|----------|-------------|
| `MAP_CONTAINS_KEY(map, key)` | Check if key exists |
| `MAP_EMPTY(map)` | Check if map is empty |
| `MAP_ENTRIES(map)` | Get all entries |
| `MAP_KEYS(map)` | Get all keys |
| `MAP_VALUES(map)` | Get all values |

## Parameterized Queries

Use `@paramName` for parameter substitution:

```csharp
var request = new ExecuteQueryRequest
{
    Query = "SELECT _key, cf1['name'] FROM my_table WHERE _key = @rowKey",
    Params = { { "rowKey", new Type { BytesType = new Google.Cloud.Bigtable.V2.Type.Types.Bytes() } } },
    // ... param values
};
```

## Byte Literals

Use `b'...'` or `b"..."` for byte string literals:

```sql
WHERE _key >= b'user-001' AND _key < b'user-999'
```
