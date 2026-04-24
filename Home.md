# Bigtable.InMemoryEmulator

A fully featured, in-process fake for the [Google Cloud Bigtable SDK for .NET](https://cloud.google.com/dotnet/docs/reference/Google.Cloud.Bigtable.V2/latest) — purpose-built for fast, reliable component and integration testing.

## Why?

| Problem | Solution |
|---------|----------|
| Go emulator is slow to start, missing features (no GoogleSQL, no ReadChangeStream) | In-process, instant startup, full feature set |
| Real GCP Bigtable requires network, auth, costs money | Runs entirely in memory, zero external dependencies |
| Repository abstraction layers miss bugs | Full SDK fidelity through gRPC interception |

## Quick Start

```csharp
using var bigtable = InMemoryBigtable.Create("my-table", new[] { "cf1", "cf2" });

await bigtable.Client.MutateRowAsync(
    bigtable.TableName("my-table"),
    "row1",
    Mutations.SetCell("cf1", "name", "Alice"));

var row = await bigtable.Client.ReadRowAsync(
    bigtable.TableName("my-table"),
    "row1");
```

## Features at a Glance

| Category | Features |
|----------|----------|
| **Mutations** | SetCell, DeleteFromColumn, DeleteFromFamily, DeleteFromRow, AddToCell, MergeToCell |
| **Atomic Operations** | CheckAndMutateRow, ReadModifyWriteRow |
| **Reading** | ReadRows (streaming, RowSet, RowRange, reverse), ReadRow, SampleRowKeys |
| **Filters** | 22+ RowFilter types including Chain, Interleave, Condition, regex, ranges, limits |
| **Queries** | GoogleSQL via ExecuteQuery — SELECT, WHERE, GROUP BY, pipe syntax, 100+ functions |
| **Change Feed** | ReadChangeStream with continuation tokens and resume semantics |
| **GC Rules** | MaxVersions, MaxAge, Intersection, Union with arbitrary nesting |
| **Admin** | CreateTable, DeleteTable, ModifyColumnFamilies, ListTables |
| **Testing** | Fault injection, state persistence, DI integration, RPC/query logging |

## Documentation

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Installation and first test |
| [Unit Testing](Unit-Testing) | Testing without DI |
| [Choosing Your Approach](Choosing-Your-Approach) | Layer 1 vs Layer 3 |
| [Setup Guide](Setup-Guide) | All DI patterns |
| [How Does ReadRowsStream Work?](How-Does-ReadRowsStream-Work) | Architecture deep-dive |
| [RowFilter Reference](RowFilter-Reference) | All 22+ filter types |
| [GoogleSQL Queries](GoogleSQL-Queries) | SQL query engine |
| [Seeding Data](Seeding-Data) | Populating tables for tests |
| [State Persistence](State-Persistence) | Export/import and auto-persist |
| [Change Feed](Change-Feed) | ReadChangeStream details |
| [Fault Injection](Fault-Injection) | Simulating gRPC errors |
| [Features](Features) | Complete feature list |
| [API Reference](API-Reference) | Class and method reference |
| [Feature Comparison](Feature-Comparison) | vs Go emulator, GCP, testcontainers |
| [Known Limitations](Known-Limitations) | Behavioral differences |
| [Troubleshooting](Troubleshooting) | Common issues and fixes |
| [CI Parity Testing](CI-Parity-Testing) | For contributors |

## Installation

```bash
dotnet add package Bigtable.InMemoryEmulator
```

Requires .NET 8.0+ and Google.Cloud.Bigtable.V2 3.15.0+.
