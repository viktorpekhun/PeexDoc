# Performance review evidence — summary

> Titles, statuses and verdicts only. Full evidence: `performance-review-evidence.md`.

## Software - Coding and Programming

### Manage collections of data using language; `key`, `trainee`

- **Status:** Done
- **Verdict:** Covered

### Store, reuse, and operate on basic data types; `key`, `trainee`

- **Status:** Done
- **Verdict:** Covered (strong backend evidence for numbers and logical values; text-to-number covered by the scrapers; moderate frontend evidence)

### Use and maintain language operators and comments; `key`, `trainee`

- **Status:** Done
- **Verdict:** Covered (operators: strong; inline comments: strong for writing them, weak for *maintaining* them)

### Use basic structures for storing and reusing information; `key`, `trainee`

- **Status:** Done
- **Verdict:** Covered

### Apply and maintain control flow structures; `key`, `junior`

- **Status:** Done
- **Verdict:** Partially covered (conditionals, loops and alternative-path tests are solid; no refactor that *removes* redundant or unreachable branches was found)

### Handle exceptions using language capabilities; `key`, `junior`

- **Status:** Done
- **Verdict:** Partially covered (structured handling and custom types are present; failure-path tests exist for `ValidationException` only)

### Handle user interaction with events handlers; `junior`

- **Status:** Done
- **Verdict:** Partially covered (handlers and state updates are strong; **no frontend tests exist**)

### Reuse and encapsulate related data and behavior; `key`, `junior`

- **Status:** Done
- **Verdict:** Partially covered (encapsulated data structures and extracted shared logic are strong; **no unit tests for the new units**)

### Use built-in iterators to traverse through different types of collections; `key`, `junior`

- **Status:** Done
- **Verdict:** Partially covered (traversal with iterators and LINQ is well shown; the manual-loop → iterator refactor is weak; no iteration tests)

### Create and use custom exceptions; `middle`

- **Status:** Done
- **Verdict:** Partially covered (classes and the refactor to them are proven; most usage was later replaced by `Result<T>`; tests cover only `ValidationException`)

## Software - Libraries Integration

### Generate documentation through tools or libraries; `key`, `middle`

- **Status:** Done
- **Verdict:** Partially covered (structured XML doc comments and a README update are present; Swagger is set up but XML comments are not wired into it, so generation is only partly automated)

### Simplify database management using libraries; `key`, `middle`

- **Status:** Done
- **Verdict:** Partially covered (the integration and the refactor to standardized EF Core abstractions are strong; **no committed design note**)

### Validate data with tools and libraries; `middle`

- **Status:** Done
- **Verdict:** Covered for validation rules and model constraints. Partially covered for edge-case tests: they exist only for the Register and Login validators.

## Software - Development Environment

### Manage environments using built-in operating system tools; `key`, `trainee`

- **Status:** Done
- **Verdict:** Partially covered (config files for local development are strong; **no shell scripts** in the repo)

### Debug applications using debugging tools and techniques; `key`, `junior`

- **Status:** Done
- **Verdict:** Partially covered (real defect fixes with guards and logging, including a root-cause fix at the data source; **no test reproduces any fix**)

### Manage project dependencies with package managers; `key`, `junior`

- **Status:** Done
- **Verdict:** Partially covered (libraries added and lock files regenerated with each feature; **no version-conflict resolution found**)

### Use version control tools to manage source code changes; `key`, `junior`

- **Status:** Done
- **Verdict:** Partially covered (feature commits and branches isolated per task are proven; **no resolved merge conflicts in the history**)

### Containerize application for simplified distribution; `middle`

- **Status:** Done
- **Verdict:** Covered

### Distribute source code and changes using version control tools; `key`, `middle`

- **Status:** Done
- **Verdict:** Partially covered (structured branches and PRs, a restructure that preserves history, and deploys tagged by SHA; **no conflict resolution** and **weak links to tasks**)

## Software - Framework Implementation

### Manage applications with framework command line interfaces; `key`, `trainee`

