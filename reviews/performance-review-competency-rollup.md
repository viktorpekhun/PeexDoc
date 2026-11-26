# Competency Roll-up Across Repositories

Sources: the evidence files for Pcbuilder, Todo, Pulse(client), Pulse(server) and Event-book (Smart-Event-Booking).

Ordering: repos are ranked from strongest to weakest evidence. Repos whose file does not assess the competency come after the ranked ones.

---

## Software - Coding and Programming

### Manage collections of data using language; `key`, `trainee`
1. **Pcbuilder**: Covered.
2. **Todo**: Covered for backend C# collections. The frontend was not examined.
3. **Event-book**: Partially covered. Category create and update with get-or-create and a duplicate-aware add. All of it is in one commit (`62dcecd`), it is `List<T>` only, and there are no tests.
4. **Pulse(server)**: Partially covered (weak). None of your code uses `List`/`Dictionary`/`HashSet` as business data.
- Not assessed: Pulse(client).

**Final verdict: Covered.** Lead with Pcbuilder and use Todo as support.

### Store, reuse, and operate on basic data types; `key`, `trainee`
1. **Pcbuilder**: Covered. Backend number and logical-value evidence is strong, the scrapers show text-to-number conversion, and the frontend evidence is moderate.
2. **Todo**: Covered. The constants part is weak.
3. **Event-book**: Partially covered. A hash-to-colour utility with integer and bit operations, and nullable int and string inputs. It is incidental use only, with no numeric domain work and no tests.
4. **Pulse(server)**: Partially covered. The only arithmetic is a constant expression, and there is no type choice or conversion.
- Not assessed: Pulse(client).

**Final verdict: Covered** (Pcbuilder).

### Use and maintain language operators and comments; `key`, `trainee`
1. **Pcbuilder**: Covered. Operators are strong. Writing comments is strong, but *maintaining* them is weak.
2. **Todo**: Partially covered. Operators are covered; comments are weak.
3. **Event-book**: Partially covered. Operators are supported, including a ternary and bit shifts. Only two short comments in 22 commits.
4. **Pulse(server)**: Partially covered. Inline comments are thin, and there is no `??`, `?.` or switch expression.
- Not assessed: Pulse(client).

**Final verdict: Covered** (Pcbuilder). The one soft spot in every repo is "maintaining" comments. A commit that updates stale comments would close it.

### Use basic structures for storing and reusing information; `key`, `trainee`
1. **Pcbuilder**: Covered.
2. **Todo**: Covered, with frontend evidence only.
3. **Pulse(server)**: Partially covered. It has only static constants and arrays, and no runtime collections.
4. **Event-book**: Partially covered (weak). One array, local variables and one helper.
- Not assessed: Pulse(client).

**Final verdict: Covered.**

### Apply and maintain control flow structures; `key`, `junior`
1. **Todo**: Partially covered. Conditionals and branching are covered, there is *weak* evidence of a refactor that removes redundant branches, and 148 of 149 tests pass.
2. **Pcbuilder**: Partially covered. Conditionals, loops and alternative-path tests are solid, but no branch-removal refactor was found.
3. **Pulse(server)**: Partially covered. No refactor was found, loops are minimal and there are no dedicated tests.
4. **Event-book**: Partially covered. The guard flattening in `62dcecd` is cosmetic only, and which tests are yours is unconfirmed.
- Not assessed: Pulse(client).

**Final verdict: Partially covered.** No repo has the "remove redundant or unreachable branches" refactor. Everything else is solid in Todo and Pcbuilder.

### Handle exceptions using language capabilities; `key`, `junior`
1. **Pcbuilder**: Partially covered. Structured handling and custom types are present, but failure-path tests exist only for `ValidationException`.
2. **Todo**: Partially covered. It has global handling and one custom exception, but no `try/catch` and no exception tests.
3. **Pulse(server)**: Partially covered. Your custom exception was later deleted, and the rollback path is untested.
4. **Event-book**: Partially covered. No custom types, no `Throws` tests, no global handling and no frontend `catchError`.
- Not assessed: Pulse(client).

**Final verdict: Partially covered.** The missing piece everywhere is failure-path tests across more than one exception type.

