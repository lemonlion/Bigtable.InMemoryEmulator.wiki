# CI Parity Testing

> **For contributors.** This page explains the 3-way parity testing system and how to work with it.

## Overview

The Bigtable.InMemoryEmulator uses a **3-way parity system** to validate behavioral correctness:

| Target | Environment Variable | Description |
|--------|---------------------|-------------|
| **In-Memory** | `BIGTABLE_TEST_TARGET=InMemory` | Primary: fast, full feature coverage |
| **Go Emulator** | `BIGTABLE_TEST_TARGET=EmulatorGo` | Google's official emulator via Docker |
| **Real GCP** | `BIGTABLE_TEST_TARGET=Gcp` | Real GCP Bigtable instance |

Tests run against all three targets, and results are compared to catch behavioral divergences.

## Test Traits

Every test must be tagged with a target trait:

```csharp
[Fact]
[Trait(TestTraits.Target, TestTraits.All)]  // Runs everywhere
public async Task MutateRow_sets_cell_value() { ... }

[Fact]
[Trait(TestTraits.Target, TestTraits.InMemoryOnly)]  // Skipped on Go emulator and GCP
public async Task FaultInjection_simulates_unavailable() { ... }

[Fact]
[Trait(TestTraits.Target, TestTraits.GcpOnly)]  // Skipped on Go emulator
public async Task ExecuteQuery_selects_rows() { ... }

[Fact]
[Trait(TestTraits.Target, TestTraits.KnownDivergence)]  // Documents behavioral differences
public async Task Condition_filter_is_atomic_unlike_production() { ... }
```

### Trait Definitions

| Trait | Runs on In-Memory | Runs on Go Emulator | Runs on GCP |
|-------|-------------------|---------------------|-------------|
| `All` | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `InMemoryOnly` | :white_check_mark: | :x: | :x: |
| `GcpOnly` | :white_check_mark: | :x: | :white_check_mark: |
| `KnownDivergence` | :white_check_mark: | :white_check_mark: | :white_check_mark: |

### When to Use Each Trait

- **`All`**: Default. Use for CRUD, filters, mutations, admin — anything the Go emulator supports.
- **`InMemoryOnly`**: Fault injection, internal state inspection, features the Go emulator can't handle.
- **`GcpOnly`**: GoogleSQL (`ExecuteQuery`), `ReadChangeStream`, Sink filter — features the Go emulator returns `UNIMPLEMENTED` for or panics on.
- **`KnownDivergence`**: Documents a behavioral difference between targets. The test itself should pass on all targets, but validates the divergent behavior.

## Running Tests Locally

### In-Memory Only (default)

```powershell
.\scripts\run-tests.ps1 -Target inmemory
```

### Against Go Emulator

```powershell
# Start the emulator
.\scripts\start-emulator.ps1

# Run tests
.\scripts\run-tests.ps1 -Target emulator-go
```

### Full Local Parity

```powershell
.\scripts\validate-parity.ps1
```

This runs: build → in-memory tests → start Go emulator → emulator tests → compare results → stop.

## Scripts Reference

### `run-tests.ps1`

```powershell
.\scripts\run-tests.ps1 -Target inmemory -Project both -Framework net8.0
.\scripts\run-tests.ps1 -Target emulator-go -Project integration -Filter "MutateRow"
.\scripts\run-tests.ps1 -Target gcp -Project integration
```

| Parameter | Values | Default | Description |
|-----------|--------|---------|-------------|
| `-Target` | `inmemory`, `emulator-go`, `gcp` | `inmemory` | Test target |
| `-Project` | `unit`, `integration`, `both` | `both` | Which test projects |
| `-Framework` | `net8.0`, `net10.0` | all | Target framework |
| `-Filter` | string | none | dotnet test filter expression |

### `compare-trx.ps1`

Compares TRX files from multiple test runs:

```powershell
.\scripts\compare-trx.ps1 -BaselineTrx test-results/inmemory.trx -CompareTrx test-results/emulator-go.trx
```

Outputs:
- **Full parity**: Tests that pass/fail identically on both targets
- **Suspects**: Tests that pass on one target but fail on another
- **Emulator gaps**: Tests skipped on the comparison target
- **Parity %**: Overall compatibility score

### `validate-parity.ps1`

One-command local parity workflow:

```powershell
.\scripts\validate-parity.ps1
```

1. Builds the solution
2. Runs tests against in-memory
3. Starts the Go emulator (Docker)
4. Runs tests against the Go emulator
5. Compares TRX results
6. Stops the Go emulator
7. Prints parity summary

### `start-emulator.ps1`

Starts the Go emulator in Docker:

```powershell
.\scripts\start-emulator.ps1 [-Port 8086]
```

Uses: `docker run -d -p 8086:8086 google/cloud-sdk gcloud beta emulators bigtable start --host-port=0.0.0.0:8086`

## CI Workflows

### `ci.yml` (Every Push/PR)

- Build + sharded unit tests + integration tests (in-memory only)
- Fast feedback loop — must pass before merge

### `emulator-parity.yml` (Weekly + Manual)

- 2-way parity: in-memory vs Go emulator
- Runs all `Target=All` tests against both
- `compare-trx.ps1` produces parity % in GitHub Step Summary
- Failures don't block PRs but are investigated

### `gcp-parity.yml` (Weekly + Manual)

- Tests features the Go emulator can't cover
- Creates ephemeral GCP Bigtable instance (1-node Enterprise)
- Runs `Target=All` + `Target=GcpOnly` tests
- Instance deleted in `if: always()` cleanup step
- Cost: ~$0.65/run (~$2.60/month for weekly)
- Auth via Workload Identity Federation (no stored keys)

## Adding New Tests

1. Write the test in the **integration** test project (default)
2. Tag with appropriate `TestTraits.Target`:
   - CRUD/filter/mutation → `All`
   - GoogleSQL/Change feed → `GcpOnly`
   - Fault injection/internals → `InMemoryOnly`
3. Run locally against in-memory: `.\scripts\run-tests.ps1 -Target inmemory`
4. If possible, verify against Go emulator: `.\scripts\run-tests.ps1 -Target emulator-go`
5. If behavior diverges, document with `KnownDivergence` trait and update [Known Limitations](Known-Limitations)

## Environment Variables

| Variable | Description | Set By |
|----------|-------------|--------|
| `BIGTABLE_TEST_TARGET` | `InMemory`, `EmulatorGo`, or `Gcp` | `run-tests.ps1` / CI workflow |
| `BIGTABLE_EMULATOR_HOST` | Go emulator address (e.g., `localhost:8086`) | `start-emulator.ps1` / CI |
| `BIGTABLE_PROJECT` | GCP project ID (for real Bigtable) | CI secrets |
| `BIGTABLE_INSTANCE` | GCP instance ID (for real Bigtable) | CI workflow (ephemeral) |
