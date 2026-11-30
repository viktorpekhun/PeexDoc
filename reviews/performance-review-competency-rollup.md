# Competency Roll-up Across Repositories

Sources: the evidence files for Pcbuilder, Todo, Pulse(client), Pulse(server) and Event-book (Smart-Event-Booking).

Ordering: repos are ranked from strongest to weakest evidence. Repos whose file does not assess the competency come after the ranked ones.

---

## Software - Coding and Programming

### Manage collections of data using language; `key`, `trainee`

> **Description**: Manage collection of data in the code by creating, updating, and accessing them based on task requirements. Use appropriate collection types to store and process data correctly for the assigned functionality.
>
> **Outcomes**:
> - Implement a data collection handling in a signed module;
> - updated logic to add, modify, and retrieve collection items correctly;

1. **Pcbuilder**: Covered.
2. **Todo**: Covered for backend C# collections. The frontend was not examined.
3. **Event-book**: Partially covered. Category create and update with get-or-create and a duplicate-aware add. All of it is in one commit (`62dcecd`), it is `List<T>` only, and there are no tests.
4. **Pulse(server)**: Partially covered (weak). None of your code uses `List`/`Dictionary`/`HashSet` as business data.
- Not assessed: Pulse(client).

**Final verdict: Covered.** Lead with Pcbuilder and use Todo as support.

### Store, reuse, and operate on basic data types; `key`, `trainee`

> **Description**: Store values using basic data types and apply simple operations to them based on task requirements. Use appropriate types for numbers, text, and logical values to ensure the program produces correct and predictable results.
>
> **Outcomes**:
> - Variables and constants implemented using appropriate basic data types;
> - Functions or code blocks performing correct operations on stored values;

1. **Pcbuilder**: Covered. Backend number and logical-value evidence is strong, the scrapers show text-to-number conversion, and the frontend evidence is moderate.
2. **Todo**: Covered. The constants part is weak.
3. **Event-book**: Partially covered. A hash-to-colour utility with integer and bit operations, and nullable int and string inputs. It is incidental use only, with no numeric domain work and no tests.
4. **Pulse(server)**: Partially covered. The only arithmetic is a constant expression, and there is no type choice or conversion.
- Not assessed: Pulse(client).

**Final verdict: Covered** (Pcbuilder).

### Use and maintain language operators and comments; `key`, `trainee`

> **Description**: Write and update code using appropriate language operators to implement required logic for assigned tasks. Add and maintain clear comments that explain the purpose of non-obvious code sections so others can understand and modify them safely.
>
> **Outcomes**:
> - Working code using appropriate language operators;
> - Updated module with clear inline comments;

1. **Pcbuilder**: Covered. Operators are strong. Writing comments is strong, but *maintaining* them is weak.
2. **Todo**: Partially covered. Operators are covered; comments are weak.
3. **Event-book**: Partially covered. Operators are supported, including a ternary and bit shifts. Only two short comments in 22 commits.
4. **Pulse(server)**: Partially covered. Inline comments are thin, and there is no `??`, `?.` or switch expression.
- Not assessed: Pulse(client).

**Final verdict: Covered** (Pcbuilder). The one soft spot in every repo is "maintaining" comments. A commit that updates stale comments would close it.

### Use basic structures for storing and reusing information; `key`, `trainee`

> **Description**: Use basic language structures such as variables and simple collections to store information required for the assigned task. Reuse the stored data within the program logic to avoid duplication and keep the solution clear and consistent.
>
> **Outcomes**:
> - Source code storing data in variables and collections;
> - Program logic reusing stored values across functions;

1. **Pcbuilder**: Covered.
2. **Todo**: Covered, with frontend evidence only.
3. **Pulse(server)**: Partially covered. It has only static constants and arrays, and no runtime collections.
4. **Event-book**: Partially covered (weak). One array, local variables and one helper.
- Not assessed: Pulse(client).

**Final verdict: Covered.**

### Apply and maintain control flow structures; `key`, `junior`

> **Description**: Apply control flow structures such as conditionals, loops, and branching logic to implement required behavior in assigned tasks. Maintain and update existing control flow to keep the code clear, correct, and aligned with changing requirements.
>
> **Outcomes**:
> - Implemented conditional and looping logic in assigned components;
> - Refactored existing control flow to remove redundant or unreachable branches;
> - Unit tests covering alternative execution paths passing successfully;

1. **Todo**: Partially covered. Conditionals and branching are covered, there is *weak* evidence of a refactor that removes redundant branches, and 148 of 149 tests pass.
2. **Pcbuilder**: Partially covered. Conditionals, loops and alternative-path tests are solid, but no branch-removal refactor was found.
3. **Pulse(server)**: Partially covered. No refactor was found, loops are minimal and there are no dedicated tests.
4. **Event-book**: Partially covered. The guard flattening in `62dcecd` is cosmetic only, and which tests are yours is unconfirmed.
- Not assessed: Pulse(client).

**Final verdict: Partially covered.** No repo has the "remove redundant or unreachable branches" refactor. Everything else is solid in Todo and Pcbuilder.

### Handle exceptions using language capabilities; `key`, `junior`