### Handle user interaction with events handlers; `junior`
1. **Pulse(client)**: Covered. It has submit, close and Escape handlers with an in-flight guard, signal state updates, and Vitest event tests (PR #49).
2. **Todo**: Covered.
3. **Pcbuilder**: Partially covered. Handlers and state updates are strong, but there are no frontend tests.
4. **Pulse(server)**: Not found. The repo has no UI.
5. **Event-book**: Not found. None of your client diffs bind an event.

**Final verdict: Covered** (Pulse(client), with Todo as support).

### Reuse and encapsulate related data and behavior; `key`, `junior`
1. **Pulse(server)**: Covered. Shows the ambient-session design and `AddHandlersFromAssembly`.
2. **Pcbuilder**: Partially covered. Encapsulation and extracted shared logic are strong, but the new units have no unit tests.
3. **Todo**: Partially covered. Encapsulated units exist, but there is no explicit dedup refactor.
4. **Event-book**: Partially covered. Mostly new feature code, not a dedup refactor, with no tests for `ResolveOrCreateCategoryAsync` or the colour utility.
- Not assessed: Pulse(client).

**Final verdict: Covered** (Pulse(server)).

### Use built-in iterators to traverse through different types of collections; `key`, `junior`
1. **Pcbuilder**: Partially covered. Iterator and LINQ traversal is well shown. The loop-to-iterator refactor is weak, and there are no iteration tests.
2. **Todo**: Partially covered. Iterators are used throughout, but there is no refactor and the iteration tests are weak.
3. **Event-book**: Partially covered. `foreach` and `Any` over categories, all in new code, with no tests and no TypeScript `.map` or `.filter`.
4. **Pulse(server)**: Partially covered. Only reflection types in the DI wiring are traversed, with no refactor and no tests.
- Not assessed: Pulse(client).

**Final verdict: Partially covered.** No repo has a manual-loop-to-iterator refactor or tests that target iteration.

### Create and use custom exceptions; `middle`
1. **Pcbuilder**: Partially covered. The classes and the refactor to them are proven, but most usage was later replaced by `Result<T>` and only `ValidationException` is tested.
2. **Pulse(server)**: Partially covered. You wrote one real custom exception with a test (7899af2); it was later deleted from `main`.
3. **Todo**: Partially covered (weak). One custom exception, with no refactor and no tests.
4. **Event-book**: Not found. The repo has never had a custom exception class.
- Not assessed: Pulse(client).

**Final verdict: Partially covered.** Pcbuilder is the best case. Both of the other C# codebases now prefer the Result pattern, which limits how much more evidence is possible.

---

## Software - Libraries Integration

### Generate documentation through tools or libraries; `key`, `middle`
1. **Pcbuilder**: Partially covered. Structured XML doc comments and a README update are present. Swagger is set up, but the XML comments are not wired into it.
2. **Pulse(server)**: Partially covered. The doc comments are yours; the doc generation is not.
3. **Todo**: Partially covered (weak). Only Swagger/OpenAPI generation, with no doc comments.
4. **Event-book**: Partially covered. The README is written by hand. `AddSwaggerGen()` is used with no options, and there are no XML or TSDoc comments.
- Not assessed: Pulse(client).

**Final verdict: Partially covered.** Small fix: in Pcbuilder, enable `GenerateDocumentationFile` and `IncludeXmlComments` in Swagger. That would close it.

### Simplify database management using libraries; `key`, `middle`
1. **Pcbuilder**: Partially covered. The EF Core integration and the refactor to standard abstractions are strong. There is no design note.
2. **Pulse(server)**: Partially covered. The abstractions and the refactor are yours, but someone else did the library integration, and the design note is only a PR description.
3. **Event-book**: Partially covered. You configured and abstracted the EF Core and Identity that the scaffold provided. The repository refactor is small, and the design note is only a PR description.
4. **Todo**: Partially covered. The library is integrated, but there is no refactor and no design note.
- Not assessed: Pulse(client).

**Final verdict: Partially covered.** The only missing outcome everywhere is a committed **design note**.

### Validate data with tools and libraries; `middle`
1. **Todo**: Covered.
2. **Pulse(server)**: Covered for rules and tests. The "refactored data models" outcome is weak.
3. **Pcbuilder**: Covered for rules and constraints. Edge-case tests exist only for the Register and Login validators.
4. **Event-book**: Partially covered (weak to moderate). A FluentValidation rule for `CreateEventDto`, with no validation tests and no EF constraints.
- Not assessed: Pulse(client), although its `urlValidator` and its spec would fit.

**Final verdict: Covered.**

---

## Software - Development Environment

### Manage environments using built-in operating system tools; `key`, `trainee`
1. **Pcbuilder**: Partially covered. Config files for local development are strong; the repo has no shell scripts.
- Not assessed: Todo, Pulse(client), Pulse(server), Event-book.

**Final verdict: Partially covered.** It rests on a single source. A setup script (`.sh` or `.ps1`) would close it.

### Manage project dependencies with package managers; `key`, `junior`
1. **Event-book**: Partially covered. **A version mismatch was resolved** (`c28b248`, PR #42): net9 → net10, and Identity.Core 9.0.5 → 10.0.5. The auth and test packages were added and pinned, and there are `.nvmrc` and lock-file-based `npm ci` installs. No package was removed.
2. **Pcbuilder**: Partially covered. Libraries were added and lock files regenerated with each feature. No version-conflict resolution was found.
3. **Pulse(server)**: Partially covered. Packages were added, removed and version-aligned. The repo has no lock files.
4. **Todo**: Partially covered. Libraries were added with aligned versions and one npm lock was regenerated. No removal or conflict resolution was found.
- Not assessed: Pulse(client).

**Final verdict: Covered when the repos are combined.** Each file alone is partial. Event-book supplies the conflict resolution, Pulse(server) the removal, and Pcbuilder and Event-book the lock files. Lead with Event-book's `c28b248`.

### Debug applications using debugging tools and techniques; `key`, `junior`
1. **Pcbuilder**: Partially covered. Real defect fixes with guards and logging, including a root-cause fix; no test reproduces any fix.
- Not assessed: Todo, Pulse(client), Pulse(server), Event-book.

**Final verdict: Partially covered.** It rests on a single source. Add a regression test that reproduces a fixed bug.

### Use version control tools to manage source code changes; `key`, `junior`
1. **Pcbuilder**: Partially covered. Feature commits and per-task branches; no resolved merge conflicts.
- Not assessed: Todo, Pulse(client), Pulse(server), Event-book.

**Final verdict: Partially covered.** It rests on a single source. Event-book has a merge of yours (`a21325a`, which brought develop's routing changes in), and the Pulse repos likely have more. None were assessed for this competency.

### Containerize application for simplified distribution; `middle`
1. **Pcbuilder**: Covered.
2. **Event-book**: Covered. API and client Dockerfiles, compose, and CI smoke tests. There is no non-root `USER` and no `HEALTHCHECK`, the API URL is hard-coded, and the smoke tests check health only.
3. **Pulse(server)**: Partially covered. You adapted the startup for the container runtime and built the image pipeline; other people created the container files.
4. **Todo**: Partially covered. Only the database is containerized.
5. **Pulse(client)**: Not found.

**Final verdict: Covered** (Pcbuilder, with Event-book as a second independent source).

### Distribute source code and changes using version control tools; `key`, `middle`
1. **Pcbuilder**: Partially covered. Structured branches and PRs, a restructure that preserves history, and SHA-tagged deploys. No conflict resolution, and weak links to tasks.
- Not assessed: Todo, Pulse(client), Pulse(server), Event-book.

**Final verdict: Partially covered.** It rests on a single source. Pulse PRs that are linked to issues (for example PR #49 → Issue 129) would strengthen the "links to tasks" part if this were assessed there.

---

## Software - Framework Implementation

### Manage applications with framework command line interfaces; `key`, `trainee`
1. **Pcbuilder**: Covered. Output of `dotnet ef` migrations, `dotnet new`/`sln` scaffolding and CLI use in CI.
2. **Pulse(client)**: Partially covered. The `@angular/localize` setup in angular.json, `ng extract-i18n` output and the README CLI workflow.
3. **Todo**: Partially covered. The CLI artifacts are clear, but which command produced each is inferred.
4. **Event-book**: Partially covered. The regenerated EF migrations and the CLI steps in CI, all inferred; no `ng generate` output.
5. **Pulse(server)**: Partially covered (weak). Inferred only from the shape of the changes and from CI.

**Final verdict: Covered** (Pcbuilder, with Pulse(client) as Angular support).

### Apply security practices and approaches to protect the application with framework; `key`, `junior`
1. **Todo**: Covered for authentication, authorization, validation and data protection. The "fixed vulnerabilities" outcome is partial, and **an IDOR on to-do items is still open**.
2. **Pcbuilder**: Partially covered. All four areas are strong, "fixed identified vulnerabilities" is weak, and **two protections are commented out**.
3. **Pulse(server)**: Partially covered. Validation, data protection and config hardening are yours; none of the authentication or authorization is.
4. **Event-book**: Partially covered. Your auth flow (PR #21) uses the Identity defaults, with no `[Authorize]` or policies of yours and no security review fix.
- Not assessed: Pulse(client).

**Final verdict: Covered** (Todo). Fixing the open IDOR in Todo, with a test, would also close the "fixed vulnerabilities" outcome. Re-enable the commented-out protections in Pcbuilder before anyone reviews that code.

### Use framework capabilities to implement basic navigation; `key`, `junior`
1. **Todo**: Partially covered. The routing, a guard and the navigation flows are yours, and the guard and `router.navigate` are tested. There is no route-level test.
2. **Pcbuilder**: Partially covered. The routing is fully yours; there are no navigation tests.
3. **Pulse(server)**: Not found. The repo has no UI; at most, cite it as "API route configuration".
4. **Event-book**: Not found. `app.routes.ts` has no commits by you, and PR #49 "refactor-frontend-routes" only changed environment files.
- Not assessed: Pulse(client).

**Final verdict: Partially covered.** One route-level test, using `RouterTestingHarness` or similar, would close it in Todo.

### Extend basic server capabilities with middleware; `key`, `middle`
1. **Todo**: Partially covered. The middleware is integrated and the pipeline is ordered. Only the client-side interceptor has tests; the backend middleware has none.
2. **Pcbuilder**: Partially covered. Custom middleware is registered in a sensible order. Tests cover only the MediatR `ValidationBehavior`.
3. **Pulse(server)**: Partially covered (weak). Pipeline configuration only (health endpoints, CORS); no custom middleware and no tests.
4. **Event-book**: Partially covered (weak). `Program.cs` pipeline edits only. No custom middleware, filters or interceptors, and no tests.
- Not assessed: Pulse(client).

**Final verdict: Partially covered.** No repo has tests for ASP.NET middleware. Add some with `TestServer`/`WebApplicationFactory` in Todo or Pcbuilder.

### Handle exceptions using framework capabilities; `key`, `middle`
1. **Todo**: Partially covered. Centralized handling and a refactor to a shared error mapping. There is no design note, and the framework integration is thin.
2. **Pcbuilder**: Partially covered. Centralized handling with `Result<T>`, but through custom middleware instead of `IExceptionHandler`/`ProblemDetails`. There is no design note.
3. **Pulse(server)**: Partially covered. You handled errors in your own layers; the centralized handling is not yours.
4. **Event-book**: Partially covered. Compensation logic in the seeder with a generic `catch`. No centralized handling and no design note.
- Not assessed: Pulse(client).

**Final verdict: Partially covered.** A **design note** is missing in every repo. Moving to `IExceptionHandler` + `ProblemDetails` would also strengthen "framework capabilities".

---

## Software - Markup and Styling

### Add styling to template document; `middle`
1. **Todo**: Covered. Styling is applied across the templates, with no visual verification.
2. **Pulse(client)**: Partially covered (weak). About 26 SCSS lines in a stylesheet someone else wrote.
- Not assessed: Pcbuilder, Pulse(server), Event-book.

**Final verdict: Covered** (Todo).

### Handle overflowing content on a page; `middle`
1. **Todo**: Partially covered. Overflow handling is applied deliberately across the UI, but all in one commit (8bad369), with no later fix and no visual test.
2. **Pulse(client)**: Partially covered (weak). One 2-line `nowrap` → `overflow-wrap: anywhere` fix, prompted by a review comment.
- Not assessed: Pcbuilder, Pulse(server), Event-book.

**Final verdict: Partially covered.** Add a targeted overflow fix, such as ellipsis on long names or URLs with `min-width: 0`, plus a narrow-viewport test.

### Use basic box model and handle margin collapsing; `middle`
1. **Todo**: Partially covered. The box model is applied throughout, but margin collapsing is avoided only implicitly.
2. **Pulse(client)**: Partially covered. The footer is spaced with margin and padding, and no margin-collapsing fix was found.
- Not assessed: Pcbuilder, Pulse(server), Event-book.

**Final verdict: Partially covered.** **No explicit margin-collapsing fix exists anywhere.** That is the outcome to produce, for example `display: flow-root` or parent padding, with the reason explained in the PR.

---

## Software - Code-Based Testing

### Apply community-recommended practices and methodologies for automating testing; `key`, `junior`
1. **Todo**: Partially covered. The conventions and the refactor of existing tests are well supported. No coverage report review.
2. **Pulse(server)**: Partially covered. Conventions are followed and there is one refactor of existing tests. No coverage review.
3. **Event-book**: Partially covered. **You wrote the PR-validation CI** (79 of 79 lines), which runs the backend and client tests on every PR and blocks deployment. No coverage collection, and no AAA markers.
4. **Pcbuilder**: Partially covered. A conventional xUnit suite runs in CI, but there is no refactor and no coverage review.
- Not assessed: Pulse(client).

**Final verdict: Partially covered.** **A coverage report review is missing everywhere.** Event-book's CI already lists `coverlet.collector`, so adding `--collect:"XPlat Code Coverage"` plus a report step there would be the cheapest fix.

### Structure tests using framework capabilities; `key`, `junior`
1. **Pulse(server)**: Covered. Shared setup and helpers are strong; no `IClassFixture` or `[Trait]`.
2. **Todo**: Partially covered. `[Theory]` and `describe`/`beforeEach` are used well, but the helpers are duplicated in each file.
3. **Pcbuilder**: Partially covered. Logical grouping, but the xUnit structuring features themselves are not used.
4. **Event-book**: Partially covered. Only `[Fact]` and a constructor; the one `[Theory]` belongs to someone else.
- Not assessed: Pulse(client).

**Final verdict: Covered** (Pulse(server)).

### Use assertions to validate test outcomes; `key`, `junior`
1. **Todo**: Covered. All six assertion categories are present, and the existing assertions were improved (220c2e0). The stale failures show the assertions catching a change in behavior.
2. **Pcbuilder**: Covered. Varied assertions, including negative and edge cases, and the run passes.
3. **Pulse(server)**: Covered.
4. **Event-book**: Covered. FluentAssertions and Moq verifications. No `Assert.*`, and the smoke tests check status codes only.
- Not assessed: Pulse(client).

**Final verdict: Covered.** This is the strongest competency in the set: four independent sources.

### Use dummy data for testing; `key`, `junior`
1. **Pulse(server)**: Covered. Representative and edge-case data plus fixtures; documentation of the scenarios is weak.
2. **Event-book**: Covered according to its file. However, all the data is inline, the same `RegisterDto` is copy-pasted, and there are no builders or fixtures. The evidence is closer to Todo's than the verdict suggests.
3. **Todo**: Partially covered. Varied data with local builders, but no shared fixtures and no scenario documentation.
4. **Pcbuilder**: Partially covered. Inline data with edge cases, but no generators, no fixtures and no documentation.
- Not assessed: Pulse(client).

**Final verdict: Covered** (Pulse(server)).

### Use unit test techniques; `key`, `junior`
1. **Pulse(server)**: Covered.
2. **Event-book**: Covered. AuthService unit tests with mocks and `Callback` capture. Nothing is parameterised, and some of your tests were later replaced.
3. **Todo**: Partially covered. Strong business-logic tests, but no refactor for testability, and the suites are not fully green.
4. **Pcbuilder**: Partially covered. Tests exist and pass, but coverage is narrow and there is no testability refactor.
- Not assessed: Pulse(client).

**Final verdict: Covered** (Pulse(server), with Event-book as support).

---

## Software - Application Design

### Create components and modules using basic design techniques; `trainee`
1. **Pulse(client)**: Covered. `EditMonitorPanelComponent` plus the shared form panel, integrated into the monitor module (PR #49, merged).
2. **Pcbuilder**: Covered.
3. **Todo**: Covered.
4. **Pulse(server)**: Covered.
5. **Event-book**: Covered. The category flow and the `IdentitySeeder` (which has 3 tests). Your code is mixed with others' in `EventService` (39 of 222 lines).

**Final verdict: Covered.** All five repos cover it.

### Create reusable structures by applying design strategies and methodologies; `junior`
1. **Pcbuilder**: Covered. Structures reused across features, an explicit extraction refactor, and passing tests.
2. **Pulse(server)**: Covered.
3. **Pulse(client)**: Covered. `MonitorFormPanelComponent` is shared by create and edit, and `urlValidator` is shared, but the reuse stays within one feature area.
4. **Todo**: Partially covered. The reuse and the refactor are proven, but most reusable pieces have no tests.
5. **Event-book**: Partially covered. `ConfigService` is used in 3 places and the colour utility in 2. Only `MockHelpers` is tested, and the CI steps are copy-pasted.

**Final verdict: Covered** (Pcbuilder, with Pulse(server) and Pulse(client) as support).

### Implement solutions based on different requirements types; `junior`
1. **Pulse(client)**: Covered. Built against an explicit PR DoD, with validators, the Error→Enabled business rule, server-error mapping, 10 spec cases and the i18n/a11y non-functional requirements.
2. **Pulse(server)**: Covered for functional and non-functional requirements, validation, error handling and tests. Performance expectations were not found.
3. **Todo**: Covered, through one feature end to end (authentication). The requirements are inferred.
4. **Event-book**: Partially covered. Strong for PR #21 (auth, with tests); PR #48 (categories) and PR #42 (CI) have no tests, and Issue #47 has no criteria.
5. **Pcbuilder**: Partially covered. The auto-builder covers functional and non-functional requirements, but has no tests.

**Final verdict: Covered** (Pulse(client)).

---

## Software - Data Storages

### Select data from a database using query language; `key`, `trainee`
1. **Pcbuilder**: Covered. LINQ-to-SQL with filters and projections across several modules.
2. **Todo**: Covered. LINQ-to-Entities; no hand-written SQL.
3. **Pulse(server)**: Partially covered. One solid filtered multi-table SELECT; the rest is thin.
4. **Event-book**: Partially covered. Category lookups and an event-list `Include` fix. Someone else wrote the multi-condition filters, and there are no tests.
- Not assessed: Pulse(client).

**Final verdict: Covered.**

### Create and modify database objects; `key`, `junior`
1. **Pcbuilder**: Covered. Many tables and indexes created through migrations, with data-safe defaults and a back-fill. No views.
2. **Pulse(server)**: Covered. Tables, indexes, constraints and query adjustments. No views.
3. **Event-book**: Partially covered. Identity tables with Guid keys and the category join, all EF-generated. The data was **not preserved**; a documented database reset was required.
4. **Todo**: Partially covered. Nothing records the migrations being applied, and two migrations would fail on databases that already hold data.
- Not assessed: Pulse(client).

**Final verdict: Covered.**

### Generate Dummy Data for Testing Environments; `junior`
1. **Pulse(server)**: Partially covered. Config-gated dev seeding and seed scripts are yours; the dataset is small, with no edge cases.
2. **Event-book**: Partially covered (weak). Only the Identity/admin seeder, with tests. No events, venues or categories dataset, and no Bogus or `HasData`.
3. **Todo**: Not found. Only weak in-memory test builders.
4. **Pcbuilder**: Not found. Only a bootstrap seed for the admin account and roles.
- Not assessed: Pulse(client).

**Final verdict: Partially covered.** This is the weakest Data Storages item. Extending the Pulse(server) or Event-book seeder with a realistic, edge-case dataset (for example with Bogus) would close it.

### Order and group data from a database using query language; `key`, `junior`
1. **Pcbuilder**: Partially covered. Server-side ordering and some grouping and aggregation, but no tests.
2. **Todo**: Partially covered. Ordering only; no grouping or aggregation at the database level.
3. **Pulse(server)**: Not found.
4. **Event-book**: Not found.
- Not assessed: Pulse(client).

**Final verdict: Partially covered.** Need a `GroupBy` + aggregate query that runs in the database, with a test. Event-book's "events grouped by category" idea would fit.

### Implement and modify database structure; `key`, `middle`
1. **Pulse(server)**: Partially covered. Solid schema design and additive migrations; "data validation results" is indirect only.
2. **Pcbuilder**: Partially covered. Solid relationships and constraints, but **two migrations may have lost existing data** and there are no validation results.
3. **Todo**: Partially covered. Strong on changing existing structures, but no records of a migration or database check being run.
4. **Event-book**: Partially covered. A shared-key design and a string→Guid key change. The data was not preserved, and there is no design note. A reviewer's Guid concern went unanswered, and the tests use `EnsureCreated` rather than the migrations.
- Not assessed: Pulse(client).

**Final verdict: Partially covered.** "Data validation results" are missing everywhere. Record a migration run plus a post-migration check.

---

## Software - Cloud Environment

### Access cloud environment for developing and debugging; `junior`
- Not assessed in any file: Pcbuilder, Todo, Pulse(client), Pulse(server), Event-book.

**Final verdict: No evidence collected.** No review covers this competency yet.

---

## Totals

| Final verdict | Count |
| ------------- | ----- |
| Covered | 21 (1 of them only when the repos are combined: package managers) |
| Partially covered | 19 |
| No evidence collected | 1 |

The gaps that repeat across repos, and are cheapest to close:
- A design note for database access and for exception handling.
- A coverage report review. Event-book's CI is the easiest place to add it.
- Tests for the backend middleware.
- An explicit margin-collapsing fix.
- A refactor that removes redundant branches, or one that turns a manual loop into an iterator.
