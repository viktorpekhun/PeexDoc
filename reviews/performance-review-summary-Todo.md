# Performance Review Summary

> Titles, statuses and verdicts only. Full evidence: performance-review-evidence.md · Do not commit.

## Software - Coding and Programming

### Manage collections of data using language; `key`, `trainee`

- **Status:** Done
- **Verdict:** Covered for backend C# collections. The frontend was not examined.

### Store, reuse, and operate on basic data types; `key`, `trainee`

- **Status:** Done
- **Verdict:** Covered. The constants part is weak.

### Use and maintain language operators and comments; `key`, `trainee`

- **Status:** Done
- **Verdict:** Partially covered. The operators outcome is covered. The comments outcome is weak.

### Use basic structures for storing and reusing information; `key`, `trainee`

- **Status:** Done
- **Verdict:** Covered. The evidence is frontend only.

### Apply and maintain control flow structures; `key`, `junior`

- **Status:** Done
- **Verdict:** Partially covered. Conditionals and branching are covered. The refactor that removes redundant branches is weak. 148 of 149 tests pass, with 1 stale failure.

### Handle exceptions using language capabilities; `key`, `junior`

- **Status:** Done
- **Verdict:** Partially covered. There is structured global handling and one custom exception, but no exception tests and no `try/catch`.

### Handle user interaction with events handlers; `junior`

- **Status:** Done
- **Verdict:** Covered.

### Reuse and encapsulate related data and behavior; `key`, `junior`

- **Status:** Done
- **Verdict:** Partially covered. Encapsulated units exist, but no commit is an explicit dedup refactor.

### Use built-in iterators to traverse through different types of collections; `key`, `junior`

- **Status:** Done
- **Verdict:** Partially covered. Iterator-based traversal is used throughout, but there is no loop-to-iterator refactor and the iteration tests are weak.

### Create and use custom exceptions; `middle`

- **Status:** Done
- **Verdict:** Partially covered (weak). There is one custom exception, wired into the pipeline and the global handler. No refactor or exception tests exist.

## Software - Libraries Integration

### Generate documentation through tools or libraries; `key`, `middle`

- **Status:** Done
- **Verdict:** Partially covered (weak). Swagger/OpenAPI generation is configured. There are no structured doc comments, no README content and no maintained doc outputs.

### Simplify database management using libraries; `key`, `middle`

- **Status:** Done
- **Verdict:** Partially covered. The library (EF Core) and a standard abstraction are integrated, but there is no refactor commit and no design note.

### Validate data with tools and libraries; `middle`

- **Status:** Done
- **Verdict:** Covered.

## Software - Development Environment

### Manage project dependencies with package managers; `key`, `junior`

- **Status:** Done
- **Verdict:** Partially covered. Libraries were added with aligned versions and one npm lock file was regenerated. No conflict resolution or removal was found.

### Containerize application for simplified distribution; `middle`

- **Status:** Done
- **Verdict:** Partially covered. Only the database is containerized. The app itself has no Dockerfile and no container run.

## Software - Framework Implementation

### Manage applications with framework command line interfaces; `key`, `trainee`

- **Status:** Done
- **Verdict:** Partially covered. The CLI artifacts are clear, but which command produced each one is inferred, since no command is recorded anywhere.

### Apply security practices and approaches to protect the application with framework; `key`, `junior`

- **Status:** Done
- **Verdict:** Covered for authentication, authorization, validation and data protection. The "updated components to fix vulnerabilities" outcome is partial. **An open IDOR remains on to-do items** (see Gaps).

### Use framework capabilities to implement basic navigation; `key`, `junior`

- **Status:** Done
- **Verdict:** Partially covered. Routing, a guard and the navigation flows are clearly yours. The tests cover the guard and `router.navigate` calls, but there is no route-level test.

### Extend basic server capabilities with middleware; `key`, `middle`