> **Description**: Handle runtime errors by applying the language's built-in exception mechanisms within the assigned feature or component. Structure error handling so failures are detected, reported, and managed in a way that prevents crashes and keeps the functionality predictable.
>
> **Outcomes**:
> - Implemented structured exception handling in the updated component;
> - Added custom exception types for domain-specific errors;
> - Added tests covering expected and failure scenarios;

1. **Pcbuilder**: Partially covered. Structured handling and custom types are present, but failure-path tests exist only for `ValidationException`.
2. **Todo**: Partially covered. It has global handling and one custom exception, but no `try/catch` and no exception tests.
3. **Pulse(server)**: Partially covered. Your custom exception was later deleted, and the rollback path is untested.
4. **Event-book**: Partially covered. No custom types, no `Throws` tests, no global handling and no frontend `catchError`.
- Not assessed: Pulse(client).

**Final verdict: Partially covered.** The missing piece everywhere is failure-path tests across more than one exception type.

### Handle user interaction with events handlers; `junior`

> **Description**: Handle user interactions by implementing and updating event handlers that respond to actions such as clicks, input changes, or submissions. Ensure that events trigger the correct behavior, update the application state as required, and prevent unintended side effects within the assigned functionality.
>
> **Outcomes**:
> - Implemented event handlers connected to UI elements for assigned feature;
> - Updated component logic to reflect user-triggered state changes;
> - Added tests covering expected event-driven behavior;

