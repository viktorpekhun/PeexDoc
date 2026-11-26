# Performance Review Evidence

Identity: `viktorpekhun <129255792+viktorpekhun@users.noreply.github.com>` · Repo: Smart-Event-Booking

## Software - Coding and Programming

### Manage collections of data using language; `key`, `trainee`
> **Description**: Manage collection of data in the code by creating, updating, and accessing them based on task requirements. Use appropriate collection types to store and process data correctly for the assigned functionality.
>
> **Outcomes**:
> - Implement a data collection handling in a signed module;
> - updated logic to add, modify, and retrieve collection items correctly;

- **Status:** Done
- **Verdict:** Partially covered
- **Evidence:**
  1. **Category collection create/update with get-or-create.** [EventService.cs:108-114](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Application/Services/EventService.cs#L108), [EventService.cs:147-155](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Application/Services/EventService.cs#L147), [EventService.cs:189](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Application/Services/EventService.cs#L189). Commit `62dcecd`, PR #48 (bug/47). *Verified by orchestrator: `git blame -w` shows lines 107–114 are mine.*
     `foreach (var input in request.Categories) { var category = await ResolveOrCreateCategoryAsync(input, ct); ... newEvent.AddCategory(...) }` and on update `existingEvent.ClearCategories(); foreach (...) AddCategory(...)`. It adds items on create, replaces them on update and looks up existing items by id or name.
  2. **Duplicate-aware add on the domain collection.** [Event.cs:135-139](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Domain/Entities/Event.cs#L135). Commit `62dcecd`. *Verified by orchestrator: blame shows lines 135–139 are mine.*
     `var isDuplicate = category.CategoryId != 0 ? _eventCategories.Any(ec => ec.CategoryId == ...) : _eventCategories.Any(ec => ReferenceEquals(ec.Category, category.Category));` The add logic is correct for categories that are not saved yet.
  3. **Collection DTOs and per-item validation.** [CreateEventDtoValidator.cs:18-27](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Application/Validators/CreateEventDtoValidator.cs#L18), plus `CategoryInputDto.cs`, `CreateEventDto.cs` and `UpdateEventDto.cs` (`List<CategoryInputDto> Categories = new()`). Commit `62dcecd`. *Verified by orchestrator: blame shows lines 17–27 are mine.* This is `RuleForEach(x => x.Categories).ChildRules(...)`.
  4. **Repository retrieval and add.** `CategoryRepository.GetByIdAsync/GetByNameAsync/AddAsync` and `EventRepository` `.Include(e => e.EventCategories).ThenInclude(ec => ec.Category)`. Commit `62dcecd`. Checked from the diff only.
  5. *(weak)* **Frontend rendering of the categories collection.** [category-color.util.ts](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/client/src/app/shared/utils/category-color.util.ts#L1). It is used with `*ngFor` over `event.categories`. Commit `62dcecd`.
- **Gaps:** All the evidence is from one commit (`62dcecd`, PR #48). There are no unit tests for the collection logic. There is no Dictionary, set or LINQ grouping work; only `List<T>`, `foreach`, `Any` and EF `Include`. Item 4 is checked from the diff only. Item 5 is presentation only. The PR #48 description is short and has no review discussion.
- **Excluded:** The base `EventService` Create/Update flow is by Sasha Shyshkanova (`65fc974`, `398c241`, `c78786d`). `Event.ClearCategories()` and the original `_eventCategories` field are by fhyhtyh (`881e39f`). The rest of `CreateEventDtoValidator` is by fhyhtyh (`440dd69`).
- **Suggestion:** Add unit tests in `tests/SmartEventBooking.Infrastructure.UnitTests` for `ResolveOrCreateCategoryAsync` and the duplicate check in `Event.AddCategory`. You could also add a category filter or grouping query, such as events grouped by category.

### Store, reuse, and operate on basic data types; `key`, `trainee`
> **Description**: Store values using basic data types and apply simple operations to them based on task requirements. Use appropriate types for numbers, text, and logical values to ensure the program produces correct and predictable results.
>
> **Outcomes**:
> - Variables and constants implemented using appropriate basic data types;
> - Functions or code blocks performing correct operations on stored values;

- **Status:** Done
- **Verdict:** Partially covered
- **Evidence:**
  1. **Category hash-to-colour utility.** [category-color.util.ts:1-15](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/client/src/app/shared/utils/category-color.util.ts#L1). Commit `62dcecd`, PR #48. *Verified by orchestrator: blame shows all 15 lines are mine.*
     `let hash = 0; for (...) { hash = name.charCodeAt(i) + ((hash << 5) - hash); } return Math.abs(hash) % 360;` and `` return `hsl(${hue(name)}, 55%, 88%)`; `` It keeps a number variable, does integer arithmetic and bit operations, and returns typed string values.
  2. **Resolve-or-create on nullable int and string values.** [EventService.cs:189](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Application/Services/EventService.cs#L189) and [CategoryInputDto.cs:3](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Application/DTOs/Categories/CategoryInputDto.cs#L3) (`int? Id; string? Name;`). Commit `62dcecd`, PR #48. The block branches on `input.Id.HasValue` and `input.Name!`.
  3. **Boolean logic in validation rules.** [CreateEventDtoValidator.cs:21-25](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Application/Validators/CreateEventDtoValidator.cs#L21). Commit `62dcecd`. *Verified by orchestrator: blame.* `.Must(c => c.Id.HasValue || !string.IsNullOrWhiteSpace(c.Name))` and `.Must(c => !(c.Id.HasValue && ...))`.
  4. *(weak)* **String constants and bool DTO members.** Commit `a94cadb` (auth infrastructure). It adds `public const string SectionName = "AdminSettings";`, the role constants `User`/`Admin`, and `bool Succeeded` and `bool RememberMe`. Checked from the diff only, not blamed.
- **Gaps:** There is no dedicated work on basic types, only incidental use inside features. There is no numeric work on prices, seats, dates or decimals. No tests assert computed values. Item 4 is weak.
- **Excluded:** The Event, Venue and Booking domain entities (with `Price` and `AvailableSeats`) were not attributed to me and authorship was not traced.
- **Suggestion:** Add a small, tested pure helper, such as a `PriceCalculator` or `SeatAvailability` class. It should use `decimal` for money, `int` for seats, `bool` for availability flags and named constants, with xUnit tests that assert the exact results.

### Use and maintain language operators and comments; `key`, `trainee`
> **Description**: Write and update code using appropriate language operators to implement required logic for assigned tasks. Add and maintain clear comments that explain the purpose of non-obvious code sections so others can understand and modify them safely.
>
> **Outcomes**:
> - Working code using appropriate language operators;
> - Updated module with clear inline comments;

- **Status:** Done
- **Verdict:** Partially covered. Operators are supported; comments are weak.
- **Evidence:**
  1. **Null, `HasValue` and `!` operators in category resolve-or-create.** [EventService.cs:189](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Application/Services/EventService.cs#L189), called at lines 110 and 151. Commit `62dcecd`, PR #48. *Verified by orchestrator: blame.* `if (input.Id.HasValue) return ...; var existing = ...GetByNameAsync(input.Name!, ct); if (existing != null) return existing;`
  2. **Logical operators in validation.** [CreateEventDtoValidator.cs:21-25](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Application/Validators/CreateEventDtoValidator.cs#L21). Commit `62dcecd`. *Verified by orchestrator: blame.* `c.Id.HasValue || !string.IsNullOrWhiteSpace(c.Name)` and `!(c.Id.HasValue && ...)` express an either/or constraint.
  3. **Bitwise, arithmetic and modulo operators.** [category-color.util.ts:4-6](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/client/src/app/shared/utils/category-color.util.ts#L4). Commit `62dcecd`. *Verified by orchestrator: blame.* `hash = name.charCodeAt(i) + ((hash << 5) - hash); return Math.abs(hash) % 360;`
  4. *(weak)* **Intent comment.** [Program.cs:28](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Web/Program.cs#L28). Commit `a94cadb`, PR #21. *Verified by orchestrator: blame shows it is still mine.* `// ------- Left here on purpose, waiting for AuthController implementation`
  5. *(weak)* **Extension-point comment.** [DependencyInjection.cs:14](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Application/DependencyInjection.cs#L14). Commit `a94cadb`. `// Register business Services later here`
  - Related "maintain" evidence: in PR #42 (CI/CD), I addressed reviewer eevatsen's comments in `d074297` and `18fb0d1`. Those commits added health smoke tests with `curl --retry ... --fail .../health/db` and GHA caching. In those commits "comments" means review comments, not code comments.
- **Gaps:** I added no explanatory comments on non-obvious logic: the `hue()` hash, the either/or validator rules and the `ResolveOrCreateCategoryAsync` branches have none. A full scan of all 22 of my non-merge commits found only the two short comments above. There was also one TODO in `release-to-prod.yml` that was later removed, plus commented-out code and EF auto-generated boilerplate, which do not count.
- **Excluded:** EF migration boilerplate (`// <auto-generated />`, `/// <inheritdoc />`) is tooling output.
- **Suggestion:** Add short comments to the code I own. Explain the 31-multiplier hash and the `% 360` hue mapping, the Id-or-Name validator rules, and the three branches of `ResolveOrCreateCategoryAsync`. In the CI workflows, add `#` comments explaining the smoke-test retries and the `needs: run-tests` gate.

### Use basic structures for storing and reusing information; `key`, `trainee`
> **Description**: Use basic language structures such as variables and simple collections to store information required for the assigned task. Reuse the stored data within the program logic to avoid duplication and keep the solution clear and consistent.
>
> **Outcomes**:
> - Source code storing data in variables and collections;
> - Program logic reusing stored values across functions;

- **Status:** Done
- **Verdict:** Partially covered
- **Evidence:**
  1. **Shared hash helper reused by two exported functions and two components.** [category-color.util.ts:1-15](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/client/src/app/shared/utils/category-color.util.ts#L1). Commit `62dcecd`, PR #48. *Verified by orchestrator: blame shows all lines are mine.* `hue(name)` is reused by `getCategoryBg` and `getCategoryTextColor`. Both are reused in `events-list` and `event-details` (`[style.background-color]="getCategoryBg(cat)"`).
  2. **One private helper reused by the create and update flows.** [EventService.cs:189](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Application/Services/EventService.cs#L189), called at lines 110 and 151. Commit `62dcecd`, PR #48. *Blame on lines 107–114 confirmed by orchestrator.* It stores a lookup result (`existing`) and reuses the `_categoryRepository` field.
  3. **Role seeding with an array and reused local variables.** [IdentitySeeder.cs:36](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/IdentitySeeder.cs#L36). Commit `a94cadb` (branch feature/3-set-up-authentication-infrastructure). *Verified by orchestrator: blame shows lines 34–45 are mine.*
     `string[] roles = { RoleConstants.Admin, RoleConstants.User }; foreach (var role in roles) {...}`. `adminEmail` and `adminId` are reused across the lookup, creation and error messages.
- **Gaps:** The evidence is small-scale (weak). There is one array, local variables and one helper, but no substantial collection use such as a Dictionary or LINQ grouping. The PR discussion was not checked. The test projects and CI commits were not inspected.
- **Excluded:** None identified. The Event/EventCategory domain code that `62dcecd` touches is mostly by fhyhtyh and Sasha Shyshkanova.
- **Suggestion:** Check `AuthServiceTests.cs` and `MockHelpers.cs` (from `a94cadb`) for shared fixtures reused across tests. Or add a small cache, such as a `Dictionary<string, Category>` in a frontend service, reused by the events list and details components.

### Apply and maintain control flow structures; `key`, `junior`
> **Description**: Apply control flow structures such as conditionals, loops, and branching logic to implement required behavior in assigned tasks. Maintain and update existing control flow to keep the code clear, correct, and aligned with changing requirements.
>
> **Outcomes**:
> - Implemented conditional and looping logic in assigned components;
> - Refactored existing control flow to remove redundant or unreachable branches;
> - Unit tests covering alternative execution paths passing successfully;

- **Status:** Done
- **Verdict:** Partially covered
- **Evidence:**
  1. **IdentitySeeder loops, guard clauses, branching and a compensating rollback.** [IdentitySeeder.cs:38-112](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/IdentitySeeder.cs#L38). Commit `a94cadb` (original) and `237cb2a` (review fix), PR #21 (feature/3 auth infrastructure; I am the PR author). *Verified by orchestrator: blame shows lines 34–45 are from `a94cadb` and the try/catch at 94–112 is from `237cb2a`, all mine.*
     `foreach (var role in roles) { if (!await _roleManager.RoleExistsAsync(role)) {...} }`, `if (string.IsNullOrWhiteSpace(adminEmail) || ...) return;`, and `if (!addToRoleResult.Succeeded) { await _userManager.DeleteAsync(appAdmin); throw ...}`. The seeding is idempotent, and the review fix shows control flow updated to new requirements.
  2. **EventService category loop with early exits.** [EventService.cs:108-115](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Application/Services/EventService.cs#L108), [:149-155](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Application/Services/EventService.cs#L149), [:190-200](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Application/Services/EventService.cs#L190). Commit `62dcecd`, PR #48. *Verified by orchestrator: blame.* `foreach (...) { ...; if (category == null) return null; ... }`. The same diff flattened the braced guards `if (!venueExists) return null;` (a minor tidy-up).
  3. **AuthService register branches.** [AuthService.cs:57](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Identity/AuthService.cs#L57), [:71](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Identity/AuthService.cs#L71). Commit `a94cadb`, PR #21. `if (!result.Succeeded)` and `if (!addToRoleResult.Succeeded)` with deletion of the identity user.
  4. **Tests of alternative paths.** [IdentitySeederTests.cs:18/47/72](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.IntegrationTests/Persistence/IdentitySeederTests.cs#L18) (about 135 of 140 lines mine) cover the happy path, idempotency and missing admin settings. [AuthServiceTests.cs](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.UnitTests/Identity/AuthServiceTests.cs#L98) (`a94cadb`) has failure-path tests such as `RegisterAsync_ShouldReturnErrorsAndRollback_WhenRoleAssignmentFails`. Authorship is mixed: about 131 lines are mine and about 176 are by Mykhailo B.
  5. *(weak)* A `for` loop in [category-color.util.ts:3](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/client/src/app/shared/utils/category-color.util.ts#L3) and the CI trigger conditions in `release-to-prod.yml` (`d488a57`, `18fb0d1`, `6135ac9`).
- **Gaps:** There is no refactor commit of mine that removes redundant or unreachable branches; the guard flattening in `62dcecd` is cosmetic. Which test methods in AuthServiceTests are mine was not confirmed one by one. The tests were not run. The route-guard and cookie-removal commits are not mine.
- **Excluded:** The AuthService login lockout and not-allowed branches (`b117bd9`, `32d7c34`, `6ccb91b`) and line 110 (`925b640`) are by others. AuthServiceTests lines are partly by Mykhailo B (about 176) and Ivan Lutsenko (about 31). The route guards in PR #37/#46 are by fhyhtyh.
- **Suggestion:** Do a small real refactor: merge the duplicated create and update category loops in `EventService` into one helper, and add xUnit tests for each path (null venue, null category, existing by id, existing by name, new category).

### Handle exceptions using language capabilities; `key`, `junior`
> **Description**: Handle runtime errors by applying the language's built-in exception mechanisms within the assigned feature or component. Structure error handling so failures are detected, reported, and managed in a way that prevents crashes and keeps the functionality predictable.
>
> **Outcomes**:
> - Implemented structured exception handling in the updated component;
> - Added custom exception types for domain-specific errors;
> - Added tests covering expected and failure scenarios;

- **Status:** Done
- **Verdict:** Partially covered
- **Evidence:**
  1. **Structured try/catch with compensating cleanup and wrapped inner exception.** [IdentitySeeder.cs:94-112](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/IdentitySeeder.cs#L94). Commit `237cb2a` (PR #21 review fix) on top of `a94cadb`. *Verified by orchestrator: blame shows lines 94–112 are mine.*
     `try { _userRepository.Add(domainAdmin); await _unitOfWork.SaveChangesAsync(); } catch (Exception ex) { var deleteAdminResult = await _userManager.DeleteAsync(appAdmin); if (!deleteAdminResult.Succeeded) throw ...; throw new InvalidOperationException("... deleted to avoid a partially-seeded state.", ex); }`. Failures are detected, reported with context and managed so no partial state is left.
  2. **Fail-fast throws on Identity failures.** [IdentitySeeder.cs:36-93](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/IdentitySeeder.cs#L36). Commit `a94cadb`. `throw new InvalidOperationException($"Failed to create role '{role}': {string.Join(", ", ...Errors...)}")`
  3. **Failure-scenario unit tests.** [AuthServiceTests.cs:98-160](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.UnitTests/Identity/AuthServiceTests.cs#L98). Commit `a94cadb`, PR #21. These are `RegisterAsync_ShouldReturnErrorsAndRollback_WhenRoleAssignmentFails` and `..._WhenIdentityFails`, using `IdentityResult.Failed(...)` and `Verify(x => x.RollbackTransactionAsync(default), Times.Once)`.
  4. *(weak)* **AuthService.RegisterAsync catch-and-rethrow skeleton.** [AuthService.cs:95-101](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Identity/AuthService.cs#L95). Commit `237cb2a`. The `catch { ... throw; }` structure is mine; the logging is by Ivan Lutsenko and the rollback call by Mykhailo B.
  5. *(weak)* **IdentitySeeder integration tests** [IdentitySeederTests.cs:18-72](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.IntegrationTests/Persistence/IdentitySeederTests.cs#L18) (commit `c28b248`) cover the missing-settings path, but none of them exercises the throw paths.
- **Gaps:** I wrote no custom exception types: `git grep 'class \w+Exception'` finds none in the repo (confirmed by orchestrator). I wrote no `Assert.Throws`/`ThrowsAsync` tests. I wrote no global exception middleware or ProblemDetails handling, and no frontend `catchError`.
- **Excluded:** The domain validation throws in `Event.cs` and `Category.cs` are by fhyhtyh and Sasha Shyshkanova. `error.interceptor.ts` and `ErrorsControllerTests.cs` are 100% Ivan Lutsenko. The `UnitOfWork.cs` catch is by Ivan Lutsenko, Mykhailo B and fhyhtyh. The login catch in AuthService is by Mykhailo B (`b117bd9`).
- **Suggestion:** Add domain exceptions such as `AdminSeedingException` and `RegistrationFailedException`, and replace the `InvalidOperationException` throws in IdentitySeeder with them. Then add `Assert.ThrowsAsync<...>` tests for role-creation failure, role-assignment failure and save failure, asserting that the Identity user is deleted. Also review `gh pr view 21 --comments` for the discussion around `237cb2a`.

### Handle user interaction with events handlers; `junior`
> **Description**: Handle user interactions by implementing and updating event handlers that respond to actions such as clicks, input changes, or submissions. Ensure that events trigger the correct behavior, update the application state as required, and prevent unintended side effects within the assigned functionality.
>
> **Outcomes**:
> - Implemented event handlers connected to UI elements for assigned feature;
> - Updated component logic to reflect user-triggered state changes;
> - Added tests covering expected event-driven behavior;

- **Status:** Done
- **Verdict:** Not found
- **Evidence:** None matches the topic. The closest are weak.
  1. *(weak)* **Category badge bindings.** `[style.background-color]="getCategoryBg(cat)"` in `events-list` and `event-details`, plus [category-color.util.ts](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/client/src/app/shared/utils/category-color.util.ts#L1). Commit `62dcecd`, PR #48. These are presentational bindings with no handlers and no state updates.
  2. *(weak)* **`auth.service.ts` URL getter** (`2f57ded`) and **runtime `config.service.ts`** (`50b4429`). These are configuration, not user interaction.
- **Gaps:** None of my commits adds a `(click)`, `(submit)`, `(ngSubmit)`, `(input)` or `(change)` handler, a form handler, or a signal or navigation update on user action. *Verified by orchestrator: grepping my `src/client` diffs for these bindings returns nothing.* I wrote no `*.spec.ts`. Commit `b6ac9f7` (PR #49 "refactor-frontend-routes") only changes `environment*.ts` (+2/-4).
- **Excluded:** The login cookie auth (`13cbf04`) is by Mykhailo B. The registration page (`40d7528`) is by Ivan Lutsenko. The route guards (`6ccb91b`) are by fhyhtyh. The `events-list` and `event-details` components are mostly by fhyhtyh (only 4–7 lines are mine).
- **Suggestion:** Add a category filter to `events-list.component`: a chip `(click)` that updates a `selectedCategory` signal and filters the list. Cover it with `events-list.component.spec.ts`, which should dispatch click events and assert the state and DOM. Another option is spec tests for the login or register form submit.

### Reuse and encapsulate related data and behavior; `key`, `junior`
> **Description**: Group related data and behavior into cohesive units to reduce duplication and improve clarity within the assigned component. Refactor existing code to reuse common logic and expose clear interfaces that make the functionality easier to understand and extend.
>
> **Outcomes**:
> - Refactored component introducing encapsulated data structures;
> - Extracted shared logic into reusable modules;
> - Updated unit tests covering new encapsulated behavior;

- **Status:** Done
- **Verdict:** Partially covered
- **Evidence:**
  1. **Encapsulated options and constants, wired through DI and used by the seeder.** PR #21, commits `a94cadb` and `237cb2a`.
     - [AdminOptions.cs:4-9](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Shared/Configuration/AdminOptions.cs#L4): `public sealed class AdminOptions { public const string SectionName = "AdminSettings"; public string Email ...; public string Password ... }`. *Verified by orchestrator: all 10 lines are mine.*
     - [RoleConstants.cs:4-8](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Shared/Constants/RoleConstants.cs#L4).
     - [DependencyInjection.cs:24](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/DependencyInjection.cs#L24): `services.Configure<AdminOptions>(configuration.GetSection(AdminOptions.SectionName));` plus the registration of `IUnitOfWork`, `IUserRepository`, `IAuthService` and `IDatabaseSeeder`.
     - The seeder sits behind `IDatabaseSeeder` and consumes `IOptions<AdminOptions>`.
     - It groups related data into units, removes magic strings and exposes a clear interface.
  2. **Shared test helper module used by the unit tests.** [MockHelpers.cs:12-42](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.UnitTests/Helpers/MockHelpers.cs#L12), commits `a94cadb` and `237cb2a`. *Verified by orchestrator: all 43 lines are mine.* It provides generic `MockUserManager<TUser>()`, `MockRoleManager<TRole>()` and `MockSignInManager<TUser>(...)`, consumed by [AuthServiceTests.cs:26-27](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.UnitTests/Identity/AuthServiceTests.cs#L26). `237cb2a` also fixed the folder name `Heplers` to `Helpers`.
  3. **Extracted frontend utility reused by two components.** [category-color.util.ts:1-15](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/client/src/app/shared/utils/category-color.util.ts#L1), commit `62dcecd`, PR #48. *Verified by orchestrator: blame.* It is used in `events-list.component.ts` and `event-details.component.ts`.
  4. **Category input DTO and a shared resolve helper.** Commit `62dcecd`, PR #48. `CategoryInputDto { int? Id; string? Name }` replaces `string? Category` with `List<CategoryInputDto>`. One `ResolveOrCreateCategoryAsync` serves both Create and Update. `ICategoryRepository` gained `GetByIdAsync`, `GetByNameAsync` and `AddAsync`.
  5. *(weak)* **`ConfigService`** ([config.service.ts:5-23](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/client/src/app/core/services/config.service.ts#L5), `50b4429`, PR #42) gives runtime config a single point of access. **`9c6d5b9`** ("make repositories code consistent", PR #21) unified the repository interfaces (`Add/Update/Delete`, `_context.Events`) across code others wrote.
- **Gaps:** The evidence is mostly new feature code, not a before/after dedup refactor (refactor angle weak). There are no tests for `ResolveOrCreateCategoryAsync` or the colour utility. MockHelpers is reused only by AuthServiceTests. Most of the current `AuthService.cs` is now others' code.
- **Excluded:** About 130 of 196 current lines of `AuthService.cs` are by other authors (Mykhailo B, Ivan Lutsenko and others). About 60% of `DependencyInjection.cs` is from others. The base `EventService` CRUD is by Sasha Shyshkanova and fhyhtyh.
- **Suggestion:** Add unit tests for `ResolveOrCreateCategoryAsync` (existing id, existing name, new name) and a spec for `category-color.util.ts`. Or extract a shared Identity test fixture so IdentitySeederTests reuses MockHelpers, or a composite action for the steps duplicated across the CI workflows.

### Use built-in iterators to traverse through different types of collections; `key`, `junior`
> **Description**: Use built-in iterators to traverse different types of collections when implementing feature logic or data processing tasks. Apply iteration construct appropriately to access and transform elements, reducing manual index management and improving code clarity and correctness.
>
> **Outcomes**:
> - Implemented collection traversal using built-in iterators;
> - Refactored manual loops to iterator-based logic;
> - Tests validating correct iteration behavior;

- **Status:** Done
- **Verdict:** Partially covered
- **Evidence:**
  1. **`foreach` over the category DTO collection in create and update.** [EventService.cs:108](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Application/Services/EventService.cs#L108), [:149](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Application/Services/EventService.cs#L149). Commit `62dcecd`, PR #48. *Verified by orchestrator: blame.* `foreach (var input in request.Categories) { var category = await ResolveOrCreateCategoryAsync(input, ct); ... newEvent.AddCategory(new EventCategory(...)); }` It needs no index management and turns each DTO into a domain object.
  2. **LINQ `.Any` predicates for duplicate detection.** [Event.cs:136-137](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Domain/Entities/Event.cs#L136). Commit `62dcecd`. *Verified by orchestrator: blame.*
  3. **`foreach` over roles and `Select` projections over Identity errors.** [IdentitySeeder.cs:38](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/IdentitySeeder.cs#L38), [:46](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/IdentitySeeder.cs#L46), [:76](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/IdentitySeeder.cs#L76). Commits `a94cadb` and `237cb2a`, PR #21. `string.Join(", ", result.Errors.Select(e => e.Description))`. The worker cited the file's pre-move path; corrected to the current path here. The same projection appears in AuthService (`a94cadb`).
  4. *(weak)* **Tests asserting on collections.** `result.Errors.Should().ContainSingle()...` in AuthServiceTests and `dbContext.Roles.Select(x => x.Name).ToListAsync()` plus `roleNames.Should()...` in IdentitySeederTests (`a94cadb`). These assertions are incidental, not iteration-focused.
  5. *(weak)* **Template iteration.** `*ngFor="let cat of event.categories"` at [events-list.component.html:42](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/client/src/app/features/events/events-list.component.html#L42). Commit `62dcecd`. *Verified by orchestrator: blame.*
- **Gaps:** There is no refactor of manual loops to iterators; everything is new code. The only index loop I wrote, the string hash in `category-color.util.ts`, legitimately needs `charCodeAt(i)`. No tests target iteration behavior, and none cover the EventService category loop. There is no TypeScript `.map`, `.filter` or `.some` in my code.
- **Excluded:** `events.Select(MapToEventDto).ToList()` and `ev.EventCategories?.Select(...)` in EventService are by fhyhtyh (`440dd69`). `*ngFor="let cat of categories"` at events-list.html:9 is by fhyhtyh (`881e39f`). `venues.Select(...)` is by Sasha Shyshkanova (`65fc974`).
- **Suggestion:** Refactor the two `foreach` loops in `EventService` into a shared `ResolveCategoriesAsync` that returns `List<Category>`. Add xUnit tests with several categories (a mix of ids and names, a missing id, duplicates) that assert the resulting `EventCategories`.

### Create and use custom exceptions; `middle`
> **Description**: Design and implement custom exception types that represent specific error scenarios within the application domain. Replace generic error handling with these exceptions to make failure cases explicit and easier to understand. Structure exception usage consistently across modules to improve readability, traceability, and support for troubleshooting.
>
> **Outcomes**:
> - Implement custom exception classes integrated into modules;
> - Refactor existing error handling to use custom exceptions;
> - Unit tests covering custom exception scenarios;

- **Status:** Done
- **Verdict:** Not found
- **Evidence:** I found no custom exception classes. The closest is weak:
  1. *(weak)* **Descriptive built-in exceptions with the inner exception preserved.** [IdentitySeeder.cs:99-110](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/IdentitySeeder.cs#L99) and lines 45, 75 and 83. Commits `a94cadb` and `237cb2a`, PR #21. `throw new InvalidOperationException($"Failed to persist domain admin user for '{adminEmail}'. The created Identity user was deleted to avoid a partially-seeded state.", ex);`. The failure cases are explicit and traceable, but the type is generic.
- **Gaps:** No custom exception class has ever existed in this repo, by me or anyone else. *Verified by orchestrator: `git log --all -G'class \w+Exception\b'` returns nothing.* I made no refactor from generic to custom exceptions and wrote no tests of exception scenarios. I wrote no `IExceptionHandler`, ProblemDetails mapping or Result/Error types.
- **Excluded:** The generic `ArgumentException` and `InvalidOperationException` throws in `Event.cs` and `Category.cs` are by fhyhtyh and Sasha Shyshkanova (`442dbed`, `c78786d`, `985802c`, `a10176d`).
- **Suggestion:** Add an `Exceptions/` folder with `NotFoundException`, `ConflictException` and `IdentitySeedingException`. Replace the seeder's `InvalidOperationException` throws, and the domain throws, with them. Add an `IExceptionHandler` that maps them to `ProblemDetails`. Add `Assert.ThrowsAsync<...>` unit tests for each scenario and for each mapping. This one task would also close the custom-exception gap in "Handle exceptions using language capabilities".

## Software - Libraries Integration

### Generate documentation through tools or libraries; `key`, `middle`
> **Description**: Generate and maintain documentation using available tools or libraries to reflect the current structure and usage of the codebase. Decide how to structure the documentation content so it clearly explains public interfaces, the configuration options, and expected behaviors. Keep documentation aligned with code changes to support onboarding, integration, and long-term maintainability.
>
> **Outcomes**:
> - Configured automated documentation generation within the codebase;
> - Added structured documentation comments to public modules and interfaces;
> - Updated documentation outputs reflecting recent code changes;

- **Status:** Done
- **Verdict:** Partially covered
- **Evidence:**
  1. **Automated OpenAPI generation with Swashbuckle.** [Program.cs:17](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Web/Program.cs#L17) `builder.Services.AddSwaggerGen();` and `AddEndpointsApiExplorer()`, plus the package `Swashbuckle.AspNetCore` 10.1.7 in `SmartEventBooking.Web.csproj` and `"launchUrl": "swagger"`. Commit `c0373ba` ("add swagger for api ... and update readme"), branch feature/27, PR #42. *Verified by orchestrator: blame.*
  2. **Swagger UI pipeline, later reworked.** [Program.cs:74-76](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Web/Program.cs#L74-L76) `app.UseSwagger(); app.UseSwaggerUI(); app.MapGet("/", () => Results.Redirect("/swagger")).ExcludeFromDescription();`. Added in `c0373ba` and reworked in `b6ac9f7` (PR #49). *Verified by orchestrator: blame.* This keeps the generated docs reachable.
  3. **README updated together with the code.** Commit `c0373ba` has about 98 current README lines mine. They cover:
     - Docker Compose setup, the service/URL table and the "Migrations run automatically on API startup" note;
     - the env vars (`Database__*`, `AdminSettings__*`);
     - the Swagger UI URL;
     - the client `config.json`;
     - Node version setup (nvm/fnm).
     This documents configuration and onboarding and was updated alongside the change. It is written by hand.
  4. *(weak)* **Config documentation with the code.** Commit `a94cadb` (PR #21) adds `AdminSettings__Email` and `AdminSettings__Password` to `.env.example`, plus a README paragraph on admin seeding credentials.
- **Gaps:** There are no XML `///` doc comments on public types or controllers; the only ones are EF-generated `<inheritdoc />`. No `.csproj` sets `GenerateDocumentationFile`. `AddSwaggerGen()` has no options (no `IncludeXmlComments`, `SwaggerDoc` info or security scheme). The frontend has no TSDoc or Compodoc. No docs artifact is built in CI. The README is manual documentation, not generated (weak for "generation").
- **Excluded:** Other README lines are by Halyna Melnyk (about 32), Mykhailo B (about 40) and fhyhtyh (3). `PROJECT_SCOPE.md` is not mine.
- **Suggestion:** Set `<GenerateDocumentationFile>true</GenerateDocumentationFile>` in the Web `.csproj` and add `///` summaries to the controllers and public service interfaces. Then use `AddSwaggerGen(o => { o.SwaggerDoc(...); o.IncludeXmlComments(...); o.AddSecurityDefinition(...); })`. Optionally add Compodoc to the Angular client, with an `npm run docs` step in `pr-validation.yml`.

### Simplify database management using libraries; `key`, `middle`
> **Description**: Design and employ library-based abstractions to simplify how the application draws its databases. Analyze existing data access patterns, choose appropriate library capabilities, and structure usage to reduce repetitive code and configuration. Own the approach for organizing database interactions so that data operations are clear, more consistent, and easier to evolve.
>
> **Outcomes**:
> - Integrated data access library into application code;
> - Refactored data access modules to use standardized abstractions;
> - Design note describing chosen database interaction approach;

- **Status:** Done
- **Verdict:** Partially covered
- **Evidence:**
  1. **Startup migration and seeding behind a library abstraction.** PR #21, commits `a94cadb` and `237cb2a`.
     - [IDatabaseSeeder.cs:7](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Application/Abstractions/Data/IDatabaseSeeder.cs#L7) (all 11 lines mine) and [IdentitySeeder.cs:12](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/IdentitySeeder.cs#L12) (115 of 120 lines mine; 5 by Ivan Lutsenko).
     - `InitialiseDatabaseAsync` in [DependencyInjection.cs:58-74](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/DependencyInjection.cs#L58): `await dbContext.Database.MigrateAsync(); var seeder = ...GetRequiredService<IDatabaseSeeder>(); await seeder.SeedAsync();`.
     - The one-line call [Program.cs:53](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Web/Program.cs#L53) `await app.InitialiseDatabaseAsync();`.
     - *Verified by orchestrator: blame on IDatabaseSeeder and Program.cs:53, and `git log -S` shows `237cb2a` introduced `InitialiseDatabaseAsync`.*
  2. **EF Core and Identity configuration.** PR #21, commit `a94cadb`.
     - [ApplicationDbContext.cs:10](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/ApplicationDbContext.cs#L10) changed the context to `IdentityDbContext<ApplicationUser, IdentityRole<Guid>, Guid>`. [:22](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/ApplicationDbContext.cs#L22) adds `builder.ApplyConfigurationsFromAssembly(...)`, so new entity configurations are picked up without extra wiring.
     - [UserConfiguration.cs:8-28](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/Configurations/UserConfiguration.cs#L8) is an `IEntityTypeConfiguration<User>` with a 1:1 FK to `ApplicationUser` and cascade delete. *Verified by orchestrator: all 30 lines are mine.*
     - The commit also moved the Identity keys from `string` to `Guid`.
  3. **Repository and Unit of Work standardisation.** Commit `9c6d5b9` ("make repositories code consistent"), PR #21.
     - `IEventRepository` changed from `AddAsync/UpdateAsync/DeleteAsync` to `Add/Update/Delete`, which only stage changes; the Unit of Work commits them. Typed DbSets (`_context.Events`) replace `Set<Event>()`.
     - [UserRepository.cs:6-33](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/Repositories/UserRepository.cs#L6) is all mine (*verified by orchestrator: blame*). I also created the first `IUnitOfWork` (`a94cadb`).
     - The diff is small (+19/-21).
  4. **Integration tests on the data layer.** [IdentitySeederTests.cs](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.IntegrationTests/Persistence/IdentitySeederTests.cs). 135 of 140 lines are mine (`a94cadb`, `237cb2a`, `c28b248`). They exercise the seeder with the real Identity managers, the repository and the Unit of Work.
  5. *(weak)* **Design rationale in the PR #21 description** (`gh pr view 21`). It covers:
     - the "Database Seeding Mechanism";
     - "Identity Framework Migration to Guid" (indexing and architectural consistency);
     - a clean initial migration and the required database reset;
     - the Options pattern for admin settings.
     PR #42 later moved SQL Server into Docker Compose and documented "Migrations run automatically on API startup".
- **Gaps:** I introduced no new data-access library. EF Core, Identity and SQL Server were in the scaffold by Mykhailo B (`d095c9a`); my work configures and abstracts them. The repository refactor is small (weak). There is no standalone design note, only the PR description (weak). *Correction from the orchestrator (found during the CLI topic):* I removed my early migrations (`InitialIdentitySchema`, `MakeUserLastNameNullable`) myself in `9b2e6b1` ("remove old migrations to prepare for clean Identity setup"). I then generated the current `20260415170207_InitialCreate` migration, its Designer file and the model snapshot in `dcd37e5` ("resolve merge conflicts and add new clear migrations"). fhyhtyh's `162e493` only moved them to `src/api/`, with 0 lines changed. Current blame on `InitialCreate.cs` gives 106 lines to me and 216 to Mykhailo B, because the regenerated content matches his earlier scaffold migration. The docker-compose and appsettings connection strings were not verified.
- **Excluded:** `UnitOfWork.cs` (transactions and retry) is by Ivan Lutsenko (74 lines), fhyhtyh (16) and Mykhailo B (10); 1 line is mine. `IUnitOfWork` is now mostly Ivan Lutsenko and Mykhailo B. `DatabaseConnectionFactory.cs` is Mykhailo B. The Event, Category and EventCategory configurations are fhyhtyh's. `VenueRepository.cs` is Sasha Shyshkanova's. `EventRepository.cs` is mostly fhyhtyh. `AddEventCategories` is fhyhtyh's (`881e39f`). `InitialCreate` was generated by me (`dcd37e5`, see Gaps).
- **Suggestion:** Write a short "Data access design" section in the README or a `docs/data-access.md`. It should cover EF Core with Identity on Guid keys, the repository and Unit of Work split, `ApplyConfigurationsFromAssembly`, and startup migration and seeding through `IDatabaseSeeder`. That fills the design-note gap. Optionally add a generic `Repository<T>` base to remove the duplicated Add/Update/Delete code across repositories.

### Validate data with tools and libraries; `middle`
> **Description**: Design and implement data validation logic using appropriate tools and libraries to enforce input constraints and business rules. Analyze validation requirements, choose suitable approaches, and integrate them into the application flow to prevent incorrect or inconsistent data from propagating. Evaluate validation coverage and edge cases to ensure data integrity across defined boundaries.
>
> **Outcomes**:
> - Implemented validation rules integrated into application modules;
> - Refactored data models to enforce structured constraints;
> - Automated tests covering validation scenarios and edge cases;

- **Status:** Done
- **Verdict:** Partially covered (weak to moderate)
- **Evidence:**
  1. **Cross-field FluentValidation business rule for category input.** [CreateEventDtoValidator.cs:18-27](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Application/Validators/CreateEventDtoValidator.cs#L18-L27). Commit `62dcecd`, PR #48. *Verified by orchestrator: blame shows lines 17–27 are mine; the rest of the file is by fhyhtyh.*
     `RuleForEach(x => x.Categories).ChildRules(category => { category.RuleFor(c => c).Must(c => c.Id.HasValue || !string.IsNullOrWhiteSpace(c.Name)).WithMessage("...either an existing Id or a new Name."); category.RuleFor(c => c).Must(c => !(c.Id.HasValue && ...)).WithMessage("...not both."); });`
     It enforces "exactly one of Id or Name" for each item before data reaches the service.
  2. **Data model refactored to structured input.** [CategoryInputDto.cs](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Application/DTOs/Categories/CategoryInputDto.cs) (`int? Id; string? Name;`), and [CreateEventDto.cs:15](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Application/DTOs/CreateEvent/CreateEventDto.cs#L15) / [UpdateEventDto.cs:30](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Application/DTOs/CreateEvent/UpdateEventDto.cs#L30), where `string? Category` became `List<CategoryInputDto> Categories`. Commit `62dcecd`, PR #48. This is the structured model that item 1 validates.
  3. *(weak)* **Auth DTO shapes with `required` members.** `RegisterDto` and `LoginDto` in commit `a94cadb`, PR #21. These are compile-time and binding constraints only. The validation attributes were added later by someone else.
- **Gaps:** I wrote no validation tests: there are no `TestValidate` or `ShouldHaveValidationErrorFor` tests for `CreateEventDtoValidator`, and none for anything else. I wrote no DataAnnotations, Identity password or lockout options, EF constraints (`IsRequired`, `HasMaxLength`, unique index) or Options validation. `UpdateEventDto` has no matching `Categories` rule. The PR #48 review discussion has no validation content.
- **Excluded:** The `[Required]`, `[EmailAddress]`, `[StringLength]` and `[Compare]` attributes on `RegisterDto` and `LoginDto` are by Ivan Lutsenko (`322e5a1`). The start and end date rules in `CreateEventDtoValidator` (lines 10–16) are by fhyhtyh (`440dd69`). The `DatabaseSettings` `.Validate(...).ValidateOnStart()` is by Mykhailo B (`e03c004`) and fhyhtyh (`20ef01c`). The Angular `Validators.*` in login and register are by Ivan Lutsenko and Mykhailo B.
- **Suggestion:** Add `CreateEventDtoValidator` unit tests with `TestValidate` and `ShouldHaveValidationErrorFor`. Cover a category with Id only, Name only, both, neither and a whitespace Name, plus a past start date and an end before the start. Also add the same `Categories` rules for `UpdateEventDto`, or a shared validator for the category input.

## Software - Development Environment

### Manage project dependencies with package managers; `key`, `junior`
> **Description**: Manage project dependencies using package managers to add, update, and remove libraries required for assigned features or fixes. Resolve version conflicts and ensure compatibility between dependencies and existing codebase. Keep dependency definitions consistent and up-to-date to prevent build or runtime issues.
>
> **Outcomes**:
> - Updated dependency configuration with required libraries;
> - Resolved version conflicts and adjusted dependency constraints in codebase;
> - Regenerated lock file reflecting consistent dependency tree;

- **Status:** Done
- **Verdict:** Partially covered
- **Evidence:**
  1. **Resolved a framework and package version mismatch in the test projects.** [SmartEventBooking.Infrastructure.UnitTests.csproj](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.UnitTests/SmartEventBooking.Infrastructure.UnitTests.csproj). Commit `c28b248` ("feat: add CI for backend, fix tests"), PR #42. *Verified by orchestrator: `git show -M c28b248` shows the version changes.*
     - `net9.0` became `net10.0`, and `Microsoft.Extensions.Identity.Core` 9.0.5 became 10.0.5. A 9.x package had been sitting in a net10 solution.
     - The same commit repointed the ProjectReferences in all 3 test projects to `..\..\src\api\...` and added an Application reference to Web.Tests, so the projects resolve in CI.
  2. **Added the NuGet dependency sets for the auth feature and its tests.** Commit `a94cadb`, PR #21.
     - The test projects got `FluentAssertions 8.9.0`, `Moq 4.20.72`, `xunit 2.9.3`, `Microsoft.NET.Test.Sdk 17.14.1`, `coverlet.collector 6.0.4` and `Microsoft.EntityFrameworkCore.Sqlite 10.0.5`.
     - `Application.csproj` got `Microsoft.Extensions.DependencyInjection.Abstractions 10.0.5`, and `Infrastructure.csproj` got `Microsoft.EntityFrameworkCore.Tools 10.0.5`.
     - The framework packages are pinned to 10.0.5 to match net10.
  3. **Toolchain version pinning and lock-file-based CI installs.** PR #42.
     - [.nvmrc:1](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/client/.nvmrc#L1) `24` (`50b4429`) matches `FROM node:24-alpine`.
     - [pr-validation.yml:22-24](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/.github/workflows/pr-validation.yml#L22) uses `setup-dotnet` with `10.0.x` (`c28b248`).
     - [pr-validation.yml:61-65](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/.github/workflows/pr-validation.yml#L61) uses `setup-node` with `node-version-file: src/client/.nvmrc`, `cache: 'npm'`, `cache-dependency-path: ./src/client/package-lock.json`, then `npm ci` (`50b4429`).
     - The Docker layer cache uses `cache-from/to: type=gha` (`18fb0d1`, added after review by eevatsen).
  4. *(weak)* **`package-lock.json` regenerated.** `c28b248` (+23/-117, *verified by orchestrator*) and `50b4429` (+27/-23). The lock drift was cleaned up: stale optional `@emnapi/*` entries were removed and `peer` flags added, so `npm ci` passes. The intent is inferred, because the commit messages don't say it.
  5. **Added Swashbuckle.** `<PackageReference Include="Swashbuckle.AspNetCore" Version="10.1.7" />` in `SmartEventBooking.Web.csproj`. Commit `c0373ba`, PR #42.
- **Gaps:** There is no evidence of removing a package. There is no explicit npm peer-dependency or `engines` conflict fix, and no `global.json` or `Directory.Packages.props`. The lock-file regeneration is weak because the intent is inferred. Most of the versions are framework defaults, so the conflict-resolution claim rests mainly on item 1.
- **Excluded:** `4731e4d` "Update package-lock.json" is by Ivan Lutsenko (*verified by orchestrator*). The Angular `package.json` dependency changes by others were not attributed.
- **Suggestion:** Centralise the NuGet versions in a `Directory.Packages.props` (Central Package Management) and remove the per-project versions. Add an `engines` field to `package.json` matching `.nvmrc`. Run `npm outdated` and `dotnet list package --outdated` and bump the stale packages in one PR that explains the version decisions.

### Containerize application for simplified distribution; `middle`
> **Description**: Containerize the application to package in its runtime, dependencies, and configuration into a portable unit for distribution. Define the container structure and runtime boundaries so the application runs consistently across different environments. Validate that containerized application starts, executes core flows, and can be shared for testing or deployment without additional local setup.
>
> **Outcomes**:
> - Container configuration files added to repository;
> - Application builds and runs successfully in container;
> - Startup and environment configuration adapted for container runtime;

- **Status:** Done
- **Verdict:** Covered
- **Evidence:**
  1. **Client container: multi-stage build, nginx and runtime env injection.** PR #42, commits `50b4429`, `6135ac9` and `7ebee97`. *Verified by orchestrator: blame shows all 25 Dockerfile lines and all 5 entrypoint lines are mine.*
     - [src/client/Dockerfile:1-25](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/client/Dockerfile#L1): `FROM node:24-alpine AS build`, `npm ci` and `npm run build -- --configuration production`, then `FROM nginx:stable-alpine`. It copies `dist/client/browser`, `nginx.custom.conf` and `config.json.template`, strips CRLF from the entrypoint, and has `EXPOSE 80` and `ENTRYPOINT ["/docker-entrypoint.sh"]`.
     - [docker-entrypoint.sh:2-5](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/client/docker-entrypoint.sh#L2): `envsubst '${API_BASE_URL}' < config.json.template > config.json` then `exec nginx -g 'daemon off;'`. One image serves every environment.
     - [nginx.custom.conf:5-15](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/client/nginx.custom.conf#L5): SPA fallback `try_files $uri $uri/ /index.html;` plus static asset caching.
  2. **Startup config adapted for the container runtime.** Commit `50b4429`, PR #42.
     - [config.service.ts:14-22](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/client/src/app/core/services/config.service.ts#L14) loads `/assets/config.json` at runtime.
     - [app.config.ts:19-22](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/client/src/app/app.config.ts#L19) has `provideAppInitializer(() => inject(ConfigService).load())`, so the API URL comes from the container env and is not baked in at build time.
     - On the API side, the stack relies on `InitialiseDatabaseAsync` (`MigrateAsync` plus seeding, `237cb2a`, PR #21), so the API container needs no manual DB setup.
  3. **One-command full stack.** [docker-compose.yml:3-47](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/docker-compose.yml#L3). *Verified by orchestrator: all 50 lines are mine* (`50b4429`, `7ebee97`).
     - `db` is SQL Server 2022 with a `sql_data` volume and a `sqlcmd SELECT 1` healthcheck.
     - `api` has `env_file: .env`, `Database__Server=db` and `depends_on: db: condition: service_healthy`.
     - `client` has `API_BASE_URL` and `depends_on: api`.
     - The README (`c0373ba`) documents `cp .env.example .env && docker compose up -d --build`.
  4. **API container.** [src/api/SmartEventBooking.Web/Dockerfile:1-27](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Web/Dockerfile#L1), commit `c28b248`, PR #42. *Verified by orchestrator: all 27 lines are mine.* It is a multi-stage `sdk:10.0` → `aspnet:10.0` build that copies the csproj files first for cached `dotnet restore`, publishes with `/p:UseAppHost=false`, and has `EXPOSE 8080` and `ENTRYPOINT ["dotnet","SmartEventBooking.Web.dll"]`. [.dockerignore](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/.dockerignore#L1) excludes `bin`, `obj`, `node_modules`, `.env` and `.git` (`c28b248`, `7ebee97`).
  5. **Images built, pushed, deployed and smoke-tested in CI.** [release-to-prod.yml](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/.github/workflows/release-to-prod.yml). *Verified by orchestrator: all 96 lines are mine* (`7ebee97`, `6135ac9`, `d074297`, `18fb0d1`, `54246bc`), PR #42.
     - `docker/build-push-action@v5` builds the API and client images, tagged `latest` and `${{ github.sha }}`, with the `type=gha` cache.
     - `azure/webapps-deploy@v2` deploys both.
     - The smoke tests are `curl --retry 10 --retry-delay 10 --retry-connrefused --fail .../health/db` plus a client check.
     - In the PR #42 review, eevatsen asked for a post-deploy health check and GHA caching. I added both (`d074297`, `18fb0d1`), and the PR was approved by eevatsen, yaroslavkucher and fhyhtyh.
- **Gaps:** Neither Dockerfile has a non-root `USER` or a `HEALTHCHECK`. The API compose service has no healthcheck, and the client only uses a plain `depends_on`. `API_BASE_URL` is hard-coded to `localhost:5270` in compose. The containers were not run during this review; that they start is supported by the CI smoke tests and the compose healthcheck. The smoke tests check health only, not core flows such as login or event listing.
- **Excluded:** The `/health/db` endpoint ([Program.cs:79](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Web/Program.cs#L79)) is by Mykhailo B (`d095c9a`, *verified by orchestrator*); I only consume it. `.env.example` is mostly others' work.
- **Suggestion:** Add `USER app` and a `HEALTHCHECK` to both Dockerfiles, an API healthcheck in compose, and `client` depending on `api: service_healthy`. Add a `docker compose up -d --wait` job to `pr-validation.yml` that curls `/health/db`, logs in and lists events, to prove the core flows run in containers.

## Software - Framework Implementation

### Manage applications with framework command line interfaces; `key`, `trainee`
> **Description**: Use framework command line interfaces to create, run, and update application components based on the assigned task. Execute common commands to manage configuration, build processes, and local application lifecycle following team conventions.
>
> **Outcomes**:
> - Updated project configuration via CLI commands;
> - Generated and modified application files;

- **Status:** Done
- **Verdict:** Partially covered
- **Evidence:**
  1. **EF Core CLI migration cycle: generate, remove, regenerate.** All of these commits are mine (*verified by orchestrator*: `git log` for authors, `git show --stat` for files):
     - `a94cadb` (PR #21) generated `20260409175913_MakeUserLastNameNullable.cs`, its `.Designer.cs` and the snapshot update, renamed `InitialCreate` to `InitialIdentitySchema`, and added `Microsoft.EntityFrameworkCore.Tools 10.0.5`.
     - `9b2e6b1` ("remove old migrations to prepare for clean Identity setup") removed them.
     - `dcd37e5` ("resolve merge conflicts and add new clear migrations") generated the current [20260415170207_InitialCreate.cs](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/Migrations/20260415170207_InitialCreate.cs), its Designer file (407 lines) and `ApplicationDbContextModelSnapshot.cs` (404 lines). fhyhtyh's `162e493` only moved them to `src/api/` with 0 changes.
     The timestamped migration, Designer and snapshot set is what `dotnet ef migrations add` produces. That the CLI was used is inferred, not proven.
  2. **CLI build lifecycle scripted into CI.** [pr-validation.yml](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/.github/workflows/pr-validation.yml) has `dotnet restore -p:Configuration=Release`, `dotnet build --no-restore --configuration Release` and `dotnet test --no-build ...` (`c28b248`), `npm ci` (`50b4429`) and `npm test -- --watch=false` (`d51e4b0`), PR #42. *Verified by orchestrator: blame.*
  3. **CLI lifecycle documented for the team.** The README in `c0373ba` (PR #42) covers `docker compose up -d --build` and `down -v`, `dotnet restore`, `dotnet ef database update --project ... --startup-project ... --context ApplicationDbContext`, `dotnet run --project ... --launch-profile https`, `npm ci && ng serve`, `dotnet build/test`, and fnm with `.nvmrc`.
  4. **Project and solution configuration updates.**
     - `a94cadb` created the 2 test projects, added them to `SmartEventBooking.slnx`, and added the package and project references.
     - `c28b248` moved the test projects under `tests/`, updated `.slnx` and the references, changed net9.0 to net10.0, and set `angular.json` `"cli": { "analytics": false }`.
     - `c0373ba` added Swashbuckle, `"launchUrl": "swagger"` in `launchSettings.json`, and `tsconfig.app.json` `rootDir`.
     These match what `dotnet new`, `dotnet sln add` and `dotnet add package` produce, but that is inferred (weak).
  5. *(weak)* **Lock-file updates from `npm install`.** `package-lock.json` in `c28b248` and `50b4429`, plus `.nvmrc`.
- **Gaps:** There is no direct proof of any CLI command; every claim that a file was generated is inferred from the shape of the output. There is no `ng generate` output (no new component, service or guard quadruplets) and no `ng new` or `dotnet new` scaffold commit. Current blame on `InitialCreate.cs` shows 106 lines mine and 216 Mykhailo B's, because the regenerated content matches his earlier scaffold migration.
- **Excluded:** `AddEventCategories` migration: fhyhtyh (`881e39f`). The original scaffold and first migration: Mykhailo B (`d095c9a`). The Angular component scaffolding: fhyhtyh, Ivan Lutsenko and Mykhailo B.
- **Suggestion:** Next time you use the CLI, put the exact commands in the PR description, for example `dotnet ef migrations add AddBookingTable` or `ng generate component features/bookings/booking-list`. Also add npm scripts (`"migrate"`, `"docs"`, `"lint"`) or a `Makefile` with the team's common CLI commands.

### Apply security practices and approaches to protect the application with framework; `key`, `junior`
> **Description**: Apply built-in security practices provided by the framework to protect application components based on defined requirements. Configure authentication, authorization, input validation, and data protection mechanisms to prevent common vulnerabilities. Review and update existing code to address identified security gaps and ensure the application handles sensitive data safely.
>
> **Outcomes**:
> - Implemented authentication and authorization configuration in application code;
> - Added input validation and data protection logic to relevant modules;
> - Updated existing components to address identified security vulnerabilities;

- **Status:** Done
- **Verdict:** Partially covered
- **Evidence:**
  1. **Identity roles and a default admin seeded from secrets, not code.** PR #21, commits `a94cadb`, `9c6d5b9` and `237cb2a`. [IdentitySeeder.cs:34-112](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/IdentitySeeder.cs#L34), [AdminOptions.cs](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Shared/Configuration/AdminOptions.cs) and [RoleConstants.cs](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Shared/Constants/RoleConstants.cs). *Blame was verified by orchestrator in earlier topics.*
     - `string[] roles = { RoleConstants.Admin, RoleConstants.User };`
     - `_userManager.CreateAsync(appAdmin, adminPassword)`, so Identity hashes the password, then `AddToRoleAsync(appAdmin, RoleConstants.Admin)`.
     - The credentials come from the `AdminSettings__Email` and `AdminSettings__Password` env vars via `IOptions<AdminOptions>`, and seeding is skipped if they are blank.
     - The review fix `237cb2a` **removed the admin password entries from `appsettings.json` and `appsettings.Development.json`**. That updates an existing component to stop committing a secret.
  2. **Identity and cookie authentication setup.** [Program.cs:24](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Web/Program.cs#L24) `.AddIdentity<ApplicationUser, IdentityRole<Guid>>()` and [Program.cs:28-32](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Web/Program.cs#L28) `ConfigureApplicationCookie(o => { o.Cookie.Name = "SmartEventBooking.Auth"; o.ExpireTimeSpan = TimeSpan.FromDays(7); })`. Commit `a94cadb`, PR #21. *Verified by orchestrator: blame.* My comment there says it was a placeholder ("waiting for AuthController implementation").
  3. **Original register and login flow.** Commits `a94cadb`, `9c6d5b9` and `237cb2a`, PR #21. Login used `PasswordSignInAsync` with the generic error "Invalid email or password." (no user enumeration). Registration ran in a transaction with `AddToRoleAsync(appUser, RoleConstants.User)`. The current `AuthService.cs` was largely rewritten by Mykhailo B and Ivan Lutsenko.
  4. **CORS restricted to an allow-list from configuration.** [Program.cs:37-47](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Web/Program.cs#L37). `7ebee97`: `var allowedOrigins = builder.Configuration.GetSection("AllowedOrigins").Get<string[]>() ?? ...; corsBuilder.WithOrigins(allowedOrigins)`. `50b4429`: `.AllowAnyHeader().AllowCredentials()`. PR #42. *Verified by orchestrator: blame.* It uses explicit origins, not `AllowAnyOrigin`, which is required with credentials. The base policy is fhyhtyh's.
  5. *(weak)* **Secret hygiene in Docker and CI.** [.dockerignore](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/.dockerignore) excludes `**/.env` and `**/.git` (all mine). [release-to-prod.yml](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/.github/workflows/release-to-prod.yml) uses `secrets.DOCKERHUB_*` and `secrets.AZURE_*_PUBLISH_PROFILE` (all lines mine, *verified earlier*). `.env.example` has placeholders only (2 lines mine).
- **Gaps:** I set no Identity password, lockout or user options; `AddIdentity` uses the defaults. I wrote no `[Authorize]`, role attributes or policies, and no `HttpOnly` setting. `SameSite` and `SecurePolicy` are Mykhailo B's. I wrote no input validation for auth; the DTO attributes are Ivan Lutsenko's. PR #21 had only a Copilot review, about transactional integrity, not security. There is no human security review with a fix by me.
- **Excluded:** Mykhailo B: cookie login auth (`13cbf04`), `SameSite`/`SecurePolicy`, `lockoutOnFailure: true`, most of the current `AuthService`, `UseAuthentication`/`UseAuthorization`/`UseHsts`/`UseHttpsRedirection`, and `.env` loading. fhyhtyh: route guards (`6ccb91b`), the base CORS policy and `UseCors` (`d8df864`), and the FluentValidation registration. Ivan Lutsenko: the DTO validation attributes (`322e5a1`) and the error-handling pipeline. PR #37 (protect routes): by its author (GitHub `pr0sTt`).
- **Suggestion:** Configure `AddIdentity(o => { o.Password.RequiredLength = 8; o.Lockout.MaxFailedAccessAttempts = 5; o.User.RequireUniqueEmail = true; })`. Set `Cookie.HttpOnly = true` and override `OnRedirectToLogin` and `OnRedirectToAccessDenied` to return 401 and 403 for the API. Add an `[Authorize(Roles = RoleConstants.Admin)]` policy on admin endpoints, with tests.

### Use framework capabilities to implement basic navigation; `key`, `junior`
> **Description**: Use framework capabilities to implement basic navigation flows based on defined requirements, configure routes, and link views so users can move between screens consistently and without errors.
>
> **Outcomes**:
> - Navigation structure implemented in application code;
> - Routing configuration added for defined views;
> - Basic navigation tests covering main flows;

- **Status:** Done
- **Verdict:** Not found
- **Evidence:** None of it is Angular navigation; all is weak.
  1. *(weak)* **SPA deep-link fallback in the container.** [nginx.custom.conf](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/client/nginx.custom.conf#L1) `try_files $uri $uri/ /index.html;` (`50b4429`, PR #42; all lines mine). Direct loads and refreshes of client routes don't 404. This is deployment-side only.
  2. *(weak)* **API root redirect.** `app.MapGet("/", () => Results.Redirect("/swagger"))` (`b6ac9f7`, PR #49). This is server-side, not app navigation.
  3. *(negligible)* **Removed an unused `Router` injection** in `event-details.component.ts` (`62dcecd`).
- **Gaps:** `app.routes.ts` has no commits by you. *Verified by orchestrator:* its history and blame show only Ivan Lutsenko (17 lines), Mykhailo B (11) and fhyhtyh (26). You added no `routerLink`, `router-outlet`, `Router.navigate`, wildcard route or navigation specs. PR #49 "fix/refactor-frontend-routes" despite its name only changes `Program.cs` and `environment*.ts` (API base URL). Your merge `a21325a` brought in develop's routing changes without any routing decisions of yours.
- **Excluded:** The base routes, events pages, layout and route guards are fhyhtyh's. The login and register routes are Mykhailo B's (`7cf414c`) and Ivan Lutsenko's (`40d7528`, `81159c6`). The error pages are Ivan Lutsenko's (`75a60be`). PR #37 route protection is by its author (GitHub `pr0sTt`).
- **Suggestion:** Add a wildcard `{ path: '**', component: NotFoundComponent }` or `redirectTo: 'events'`, and a breadcrumb or back link on `event-details`. Write `app.routes.spec.ts` using `provideRouter(routes)` and `RouterTestingHarness`, covering `/events` → `/events/:id`, the logged-out guard redirect from `/login`, and the wildcard fallback.

### Extend basic server capabilities with middleware; `key`, `middle`
> **Description**: Extend server request handling by adding middleware components that introduce cross-cutting behaviors such as validation, logging, or authorization. Design and integrate middleware into the request processing pipeline, deciding how it interacts with existing handlers and execution order. Ensure the added behavior is consistent, testable, and does not break existing endpoints.
>
> **Outcomes**:
> - Middleware component integrated into request pipeline;
> - Updated server configuration registering new middleware;
> - Automated tests covering middleware behavior and edge cases;

- **Status:** Done
- **Verdict:** Partially covered (weak)
- **Evidence:** No custom middleware. You registered and configured built-in pipeline components.
  1. **Swagger middleware registered in the pipeline, plus a root redirect.** [Program.cs:72-77](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Web/Program.cs#L72) and [Program.cs:16-17](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Web/Program.cs#L16). Commits `c0373ba` (PR #42) and `b6ac9f7` (PR #49). *Verified by orchestrator: blame on lines 17 and 74–76.*
     `if (app.Environment.IsDevelopment()) { app.UseSwagger(); app.UseSwaggerUI(); app.MapGet("/", () => Results.Redirect("/swagger")).ExcludeFromDescription(); }`. It sits after `UseAuthorization`, is limited to Development, and leaves the other endpoints untouched.
  2. **CORS policy configuration.** [Program.cs:37-47](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Web/Program.cs#L37). Commits `7ebee97` and `50b4429`, PR #42. *Verified by orchestrator: blame.* Configurable origins plus `AllowCredentials`. `app.UseCors()` itself is fhyhtyh's.
  3. **Identity and cookie authentication services behind `UseAuthentication`.** [Program.cs:24-32](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Web/Program.cs#L24). Commit `a94cadb`, PR #21. *Verified by orchestrator: blame.*
  4. *(weak)* **Request handling at the nginx proxy layer.** [nginx.custom.conf:1-21](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/client/nginx.custom.conf#L1) (`50b4429`) sets the SPA fallback, `expires 1y` and `Cache-Control` headers, and `error_page 500 502 503 504`.
  5. *(weak)* **Startup ordering.** `await app.InitialiseDatabaseAsync();` at [Program.cs:53](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Web/Program.cs#L53) (`237cb2a`) runs migration and seeding before the pipeline serves requests.
- **Gaps:** You wrote no custom middleware (`UseMiddleware`, `IMiddleware`, `InvokeAsync(HttpContext)`), no endpoint or action filters, and no Angular `HttpInterceptorFn`. There are no middleware or pipeline tests, and no `WebApplicationFactory` tests in the repo at all. You added no validation, logging or authorization behaviour to the pipeline. PR #49's description is empty.
- **Excluded:** `UseExceptionHandler("/Errors/500")` (`537db6f`) and `UseStatusCodePagesWithReExecute` (`75a60be`) are Ivan Lutsenko's. `UseCors` and the base CORS policy (`d8df864`) are fhyhtyh's. `UseHttpsRedirection`, `UseRouting`, `UseAuthentication`, `UseAuthorization`, `UseHsts`, `UseStaticFiles` and `/health/db` are Mykhailo B's. `MapControllers` is zpoby's (`1098f86`). `error.interceptor.ts` is Ivan Lutsenko's.
- **Suggestion:** Add a correlation-ID or request-logging middleware class that reads or generates `X-Correlation-Id`, pushes it into an `ILogger` scope and echoes it in the response. Register it with `app.UseMiddleware<...>()` before `UseExceptionHandler`. Add `WebApplicationFactory<Program>` tests in `tests/SmartEventBooking.Web.Tests` that check the header is generated, an incoming one is propagated, and `/health/db` and `/swagger` still work.

### Handle exceptions using framework capabilities; `key`, `middle`
> **Description**: Design and implement exception handling using built-in framework mechanisms to manage errors across application layers. Analyze different failure scenarios and choose appropriate handling strategies such as propagation, transformation, or recovery based on context. Structure error handling to provide meaningful feedback to consumers while preserving system stability and traceability.
>
> **Outcomes**:
> - Implemented centralized exception handling integrated into application code;
> - Refactor components to use consistent framework-based error handling patterns;
> - Document error classification and handling approach in a technical design note;

- **Status:** Done
- **Verdict:** Partially covered
- **Evidence:** This is service-layer error handling with deliberate strategies. There is no centralized framework mechanism by you.
  1. **Recovery and transformation in response to review feedback.** [IdentitySeeder.cs:94-112](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/IdentitySeeder.cs#L94-L112). Commit `237cb2a` ("fix: fix PR comments"), PR #21. *Verified by orchestrator: blame.*
     - `catch (Exception ex) { var deleteAdminResult = await _userManager.DeleteAsync(appAdmin); if (!deleteAdminResult.Succeeded) throw new InvalidOperationException("...cleanup of the Identity user also failed...", ex); throw new InvalidOperationException("Failed to persist domain admin user ... deleted to avoid a partially-seeded state.", ex); }`
     - Reviewer mehalyna on PR #21 flagged "lack of transactional integrity in IdentitySeeder and AuthService where manual rollback via DeleteAsync creates race conditions and partial state" (*quote verified by orchestrator via `gh pr view 21`*). Copilot's review suggested a transaction or deleting the Identity user if the domain insert fails.
     - The fix recovers with a compensating delete, wraps the error while keeping the inner exception for traceability, and reports a failed cleanup instead of hiding it.
  2. **Fail-fast propagation at startup.** [IdentitySeeder.cs:45-46](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/IdentitySeeder.cs#L45), [:75-76](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/IdentitySeeder.cs#L75) and [:82-84](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/IdentitySeeder.cs#L82) (`a94cadb`) throw with `IdentityResult.Errors` descriptions. They are called through [Program.cs:53](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Web/Program.cs#L53) `await app.InitialiseDatabaseAsync();` (`237cb2a`, *verified*). A seeding failure stops the host instead of leaving the system half-configured.
  3. **Transforming framework errors into a consumer-facing result.** [AuthService.cs:63-67](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Identity/AuthService.cs#L63-L67) `return new AuthResultDto { Succeeded = false, Errors = result.Errors.Select(e => e.Description) };` (`a94cadb`, *verified by orchestrator: blame*), plus the `catch { ...; throw; }` skeleton at line 95 (`237cb2a`). Identity `IdentityResult` errors become a DTO instead of an exception.
  4. **Failure-path unit tests.** The `AuthServiceTests` failure cases (`a94cadb`) assert `Verify(x => x.RollbackTransactionAsync(default), Times.Once)` and the returned errors.
  5. *(weak)* **CI smoke tests** with `curl --fail --retry` (`d074297`) detect a failed deployment. This is operational, not exception handling.
- **Gaps:** You wrote no centralized handling: no `IExceptionHandler`, `AddProblemDetails`, exception filter or middleware. You wrote no ModelState or `ValidationProblem` mapping and no `DbUpdateException`-specific handling; the seeder catches a generic `Exception`. There are no custom exception types and no error classification. There is no design note: the `237cb2a` message is only "fix PR comments", and you did not reply on the PR. The reviewer asked for a transaction; you used compensation in the seeder, and Ivan Lutsenko later added the transaction in AuthService.
- **Excluded:** `UseExceptionHandler("/Errors/500")` (`537db6f`), `UseStatusCodePagesWithReExecute` (`75a60be`), `ErrorsController` and its tests, and `error.interceptor.ts` are Ivan Lutsenko's. The AuthService logging (`0c12372`) and the transaction commit/rollback calls (`64f82fd`, `f34c4c7`) are Ivan Lutsenko's. `createdUser` (`925b640`) and the login catch (`b117bd9`) are Mykhailo B's. The `UnitOfWork` transaction code is by Ivan Lutsenko, Mykhailo B and fhyhtyh.
- **Suggestion:** Add an `IExceptionHandler` registered with `AddExceptionHandler<>()` and `AddProblemDetails()`. Map the domain exceptions from the "Create and use custom exceptions" suggestion (e.g. `NotFoundException` → 404, `ConflictException` → 409, validation → 400 `ValidationProblem`) to RFC 7807 responses, with `WebApplicationFactory` tests. Write a short `docs/error-handling.md` that classifies errors (validation, domain, infrastructure and startup, unhandled) and gives the strategy for each (transform, recover, propagate). One task like this would close the gaps in this topic, in custom exceptions, in language-level exception handling and in middleware.

## Software - Code-Based Testing

- [ ] Apply community-recommended practices and methodologies for automating testing; `key`, `junior`
  - **Status:** Done
  - **Verdict:** Partially covered
  - **Evidence:**
    1. **Tests run automatically on every PR and block deployment.** [pr-validation.yml](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/.github/workflows/pr-validation.yml) is all mine (*verified by orchestrator: 79 of 79 lines*), commits `c28b248`, `50b4429`, `d51e4b0` and `18fb0d1`, PR #42.
       - The backend job runs `dotnet build --no-restore --configuration Release`, then `dotnet test --no-build --configuration Release`, so it builds once and tests what was built.
       - The client job runs `npm ci` then `npm test -- --watch=false`, a non-watch CI run.
       - In [release-to-prod.yml:29](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/.github/workflows/release-to-prod.yml#L29), `build-and-push` has `needs: run-tests`, so a failing test stops the image build and deploy (*verified*).
    2. **Unit and integration tests split into separate projects, with each test isolated.**
       - `a94cadb` (PR #21) created `Infrastructure.UnitTests` (Moq) and `Infrastructure.IntegrationTests` (real EF Core on in-memory Sqlite). `c28b248` moved them under `tests/`.
       - [IdentitySeederTests.cs](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.IntegrationTests/Persistence/IdentitySeederTests.cs#L18) has 3 `[Fact]`s, all mine (*verified by orchestrator: blame on lines 19, 48 and 73*). Each opens its own in-memory database and DI container (`await using var connection = CreateOpenInMemoryConnection(); await using var provider = BuildServiceProvider(...)`), so tests share no state and give the same result every run.
    3. **Behaviour-based naming and one behaviour per test.** `SeedAsync_ShouldBeIdempotent_WhenInvokedMultipleTimes`, `SeedAsync_ShouldCreateOnlyRoles_WhenAdminSettingsAreMissing` and `RegisterAsync_ShouldReturnErrorsAndRollback_WhenIdentityFails` (`a94cadb`).
    4. **Shared test helpers instead of copy-pasted setup.** [MockHelpers.cs](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.UnitTests/Helpers/MockHelpers.cs#L10), all 43 lines mine (`a94cadb`).
    5. *(weak)* **Kept the suite passing during integration.** `2f57ded` ("fix ci tests failure"), `e59649b` ("fix tests after merge") and `d51e4b0` (client test job fix), PR #42.
  - **Gaps:** CI has no coverage collection or coverage threshold. Your tests have no comments marking the Arrange/Act/Assert sections. The release `run-tests` job doesn't reuse the build (`--no-build`). You wrote no frontend spec files; you only wired `npm test` into CI. Most of `AuthServiceTests` and the controller tests are other people's.
  - **Excluded:** In `AuthServiceTests`, Mykhailo B wrote 176 lines, including all the Login tests, and Ivan Lutsenko wrote 31. `ErrorsControllerTests` is entirely Ivan Lutsenko's. `AuthControllerTests` is mostly Ivan Lutsenko (55 lines) and Mykhailo B (53); 26 lines are yours. `HomeControllerTests` is mostly Mykhailo B's.
  - **Suggestion:** Add `dotnet test --collect:"XPlat Code Coverage"` to `pr-validation.yml`, with a report artifact and a minimum threshold. Make the release job reuse the build instead of rebuilding. Mark Arrange/Act/Assert sections in new tests.
- [ ] Structure tests using framework capabilities; `key`, `junior`
  - **Status:** Done
  - **Verdict:** Partially covered
  - **Evidence:**
    1. **Separate unit and integration test projects in the solution.** `a94cadb` (PR #21) created both projects and added them to `SmartEventBooking.slnx`. `c28b248` (PR #42) moved them to `tests/` and updated `.slnx` and the project references (the current csproj files were added by `c28b248`, *verified*).
       - The csproj files set `<IsPackable>false</IsPackable>`, `xunit` 2.9.3, `xunit.runner.visualstudio`, `Microsoft.NET.Test.Sdk`, `coverlet.collector` and `<Using Include="Xunit" />`.
    2. **Per-test setup in the test class constructor.** [AuthServiceTests.cs:15-42](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.UnitTests/Identity/AuthServiceTests.cs#L15), `a94cadb`. xUnit creates a new class instance for every test, so the private readonly mock fields and the `public AuthServiceTests() { _userManagerMock = MockHelpers.MockUserManager<ApplicationUser>(); ... }` constructor give each test fresh mocks. Ivan Lutsenko later added `_loggerMock` and Mykhailo B added some setup.
    3. **A shared helper class and folders that mirror the production code.** [MockHelpers.cs](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.UnitTests/Helpers/MockHelpers.cs) is a `public static class` in `...UnitTests.Helpers` with generic `MockUserManager<TUser>`, `MockRoleManager<TRole>` and `MockSignInManager<TUser>` (`a94cadb`; `237cb2a` fixed the folder name `Heplers` to `Helpers`). The unit tests sit in `Identity/` and the integration tests in `Persistence/`, matching the code they test.
    4. **Integration test file built from private helpers.** [IdentitySeederTests.cs:18-134](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.IntegrationTests/Persistence/IdentitySeederTests.cs#L18), 135 of 140 lines yours. Helpers `CreateOpenInMemoryConnection()`, `BuildServiceProvider(...)`, `EnsureDatabaseCreatedAsync(...)` and `SeedAsync(...)` support 3 `[Fact]` tests, with `await using` cleaning up after each one.
  - **Gaps:** You use only basic xUnit structure: `[Fact]` tests plus a constructor. The only `[Theory]`/`[InlineData]` in these projects (`LoginAsync_ShouldPassRememberMeToPasswordSignIn`) is Mykhailo B's (*verified by orchestrator: blame on lines 303–305 shows `e0c940d`*). There is no `[MemberData]`, `[ClassData]`, `[Trait]`, `IClassFixture`, `ICollectionFixture`, `IDisposable` or `IAsyncLifetime` anywhere in `tests/`.
  - **Excluded:** The `[Theory]` and about 176 other lines of `AuthServiceTests` are Mykhailo B's. About 31 lines are Ivan Lutsenko's (`_loggerMock` in `e8758c7`, `SignInManager` setup in `64f82fd`). 5 lines of `IdentitySeederTests` are Ivan Lutsenko's.
  - **Suggestion:** Move the repeated Sqlite setup in `IdentitySeederTests` into an `IAsyncLifetime` or `IClassFixture<SqliteDbFixture>` fixture. Add `[Trait("Category","Unit")]` and `"Integration"` to the test classes so CI can filter them. Merge similar `[Fact]` cases into a `[Theory]` with `[MemberData]`, for example the Identity-failure cases.
- [ ] Use assertions to validate test outcomes; `key`, `junior`
  - **Status:** Done
  - **Verdict:** Covered
  - **Evidence:**
    1. **AuthService unit tests asserting values, collections and calls, on both success and failure paths.** [AuthServiceTests.cs:44-162](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.UnitTests/Identity/AuthServiceTests.cs#L44), `a94cadb`, PR #21.
       - Success path, lines 77–90 (*verified by orchestrator: all 14 lines are yours*): `result.Succeeded.Should().BeTrue();`, `createdUser.Should().NotBeNull();`, `createdUser!.Email.Should().Be(dto.Email);`, `createdUser.Id.Should().NotBe(Guid.Empty);`, `_userManagerMock.Verify(x => x.AddToRoleAsync(..., RoleConstants.User), Times.Once);`.
       - Role-assignment failure, lines 122–128: `result.Succeeded.Should().BeFalse();`, `result.Errors.Should().ContainSingle().Which.Should().Be("Role assignment failed");`, `_userRepositoryMock.Verify(x => x.Add(...), Times.Never);`. 4 of these 7 lines are yours (*verified*).
       - Weak-password failure, lines 155–162: `...ContainSingle().Which.Should().Be("Password is too weak");` and `Verify(... AddToRoleAsync ..., Times.Never)`. `Times.Never` proves the code stopped early.
    2. **Integration tests asserting database state after an operation.** [IdentitySeederTests.cs:18-88](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.IntegrationTests/Persistence/IdentitySeederTests.cs#L18), `a94cadb`, 135 of 140 lines yours.
       - `roles.Should().BeEquivalentTo(new[] { RoleConstants.Admin, RoleConstants.User });`, `appUser!.EmailConfirmed.Should().BeTrue();`, `roleNames.Should().ContainSingle().Which.Should().Be(RoleConstants.Admin);`.
       - Repeat-run test: `seededRolesCount.Should().Be(2); appUsersCount.Should().Be(1); domainUsersCount.Should().Be(1);`.
       - Missing-settings test: `(await dbContext.Users.CountAsync()).Should().Be(0);`.
    3. **Exact error-message assertions for login failures.** [AuthServiceTests.cs:243](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.UnitTests/Identity/AuthServiceTests.cs#L243) `...Be("Login failed: Rate limited.")` (`2f57ded`), and [:272](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.UnitTests/Identity/AuthServiceTests.cs#L272) and [:301](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.UnitTests/Identity/AuthServiceTests.cs#L301) `...Be("Login failed.")` (`763f9e2`), PR #42. *Verified by orchestrator: lines 243 and 301 are yours.*
    4. **Deploy-time checks in CI.** [release-to-prod.yml:77-96](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/.github/workflows/release-to-prod.yml#L77) runs `curl --retry 10 --retry-delay 10 --retry-connrefused --fail .../health/db` and the same against the client URL (`d074297`, `54246bc`, all yours). `--fail` makes the job fail on an HTTP error.
    5. *(weak)* **Controller-level result-type assertions.** In `AuthControllerTests.cs`, 26 of 134 lines are yours, including `result.Should().BeOfType<OkObjectResult>()` and `BeOfType<BadRequestObjectResult>()` (lines 45, 64, 85 and 103) and `...Should().Contain("Email already taken")` (line 67), from `c28b248`, `a21325a` and `7b04e94`. These may have come from merges or CI fixes.
  - **Gaps:** None of your lines use xUnit `Assert.*` or `VerifyNoOtherCalls`. The rollback, begin and commit transaction checks in the failure test are Ivan Lutsenko's (`e8758c7`), not yours. The smoke tests check status codes only, not response content.
  - **Excluded:** In `AuthServiceTests`, Mykhailo B wrote 176 lines (including the `ExecuteAsync` check at line 125) and Ivan Lutsenko wrote 31 (including the transaction checks at lines 126, 127 and 129). The rest of `Login_ForwardsRememberMeToAuthService` in `AuthControllerTests` is Mykhailo B's. `ErrorsControllerTests` is Ivan Lutsenko's.
  - **Suggestion:** Add `VerifyNoOtherCalls()` on the failure paths and a rollback `Verify(..., Times.Once)` for the weak-password case. Make the smoke test check the response body, for example `/health/db` returning "Healthy".
- [ ] Use dummy data for testing; `key`, `junior`
  - **Status:** Done
  - **Verdict:** Covered
  - **Evidence:**
    1. **Fake Identity managers built from mocked dependencies.** [MockHelpers.cs:10-43](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.UnitTests/Helpers/MockHelpers.cs#L10), `a94cadb`, PR #21, all 43 lines yours (41 from `a94cadb` and 2 from `237cb2a`, both yours).
       - `var store = new Mock<IUserStore<TUser>>(); return new Mock<UserManager<TUser>>(store.Object, null!, ...)`.
       - `MockSignInManager` fills in stubs for `IHttpContextAccessor`, `IUserClaimsPrincipalFactory`, `ILogger`, `IAuthenticationSchemeProvider` and `IUserConfirmation`.
       - This lets the Identity classes be tested without a real store or HTTP context.
    2. **Fake DTOs and fake Identity results in the AuthService tests.** [AuthServiceTests.cs:47-165](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.UnitTests/Identity/AuthServiceTests.cs#L47), `a94cadb`.
       - Dummy input: `new RegisterDto { Email = "test@test.com", Password = "Password123!", ConfirmPassword = "Password123!", FirstName = "Ivan", LastName = "Ivanov" }`.
       - Stubbed results: `.ReturnsAsync(IdentityResult.Success)`, and `new IdentityError { Description = "Role assignment failed" }` (line 109) passed to `IdentityResult.Failed(roleError)` (line 115). Likewise `"Password is too weak"` (lines 145 and 148).
       - Mocked repository and unit of work (lines 17–29).
    3. **Throwaway database and fake admin config in the seeder integration tests.** [IdentitySeederTests.cs:91-125](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.IntegrationTests/Persistence/IdentitySeederTests.cs#L91), `a94cadb`, 135 of 140 lines yours.
       - `new SqliteConnection("Data Source=:memory:")` (line 93) with `UseSqlite(connection)` (line 113).
       - `services.Configure<AdminOptions>(o => { o.Email = adminEmail; o.Password = adminPassword; })`.
       - Inputs `"admin@test.local"` and a dummy password (lines 22 and 51), and `string.Empty` for the missing-config case (line 76).
    4. **Mocked `IAuthService` with fake DTOs and a fake `HttpContext`.** [AuthControllerTests.cs:14-66](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Web.Tests/Controllers/AuthControllerTests.cs#L14), `c28b248`, PR #42. 26 of 134 lines are yours, including the two Register tests at lines 30–67.
       - `new Mock<IAuthService>()` and `new DefaultHttpContext { User = new ClaimsPrincipal(new ClaimsIdentity()) }`.
       - `.ReturnsAsync(new AuthResultDto { Succeeded = false, Errors = ["Email already taken"] })`.
    5. *(weak)* **`HomeControllerTests`** uses `NullLogger<HomeController>.Instance` and `new DefaultHttpContext()` (`c28b248`); 12 of 35 lines are yours.
  - **Gaps:** All the fake data is written inline. There's no builder, factory or shared test-data class, and no Bogus or AutoFixture. The same `RegisterDto` literal is copy-pasted across tests. No frontend test data.
  - **Excluded:** The Login tests and the RememberMe `[Theory]` are Mykhailo B's (`41b446d`, `e0c940d`); only the error-message assertion lines 243, 272 and 301 inside them are yours (`2f57ded`, `763f9e2`). *Correction from the orchestrator: the worker attributed those lines to Mykhailo B, but both commits are yours.* The SignIn setups are Ivan Lutsenko's (`64f82fd`). About 108 lines of `AuthControllerTests`, including the Login tests, are other people's.
  - **Suggestion:** Extract `TestData.ValidRegisterDto()` and `TestData.ConfiguredAdminOptions()` (or a small `RegisterDtoBuilder`) and use them to remove the duplicated literals in `AuthServiceTests` and `AuthControllerTests`. Optionally add Bogus for upcoming event and booking tests.
- [ ] Use unit test techniques; `key`, `junior`
  - **Status:** Done
  - **Verdict:** Covered
  - **Evidence:**
    1. **Capturing what the code passed to its dependencies, plus mocked results.** [AuthServiceTests.cs:44-92](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.UnitTests/Identity/AuthServiceTests.cs#L44), `a94cadb`, PR #21. *Verified by orchestrator: lines 56–67 and 77–90 are yours.*
       - `_userManagerMock.Setup(x => x.CreateAsync(It.IsAny<ApplicationUser>(), It.IsAny<string>())).Callback<ApplicationUser, string>((user, _) => createdUser = user).ReturnsAsync(IdentityResult.Success);`
       - `_userRepositoryMock.Setup(x => x.Add(It.IsAny<User>())).Callback<User>(user => addedDomainUser = user);`
       - `addedDomainUser.Id.Should().Be(createdUser.Id);`
       - `AuthService` is isolated from its dependencies. The test checks both resulting state (on the result and the captured objects) and behaviour (`Verify(..., Times.Once)` at lines 83 and 90).
    2. **One test per outcome, with `Times.Never` proving the code stops early.** [AuthServiceTests.cs:97-164](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.UnitTests/Identity/AuthServiceTests.cs#L97), `a94cadb`.
       - Role-assignment failure: `_userRepositoryMock.Verify(x => x.Add(...), Times.Never)` (line 128).
       - Identity failure: `AddToRoleAsync ... Times.Never` and `Add ... Times.Never` (lines 161–162).
       - Your original file (`git show a94cadb`, *verified by orchestrator*) had 7 `[Fact]`s covering every outcome: `RegisterAsync_ShouldReturnErrorAndNotCallIdentity_WhenPasswordsDoNotMatch`, `..._ShouldReturnSuccess_WhenIdentitySucceeds`, `..._ShouldReturnErrorsAndRollbackIdentityUser_WhenRoleAssignmentFails`, `..._ShouldReturnErrorsAndNotPersist_WhenIdentityFails`, `LoginAsync_ShouldReturnSuccess_WhenPasswordSignInSucceeds`, `LoginAsync_ShouldReturnInvalidCredentials_WhenPasswordSignInFails` and `LogoutAsync_ShouldCallSignOutOnce`.
       - The password-mismatch test had four `Times.Never` checks. Later, Ivan Lutsenko (`e8758c7`, `64f82fd`) changed the checks to transaction-based ones, and Mykhailo B (`41b446d`) replaced your Login and Logout tests.
    3. **Mocking framework types that are hard to mock.** [MockHelpers.cs:11-42](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.UnitTests/Helpers/MockHelpers.cs#L11), all yours (`a94cadb` and `237cb2a`; *correction from the orchestrator: the worker called `237cb2a` not yours, but it is*). `UserManager`, `RoleManager` and `SignInManager` are concrete classes with many constructor dependencies, so they need a mocked `IUserStore` or `IRoleStore` and stub arguments.
    4. **A fresh object under test and fresh mocks per test.** [AuthServiceTests.cs:15-42](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.UnitTests/Identity/AuthServiceTests.cs#L15). Mostly `a94cadb`; lines 21, 30 and 40–41 are Ivan Lutsenko's and 32–34 are Mykhailo B's.
    5. **Integration tests kept separate from unit tests.** [IdentitySeederTests.cs](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.IntegrationTests/Persistence/IdentitySeederTests.cs#L18) uses a real DI container, EF Core on in-memory Sqlite and real Identity managers, with no mocks. It covers a happy path, a run-twice case and a missing-config case. This is integration testing, deliberately in its own project rather than mixed into the unit tests.
  - **Gaps:** None of your tests are parameterised: the only `[Theory]` is Mykhailo B's. You don't use `It.Is<>` argument matching (you capture arguments with `Callback` instead), call-order verification or boundary-value tests. Your password-mismatch, Login and Logout tests have since been replaced, so they're cited from `a94cadb` only. The tests were not run during this review.
  - **Excluded:** Mykhailo B: the `[Theory]` (`e0c940d`), the current Login tests (`41b446d`) and the `ExecuteWithStrategyAsync` mock and check (`925b640`). Ivan Lutsenko: the transaction checks and logger mock (`e8758c7`), and the SignIn setups and checks (`64f82fd`).
  - **Suggestion:** Add a `[Theory]` over `RegisterAsync` invalid inputs (empty email, mismatched passwords, weak password) with `[InlineData]` or `[MemberData]`. Add a `Verify(x => x.CreateAsync(It.Is<ApplicationUser>(u => u.Email == dto.Email), ...))` and a `MockSequence` check that the role is assigned only after the user is created.

## Software - Application Design

### Create components and modules using basic design techniques; `trainee`
> **Description**: Create components and modules based on given requirements using basic design techniques and team conventions. Structure the code clearly so it's easy to understand. Extend and integrate with other parts of the system.
>
> **Outcomes**:
> - Implemented component matching specific requirements;
> - Integrated module with existing codebase;

- **Status:** Done
- **Verdict:** Covered
- **Evidence:**
  1. **Database seeding module, placed in the right layers and wired into startup.** Issue #3, PR #21, commits `a94cadb` and `237cb2a`.
     - The interface [IDatabaseSeeder.cs:7](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Application/Abstractions/Data/IDatabaseSeeder.cs#L7) is in Application, the implementation [IdentitySeeder.cs:12](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/IdentitySeeder.cs#L12) (`public sealed class IdentitySeeder : IDatabaseSeeder`) is in Infrastructure, and the settings class [AdminOptions.cs](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Shared/Configuration/AdminOptions.cs) is in Shared. All three are yours (`IdentitySeeder.cs` is 115 of 120 lines; Ivan Lutsenko has 5).
     - It is wired in with `services.Configure<AdminOptions>(...)` ([DependencyInjection.cs:24](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/DependencyInjection.cs#L24)) and `services.AddScoped<IDatabaseSeeder, IdentitySeeder>()` ([:58](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/DependencyInjection.cs#L58), *verified by orchestrator: blame*). `InitialiseDatabaseAsync` (line 66) migrates the database and then seeds it, and is called from [Program.cs:53](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Web/Program.cs#L53).
  2. **Authentication module matching issue #3's acceptance criteria.** PR #21, commits `a94cadb`, `9c6d5b9` and `237cb2a`. Issue #3 lists four criteria (*verified by orchestrator via `gh issue view 3`*), each met:
     - "Authentication services are configured": `AddIdentity<ApplicationUser, IdentityRole<Guid>>()` and the cookie configuration in `Program.cs`.
     - "User entity/storage is ready for identity data": `IdentityDbContext` with Guid keys, [UserConfiguration.cs](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/Configurations/UserConfiguration.cs#L8) (30 of 30 lines yours), [UserRepository.cs](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/Repositories/UserRepository.cs#L6) (35 of 35 lines yours; *corrected by orchestrator: the worker couldn't find this file*) and a clean initial migration (`9b2e6b1`, `dcd37e5`).
     - "Application can support sign-in/sign-out flows": the original `AuthService` register, login and logout (`a94cadb`). It has since been rewritten by Mykhailo B and Ivan Lutsenko.
     - "Role support is available": `RoleConstants` and role seeding.
  3. **Category resolve-or-create flow.** Issue #47 ("categories are not created when event is created"), PR #48, commit `62dcecd`.
     - It adds `CategoryInputDto`, plus `CategoryRepository.GetByIdAsync`, `GetByNameAsync` and `AddAsync`.
     - [EventService.cs:189](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Application/Services/EventService.cs#L189) `ResolveOrCreateCategoryAsync` finds a category by id, then by name, and otherwise creates it.
     - It is used by the existing `CreateAsync` and `UpdateAsync` and their `AddCategory` calls. [category-color.util.ts](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/client/src/app/shared/utils/category-color.util.ts) on the client is used by 2 components.
  4. **Client runtime-config module.** Issue #27, PR #42. [config.service.ts](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/client/src/app/core/services/config.service.ts) (23 of 23 lines yours) is an `@Injectable({ providedIn: 'root' })` that loads `/assets/config.json`. It runs at app startup through `provideAppInitializer(() => inject(ConfigService).load())` in [app.config.ts:19-22](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/client/src/app/app.config.ts#L19), so the deployment sets the API URL.
- **Gaps:** Your category work is mixed with other people's in `EventService` (39 of 222 lines are yours). The current `AuthService` is mostly others' code. You wrote no design note. The category flow has no tests. *The seeder does have tests (`IdentitySeederTests`, 3 tests, all yours); the worker missed them.*
- **Excluded:** The current `AuthService` is Mykhailo B's and Ivan Lutsenko's. The Angular pages, components and route guards are fhyhtyh's, Ivan Lutsenko's and Mykhailo B's. `UnitOfWork.cs` is mostly Ivan Lutsenko's. The Event and Category entities are fhyhtyh's and Sasha Shyshkanova's. The rest of `EventService.cs` is Sasha Shyshkanova's (126 lines) and fhyhtyh's (57). The rest of `DependencyInjection.cs` is Mykhailo B's (36), Sasha Shyshkanova's (5), fhyhtyh's (5) and Ivan Lutsenko's (3).
- **Suggestion:** Add unit tests for `ResolveOrCreateCategoryAsync` (by id, existing name, new name). For the next feature, record in the PR description how the module maps to the issue's acceptance criteria.

### Create reusable structures by applying design strategies and methodologies; `junior`
> **Description**: Create reusable structures by applying appropriate design strategies and methodologies based on functional and non-functional requirements. Structure components and interactions so they can be added or adapted without rework in similar scenarios. This work reduces duplication and supports consistent implementation across related features.
>
> **Outcomes**:
> - Implemented reusable component module used in multiple features;
> - Refactored existing code to apply a consistent design structure;
> - Tests covering the reusable structure with passing results;

- **Status:** Done
- **Verdict:** Partially covered
- **Evidence:**
  1. **`ConfigService`: one service, read at runtime, used by 3 features, so one image serves every environment.** [config.service.ts:9](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/client/src/app/core/services/config.service.ts#L9), all 23 lines yours, `50b4429`, PR #42.
     - It loads the config once (`await firstValueFrom(this.http.get<AppConfig>('/assets/config.json'))`) and exposes `get apiBaseUrl()`.
     - Used by `auth.service.ts`, `category.service.ts` and `event.service.ts` (`` `${this.config.apiBaseUrl}/api/...` ``) and by `app.config.ts`. *Verified by orchestrator: grep.*
     - The container side is [docker-entrypoint.sh:2](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/client/docker-entrypoint.sh#L2) `envsubst '${API_BASE_URL}'`, which fills in the URL when the container starts.
  2. **`category-color.util.ts`: a shared utility.** [category-color.util.ts:1](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/client/src/app/shared/utils/category-color.util.ts#L1), all 15 lines yours, `62dcecd`, PR #48. A private `hue()` feeds `getCategoryBg` and `getCategoryTextColor`, which `events-list.component.ts` and `event-details.component.ts` import. Category colours stay consistent across both features.
  3. **Get-or-create logic extracted into one helper.** [EventService.cs:189](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Application/Services/EventService.cs#L189) `ResolveOrCreateCategoryAsync`, `62dcecd`. One get-or-create rule shared by Create (line 110) and Update (line 151).
  4. **Settings class, interface plus DI, an extension method and shared constants.** PR #21, `a94cadb` and `237cb2a`.
     - `AdminOptions` (bound with `services.Configure<AdminOptions>(...GetSection(AdminOptions.SectionName))`), `IDatabaseSeeder` registered with `AddScoped`, and `InitialiseDatabaseAsync(this WebApplication app)`.
     - `RoleConstants.Admin` and `.User` are used by `AuthService`, `IdentitySeeder`, `EventsController` and `AdminController`.
  5. **Refactored others' repositories to one consistent design.** `9c6d5b9` ("make repositories code consistent"), PR #21, 3 files, +19/-21 (*verified by orchestrator: yours*).
     - `IEventRepository` and `EventRepository` went from `Task AddAsync/UpdateAsync/DeleteAsync` to `void Add/Update/Delete` that only stage changes, with typed `_context.Events` instead of `Set<Event>()`. `UserRepository`'s field naming was aligned to match.
     - Now every repository stages changes and the Unit of Work saves them. No reviewer asked for this; you did it on your own initiative.
  - *Also:* [MockHelpers.cs](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.UnitTests/Helpers/MockHelpers.cs#L12) (all 43 lines yours) is a generic test helper.
- **Gaps:** Of these, only `MockHelpers` is exercised by tests, and only by `AuthServiceTests`. `category-color.util.ts`, `ResolveOrCreateCategoryAsync` and `ConfigService` have no tests. The tests were not run during this review. "Used in multiple features" holds for `ConfigService` (3) and the colour utility (2), but is weak for the settings and DI pieces. The CI workflows copy-paste the same steps (checkout, buildx, build-push with the GHA cache) instead of sharing them in a reusable action or workflow (weak).
- **Excluded:** `IEventRepository` and `EventRepository` were written by fhyhtyh (`32da7a7`, `440dd69`) and others; `9c6d5b9` changed only signatures and naming. Most of `EventService.cs` is Sasha Shyshkanova's (126 lines) and fhyhtyh's (57). Most of `DependencyInjection.cs` is Mykhailo B's (36 lines).
- **Suggestion:** Add a spec for `category-color.util.ts` (same name gives the same colour, and both functions share a hue) and an xUnit test for `ResolveOrCreateCategoryAsync`. Optionally move the repeated CI steps into a reusable action under `.github/actions/`.

### Implement solutions based on different requirements types; `junior`
> **Description**: Implement solutions based on functional and non-functional requirements, translating them into working application behavior for the assigned scope. Handle different requirements such as business rules validation, performance expectations, and edge cases within a feature or component. Verify that the implemented solution satisfies the stated acceptance criteria and integrates correctly with existing parts of the system.
>
> **Outcomes**:
> - Implemented feature covering functional and non-functional requirements;
> - Added validation and error handling logic;
> - Test covering implemented scenarios in project;

- **Status:** Done
- **Verdict:** Partially covered (strong for PR #21, which has tests; PR #48 and PR #42 have none)
- **Evidence:**
  1. **Issue #3, auth foundation: functional requirements, edge cases and error handling.** PR #21. [IdentitySeeder.cs:34-113](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/IdentitySeeder.cs#L34), 115 of 120 lines yours (5 are Ivan Lutsenko's).
     - Issue #3's criteria (*verified by orchestrator*) are authentication configured, user storage ready, sign-in/out support and role support. They are met by Identity with Guid keys, `UserConfiguration` and `UserRepository`, the original `AuthService` register/login/logout (`a94cadb`) and role seeding (lines 36–48).
     - Edge cases: missing settings are skipped (`if (string.IsNullOrWhiteSpace(adminEmail) || ...) return;`, lines 54–57), and re-running is safe because of the `RoleExistsAsync` and `FindByEmailAsync(...) == null` guards.
     - Errors stop startup with a clear message (`InvalidOperationException` with Identity's error text, lines 75–76). If saving fails after the Identity user is created, that user is deleted again (`237cb2a`, lines 94–111), in response to reviewer mehalyna's transactional-integrity comment.
     - Non-functional: the credentials come from env vars through `AdminOptions`, not from code, and `237cb2a` removed the admin password from appsettings.
  2. **Tests for the PR #21 scenarios.** [IdentitySeederTests.cs:18/47/72](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.IntegrationTests/Persistence/IdentitySeederTests.cs#L18) covers configured settings, running twice and missing settings. [AuthServiceTests.cs](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.UnitTests/Identity/AuthServiceTests.cs) in its original 7 tests (`a94cadb`, *verified*) covers password mismatch, success, role-assignment failure, Identity failure, login success, login failure and logout.
  3. **Issue #47, categories not saved with an event: business rules and edge cases.** PR #48, `62dcecd`.
     - A FluentValidation rule that each category has an Id or a Name, but not both ([CreateEventDtoValidator.cs:18-27](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Application/Validators/CreateEventDtoValidator.cs#L18), *verified*).
     - `ResolveOrCreateCategoryAsync` ([EventService.cs:189](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Application/Services/EventService.cs#L189)) finds by Id, reuses by name, or creates. An unknown Id makes create return null and update return false.
     - Duplicate detection for categories not yet saved (`CategoryId == 0`) using `ReferenceEquals` ([Event.cs:135-139](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Domain/Entities/Event.cs#L135), *verified*).
     - Plus the venue `Include` fix for the event list. Reviewers Shyshkanova2005, yaroslavkucher and zlat1x approved.
  4. **Issue #27, CI/CD (non-functional).** PR #42. Each of the 4 acceptance criteria (*verified by orchestrator via `gh issue view 27`*) is met:
     - "Tests ... when PR is created": [pr-validation.yml](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/.github/workflows/pr-validation.yml) runs `dotnet test` and `npm test`.
     - "Docker images are built when merging": `release-to-prod.yml` runs build-push, gated by `needs: run-tests`.
     - "Azure pulls latest build": `azure/webapps-deploy`.
     - "Secrets in GitHub Secrets": `secrets.DOCKERHUB_*` and `secrets.AZURE_*`.
     - Reliability: the smoke tests retry to ride out slow starts (`curl --retry 10 --retry-delay 10 --retry-connrefused --fail .../health/db`), and compose waits for the database healthcheck before starting the API (`condition: service_healthy`).
     - Reviewer eevatsen's requests (health check, GHA caching) were implemented in `d074297` and `18fb0d1`. All files are 100% yours.
- **Gaps:** PR #48 (validator, resolve-or-create, duplicate check) has no tests. PR #42 is verified only by CI gating and smoke tests, with no tests of its own. Issue #47's description is empty, so its criteria are inferred from the title and the PR. No measured performance requirement exists; the only performance-related work is the build cache and the Guid-key indexing rationale (weak). The current `AuthService` sign-in/out code is mostly others' rewrite, so that criterion rests on your original `a94cadb` version.
- **Excluded:** Most of `EventService.cs` and `Event.cs` is Sasha Shyshkanova's and fhyhtyh's; only the category parts are yours. The current `AuthService` is Mykhailo B's and Ivan Lutsenko's.
- **Suggestion:** Add tests for the PR #48 logic. For the validator: both Id and Name rejected, neither rejected, Id only and Name only accepted. For `ResolveOrCreateCategoryAsync`: by Id, existing name, new name, unknown Id. For `Event.AddCategory`: an unsaved duplicate caught by `ReferenceEquals`, and a duplicate by Id. In future PRs, list each acceptance criterion with the code or test that meets it.

## Software - Data Storages

### Select data from a database using query language; `key`; `trainee`
> **Description**: Write and execute queries to retrieve required data from a database based on given requirements. Verify that the returned results match the expected fields and conditions for the assigned task.
>
> **Outcomes**:
> - Working queries retrieving required records;
> - Updated data access code returning filtered results;

- **Status:** Done
- **Verdict:** Partially covered
- **Evidence:** All of these are EF Core LINQ queries, which EF translates to SQL. You wrote no raw SQL apart from a health check.
  1. **Filtered lookups in `CategoryRepository`.** [CategoryRepository.cs:25-31](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/Repositories/CategoryRepository.cs#L25), `62dcecd`, PR #48. *Verified by orchestrator: blame shows all 7 lines are yours.*
     - `_context.Categories.FindAsync([id], cancellationToken)` fetches one category by key.
     - `_context.Categories.FirstOrDefaultAsync(c => c.Name == name, cancellationToken)` fetches the first category with a matching name.
     - Both feed `ResolveOrCreateCategoryAsync`.
  2. **Fixed the event-list query to return the fields the frontend needed.** [EventRepository.cs:32-34](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/Repositories/EventRepository.cs#L32), `62dcecd`, PR #48. *Verified by orchestrator: lines 32–34 are yours; 28–31 and 35 are fhyhtyh's.*
     - You added `.Include(e => e.Venue).Include(e => e.EventCategories).ThenInclude(ec => ec.Category)` to the existing paged query.
     - The PR says it fixed venues coming back null for the event list, which had stopped events displaying on the frontend.
  3. **Queries in tests that check the stored records.** [IdentitySeederTests.cs:31](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.IntegrationTests/Persistence/IdentitySeederTests.cs#L31) (also lines 34, 60–68 and 84–88), `a94cadb`, PR #21, all yours.
     - `dbContext.Roles.Select(x => x.Name).ToListAsync()`, `dbContext.Users.SingleOrDefaultAsync(x => x.Email == "admin@test.local")` and `dbContext.DomainUsers.CountAsync(x => x.Id == appUser.Id)`.
     - The assertions check the expected fields and values: roles equal {Admin, User}, `EmailConfirmed` is true, counts are 1, and 0 when seeding is turned off.
  4. **Lookup by key.** [UserRepository.cs:17](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/Repositories/UserRepository.cs#L17) `_context.DomainUsers.FindAsync(new object[] { id }, ct)` (`a94cadb`, `9c6d5b9`, PR #21).
  5. *(weak)* **Existence checks and a raw SQL health check.**
     - `RoleExistsAsync` and `FindByEmailAsync` in `IdentitySeeder` (lines 40 and 59).
     - `sqlcmd ... -Q "SELECT 1"` in the [docker-compose.yml:14](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/docker-compose.yml#L14) healthcheck (`50b4429`, yours). It is a liveness check only.
- **Gaps:** You wrote no search or filter query with several conditions; the keyword, date, category and location `.Where` filters are fhyhtyh's. There are no raw SQL or `FromSql` queries and no `AsNoTracking`. The category lookups and the event-list query fix have no tests. Your test queries run on in-memory Sqlite, not SQL Server.
- **Excluded:** fhyhtyh wrote the `EventRepository` search filters and the other `Include` chains (`881e39f`, `440dd69`, `32da7a7`) and `CategoryRepository.GetAllAsync` (`881e39f`). Sasha Shyshkanova wrote `VenueRepository`. Mykhailo B wrote `DatabaseConnectionFactory` and `/health/db`.
- **Suggestion:** Add Sqlite integration tests, like the `IdentitySeederTests` pattern, for `GetByNameAsync` (found, and unknown returns null) and for the event-list query (`Venue` and `EventCategories[].Category` filled in). Optionally add a filtered query of your own, such as events by category.

### Create and modify database objects; `key`, `junior`
> **Description**: Create and modify database objects such as tables, views, and indexes based on feature and change requirements. Update existing structures to support new functionality while preserving data correctness and system behavior.
>
> **Outcomes**:
> - Created and updated tables and indexes in codebase;
> - Migration scripts applied successfully without data issues;
> - Queries adjusted to reflect updated schema structure;

- **Status:** Done
- **Verdict:** Partially covered
- **Evidence:**
  1. **Identity tables switched to Guid keys.** `a94cadb`, PR #21. The context became `IdentityDbContext<ApplicationUser, IdentityRole<Guid>, Guid>`, and `InitialCreate` was regenerated as `20260409165119_InitialIdentitySchema` (Designer +98, snapshot +93). `AspNetRoles` and `AspNetUsers` now have `Id = table.Column<Guid>(type: "uniqueidentifier")`.
  2. **The current clean `InitialCreate` migration.** [20260415170207_InitialCreate.cs](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/Migrations/20260415170207_InitialCreate.cs), `dcd37e5`, PR #21, after `9b2e6b1` removed the old migrations. *Verified earlier by orchestrator: blame gives you 106 lines and Mykhailo B's scaffold 216.*
     - Tables: AspNetRoles, AspNetUsers, the AspNet claim, login, role and token tables, Users, Venues and Events.
     - Indexes: `RoleNameIndex` (unique), `EmailIndex`, `UserNameIndex` (unique, filtered `[NormalizedUserName] IS NOT NULL`) and the FK indexes.
     - Your parts: the Guid key columns and the `Users` table with `FK_Users_AspNetUsers_Id` (cascade).
  3. **Changed an existing table with a reversible migration.** `20260409175913_MakeUserLastNameNullable` (`a94cadb`). `migrationBuilder.AlterColumn<string>(name: "LastName", table: "Users", type: "nvarchar(50)", maxLength: 50, nullable: true, ...)` with a `Down` that reverts it (*verified by orchestrator: `git show`*). It was later folded into the clean `InitialCreate`.
  4. **Entity mapping for the new foreign key.** [UserConfiguration.cs](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/Configurations/UserConfiguration.cs#L8), 30 of 30 lines yours. `HasOne<ApplicationUser>().WithOne().HasForeignKey<User>(u => u.Id)` with cascade delete generates `FK_Users_AspNetUsers_Id`.
  5. **Migrations applied automatically.** `MigrateAsync()` in `InitialiseDatabaseAsync` at startup (`237cb2a`).
- **Gaps:**
  - Data was **not preserved**. The PR #21 description says "IMPORTANT: DATABASE RESET REQUIRED … Run `Drop-Database`" (*verified by orchestrator*), because changing Identity keys from string to Guid made old schemas incompatible. The old migrations were deleted and no data-migration script was written. It was a deliberate, documented reset about a week into the project, with only dev data, but it doesn't show "applied without data issues".
  - Queries adjusted (weak): `UserRepository` was new code, and `9c6d5b9` only renamed fields. No existing query was rewritten for the new schema.
  - You created no views and wrote no indexes or SQL by hand; all migration content was generated by EF from model changes.
- **Excluded:** The Venues and Events tables and their indexes are Mykhailo B's scaffold (`d095c9a`, 216 blamed lines of `InitialCreate`). The `AddEventCategories` migration and the Event, Category and EventCategory configurations are fhyhtyh's (`881e39f`). `162e493` (fhyhtyh) only moved the files.
- **Suggestion:** Add a small migration that keeps existing data, such as a new index or column with a backfill via `migrationBuilder.Sql(...)`. Add an integration test that applies all migrations to a database that already has rows and checks those rows survive.

### Generate Dummy Data for Testing Environments; `junior`
> **Description**: Create and maintain dummy datasets for testing environments on functional and data requirements. Ensure the generated data reflects realistic structure and edge cases so features can be validated reliably. Update datasets when data models or business rules change to keep tests relevant and stable.
>
> **Outcomes**:
> - Data generation module producing realistic datasets;
> - Automated seeding logic integrated into test setup;
> - Sample datasets documented for QA usage;

- **Status:** Done
- **Verdict:** Partially covered (weak)
- **Evidence:** There is seeding of environment data (roles and the admin account) and per-test datasets, but no generated realistic dataset.
  1. **Automatic seeding at startup that is safe to re-run.** [IdentitySeeder.cs:34](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/IdentitySeeder.cs#L34), PR #21, `a94cadb` and `237cb2a`. 115 of 120 lines are yours; Ivan Lutsenko has 5 (*verified by orchestrator*).
     - It creates the Admin and User roles only if missing (`RoleExistsAsync`), and creates the admin as an Identity user plus a domain user named "System Administrator" from the `AdminSettings` env vars.
     - It skips the admin when the settings are empty, and if creating the user fails halfway it deletes what it created.
     - It runs at startup through `IDatabaseSeeder` and `InitialiseDatabaseAsync` (`DependencyInjection.cs:58`, verified). This is startup data for every environment, not test data.
  2. **Per-test datasets with edge cases.** [IdentitySeederTests.cs:19](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.IntegrationTests/Persistence/IdentitySeederTests.cs#L19), all 135 lines yours (*verified*). Each test builds a fresh in-memory Sqlite database and runs the seeder with fake settings ("admin@test.local") or empty ones. They cover configured settings, a re-run (line 48) and missing settings (line 73).
  3. *(weak)* **Documented seeding setup.** [README.md:57](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/README.md#L57) says "Admin seeding credentials are also read from environment variables: `AdminSettings__Email`, `AdminSettings__Password`". `.env.example` has placeholders for them. This documents setup, not a QA dataset.
- **Gaps:** You wrote no data-generation module and no realistic dataset. *Verified by orchestrator: `git grep` finds no `HasData`, Bogus, Faker or AutoFixture.* There is no seed data for events, venues or categories, no SQL or JSON fixtures, and no sample data documented for QA. All test data is inline fakes. You never updated a dataset after a model change.
- **Excluded:** 5 lines of `IdentitySeeder.cs` are Ivan Lutsenko's. No seeding code by others exists.
- **Suggestion:** Add a `DevDataSeeder : IDatabaseSeeder` that runs only in Development or when `SeedDemoData=true`. It should create realistic events, venues and categories (with Bogus or fixed data), including edge cases: a sold-out event, a past event, a zero-capacity venue and long or unicode names. Make it safe to re-run, test it on Sqlite, and add a "Sample data for QA" section to the README.

### Order and group data from a database using query language; `key`, `junior`
> **Description**: Write database queries that order and group data according to feature requirements. Apply sorting and aggregation to return structured, meaningful results for reports, screens, and downstream processing. Verify that query output matches the expected business logic and handles common edge cases.
>
> **Outcomes**:
> - Implemented queries with ordering and grouping logic in the codebase;
> - Updated data access layer to return aggregated and sorted results;
> - Tests covering grouped and ordered query results;

- **Status:** Done
- **Verdict:** Not found
- **Evidence:** Only incidental matches:
  1. *(weak)* `9c6d5b9` touched an existing sorted, paged query (`_context.Set<Event>().OrderBy(e => e.Id).Skip(skip).Take(take)` became `_context.Events...`). You only changed `Set<Event>()` to `Events`; the sorting and paging are fhyhtyh's.
  2. *(weak)* `CountAsync` in the `IdentitySeederTests` assertions (`a94cadb`). These counts check the test results; they aren't part of the data access code.
- **Gaps:** None of your commits contain `GroupBy`, `Sum`, `Max`, `Min`, `Average`, `Distinct`, `HAVING`, or sorting or paging queries of your own. There are no tests of grouped or sorted results.
- **Excluded:** All the sorting and paging in the repo is fhyhtyh's (*verified by orchestrator: blame on `EventRepository.cs:28-31` shows `440dd69`*):
  - `CategoryRepository.GetAllAsync` `.OrderBy(c => c.Name)` ([:19](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/Repositories/CategoryRepository.cs#L19), `881e39f`).
  - `EventRepository` `.OrderBy(e => e.Id).Skip().Take()` ([:29-31](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/Repositories/EventRepository.cs#L29), `d8df864` and `440dd69`).
  - The upcoming-events `.OrderBy(e => e.StartDateTime)` ([:48-50](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/Repositories/EventRepository.cs#L48)).
  - The count methods. There is no `GroupBy` anywhere in `src/` or `tests/`.
- **Suggestion:** Add an "events per category" query: `GroupBy` on category, `Select(g => new { Category = g.Key, Count = g.Count() })`, `OrderByDescending(x => x.Count).ThenBy(x => x.Category)`. Expose it through `CategoryRepository` and a service, with a Sqlite integration test for the sort order, ties and categories with no events. If bookings come later, "bookings per event" or "revenue totals" would also fit.

### Implement and modify database structure; `key`, `middle`
> **Description**: Design and implement changes to the database structure based on evolving functional and non-functional requirements. Analyze data relationships and constraints to choose appropriate structures that support data integrity and performance. Modify existing schemas and related artifacts while preserving compatibility with current application behavior and stored data.
>
> **Outcomes**:
> - Updated schema definitions reflecting new requirements;
> - Implemented migration scripts adjusting existing structures;
> - Data validation results confirming structural consistency;

- **Status:** Done
- **Verdict:** Partially covered
- **Evidence:**
  1. **Domain `Users` and `AspNetUsers` linked one-to-one through a shared key.** [UserConfiguration.cs:24-27](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/Configurations/UserConfiguration.cs#L24), `a94cadb`, PR #21, all 30 lines yours (*verified by orchestrator: lines 20–27*).
     - `builder.HasOne<ApplicationUser>().WithOne().HasForeignKey<User>(u => u.Id).OnDelete(DeleteBehavior.Cascade);`
     - `User.Id` is both the primary key and the foreign key to `AspNetUsers.Id`. The database therefore guarantees that no domain user exists without an Identity account, that each account has at most one domain row, and that deleting an account deletes its domain row.
     - The Identity type stays separate from the domain entity, which keeps the Domain and Infrastructure layers apart. Configurations are picked up automatically by `ApplyConfigurationsFromAssembly`.
  2. **Guid keys across the Identity schema, with a stated reason.** `a94cadb`, PR #21.
     - `IdentityDbContext<ApplicationUser, IdentityRole, string>` became `IdentityDbContext<ApplicationUser, IdentityRole<Guid>, Guid>`, and `ApplicationUser : IdentityUser<Guid>`.
     - The PR gives the reason: "to improve database indexing performance, ensure type safety, and maintain architectural consistency with domain entities" (*quote verified by orchestrator*). It also warns developers that a database reset is required.
  3. **Migrations that change existing tables.** `20260409165119_InitialIdentitySchema` and the reversible `20260409175913_MakeUserLastNameNullable` (`AlterColumn LastName nullable: true`), both `a94cadb`. Then `9b2e6b1` (old migrations removed) and `dcd37e5` (clean `InitialCreate`, 106 lines yours).
  4. **Nullable `LastName` changed consistently in every layer.**
     - [UserConfiguration.cs:20-22](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/Configurations/UserConfiguration.cs#L20) `.Property(u => u.LastName).HasMaxLength(50).IsRequired(false)`.
     - [User.cs:8](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Domain/Entities/User.cs#L8) `public string? LastName` (*verified: yours*).
     - `RegisterDto` has `required FirstName` and an optional `LastName`.
     - The migration came about 45 minutes after the first schema. Registration only requires a first name, which is likely why `LastName` became optional (inferred; no PR text says so).
  5. **Tests confirming the schema, run in CI.** [IdentitySeederTests.cs:41-44, 60-69, 87-88](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.IntegrationTests/Persistence/IdentitySeederTests.cs#L41).
     - Each test creates the schema on Sqlite with `EnsureCreatedAsync()`.
     - `DomainUsers.SingleOrDefaultAsync(x => x.Id == appUser.Id)` checks the shared key. After a second run there is still exactly 1 Identity user and 1 domain user, and 0 of each when seeding is turned off.
     - These tests run in CI (`pr-validation.yml:33`, `dotnet test`; the workflow is all yours). `237cb2a` added `MigrateAsync()` before seeding, in response to Copilot's review comment that no migration was applied first.
- **Gaps:**
  - No design note compares the shared-key design with the alternatives (a separate FK column, or merging into `ApplicationUser`); the reasoning is read from the code (weak). The Guid reasoning is one sentence, with no measurements.
  - Data was **not preserved**: the Guid change needed a documented database reset.
  - Reviewer mehalyna flagged "manual Guid generation in user creation … may cause ID conflicts". *Verified by orchestrator: the fix commit `237cb2a` changed no `Guid.NewGuid` usage, and you didn't reply on the PR.* That comment was left open.
  - No test checks the database's cascade or foreign-key behaviour directly. The seeder tests use `EnsureCreated`, not the real migrations.
- **Excluded:** The scaffold part of `InitialCreate` (216 lines) is Mykhailo B's. The EventCategories many-to-many (`881e39f`) and the Event and Category configurations are fhyhtyh's. Copilot, mehalyna, mykhailo-bi and eevatsen were reviewers only.
- **Suggestion:** Add Sqlite integration tests with `PRAGMA foreign_keys=ON` that check deleting an `ApplicationUser` removes its `Users` row, and that inserting a `User` with an unknown Id is rejected. Write a short decision record on the shared-key design and Guid keys. Follow up on the manual-Guid review comment, for example by letting Identity assign the Id and reusing it for the domain user.

## Summary

| Topic | Verdict | Best artifact |
|---|---|---|
| Manage collections of data using language | Partially covered | `EventService` category create/update + `Event.AddCategory` duplicate check (`62dcecd`, PR #48) |
| Store, reuse, and operate on basic data types | Partially covered | `category-color.util.ts` hash/hue functions (`62dcecd`, PR #48) |
| Use and maintain language operators and comments | Partially covered (comments weak) | Validator `\|\|`/`&&`/`!` rules + hash operators (`62dcecd`); only 2 short comments (`a94cadb`) |
| Use basic structures for storing and reusing information | Partially covered | `hue()` reused by 2 functions/2 components; `ResolveOrCreateCategoryAsync` reused by create/update (`62dcecd`) |
| Apply and maintain control flow structures | Partially covered | `IdentitySeeder` loops/guards/rollback (`a94cadb`, `237cb2a`, PR #21) + IdentitySeederTests |
| Handle exceptions using language capabilities | Partially covered | `IdentitySeeder` try/catch with compensating delete + wrapped inner exception (`237cb2a`, PR #21) |
| Handle user interaction with events handlers | Not found | — |
| Reuse and encapsulate related data and behavior | Partially covered | `AdminOptions`/`RoleConstants`/DI + `MockHelpers` test module (`a94cadb`, PR #21) |
| Use built-in iterators to traverse through different types of collections | Partially covered | `foreach` over `request.Categories` + LINQ `.Any`/`.Select` (`62dcecd`, `a94cadb`) |
| Create and use custom exceptions | Not found | — (only built-in `InvalidOperationException` in `IdentitySeeder`) |
| Generate documentation through tools or libraries | Partially covered | Swashbuckle `AddSwaggerGen`/`UseSwaggerUI` + README update (`c0373ba`, PR #42; `b6ac9f7`, PR #49) |
| Simplify database management using libraries | Partially covered | `IDatabaseSeeder` + `InitialiseDatabaseAsync` (migrate + seed) and `UserConfiguration`/`ApplyConfigurationsFromAssembly` (`a94cadb`, `237cb2a`, PR #21) |
| Validate data with tools and libraries | Partially covered | FluentValidation `RuleForEach(...).ChildRules` Id-xor-Name rules + `CategoryInputDto` (`62dcecd`, PR #48) |
| Manage project dependencies with package managers | Partially covered | Test csproj net9→net10 + Identity.Core 9.0.5→10.0.5 alignment, `.nvmrc`/`setup-node`/`npm ci` pinning (`c28b248`, `50b4429`, PR #42) |
| Containerize application for simplified distribution | Covered | Client + API multi-stage Dockerfiles, `envsubst` runtime config, `docker-compose.yml`, build-push-deploy-smoke-test workflow (PR #42) |
| Manage applications with framework command line interfaces | Partially covered | EF migrations generated/removed/regenerated (`a94cadb`, `9b2e6b1`, `dcd37e5` → current `InitialCreate`) + `dotnet`/`npm` CLI in CI and README (PR #21, #42) |
| Apply security practices and approaches to protect the application with framework | Partially covered | Identity roles + env-sourced admin seeding, secrets removed from appsettings (`237cb2a`), cookie auth config, CORS allow-list (PR #21, #42) |
| Use framework capabilities to implement basic navigation | Not found | — (only nginx SPA fallback, weak) |
| Extend basic server capabilities with middleware | Partially covered (weak) | Swagger middleware + root redirect in pipeline (`c0373ba`, `b6ac9f7`); no custom middleware |
| Handle exceptions using framework capabilities | Partially covered | `IdentitySeeder` compensating rollback + wrapped inner exception in response to PR #21 review (`237cb2a`); `IdentityResult` → `AuthResultDto` mapping (`a94cadb`) |
| Apply community-recommended practices and methodologies for automating testing | Partially covered | `pr-validation.yml` (100% yours) runs backend + client tests on every PR; `needs: run-tests` gates deploy; isolated per-test in-memory DB (PR #21, #42) |
| Structure tests using framework capabilities | Partially covered | Unit vs integration test projects in `.slnx`; constructor-per-test setup + `MockHelpers` (`a94cadb`); basic xUnit only |
| Use assertions to validate test outcomes | Covered | FluentAssertions value/collection/DB-state + Moq `Verify(Times.Once/Never)` on success and failure paths (`a94cadb`, `2f57ded`, `763f9e2`) |
| Use dummy data for testing | Covered | `MockHelpers` Identity doubles, fake `RegisterDto`/`IdentityResult.Failed`, in-memory Sqlite + fake `AdminOptions` (`a94cadb`, PR #21) |
| Use unit test techniques | Covered | Moq `Callback` argument capture, `Times.Once/Never` short-circuit verification, 7 outcome-partitioned tests in original `AuthServiceTests` (`a94cadb`, PR #21) |
| Create components and modules using basic design techniques | Covered | Seeding module (`IDatabaseSeeder` in Application, `IdentitySeeder` in Infrastructure, DI + startup hook) meeting issue #3 criteria (PR #21) |
| Create reusable structures by applying design strategies and methodologies | Partially covered | `ConfigService` used by 3 feature services + build-once image (PR #42); `category-color.util.ts` used by 2 features; `9c6d5b9` repository consistency refactor |
| Implement solutions based on different requirements types | Partially covered | Issue #3 criteria met by seeding/auth with edge cases + rollback and tests (PR #21); issue #27 CI/CD criteria met (PR #42); PR #48 untested |
| Select data from a database using query language | Partially covered | `CategoryRepository` `FindAsync`/`FirstOrDefaultAsync(c => c.Name == name)` + event-list `Include` fix (`62dcecd`, PR #48); DB-state queries in `IdentitySeederTests` |
| Create and modify database objects | Partially covered | Guid-keyed Identity tables, `Users`↔`AspNetUsers` FK, reversible `MakeUserLastNameNullable` (`a94cadb`); clean `InitialCreate` (`dcd37e5`); data not preserved (documented reset) |
| Generate Dummy Data for Testing Environments | Partially covered (weak) | Idempotent role/admin `IdentitySeeder` + per-test Sqlite datasets with edge cases (PR #21); no realistic generated datasets |
| Order and group data from a database using query language | Not found | — (all ordering/paging is fhyhtyh's; no `GroupBy` in repo) |
| Implement and modify database structure | Partially covered | 1:1 shared-PK `Users`↔`AspNetUsers` with cascade, Guid PKs with stated rationale, reversible `LastName` migration, schema-consistency tests in CI (PR #21) |