- **Status:** Done
- **Verdict:** Covered (the evidence is the generated output of `dotnet ef` and the `dotnet new`/`sln` scaffolding, plus CLI use in CI; there are no transcripts of the commands themselves)

### Apply security practices and approaches to protect the application with framework; `key`, `junior`

- **Status:** Done
- **Verdict:** Partially covered (authentication, authorization, validation and data protection are strong; "fixed identified vulnerabilities" is weak; **two protections are currently commented out**)

### Use framework capabilities to implement basic navigation; `key`, `junior`

- **Status:** Done
- **Verdict:** Partially covered (routing and navigation structure are fully yours; **no navigation tests**)

### Extend basic server capabilities with middleware; `key`, `middle`

- **Status:** Done
- **Verdict:** Partially covered (custom middleware integrated and registered, with a sensible pipeline order; tests cover only the MediatR `ValidationBehavior`, not the ASP.NET middleware)

### Handle exceptions using framework capabilities; `key`, `middle`

- **Status:** Done
- **Verdict:** Partially covered (centralized handling and a consistent `Result<T>` pattern are present; uses custom middleware rather than framework-native `ProblemDetails`/`IExceptionHandler`; **no design note**)

## Software - Code-Based Testing

### Apply community-recommended practices and methodologies for automating testing; `key`, `junior`

- **Status:** Done
- **Verdict:** Partially covered (a conventionally named and organized xUnit suite that runs in CI; **no refactor for patterns and no coverage review**)

### Structure tests using framework capabilities; `key`, `junior`

- **Status:** Done
- **Verdict:** Partially covered (logical grouping and private helper types are present; the xUnit structuring features themselves are not used)

### Use assertions to validate test outcomes; `key`, `junior`

- **Status:** Done
- **Verdict:** Covered (a varied set of assertions, including negative and edge cases and assertions updated after a model change; the test run passes; there is no documented failing-then-passing cycle)

### Use dummy data for testing; `key`, `junior`

- **Status:** Done
- **Verdict:** Partially covered (representative inline test data with edge cases; **no generators or fixtures, and no documentation of the scenarios**)

### Use unit test techniques; `key`, `junior`

- **Status:** Done
- **Verdict:** Partially covered (business-logic unit tests exist, are kept up to date and pass; the design suits testing, but there is no explicit refactor for testability and coverage is narrow)

## Software - Application Design

### Create components and modules using basic design techniques; `trainee`

- **Status:** Done
- **Verdict:** Covered

### Create reusable structures by applying design strategies and methodologies; `junior`

- **Status:** Done
- **Verdict:** Covered (structures reused across features, an explicit extraction refactor, and passing tests through the shared contracts; test coverage of the structures is narrow)

### Implement solutions based on different requirements types; `junior`

- **Status:** Done
- **Verdict:** Partially covered (the auto-builder covers functional and non-functional requirements with validation and error handling; **no tests for it**)

## Software - Data Storages

### Select data from a database using query language; `key`; `trainee`

- **Status:** Done
- **Verdict:** Covered (LINQ-to-SQL queries with filters and projections across several modules; no raw SQL)

### Create and modify database objects; `key`, `junior`

- **Status:** Done
- **Verdict:** Covered (many tables and indexes created and changed through migrations, with data-safe defaults and a back-fill, and queries updated alongside; **no views**)

### Generate Dummy Data for Testing Environments; `junior`

- **Status:** Done
- **Verdict:** Not found (only a bootstrap seed for the admin account and roles; no module that generates dummy datasets)

### Order and group data from a database using query language; `key`, `junior`

- **Status:** Done
- **Verdict:** Partially covered (server-side ordering and some grouping and aggregation are present; grouping in SQL is limited, and **there are no tests**)

### Implement and modify database structure; `key`, `middle`

- **Status:** Done
- **Verdict:** Partially covered (relationship and constraint design is solid, and schema changes went in through migrations; **two migrations may have lost existing data**, and there are **no validation results** after migrating)

