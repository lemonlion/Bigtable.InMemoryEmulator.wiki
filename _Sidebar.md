**[Home](Home)**

---

**Getting Started**
- [Getting Started](Getting-Started)
  - [Installation](Getting-Started#installation)
  - [Quick Start — Dependency Injection](Getting-Started#quick-start--integration-tests-with-dependency-injection)
  - [Quick Start — No Dependency Injection](Getting-Started#quick-start--unit-tests-no-dependency-injection)
  - [Seeding Test Data](Getting-Started#seeding-test-data)
- [Unit Testing](Unit-Testing)
  - [Basic Setup](Unit-Testing#basic-setup)
  - [CRUD Mutations](Unit-Testing#crud-mutations)
  - [RowFilter Queries](Unit-Testing#rowfilter-queries)
  - [Test Isolation](Unit-Testing#test-isolation)

**Integration & Dependency Injection**
- [How It Works](How-It-Works)
- [Choosing Your Approach](Choosing-Your-Approach)
  - [At a Glance](Choosing-Your-Approach#at-a-glance)
  - [Decision Flowchart](Choosing-Your-Approach#decision-flowchart)
- [Setup Guide](Setup-Guide)
  - [Pattern 1: UseInMemoryBigtable()](Setup-Guide#pattern-1-useinmemorybigtable)
  - [Pattern 2: UseInMemoryBigtableAdmin()](Setup-Guide#pattern-2-useinmemorybigtableadmin)
  - [Pattern 3: Direct Instantiation](Setup-Guide#pattern-3-direct-instantiation)
  - [Pattern 4: InMemoryBigtable Builder](Setup-Guide#pattern-4-inmemorybigtable-builder)
  - [Configuration Options](Setup-Guide#configuration-options)
- [How Does ReadRowsStream Work?](How-Does-ReadRowsStream-Work)

**Data Management**
- [Seeding Data](Seeding-Data)
  - [DI Callbacks](Seeding-Data#seeding-via-dependency-injection-callbacks)
  - [SDK Methods](Seeding-Data#seeding-via-sdk-methods)
  - [File / Snapshot](Seeding-Data#seeding-from-a-file-or-snapshot)
  - [Resetting Between Tests](Seeding-Data#resetting-data-between-tests)
- [State Persistence](State-Persistence)
  - [Export / Import](State-Persistence#manual-exportimport)
  - [Auto-Persist Between Runs](State-Persistence#automatic-persistence-between-test-runs)

**Query & Filter Reference**
- [RowFilter Reference](RowFilter-Reference)
  - [Leaf Filters](RowFilter-Reference#leaf-filters)
  - [Composite Filters](RowFilter-Reference#composite-filters)
  - [Filter Semantics](RowFilter-Reference#filter-semantics)
- [GoogleSQL Queries](GoogleSQL-Queries)
  - [Clauses](GoogleSQL-Queries#clauses)
  - [Pipe Syntax](GoogleSQL-Queries#pipe-syntax)
  - [Built-in Functions](GoogleSQL-Queries#built-in-functions)
  - [Parameterized Queries](GoogleSQL-Queries#parameterized-queries)

**Advanced Features**
- [Features](Features)
- [Change Feed (ReadChangeStream)](Change-Feed)
- [Fault Injection](Fault-Injection)

**Reference**
- [API Reference](API-Reference)
- [Feature Comparison](Feature-Comparison)
  - [...To Go Emulator](Feature-Comparison#vs-go-emulator)
  - [...To Real GCP Bigtable](Feature-Comparison#vs-real-gcp-bigtable)
  - [...To Testcontainers](Feature-Comparison#vs-testcontainers)
- [Known Limitations](Known-Limitations)
- [Troubleshooting](Troubleshooting)
- [CI Parity Testing](CI-Parity-Testing)