- **Status:** Done
- **Verdict:** Partially covered. The middleware is integrated and the pipeline is configured and ordered. Only the client-side interceptor has tests; the backend middleware has none.

### Handle exceptions using framework capabilities; `key`, `middle`

- **Status:** Done
- **Verdict:** Partially covered. Centralized handling and the refactor to a shared error mapping are real. There is no design note, and the framework integration is thin.

## Software - Markup and Styling

### Add styling to template document; `middle`

- **Status:** Done
- **Verdict:** Covered for applying styling to templates. "Renders correctly according to requirements" has no visual verification.

### Handle overflowing content on a page; `middle`

- **Status:** Done
- **Verdict:** Partially covered. Overflow handling is applied deliberately across the UI, but it all came in one commit (8bad369). There is no later fix and no visual test.

### Use basic box model and handle margin collapsing; `middle`

- **Status:** Done
- **Verdict:** Partially covered. The box model is applied throughout. Margin collapsing is avoided only implicitly, with no explicit fix.

## Software - Code-Based Testing

### Apply community-recommended practices and methodologies for automating testing; `key`, `junior`

- **Status:** Done
- **Verdict:** Partially covered. The conventions and the refactor of existing tests are well supported. No coverage report review was found.

### Structure tests using framework capabilities; `key`, `junior`

- **Status:** Done
- **Verdict:** Partially covered. Grouping, per-test setup, `[Theory]` and `describe`/`beforeEach` are well covered. The helpers are copied into each file instead of being shared, which goes against "without duplication".

### Use assertions to validate test outcomes; `key`, `junior`

- **Status:** Done
- **Verdict:** Covered. All six assertion categories are present, and the existing assertions were improved in 220c2e0. Test results: backend 148 passed / 1 failed, frontend 154 passed / 1 failed. Both failures are stale expectations, and both show the assertions catching a change in behaviour.

### Use dummy data for testing; `key`, `junior`

- **Status:** Done
- **Verdict:** Partially covered. The test cases use varied dummy data with local builders. Shared fixtures are missing, and no documentation of the covered scenarios exists.

### Use unit test techniques; `key`, `junior`

- **Status:** Done
- **Verdict:** Partially covered. The business-logic unit tests are strong. The code was designed for testability from the start, so no refactor exists to cite. The suites are not fully green.

## Software - Application Design

### Create components and modules using basic design techniques; `trainee`

- **Status:** Done
- **Verdict:** Covered.

### Create reusable structures by applying design strategies and methodologies; `junior`

- **Status:** Done
- **Verdict:** Partially covered. The reuse and the refactor to a consistent structure are well proven, but most reusable pieces have no dedicated tests.

### Implement solutions based on different requirements types; `junior`

- **Status:** Done
- **Verdict:** Covered, shown through one feature end to end: authentication (4c65e6b), tested in 6938151. The requirements are inferred, because no written acceptance criteria exist.

## Software - Data Storages

### Select data from a database using query language; `key`; `trainee`

- **Status:** Done
- **Verdict:** Covered. The query language is LINQ-to-Entities, which EF Core translates to SQL; the repo has no hand-written SQL.

### Create and modify database objects; `key`, `junior`

- **Status:** Done
- **Verdict:** Partially covered. Tables and indexes were created and changed in code, and queries were adjusted to match. Nothing records the migrations being applied, and two migrations would fail on databases that already hold data.

### Generate Dummy Data for Testing Environments; `junior`

- **Status:** Done
- **Verdict:** Not found. The only related evidence is the in-memory data builders in the unit tests, which is weak.

### Order and group data from a database using query language; `key`, `junior`

- **Status:** Done
- **Verdict:** Partially covered. Ordering is covered. Grouping and aggregation are **not** covered at the database level.

### Implement and modify database structure; `key`, `middle`

- **Status:** Done
- **Verdict:** Partially covered. Strong on changing existing structures and on the migrations that do it. Weak on "data validation results", because nothing records a migration or database check being run.

