# Performance Review Evidence

> Repo: ToDoList · Identity: viktorpekhun <129255792+viktorpekhun@users.noreply.github.com> · Generated 2026-11-25 · Do not commit.

## Software - Coding and Programming

### Manage collections of data using language; `key`, `trainee`

> **Description**: Manage collection of data in the code by creating, updating, and accessing them based on task requirements. Use appropriate collection types to store and process data correctly for the assigned functionality.
>
> **Outcomes**:
> - Implement a data collection handling in a signed module;
> - updated logic to add, modify, and retrieve collection items correctly;

- **Status:** Done
- **Verdict:** Covered for backend C# collections. The frontend was not examined.
- **Evidence:**
  1. **Retrieving collection items with filtering, sorting and paging.** [GetToDoItemsQueryHandler.cs:18-58](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Todos/Handlers/GetToDoItemsQueryHandler.cs#L18). Commits 7b45168 (`.Include(t => t.Tags)`), daf7ca7 (group filter) and 220c2e0 (status/tag filter and sort). No PR.
     - Snippet: `if (request.TagIds is { Count: > 0 }) query = query.Where(t => t.Tags.Any(tag => request.TagIds.Contains(tag.Id)));` and a tuple `switch` for sorting. The result is projected with `Tags = t.Tags.Select(...).ToList()` into `PaginatedList<ToDoItemDto>.CreateAsync`.
     - Matches "retrieve collection items correctly". *Spot-check: blame on lines 18–30 confirmed by orchestrator.*
  2. **Modifying a many-to-many collection.** [UpdateToDoItemCommandHandler.cs:20-34](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Todos/Handlers/UpdateToDoItemCommandHandler.cs#L20). Commits 7b45168, daf7ca7 and 2003af9.
     - Snippet: `var tags = request.TagIds is { Count: > 0 } ? await context.Set<Tag>().Where(t => request.TagIds.Contains(t.Id)).ToListAsync(...) : new List<Tag>(); entity.Tags = tags;`
     - Matches "modify collection items".
  3. **Adding items, plus a user-scoped list.** [AddTagCommandHandler.cs:15-32](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Tags/Handlers/AddTagCommandHandler.cs#L15). Commit 7b45168.
     - Snippet: `context.Set<Tag>().Add(entity); await context.SaveChangesAsync(...)`.
     - Related: [GetTagsQueryHandler.cs:15-31](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Tags/Handlers/GetTagsQueryHandler.cs#L15), `.Where(t => t.UserId == request.UserId).OrderBy(t => t.Name)`. Blame was not run on this file (single-author repo).
  4. **Groups CRUD handlers** (`Features/Groups/Handlers/*`). Commits daf7ca7 and de50886. Weak, because the code is not quoted.
  5. **Unit tests for these handlers** in `tests/Application.UnitTests`. Commits 6938151 and 220c2e0. Weak, because the tests were not read.
- **Gaps:**
  - The "signed module" wording has no explicit artifact. There are no PRs or issues.
  - The domain `ICollection<Tag>` and the EF many-to-many configuration are not quoted.
  - Frontend array handling was not reviewed.
  - Items 4 and 5 are weak.
- **Excluded:** None. The repo has a single author.
- **Suggestion:** Read the todo and tag handler tests in `tests/Application.UnitTests` and `src/frontend/src/app/core/services/view-state.service.ts` for frontend array handling. Blame both before citing them.

### Store, reuse, and operate on basic data types; `key`, `trainee`

> **Description**: Store values using basic data types and apply simple operations to them based on task requirements. Use appropriate types for numbers, text, and logical values to ensure the program produces correct and predictable results.
>
> **Outcomes**:
> - Variables and constants implemented using appropriate basic data types;
> - Functions or code blocks performing correct operations on stored values;

- **Status:** Done
- **Verdict:** Covered. The constants part is weak.
- **Evidence:**
  1. **Pagination arithmetic with `int`, `double` and `bool`.** [PaginatedList.cs:11-20](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Common/Models/PaginatedList.cs#L11). Commit 2003af9.
     - Snippet: `public bool HasNextPage => PageNumber < TotalPages;` and `TotalPages = (int)Math.Ceiling(count / (double)pageSize);`
     - The explicit cast to `double` stops the division truncating, so the result is correct and predictable. *Spot-check: blame confirmed by orchestrator.*
  2. **Safe parsing of a config string to `int`, then `DateTime` arithmetic.** [LoginCommandHandler.cs:41-48](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Auth/Handlers/LoginCommandHandler.cs#L41). Commit 4c65e6b.
     - Snippet: `if (!int.TryParse(_configuration["Jwt:ExpirationInDays"], out int expirationDays)) throw new InvalidOperationException(...)` and `ExpiresAt = DateTime.UtcNow.AddDays(expirationDays)`.
  3. **Domain entity with deliberately chosen types.** [ToDoItem.cs:7-13](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Domain/Entities/ToDoItem.cs#L7). Commits 099c835, 2003af9, daf7ca7, 4c65e6b and 8bad369.
     - Snippet: `Guid Id`, `string Title = string.Empty`, `string? Description`, `DateTime? DueDate`, `ToDoItemStatus Status`.
     - Related: [ToDoItemStatus.cs](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Domain/Shared/Enums/ToDoItemStatus.cs) defines `enum ToDoItemStatus : byte { ToDo = 0, InProgress = 1, Done = 2 }`.
  4. **Computed `bool` state.** [RefreshToken.cs:9-14](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Domain/Entities/RefreshToken.cs#L9).
     - Snippet: `public bool IsActive => !IsRevoked && !IsExpired;`
     - Blame was not run (likely 4c65e6b, single-author repo).
  5. **Operations on stored values.** [UpdateToDoItemCommandHandler.cs:30-37](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Todos/Handlers/UpdateToDoItemCommandHandler.cs#L30). Commits 2003af9, daf7ca7 and 7b45168.
     - Snippet: `entity.Status = request.Status; entity.UpdatedAt = DateTime.UtcNow;`
- **Gaps:**
  - Constants are weak. The only ones are `private const string RefreshTokenCookieName` in [AuthController.cs:13](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Controllers/AuthController.cs#L13) and `DatabaseOptions.SectionName`.
  - There is no standalone numeric business logic and no `decimal` data.
  - The frontend TypeScript was not examined.
- **Excluded:** None. The repo has a single author.
- **Suggestion:** Extract magic strings and numbers into named constants. Alternatively, add a small tested helper, such as a due-date status with `const` thresholds, that returns overdue, due today or days remaining as an `int`. Also check the frontend TS for typed `const` and `enum` use (commits 8bad369 and 3b9d81c).

### Use and maintain language operators and comments; `key`, `trainee`

> **Description**: Write and update code using appropriate language operators to implement required logic for assigned tasks. Add and maintain clear comments that explain the purpose of non-obvious code sections so others can understand and modify them safely.
>
> **Outcomes**:
> - Working code using appropriate language operators;
> - Updated module with clear inline comments;

- **Status:** Done
- **Verdict:** Partially covered. The operators outcome is covered. The comments outcome is weak.
- **Evidence:**
  1. **Language operators in the filter and sort handler.** [GetToDoItemsQueryHandler.cs:23-39](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Todos/Handlers/GetToDoItemsQueryHandler.cs#L23). Commit 220c2e0, with lines 20-21 from daf7ca7.
     - It uses a property and relational pattern (`is { Count: > 0 }`), a tuple `switch` expression with a discard (`(_, SortDirection.Asc) => ...`, `_ => query.OrderByDescending(t => t.UpdatedAt)`), `HasValue` null-safe checks and lambda predicates.
     - *Spot-check: blame on lines 23–39 confirmed by orchestrator.*
  2. **Explanatory trailing comments in tests.** Commit 6938151.
     - [GetToDoGroupsQueryHandlerTests.cs:106](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Groups/Queries/GetToDoGroupsQueryHandlerTests.cs#L106): `groups.AddRange(BuildGroups(5)); // groups belonging to other users`. *Spot-check: blame confirmed.*
     - Similar comments at [GetToDoGroupsQueryHandlerTests.cs:123](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Groups/Queries/GetToDoGroupsQueryHandlerTests.cs#L123) and in `Tags/Queries/GetTagsQueryHandlerTests.cs` (lines 106 and 146).
     - `Todos/Queries/GetToDoItemsQueryHandlerTests.cs` (lines 105 and 151) has the same kind of comment. Blame was not run there, but 220c2e0 is the likely source.
  3. **Frontend template section comments.** Commit 8bad369. Weak, because they are layout labels only.
     - [login.component.html:2](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/login/login.component.html#L2): `<!-- Left decorative panel -->`, and line 16: `<!-- Right form panel -->`.
     - `register.component.html` has the same comments.
- **Gaps:**
  - Production C# and TS have no comments, excluding migrations. The non-obvious switch and pattern logic, the validators and the JWT/auth code are uncommented.
  - No commit updates an existing comment.
  - The operator evidence comes from a single handler.
  - The `// Arrange / Act / Assert` markers are not counted.
- **Excluded:** None. The repo has a single author.
- **Suggestion:** Add a comment block to `GetToDoItemsQueryHandler` explaining the optional filters, the "any selected tag" semantics and the `UpdatedAt` default sort. Add `///` XML docs to the handlers, the `Result` type and the auth/JWT service, as a follow-up commit.

### Use basic structures for storing and reusing information; `key`, `trainee`

> **Description**: Use basic language structures such as variables and simple collections to store information required for the assigned task. Reuse the stored data within the program logic to avoid duplication and keep the solution clear and consistent.
>
> **Outcomes**:
> - Source code storing data in variables and collections;
> - Program logic reusing stored values across functions;

- **Status:** Done
- **Verdict:** Covered. The evidence is frontend only.
- **Evidence:**
  1. **Status-order lookup map defined once and reused in sorting.** [todos.component.ts:66](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todos.component.ts#L66) and [todos.component.ts:80](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todos.component.ts#L80). Commit 8bad369.
     - Snippet: `readonly statusOrder: Record<string, number> = { 'ToDo': 0, 'InProgress': 1, 'Done': 2 };` then `cmp = this.statusOrder[a.status] - this.statusOrder[b.status];`
     - Related in the same file and commit:
       - [line 52](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todos.component.ts#L52): the `statuses` array, reused for the filter UI.
       - [line 25](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todos.component.ts#L25): `todos = signal<ToDoItem[]>([])`, reused by `sortedTodos`, `pagedTodos` and `totalPages`.
       - [line 115](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todos.component.ts#L115): `new Set(this.tags().map(t => t.id))`.
     - *Spot-check: blame on lines 66 and 80 confirmed by orchestrator.*
  2. **Shared constant reused across the form logic.** [constants.ts:1](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/shared/constants.ts#L1) defines `export const TAG_COLOR_OPTIONS = [...]`. Commit 699b806.
     - It is reused in [tag-form.component.ts:16](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/shared/components/tag-form/tag-form.component.ts#L16), [:19](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/shared/components/tag-form/tag-form.component.ts#L19) and [:39](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/shared/components/tag-form/tag-form.component.ts#L39) for the options, the default value and the reset.
     - *Spot-check: blame on line 1 confirmed.*
  3. **Shared state service reused across components.** [view-state.service.ts:4](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/core/services/view-state.service.ts#L4): `selectedGroupId = signal<string | null>(null); showAddTask = signal(false);`. Blame shows 8bad369 and daf7ca7; the first commit is not pinned.
     - It is read in `sidebar.component.html`, [topbar.component.ts:17](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/core/topbar/topbar.component.ts#L17), [todo-form.component.ts:60](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todo-form/todo-form.component.ts#L60) and [todos.component.ts:123](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todos.component.ts#L123).
  4. **The `pageNumbers` computed value** reuses `totalPages()` and `currentPage()`. [todos.component.ts:97](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todos.component.ts#L97), commit 8bad369. Weak.
- **Gaps:**
  - The backend was not inspected for this topic.
  - No commit is an explicit "avoid duplication" refactor.
  - Item 4 is weak.
  - There are no PRs.
- **Excluded:** None. The repo has a single author.
- **Suggestion:** Extract the duplicated `statuses` / `statusOrder` definitions in `todos.component.ts` into a single typed constant in `shared/constants.ts`. That would show "avoid duplication" explicitly.

### Apply and maintain control flow structures; `key`, `junior`

> **Description**: Apply control flow structures such as conditionals, loops, and branching logic to implement required behavior in assigned tasks. Maintain and update existing control flow to keep the code clear, correct, and aligned with changing requirements.
>
> **Outcomes**:
> - Implemented conditional and looping logic in assigned components;
> - Refactored existing control flow to remove redundant or unreachable branches;
> - Unit tests covering alternative execution paths passing successfully;

- **Status:** Done
- **Verdict:** Partially covered. Conditionals and branching are covered. The refactor that removes redundant branches is weak. 148 of 149 tests pass, with 1 stale failure.
- **Evidence:**
  1. **Conditional filters and tuple `switch` sorting.** [GetToDoItemsQueryHandler.cs:20-39](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Todos/Handlers/GetToDoItemsQueryHandler.cs#L20). Commits 220c2e0 and daf7ca7.
     - Snippet: `if (request.Status.HasValue) ...`, `if (request.TagIds is { Count: > 0 }) ...`, and `(request.SortBy, request.SortDirection) switch { ..., (_, SortDirection.Asc) => ..., _ => query.OrderByDescending(t => t.UpdatedAt) }`.
     - This replaced the earlier hard-coded `OrderByDescending(UpdatedAt)`, so it counts as maintaining and updating control flow.
     - *Spot-check: blame on lines 18–39 confirmed by orchestrator.*
  2. **Unit tests for the alternative paths.** [GetToDoItemsQueryHandlerTests.cs:99-214](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Todos/Queries/GetToDoItemsQueryHandlerTests.cs#L99). Commit 220c2e0.
     - Tests: `FilterByToDoGroupId`, `FilterByStatus`, `FilterByTagIds`, `SortByTitleAscending`, `ReturnEmptyList_WhenNoItemsMatchFilter` and `ReturnEmptyList_WhenPageNumberIsBeyondTotalPages`.
     - *Spot-check: blame on lines 120 and 170 confirmed.*
     - Commit 6938151 adds about 1,964 lines of auth, groups and tags handler and validator tests, covering the success, failure, NotFound and validation branches.
     - Worker's `dotnet test` run: **148 passed, 1 failed**. The failing test is `UpdateToDoItemCommandValidatorTests.Should_HaveError_WhenToDoGroupIdIsEmpty` ([UpdateToDoItemCommandValidatorTests.cs:81](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Todos/Validators/UpdateToDoItemCommandValidatorTests.cs#L81)). It is stale because 8bad369 made `ToDoGroupId` nullable and dropped the rule.
  3. **Auth guard clauses.** `Features/Auth/Handlers/*`, commit 4c65e6b. Line numbers were not pinned.
     - Snippet: `if (user is null || string.IsNullOrEmpty(user.PasswordHash) || !BCrypt.Net.BCrypt.Verify(...))`, then `if (refreshToken.IsRevoked) ... if (refreshToken.IsExpired)`.
     - Tests are in 6938151.
  4. **Frontend branching and a loop.**
     - [todos.component.ts:68-86](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todos.component.ts#L68): the if/else-if sort comparator.
     - [todos.component.ts:97-107](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todos.component.ts#L97): the pagination `for` loop with ellipsis conditions.
     - [todos.component.ts:203-211](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todos.component.ts#L203): the sort toggle.
     - All are from commit 8bad369. The frontend tests were not run.
  5. **Control-flow bug fixes.**
     - 9e78d47 changes the condition in [auth.interceptor.ts](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/auth.interceptor.ts) to `... && !req.url.includes('/api/auth/logout')`, so a 401 on logout no longer triggers a refresh.
     - 3b9d81c adds `@if (selectedTag(); as tag) {...} @else {...}` in `todos.component.html`.
     - These are small changes.
- **Gaps:**
  - No commit explicitly removes redundant or unreachable branches. This is weak.
  - The backend has no loops.
  - The suite is not fully green.
  - The controller `IsFailure`/`NotFound` branches are boilerplate. These are weak.
  - There are no PRs.
- **Excluded:** None. The repo has a single author.
- **Suggestion:**
  - Fix the stale validator test expectation, not the code, so the suite is green.
  - Then make a small refactor commit. Either collapse the repeated controller `if (result.IsFailure) { if (Type == NotFound) ... }` blocks into the shared `ErrorResult` switch, or replace the if/else chain in `sortedTodos` with a lookup or `switch`. Add a test for each branch.

### Handle exceptions using language capabilities; `key`, `junior`

> **Description**: Handle runtime errors by applying the language's built-in exception mechanisms within the assigned feature or component. Structure error handling so failures are detected, reported, and managed in a way that prevents crashes and keeps the functionality predictable.
>
> **Outcomes**:
> - Implemented structured exception handling in the updated component;
> - Added custom exception types for domain-specific errors;
> - Added tests covering expected and failure scenarios;

- **Status:** Done
- **Verdict:** Partially covered. There is structured global handling and one custom exception, but no exception tests and no `try/catch`.
- **Evidence:**
  1. **Global exception handler.** [GlobalExceptionHandler.cs:9](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Middleware/GlobalExceptionHandler.cs#L9). Commit 2003af9.
     - It is registered via `AddExceptionHandler<GlobalExceptionHandler>()` at [Program.cs:32](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Program.cs#L32), with `app.UseExceptionHandler()` later in the file.
     - Snippet: `if (exception is ValidationException validationException) { logger.LogWarning(...); ... Status400BadRequest ... }` and otherwise `logger.LogError(exception, ...)` with a generic 500 ProblemDetails response.
     - Failures are detected, logged and turned into predictable responses. *Spot-check: blame confirmed by orchestrator.*
  2. **Custom `ValidationException`.** [ValidationException.cs:5](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Exceptions/ValidationException.cs#L5). Commit 2003af9.
     - It has an `IDictionary<string,string[]> Errors` property.
     - It is thrown from the MediatR pipeline at [ValidationBehaviour.cs:38](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Common/Behaviours/ValidationBehaviour.cs#L38): `throw new ValidationException(groupedErrors);`.
     - *Orchestrator correction: the worker cited line 100, but the file has 44 lines, and blame puts the throw at line 38 (2003af9).*
  3. **Domain errors through the `Result`/`Error` pattern.** [Error.cs:6](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Domain/Shared/Error.cs#L6): `record Error(string Code, string Message, ErrorType Type)`. Blame was not run (single-author repo).
  4. **Failure-scenario tests on the Result pattern.** [LoginCommandHandlerTests.cs:76](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Auth/Commands/LoginCommandHandlerTests.cs#L76). Commit 6938151.
     - Snippet: `result.Error!.Type.Should().Be(ErrorType.Unauthorized); _contextMock.Verify(x => x.SaveChangesAsync(...), Times.Never);`
     - There are also RefreshToken and Register (`ReturnConflictFailure_WhenEmailAlreadyTaken`) tests.
  5. **Fail-fast configuration guards.** [LoginCommandHandler.cs:41-42](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Auth/Handlers/LoginCommandHandler.cs#L41) throws `InvalidOperationException("Jwt:ExpirationInDays is missing or invalid.")`. Commit 4c65e6b. Weak.
     - Similar guards: `?? throw` in [Program.cs:64](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Program.cs#L64), and `UnauthorizedAccessException` in [BaseController.cs:31](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Controllers/BaseController.cs#L31).
- **Gaps:**
  - There are no tests for `ValidationException`, `ValidationBehaviour` or `GlobalExceptionHandler`.
  - There is only one custom exception, and it is not domain-specific. NotFound and Conflict errors use `Result`.
  - There is no `try/catch` in `src/backend`.
  - The handler maps only ValidationException to 400 and everything else to 500. This is weak.
- **Excluded:** None. The repo has a single author.
- **Suggestion:**
  - Add `ValidationBehaviour` tests: one that throws with errors grouped by property, and one that calls `next` when the request is valid.
  - Add `GlobalExceptionHandler` tests for the 400 and 500 paths.
  - Optionally add `NotFoundException` and `ConflictException`, mapped to 404 and 409.

### Handle user interaction with events handlers; `junior`

> **Description**: Handle user interactions by implementing and updating event handlers that respond to actions such as clicks, input changes, or submissions. Ensure that events trigger the correct behavior, update the application state as required, and prevent unintended side effects within the assigned functionality.
>
> **Outcomes**:
> - Implemented event handlers connected to UI elements for assigned feature;
> - Updated component logic to reflect user-triggered state changes;
> - Added tests covering expected event-driven behavior;

- **Status:** Done
- **Verdict:** Covered.
- **Evidence:**
  1. **Todo form drawer: submit, tag-toggle and backdrop-click handlers, with tests.** Commit 8bad369.
     - Wiring: [todo-form.component.html:13](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todo-form/todo-form.component.html#L13) has `(ngSubmit)="onSubmit()"`, and line 110 has `(click)="toggleTag(tag.id)"`.
     - Handlers: [todo-form.component.ts:68-108](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todo-form/todo-form.component.ts#L68).
     - Snippet: `onSubmit() { if (!this.title().trim()) return; ... this.isLoading.set(true); ... this.saved.emit(); }` and `onBackdropClick(event) { if ((event.target as HTMLElement).classList.contains('drawer-backdrop')) this.cancelled.emit(); }`. The tag-remove span also uses `$event.stopPropagation()`, which prevents side effects.
     - Tests: [todo-form.component.spec.ts:127-232](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todo-form/todo-form.component.spec.ts#L127). They cover `toggleTag` add and remove, create and edit submit, an empty title skipping the API call, and the backdrop click.
     - *Spot-check: blame on html:13 and the ts handlers (lines 68, 77 and 104) confirmed 8bad369; the spec file was added in 8bad369.*
  2. **Filter, sort and status click handlers.** Commits 8bad369 and 3b9d81c.
     - Wiring: [todos.component.html:8](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todos.component.html#L8) has `(click)="filterStatus.set(s.value); currentPage.set(1)"`; there are also `selectTag` and `selectSort` bindings.
     - Handlers: [todos.component.ts:198-216](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todos.component.ts#L198).
     - Snippet: `selectSort(field) { if (this.sortField() === field) this.sortAsc.update(v => !v); else {...} this.showSortDropdown.set(false); }`
     - Tests: [todos.component.spec.ts:144-156](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todos.component.spec.ts#L144). They cover `selectTag`, `onStatusChanged`, `onEdit` and `onDelete*`.
  3. **Sidebar input and click handlers.** [sidebar.component.ts:78-134](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/core/sidebar/sidebar.component.ts#L78). Commits 699b806, 8bad369 and 9e78d47 (the logout fix).
     - Bindings: `(ngModelChange)="editingGroupName.set($event)"`, `saveGroup` (with an empty-name guard) and `confirmDeleteGroup` (with a confirm step).
     - There is no spec for the sidebar.
  4. **Login form submit and password toggle.** [login.component.ts:27-29](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/login/login.component.ts#L27). Commit 8bad369.
     - Tests: [login.component.spec.ts:62-123](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/login/login.component.spec.ts#L62). They cover an invalid form not calling login, `isLoading`, the 401 error message, and the `showPassword` toggle.
  5. **Todo item status dropdown and output events.** Tests in [todo-item.component.spec.ts:116-143](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todo-item/todo-item.component.spec.ts#L116). Commits daf7ca7 and 8bad369.
- **Gaps:**
  - The tests call component methods directly and do not dispatch real DOM events, so the template-to-handler wiring is untested.
  - Sidebar, group-form, tag-form and confirm-modal have no specs.
  - The sidebar's `console.log`-only error handling is weak.
  - Most of the UI landed in one large commit, 8bad369.
- **Excluded:** None. The repo has a single author.
- **Suggestion:** Add a real-DOM test, for example `fixture.debugElement.query(...).nativeElement.click()` on a tag button with an assertion on `selectedTagIds`. Alternatively, add a `sidebar.component.spec.ts` that edits a group name and clicks Save.

### Reuse and encapsulate related data and behavior; `key`, `junior`

> **Description**: Group related data and behavior into cohesive units to reduce duplication and improve clarity within the assigned component. Refactor existing code to reuse common logic and expose clear interfaces that make the functionality easier to understand and extend.
>
> **Outcomes**:
> - Refactored component introducing encapsulated data structures;
> - Extracted shared logic into reusable modules;
> - Updated unit tests covering new encapsulated behavior;

- **Status:** Done
- **Verdict:** Partially covered. Encapsulated units exist, but no commit is an explicit dedup refactor.
- **Evidence:**
  1. **Extracted reusable utility with a test suite.** [utils.ts:1](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/shared/utils.ts#L1). Commit 699b806.
     - Snippet: `export function decodeJwtPayload<T = Record<string, unknown>>(token: string): T | null { try { return JSON.parse(atob(token.split('.')[1])) as T; } catch { return null; } }`
     - It is consumed at [auth.service.ts:21](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/auth.service.ts#L21).
     - Tests: [utils.spec.ts:7](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/shared/utils.spec.ts#L7) has 6 cases: valid, malformed, fewer than 3 parts, non-JSON, empty and nested. Added in 8bad369.
     - *Spot-check: blame on utils.ts lines 1–3 confirmed by orchestrator; the spec was added in 8bad369.*
  2. **Shared `ViewStateService` as a single source of truth.** [view-state.service.ts:4](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/core/services/view-state.service.ts#L4). Commit 8bad369.
     - Snippet: `selectedGroupId = signal<string | null>(null); showAddTask = signal(false);`
     - It is consumed by [sidebar.component.ts:109](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/core/sidebar/sidebar.component.ts#L109), [topbar.component.ts:17](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/core/topbar/topbar.component.ts#L17), [todos.component.ts:123](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todos.component.ts#L123) and [todo-form.component.ts:60](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todo-form/todo-form.component.ts#L60).
  3. **Reusable form components with a two-way `visible` interface.** [group-form.component.ts:12](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/shared/components/group-form/group-form.component.ts#L12) and [tag-form.component.ts:13](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/shared/components/tag-form/tag-form.component.ts#L13). Commit 699b806.
     - Snippet: `visible = model<boolean>(false);`
     - Each form is used in both the sidebar and the todo-form.
     - `app-confirm-modal` is reused in the sidebar and in todos (8bad369).
  4. **Typed model refactor.** [todo.model.ts:20-31](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todo.model.ts#L20). Commit 8bad369.
     - The `Omit<...>` type became a `CreateToDoItem` interface plus `UpdateToDoItem extends CreateToDoItem`.
     - A shared constant `TAG_COLOR_OPTIONS` is in [constants.ts:1](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/shared/constants.ts#L1) (699b806).
  5. **State-encapsulating services.** [group.service.ts:41-42](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/shared/services/group.service.ts#L41) and [tag.service.ts:95-96](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/shared/services/tag.service.ts#L95). Commit 699b806. Weak to moderate.
     - Snippet: `private _groups = signal<ToDoGroup[]>([]); groups = this._groups.asReadonly();`
     - Specs were added in 8bad369.
- **Gaps:**
  - No commit explicitly removes existing duplication. The work was written as features.
  - Duplication remains:
    - `statusLabels` is defined in both `todo-item.component.ts:52` and `todo-form.component.ts:40`.
    - `ToDoItemTag` duplicates `Tag`.
    - `getGroups` and `getTags` are near-identical.
    - `todo-item.component.ts:64` has a manual outside-click `HostListener` next to the shared `ClickOutsideDirective`.
  - There is no `ViewStateService` spec and no group-form or tag-form specs. This is weak.
  - The backend was not claimed, because it is MVP scaffolding.
- **Excluded:** None. The repo has a single author.
- **Suggestion:** Extract `STATUS_LABELS` / `STATUS_OPTIONS` into a shared `shared/todo-status.ts`. Make `ToDoItemTag` an alias of `Tag`. Use `ClickOutsideDirective` in `TodoItemComponent`. Add specs for `view-state.service`, group-form and tag-form. Commit this as an explicit refactor.

### Use built-in iterators to traverse through different types of collections; `key`, `junior`

> **Description**: Use built-in iterators to traverse different types of collections when implementing feature logic or data processing tasks. Apply iteration construct appropriately to access and transform elements, reducing manual index management and improving code clarity and correctness.
>
> **Outcomes**:
> - Implemented collection traversal using built-in iterators;
> - Refactored manual loops to iterator-based logic;
> - Tests validating correct iteration behavior;

- **Status:** Done
- **Verdict:** Partially covered. Iterator-based traversal is used throughout, but there is no loop-to-iterator refactor and the iteration tests are weak.
- **Evidence:**
  1. **LINQ pipeline: flatten, group and project.** [ValidationBehaviour.cs:22-36](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Common/Behaviours/ValidationBehaviour.cs#L22). Commit 2003af9.
     - Snippet: `validators.Select(v => v.ValidateAsync(...))`, `.Where(r => r.Errors.Count != 0).SelectMany(r => r.Errors)`, `.GroupBy(f => f.PropertyName).ToDictionary(g => g.Key, g => g.Select(x => x.ErrorMessage).ToArray())`.
     - *Spot-check: blame on lines 22–36 confirmed by orchestrator.*
  2. **Filtering, sorting and nested projection with LINQ.** [GetToDoItemsQueryHandler.cs:21-51](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Todos/Handlers/GetToDoItemsQueryHandler.cs#L21). Commits 2003af9, 220c2e0 and 7b45168.
     - Snippet: `t.Tags.Any(tag => request.TagIds.Contains(tag.Id))` and `Tags = t.Tags.Select(tag => new TagDto{...}).ToList()`.
     - The same pattern appears in [GetTagsQueryHandler.cs:19-21](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Tags/Handlers/GetTagsQueryHandler.cs#L19) and [GetToDoGroupsQueryHandler.cs:19-21](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Groups/Handlers/GetToDoGroupsQueryHandler.cs#L19).
  3. **Frontend array iterators over arrays and a `Set`.** Commit 8bad369.
     - [todos.component.ts:111-116](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todos.component.ts#L111): `new Set(this.tags().map(t => t.id))` and `todo.tags?.filter(tag => currentTagIds.has(tag.id))`.
     - [:164](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todos.component.ts#L164) uses `list.map(...)`, and [:181](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todos.component.ts#L181) uses `list.filter(...)`.
     - [:100](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todos.component.ts#L100): `Array.from({ length: total }, (_, i) => i + 1)`.
  4. **Angular `@for` template iteration.** Commits 699b806 and 8bad369.
     - [todos.component.html:97](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todos.component.html#L97): `@for (todo of pagedTodos(); track todo.id)`.
     - [sidebar.component.html:40](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/core/sidebar/sidebar.component.html#L40) and [:94](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/core/sidebar/sidebar.component.html#L94).
     - [todo-form.component.html:105](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todo-form/todo-form.component.html#L105).
  5. **Tests on iteration output.** Commits 8bad369, 220c2e0 and 6938151. Weak.
     - [todos.component.spec.ts:82-109](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todos.component.spec.ts#L82): `sortedTodos().map(t => t.id)` ordering.
     - [GetTagsQueryHandlerTests.cs:139](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Tags/Queries/GetTagsQueryHandlerTests.cs#L139): `.Select(t => t.Name).Should().BeInAscendingOrder()`.
- **Gaps:**
  - No commit refactors a manual loop into iterators. A `for` loop still remains at [todos.component.ts:103](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todos.component.ts#L103).
  - There is no `foreach` or `for...of` in production code. Collection types beyond arrays and IQueryable are lightly shown: there is only one `Set`.
  - The tests check output order, not iteration itself. `ValidationBehaviour` has no test.
- **Excluded:** None. The repo has a single author.
- **Suggestion:** Replace the `pageNumbers` `for` loop with `Array.from(...)` as an explicit refactor commit. Add tests for the `pageNumbers` ellipsis cases and for `ValidationBehaviour`'s grouping into `Dictionary<string, string[]>`.

### Create and use custom exceptions; `middle`

> **Description**: Design and implement custom exception types that represent specific error scenarios within the application domain. Replace generic error handling with these exceptions to make failure cases explicit and easier to understand. Structure exception usage consistently across modules to improve readability, traceability, and support for troubleshooting.
>
> **Outcomes**:
> - Implement custom exception classes integrated into modules;
> - Refactor existing error handling to use custom exceptions;
> - Unit tests covering custom exception scenarios;

- **Status:** Done
- **Verdict:** Partially covered (weak). There is one custom exception, wired into the pipeline and the global handler. No refactor or exception tests exist.
- **Evidence:**
  1. **Custom `ValidationException` in a dedicated `Application/Exceptions` module.** [ValidationException.cs:1-14](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Exceptions/ValidationException.cs#L1-L14). Commit 2003af9.
     - Snippet: `public class ValidationException : Exception { public IDictionary<string,string[]> Errors { get; } ... : base("One or more validation errors occurred.") }`
     - *Spot-check: blame confirmed 2003af9.*
  2. **Thrown from the MediatR pipeline with grouped per-field errors.** [ValidationBehaviour.cs:38](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Common/Behaviours/ValidationBehaviour.cs#L38). Commit 2003af9.
     - Snippet: `throw new ValidationException(groupedErrors);`
     - *Spot-check: blame confirmed.*
  3. **Centralised mapping with logging and ProblemDetails.** [GlobalExceptionHandler.cs:14-30](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Middleware/GlobalExceptionHandler.cs#L14-L30). Commit 2003af9.
     - `ValidationException` is logged with `LogWarning` and returns 400. Anything else is logged with `LogError` and returns 500.
     - It is registered at [Program.cs:32](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Program.cs#L32) and enabled at [Program.cs:111](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Program.cs#L111).
  4. **The `Result`/`Error` pattern**, an alternative to exceptions. [Error.cs:1-30](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Domain/Shared/Error.cs#L1-L30) (`Error.NotFound`, `Error.Conflict`). Commit 2003af9. Weak for this topic.
     - [BaseController.cs:17-20](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Controllers/BaseController.cs#L17-L20) maps `ErrorType` to HTTP status codes.
- **Gaps:**
  - There are no domain-specific exceptions such as NotFound or Conflict.
  - No commit replaced generic exceptions. The approach has been the same since 2003af9.
  - Generic exceptions remain:
    - `UnauthorizedAccessException` in BaseController.cs:31 and TokenProviderService.cs:72.
    - `InvalidOperationException` in the Login, Register and RefreshToken handlers, Program.cs:64 and Infrastructure/DependencyInjection.cs:26.
  - **No unit tests** cover any exception path.
- **Excluded:** None. The repo has a single author.
- **Suggestion:**
  - Add `NotFoundException`, `ConfigurationException` (replacing the `InvalidOperationException` config guards) and `AuthenticationFailedException` (for TokenProviderService.cs:72).
  - Map them in `GlobalExceptionHandler`.
  - Add xUnit tests showing `ValidationBehaviour` throws with grouped errors and the handler returns the right status code for each exception type.

## Software - Libraries Integration

### Generate documentation through tools or libraries; `key`, `middle`

> **Description**: Generate and maintain documentation using available tools or libraries to reflect the current structure and usage of the codebase. Decide how to structure the documentation content so it clearly explains public interfaces, the configuration options, and expected behaviors. Keep documentation aligned with code changes to support onboarding, integration, and long-term maintainability.
>
> **Outcomes**:
> - Configured automated documentation generation within the codebase;
> - Added structured documentation comments to public modules and interfaces;
> - Updated documentation outputs reflecting recent code changes;

- **Status:** Done
- **Verdict:** Partially covered (weak). Swagger/OpenAPI generation is configured. There are no structured doc comments, no README content and no maintained doc outputs.
- **Evidence:**
  1. **Swagger/OpenAPI generation configured.** [Program.cs:80-98](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Program.cs#L80). Commit 2003af9 added `AddSwaggerGen` and `SwaggerDoc`; 4c65e6b extended them.
     - Snippet: `options.SwaggerDoc("v1", new OpenApiInfo { Title = "ToDoList API", Version = "v1", Description = "API documentation for ToDoList App" });`
     - The OpenAPI spec and UI are generated automatically from the controllers.
     - *Spot-check: blame on lines 80–98 confirmed by orchestrator.*
  2. **Documented auth contract.** [Program.cs:88-97](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Program.cs#L88). Commit 4c65e6b.
     - Snippet: `options.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme { ... BearerFormat = "JWT", Description = "Enter your JWT token (without 'Bearer ' prefix)" });` and `options.OperationFilter<SecurityRequirementsOperationFilter>(true, "Bearer");`.
  3. **Swagger UI exposed in Development.** [Program.cs:102-107](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Program.cs#L102). Commit 2003af9.
     - Snippet: `app.UseSwagger(); app.UseSwaggerUI();`
     - The `/` → `/swagger` redirect line blames to 403cf8b. Weak.
  4. **Swashbuckle packages referenced.** [ToDoList.Api.csproj:22-24](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/ToDoList.Api.csproj#L22). Blame was not run (single-author repo).
- **Gaps:**
  - There is no `<GenerateDocumentationFile>` and no `IncludeXmlComments`.
  - There are no `///` comments, apart from tool-generated migration stubs.
  - There are no `[ProducesResponseType]` attributes.
  - The root README.md is empty, and the frontend README is the Angular CLI stock text.
  - There are no `.http` files and no Compodoc or TypeDoc.
  - No documentation updates follow later code changes.
- **Excluded:** The EF migration `/// <inheritdoc />` stubs are tool-generated.
- **Suggestion:**
  - Enable `<GenerateDocumentationFile>` in the Api and Application projects and call `IncludeXmlComments`.
  - Add `///` summaries and `[ProducesResponseType]` to the controllers, commands, queries and interfaces.
  - Write a README covering setup, the config (connection string, JWT), how to run, and the `/swagger` link.
  - Optionally add Compodoc for Angular.

### Simplify database management using libraries; `key`, `middle`

> **Description**: Design and employ library-based abstractions to simplify how the application draws its databases. Analyze existing data access patterns, choose appropriate library capabilities, and structure usage to reduce repetitive code and configuration. Own the approach for organizing database interactions so that data operations are clear, more consistent, and easier to evolve.
>
> **Outcomes**:
> - Integrated data access library into application code;
> - Refactored data access modules to use standardized abstractions;
> - Design note describing chosen database interaction approach;

- **Status:** Done
- **Verdict:** Partially covered. The library (EF Core) and a standard abstraction are integrated, but there is no refactor commit and no design note.
- **Evidence:**
  1. **`IApplicationDbContext` abstraction over EF Core, plus DI wiring.** Commit 2003af9.
     - [IApplicationDbContext.cs:6-10](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Common/Interfaces/IApplicationDbContext.cs#L6): `DbSet<TEntity> Set<TEntity>() where TEntity : class; Task<int> SaveChangesAsync(...)`.
     - [ApplicationDbContext.cs:7](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/ApplicationDbContext.cs#L7) implements it. Line 19 calls `ApplyConfigurationsFromAssembly(...)`, which picks up the 5 `IEntityTypeConfiguration` classes.
     - [DependencyInjection.cs:41](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/DependencyInjection.cs#L41) registers it with `services.AddScoped<IApplicationDbContext>(provider => ...)`.
     - Every handler depends on the interface and uses `context.Set<T>()`.
     - *Spot-check: blame on the interface (lines 6–10) and on the DI line confirmed 2003af9. Orchestrator correction: the worker cited line 40, which is blank; the registration is at line 41.*
  2. **Options-pattern database configuration with a retry policy.** Commit 2003af9.
     - [DatabaseOptions.cs:14](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Options/DatabaseOptions.cs#L14): `ToConnectionString()` uses `SqlConnectionStringBuilder`.
     - [DependencyInjection.cs:19-34](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/DependencyInjection.cs#L19): `AddDbContext`, which binds the section, fails fast on empty credentials, and calls `UseSqlServer(..., sqlOptions.EnableRetryOnFailure(...))`.
     - Connection setup and resilience live in one place.
  3. **EF Core migrations evolving the schema.** Five migrations in [Persistence/Migrations](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Migrations/), added in commits 2003af9, daf7ca7, 4c65e6b and 8bad369:
     - `InitialCreate`
     - `AddToDoGroup`
     - `AddUsersRefreshTokensTags`
     - `MakeToDoGroupIdNullable`
     - `CascadeDeleteToDoItemsOnGroupDelete`

     The migration code is tool-generated. What counts is the decision to evolve the schema through versioned migrations. *Orchestrator correction: the worker reported no Migrations folder, but `git ls-files` shows these 5.*
  4. **Reusable pagination over `IQueryable`.** [PaginatedList.cs:24-37](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Common/Models/PaginatedList.cs#L24). Commit 2003af9.
     - Snippet: `CountAsync` then `Skip((pageNumber-1)*pageSize).Take(pageSize).ToListAsync()`.
  5. **Consistent read-query pattern.** [GetToDoItemsQueryHandler.cs:18](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Todos/Handlers/GetToDoItemsQueryHandler.cs#L18): `context.Set<ToDoItem>().AsNoTracking().Include(t => t.Tags)`. The Groups and Tags query handlers use the same pattern.
- **Gaps:**
  - The only library is plain EF Core behind a thin interface. There is no repository, specification or unit-of-work layer. This is weak against "library-based abstractions".
  - **No design note.** The README is empty.
  - No commit refactors existing data access. The abstractions were in place from the MVP.
  - `AsNoTracking` is repeated per handler, and there are no shared `IQueryable` extensions.
- **Excluded:** The migration files are tool-generated, so only the decision and the commands count. There are no other authors.
- **Suggestion:** Write a short "Data access" design note in the README or in `docs/`. It should cover `IApplicationDbContext` over EF Core, `ApplyConfigurationsFromAssembly`, `DatabaseOptions` with retry, migrations, and `PaginatedList`. As a small refactor, add an `IQueryable` extension such as a `ReadOnly<T>()` / `ApplyPaging` helper and use it in the three query handlers.

### Validate data with tools and libraries; `middle`

> **Description**: Design and implement data validation logic using appropriate tools and libraries to enforce input constraints and business rules. Analyze validation requirements, choose suitable approaches, and integrate them into the application flow to prevent incorrect or inconsistent data from propagating. Evaluate validation coverage and edge cases to ensure data integrity across defined boundaries.
>
> **Outcomes**:
> - Implemented validation rules integrated into application modules;
> - Refactored data models to enforce structured constraints;
> - Automated tests covering validation scenarios and edge cases;

- **Status:** Done
- **Verdict:** Covered.
- **Evidence:**
  1. **Validation pipeline.** FluentValidation validators are auto-registered and run through a MediatR behaviour, and failures return 400. Commit 2003af9.
     - [DependencyInjection.cs:15-21](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/DependencyInjection.cs#L15): `services.AddValidatorsFromAssembly(assembly);` and `config.AddBehavior(typeof(IPipelineBehavior<,>), typeof(ValidationBehavior<,>));`.
     - [ValidationBehaviour.cs:11-41](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Common/Behaviours/ValidationBehaviour.cs#L11) runs all validators, groups the failures and throws `ValidationException`.
     - [GlobalExceptionHandler.cs:14-29](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Middleware/GlobalExceptionHandler.cs#L14) maps that to a 400 `ValidationProblemDetails`.
     - This stops invalid data before it reaches the handlers.
     - *Spot-check: blame on DI lines 15–21 confirmed 2003af9. Orchestrator correction: the worker left the GlobalExceptionHandler path unresolved; it is `Api/Middleware`.*
  2. **16 per-feature validators enforcing constraints and business rules.**
     - [RegisterCommandValidator.cs:10-20](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Auth/Validators/RegisterCommandValidator.cs#L10), commit 4c65e6b: `.MinimumLength(8)` and `.Matches(@"[A-Z]")`, `[a-z]` and `[0-9]` for the password policy. *Spot-check: blame on lines 17–20 confirmed.*
     - [AddToDoItemCommandValidator.cs:10-26](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Todos/Validators/AddToDoItemCommandValidator.cs#L10), commits 2003af9 and 7b45168: `RuleFor(v => v.DueDate).GreaterThan(DateTime.UtcNow).When(v => v.DueDate.HasValue)`, `RuleFor(v => v.Status).IsInEnum()` and `RuleForEach(v => v.TagIds).NotEmpty()`.
     - [UpdateToDoItemCommandValidator.cs:10-29](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Todos/Validators/UpdateToDoItemCommandValidator.cs#L10), with commits up to 8bad369.
     - [AddTagCommandValidator.cs:10-19](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Tags/Validators/AddTagCommandValidator.cs#L10), commit 7b45168.
  3. **15 validator test files, about 84 facts and theories.** Commit 6938151 and others.
     - [RegisterCommandValidatorTests.cs:21-56](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Auth/Validators/RegisterCommandValidatorTests.cs#L21): `[Theory][InlineData("")][InlineData(" ")][InlineData(null)]` and `ShouldHaveValidationErrorFor(x => x.Email).WithErrorMessage("Email is required.")`.
     - [AddToDoItemCommandValidatorTests.cs:59-75](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Todos/Validators/AddToDoItemCommandValidatorTests.cs#L59): `new string('A', 101)` as a max-length edge case.
  4. **Data-model constraints mirroring the validators.**
     - [ToDoItemConfiguration.cs:13-19](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Configurations/ToDoItemConfiguration.cs#L13): `.Property(e => e.Title).IsRequired().HasMaxLength(100)` and `Description ... HasMaxLength(500)`.
     - [UserConfiguration.cs:14-19](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Configurations/UserConfiguration.cs#L14), commit 4c65e6b: `Email ... IsRequired().HasMaxLength(100)`.
     - The limits match the validators. The model was changed in 8bad369 (`MakeToDoGroupIdNullable` migration).
  5. **Frontend form validation.** [register.component.ts:27-33](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/register/register.component.ts#L27), commits 699b806 and 8bad369.
     - Snippet: `Validators.required, Validators.email, Validators.maxLength(100)` and the password pattern `/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d).+$/`, which mirrors the backend rule.
- **Gaps:**
  - There are no exact-boundary tests (100 vs 101 characters, an 8-character password).
  - There are no tests for `ValidationBehaviour` or the 400 response path.
  - The stale `UpdateToDoItemCommandValidatorTests.Should_HaveError_WhenToDoGroupIdIsEmpty` test (line 81) fails, which shows a gap in test upkeep.
  - Several Get/Delete validators are probably simple not-empty-id checks. This is weak.
  - The frontend validators have no specs, and this was not checked.
- **Excluded:** None. The repo has a single author.
- **Suggestion:** Add boundary tests (Title 100/101, Description 500/501, an exact 8-character password) and a `ValidationBehaviour` unit test, and fix the stale validator test expectation.

## Software - Development Environment

### Manage project dependencies with package managers; `key`, `junior`

> **Description**: Manage project dependencies using package managers to add, update, and remove libraries required for assigned features or fixes. Resolve version conflicts and ensure compatibility between dependencies and existing codebase. Keep dependency definitions consistent and up-to-date to prevent build or runtime issues.
>
> **Outcomes**:
> - Updated dependency configuration with required libraries;
> - Resolved version conflicts and adjusted dependency constraints in codebase;
> - Regenerated lock file reflecting consistent dependency tree;

- **Status:** Done
- **Verdict:** Partially covered. Libraries were added with aligned versions and one npm lock file was regenerated. No conflict resolution or removal was found.
- **Evidence:**
  1. **Backend NuGet packages added, with versions aligned.** Commit 2003af9.
     - [ToDoList.Infrastructure.csproj:10-20](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/ToDoList.Infrastructure.csproj#L10), [ToDoList.Api.csproj:10-24](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/ToDoList.Api.csproj#L10) and [ToDoList.Application.csproj:10-15](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/ToDoList.Application.csproj#L10).
     - The commit bumped `Microsoft.AspNetCore.OpenApi` from `10.0.5` to `10.0.7` to match the EF Core `10.0.7` packages.
     - It added the EF Core (SqlServer, Design, Tools), MediatR, FluentValidation, Serilog and Swashbuckle (`10.1.7`) packages. `PrivateAssets` is set on the Design and Tools packages.
     - *Spot-check: the OpenApi bump diff in 2003af9 was confirmed by orchestrator.*
  2. **Auth libraries added for the auth feature.** Commit 4c65e6b.
     - [ToDoList.Api.csproj:11](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/ToDoList.Api.csproj#L11): `Microsoft.AspNetCore.Authentication.JwtBearer 10.0.7`. Line 23: `Swashbuckle.AspNetCore.Filters 10.0.1`.
     - [ToDoList.Application.csproj:10](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/ToDoList.Application.csproj#L10): `BCrypt.Net-Next 4.2.0`. Line 14: `Microsoft.Extensions.Configuration.Abstractions 10.0.7`.
  3. **npm library added, with the lock file regenerated.** Commit 699b806.
     - [package.json:12](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/package.json#L12): `"@lucide/angular": "^1.16.0"`.
     - [package-lock.json](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/package-lock.json): +14 lines.
     - The original `package.json` and lock file came from the `ng new` scaffold in daf7ca7, and the `"packageManager": "npm@11.12.1"` pin is part of that scaffold.
     - *Spot-check: the 699b806 diff was confirmed by orchestrator.*
  4. **Test project dependencies.** [Application.UnitTests.csproj](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Application.UnitTests.csproj), commit 2003af9: `xunit 2.9.3`, `Moq 4.20.72`, `FluentAssertions 8.9.0`, `MockQueryable.Moq 10.0.5` and `coverlet.collector 6.0.4`.
  5. **Clean Architecture project references.** Commit 099c835. Weak, because these are project references, not packages.
- **Gaps:**
  - **Resolving version conflicts is not shown.** There are no downgrades, overrides or warning fixes. The single OpenApi bump is weak evidence.
  - No dependency was removed.
  - There is no `Directory.Packages.props`, `global.json` or NuGet `packages.lock.json`.
  - The npm lock was regenerated only once, for one added library. This is weak.
  - Some version drift remains: `Swashbuckle.AspNetCore.Filters 10.0.1` sits next to `10.1.7`, and the Serilog sinks are on different majors.
- **Excluded:** The npm scaffold and the lock-file contents are tool-generated. There are no other authors.
- **Suggestion:** Run `dotnet list package --outdated` and `npm outdated`, then bump the lagging packages. Add `Directory.Packages.props` for central version management, and optionally `RestorePackagesWithLockFile`. Remove an unused package and commit the regenerated lock files.

### Containerize application for simplified distribution; `middle`

> **Description**: Containerize the application to package in its runtime, dependencies, and configuration into a portable unit for distribution. Define the container structure and runtime boundaries so the application runs consistently across different environments. Validate that containerized application starts, executes core flows, and can be shared for testing or deployment without additional local setup.
>
> **Outcomes**:
> - Container configuration files added to repository;
> - Application builds and runs successfully in container;
> - Startup and environment configuration adapted for container runtime;

- **Status:** Done
- **Verdict:** Partially covered. Only the database is containerized. The app itself has no Dockerfile and no container run.
- **Evidence:**
  1. **Compose file defining a SQL Server container.** [docker-compose.yml:3-21](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/docker-compose.yml#L3). Commit 099c835, later touched by 2003af9 and 4c65e6b.
     - Snippet: `image: mcr.microsoft.com/mssql/server:2022-latest`, `- MSSQL_SA_PASSWORD=${Database__Password}`, `- "1433:1433"`, `- sql_data:/var/opt/mssql`.
     - The container is configured from the same `Database__*` variable the app reads.
     - *Spot-check: blame on lines 3–11 confirmed 099c835 by orchestrator.*
  2. **`.dockerignore`.** [.dockerignore:1-12](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/.dockerignore#L1). Commit 099c835. Weak, because there's no Dockerfile for it to apply to.
     - Snippet: `**/.env`, `**/bin`, `**/obj`, `**/node_modules`, `**/.angular`.
  3. **Configuration through environment variables.** Commits 099c835, 4c65e6b and 2003af9.
     - [.env.example:1-7](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/.env.example#L1): `Database__Server=localhost,1433`, `Database__Password=...`, `Jwt__Secret=`.
     - [Program.cs:15](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Program.cs#L15): `Env.TraversePath().NoClobber().Load();`, so real environment variables win over `.env`.
     - [DatabaseOptions.cs:4-26](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Options/DatabaseOptions.cs#L4) builds the connection string from those values.
     - Config can be injected by a container, but the server defaults to `localhost`.
     - *Spot-check: blame on Program.cs:15 confirmed 2003af9.*
  4. **Environment-adjustable CORS and a retrying DB connection.** Weak, because they weren't written for containers.
     - [Program.cs:35-36](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Program.cs#L35): `AllowedOrigins` from config. Commit daf7ca7.
     - [DependencyInjection.cs:34](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/DependencyInjection.cs#L34): `EnableRetryOnFailure`. Commit 2003af9.
- **Gaps:**
  - **No Dockerfile has ever existed**, and there is no VS Docker support.
  - The API and the Angular app are not containerized. The compose file has no app services and no `depends_on`.
  - The DB healthcheck is commented out ([docker-compose.yml:13-18](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/docker-compose.yml#L13)).
  - Nothing sets `ASPNETCORE_URLS` or container ports, and `UseHttpsRedirection` is on.
  - There is no container build or run validation, no CI and no docs.
  - "Builds and runs successfully in container" is not supported.
- **Excluded:** None. The repo has a single author.
- **Suggestion:** Add a multi-stage `src/backend/ToDoList.Api/Dockerfile` (.NET 10 SDK build, aspnet runtime image, `ASPNETCORE_URLS=http://+:8080`). Add an `api` service to the compose file with `Database__Server=db`, `depends_on` on the healthcheck (uncommented) and `Jwt__Secret` passed through. Optionally add an Angular-on-nginx image. Run `docker compose up` to validate the core flows, and document it in the README.

## Software - Framework Implementation

### Manage applications with framework command line interfaces; `key`, `trainee`

> **Description**: Use framework command line interfaces to create, run, and update application components based on the assigned task. Execute common commands to manage configuration, build processes, and local application lifecycle following team conventions.
>
> **Outcomes**:
> - Updated project configuration via CLI commands;
> - Generated and modified application files;

- **Status:** Done
- **Verdict:** Partially covered. The CLI artifacts are clear, but which command produced each one is inferred, since no command is recorded anywhere.
- **Evidence:**
  1. **EF Core migrations created with `dotnet ef migrations add`.** High confidence.
     - Five migrations in [Persistence/Migrations](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Migrations/), each with a timestamped name and a `.Designer.cs`:
       - `InitialCreate` (2003af9)
       - `AddToDoGroup` (daf7ca7)
       - `AddUsersRefreshTokensTags` (4c65e6b)
       - `MakeToDoGroupIdNullable` and `CascadeDeleteToDoItemsOnGroupDelete` (8bad369)
     - [ApplicationDbContextModelSnapshot.cs](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Migrations/ApplicationDbContextModelSnapshot.cs) is regenerated in each of those 4 commits.
     - Each migration lines up with a hand-made model change in the same commit, for example [ToDoItemConfiguration.cs:36](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Configurations/ToDoItemConfiguration.cs#L36) `.HasForeignKey(ti => ti.ToDoGroupId)` → the `CascadeDelete...` migration.
     - *Spot-check: snapshot commits 2003af9, daf7ca7, 4c65e6b and 8bad369 confirmed by orchestrator.*
  2. **Angular app scaffolded with `ng new`, and a generated file modified later.** Commits daf7ca7 and 8bad369.
     - daf7ca7 added `angular.json`, `package.json`, `tsconfig*.json` and the `app.*` files.
     - [package.json:4-10](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/package.json#L4) has the scripts `"start": "ng serve"`, `"build": "ng build"` and `"test": "ng test"`.
     - [angular.json:11-15](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/angular.json#L11) has `"@schematics/angular:component": {"style": "scss"}`.
     - **Modified afterwards:** in 8bad369 you replaced the scaffolded test `it('should render title' ... toContain('Hello, frontend'))` in [app.spec.ts](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/app.spec.ts) with `it('should render a router-outlet' ... querySelector('router-outlet'))`.
     - *Orchestrator correction: the worker said this was replaced in daf7ca7. `git log` shows daf7ca7 added the stock test and 8bad369 replaced it.*
  3. **EF CLI tooling packages.** Medium-high confidence. [ToDoList.Infrastructure.csproj:11-19](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/ToDoList.Infrastructure.csproj#L11). Commits 2003af9 and 099c835.
     - `Microsoft.EntityFrameworkCore.Design` and `.Tools` 10.0.7 with `<PrivateAssets>all</PrivateAssets>`, the shape `dotnet add package` writes. These are prerequisites for `dotnet ef`.
  4. **Solution and project structure from `dotnet new` / `dotnet sln`.** Medium confidence. [ToDoList.slnx](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/ToDoList.slnx).
     - In 099c835 the `dotnet new classlib` `Class1.cs` stubs were deleted and the projects moved under `src/backend/`.
     - In 2003af9 `ProjectReference` entries were added, the output of `dotnet add reference`.
  5. **`npm install @lucide/angular`** (or `ng add`). Commit 699b806: `package.json` plus the regenerated lock file. Weak, because the exact command isn't recorded.
- **Gaps:**
  - No README, script or commit message records any CLI command. Every link from artifact to command is inferred.
  - No `ng generate` artifacts are provable.
  - There is no `ng update` or `dotnet ef database update`.
  - The generated migrations were never edited afterwards.
- **Excluded:** None. The repo has a single author.
- **Suggestion:** Add a "Developer commands" section to the README: `dotnet ef migrations add <Name> -p ToDoList.Infrastructure -s ToDoList.Api`, `dotnet ef database update`, `ng serve`, `ng test` and `ng g c ...`. In future features, put the CLI command you ran in the commit message.

### Apply security practices and approaches to protect the application with framework; `key`, `junior`

> **Description**: Apply built-in security practices provided by the framework to protect application components based on defined requirements. Configure authentication, authorization, input validation, and data protection mechanisms to prevent common vulnerabilities. Review and update existing code to address identified security gaps and ensure the application handles sensitive data safely.
>
> **Outcomes**:
> - Implemented authentication and authorization configuration in application code;
> - Added input validation and data protection logic to relevant modules;
> - Updated existing components to address identified security vulnerabilities;

- **Status:** Done
- **Verdict:** Covered for authentication, authorization, validation and data protection. The "updated components to fix vulnerabilities" outcome is partial. **An open IDOR remains on to-do items** (see Gaps).
- **Evidence:**
  1. **JWT bearer auth with strict validation, rate limiting, a CORS allow-list and a fail-fast secret.** Commit 4c65e6b.
     - [Program.cs:60-78](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Program.cs#L60-L78): `var jwtSecret = builder.Configuration["Jwt:Secret"] ?? throw new InvalidOperationException(...)`, then `ValidateIssuerSigningKey = true, ValidateLifetime = true, ValidateAudience = true, ValidateIssuer = true, ClockSkew = TimeSpan.Zero`.
     - [Program.cs:49-58](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Program.cs#L49-L58): `options.AddFixedWindowLimiter("auth", ...)`.
     - [Program.cs:35-47](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Program.cs#L35-L47): `corsBuilder.WithOrigins(allowedOrigins)...AllowCredentials()`.
     - *Spot-check: blame on lines 52, 63–64, 68 and 75 confirmed 4c65e6b by orchestrator.*
  2. **Authorization by default, with the user ID taken from the token.** Commits 4c65e6b, 7b45168 and de50886.
     - [BaseController.cs:10-13](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Controllers/BaseController.cs#L10-L13): `[Authorize] public abstract class BaseController`.
     - [BaseController.cs:24-34](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Controllers/BaseController.cs#L24-L34): `GetUserId()` parses the claim and throws `UnauthorizedAccessException` if it's missing.
     - [AuthController.cs:20-22](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Controllers/AuthController.cs#L20-L22): `[AllowAnonymous]` and `[EnableRateLimiting("auth")]` on register and login only.
  3. **Refresh-token protection.** Commit 4c65e6b, with de50886 changing the cookie clearing.
     - [TokenProviderService.cs:48-55](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Services/TokenProviderService.cs#L48-L55): the token is 64 bytes from `RandomNumberGenerator`.
     - [RefreshTokenCommandHandler.cs:40-60](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Auth/Handlers/RefreshTokenCommandHandler.cs#L40-L60): rotation, with `IsRevoked`/`IsExpired` checks, then `RevokedAt = DateTime.UtcNow` and a new token.
     - [LogoutCommandHandler.cs:19-26](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Auth/Handlers/LogoutCommandHandler.cs#L19-L26): logout revokes the token server-side.
     - [AuthController.cs:72-92](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Controllers/AuthController.cs#L72-L92): `new CookieOptions { HttpOnly = true, Secure = true, SameSite = SameSiteMode.None, ... }`.
     - The access token lives 30 minutes and is kept in memory on the frontend.
  4. **Input validation and password protection.** Commit 4c65e6b, with tests in 6938151.
     - [RegisterCommandValidator.cs:12-23](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Auth/Validators/RegisterCommandValidator.cs#L12-L23): `.MinimumLength(8)` and `.Matches(@"[A-Z]")`, `[a-z]` and `[0-9]`.
     - [RegisterCommandHandler.cs:38](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Auth/Handlers/RegisterCommandHandler.cs#L38): `BCrypt.Net.BCrypt.HashPassword(...)`.
     - [LoginCommandHandler.cs:32](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Auth/Handlers/LoginCommandHandler.cs#L32): `BCrypt.Verify` with a generic `"Invalid email or password."`, so the response doesn't reveal whether an email exists.
  5. **Access-control fix to existing code: scoping groups to their owner.** Commit de50886 (tags followed the same pattern in 7b45168).
     - Diff: `- GetToDoGroupsQuery(int PageNumber, int PageSize)` became `+ GetToDoGroupsQuery(int PageNumber, int PageSize, Guid UserId)`, plus `+ .Where(u => u.UserId == request.UserId)` and `+ new AddToDoGroupCommand(request.Name, GetUserId())`.
     - A separate `AddToDoGroup` DTO stops the client from setting `UserId` (mass assignment).
     - Before this fix, any user could list every group.
     - Links: [GetToDoGroupsQueryHandler.cs:19](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Groups/Handlers/GetToDoGroupsQueryHandler.cs#L19), [GetTagsQueryHandler.cs:19](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Tags/Handlers/GetTagsQueryHandler.cs#L19).
     - *Spot-check: the de50886 diff lines were confirmed.*
     - Secrets: `.gitignore` has `*.env`, and `.env` was never committed. `Jwt__Secret` is blank in `.env.example` and `appsettings.json`.
- **Gaps:**
  - **Open IDOR on groups by id.** `GetToDoGroupByIdQueryHandler`, `UpdateToDoGroupCommandHandler` and `DeleteToDoGroupCommandHandler` contain no `UserId` check (0 references). A user who knows another user's group id can read, rename or delete that group. *Confirmed by orchestrator with grep during the Data Storages review.*
  - **Open IDOR: to-do items are not scoped to their owner.** `ToDoItem` has no `UserId`, and nothing in `Features/Todos` or `ToDoItemsController` filters by user, so any authenticated user can read or change any item. Only `ToDoGroup.UserId` exists. *Confirmed by orchestrator with grep.*
  - The "fix vulnerabilities in existing code" outcome rests mainly on de50886. The 9e78d47 interceptor and logout fix is a bug fix, so it's weak as security evidence.
  - **Other weaknesses:**
    - Refresh tokens are stored in plaintext.
    - `SameSite=None` is used with no CSRF token on `/refresh` and `/logout`.
    - There is no maximum `PageSize` (not verified).
    - There is no HSTS and there are no security headers.
    - There are no named policies or roles.
    - `AllowedHosts` is `*`.
- **Excluded:** None. The repo has a single author.
- **Suggestion:** Scope to-do items to their owner: add `UserId` to the item commands and queries, filter by the owner or the group's owner, and add a test that user B can't read or change user A's item. That fixes a real vulnerability and is strong evidence for outcome 3. Smaller follow-ups: hash refresh tokens with SHA-256, cap `PageSize` in the validators, and add HSTS.

### Use framework capabilities to implement basic navigation; `key`, `junior`

> **Description**: Use framework capabilities to implement basic navigation flows based on defined requirements, configure routes, and link views so users can move between screens consistently and without errors.
>
> **Outcomes**:
> - Navigation structure implemented in application code;
> - Routing configuration added for defined views;
> - Basic navigation tests covering main flows;

- **Status:** Done
- **Verdict:** Partially covered. Routing, a guard and the navigation flows are clearly yours. The tests cover the guard and `router.navigate` calls, but there is no route-level test.
- **Evidence:**
  1. **Route configuration: a guarded layout, lazy-loaded views and a default redirect.** [app.routes.ts:5-26](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/app.routes.ts#L5). Commits daf7ca7 and 699b806.
     - Snippet: `{ path: '', component: LayoutComponent, canActivate: [authGuard], children: [{ path: 'todos', loadComponent: () => import('./todos/todos.component')... }] }`, `{ path: 'login', loadComponent: ... }`, `{ path: 'register', ... }` and `{ path: '', redirectTo: 'todos', pathMatch: 'full' }`.
     - This is not CLI boilerplate; the scaffold's route array is empty.
     - *Spot-check: blame on all 26 lines confirmed daf7ca7 and 699b806 by orchestrator.*
  2. **Auth guard redirecting to /login.** [auth.guard.ts:5-13](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/auth.guard.ts#L5). Commit 699b806.
     - Snippet: `if (authService.isAuthenticated()) { return true; } return router.createUrlTree(['/login']);`
     - *Spot-check: blame confirmed.*
  3. **Navigation in code.** [auth.service.ts](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/auth.service.ts). Commits 699b806 and 9e78d47.
     - `tap(() => this.router.navigate(['/todos']))` after login, register and refresh.
     - `this.router.navigate(['/login'])` after logout, including in the `catchError` branch that 9e78d47 added, so a failed logout still navigates.
  4. **Templates that link the views.**
     - [app.html:2](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/app.html#L2) and [layout.component.html:6](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/core/layout/layout.component.html#L6): the root and nested `<router-outlet>`.
     - [login.component.html:61](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/login/login.component.html#L61): `routerLink="/register"`.
     - [register.component.html:82](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/register/register.component.html#L82): `routerLink="/login"`.
     - [sidebar.component.html:19](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/core/sidebar/sidebar.component.html#L19): `routerLink="/todos"` (8bad369).
  5. **Navigation tests.** Both spec files were added in 8bad369.
     - [auth.guard.spec.ts:15-51](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/auth.guard.spec.ts#L15): `expect(router.serializeUrl(result as UrlTree)).toBe('/login')`.
     - [auth.service.spec.ts](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/auth.service.spec.ts): `vi.spyOn(router, 'navigate')` and `expect(router.navigate).toHaveBeenCalledWith(['/todos'])` / `(['/login'])` for login, register and logout.
     - *Orchestrator correction: the worker guessed 6938151 for the service spec, but `git log` shows 8bad369.*
- **Gaps:**
  - There is no route-level test: no `RouterTestingHarness`, and nothing loads `app.routes`. This is weak against "tests covering main flows".
  - There is no guest guard, so a logged-in user can still open /login. There is no `**` fallback or 404 route.
  - Group selection uses a signal, not the router.
- **Excluded:** The Angular scaffold's empty `routes` and the default `app.spec.ts` are not counted. There are no other authors.
- **Suggestion:** Add an `app.routes.spec.ts` with `RouterTestingHarness` and `provideRouter(routes)` that covers three cases: an unauthenticated visit to `/todos` ends at `/login`; an authenticated visit to `''` redirects to `/todos`; and the "Create one" link goes to `/register`. Optionally add a `guestGuard` and a `**` route.

### Extend basic server capabilities with middleware; `key`, `middle`

> **Description**: Extend server request handling by adding middleware components that introduce cross-cutting behaviors such as validation, logging, or authorization. Design and integrate middleware into the request processing pipeline, deciding how it interacts with existing handlers and execution order. Ensure the added behavior is consistent, testable, and does not break existing endpoints.
>
> **Outcomes**:
> - Middleware component integrated into request pipeline;
> - Updated server configuration registering new middleware;
> - Automated tests covering middleware behavior and edge cases;

- **Status:** Done
- **Verdict:** Partially covered. The middleware is integrated and the pipeline is configured and ordered. Only the client-side interceptor has tests; the backend middleware has none.
- **Evidence:**
  1. **HTTP pipeline configuration and ordering.** [Program.cs:109-123](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Program.cs#L109-L123).
     - The order is `UseSerilogRequestLogging` (2003af9), then `UseExceptionHandler` (2003af9), `UseHttpsRedirection` (template), `UseCors` (daf7ca7), `UseRateLimiter` and `UseAuthentication` (4c65e6b), `UseAuthorization` (template) and `MapControllers`.
     - Request logging is outermost. The exception handler wraps everything below it. CORS runs before the rate limiter and auth. Authentication runs before authorization.
     - Registration: [Program.cs:32-33](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Program.cs#L32-L33) has `AddExceptionHandler<GlobalExceptionHandler>()` and `AddProblemDetails()`. `AddRateLimiter("auth")` is at lines 49–58 and `AddAuthentication().AddJwtBearer()` at lines 60–78.
     - *Spot-check: blame on lines 109–123 confirmed by orchestrator.*
  2. **`GlobalExceptionHandler` (`IExceptionHandler`).** [GlobalExceptionHandler.cs:7-47](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Middleware/GlobalExceptionHandler.cs#L7-L47). Commit 2003af9.
     - `ValidationException` returns 400 `ValidationProblemDetails`. Anything else is logged and returns 500 ProblemDetails.
  3. **MediatR pipeline behaviours.** These are in-process, not ASP.NET HTTP middleware. Commit 2003af9.
     - [DependencyInjection.cs:20-21](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/DependencyInjection.cs#L20-L21) registers `LoggingBehavior` first, so it is outer and times validation, then `ValidationBehavior`.
     - [LoggingBehaviour.cs:10-33](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Common/Behaviours/LoggingBehaviour.cs#L10-L33) logs `[START]`, starts a `Stopwatch`, calls `await next()`, then logs `[END] ... in {ElapsedMilliseconds} ms`.
     - [ValidationBehaviour.cs:7-43](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Common/Behaviours/ValidationBehaviour.cs#L7-L43) calls `next()` straight away when there are no validators. Otherwise it throws `ValidationException`, which item 2 maps to 400.
  4. **Client-side interceptor with tests.** Secondary evidence, because it is client-side.
     - [auth.interceptor.ts:9-27](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/auth.interceptor.ts#L9-L27): `withCredentials` and a Bearer token, plus a 401 refresh that queues waiting requests through a `BehaviorSubject`. Commit 699b806, with the logout exclusion added in 9e78d47.
     - [auth.interceptor.spec.ts](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/auth.interceptor.spec.ts) has 6 specs, including edge cases: no token, the Bearer token attached, 401 triggering a refresh, a refresh URL not being retried, and non-401 errors passed through. Commit 8bad369.
     - *Spot-check: the spec was added in 8bad369.*
  5. **The rate limiter is limited to the auth endpoints** through the `"auth"` policy, so other endpoints aren't affected. Weak, because there are no integration tests.
- **Gaps:**
  - There are **no backend tests** for `GlobalExceptionHandler`, `ValidationBehavior` or `LoggingBehavior`.
  - There is no custom `app.Use(...)` or `IMiddleware` class. The HTTP middleware is framework components that you configured and ordered, plus one `IExceptionHandler`.
  - The pipeline order is not documented as a deliberate decision.
  - `LoggingBehavior` has no try/finally, so a throwing handler skips the `[END]` log. It also has a typo: "Runned".
- **Excluded:** The template lines from 403cf8b (`UseHttpsRedirection`, `UseAuthorization`, `MapControllers`). There are no other authors.
- **Suggestion:**
  - Add `ValidationBehaviorTests`: no validators calls `next`, a failing validator throws with errors grouped, multiple validators have their failures merged, and a passing validator calls `next`.
  - Add `GlobalExceptionHandlerTests` with `DefaultHttpContext`, checking the 400 and 500 paths and that `TryHandleAsync` returns `true`.
  - Optionally add a `WebApplicationFactory` test showing an invalid payload returns 400 and existing endpoints still return 200.

### Handle exceptions using framework capabilities; `key`, `middle`

> **Description**: Design and implement exception handling using built-in framework mechanisms to manage errors across application layers. Analyze different failure scenarios and choose appropriate handling strategies such as propagation, transformation, or recovery based on context. Structure error handling to provide meaningful feedback to consumers while preserving system stability and traceability.
>
> **Outcomes**:
> - Implemented centralized exception handling integrated into application code;
> - Refactor components to use consistent framework-based error handling patterns;
> - Document error classification and handling approach in a technical design note;

- **Status:** Done
- **Verdict:** Partially covered. Centralized handling and the refactor to a shared error mapping are real. There is no design note, and the framework integration is thin.
- **Evidence:**
  1. **Centralized `IExceptionHandler` with ProblemDetails.** [GlobalExceptionHandler.cs:7-47](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Middleware/GlobalExceptionHandler.cs#L7-L47). Commit 2003af9.
     - Registered at [Program.cs:32-33](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Program.cs#L32-L33) and [Program.cs:111](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Program.cs#L111).
     - Snippet: `logger.LogWarning(...)` plus `ValidationProblemDetails { Status = 400, Title = "Validation Error" }` for validation errors. For everything else, `logger.LogError(exception, ...)` plus `ProblemDetails { Status = 500, Detail = "An unexpected error occurred on the server." }`.
     - It logs at different levels and returns a generic 500 message, so server internals don't leak.
     - *Spot-check: blame confirmed by orchestrator in an earlier topic.*
  2. **Refactor to one consistent pattern: ad-hoc `BadRequest`/`NotFound` replaced with `ErrorResult`.** Commits 4c65e6b and 7b45168.
     - 4c65e6b added the typed mapping in [BaseController.cs:15-22](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Controllers/BaseController.cs#L15-L22): `ErrorResult(Error error) => error.Type switch { NotFound => NotFound(...), Conflict => Conflict(...), Forbidden => StatusCode(403, ...), Unauthorized => Unauthorized(...), _ => BadRequest(...) }`.
     - 7b45168 moved the existing controllers over to it: `- return BadRequest(result.Error);` / `- return NotFound(result.Error);` became `+ return (ActionResult)ErrorResult(result.Error!);`.
     - This also restored the 404, 409 and 403 status codes that the earlier blanket `BadRequest` lost.
     - *Spot-check: the 7b45168 diff has 16 ad-hoc returns removed and 16 `ErrorResult` calls added; the BaseController blame is 4c65e6b. Confirmed by orchestrator.*
  3. **Errors are classified by kind.** Expected domain failures use the `Result<T>`/`Error` type ([Error.cs](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Domain/Shared/Error.cs), 2003af9 and 4c65e6b) and go through `ErrorResult`. Validation failures throw ([ValidationBehaviour.cs:38](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Common/Behaviours/ValidationBehaviour.cs#L38)), and the handler converts them to 400. Unexpected failures become a logged 500.
  4. **Frontend error handling with RxJS.** Secondary evidence.
     - [auth.interceptor.ts:19-26](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/auth.interceptor.ts#L19-L26) and [:45-50](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/auth.interceptor.ts#L45-L50) (699b806, plus 9e78d47): a 401 triggers a token refresh and retry, and other errors are re-thrown with `throwError`.
     - [login.component.ts:36-43](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/login/login.component.ts#L36-L43): a 401 shows "Invalid email or password."; other errors show a generic message.
     - The logout `catchError` in `auth.service.ts` came from 9e78d47.
- **Gaps:**
  - **No design note.** The README has only a heading, so outcome 3 is not covered.
  - The framework integration is thin:
    - The handler builds ProblemDetails by hand instead of using `IProblemDetailsService`.
    - There is no `traceId` or `Instance` in responses.
    - There is no `UseStatusCodePages`.
  - The handler only maps `ValidationException`. `UnauthorizedAccessException` from `GetUserId()` becomes a 500, not a 401.
  - `ErrorResult` returns an anonymous `{Code, Message}`, not ProblemDetails, so 4xx responses have a different shape from the handler's 400 and 500 responses.
  - There are no tests for the handler or for `ErrorResult`.
  - The frontend `error:` handlers are mostly ad hoc, for example `console.log` in the sidebar.
- **Excluded:** None. The 8259818 "small fix" only translates a message and is not counted as a refactor.
- **Suggestion:**
  - Write `docs/error-handling.md`. It should include a failure-class table (validation → 400 ProblemDetails; domain `Result` → 404/409/403/401/400 through `ErrorResult`; unexpected → 500 plus a log; frontend 401 → refresh and retry), when to use `Result` versus `throw`, the log levels and the response shape.
  - Add `traceId` through `IProblemDetailsService` or `httpContext.TraceIdentifier`.
  - Map `UnauthorizedAccessException` to 401.
  - Make `ErrorResult` return `Problem(...)`.
  - Add unit tests for the handler and for `ErrorResult`.

## Software - Markup and Styling

### Add styling to template document; `middle`

> **Description**: Add styling rules to a template document based on provided requirements and team conventions. Apply layout, typography, and visual adjustments so the document displays correctly and matches the expected design.
>
> **Outcomes**:
> - Updated template file with applied styling rules;
> - Styled document renders correctly according to requirements;

- **Status:** Done
- **Verdict:** Covered for applying styling to templates. "Renders correctly according to requirements" has no visual verification.
- **Evidence:**
  1. **Global design system.** [styles.scss](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/styles.scss) (59 lines, all yours), from daf7ca7, then 699b806, then 8bad369.
     - Before (daf7ca7): only the CLI comment `/* You can add global styles to this file... */`.
     - After:
       - [lines 1-31](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/styles.scss#L1-L31): `:root` tokens, such as `--color-bg: #FDFBF7; --color-fg: #3A3529; --color-primary: #FFA07A; --radius: 10px;` and the status colour pairs.
       - [lines 33-35](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/styles.scss#L33-L35): the `box-sizing` reset.
       - [lines 37-43](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/styles.scss#L37-L43): `body` typography, `font-family: 'Nunito', system-ui, -apple-system, sans-serif`.
       - [lines 45-59](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/styles.scss#L45-L59): normalisation for `a`, `button` and `input`.
     - Every component SCSS uses the tokens through `var(--color-*)`.
     - *Spot-check: tokens blame 8bad369, and the daf7ca7 content was the CLI comment only. Confirmed by orchestrator. Orchestrator correction: the worker gave the reset as lines 31–33; it is 33–35.*
  2. **Font import.** [index.html:11](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/index.html#L11) loads Google Fonts `Nunito:wght@400;500;600;700&display=swap`. Commit 8bad369. *Spot-check: blame confirmed.*
  3. **App shell layout.** [layout.component.scss:1-18](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/core/layout/layout.component.scss#L1). Commits 699b806 and 8bad369.
     - 8bad369 changed `min-height: 100vh` to `height: 100vh; overflow: hidden;`, and added `.main-area` as a flex column and `.content { flex: 1; overflow-y: auto }`.
  4. **Auth split-panel layout and visuals.** [login.component.scss](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/login/login.component.scss) (243 lines, all yours) and [register.component.scss](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/register/register.component.scss) (241 lines). Commit 8bad369; both files were empty before.
     - Snippet: `.auth-root { min-height: 100vh; display: flex; }`, `.auth-left { background: linear-gradient(135deg, #FFA07A 0%, #FF8F60 100%); }`, `.bubble { border-radius: 50%; backdrop-filter: blur(4px); }`, `.auth-form-wrap { max-width: 380px; }`.
     - `@media (max-width: 768px)` at lines 16 and 91 hides the decorative panel on narrow screens.
  5. **Component styling.** 8bad369 touched 12 style files (+1974/−36).
     - [todos.component.scss](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todos.component.scss) (334 lines), [sidebar.component.scss](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/core/sidebar/sidebar.component.scss) (221), [todo-form.component.scss](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todo-form/todo-form.component.scss) (340), [todo-item.component.scss](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todo-item/todo-item.component.scss) (228), plus topbar, confirm-modal, group-form and tag-form.
     - [todos.component.scss:105-116](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todos.component.scss#L105-L116): `.tag-dropdown { position: absolute; border: 1px solid var(--color-border); border-radius: var(--radius); box-shadow: 0 4px 16px rgba(0,0,0,0.08); z-index: 20; }`.
     - Hover and transition rules appear throughout, for example `transition: background 0.15s, color 0.15s;`.
- **Gaps:**
  - **There's no visual verification**: no screenshots, visual tests or design reference, and the commit messages are terse.
  - Responsive support is thin. The only `@media` rules are on the auth pages; the app shell, sidebar and todos have none, and the sidebar is a fixed 240px.
  - There is no written style guide, so "team conventions" is implied only by consistent token use. This is weak.
  - Some colours are hard-coded and bypass the tokens, for example `#ffffff` and the login gradient.
- **Excluded:** The `styles.scss` CLI comment from daf7ca7. `app.html` and `app.scss` have no styling. There are no other authors.
- **Suggestion:** Add a responsive breakpoint for the layout and sidebar, for example collapsing the sidebar below 768px. Replace the hard-coded colours with tokens. Add a README "UI" section with screenshots of the login page, todo list and drawer, and state the visual check in the commit message.

### Handle overflowing content on a page; `middle`

> **Description**: Handle overflowing content on a page by applying appropriate markup and styling adjustments based on the signed requirements. Ensure that text, media, and containers display correctly within their boundaries and do not break the page layout.
>
> **Outcomes**:
> - Updated markup and styles to control overflow behavior;
> - Page sections render correctly without layout breakage;

- **Status:** Done
- **Verdict:** Partially covered. Overflow handling is applied deliberately across the UI, but it all came in one commit (8bad369). There is no later fix and no visual test.
- **Evidence:**
  1. **Todo item text wrapping and a flex-shrink fix.** [todo-item.component.scss:47](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todo-item/todo-item.component.scss#L47), with related rules at lines 57, 65, 104 and 192. Commit 8bad369.
     - Snippet: `.todo-body { flex: 1; min-width: 0; }`, `.todo-title { word-break: break-word; }`, `.todo-desc { word-break: break-word; }`, `.tag-chip { white-space: nowrap; }`.
     - Long text wraps inside the card, and `min-width: 0` stops the flex child from pushing the row wider.
     - *Spot-check: blame on lines 47, 57 and 65 confirmed 8bad369 by orchestrator.*
  2. **Sidebar name truncation, plus a scrolling sidebar.** [sidebar.component.scss:183-188](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/core/sidebar/sidebar.component.scss#L183-L188). Commit 8bad369.
     - Snippet: `.item-name { flex: 1; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }`.
     - Line 206 has `.inline-input { min-width: 0 }`, and line 9 has `overflow-y: auto`.
     - *Spot-check: blame on lines 183–188 confirmed.*
  3. **App shell scroll containment.** [layout.component.scss:1-18](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/core/layout/layout.component.scss#L1). Commits 699b806 (grid) and 8bad369 (overflow).
     - Snippet: `.app-container { display: grid; grid-template-columns: 240px 1fr; height: 100vh; overflow: hidden; }`, `.main-area { ... overflow: hidden; }`, `.content { flex: 1; overflow-y: auto; }`.
     - Only the content area scrolls, so the shell stays fixed when there are many todos.
  4. **Drawer and topbar.** Commit 8bad369.
     - [todo-form.component.scss:73](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todo-form/todo-form.component.scss#L73): `.drawer-form { overflow-y: auto; flex: 1 }` inside a `height: 100vh` drawer.
     - [topbar.component.scss:9](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/core/topbar/topbar.component.scss#L9): `position: sticky; top: 0; flex-shrink: 0`.
  5. **Auth pages: `overflow: hidden` with `min-height: 100vh`.** [login.component.scss:11](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/login/login.component.scss#L11). Commit 8bad369. Weak, because it is decorative clipping.
- **Gaps:**
  - Everything is in 8bad369. `git log -G"overflow|ellipsis|min-width: 0|word-break"` returns only that commit, so no later fix to a broken layout exists.
  - Todo titles have no ellipsis or line-clamp. There is no `overflow-wrap`, no `max-width` on chips, and no `[title]` tooltip on truncated text.
  - The `1fr` grid column and `.content` lack `min-width: 0` / `min-height: 0`, so wide content could still stretch the column. This is untested.
  - The app has no media, and there are no visual or e2e tests.
- **Excluded:** None. The repo has a single author.
- **Suggestion:** Make a deliberate fix commit:
  - add a line-clamp with a `[title]` tooltip on `.todo-title`
  - add `min-width: 0` on `.main-area` and `.content`
  - add `overflow-wrap: anywhere` for long unbroken strings
  - give chips a `max-width` with an ellipsis

  Optionally add a Playwright screenshot test using a very long title, group name and tag name.

### Use basic box model and handle margin collapsing; `middle`

> **Description**: Use the basic box model to control spacing, borders, and element dimensions in assigned layout tasks. Handle margin collapsing correctly to avoid unexpected gaps and ensure that page structure matches the provided design.
>
> **Outcomes**:
> - Styled layout applying box model properties;
> - Fixed margin collapsing issues in page styles;

- **Status:** Done
- **Verdict:** Partially covered. The box model is applied throughout. Margin collapsing is avoided only implicitly, with no explicit fix.
- **Evidence:**
  1. **Global box-model reset and body margin reset.** [styles.scss:33-43](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/styles.scss#L33-L43). Commits 699b806 and 8bad369.
     - Snippet: `* { box-sizing: border-box; }` and `body { ... margin: 0; ... }`.
     - Dimensions include padding and border, and the browser's default 8px body margin is removed.
     - *Spot-check: blame confirmed 699b806 for `box-sizing` and `margin: 0`, and 8bad369 for the font and colour lines, by orchestrator.*
  2. **Grid and flex layouts with fixed dimensions.** [layout.component.scss:1-7](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/core/layout/layout.component.scss#L1-L7). Commits 699b806 and 8bad369.
     - Snippet: `.app-container { display: grid; grid-template-columns: 240px 1fr; height: 100vh; overflow: hidden; }` and `.main-area { display: flex; flex-direction: column; ... }`.
     - Margins never collapse inside grid or flex containers, and `overflow: hidden` creates a new block formatting context (BFC), which also stops collapsing.
     - *Spot-check: blame confirmed.*
  3. **Zero top margins with bottom-only spacing on headings and paragraphs.** Commits 8bad369 and 699b806.
     - [login.component.scss:65-79](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/login/login.component.scss#L65-L79): `.auth-brand { margin: 0 0 8px; }` and `.auth-brand-sub { margin: 0; }`.
     - [confirm-modal.component.scss:32-45](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/shared/components/confirm-modal/confirm-modal.component.scss#L32-L45).
     - [todos.component.scss:324-331](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todos.component.scss#L324-L331): `.empty-title { margin: 0 0 6px; }` and `.empty-sub { margin: 0; }`.
     - This is the standard way to stop adjacent block margins stacking up.
  4. **`gap` used instead of sibling margins** in sidebar, todo-form, todos and todo-item (8–9 uses each), and in the auth pages, topbar and modals. Commits 699b806 and 8bad369. Weak, because the individual lines were not quoted or blamed.
  5. **`box-sizing: border-box` on form inputs.** [group-form.component.scss:26](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/shared/components/group-form/group-form.component.scss#L26) and `tag-form.component.scss:26`. Weak, because it duplicates the global reset.
- **Gaps:**
  - **There is no explicit margin-collapsing fix.** `git log -G"margin|flow-root|gap:" -- '*.scss'` returns only the two initial UI commits, there is no `display: flow-root`, and no commit message mentions margins or spacing.
  - Collapsing is avoided implicitly through flex/grid, resets and bottom-only margins.
  - The reset is `*` only and doesn't cover `::before` / `::after`.
  - There is no design reference and no visual test to show "matches the provided design".
- **Excluded:** None. The repo has a single author.
- **Suggestion:** Make a small explicit fix and give it a clear commit message, such as "fix collapsing margins in empty state". For example, turn the `.empty-title`/`.empty-sub` stack into a flex column with `gap`, or add `display: flow-root` to a wrapper. Also extend the reset to `*, *::before, *::after`.

## Software - Code-Based Testing

### Apply community-recommended practices and methodologies for automating testing; `key`, `junior`

> **Description**: Apply community-recommended practices and methodologies when writing and maintaining automated tests for assigned features. Structure, name, and organize tests according to accepted patterns to improve readability, reliability, and long-term maintainability of the test suite.
>
> **Outcomes**:
> - Automated tests implemented following recommended structure and conventions;
> - Existing tests refactored to align with accepted patterns;
> - Test coverage report reviewed with identified gaps addressed;

- **Status:** Done
- **Verdict:** Partially covered. The conventions and the refactor of existing tests are well supported. No coverage report review was found.
- **Evidence:**
  1. **Backend suite written to one consistent convention.** Commits 2003af9 and 6938151 (22 files, about 1,964 lines).
     - [GetToDoGroupsQueryHandlerTests.cs](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Groups/Queries/GetToDoGroupsQueryHandlerTests.cs) (185 of 185 lines yours) and [RegisterCommandValidatorTests.cs](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Auth/Validators/RegisterCommandValidatorTests.cs).
     - Test names follow `Handle_Should_X_When_Y` / `Should_X_When_Y`, for example `Handle_Should_ReturnFirstPage_WhenPageNumberIs1` and `Should_HaveError_WhenEmailExceedsMaxLength`.
     - Each test uses `// Arrange / Act / Assert` and checks one behaviour.
     - The test folders mirror the production layout: `Auth|Groups|Tags|Todos` × `Commands|Queries|Validators`.
     - xUnit builds a fresh class instance per test, so each test gets new mocks (isolation).
     - Validators are tested with FluentValidation's `TestValidate` and `ShouldHaveValidationErrorFor`.
  2. **Existing tests refactored to the accepted patterns.** Commit 220c2e0 ("fix todo tests"), on [UpdateToDoItemCommandHandlerTests.cs](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Todos/Commands/UpdateToDoItemCommandHandlerTests.cs).
     - The test `Handle_Should_UpdateEntityAndReturnSuccess_WhenTodoExists` was renamed to `..._ReturnDto_...`.
     - The weak assertion `result.Value.Should().Be(todoId)` was replaced with per-field DTO checks (`result.Value.Id.Should().Be(todoId)`, plus Title and Tags).
     - The mock setup was simplified to `new List<ToDoItem> { existingTodo }.BuildMockDbSet()`.
     - `DeleteToDoItemCommandHandler.cs` was renamed to `DeleteToDoItemCommandHandlerTests.cs` to match the `{Handler}Tests.cs` naming.
     - Earlier, 4c65e6b edited 6 existing todo test files.
     - *Spot-check: the 220c2e0 diff for the rename, the assertion change and the file rename was confirmed by orchestrator.*
  3. **Frontend specs following Angular `TestBed` conventions.** Commit 8bad369 (13 spec files, about 1,700 lines).
     - [auth.service.spec.ts](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/auth.service.spec.ts): `TestBed.configureTestingModule({ providers: [provideHttpClient(), provideHttpClientTesting(), provideRouter([]), { provide: ConfigService, useValue: mockConfigService() }] })`.
     - Each test cleans up with `afterEach(() => httpMock.verify())`, and tests are grouped by behaviour in nested `describe` blocks.
  4. **A written test-convention document.** `.claude/commands/write-feature-tests.md` (175 lines), added in 699b806 and deleted in 8bad369.
     - It sets rules such as "Mirror the feature folder structure", "File naming: {HandlerName}Tests.cs" and the library table.
     - Weak: it is a Claude Code command prompt and may be AI-written. Read it with `git show 8bad369^:.claude/commands/write-feature-tests.md`.
     - *Spot-check: the add and delete commits were confirmed.*
- **Gaps:**
  - **No coverage report review.** The only coverage piece is the template `coverlet.collector` package. There is no `.runsettings`, no coverage script, and no vitest coverage config.
  - The fill-in test commits (220c2e0, 6938151, 8bad369) only imply that gaps were addressed. This is weak.
  - **The stale failing test** `UpdateToDoItemCommandValidatorTests.cs:81` was not maintained when 8bad369 changed the rule.
  - There are no integration or API tests and no CI.
  - The conventions are not enforced by any tooling.
- **Excluded:** The `.claude/commands` prompt is possibly AI-written. There are no other authors.
- **Suggestion:**
  - Run `dotnet test --collect:"XPlat Code Coverage"` and `ng test --coverage`, and add a `.runsettings` file or an npm `coverage` script.
  - Fix the stale test.
  - Add tests for the uncovered code the report shows, and commit it as "add coverage config and fill gaps".

### Structure tests using framework capabilities; `key`, `junior`

> **Description**: Structure automated tests using capabilities provided by the testing framework to organize cases, share setup logic, and manage test data for the assigned component. Apply grouping, lifecycle management, and reusable configurations to keep tests clear, isolated, and easy to maintain as the codebase evolves.
>
> **Outcomes**:
> - Test suite organized with logical grouping and shared setup;
> - Reusable test fixtures or helpers implemented in code;
> - Updated test coverage for new functionality without duplication;

- **Status:** Done
- **Verdict:** Partially covered. Grouping, per-test setup, `[Theory]` and `describe`/`beforeEach` are well covered. The helpers are copied into each file instead of being shared, which goes against "without duplication".
- **Evidence:**
  1. **xUnit constructor setup and private builder helpers.** [GetToDoGroupsQueryHandlerTests.cs:16-44](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Groups/Queries/GetToDoGroupsQueryHandlerTests.cs#L16-L44) (6938151). The same pattern is in [GetTagsQueryHandlerTests.cs:16-44](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Tags/Queries/GetTagsQueryHandlerTests.cs#L16-L44) (6938151) and [GetToDoItemsQueryHandlerTests.cs:17-45](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Todos/Queries/GetToDoItemsQueryHandlerTests.cs#L17-L45) (220c2e0).
     - Snippet: the constructor does `_contextMock = new Mock<IApplicationDbContext>(); _handler = new GetToDoGroupsQueryHandler(_contextMock.Object);`. Helpers: `private void SetupMockDb(List<ToDoGroup> groups) { var dbSetMock = groups.BuildMockDbSet(); _contextMock.Setup(x => x.Set<ToDoGroup>()).Returns(dbSetMock.Object); }` and `private static List<ToDoGroup> BuildGroups(int count, Guid? userId = null)`.
     - Each class reuses these in 7–8 tests.
     - *Spot-check: blame on lines 16–26 confirmed 6938151 by orchestrator.*
  2. **Shared fixture state built in the constructor.** [LoginCommandHandlerTests.cs:15-44](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Auth/Commands/LoginCommandHandlerTests.cs#L15-L44) (6938151).
     - The constructor builds `_existingUser`, stubs `_configurationMock.Setup(x => x["Jwt:ExpirationInDays"]).Returns("7")` and the token provider, then builds the handler.
     - The same pattern appears in the other Auth tests and in the command handler tests.
  3. **`[Theory]` + `[InlineData]`, with test classes grouped by feature.** [LoginCommandValidatorTests.cs:21-47](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Auth/Validators/LoginCommandValidatorTests.cs#L21-L47) (6938151).
     - Snippet: `[Theory] [InlineData("")] [InlineData(" ")] [InlineData(null)] public void Should_HaveError_WhenEmailIsNullOrEmpty(string? email)`.
     - The same is used in the AddTag, GetTags, Register and GetToDoItems validator tests.
     - The namespaces mirror the CQRS layout, for example `Application.UnitTests.Groups.Queries`.
  4. **Frontend `describe` nesting and mock factories.** Commit 8bad369.
     - [todos.component.spec.ts:15-60](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todos.component.spec.ts#L15-L60): `makeTodosServiceMock()`, `makeGroupServiceMock()`, `makeTagServiceMock()` and `async createComponent()` with `TestBed` providers.
     - [login.component.spec.ts:9-29](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/login/login.component.spec.ts#L9-L29) nests `describe('form validation' | 'submit()' | 'showPassword signal')`.
     - [todo-item.component.spec.ts](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todo-item/todo-item.component.spec.ts) has five nested `describe` blocks.
  5. **Service specs set up `TestBed` and an HTTP mock before each test and verify it after.** [group.service.spec.ts:23-41](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/shared/services/group.service.spec.ts#L23-L41) and `tag.service.spec.ts:23-41` (8bad369).
     - `TestBed` is configured in `beforeEach`, and `afterEach(() => httpMock.verify())` checks no requests are left over. There is one `describe` per method.
- **Gaps:**
  - xUnit's shared-setup features are not used: no `IClassFixture`, `ICollectionFixture`, `IDisposable`, `[MemberData]` or `[ClassData]`.
  - There is no shared test base class or helpers folder.
  - **Duplication:**
    - `SetupMockDb` and the `BuildX` builders are copy-pasted in 3 backend test classes.
    - `makePaginatedList<T>` is repeated in **4** frontend specs: group.service, tag.service, todos.component and todos.service. *Orchestrator correction: the worker said 3.*
    - `mockConfigService()` is repeated in 3 specs.
  - "Updated coverage for new functionality" rests on bulk test commits. This is weak.
- **Excluded:** None. The repo has a single author.
- **Suggestion:**
  - Extract `tests/Application.UnitTests/Common/DbContextMockExtensions.SetupDbSet<T>()` and a `TestDataBuilders` class.
  - Move `makePaginatedList` and `mockConfigService` into `src/app/testing/test-helpers.ts`.
  - Optionally use `[MemberData]` for the paging validator cases.
  - Commit this as a test refactor.

### Use assertions to validate test outcomes; `key`, `junior`

> **Description**: Use assertions in automated tests to validate that implemented functionality produces the expected results based on requirements. Apply appropriate assertion types to check outputs, state changes, and error conditions so that defects are detected early and test behavior is explicit.
>
> **Outcomes**:
> - Test cases updated with appropriate assertions;
> - Implemented negative and edge case assertions in tests;
> - Failing and passing test results reflecting expected behavior;

- **Status:** Done
- **Verdict:** Covered. All six assertion categories are present, and the existing assertions were improved in 220c2e0. Test results: backend 148 passed / 1 failed, frontend 154 passed / 1 failed. Both failures are stale expectations, and both show the assertions catching a change in behaviour.
- **Evidence:**
  1. **Negative and edge-case validator assertions.** Commits 2003af9, 220c2e0 and 6938151.
     - [GetToDoItemsQueryValidatorTests.cs:69-79](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Todos/Validators/GetToDoItemsQueryValidatorTests.cs#L69-L79): `PageSize: 101` is checked with `.WithErrorMessage("Page size must not exceed 100.")`.
     - [AddToDoItemCommandValidatorTests.cs:60-77](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Todos/Validators/AddToDoItemCommandValidatorTests.cs#L60-L77): `new string('A', 101)` is checked against "Title must not exceed 100 characters". The same file also covers null or whitespace titles and a past due date.
     - [AddTagCommandValidatorTests.cs:45-52](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Tags/Validators/AddTagCommandValidatorTests.cs#L45-L52): `new string('A', 21)` is checked against "Name must not exceed 20 characters".
     - *Spot-check: the line 79 message was confirmed by orchestrator.*
  2. **Error-condition and negative interaction assertions.** [RefreshTokenCommandHandlerTests.cs:48-51](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Auth/Commands/RefreshTokenCommandHandlerTests.cs#L48-L51). Commit 6938151.
     - Snippet: `result.IsFailure.Should().BeTrue(); result.Error!.Type.Should().Be(ErrorType.Unauthorized); _contextMock.Verify(x => x.SaveChangesAsync(It.IsAny<CancellationToken>()), Times.Never);`
     - The tests at lines 42–159 cover a null, empty, missing, revoked and expired token, plus a state-change check that the old token is revoked.
     - *Spot-check: the `Times.Never` assertion at line 51 was confirmed.*
  3. **Existing test assertions improved.** [UpdateToDoItemCommandHandlerTests.cs](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Todos/Commands/UpdateToDoItemCommandHandlerTests.cs). Commit 220c2e0.
     - `result.Value.Should().Be(todoId)` was replaced with per-field checks on the returned DTO (`Id`, `Title`, `Description`, `Status`, `DueDate`, `ToDoGroupId`, and `Tags.Should().BeEmpty()`).
     - The commit also added `Should_HaveError_WhenTagIdsContainsEmptyGuid`, using `ShouldHaveValidationErrorFor("TagIds[0]")`.
  4. **Collection and edge assertions for paging and sorting.** [GetToDoItemsQueryHandlerTests.cs](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Todos/Queries/GetToDoItemsQueryHandlerTests.cs). Commit 220c2e0.
     - Page beyond range (lines 83–97): `Items.Should().BeEmpty(); TotalCount.Should().Be(5);`.
     - Sort order at [line 193](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Todos/Queries/GetToDoItemsQueryHandlerTests.cs#L193): `Items.Select(i => i.Title).Should().BeInAscendingOrder()`.
  5. **Frontend error, negative and edge assertions.** Commit 8bad369.
     - [auth.interceptor.spec.ts:96-118](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/auth.interceptor.spec.ts#L96-L118): a 500 response is checked with `expect(authMock.refresh).not.toHaveBeenCalled(); expect(errorReceived?.status).toBe(500)`.
     - [utils.spec.ts:14-27](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/shared/utils.spec.ts#L14-L27): `expect(decodeJwtPayload('onlyone')).toBeNull()`.
     - [todo-form.component.spec.ts:152-166](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todo-form/todo-form.component.spec.ts#L152-L166): an empty title is checked with `.not.toHaveBeenCalled()`, and a valid title with `toHaveBeenCalledWith(expect.objectContaining({...}))`.
  - **Test results** (outcome 3):
    - **Backend:** 148 passed, 1 failed. The failure is `UpdateToDoItemCommandValidatorTests.cs:81`, stale since 8bad369 made `ToDoGroupId` nullable.
    - **Frontend:** `ng test` run by two workers gave 154 passed, 1 failed (13 of 14 files pass). The failure is [todos.service.spec.ts:81](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todos.service.spec.ts#L81), which expects param `tagId` but gets `null`.
    - *Orchestrator root cause: the 3b9d81c "fix filter bug" changed `params.set('tagId', …)` to `params.set('TagIds', …)` in `todos.service.ts:30`, but the spec (8bad369) wasn't updated. This is a stale test, not a bug.*
- **Gaps:**
  - Neither suite is fully green: 2 stale tests across 303.
  - There is no CI and no history of a test catching a defect before merge.
  - Blame was not run line by line on the Auth, Group and Tag tests. This is a single-author repo.
- **Excluded:** None. The repo has a single author.
- **Suggestion:** Update the two stale test expectations without touching production code. In `UpdateToDoItemCommandValidatorTests.cs:81`, assert that a null `ToDoGroupId` is valid. In `todos.service.spec.ts:81`, expect the `TagIds` param. Then re-run both suites for a clean green result.

### Use dummy data for testing; `key`, `junior`

> **Description**: Use dummy data to validate application behavior under different scenarios for the assigned feature or component. Create and maintain representative test inputs that simulate real-world and edge case conditions to verify correctness and prevent regressions.
>
> **Outcomes**:
> - Test cases implemented with representative dummy data;
> - Dummy data generators or fixtures added to test codebase;
> - Updated documentation describing covered scenarios;

- **Status:** Done
- **Verdict:** Partially covered. The test cases use varied dummy data with local builders. Shared fixtures are missing, and no documentation of the covered scenarios exists.
- **Evidence:**
  1. **Per-class dummy-data builders covering many scenarios.** [GetToDoGroupsQueryHandlerTests.cs:27-43](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Groups/Queries/GetToDoGroupsQueryHandlerTests.cs#L27-L43). Commit 6938151.
     - Snippet: `BuildGroups(int count, Guid? userId = null) { for (int i = 1; i <= count; i++) groups.Add(new ToDoGroup { Name = $"Group {i:D2}", UserId = userId ?? Guid.NewGuid(), UpdatedAt = DateTime.UtcNow.AddMinutes(-i) }); }`
     - Other users' data mixed in to test user scoping, at [lines 101-117](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Groups/Queries/GetToDoGroupsQueryHandlerTests.cs#L101-L117): `groups.AddRange(BuildGroups(5)); // groups belonging to other users`, with the result checked as `TotalCount.Should().Be(3)`.
     - A page beyond the end of the data at lines 84–97.
     - [GetToDoItemsQueryHandlerTests.cs:23-44](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Todos/Queries/GetToDoItemsQueryHandlerTests.cs#L23-L44) has `BuildItems(count, groupId, status)` (220c2e0).
     - *Spot-check: blame on lines 101–108 confirmed 6938151 by orchestrator.*
  2. **Edge-case input values.** Commits 6938151 and 220c2e0.
     - `[Theory][InlineData("")][InlineData(" ")][InlineData(null)]` in [LoginCommandValidatorTests.cs:22-24](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Auth/Validators/LoginCommandValidatorTests.cs#L22-L24).
     - Boundary lengths `new string('A', 51)` and `('A', 50)` in [AddToDoGroupCommandValidatorTests.cs:45](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Groups/Validators/AddToDoGroupCommandValidatorTests.cs#L45).
     - An email of 101 characters, `new string('a', 95) + "@b.com"`, in [RegisterCommandValidatorTests.cs:38-39](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Auth/Validators/RegisterCommandValidatorTests.cs#L38-L39).
     - Page numbers `[InlineData(0)][InlineData(-1)]` in [GetToDoGroupsQueryValidatorTests.cs:25-26](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Groups/Validators/GetToDoGroupsQueryValidatorTests.cs#L25-L26).
  3. **A shared user fixture.** [LoginCommandHandlerTests.cs:22](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Auth/Commands/LoginCommandHandlerTests.cs#L22). Commit 6938151. `_existingUser` is built once in the constructor and reused through `new List<User> { _existingUser }.BuildMockDbSet()`.
  4. **Frontend dummy data and fake JWTs.** Commit 8bad369.
     - [group.service.spec.ts:16-23](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/shared/services/group.service.spec.ts#L16-L23): `makePaginatedList<T>()`, `groupA = { id: 'g-1', name: 'Work' }` and `groupB = { name: 'Personal' }`.
     - [utils.spec.ts:4](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/shared/utils.spec.ts#L4) builds a fake JWT: `` `header.${btoa(JSON.stringify(payload))}.signature` ``. Line 25 uses `btoa('not-json-at-all')` for a malformed token.
  5. **Guide that lists the scenarios to cover.** `.claude/commands/write-feature-tests.md` (699b806, deleted in 8bad369). Weak.
     - It lists success, not-found and tag-fetch paths per handler, and "empty string, whitespace, and null for required strings; boundary values (e.g. 0, -1, 101)".
     - It is an AI prompt file and is no longer in the current tree.
- **Gaps:**
  - There is no shared builder or fixture folder. The builders are private and copied per class.
  - There is no Bogus or AutoFixture, no EF `HasData` seed data, no `.http` files and no Swagger examples.
  - The data is mostly synthetic (`"Group 01"`, `"Todo Item 1"`). It has few realistic values, such as future or past due dates or tag colours.
  - **No scenario documentation** exists in the current tree. The README has none, and descriptive test names count only as weak evidence.
- **Excluded:** The `.claude/commands` prompt is possibly AI-written. There are no other authors.
- **Suggestion:** Add `tests/Application.UnitTests/TestData/` with `GroupBuilder`, `TagBuilder` and `ToDoItemBuilder`, using realistic values: future and past due dates, every status, real hex colours, and items with and without tags. Move the duplicated builders into it. Add a "Testing" section to the README listing the scenarios covered: pagination bounds, user scoping, validation limits and not-found paths.

### Use unit test techniques; `key`, `junior`

> **Description**: Write and execute unit tests for implemented functionality based on requirements and unexpected behavior. Cover typical flows, edge cases, and error conditions to verify that the code works as intended. Maintain and update tests when the related code changes to prevent regressions and keep the functionality reliable.
>
> **Outcomes**:
> - Implemented unit tests covering business logic scenarios;
> - Refactored code to improve testability;
> - Test suite run successfully with new tests;

- **Status:** Done
- **Verdict:** Partially covered. The business-logic unit tests are strong. The code was designed for testability from the start, so no refactor exists to cite. The suites are not fully green.
- **Evidence:**
  1. **RefreshToken handler: 7 scenarios.** [RefreshTokenCommandHandlerTests.cs:42-183](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Auth/Commands/RefreshTokenCommandHandlerTests.cs#L42-L183). Commit 6938151.
     - Error cases: the token is `Null` (L42), `Empty` (L55), `NotFound` (L66), `IsRevoked` (L80) or `IsExpired` (L105).
     - Typical flow: `ReturnNewTokens_WhenRefreshTokenIsValid` (L130).
     - Token rotation: `RevokeOldToken_WhenRefreshTokenIsValid` (L159).
     - The handler's dependencies (`IApplicationDbContext`, `ITokenProviderService`, `IConfiguration`) are all mocked.
     - *Spot-check: the 7 test names and line numbers were confirmed by orchestrator.*
  2. **Register handler.** [RegisterCommandHandlerTests.cs:45-96](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Auth/Commands/RegisterCommandHandlerTests.cs#L45-L96). Commit 6938151.
     - Covers success, the password being stored hashed, and a conflict when the email is taken: `result.Error!.Type.Should().Be(ErrorType.Conflict); _contextMock.Verify(x => x.SaveChangesAsync(...), Times.Never)`.
  3. **GetToDoItems: 8 filter, sort and paging tests.** [GetToDoItemsQueryHandlerTests.cs:47-217](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Todos/Queries/GetToDoItemsQueryHandlerTests.cs#L47-L217). Commit 220c2e0.
     - Paging: first page, second page, and a page past the end.
     - Filters: by group, status and tags.
     - Sort by title, and an empty result when nothing matches.
     - In the same commit, existing tests were updated when the code changed.
  4. **Tests updated alongside production changes.** Commit 4c65e6b.
     - It added `ToDoGroupId` to the commands and, in the same commit, updated 6 todo test files, for example adding `Guid.NewGuid());` to the `AddToDoItemCommand` in its test.
     - Commit daf7ca7 did the same with a one-line change.
  5. **Testability built into the design.**
     - [IApplicationDbContext.cs](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Common/Interfaces/IApplicationDbContext.cs) was added in 2003af9, together with the test project.
     - [ITokenProviderService.cs](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Common/Interfaces/ITokenProviderService.cs) was added in 4c65e6b.
     - Dependencies are passed in through constructors, so they can be mocked.
     - On the frontend, [utils.ts](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/shared/utils.ts) has a pure `decodeJwtPayload` function (699b806) with 6 tests in `utils.spec.ts`.
     - *Spot-check: the interface add-commits 2003af9 and 4c65e6b were confirmed.*
- **Test-run status:** backend 148 passed, 1 failed; frontend 154 passed, 1 failed. Both failures are stale expectations (see "Use assertions" above), so **neither suite is fully green**.
- **Gaps:**
  - **No commit refactors code for testability.** The interfaces and dependency injection were there from the start, so "designed for testability" is the honest framing, and the "refactored" outcome is weak.
  - The 4c65e6b test edits were signature adaptations, not refactors.
  - There is no CI.
  - The frontend specs were not read in depth for scenarios.
- **Excluded:** None. The repo has a single author.
- **Suggestion:** Fix the two stale tests by changing their expectations only, then re-run both suites to get a clean green result. For the refactor outcome, introduce a clock abstraction (`TimeProvider`) in place of `DateTime.UtcNow` in the refresh-token expiry logic, and add expiry tests that use a fixed time in the same commit.

## Software - Application Design

### Create components and modules using basic design techniques; `trainee`

> **Description**: Create components and modules based on given requirements using basic design techniques and team conventions. Structure the code clearly so it's easy to understand. Extend and integrate with other parts of the system.
>
> **Outcomes**:
> - Implemented component matching specific requirements;
> - Integrated module with existing codebase;

- **Status:** Done
- **Verdict:** Covered.
- **Evidence:**
  1. **Backend Tags slice built end to end to the existing conventions.** Commit 7b45168 (32 files, +352/−127).
     - The folders follow the same layout as Todos and Groups: `Application/Features/Tags/{Commands,Queries,Handlers,Validators,Dtos}`.
     - [TagsController.cs:11](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Controllers/TagsController.cs#L11): `public class TagsController : BaseController`. It reuses the shared `[Authorize]`, `GetUserId()` and `ErrorResult` ([lines 23-27](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Controllers/TagsController.cs#L23-L27)).
     - [AddTagCommand.cs:7](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Tags/Commands/AddTagCommand.cs#L7): `record AddTagCommand(string Name, string Colour, Guid UserId) : IRequest<Result<TagDto>>`.
     - [GetTagsQueryHandler.cs:17-32](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Tags/Handlers/GetTagsQueryHandler.cs#L17-L32): `.AsNoTracking().Where(t => t.UserId == request.UserId).OrderBy(t => t.Name).Select(...)`, then `PaginatedList.CreateAsync`.
     - [AddTagCommandValidator.cs:10-19](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Tags/Validators/AddTagCommandValidator.cs#L10-L19): `.NotEmpty().MaximumLength(20)`.
     - *Spot-check: blame shows all 56 lines of TagsController.cs from 7b45168, confirmed by orchestrator.*
  2. **New code is picked up automatically.** [DependencyInjection.cs:15-22](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/DependencyInjection.cs#L15-L22) scans the assembly (`AddValidatorsFromAssembly`, `RegisterServicesFromAssembly`). [Program.cs:29-30](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Program.cs#L29-L30) wires the layers with `AddInfrastructure(...)` and `AddApplicationServices()`, so the new slice needed no manual registration.
  3. **Persistence and domain for tags.** Commit 4c65e6b.
     - [Tag.cs](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Domain/Entities/Tag.cs) holds `UserId`, `User` and `List<ToDoItem> ToDoItems`.
     - [TagConfiguration.cs:7-24](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Configurations/TagConfiguration.cs#L7-L24) sets `HasMaxLength(20)` and `OnDelete(Restrict)`.
     - The `AddUsersRefreshTokensTags` migration creates the table, and the max lengths match the validator.
     - *Spot-check: Tag.cs and TagConfiguration.cs were added in 4c65e6b, confirmed.*
  4. **Integrated into the existing Todos feature.** 7b45168 also extended the existing Add, Update, GetById and Get handlers, the validators and `ToDoItemDto` with tags.
  5. **Frontend tag slice.** Commit 699b806.
     - [tag.service.ts:8-36](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/shared/services/tag.service.ts#L8-L36) keeps tags in a private signal exposed read-only (`private _tags = signal<Tag[]>([]); tags = this._tags.asReadonly();`) and updates it with `tap`.
     - [tag-form.component.ts:13-45](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/shared/components/tag-form/tag-form.component.ts#L13-L45) is a standalone component with `inject(TagService)`.
     - The sidebar uses both ([sidebar.component.ts:17](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/core/sidebar/sidebar.component.ts#L17), [:69](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/core/sidebar/sidebar.component.ts#L69)).
     - Module structure: 099c835 set up the layered Api, Application, Domain and Infrastructure projects. Weak, because it was checked with `--stat` only.
- **Gaps:**
  - There are no written requirements, issues or PRs, so the requirements are inferred from commits.
  - The Tags slice tests (6938151) and `tag.service.spec.ts` were not read for this topic.
- **Excluded:** None. The repo has a single author.
- **Suggestion:** Cite 6938151's Tag handler and validator tests alongside the slice. For the next feature, write a short requirement note in the commit message or README and refer to it.

### Create reusable structures by applying design strategies and methodologies; `junior`

> **Description**: Create reusable structures by applying appropriate design strategies and methodologies based on functional and non-functional requirements. Structure components and interactions so they can be added or adapted without rework in similar scenarios. This work reduces duplication and supports consistent implementation across related features.
>
> **Outcomes**:
> - Implemented reusable component module used in multiple features;
> - Refactored existing code to apply a consistent design structure;
> - Tests covering the reusable structure with passing results;

- **Status:** Done
- **Verdict:** Partially covered. The reuse and the refactor to a consistent structure are well proven, but most reusable pieces have no dedicated tests.
- **Evidence:**
  1. **Shared form and confirm components, each used in 2 features.**
     - [group-form.component.ts:17](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/shared/components/group-form/group-form.component.ts#L17) and [tag-form.component.ts:21](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/shared/components/tag-form/tag-form.component.ts#L21) (699b806) share the binding `visible = model<boolean>(false)`.
     - [confirm-modal.component.ts:10](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/shared/components/confirm-modal/confirm-modal.component.ts#L10) (8bad369): `title = input('Confirm'); message = input('Are you sure?'); confirmed = output(); cancelled = output()`.
     - Usages:
       - `<app-group-form>` in [sidebar.component.html:36](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/core/sidebar/sidebar.component.html#L36) and [todo-form.component.html:77](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todo-form/todo-form.component.html#L77).
       - `<app-tag-form>` in sidebar :90 and todo-form :102.
       - `<app-confirm-modal>` in sidebar :118 and [todos.component.html:138](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todos.component.html#L138).
     - *Spot-check: all 6 usages confirmed by grep.*
  2. **Refactor to a consistent structure with `BaseController.ErrorResult`.** [BaseController.cs:15](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Controllers/BaseController.cs#L15) (4c65e6b).
     - Commit 7b45168 replaced 16 ad-hoc `BadRequest`/`NotFound(result.Error)` returns with it.
     - There are now 16 call sites across 4 controllers: Auth 3, Tags 3, ToDoGroups 5 and ToDoItems 5.
     - *Spot-check: the 7b45168 diff (16 removed, 16 added) was confirmed earlier.*
  3. **Generic `PaginatedList<T>.CreateAsync`.** [PaginatedList.cs:24](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Common/Models/PaginatedList.cs#L24) (2003af9).
     - Used by 3 query handlers: [GetToDoGroupsQueryHandler.cs:28](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Groups/Handlers/GetToDoGroupsQueryHandler.cs#L28), [GetTagsQueryHandler.cs:28](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Tags/Handlers/GetTagsQueryHandler.cs#L28) and [GetToDoItemsQueryHandler.cs:54](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Todos/Handlers/GetToDoItemsQueryHandler.cs#L54).
     - It is tested indirectly by the 3 `Get*QueryHandlerTests`.
  4. **Generic MediatR behaviours applied to every request.** [DependencyInjection.cs:20-21](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/DependencyInjection.cs#L20-L21) registers `LoggingBehavior<,>` and `ValidationBehavior<,>` (2003af9) for all 4 features.
     - `ViewStateService` is shared by 4 components.
  5. **Reusable pieces with dedicated tests.**
     - [click-outside.directive.spec.ts](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/shared/directives/click-outside/click-outside.directive.spec.ts#L14) has 3 cases.
     - [utils.spec.ts](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/shared/utils.spec.ts) has 6 cases for `decodeJwtPayload`.
     - Both are in 8bad369 and are in the passing part of the frontend run. Weak for reuse: each has only one non-test caller.
- **Gaps:**
  - **No dedicated specs** for group-form, tag-form, confirm-modal, `PaginatedList`, `BaseController.ErrorResult`, `LoggingBehavior` or `ValidationBehavior`. *Confirmed with `git ls-files`.*
  - The suites aren't fully green (backend 148/1, frontend 154/1), though the two failures are not in the reusable pieces.
  - `TAG_COLOR_OPTIONS` is used in only one place.
- **Excluded:** None. The repo has a single author.
- **Suggestion:** Add specs for `confirm-modal` (emits `confirmed`/`cancelled`), group-form and tag-form (visibility and submit), plus a `PaginatedListTests` class (checking `TotalPages`, `HasNextPage` and skip/take). Fix the two stale tests so the suites pass.

### Implement solutions based on different requirements types; `junior`

> **Description**: Implement solutions based on functional and non-functional requirements, translating them into working application behavior for the assigned scope. Handle different requirements such as business rules validation, performance expectations, and edge cases within a feature or component. Verify that the implemented solution satisfies the stated acceptance criteria and integrates correctly with existing parts of the system.
>
> **Outcomes**:
> - Implemented feature covering functional and non-functional requirements;
> - Added validation and error handling logic;
> - Test covering implemented scenarios in project;

- **Status:** Done
- **Verdict:** Covered, shown through one feature end to end: authentication (4c65e6b), tested in 6938151. The requirements are inferred, because no written acceptance criteria exist.
- **Evidence:**
  1. **Functional requirements: register, login, refresh and logout.** Commit 4c65e6b.
     - [RegisterCommandHandler.cs:28-68](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Auth/Handlers/RegisterCommandHandler.cs#L28-L68), [LoginCommandHandler.cs:27-60](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Auth/Handlers/LoginCommandHandler.cs#L27-L60), [RefreshTokenCommandHandler.cs:28-70](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Auth/Handlers/RefreshTokenCommandHandler.cs#L28-L70) and [AuthController.cs:20-70](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Controllers/AuthController.cs#L20-L70).
     - Refresh rotates the token: `refreshToken.RevokedAt = DateTime.UtcNow;` and then a new `RefreshToken` is added.
  2. **Validation and business rules.**
     - Password policy in [RegisterCommandValidator.cs:10-20](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Auth/Validators/RegisterCommandValidator.cs#L10-L20) (min 8, upper, lower, digit; email at most 100 characters).
     - Unique email in [RegisterCommandHandler.cs:33-36](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Auth/Handlers/RegisterCommandHandler.cs#L33-L36): `Error.Conflict("Auth.EmailAlreadyTaken", ...)`.
     - Violations go through the existing `ValidationBehaviour` and `GlobalExceptionHandler`, which return 400.
     - *Spot-check: blame on lines 33–36 confirmed 4c65e6b and 7b45168 by orchestrator.*
  3. **Error handling and edge cases.**
     - Login returns one generic `Unauthorized("Auth.InvalidCredentials", "Invalid email or password.")` for both an unknown user and a wrong password, so it doesn't reveal which emails exist.
     - Refresh has a distinct error for each case: `MissingToken`, `InvalidToken`, `RevokedToken` and `ExpiredToken`.
     - A missing config value fails fast with `InvalidOperationException`.
     - `ErrorResult` maps errors to 404, 409, 403, 401 and 400.
     - A failed refresh clears the refresh cookie.
  4. **Non-functional requirements.**
     - **Security:** BCrypt password hashing, and a refresh token from a 64-byte `RandomNumberGenerator` in an `HttpOnly`, `Secure` cookie. JWT validation uses `ValidateLifetime` and `ClockSkew = Zero`.
     - **Abuse protection:** `[EnableRateLimiting("auth")]` with `AddFixedWindowLimiter` ([Program.cs:49-58](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Program.cs#L49-L58)), configured as 10 requests per 10 minutes.
     - **Token lifetimes:** a 30-minute access token and a 7-day refresh token, read from config ([appsettings.json:31-32](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/appsettings.json#L31-L32)).
  5. **Tests for the implemented scenarios.** Commit 6938151, in `tests/Application.UnitTests/Auth/`.
     - Refresh: 7 tests (null, empty, missing, revoked and expired tokens, plus new tokens and revoking the old one).
     - Login: 3 tests (valid, user not found, wrong password).
     - Register: success with a hashed password, and a conflict when the email is taken.
     - Logout: 4 tests.
     - Register validator: 8 or more tests.
- **Gaps:**
  - **No written acceptance criteria.** There are no issues, PRs or specs, and the commit messages are terse.
  - There are no integration tests for rate limiting (expecting 429), the cookie flags or `[Authorize]`.
  - The token and expiry code is repeated across the three handlers.
  - `GetPrincipalFromExpiredToken` appears to be unused.
- **Excluded:** None. The repo has a single author.
- **Suggestion:** Add a `WebApplicationFactory` test that sends 11 logins and expects a 429, and that checks the `HttpOnly`/`Secure` flags on the refresh cookie. A second feature that also fits this topic is filtration and sorting (220c2e0): it uses `AsNoTracking`, server-side paging, a maximum `PageSize` of 100, and has tests.

## Software - Data Storages

### Select data from a database using query language; `key`; `trainee`

> **Description**: Write and execute queries to retrieve required data from a database based on given requirements. Verify that the returned results match the expected fields and conditions for the assigned task.
>
> **Outcomes**:
> - Working queries retrieving required records;
> - Updated data access code returning filtered results;

- **Status:** Done
- **Verdict:** Covered. The query language is LINQ-to-Entities, which EF Core translates to SQL; the repo has no hand-written SQL.
- **Evidence:**
  1. **Query filtering on several conditions and returning only the needed fields.** [GetToDoItemsQueryHandler.cs:18-52](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Todos/Handlers/GetToDoItemsQueryHandler.cs#L18-L52). Commits 7b45168, daf7ca7 and 220c2e0.
     - Snippet: `query.Where(t => t.ToDoGroupId == ...)` (L21), `query.Where(t => t.Status == ...)` (L24) and `query.Where(t => t.Tags.Any(tag => request.TagIds.Contains(tag.Id)))` (L27).
     - Results are mapped to a DTO at L41–52 (`.Select(t => new ToDoItemDto {...})`) rather than returned as entities.
     - 220c2e0 added the status and tag filters to this existing query, which is "updated data access code".
     - *Spot-check: blame on lines 18–39 was confirmed by orchestrator earlier.*
  2. **Queries limited to the current user's data.** Commits 7b45168, daf7ca7 and de50886.
     - [GetTagsQueryHandler.cs:19-25](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Tags/Handlers/GetTagsQueryHandler.cs#L19-L25): `.Where(t => t.UserId == request.UserId).OrderBy(t => t.Name).Select(t => new TagDto {...})`.
     - [GetToDoGroupsQueryHandler.cs:19](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Groups/Handlers/GetToDoGroupsQueryHandler.cs#L19): de50886 added `.Where(u => u.UserId == request.UserId)` to the group query originally written in daf7ca7. *Spot-check: the de50886 diff was confirmed.*
  3. **Single-record lookups.** Commits 7b45168 and daf7ca7.
     - [GetToDoItemByIdQueryHandler.cs:18-20](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Todos/Handlers/GetToDoItemByIdQueryHandler.cs#L18-L20): `.Include(t => t.Tags).FirstOrDefaultAsync(t => t.Id == request.Id)`, which returns NotFound if the record is missing.
     - [GetToDoGroupByIdQueryHandler.cs:17](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Groups/Handlers/GetToDoGroupByIdQueryHandler.cs#L17).
  4. **Unit tests checking filtered results and returned fields.** Commits 220c2e0 and 6938151.
     - [GetToDoItemsQueryHandlerTests.cs:100-116](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Todos/Queries/GetToDoItemsQueryHandlerTests.cs#L100-L116): `Items.Should().AllSatisfy(i => i.ToDoGroupId.Should().Be(targetGroupId))`. The same file also tests the status and tag filters.
     - [GetToDoGroupsQueryHandlerTests.cs:161-182](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Groups/Queries/GetToDoGroupsQueryHandlerTests.cs#L161-L182): `ReturnCorrectDtoFields`.
     - [GetTagsQueryHandlerTests.cs:159-179](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Tags/Queries/GetTagsQueryHandlerTests.cs#L159-L179).
- **Gaps:**
  - There is no raw SQL, so the "query language" is LINQ only.
  - The tests run against in-memory MockQueryable mocks, which can't show whether EF translates the queries to SQL correctly. This is weak.
  - **The by-id lookups don't check the owner.** `GetToDoGroupById`, `UpdateToDoGroup` and `DeleteToDoGroup` have no `UserId` condition, and to-do items have no owner at all (see Security). *Confirmed by orchestrator.*
- **Excluded:** None. The repo has a single author.
- **Suggestion:** Add an owner condition to the by-id queries, for example `FirstOrDefaultAsync(g => g.Id == request.Id && g.UserId == request.UserId)`. Add one integration test against SQLite or Testcontainers SQL Server that runs the `GetToDoItems` filters on a real database.

### Create and modify database objects; `key`, `junior`

> **Description**: Create and modify database objects such as tables, views, and indexes based on feature and change requirements. Update existing structures to support new functionality while preserving data correctness and system behavior.
>
> **Outcomes**:
> - Created and updated tables and indexes in codebase;
> - Migration scripts applied successfully without data issues;
> - Queries adjusted to reflect updated schema structure;

- **Status:** Done
- **Verdict:** Partially covered. Tables and indexes were created and changed in code, and queries were adjusted to match. Nothing records the migrations being applied, and two migrations would fail on databases that already hold data.
- **Evidence:**
  1. **New tables and unique indexes for authentication and tags.** Commit 4c65e6b.
     - Migration [AddUsersRefreshTokensTags](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Migrations/20260513140728_AddUsersRefreshTokensTags.cs#L14) creates `Users`, `RefreshTokens`, `Tags` and the join table `ToDoItemTags`, and adds `ToDoGroups.UserId`.
     - Explicit unique indexes:
       - `IX_Users_Email` comes from [UserConfiguration.cs:24-25](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Configurations/UserConfiguration.cs#L24-L25) `HasIndex(e => e.Email).IsUnique()`.
       - `IX_RefreshTokens_Token` comes from [RefreshTokenConfiguration.cs:32-33](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Configurations/RefreshTokenConfiguration.cs#L32-L33).
     - Delete behaviour: [TagConfiguration.cs:21-24](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Configurations/TagConfiguration.cs#L21-L24) and [ToDoGroupConfiguration.cs:23-26](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Configurations/ToDoGroupConfiguration.cs#L23-L26) set `Restrict` on the user link, and RefreshToken → User is `Cascade`.
     - *Spot-check: blame on the UserConfiguration lines confirmed 4c65e6b by orchestrator.*
  2. **Initial table and performance indexes.** Commits 2003af9 and daf7ca7.
     - [InitialCreate](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Migrations/20260505090510_InitialCreate.cs#L14) creates `ToDoItems` plus `IX_ToDoItems_DueDate`, `_Status`, `_Title` and `_UpdatedAt`.
     - These come from [ToDoItemConfiguration.cs:44-47](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Configurations/ToDoItemConfiguration.cs#L44-L47): `HasIndex(e => e.Title); HasIndex(e => e.UpdatedAt); HasIndex(e => e.DueDate); HasIndex(e => e.Status);`. The indexed columns are the ones the filter and sort queries use.
     - [AddToDoGroup](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Migrations/20260512162511_AddToDoGroup.cs#L14) (daf7ca7) creates `ToDoGroups` and the foreign key from items to groups.
     - *Spot-check: blame on lines 44–47 confirmed 2003af9.*
  3. **Changed column with queries, DTOs and validators updated.** Commit 8bad369.
     - [MakeToDoGroupIdNullable](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Migrations/20260517234308_MakeToDoGroupIdNullable.cs#L14) runs `AlterColumn<Guid>("ToDoGroupId", nullable: true)`, driven by `.IsRequired(false)` at [ToDoItemConfiguration.cs:37](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Configurations/ToDoItemConfiguration.cs#L37).
     - In the same commit: the Add and Update commands and `ToDoItemDto` changed from `Guid` to `Guid?`, and the `NotEmpty()` rule was removed from `UpdateToDoItemCommandValidator`.
     - *Spot-check: blame on line 37 confirmed 8bad369.*
  4. **Queries adjusted when `UserId` was added to groups.** Commits 4c65e6b and de50886.
     - de50886 changed `GetToDoGroupsQuery(..., Guid UserId)`, added `.Where(u => u.UserId == request.UserId)`, and updated `AddToDoGroupCommand(Name, UserId)`.
  5. **Delete behaviour chosen per relationship.** Restrict on groups and tags to user, Cascade on refresh tokens, the join table, and items to groups. Supporting only.
- **Gaps:**
  - **There are no views.**
  - **Nothing records the migrations being applied.** There's no `Migrate()` at startup, no `database update` step and no docs. "Applied successfully" is not supported.
  - **Data risk:** `AddColumn<Guid> UserId` on `ToDoGroups` (AddUsersRefreshTokensTags.cs:14-19) and `ToDoGroupId` on `ToDoItems` (AddToDoGroup.cs:14-19) are `nullable: false` with the default `Guid.Empty` and no data backfill. On a table that already has rows, adding the foreign key would fail. *The migration code was confirmed by orchestrator.* These migrations are safe only on an empty database.
  - The indexes on the foreign-key columns are EF defaults, not chosen by hand. The migration files themselves are tool-generated.
- **Excluded:** The migration and Designer files are EF tool output generated from your configuration code.
- **Suggestion:**
  - Record the migrations being applied: call `MigrateAsync()` at startup or document `dotnet ef database update`.
  - Write one migration that fills in data for existing rows with `migrationBuilder.Sql(...)` before adding a foreign key.
  - Add a composite index for the per-user filter queries.

### Generate Dummy Data for Testing Environments; `junior`

> **Description**: Create and maintain dummy datasets for testing environments on functional and data requirements. Ensure the generated data reflects realistic structure and edge cases so features can be validated reliably. Update datasets when data models or business rules change to keep tests relevant and stable.
>
> **Outcomes**:
> - Data generation module producing realistic datasets;
> - Automated seeding logic integrated into test setup;
> - Sample datasets documented for QA usage;

- **Status:** Done
- **Verdict:** Not found. The only related evidence is the in-memory data builders in the unit tests, which is weak.
- **Evidence:**
  1. **Unit-test data builders.** Weak, because they feed mocks rather than a test database. [GetToDoGroupsQueryHandlerTests.cs:28](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Groups/Queries/GetToDoGroupsQueryHandlerTests.cs#L28). Commit 6938151, with similar builders for Tags and Todos in 220c2e0.
     - Snippet: `for (int i = 1; i <= count; i++) groups.Add(new ToDoGroup { Name = $"Group {i:D2}", UserId = userId ?? Guid.NewGuid(), UpdatedAt = DateTime.UtcNow.AddMinutes(-i) });`
     - They feed MockQueryable `BuildMockDbSet()` mocks. They are not a seeded database or a data-generation module.
- **Gaps:**
  - **No seeding of any kind.** There is no `HasData`, `DbSeeder`, `EnsureCreated`, `MigrateAsync`, Bogus or AutoFixture in `src` or `tests`. *Confirmed by orchestrator with `git grep`.*
  - History contains no seed, `.sql`, `.json`, `.csv` or `.http` files, and docker-compose has no init scripts.
  - The `IsDevelopment()` branch in `Program.cs` only enables Swagger.
  - There is no sample-data documentation; the README is empty.
  - Datasets were never updated when the data model changed.
- **Excluded:** None. The repo has a single author.
- **Suggestion:** Add a Development-only `DbSeeder` in `Infrastructure/Persistence` that uses Bogus with a fixed seed. Call it in the existing `IsDevelopment()` block after `await db.Database.MigrateAsync()`.
  - Seed a demo user, about 20 groups (one empty, one with more than 100 items, one with a very long name), shared and unused tags, and items in every state: done, overdue, no due date, and maximum-length or unicode titles.
  - Add a "Sample data" section to the README listing what is seeded.

### Order and group data from a database using query language; `key`, `junior`

> **Description**: Write database queries that order and group data according to feature requirements. Apply sorting and aggregation to return structured, meaningful results for reports, screens, and downstream processing. Verify that query output matches the expected business logic and handles common edge cases.
>
> **Outcomes**:
> - Implemented queries with ordering and grouping logic in the codebase;
> - Updated data access layer to return aggregated and sorted results;
> - Tests covering grouped and ordered query results;

- **Status:** Done
- **Verdict:** Partially covered. Ordering is covered. Grouping and aggregation are **not** covered at the database level.
- **Evidence:**
  1. **Sort order chosen at request time, replacing a hard-coded one.** [GetToDoItemsQueryHandler.cs:29-39](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Todos/Handlers/GetToDoItemsQueryHandler.cs#L29-L39). Commit 220c2e0.
     - Before: `query.OrderByDescending(t => t.UpdatedAt)`, from 2003af9.
     - After: a tuple `switch` over `(request.SortBy, request.SortDirection)` that picks `OrderBy`/`OrderByDescending` on DueDate, Title or Status, and falls back to UpdatedAt.
     - This runs on the database query (`IQueryable`, so it becomes SQL `ORDER BY`) and is applied before paging.
     - *Spot-check: blame confirmed by orchestrator earlier.*
  2. **Fixed sort orders in the other list queries.**
     - [GetTagsQueryHandler.cs:20](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Tags/Handlers/GetTagsQueryHandler.cs#L20): `.OrderBy(t => t.Name)` (7b45168).
     - [GetToDoGroupsQueryHandler.cs:20](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Groups/Handlers/GetToDoGroupsQueryHandler.cs#L20): `.OrderByDescending(e => e.UpdatedAt)` (daf7ca7).
  3. **Ordering tests.**
     - [GetToDoItemsQueryHandlerTests.cs:170-193](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Todos/Queries/GetToDoItemsQueryHandlerTests.cs#L170-L193): `SortByTitleAscending` with Zebra/Apple/Mango, checked with `BeInAscendingOrder()` (220c2e0).
     - [GetToDoGroupsQueryHandlerTests.cs:156](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Groups/Queries/GetToDoGroupsQueryHandlerTests.cs#L156): `BeInDescendingOrder()`.
     - [GetTagsQueryHandlerTests.cs:120](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Tags/Queries/GetTagsQueryHandlerTests.cs#L120): `ReturnTagsSortedByNameAscending`.
  4. **Validation of the sort parameters.** [GetToDoItemsQueryValidatorTests.cs:101-132](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Todos/Validators/GetToDoItemsQueryValidatorTests.cs#L101-L132): invalid `SortBy` and `SortDirection` values (220c2e0). Weak for this topic.
  5. **The only database aggregate is a count.** [PaginatedList.cs:30](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Common/Models/PaginatedList.cs#L30): `await source.CountAsync(...)` for the paging total. Weak.
- **Gaps:**
  - **No database-level `GroupBy` or per-group aggregate.** The only `GroupBy` is in-memory in [ValidationBehaviour.cs:32](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Common/Behaviours/ValidationBehaviour.cs#L32). There is no `Sum`, `Max` or `Average`, and nothing counts items per status, tag or group. *Confirmed by orchestrator with `git grep`.*
  - There is no `ThenBy` tie-breaker, so paging through results sorted by Title or Status can be unstable.
  - For to-do items, only Title ascending is tested. Descending order, DueDate (including null due dates), Status and the default sort are not.
  - The tests use in-memory MockQueryable, not real SQL.
- **Excluded:** The client-side sort in `todos.component.ts` (8bad369) is not a database query.
- **Suggestion:** Add a stats query that counts items per status and per tag within a group: `context.Set<ToDoItem>().GroupBy(t => t.Status).Select(g => new { g.Key, Count = g.Count() })`. Test it with empty data, several groups and the ordering. Add `.ThenBy(t => t.Id)` for stable paging, and add tests for the missing sort directions and fields.

### Implement and modify database structure; `key`, `middle`

> **Description**: Design and implement changes to the database structure based on evolving functional and non-functional requirements. Analyze data relationships and constraints to choose appropriate structures that support data integrity and performance. Modify existing schemas and related artifacts while preserving compatibility with current application behavior and stored data.
>
> **Outcomes**:
> - Updated schema definitions reflecting new requirements;
> - Implemented migration scripts adjusting existing structures;
> - Data validation results confirming structural consistency;

- **Status:** Done
- **Verdict:** Partially covered. Strong on changing existing structures and on the migrations that do it. Weak on "data validation results", because nothing records a migration or database check being run.
- **Evidence:**
  1. **Requirement change: a to-do item can exist without a group.** Commit 8bad369.
     - Entity: [ToDoItem.cs:15-16](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Domain/Entities/ToDoItem.cs#L15-L16) changed `Guid ToDoGroupId` to `Guid? ToDoGroupId` and made `ToDoGroup?` optional.
     - Configuration: `.IsRequired(false)` was added at [ToDoItemConfiguration.cs:37](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Configurations/ToDoItemConfiguration.cs#L37).
     - Migration [MakeToDoGroupIdNullable](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Migrations/20260517234308_MakeToDoGroupIdNullable.cs#L12-L33) drops the foreign key, runs `AlterColumn(nullable: true)`, then adds it back. `Down()` reverses it.
     - Stored data is safe: allowing nulls can't break existing rows, and the API change is backwards-compatible.
     - *Orchestrator correction: the worker gave the configuration lines as 127–131, which were offsets across all 5 configuration files. The real lines are 36–38, with blame on line 37 confirming 8bad369.*
  2. **Requirement change: deleting a group deletes its items.** Commit 8bad369.
     - [CascadeDeleteToDoItemsOnGroupDelete](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Migrations/20260518074958_CascadeDeleteToDoItemsOnGroupDelete.cs#L11-L24) drops the foreign key and adds it back with `ReferentialAction.Cascade`. It corrects the `SetNull` behaviour the previous migration produced once the column became optional.
     - The configuration is `.OnDelete(DeleteBehavior.Cascade)` at [ToDoItemConfiguration.cs:38](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Configurations/ToDoItemConfiguration.cs#L38).
     - Only the delete rule changes, so stored data is safe.
  3. **Earlier change: groups get an owner, and items get tags.** Commit 4c65e6b.
     - `AddColumn UserId` on `ToDoGroups`, plus a `ToDoItemTags` join table with a composite primary key and cascading foreign keys.
     - Mapped by `.UsingEntity("ToDoItemTags")` at [ToDoItemConfiguration.cs:40-42](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Configurations/ToDoItemConfiguration.cs#L40-L42).
     - Delete rules: `Restrict` from groups and tags to their user, so a user who still owns data can't be deleted; `Cascade` for refresh tokens.
  4. **Constraints and indexes chosen for integrity and performance.**
     - Unique `Users.Email` ([UserConfiguration.cs:24-25](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Configurations/UserConfiguration.cs#L24-L25)) and unique `RefreshTokens.Token`.
     - Indexes on the filter and sort columns ([ToDoItemConfiguration.cs:44-47](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Configurations/ToDoItemConfiguration.cs#L44-L47)).
     - `Status` is stored as `tinyint` ([line 32](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Configurations/ToDoItemConfiguration.cs#L32)).
     - Maximum lengths: Title 100, Description 500, Group name 50, Tag name 20, Colour 10, Email 100, Token 100.
  5. **Validators match the column lengths**, so over-long input is rejected before it reaches the database.
     - Title 100 and Description 500 in `AddToDoItemCommandValidator.cs:12,15` and in the Update validator.
     - Name 20 and Colour 10 in `AddTagCommandValidator.cs:12,16`.
     - Group name 50 in the Add and Update group validators.
     - Email 100 in `RegisterCommandValidator.cs:12`.
- **Gaps:**
  - **No data validation results.** Nothing records a migration run, a check against a real database, or an integration test.
  - There is no `Migrate()` at startup.
  - The migration that briefly set `SetNull` was replaced straight away by the Cascade one, and nothing explains why.
  - **Integrity gaps:**
    - **`ToDoItem` has no owner column**, so items without a group belong to no one. This is the root cause of the IDOR described under Security.
    - Nothing stops an item from referencing another user's group or tag.
    - Tag names and group names are not unique per user.
  - Two earlier migrations add `NOT NULL` columns with a `Guid.Empty` default and no backfill, so they would fail on a database that already has data.
- **Excluded:** The migration and Designer files are tool output.
- **Suggestion:**
  - Add a `UserId` foreign key to `ToDoItem`, with a migration that fills it in from `ToDoGroup.UserId` before setting `NOT NULL`. That makes a data-preserving schema change and also fixes the IDOR.
  - Add `HasIndex(t => new { t.UserId, t.Name }).IsUnique()` on Tag.
  - Add a Testcontainers or SQLite test that applies all migrations to a seeded database and checks the cascade and null behaviour. That would give real data validation results.

## Summary

| Topic | Verdict | Best artifact |
|---|---|---|
| Manage collections of data using language | Covered | [GetToDoItemsQueryHandler.cs:18](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Todos/Handlers/GetToDoItemsQueryHandler.cs#L18) (220c2e0, 7b45168) |
| Store, reuse, and operate on basic data types | Covered | [PaginatedList.cs:11](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Common/Models/PaginatedList.cs#L11) (2003af9) |
| Use and maintain language operators and comments | Partially covered | [GetToDoItemsQueryHandler.cs:23](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Todos/Handlers/GetToDoItemsQueryHandler.cs#L23) (220c2e0) |
| Use basic structures for storing and reusing information | Covered | [todos.component.ts:66](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todos.component.ts#L66) (8bad369) |
| Apply and maintain control flow structures | Partially covered | [GetToDoItemsQueryHandler.cs:20](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Todos/Handlers/GetToDoItemsQueryHandler.cs#L20) + tests (220c2e0) |
| Handle exceptions using language capabilities | Partially covered | [GlobalExceptionHandler.cs:9](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Middleware/GlobalExceptionHandler.cs#L9) (2003af9) |
| Handle user interaction with events handlers | Covered | [todo-form.component.ts:68](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todo-form/todo-form.component.ts#L68) + spec (8bad369) |
| Reuse and encapsulate related data and behavior | Partially covered | [utils.ts:1](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/shared/utils.ts#L1) + utils.spec.ts (699b806, 8bad369) |
| Use built-in iterators to traverse through different types of collections | Partially covered | [ValidationBehaviour.cs:22](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Common/Behaviours/ValidationBehaviour.cs#L22) (2003af9) |
| Create and use custom exceptions | Partially covered (weak) | [ValidationException.cs:1](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Exceptions/ValidationException.cs#L1) (2003af9) |
| Generate documentation through tools or libraries | Partially covered (weak) | [Program.cs:80](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Program.cs#L80) Swagger config (2003af9, 4c65e6b) |
| Simplify database management using libraries | Partially covered | [IApplicationDbContext.cs:6](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Common/Interfaces/IApplicationDbContext.cs#L6) + DI (2003af9) |
| Validate data with tools and libraries | Covered | [ValidationBehaviour.cs:11](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Common/Behaviours/ValidationBehaviour.cs#L11) + 16 validators + 15 test files (2003af9, 4c65e6b, 6938151) |
| Manage project dependencies with package managers | Partially covered | [ToDoList.Api.csproj:10](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/ToDoList.Api.csproj#L10) aligned 10.0.7 packages (2003af9, 4c65e6b) + lucide/lock update (699b806) |
| Containerize application for simplified distribution | Partially covered | [docker-compose.yml:3](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/docker-compose.yml#L3) SQL Server container (099c835) + env config ([Program.cs:15](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Program.cs#L15)) |
| Manage applications with framework command line interfaces | Partially covered | 5 `dotnet ef` migrations (2003af9…8bad369) + `ng new` scaffold (daf7ca7) modified in 8bad369 |
| Apply security practices and approaches to protect the application with framework | Covered (IDOR gaps on to-dos and groups-by-id) | [Program.cs:60](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Program.cs#L60) JWT config (4c65e6b) + group scoping fix (de50886) |
| Use framework capabilities to implement basic navigation | Partially covered | [app.routes.ts:5](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/app.routes.ts#L5) + [auth.guard.ts:5](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/auth.guard.ts#L5) (699b806) |
| Extend basic server capabilities with middleware | Partially covered | [Program.cs:109](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Program.cs#L109) pipeline order + [GlobalExceptionHandler.cs:7](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Middleware/GlobalExceptionHandler.cs#L7) (2003af9, 4c65e6b) |
| Handle exceptions using framework capabilities | Partially covered | [BaseController.cs:15](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Controllers/BaseController.cs#L15) `ErrorResult` + 7b45168 refactor across controllers |
| Add styling to template document | Covered | [styles.scss:1](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/styles.scss#L1) design tokens + 12 component SCSS files (8bad369, 699b806) |
| Handle overflowing content on a page | Partially covered | [todo-item.component.scss:47](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/todos/todo-item/todo-item.component.scss#L47) + [sidebar.component.scss:183](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/core/sidebar/sidebar.component.scss#L183) (8bad369) |
| Use basic box model and handle margin collapsing | Partially covered | [styles.scss:33](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/styles.scss#L33) reset + [layout.component.scss:1](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/core/layout/layout.component.scss#L1) grid (699b806, 8bad369) |
| Apply community-recommended practices and methodologies for automating testing | Partially covered | Consistent naming/AAA/folder mirroring (6938151) + test refactor in 220c2e0 |
| Structure tests using framework capabilities | Partially covered | [GetToDoGroupsQueryHandlerTests.cs:16](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Groups/Queries/GetToDoGroupsQueryHandlerTests.cs#L16) setup + helpers (6938151); helpers duplicated |
| Use assertions to validate test outcomes | Covered | [RefreshTokenCommandHandlerTests.cs:48](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Auth/Commands/RefreshTokenCommandHandlerTests.cs#L48) error + `Times.Never` (6938151); BE 148/1, FE 154/1 |
| Use dummy data for testing | Partially covered | [GetToDoGroupsQueryHandlerTests.cs:27](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Groups/Queries/GetToDoGroupsQueryHandlerTests.cs#L27) builders + scoping scenario (6938151) |
| Use unit test techniques | Partially covered | [RefreshTokenCommandHandlerTests.cs:42](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Auth/Commands/RefreshTokenCommandHandlerTests.cs#L42) 7 scenarios (6938151) |
| Create components and modules using basic design techniques | Covered | Tags slice end to end: [TagsController.cs:11](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Controllers/TagsController.cs#L11) (7b45168, 4c65e6b, 699b806) |
| Create reusable structures by applying design strategies and methodologies | Partially covered | group-form/tag-form/confirm-modal reused in 2 features each (699b806, 8bad369) + `ErrorResult` refactor (7b45168) |
| Implement solutions based on different requirements types | Covered | Auth feature (4c65e6b): functional + security/rate-limit + validation + tests (6938151) |
| Select data from a database using query language | Covered | [GetToDoItemsQueryHandler.cs:18](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Todos/Handlers/GetToDoItemsQueryHandler.cs#L18) filters + DTO projection (220c2e0) |
| Create and modify database objects | Partially covered | [ToDoItemConfiguration.cs:44](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Configurations/ToDoItemConfiguration.cs#L44) indexes + 5 migrations (2003af9…8bad369) |
| Generate Dummy Data for Testing Environments | Not found | — (unit-test builders only, weak) |
| Order and group data from a database using query language | Partially covered (no grouping) | [GetToDoItemsQueryHandler.cs:29](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Todos/Handlers/GetToDoItemsQueryHandler.cs#L29) dynamic sort (220c2e0) |
| Implement and modify database structure | Partially covered | Nullable `ToDoGroupId` + cascade migrations, [ToDoItemConfiguration.cs:37](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Configurations/ToDoItemConfiguration.cs#L37) (8bad369) |