1. **Pulse(client)**: Covered. It has submit, close and Escape handlers with an in-flight guard, signal state updates, and Vitest event tests (PR #49).
2. **Todo**: Covered.
3. **Pcbuilder**: Partially covered. Handlers and state updates are strong, but there are no frontend tests.
4. **Pulse(server)**: Not found. The repo has no UI.
5. **Event-book**: Not found. None of your client diffs bind an event.

**Final verdict: Covered** (Pulse(client), with Todo as support).

### Reuse and encapsulate related data and behavior; `key`, `junior`

> **Description**: Group related data and behavior into cohesive units to reduce duplication and improve clarity within the assigned component. Refactor existing code to reuse common logic and expose clear interfaces that make the functionality easier to understand and extend.
>
> **Outcomes**:
> - Refactored component introducing encapsulated data structures;
> - Extracted shared logic into reusable modules;
> - Updated unit tests covering new encapsulated behavior;

1. **Pulse(server)**: Covered. Shows the ambient-session design and `AddHandlersFromAssembly`.
2. **Pcbuilder**: Partially covered. Encapsulation and extracted shared logic are strong, but the new units have no unit tests.
3. **Todo**: Partially covered. Encapsulated units exist, but there is no explicit dedup refactor.
4. **Event-book**: Partially covered. Mostly new feature code, not a dedup refactor, with no tests for `ResolveOrCreateCategoryAsync` or the colour utility.
- Not assessed: Pulse(client).

**Final verdict: Covered** (Pulse(server)).

### Use built-in iterators to traverse through different types of collections; `key`, `junior`

> **Description**: Use built-in iterators to traverse different types of collections when implementing feature logic or data processing tasks. Apply iteration construct appropriately to access and transform elements, reducing manual index management and improving code clarity and correctness.
>
> **Outcomes**:
> - Implemented collection traversal using built-in iterators;
> - Refactored manual loops to iterator-based logic;
> - Tests validating correct iteration behavior;

1. **Pcbuilder**: Partially covered. Iterator and LINQ traversal is well shown. The loop-to-iterator refactor is weak, and there are no iteration tests.
2. **Todo**: Partially covered. Iterators are used throughout, but there is no refactor and the iteration tests are weak.
3. **Event-book**: Partially covered. `foreach` and `Any` over categories, all in new code, with no tests and no TypeScript `.map` or `.filter`.
4. **Pulse(server)**: Partially covered. Only reflection types in the DI wiring are traversed, with no refactor and no tests.
- Not assessed: Pulse(client).

**Final verdict: Partially covered.** No repo has a manual-loop-to-iterator refactor or tests that target iteration.

### Create and use custom exceptions; `middle`

> **Description**: Design and implement custom exception types that represent specific error scenarios within the application domain. Replace generic error handling with these exceptions to make failure cases explicit and easier to understand. Structure exception usage consistently across modules to improve readability, traceability, and support for troubleshooting.
>
> **Outcomes**:
> - Implement custom exception classes integrated into modules;
> - Refactor existing error handling to use custom exceptions;
> - Unit tests covering custom exception scenarios;

1. **Pcbuilder**: Partially covered. The classes and the refactor to them are proven, but most usage was later replaced by `Result<T>` and only `ValidationException` is tested.
2. **Pulse(server)**: Partially covered. You wrote one real custom exception with a test (7899af2); it was later deleted from `main`.
3. **Todo**: Partially covered (weak). One custom exception, with no refactor and no tests.
4. **Event-book**: Not found. The repo has never had a custom exception class.
- Not assessed: Pulse(client).

**Final verdict: Partially covered.** Pcbuilder is the best case. Both of the other C# codebases now prefer the Result pattern, which limits how much more evidence is possible.

---

## Software - Libraries Integration

### Generate documentation through tools or libraries; `key`, `middle`

> **Description**: Generate and maintain documentation using available tools or libraries to reflect the current structure and usage of the codebase. Decide how to structure the documentation content so it clearly explains public interfaces, the configuration options, and expected behaviors. Keep documentation aligned with code changes to support onboarding, integration, and long-term maintainability.
>
> **Outcomes**:
> - Configured automated documentation generation within the codebase;
> - Added structured documentation comments to public modules and interfaces;
> - Updated documentation outputs reflecting recent code changes;

1. **Pcbuilder**: Partially covered. Structured XML doc comments and a README update are present. Swagger is set up, but the XML comments are not wired into it.
2. **Pulse(server)**: Partially covered. The doc comments are yours; the doc generation is not.
3. **Todo**: Partially covered (weak). Only Swagger/OpenAPI generation, with no doc comments.
4. **Event-book**: Partially covered. The README is written by hand. `AddSwaggerGen()` is used with no options, and there are no XML or TSDoc comments.
- Not assessed: Pulse(client).

**Final verdict: Partially covered.** Small fix: in Pcbuilder, enable `GenerateDocumentationFile` and `IncludeXmlComments` in Swagger. That would close it.

### Simplify database management using libraries; `key`, `middle`

> **Description**: Design and employ library-based abstractions to simplify how the application draws its databases. Analyze existing data access patterns, choose appropriate library capabilities, and structure usage to reduce repetitive code and configuration. Own the approach for organizing database interactions so that data operations are clear, more consistent, and easier to evolve.
>
> **Outcomes**:
> - Integrated data access library into application code;
> - Refactored data access modules to use standardized abstractions;
> - Design note describing chosen database interaction approach;

1. **Pcbuilder**: Partially covered. The EF Core integration and the refactor to standard abstractions are strong. There is no design note.
2. **Pulse(server)**: Partially covered. The abstractions and the refactor are yours, but someone else did the library integration, and the design note is only a PR description.
3. **Event-book**: Partially covered. You configured and abstracted the EF Core and Identity that the scaffold provided. The repository refactor is small, and the design note is only a PR description.
4. **Todo**: Partially covered. The library is integrated, but there is no refactor and no design note.
- Not assessed: Pulse(client).

**Final verdict: Partially covered.** The only missing outcome everywhere is a committed **design note**.

### Validate data with tools and libraries; `middle`

> **Description**: Design and implement data validation logic using appropriate tools and libraries to enforce input constraints and business rules. Analyze validation requirements, choose suitable approaches, and integrate them into the application flow to prevent incorrect or inconsistent data from propagating. Evaluate validation coverage and edge cases to ensure data integrity across defined boundaries.
>
> **Outcomes**:
> - Implemented validation rules integrated into application modules;
> - Refactored data models to enforce structured constraints;
> - Automated tests covering validation scenarios and edge cases;

1. **Todo**: Covered.
2. **Pulse(server)**: Covered for rules and tests. The "refactored data models" outcome is weak.
3. **Pcbuilder**: Covered for rules and constraints. Edge-case tests exist only for the Register and Login validators.
4. **Event-book**: Partially covered (weak to moderate). A FluentValidation rule for `CreateEventDto`, with no validation tests and no EF constraints.
- Not assessed: Pulse(client), although its `urlValidator` and its spec would fit.

**Final verdict: Covered.**

---

## Software - Development Environment

### Manage environments using built-in operating system tools; `key`, `trainee`

> **Description**: Set up and manage development environments using built-in operating system tools based on the requirements of the assigned task. Configure system settings, environment variables, and local resources so the application runs correctly and consistently during development.
>
> **Outcomes**:
> - Shell scripts configuring environment variables;
> - Configuration files updated for local development setup;

1. **Pcbuilder**: Partially covered. Config files for local development are strong; the repo has no shell scripts.
- Not assessed: Todo, Pulse(client), Pulse(server), Event-book.

**Final verdict: Partially covered.** It rests on a single source. A setup script (`.sh` or `.ps1`) would close it.

### Manage project dependencies with package managers; `key`, `junior`

> **Description**: Manage project dependencies using package managers to add, update, and remove libraries required for assigned features or fixes. Resolve version conflicts and ensure compatibility between dependencies and existing codebase. Keep dependency definitions consistent and up-to-date to prevent build or runtime issues.
>
> **Outcomes**:
> - Updated dependency configuration with required libraries;
> - Resolved version conflicts and adjusted dependency constraints in codebase;
> - Regenerated lock file reflecting consistent dependency tree;

1. **Event-book**: Partially covered. **A version mismatch was resolved** (`c28b248`, PR #42): net9 → net10, and Identity.Core 9.0.5 → 10.0.5. The auth and test packages were added and pinned, and there are `.nvmrc` and lock-file-based `npm ci` installs. No package was removed.
2. **Pcbuilder**: Partially covered. Libraries were added and lock files regenerated with each feature. No version-conflict resolution was found.
3. **Pulse(server)**: Partially covered. Packages were added, removed and version-aligned. The repo has no lock files.
4. **Todo**: Partially covered. Libraries were added with aligned versions and one npm lock was regenerated. No removal or conflict resolution was found.
- Not assessed: Pulse(client).

**Final verdict: Covered when the repos are combined.** Each file alone is partial. Event-book supplies the conflict resolution, Pulse(server) the removal, and Pcbuilder and Event-book the lock files. Lead with Event-book's `c28b248`.

### Debug applications using debugging tools and techniques; `key`, `junior`

> **Description**: Investigate application issues by reproducing defects, analyzing the execution flow, and identifying the root cause within the assigned component. Apply appropriate debugging techniques to fix the problem and verify that the solution resolves the issue without introducing regressions.
>
> **Outcomes**:
> - Fixed defect in application module code;
> - Added targeted logging and validation checks;
> - Test case reproducing and verifying the fix;

1. **Pcbuilder**: Partially covered. Real defect fixes with guards and logging, including a root-cause fix; no test reproduces any fix.
- Not assessed: Todo, Pulse(client), Pulse(server), Event-book.

**Final verdict: Partially covered.** It rests on a single source. Add a regression test that reproduces a fixed bug.

### Use version control tools to manage source code changes; `key`, `junior`

> **Description**: Use version control tools to track, commit, and organize source code changes for assigned tasks, manage branches, resolve conflicts, and keep the repository history clear so that team members can collaborate without losing or overwriting work. Maintain a structured commit history that reflects implemented changes and supports traceability.
>
> **Outcomes**:
> - Committed feature changes to repository;
> - Resolved merge conflicts in source code;
> - Branch containing isolated task-specific modifications;

1. **Pcbuilder**: Partially covered. Feature commits and per-task branches; no resolved merge conflicts.
- Not assessed: Todo, Pulse(client), Pulse(server), Event-book.

**Final verdict: Partially covered.** It rests on a single source. Event-book has a merge of yours (`a21325a`, which brought develop's routing changes in), and the Pulse repos likely have more. None were assessed for this competency.

### Containerize application for simplified distribution; `middle`

> **Description**: Containerize the application to package in its runtime, dependencies, and configuration into a portable unit for distribution. Define the container structure and runtime boundaries so the application runs consistently across different environments. Validate that containerized application starts, executes core flows, and can be shared for testing or deployment without additional local setup.
>
> **Outcomes**:
> - Container configuration files added to repository;
> - Application builds and runs successfully in container;
> - Startup and environment configuration adapted for container runtime;

1. **Pcbuilder**: Covered.
2. **Event-book**: Covered. API and client Dockerfiles, compose, and CI smoke tests. There is no non-root `USER` and no `HEALTHCHECK`, the API URL is hard-coded, and the smoke tests check health only.
3. **Pulse(server)**: Partially covered. You adapted the startup for the container runtime and built the image pipeline; other people created the container files.
4. **Todo**: Partially covered. Only the database is containerized.
5. **Pulse(client)**: Not found.

**Final verdict: Covered** (Pcbuilder, with Event-book as a second independent source).

### Distribute source code and changes using version control tools; `key`, `middle`

> **Description**: Distribute source code and incremental changes through a version control system by structuring commits, branches, and integration for assigned features or fixes. Analyze and resolve conflicts when integrating parallel work, preserving a clear and traceable history of changes. Manage repository structure and change sets to support collaboration, rollback, and auditability across the codebase.
>
> **Outcomes**:
> - Structured commits and branches containing implemented changes;
> - Integrated changes with the resolved merge conflicts in the codebase;
> - Repository history showing traceable changes linked to tasks;

1. **Pcbuilder**: Partially covered. Structured branches and PRs, a restructure that preserves history, and SHA-tagged deploys. No conflict resolution, and weak links to tasks.
- Not assessed: Todo, Pulse(client), Pulse(server), Event-book.

**Final verdict: Partially covered.** It rests on a single source. Pulse PRs that are linked to issues (for example PR #49 → Issue 129) would strengthen the "links to tasks" part if this were assessed there.

---

## Software - Framework Implementation

### Manage applications with framework command line interfaces; `key`, `trainee`

> **Description**: Use framework command line interfaces to create, run, and update application components based on the assigned task. Execute common commands to manage configuration, build processes, and local application lifecycle following team conventions.
>
> **Outcomes**:
> - Updated project configuration via CLI commands;
> - Generated and modified application files;

1. **Pcbuilder**: Covered. Output of `dotnet ef` migrations, `dotnet new`/`sln` scaffolding and CLI use in CI.
2. **Pulse(client)**: Partially covered. The `@angular/localize` setup in angular.json, `ng extract-i18n` output and the README CLI workflow.
3. **Todo**: Partially covered. The CLI artifacts are clear, but which command produced each is inferred.
4. **Event-book**: Partially covered. The regenerated EF migrations and the CLI steps in CI, all inferred; no `ng generate` output.
5. **Pulse(server)**: Partially covered (weak). Inferred only from the shape of the changes and from CI.

**Final verdict: Covered** (Pcbuilder, with Pulse(client) as Angular support).

### Apply security practices and approaches to protect the application with framework; `key`, `junior`

> **Description**: Apply built-in security practices provided by the framework to protect application components based on defined requirements. Configure authentication, authorization, input validation, and data protection mechanisms to prevent common vulnerabilities. Review and update existing code to address identified security gaps and ensure the application handles sensitive data safely.
>
> **Outcomes**:
> - Implemented authentication and authorization configuration in application code;
> - Added input validation and data protection logic to relevant modules;
> - Updated existing components to address identified security vulnerabilities;

1. **Todo**: Covered for authentication, authorization, validation and data protection. The "fixed vulnerabilities" outcome is partial, and **an IDOR on to-do items is still open**.
2. **Pcbuilder**: Partially covered. All four areas are strong, "fixed identified vulnerabilities" is weak, and **two protections are commented out**.
3. **Pulse(server)**: Partially covered. Validation, data protection and config hardening are yours; none of the authentication or authorization is.
4. **Event-book**: Partially covered. Your auth flow (PR #21) uses the Identity defaults, with no `[Authorize]` or policies of yours and no security review fix.
- Not assessed: Pulse(client).

**Final verdict: Covered** (Todo). Fixing the open IDOR in Todo, with a test, would also close the "fixed vulnerabilities" outcome. Re-enable the commented-out protections in Pcbuilder before anyone reviews that code.

### Use framework capabilities to implement basic navigation; `key`, `junior`

> **Description**: Use framework capabilities to implement basic navigation flows based on defined requirements, configure routes, and link views so users can move between screens consistently and without errors.
>
> **Outcomes**:
> - Navigation structure implemented in application code;
> - Routing configuration added for defined views;
> - Basic navigation tests covering main flows;

1. **Todo**: Partially covered. The routing, a guard and the navigation flows are yours, and the guard and `router.navigate` are tested. There is no route-level test.
2. **Pcbuilder**: Partially covered. The routing is fully yours; there are no navigation tests.
3. **Pulse(server)**: Not found. The repo has no UI; at most, cite it as "API route configuration".
4. **Event-book**: Not found. `app.routes.ts` has no commits by you, and PR #49 "refactor-frontend-routes" only changed environment files.
- Not assessed: Pulse(client).

**Final verdict: Partially covered.** One route-level test, using `RouterTestingHarness` or similar, would close it in Todo.

### Extend basic server capabilities with middleware; `key`, `middle`

> **Description**: Extend server request handling by adding middleware components that introduce cross-cutting behaviors such as validation, logging, or authorization. Design and integrate middleware into the request processing pipeline, deciding how it interacts with existing handlers and execution order. Ensure the added behavior is consistent, testable, and does not break existing endpoints.
>
> **Outcomes**:
> - Middleware component integrated into request pipeline;
> - Updated server configuration registering new middleware;
> - Automated tests covering middleware behavior and edge cases;

1. **Todo**: Partially covered. The middleware is integrated and the pipeline is ordered. Only the client-side interceptor has tests; the backend middleware has none.
2. **Pcbuilder**: Partially covered. Custom middleware is registered in a sensible order. Tests cover only the MediatR `ValidationBehavior`.
3. **Pulse(server)**: Partially covered (weak). Pipeline configuration only (health endpoints, CORS); no custom middleware and no tests.
4. **Event-book**: Partially covered (weak). `Program.cs` pipeline edits only. No custom middleware, filters or interceptors, and no tests.
- Not assessed: Pulse(client).

**Final verdict: Partially covered.** No repo has tests for ASP.NET middleware. Add some with `TestServer`/`WebApplicationFactory` in Todo or Pcbuilder.

### Handle exceptions using framework capabilities; `key`, `middle`

> **Description**: Design and implement exception handling using built-in framework mechanisms to manage errors across application layers. Analyze different failure scenarios and choose appropriate handling strategies such as propagation, transformation, or recovery based on context. Structure error handling to provide meaningful feedback to consumers while preserving system stability and traceability.
>
> **Outcomes**:
> - Implemented centralized exception handling integrated into application code;
> - Refactor components to use consistent framework-based error handling patterns;
> - Document error classification and handling approach in a technical design note;

1. **Todo**: Partially covered. Centralized handling and a refactor to a shared error mapping. There is no design note, and the framework integration is thin.
2. **Pcbuilder**: Partially covered. Centralized handling with `Result<T>`, but through custom middleware instead of `IExceptionHandler`/`ProblemDetails`. There is no design note.
3. **Pulse(server)**: Partially covered. You handled errors in your own layers; the centralized handling is not yours.
4. **Event-book**: Partially covered. Compensation logic in the seeder with a generic `catch`. No centralized handling and no design note.
- Not assessed: Pulse(client).

**Final verdict: Partially covered.** A **design note** is missing in every repo. Moving to `IExceptionHandler` + `ProblemDetails` would also strengthen "framework capabilities".

---

## Software - Markup and Styling

### Add styling to template document; `middle`

> **Description**: Add styling rules to a template document based on provided requirements and team conventions. Apply layout, typography, and visual adjustments so the document displays correctly and matches the expected design.
>
> **Outcomes**:
> - Updated template file with applied styling rules;
> - Styled document renders correctly according to requirements;

1. **Todo**: Covered. Styling is applied across the templates, with no visual verification.
2. **Pulse(client)**: Partially covered (weak). About 26 SCSS lines in a stylesheet someone else wrote.
- Not assessed: Pcbuilder, Pulse(server), Event-book.

**Final verdict: Covered** (Todo).

### Handle overflowing content on a page; `middle`

> **Description**: Handle overflowing content on a page by applying appropriate markup and styling adjustments based on the signed requirements. Ensure that text, media, and containers display correctly within their boundaries and do not break the page layout.
>
> **Outcomes**:
> - Updated markup and styles to control overflow behavior;
> - Page sections render correctly without layout breakage;

1. **Todo**: Partially covered. Overflow handling is applied deliberately across the UI, but all in one commit (8bad369), with no later fix and no visual test.
2. **Pulse(client)**: Partially covered (weak). One 2-line `nowrap` → `overflow-wrap: anywhere` fix, prompted by a review comment.
- Not assessed: Pcbuilder, Pulse(server), Event-book.

**Final verdict: Partially covered.** Add a targeted overflow fix, such as ellipsis on long names or URLs with `min-width: 0`, plus a narrow-viewport test.

### Use basic box model and handle margin collapsing; `middle`

> **Description**: Use the basic box model to control spacing, borders, and element dimensions in assigned layout tasks. Handle margin collapsing correctly to avoid unexpected gaps and ensure that page structure matches the provided design.
>
> **Outcomes**:
> - Styled layout applying box model properties;
> - Fixed margin collapsing issues in page styles;

1. **Todo**: Partially covered. The box model is applied throughout, but margin collapsing is avoided only implicitly.
2. **Pulse(client)**: Partially covered. The footer is spaced with margin and padding, and no margin-collapsing fix was found.
- Not assessed: Pcbuilder, Pulse(server), Event-book.

**Final verdict: Partially covered.** **No explicit margin-collapsing fix exists anywhere.** That is the outcome to produce, for example `display: flow-root` or parent padding, with the reason explained in the PR.

---

## Software - Code-Based Testing

### Apply community-recommended practices and methodologies for automating testing; `key`, `junior`

> **Description**: Apply community-recommended practices and methodologies when writing and maintaining automated tests for assigned features. Structure, name, and organize tests according to accepted patterns to improve readability, reliability, and long-term maintainability of the test suite.
>
> **Outcomes**:
> - Automated tests implemented following recommended structure and conventions;
> - Existing tests refactored to align with accepted patterns;
> - Test coverage report reviewed with identified gaps addressed;

1. **Todo**: Partially covered. The conventions and the refactor of existing tests are well supported. No coverage report review.
2. **Pulse(server)**: Partially covered. Conventions are followed and there is one refactor of existing tests. No coverage review.
3. **Event-book**: Partially covered. **You wrote the PR-validation CI** (79 of 79 lines), which runs the backend and client tests on every PR and blocks deployment. No coverage collection, and no AAA markers.
4. **Pcbuilder**: Partially covered. A conventional xUnit suite runs in CI, but there is no refactor and no coverage review.
- Not assessed: Pulse(client).

**Final verdict: Partially covered.** **A coverage report review is missing everywhere.** Event-book's CI already lists `coverlet.collector`, so adding `--collect:"XPlat Code Coverage"` plus a report step there would be the cheapest fix.

### Structure tests using framework capabilities; `key`, `junior`

> **Description**: Structure automated tests using capabilities provided by the testing framework to organize cases, share setup logic, and manage test data for the assigned component. Apply grouping, lifecycle management, and reusable configurations to keep tests clear, isolated, and easy to maintain as the codebase evolves.
>
> **Outcomes**:
> - Test suite organized with logical grouping and shared setup;
> - Reusable test fixtures or helpers implemented in code;
> - Updated test coverage for new functionality without duplication;

1. **Pulse(server)**: Covered. Shared setup and helpers are strong; no `IClassFixture` or `[Trait]`.
2. **Todo**: Partially covered. `[Theory]` and `describe`/`beforeEach` are used well, but the helpers are duplicated in each file.
3. **Pcbuilder**: Partially covered. Logical grouping, but the xUnit structuring features themselves are not used.
4. **Event-book**: Partially covered. Only `[Fact]` and a constructor; the one `[Theory]` belongs to someone else.
- Not assessed: Pulse(client).

**Final verdict: Covered** (Pulse(server)).

### Use assertions to validate test outcomes; `key`, `junior`

> **Description**: Use assertions in automated tests to validate that implemented functionality produces the expected results based on requirements. Apply appropriate assertion types to check outputs, state changes, and error conditions so that defects are detected early and test behavior is explicit.
>
> **Outcomes**:
> - Test cases updated with appropriate assertions;
> - Implemented negative and edge case assertions in tests;
> - Failing and passing test results reflecting expected behavior;

1. **Todo**: Covered. All six assertion categories are present, and the existing assertions were improved (220c2e0). The stale failures show the assertions catching a change in behavior.
2. **Pcbuilder**: Covered. Varied assertions, including negative and edge cases, and the run passes.
3. **Pulse(server)**: Covered.
4. **Event-book**: Covered. FluentAssertions and Moq verifications. No `Assert.*`, and the smoke tests check status codes only.
- Not assessed: Pulse(client).

**Final verdict: Covered.** This is the strongest competency in the set: four independent sources.

### Use dummy data for testing; `key`, `junior`

> **Description**: Use dummy data to validate application behavior under different scenarios for the assigned feature or component. Create and maintain representative test inputs that simulate real-world and edge case conditions to verify correctness and prevent regressions.
>
> **Outcomes**:
> - Test cases implemented with representative dummy data;
> - Dummy data generators or fixtures added to test codebase;
> - Updated documentation describing covered scenarios;

1. **Pulse(server)**: Covered. Representative and edge-case data plus fixtures; documentation of the scenarios is weak.
2. **Event-book**: Covered according to its file. However, all the data is inline, the same `RegisterDto` is copy-pasted, and there are no builders or fixtures. The evidence is closer to Todo's than the verdict suggests.
3. **Todo**: Partially covered. Varied data with local builders, but no shared fixtures and no scenario documentation.
4. **Pcbuilder**: Partially covered. Inline data with edge cases, but no generators, no fixtures and no documentation.
- Not assessed: Pulse(client).

**Final verdict: Covered** (Pulse(server)).

### Use unit test techniques; `key`, `junior`

> **Description**: Write and execute unit tests for implemented functionality based on requirements and unexpected behavior. Cover typical flows, edge cases, and error conditions to verify that the code works as intended. Maintain and update tests when the related code changes to prevent regressions and keep the functionality reliable.
>
> **Outcomes**:
> - Implemented unit tests covering business logic scenarios;
> - Refactored code to improve testability;
> - Test suite run successfully with new tests;

1. **Pulse(server)**: Covered.
2. **Event-book**: Covered. AuthService unit tests with mocks and `Callback` capture. Nothing is parameterised, and some of your tests were later replaced.
3. **Todo**: Partially covered. Strong business-logic tests, but no refactor for testability, and the suites are not fully green.
4. **Pcbuilder**: Partially covered. Tests exist and pass, but coverage is narrow and there is no testability refactor.
- Not assessed: Pulse(client).

**Final verdict: Covered** (Pulse(server), with Event-book as support).

---

## Software - Application Design

### Create components and modules using basic design techniques; `trainee`

> **Description**: Create components and modules based on given requirements using basic design techniques and team conventions. Structure the code clearly so it's easy to understand. Extend and integrate with other parts of the system.
>
> **Outcomes**:
> - Implemented component matching specific requirements;
> - Integrated module with existing codebase;

1. **Pulse(client)**: Covered. `EditMonitorPanelComponent` plus the shared form panel, integrated into the monitor module (PR #49, merged).
2. **Pcbuilder**: Covered.
3. **Todo**: Covered.
4. **Pulse(server)**: Covered.
5. **Event-book**: Covered. The category flow and the `IdentitySeeder` (which has 3 tests). Your code is mixed with others' in `EventService` (39 of 222 lines).

**Final verdict: Covered.** All five repos cover it.

### Create reusable structures by applying design strategies and methodologies; `junior`

> **Description**: Create reusable structures by applying appropriate design strategies and methodologies based on functional and non-functional requirements. Structure components and interactions so they can be added or adapted without rework in similar scenarios. This work reduces duplication and supports consistent implementation across related features.
>
> **Outcomes**:
> - Implemented reusable component module used in multiple features;
> - Refactored existing code to apply a consistent design structure;
> - Tests covering the reusable structure with passing results;

1. **Pcbuilder**: Covered. Structures reused across features, an explicit extraction refactor, and passing tests.
2. **Pulse(server)**: Covered.
3. **Pulse(client)**: Covered. `MonitorFormPanelComponent` is shared by create and edit, and `urlValidator` is shared, but the reuse stays within one feature area.
4. **Todo**: Partially covered. The reuse and the refactor are proven, but most reusable pieces have no tests.
5. **Event-book**: Partially covered. `ConfigService` is used in 3 places and the colour utility in 2. Only `MockHelpers` is tested, and the CI steps are copy-pasted.

**Final verdict: Covered** (Pcbuilder, with Pulse(server) and Pulse(client) as support).

### Implement solutions based on different requirements types; `junior`

> **Description**: Implement solutions based on functional and non-functional requirements, translating them into working application behavior for the assigned scope. Handle different requirements such as business rules validation, performance expectations, and edge cases within a feature or component. Verify that the implemented solution satisfies the stated acceptance criteria and integrates correctly with existing parts of the system.
>
> **Outcomes**:
> - Implemented feature covering functional and non-functional requirements;
> - Added validation and error handling logic;
> - Test covering implemented scenarios in project;

1. **Pulse(client)**: Covered. Built against an explicit PR DoD, with validators, the Error→Enabled business rule, server-error mapping, 10 spec cases and the i18n/a11y non-functional requirements.
2. **Pulse(server)**: Covered for functional and non-functional requirements, validation, error handling and tests. Performance expectations were not found.
3. **Todo**: Covered, through one feature end to end (authentication). The requirements are inferred.
4. **Event-book**: Partially covered. Strong for PR #21 (auth, with tests); PR #48 (categories) and PR #42 (CI) have no tests, and Issue #47 has no criteria.
5. **Pcbuilder**: Partially covered. The auto-builder covers functional and non-functional requirements, but has no tests.

**Final verdict: Covered** (Pulse(client)).

---

## Software - Data Storages

### Select data from a database using query language; `key`, `trainee`

> **Description**: Write and execute queries to retrieve required data from a database based on given requirements. Verify that the returned results match the expected fields and conditions for the assigned task.
>
> **Outcomes**:
> - Working queries retrieving required records;
> - Updated data access code returning filtered results;

1. **Pcbuilder**: Covered. LINQ-to-SQL with filters and projections across several modules.
2. **Todo**: Covered. LINQ-to-Entities; no hand-written SQL.
3. **Pulse(server)**: Partially covered. One solid filtered multi-table SELECT; the rest is thin.
4. **Event-book**: Partially covered. Category lookups and an event-list `Include` fix. Someone else wrote the multi-condition filters, and there are no tests.
- Not assessed: Pulse(client).

**Final verdict: Covered.**

### Create and modify database objects; `key`, `junior`

> **Description**: Create and modify database objects such as tables, views, and indexes based on feature and change requirements. Update existing structures to support new functionality while preserving data correctness and system behavior.
>
> **Outcomes**:
> - Created and updated tables and indexes in codebase;
> - Migration scripts applied successfully without data issues;
> - Queries adjusted to reflect updated schema structure;

1. **Pcbuilder**: Covered. Many tables and indexes created through migrations, with data-safe defaults and a back-fill. No views.
2. **Pulse(server)**: Covered. Tables, indexes, constraints and query adjustments. No views.
3. **Event-book**: Partially covered. Identity tables with Guid keys and the category join, all EF-generated. The data was **not preserved**; a documented database reset was required.
4. **Todo**: Partially covered. Nothing records the migrations being applied, and two migrations would fail on databases that already hold data.
- Not assessed: Pulse(client).

**Final verdict: Covered.**

### Generate Dummy Data for Testing Environments; `junior`

> **Description**: Create and maintain dummy datasets for testing environments on functional and data requirements. Ensure the generated data reflects realistic structure and edge cases so features can be validated reliably. Update datasets when data models or business rules change to keep tests relevant and stable.
>
> **Outcomes**:
> - Data generation module producing realistic datasets;
> - Automated seeding logic integrated into test setup;
> - Sample datasets documented for QA usage;

1. **Pulse(server)**: Partially covered. Config-gated dev seeding and seed scripts are yours; the dataset is small, with no edge cases.
2. **Event-book**: Partially covered (weak). Only the Identity/admin seeder, with tests. No events, venues or categories dataset, and no Bogus or `HasData`.
3. **Todo**: Not found. Only weak in-memory test builders.
4. **Pcbuilder**: Not found. Only a bootstrap seed for the admin account and roles.
- Not assessed: Pulse(client).

**Final verdict: Partially covered.** This is the weakest Data Storages item. Extending the Pulse(server) or Event-book seeder with a realistic, edge-case dataset (for example with Bogus) would close it.

### Order and group data from a database using query language; `key`, `junior`

> **Description**: Write database queries that order and group data according to feature requirements. Apply sorting and aggregation to return structured, meaningful results for reports, screens, and downstream processing. Verify that query output matches the expected business logic and handles common edge cases.
>
> **Outcomes**:
> - Implemented queries with ordering and grouping logic in the codebase;
> - Updated data access layer to return aggregated and sorted results;
> - Tests covering grouped and ordered query results;

1. **Pcbuilder**: Partially covered. Server-side ordering and some grouping and aggregation, but no tests.
2. **Todo**: Partially covered. Ordering only; no grouping or aggregation at the database level.
3. **Pulse(server)**: Not found.
4. **Event-book**: Not found.
- Not assessed: Pulse(client).

**Final verdict: Partially covered.** Need a `GroupBy` + aggregate query that runs in the database, with a test. Event-book's "events grouped by category" idea would fit.

### Implement and modify database structure; `key`, `middle`

> **Description**: Design and implement changes to the database structure based on evolving functional and non-functional requirements. Analyze data relationships and constraints to choose appropriate structures that support data integrity and performance. Modify existing schemas and related artifacts while preserving compatibility with current application behavior and stored data.
>
> **Outcomes**:
> - Updated schema definitions reflecting new requirements;
> - Implemented migration scripts adjusting existing structures;
> - Data validation results confirming structural consistency;

1. **Pulse(server)**: Partially covered. Solid schema design and additive migrations; "data validation results" is indirect only.
2. **Pcbuilder**: Partially covered. Solid relationships and constraints, but **two migrations may have lost existing data** and there are no validation results.
3. **Todo**: Partially covered. Strong on changing existing structures, but no records of a migration or database check being run.
4. **Event-book**: Partially covered. A shared-key design and a string→Guid key change. The data was not preserved, and there is no design note. A reviewer's Guid concern went unanswered, and the tests use `EnsureCreated` rather than the migrations.
- Not assessed: Pulse(client).

**Final verdict: Partially covered.** "Data validation results" are missing everywhere. Record a migration run plus a post-migration check.

---

## Software - Cloud Environment

### Access cloud environment for developing and debugging; `junior`

> **Description**: Access the assigned cloud environment to develop, run, and debug application functionality based on task requirements. Configure project settings and credentials to connect the application to required cloud resources and verify the changes can be tested in that environment. Identify and resolve environment-related issues that block development to enable smooth feature implementation and troubleshooting.
>
> **Outcomes**:
> - Application configured to run in cloud development environment;
> - Updated project configuration enabling remote debugging sessions;
> - Documented environment access and setup steps for the team;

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
