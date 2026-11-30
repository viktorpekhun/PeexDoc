# Minimal Competency Roll-up

The smallest set of artifacts that covers each competency. One repo per competency where possible. Another repo is used only for the specific artifact the first one is missing.

---

## Software - Coding and Programming

### Manage collections of data using language; `key`, `trainee`

> **Description**: Manage collection of data in the code by creating, updating, and accessing them based on task requirements. Use appropriate collection types to store and process data correctly for the assigned functionality.
>
> **Outcomes**:
> - Implement a data collection handling in a signed module;
> - updated logic to add, modify, and retrieve collection items correctly;

**Repo:** Pcbuilder

1. **`UpdateMultiComponents<T>`**: [UpdateBuildCommandHandler.cs:107-134](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/PcBuilds/PcBuilds.Application/Handlers/UpdateBuildCommandHandler.cs#L107) (commit `9f5b4b8`).
   - Collection: a PC build's multi-item component collections (`ICollection<T>` of RAM, SSD, HDD and fan entries).
   - What it does: indexes the existing items into a `Dictionary` by component id, then syncs them with the request. It **retrieves** each item with `TryGetValue`, **modifies** the matches (quantity and offer), **adds** new ones and **removes** the leftovers. One generic method is reused for all four collections (lines 65-99).
2. **Auto-builder slot queue and fan slots**: [BuildAssembler.cs:245-260](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/PcBuilds/PcBuilds.Infrastructure/AutoBuilder/BuildAssembler.cs#L245) and [BuildAssembler.cs:385-399](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/PcBuilds/PcBuilds.Infrastructure/AutoBuilder/BuildAssembler.cs#L385) (commit `32042bc`).
   - Collections: a `List<SlotKind>` as the ordered queue of parts to pick, and a `Dictionary<int, int>` of a case's fan slots by fan size.
   - What it does: **creates** the queue and conditionally **adds** an HDD slot; groups the case's fan locations into the dictionary and **retrieves** the slot count for the chosen fan size. This shows picking the right collection type for each job: a list for order, a dictionary for lookup.

**Coverage:** artifact 1 covers both outcomes (collection handling in the build module; add, modify, retrieve and remove). Artifact 2 covers "use appropriate collection types" from the description.

### Store, reuse, and operate on basic data types; `key`, `trainee`

> **Description**: Store values using basic data types and apply simple operations to them based on task requirements. Use appropriate types for numbers, text, and logical values to ensure the program produces correct and predictable results.
>
> **Outcomes**:
> - Variables and constants implemented using appropriate basic data types;
> - Functions or code blocks performing correct operations on stored values;

**Repo:** Pcbuilder

1. **Auto-builder price cap**: [EfCoreCandidatePruner.cs:11-15](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/PcBuilds/PcBuilds.Infrastructure/AutoBuilder/EfCoreCandidatePruner.cs#L11) and [EfCoreCandidatePruner.cs:74](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/PcBuilds/PcBuilds.Infrastructure/AutoBuilder/EfCoreCandidatePruner.cs#L74) (commit `32042bc`).
   - Types: `const int TopN = 20`, `const double BudgetHeadroom = 2.5`, and the budget as `decimal`.
   - What it does: computes each part's price cap as `budget * (decimal)alloc * (decimal)BudgetHeadroom`. Money stays in `decimal` and the `double` fractions are converted to it explicitly, so the price math has no rounding errors.
2. **Compatibility report score**: [BuildCompatibilityReport.cs:17-35](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/PcBuilds/PcBuilds.Application/Compatibility/BuildCompatibilityReport.cs#L17) (commit `886fe99`).
   - Types: `bool hasCritical` and `double overallScore`.
   - What it does: sets the flag if any rule failed and uses it to pick the score (`hasCritical ? 0.0 : geometric mean`). It also stores the negated flag as `IsStrictlyCompatible`. The geometric mean guards an empty list (returns `1.0`) before dividing by the count.
3. **Scraper parse helpers**: [CpuScraper.cs:233-240](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/Scraping/Scraping.Infrastructure/Scrapers/CpuScraper.cs#L233) (commits `2a0ec12`, `33e246d`).
   - Types: scraped `string` text converted to `int?` and `double?`.
   - What it does: replaces a decimal comma with a dot and parses with `InvariantCulture`; text that doesn't parse becomes `null` instead of throwing or turning into `0`.

**Coverage:** artifacts 1 and 2 cover variables and constants of appropriate types (`int`, `double`, `decimal`, `bool`) and the operations on them. Artifact 3 adds the text values from the description and shows that the results are predictable.

### Use and maintain language operators and comments; `key`, `trainee`

> **Description**: Write and update code using appropriate language operators to implement required logic for assigned tasks. Add and maintain clear comments that explain the purpose of non-obvious code sections so others can understand and modify them safely.
>
> **Outcomes**:
> - Working code using appropriate language operators;
> - Updated module with clear inline comments;

**Repo:** Pcbuilder

1. **Auto-builder backtracking slot filler**: [BuildAssembler.cs:59-110](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/PcBuilds/PcBuilds.Infrastructure/AutoBuilder/BuildAssembler.cs#L59) (commit `32042bc`).
   - Operators: arithmetic (`-`, `+=`), comparison (`>=`, `<`, `>`), pre-increment (`++attempts`), `is not null`, and a `ref` counter shared across recursive calls.
   - What it does: before picking a part for the current slot, it adds up the cheapest price of every remaining slot (the "reserve") and subtracts it from the remaining budget to get a spend cap. If the cap is negative, or the attempt limit is hit, it backtracks. A comment explains what the reserve is for: `// Reserve = cheapest viable price for every slot still to come.` Other comments in the same file explain non-obvious choices, such as "Fan is optional — always fall back to a skip so assembly never fails here".
2. **GPU compatibility pre-filter**: [ComponentCompatibilityFilter.cs:46-56](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/PcBuilds/PcBuilds.Infrastructure/Compatibility/PreFilter/ComponentCompatibilityFilter.cs#L46) (commit `32042bc`).
   - Operators: logical (`!`, `||`), comparison (`<=`), the `is { } mb` property pattern, and `.HasValue` for nullables.
   - What it does: keeps only GPUs whose required PCIe version is at most the motherboard's best slot, and keeps GPUs with no version. The two-line comment explains why it compares versions instead of checking each slot: a per-slot check can't be translated to SQL by EF Core.

**Coverage:** both artifacts cover working code with appropriate operators (arithmetic, comparison, logical, increment, pattern matching). Both also cover clear inline comments that explain the *why* of non-obvious logic.

### Use basic structures for storing and reusing information; `key`, `trainee`

> **Description**: Use basic language structures such as variables and simple collections to store information required for the assigned task. Reuse the stored data within the program logic to avoid duplication and keep the solution clear and consistent.
>
> **Outcomes**:
> - Source code storing data in variables and collections;
> - Program logic reusing stored values across functions;

**Repo:** Pcbuilder

1. **Price-alerts lookup table**: [GetUserPriceAlertsHandler.cs:28-119](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/Components/Components.Application/Handlers/GetUserPriceAlertsHandler.cs#L28) (commit `1e1a48f`).
   - Structures: a `List<UserPriceAlertDto>` for the result, a `List<Guid>` of component ids per type, and a `Dictionary<Guid, ComponentMeta>` that maps each component to its name, photo and average price (a small `record struct`).
   - What it does: `LoadComponentMetaAsync` loads the details for all of a type's components in one query and stores them in the dictionary. The handler then reuses that dictionary for every subscription with `TryGetValue`, instead of querying the database once per subscription.
2. **Shared CPU/GPU balance constant**: [CpuGpuBottleneckConstants.cs](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/PcBuilds/PcBuilds.Application/Compatibility/Internal/CpuGpuBottleneckConstants.cs), used in [CpuGpuBottleneckRule.cs:9](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/PcBuilds/PcBuilds.Application/Compatibility/Rules/CpuGpuBottleneckRule.cs#L9) and [GreedyAutoBuilderService.cs:104](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/PcBuilds/PcBuilds.Infrastructure/AutoBuilder/GreedyAutoBuilderService.cs#L104) (commit `32042bc`).
   - Structure: a single `const double K = 1.2` in a static class: the factor that scales a CPU's benchmark score against a GPU's.
   - What it does: the compatibility rule uses `K` to score how balanced a build's CPU and GPU are. The auto-builder uses the same `K` to skip badly mismatched CPU/GPU pairs before assembling a build. Storing the value once keeps the two calculations consistent: changing `K` updates both, so the auto-builder never proposes a pair that the rule would then mark as unbalanced.

**Coverage:** artifact 1 covers both outcomes: data stored in variables and collections, and a value built by one function (`LoadComponentMetaAsync`) reused by another (`Handle`). Artifact 2 covers the "avoid duplication and keep the solution consistent" part of the description: one stored value reused across two classes in different layers (Application and Infrastructure).

### Apply and maintain control flow structures; `key`, `junior`

> **Description**: Apply control flow structures such as conditionals, loops, and branching logic to implement required behavior in assigned tasks. Maintain and update existing control flow to keep the code clear, correct, and aligned with changing requirements.
>
> **Outcomes**:
> - Implemented conditional and looping logic in assigned components;
> - Refactored existing control flow to remove redundant or unreachable branches;
> - Unit tests covering alternative execution paths passing successfully;

**Repo:** Pulse(server), plus one Pcbuilder artifact for loops.

1. **Registration handler**: [RegistrationHandler.cs:36-74](https://github.com/SS-Academy-5564/Server/blob/7899af2/Pulse.BL/Features/Auth/Registration/RegistrationHandler.cs#L36) (PR #22, Issue 28, squash commit `7899af2`).
   - Control flow: an early return when the email already exists, then a `try/catch` that creates the user and the member in one unit of work and turns a `DuplicateKeyException` (two sign-ups racing for the same email) into a conflict result.
2. **Refactor that removed redundant and unreachable branches**: commits [`eece296`](https://github.com/SS-Academy-5564/Server/commit/eece2969728f83715c5a7cbf576dd073d0016830) and [`22fd0d5`](https://github.com/SS-Academy-5564/Server/commit/22fd0d59089355da5df3299c3a26f381c439f624) on the PR #22 branch (`feature/28-implement-user-registration`).
   - [`eece296`](https://github.com/SS-Academy-5564/Server/commit/eece2969728f83715c5a7cbf576dd073d0016830): fixed an inverted check, [`if (!userExists)`](https://github.com/SS-Academy-5564/Server/blob/6f57f3bf5b7f79055edde50f7dba196a59aa2c83/Pulse.BL/Features/Auth/Registration/RegistrationHandler.cs#L37) → `if (userExists)`; the old check failed for *new* users. It also removed a role lookup and its [`if (userRole is null)` branch](https://github.com/SS-Academy-5564/Server/blob/6f57f3bf5b7f79055edde50f7dba196a59aa2c83/Pulse.BL/Features/Auth/Registration/RegistrationHandler.cs#L57-L62), because the role id became a seeded constant (`SeededIds.Roles.User`).
   - [`22fd0d5`](https://github.com/SS-Academy-5564/Server/commit/22fd0d59089355da5df3299c3a26f381c439f624): removed [`if (userId == Guid.Empty) return Result.Fail(...)`](https://github.com/SS-Academy-5564/Server/blob/0f3506bcacdcb0b06bb11cb486b343d1df7f599d/Pulse.BL/Feature/Auth/Registration/RegistrationHandler.cs#L49-L50). The id comes from [`INSERT ... OUTPUT INSERTED.Id`](https://github.com/SS-Academy-5564/Server/blob/0f3506bcacdcb0b06bb11cb486b343d1df7f599d/Pulse.DAL/Commands/Users/UserCommands.cs#L23), which either returns the new id or throws, so the branch could never run.
3. **Unit tests for each path**: [RegistrationHandlerTests.cs](https://github.com/SS-Academy-5564/Server/blob/7899af2/Pulse.Tests.Unit/Features/Auth/Registration/RegistrationHandlerTests.cs) (PR #22).
   - Tests: `Register_EmailAlreadyExists_ReturnsFailResult` (early return), `Register_DuplicateEmail_ReturnsConflictErrorAndMemberIsNotCreated` (`catch` branch) and `Register_ValidCommand_HashesPasswordAndCreatesUserAndMember` (success path).
   - Run at `7899af2`: **Passed 3 of 3.**
4. **Auto-builder backtracking (Pcbuilder)**: [BuildAssembler.cs:59-110](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/PcBuilds/PcBuilds.Infrastructure/AutoBuilder/BuildAssembler.cs#L59) (commit `32042bc`).
   - Loops: a `for` loop that adds up the reserve budget for the remaining slots, and a `foreach` over ranked candidates that recurses into the next slot and stops early on success or when the attempt limit is reached.

**Coverage:** artifacts 1 and 4 cover conditional and looping logic. Artifact 2 covers removing redundant and unreachable branches. Artifact 3 covers passing unit tests for the alternative paths.

### Handle exceptions using language capabilities; `key`, `junior`

> **Description**: Handle runtime errors by applying the language's built-in exception mechanisms within the assigned feature or component. Structure error handling so failures are detected, reported, and managed in a way that prevents crashes and keeps the functionality predictable.
>
> **Outcomes**:
> - Implemented structured exception handling in the updated component;
> - Added custom exception types for domain-specific errors;
> - Added tests covering expected and failure scenarios;

**Repo:** Pcbuilder

1. **Custom exception types**: [ValidationException.cs](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.SharedKernel/Exceptions/ValidationException.cs#L3) and [ConflictException.cs](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.SharedKernel/Exceptions/ConflictException.cs#L3), plus `NotFoundException` and `ForbiddenException` in the same folder (commit `9f5b4b8`).
   - What they are: domain errors in the shared kernel, so every module reports failures the same way. `ValidationException` carries the full list of error messages (`Errors`).
   - Where they are thrown: [ValidationBehavior.cs:34-35](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.SharedKernel/Behaviors/ValidationBehavior.cs#L34) throws `ValidationException` when any validator fails, and [RegisterCommandHandler.cs:40](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/Auth/Auth.Application/Handlers/RegisterCommandHandler.cs#L40) throws `ConflictException("Email is already taken.")`.
2. **Global exception middleware**: [GlobalExceptionHandlerMiddleware.cs:17-76](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Api/Middleware/GlobalExceptionHandlerMiddleware.cs#L17), registered at [Program.cs:201](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Api/Program.cs#L201) (commit `9f5b4b8`).
   - What it does: wraps every request in `try/catch` and maps each exception type to an HTTP status with a `switch`: validation → 400 with the error list, not found → 404, conflict → 409, forbidden → 403, unauthorized → 401. Anything else becomes a 500 with a generic message, so internals don't leak to the client.
   - It also reports the failures: handled cases are logged as warnings, and unexpected ones as errors.
3. **Tests for the expected and failure paths**: [ValidationBehaviorTests.cs:21-98](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Tests/SharedKernel/ValidationBehaviorTests.cs#L21) (commit `9f5b4b8`).
   - Expected paths: `Handle_WithNoValidators_CallsNext` and `Handle_WithValidInput_CallsNext`.
   - Failure paths: `Handle_WithInvalidInput_ThrowsValidationException` uses `Assert.ThrowsAsync<ValidationException>` and checks the message in `Errors`. `Handle_WithMultipleValidators_AggregatesErrors` checks that errors from every validator are collected into one exception.
   - Run on `master`: **Passed 4 of 4.**
4. **Message consumer that can't crash the host**: [ScrapeResultConsumer.cs:66-73](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Api/Services/ScrapeResultConsumer.cs#L66) (commit `d1b6c4c`).
   - What it does: a RabbitMQ handler for scrape results. A bad message is caught and logged, and `finally` always acknowledges it. One broken message can't stop the background service or block the queue.

**Coverage:** artifact 1 covers custom exception types. Artifacts 2 and 4 cover structured handling: one central place for requests, plus `try/catch/finally` in a background consumer. Artifact 3 covers tests for the expected and failure scenarios.

### Handle user interaction with events handlers; `junior`

> **Description**: Handle user interactions by implementing and updating event handlers that respond to actions such as clicks, input changes, or submissions. Ensure that events trigger the correct behavior, update the application state as required, and prevent unintended side effects within the assigned functionality.
>
> **Outcomes**:
> - Implemented event handlers connected to UI elements for assigned feature;
> - Updated component logic to reflect user-triggered state changes;
> - Added tests covering expected event-driven behavior;

**Repo:** Pulse(client), PR #49 (Issue 129, "edit monitor" panel).

1. **Form panel handlers**: [monitor-form-panel.component.ts:252-270](https://github.com/SS-Academy-5564/Client/blob/e1fc02e81e61568cbed0be28983890fc83851997/src/app/features/monitor/monitor-form-panel/monitor-form-panel.component.ts#L252), wired in [monitor-form-panel.component.html:43](https://github.com/SS-Academy-5564/Client/blob/e1fc02e81e61568cbed0be28983890fc83851997/src/app/features/monitor/monitor-form-panel/monitor-form-panel.component.html#L43) (commits `274fcf8`, `d87141e`).
   - Events: form submit (`(ngSubmit)="onSubmit()"`), the close buttons (`(click)="onClose()"`) and the Escape key (host binding `'(keydown.escape)': 'onClose()'`).
   - What it does: `onSubmit` ignores the event while a save is in flight, marks every field as touched if the form is invalid (so errors show), and otherwise emits the form value. `onClose` also ignores the event while saving. This prevents double submits and closing the panel mid-save.
2. **Edit panel submit and close**: [edit-monitor-panel.component.ts:81-129](https://github.com/SS-Academy-5564/Client/blob/e1fc02e81e61568cbed0be28983890fc83851997/src/app/features/monitor/edit-monitor/edit-monitor-panel.component.ts#L81) (commit `274fcf8`).
   - State: Angular signals `submitting` and `serverErrors`.
   - What it does: on submit it sets `submitting`, clears old errors and calls the update API. On success it resets `submitting` and emits `updated`. On error it resets `submitting` and puts the server's field errors (or a generic message) into `serverErrors`, which the form shows under the fields. `onClose` clears the errors before emitting `closed`.
3. **Event-driven tests**: [monitor-form-panel.component.spec.ts](https://github.com/SS-Academy-5564/Client/blob/e1fc02e81e61568cbed0be28983890fc83851997/src/app/features/monitor/monitor-form-panel/monitor-form-panel.component.spec.ts#L44) and [edit-monitor-panel.component.spec.ts](https://github.com/SS-Academy-5564/Client/blob/e1fc02e81e61568cbed0be28983890fc83851997/src/app/features/monitor/edit-monitor/edit-monitor-panel.component.spec.ts#L162) (commit `274fcf8`).
   - Form panel: "does not emit submitted when the form is invalid", "emits submitted with the form value when the form is valid", "does not close when a submission is in flight" and "emits closed when Escape key is pressed".
   - Edit panel: "calls updateMonitor and emits updated on successful submission", "sets serverErrors from the response body on a 400 error" and "clears state and emits closed when onClose is called".

**Coverage:** artifact 1 covers event handlers connected to UI elements (click, submit, keyboard). Artifact 2 covers state changes driven by those events. Artifact 3 covers tests of the expected event-driven behavior, including the guards against side effects.

### Reuse and encapsulate related data and behavior; `key`, `junior`

> **Description**: Group related data and behavior into cohesive units to reduce duplication and improve clarity within the assigned component. Refactor existing code to reuse common logic and expose clear interfaces that make the functionality easier to understand and extend.
>
> **Outcomes**:
> - Refactored component introducing encapsulated data structures;
> - Extracted shared logic into reusable modules;
> - Updated unit tests covering new encapsulated behavior;

**Repo:** Pulse(server)

1. **Unit of work refactor**: [UnitOfWork.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Common/Repository/UnitOfWork.cs#L6), [IDbSession.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Common/Repository/IDbSession.cs#L5) and [DbSessionAccessor.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Common/Repository/DbSessionAccessor.cs#L3) (PR #40, Issue 70, commit `8813934`).
   - Data and behavior grouped: the database connection, the transaction and the "committed" flag are now private fields of `UnitOfWork`, together with the behavior that uses them (commit, roll back if not committed, dispose).
   - Clear interfaces: it was split into `IUnitOfWork` for handlers (only `CommitAsync`) and `IDbSession` for repositories (connection and transaction). Handlers can no longer touch the connection or transaction directly. Repositories get the active session through `IDbSessionAccessor` instead of having it passed in as a parameter.
2. **Shared monitor validation rules**: [MonitorValidationRules.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Common/Validation/MonitorValidationRules.cs#L10) (PR #65, commit `ee91866`).
   - What it does: the rules for the name, URL, HTTP method, result path, status, polling interval and timeout fields moved out of `CreateMonitorRequestValidator` into one static class of FluentValidation extension methods (`ApplyUrlRules`, `ApplyPollingIntervalRules`, …).
   - Reuse: both `CreateMonitorRequestValidator` and the new `UpdateMonitorRequestValidator` call them, so create and update can't drift apart. The PR removed 48 duplicated lines from the create validator.
3. **Unit tests for the encapsulated behavior**: [UnitOfWorkTests.cs:25-100](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Common/Repository/UnitOfWorkTests.cs#L25) (PR #40).
   - Tests: commit, roll back when not committed, no rollback after commit, always dispose the transaction and connection, clear the ambient session on dispose, and throw if a unit of work is already active. Both the async and sync `Dispose` paths are covered.

**Coverage:** artifact 1 covers the refactored component with encapsulated data and clear interfaces. Artifact 2 covers shared logic extracted into a reusable module. Artifact 3 covers updated unit tests for the new encapsulated behavior.

### Use built-in iterators to traverse through different types of collections; `key`, `junior`

> **Description**: Use built-in iterators to traverse different types of collections when implementing feature logic or data processing tasks. Apply iteration construct appropriately to access and transform elements, reducing manual index management and improving code clarity and correctness.
>
> **Outcomes**:
> - Implemented collection traversal using built-in iterators;
> - Refactored manual loops to iterator-based logic;
> - Tests validating correct iteration behavior;

**Repo:** Pcbuilder

> **Note on the refactor outcome:** there was no manual-loop code to refactor here. These features were written with iterators (`foreach` and LINQ) from the start, so no index loops were introduced in the first place.

1. **RAM-to-motherboard rule**: [RamMotherboardRule.cs:32-86](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/PcBuilds/PcBuilds.Application/Compatibility/Rules/RamMotherboardRule.cs#L32) (commits `aa971d4`, `886fe99`).
   - Collection: the build's RAM kits (`ICollection<PcBuild_Ram>`), plus a `List<int>` of distinct frequencies.
   - What it does: a `foreach` walks every kit, skips missing data with `continue`, flags type or frequency mismatches, collects distinct frequencies and adds up the module count and total size across kits. Afterwards, `Issues.Any(...)` checks whether any critical problem was found.
2. **GPU power-connector rule**: [PowerSupplyGpuConnectorRule.cs:50-62](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/PcBuilds/PcBuilds.Application/Compatibility/Rules/PowerSupplyGpuConnectorRule.cs#L50) (commits `aa971d4`, `886fe99`).
   - Collections: the PSU's and GPU's connector lists, transformed into a list of projections and a `Dictionary<int, int>`.
   - What it does: `Select` projects the PSU connectors into a list with a remaining count. `GroupBy(c => c.Pins).ToDictionary(..., g => g.Sum(c => c.Quantity))` totals the GPU's required connectors per pin count. A `foreach` then walks the dictionary's key/value pairs to match each requirement.
3. **Validation pipeline**: [ValidationBehavior.cs:20-35](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.SharedKernel/Behaviors/ValidationBehavior.cs#L20) (commit `9f5b4b8`).
   - Collections: an `IEnumerable<IValidator<T>>` from DI, the array of results, and the nested error lists.
   - What it does: `Select` runs every validator, and `Task.WhenAll` waits for all of them. `SelectMany` flattens each result's errors into one list, and `Where` drops nulls.
4. **Tests that check iteration across several items**: [RamMotherboardRuleTests.cs:100-160](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Tests/Compatibility/RamMotherboardRuleTests.cs#L100) and [ValidationBehaviorTests.cs:81-98](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Tests/SharedKernel/ValidationBehaviorTests.cs#L81) (commit `9f5b4b8`).
   - `Check_TooManyModules_ReturnsWarning`: two 2-module kits on a 2-slot board. The warning only appears if the loop adds up modules across *both* kits.
   - `Check_DifferentFrequencies_ReturnsWarning`: two kits at 5600 and 4800 MHz. It checks that the loop collects both distinct frequencies.
   - `Handle_WithMultipleValidators_AggregatesErrors`: two failing validators. It checks that `SelectMany` collects the errors from *every* validator, not just the first.

**Coverage:** artifacts 1-3 cover traversal with built-in iterators over different collection types (a collection of entities, a grouped dictionary, an enumerable of services and nested lists). Artifact 4 covers tests that validate the iteration result. The refactor outcome doesn't apply, because the code used iterators from the start (see the note above).

### Create and use custom exceptions; `middle`

> **Description**: Design and implement custom exception types that represent specific error scenarios within the application domain. Replace generic error handling with these exceptions to make failure cases explicit and easier to understand. Structure exception usage consistently across modules to improve readability, traceability, and support for troubleshooting.
>
> **Outcomes**:
> - Implement custom exception classes integrated into modules;
> - Refactor existing error handling to use custom exceptions;
> - Unit tests covering custom exception scenarios;

**Repo:** Pcbuilder

1. **Custom exception classes integrated into the modules**: [NotFoundException.cs](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.SharedKernel/Exceptions/NotFoundException.cs), [ForbiddenException.cs](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.SharedKernel/Exceptions/ForbiddenException.cs), [ConflictException.cs](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.SharedKernel/Exceptions/ConflictException.cs) and [ValidationException.cs](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.SharedKernel/Exceptions/ValidationException.cs), mapped in [GlobalExceptionHandlerMiddleware.cs:46-54](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Api/Middleware/GlobalExceptionHandlerMiddleware.cs#L46) (commit `9f5b4b8`).
   - What they are: one exception per failure case (not found, forbidden, conflict, invalid input), placed in the shared kernel so every module (Auth, Components, PcBuilds) throws the same types. `ValidationException` also carries the list of error messages.
   - How they are used: modules throw them, for example `ConflictException("Email is already taken.")` in [RegisterCommandHandler.cs:40](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/Auth/Auth.Application/Handlers/RegisterCommandHandler.cs#L40). The middleware turns each type into one consistent HTTP response: 404, 403, 409 or 400 with the errors.
2. **Refactor from generic to custom exceptions**: commit [`9f5b4b8`](https://github.com/viktorpekhun/PcBuilder/commit/9f5b4b8f28ec19b50f59e9f6c45fca87c201c964) ("Changed architecture to modular monolyth").
   - Before: every controller action had its own `try/catch (Exception)`. Some returned `StatusCode(500, $"Internal server error: {ex.Message}")`, which leaked internal error text, for example [PcBuildController.cs:45-47](https://github.com/viktorpekhun/PcBuilder/blob/4968760a41d4d927a3d769f3f80aec8960c5d247/PcBuilderApi/Controllers/PcBuildController.cs#L45). "Not found" and "no access" were handled with ad-hoc returns: `NotFound(new { Message = "Build not found" })` and `Unauthorized() : Forbid()` ([PcBuildController.cs:153-158](https://github.com/viktorpekhun/PcBuilder/blob/4968760a41d4d927a3d769f3f80aec8960c5d247/PcBuilderApi/Controllers/PcBuildController.cs#L153)). Components used the generic `KeyNotFoundException` with its own `catch` ([ComponentController.cs:98](https://github.com/viktorpekhun/PcBuilder/blob/4968760a41d4d927a3d769f3f80aec8960c5d247/PcBuilderApi/Controllers/ComponentController.cs#L98)).
   - After: those blocks are gone. The code throws `NotFoundException("Build not found")` and `ForbiddenException("You do not have access to this build.")` ([PcBuildController.cs:88-99](https://github.com/viktorpekhun/PcBuilder/blob/9f5b4b8f28ec19b50f59e9f6c45fca87c201c964/PcBuilderApi/Controllers/PcBuildController.cs#L88)). The component handler throws `NotFoundException` instead of `KeyNotFoundException` ([GetComponentByIdHandler.cs:57](https://github.com/viktorpekhun/PcBuilder/blob/9f5b4b8f28ec19b50f59e9f6c45fca87c201c964/Modules/Components/Components.Application/Handlers/GetComponentByIdHandler.cs#L57)). The single middleware handles them all.
3. **Unit tests for the custom exception**: [ValidationBehaviorTests.cs:49-98](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Tests/SharedKernel/ValidationBehaviorTests.cs#L49) (commit `9f5b4b8`).
   - `Handle_WithInvalidInput_ThrowsValidationException` asserts `ThrowsAsync<ValidationException>` and checks the message in its `Errors` list. `Handle_WithMultipleValidators_AggregatesErrors` checks that one `ValidationException` carries the errors from every validator.

**Coverage:** artifact 1 covers the custom exception classes integrated into the modules. Artifact 2 covers the refactor away from generic handling. Artifact 3 covers unit tests for a custom exception.

> **If asked:** a later step (`9b2eba2`, `b7f329e`) moved *business* errors such as "not found" to a `Result<T>` return type, so `NotFoundException` and `ForbiddenException` no longer have throw sites. `ValidationException` and `ConflictException` are still thrown, and the middleware still maps all four. Present it as "introduced custom exceptions, then moved expected business errors to a Result pattern".

---

## Software - Libraries Integration

### Generate documentation through tools or libraries; `key`, `middle`

> **Description**: Generate and maintain documentation using available tools or libraries to reflect the current structure and usage of the codebase. Decide how to structure the documentation content so it clearly explains public interfaces, the configuration options, and expected behaviors. Keep documentation aligned with code changes to support onboarding, integration, and long-term maintainability.
>
> **Outcomes**:
> - Configured automated documentation generation within the codebase;
> - Added structured documentation comments to public modules and interfaces;
> - Updated documentation outputs reflecting recent code changes;

**Repo:** Pcbuilder

1. **Automated API docs with Swagger (Swashbuckle)**: [Program.cs:130-148](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Api/Program.cs#L130) and [Program.cs:189-196](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Api/Program.cs#L189) (commit `2a3dc40`, later edits `2cd1ce3`, `2d803c8`).
   - What it does: `AddSwaggerGen` generates the OpenAPI document from the controllers on every build, with a title, version and description. It adds a JWT security definition, so Swagger UI shows which endpoints need a token and lets you call them with one. `UseSwagger` and `UseSwaggerUI` serve the spec and an interactive page in Development.
2. **Structured XML doc comments on public interfaces**: [IComponentCompatibilityFilter.cs:5-39](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/PcBuilds/PcBuilds.Application/Compatibility/PreFilter/IComponentCompatibilityFilter.cs#L5) (commit `32042bc`).
   - What it documents: the interface-level `<summary>` explains the contract (pure, composable, SQL-translatable filters) and the expected behavior when data is missing ("returns `q.Where(_ => false)` rather than silently passing the full pool through"). Each method has a `<summary>` saying what it filters by. The same commit adds summaries to the other auto-builder and compatibility types (`BuildCompatibilityReport`, `CompatibilityResult`, `SlotKind`, `BudgetReserveCalculator`, …).
3. **README rewritten to match the current codebase**: [README.md](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/README.md) (commit `6c4d5d5` "chore: update readme", +210 lines and 13 screenshots in `docs/screenshots/`).
   - What it covers: features, tech stack, architecture (the modular monolith, request flow, and the auto-builder and compatibility engine), and getting started (Docker Compose with service ports, running the backend and frontend locally, database migrations). It was written after the architecture change and the auto-builder, so it documents the code as it is now.

**Coverage:** artifact 1 covers configured automated documentation generation. Artifact 2 covers structured doc comments on public interfaces. Artifact 3 covers updated documentation outputs that reflect recent code changes.

> **Known weak spot:** the XML comments are not fed into Swagger yet (no `<GenerateDocumentationFile>` or `IncludeXmlComments`), so the generated API page doesn't show them. Turning that on is a two-line change, and it would make artifact 1 much stronger if a reviewer asks.

### Simplify database management using libraries; `key`, `middle`

> **Description**: Design and employ library-based abstractions to simplify how the application draws its databases. Analyze existing data access patterns, choose appropriate library capabilities, and structure usage to reduce repetitive code and configuration. Own the approach for organizing database interactions so that data operations are clear, more consistent, and easier to evolve.
>
> **Outcomes**:
> - Integrated data access library into application code;
> - Refactored data access modules to use standardized abstractions;
> - Design note describing chosen database interaction approach;

**Repo:** Pcbuilder, plus the design note from Pulse(server).

1. **EF Core integrated into the application**: [DependencyInjection.cs:11-24](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Persistence/DependencyInjection.cs#L11) and [ApplicationDbContext.cs:66-70](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Persistence/Data/ApplicationDbContext.cs#L66) (EF Core first added in `2a3dc40`; the current registration is from `9f5b4b8` and `71fee07`).
   - What it does: one `AddPersistence` extension registers the `ApplicationDbContext` on SQL Server, with automatic retry on transient connection errors (5 retries, up to 10 s apart). It also exposes the context to the modules through the `IApplicationDbContext` interface.
2. **Refactored data access onto standard abstractions** (two commits):
   - [`9f5b4b8`](https://github.com/viktorpekhun/PcBuilder/commit/9f5b4b8f28ec19b50f59e9f6c45fca87c201c964) (PR #19): deleted the hand-written generic `Repository`/`UnitOfWork` layer (`Repository.cs` −130 lines, `UnitOfWork.cs` −34, plus both interfaces). Handlers now use [`IApplicationDbContext`](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.SharedKernel/Persistence/IApplicationDbContext.cs) directly: `Set<T>()`, `Remove` and `SaveChangesAsync`. EF Core's `DbSet` already is a repository and `SaveChangesAsync` already is a unit of work, so the extra layer only duplicated them. The interface is now used in 72 files.
   - [`aa9737d`](https://github.com/viktorpekhun/PcBuilder/commit/aa9737d) "Reconfigured FluentAPI" (59 files, +871/−540): moved the mapping out of data annotations and about 280 lines of inline `OnModelCreating` into one `IEntityTypeConfiguration<T>` class per entity, for example [CpuConfiguration.cs](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Persistence/Data/EntitiesConfigurations/CpuConfiguration.cs#L7). They load with a single `ApplyConfigurationsFromAssembly` call, so a new entity needs no extra wiring.
3. **Design note (Pulse(server))**: the [PR #40 description](https://github.com/SS-Academy-5564/Server/pull/40) (Issue 70, "Improve UnitOfWork implementation"), written by you.
   - What it explains: why the data layer moved to `DbConnection`/`DbTransaction` (true async commit and rollback), the configurable isolation level, why rollback on dispose is guarded, and the split into a handler-facing `IUnitOfWork` and a repository-facing `IDbSession`. It also explains the ambient session pattern (`IDbSessionAccessor`), which keeps connections and transactions out of the handlers, and it ends with a definition-of-done checklist.

**Coverage:** artifact 1 covers integrating the data access library. Artifact 2 covers the refactor to standardized abstractions. Artifact 3 covers a design note describing the chosen database interaction approach.

> **Optional upgrade:** Pcbuilder has no design note of its own (the PR #19 description is empty). A short `docs/data-access.md` explaining "`IApplicationDbContext` instead of a repository layer, plus one configuration class per entity" would let this competency rest on Pcbuilder alone.

### Validate data with tools and libraries; `middle`

> **Description**: Design and implement data validation logic using appropriate tools and libraries to enforce input constraints and business rules. Analyze validation requirements, choose suitable approaches, and integrate them into the application flow to prevent incorrect or inconsistent data from propagating. Evaluate validation coverage and edge cases to ensure data integrity across defined boundaries.
>
> **Outcomes**:
> - Implemented validation rules integrated into application modules;
> - Refactored data models to enforce structured constraints;
> - Automated tests covering validation scenarios and edge cases;

**Repo:** Todo, plus one Pulse(server) artifact for a database constraint backed by a custom exception.

1. **FluentValidation rules wired into the request pipeline (Todo)**: [DependencyInjection.cs:15-21](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/DependencyInjection.cs#L15), [ValidationBehaviour.cs:11-41](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Common/Behaviours/ValidationBehaviour.cs#L11) and [GlobalExceptionHandler.cs:14-29](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Api/Middleware/GlobalExceptionHandler.cs#L14) (commit `2003af9`).
   - What it does: every validator in the assembly is registered automatically, and a MediatR pipeline behavior runs them before each handler. Failures are grouped by field and returned as a 400 `ValidationProblemDetails`, so invalid data never reaches the business logic.
   - Example rules:
     - [AddToDoItemCommandValidator.cs:10-26](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Todos/Validators/AddToDoItemCommandValidator.cs#L10) (`2003af9`, `7b45168`): title required and at most 100 characters, description at most 500, due date not in the past (only when set), status must be a valid enum value, and no empty tag ids.
     - [RegisterCommandValidator.cs:10-20](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Application/Features/Auth/Validators/RegisterCommandValidator.cs#L10) (`4c65e6b`): email required, at most 100 characters and in a valid format. The password must be 8+ characters, with an uppercase letter, a lowercase letter and a digit.
2. **Data models updated to enforce the same constraints in the database (Todo)**: [UserConfiguration.cs:14-25](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Configurations/UserConfiguration.cs#L14), [TagConfiguration.cs:12-23](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Configurations/TagConfiguration.cs#L12) and [ToDoItemConfiguration.cs:13-19](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/backend/ToDoList.Infrastructure/Persistence/Configurations/ToDoItemConfiguration.cs#L13) (commit `4c65e6b`, `MakeToDoGroupIdNullable` change in `8bad369`).
   - What it does: EF Core configurations make the database enforce the rules even if the API is bypassed: required columns, max lengths that match the validators (title 100, description 500, email 100), a **unique index on email**, and foreign keys with explicit delete behavior (`Restrict` for a tag's owner). When groups became optional, the model and validator were changed together (`8bad369`).
3. **Validation tests with edge cases (Todo)**: [AddToDoItemCommandValidatorTests.cs](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Todos/Validators/AddToDoItemCommandValidatorTests.cs#L18) and [RegisterCommandValidatorTests.cs:21-56](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Auth/Validators/RegisterCommandValidatorTests.cs#L21) (commit `6938151` and others).
   - Edge cases: `[Theory]` with `""`, `" "` and `null` titles and emails, a 101-character title (`new string('A', 101)`), a due date in the past and an empty tag GUID. Each test asserts the exact error message with FluentValidation's `TestValidate`/`ShouldHaveValidationErrorFor`.
4. **Unique-email constraint with a custom exception (Pulse(server))**: [007_AddUsersEmailConstraint.sql](https://github.com/SS-Academy-5564/Server/blob/7899af2/Pulse.DAL/Scripts/Tables/007_AddUsersEmailConstraint.sql), [DuplicateKeyException.cs](https://github.com/SS-Academy-5564/Server/blob/7899af2/Pulse.DAL/Exceptions/DuplicateKeyException.cs) and [UserCommands.cs:14-26](https://github.com/SS-Academy-5564/Server/blob/7899af2/Pulse.DAL/Commands/Users/UserCommands.cs#L14) (PR #22, commit `7899af2`).
   - What it does: a pre-check in the handler can't stop two sign-ups racing with the same email, so the database enforces it with a `UNIQUE` constraint. The data layer catches only SQL Server's unique-key errors (`when (ex.Number is 2627 or 2601)`) and rethrows them as the custom `DuplicateKeyException("Email")`. The handler turns that into a 409 conflict. A unit test (`Register_DuplicateEmail_ReturnsConflictErrorAndMemberIsNotCreated`) covers this path.

**Coverage:** artifact 1 covers validation rules integrated into the application modules. Artifacts 2 and 4 cover data models that enforce structured constraints, with 4 showing a database-level business rule translated through a custom exception. Artifact 3 (plus the test in 4) covers automated tests for validation scenarios and edge cases.

> **If asked:** one Todo validator test (`UpdateToDoItemCommandValidatorTests.Should_HaveError_WhenToDoGroupIdIsEmpty`) is stale since `8bad369` made the group optional. It's not cited here, but fixing its expectation would make the suite fully green.

---

## Software - Development Environment

### Manage environments using built-in operating system tools; `key`, `trainee`

> **Description**: Set up and manage development environments using built-in operating system tools based on the requirements of the assigned task. Configure system settings, environment variables, and local resources so the application runs correctly and consistently during development.
>
> **Outcomes**:
> - Shell scripts configuring environment variables;
> - Configuration files updated for local development setup;

**Repo:** Event-book (Smart-Event-Booking), PR #42 "Feature/27 implement cicd" (commit `50b4429`).

1. **Shell script that injects an environment variable at container start**: [docker-entrypoint.sh](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/client/docker-entrypoint.sh), with [config.json.template](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/client/config.json.template) and the [Dockerfile](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/client/Dockerfile#L12) lines that install `gettext` and set the script as the `ENTRYPOINT` (lines 12-25).
   - What it does: a POSIX `sh` script runs `envsubst '${API_BASE_URL}'` to write the `API_BASE_URL` environment variable into the Angular app's `assets/config.json`, then `exec`s nginx. The same built client image can point at any API by changing one environment variable, with no rebuild. The Dockerfile also strips Windows line endings (`sed -i 's/\r//'`) and makes the script executable (`chmod +x`), so it runs on Linux even when edited on Windows.
2. **Configuration files for local development**:
   - [docker-compose.yml](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/docker-compose.yml) (49 of 50 lines yours): starts SQL Server, the API and the client locally. The API reads its settings from `.env` (`env_file`) and overrides `Database__Server=db` for the container network. The client gets `API_BASE_URL=http://localhost:5270`. The SA password comes from `${Database__Password}`, and a `sqlcmd` health check makes the API wait until the database is ready.
   - [public/assets/config.json](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/client/public/assets/config.json): the default config for running `ng serve` locally (`https://localhost:7134`).
   - [.nvmrc](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/client/.nvmrc): pins Node 24 for the client, so `nvm use` picks the right version.
   - [.env.example](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/.env.example#L7) (lines 7-8, commit `a94cadb`, PR #21): added the `AdminSettings__Email` and `AdminSettings__Password` variables that the admin seeder needs, so new developers know to set them.

**Coverage:** artifact 1 covers a shell script that configures environment variables. Artifact 2 covers configuration files updated for local development.

### Manage project dependencies with package managers; `key`, `junior`

> **Description**: Manage project dependencies using package managers to add, update, and remove libraries required for assigned features or fixes. Resolve version conflicts and ensure compatibility between dependencies and existing codebase. Keep dependency definitions consistent and up-to-date to prevent build or runtime issues.
>
> **Outcomes**:
> - Updated dependency configuration with required libraries;
> - Resolved version conflicts and adjusted dependency constraints in codebase;
> - Regenerated lock file reflecting consistent dependency tree;

**Repo:** Pulse(server), PR #49 (Issue 82, "Azure Deployment Setup", squash `12a783a`), plus one Pcbuilder artifact for the lock file (Pulse(server) doesn't use NuGet lock files).

1. **Added a required library**: [`ad8bca6`](https://github.com/SS-Academy-5564/Server/commit/ad8bca6) "install designated package for Active Directory Managed Identity to work", in [Pulse.DAL.csproj:7](https://github.com/SS-Academy-5564/Server/blob/12a783a74f984d7fd5f501c2a92ae4f1f0fb7ace/Pulse.DAL/Pulse.DAL.csproj#L7).
   - What it does: adds `Microsoft.Data.SqlClient.Extensions.Azure` 7.0.2. With SqlClient 7, Azure AD / Managed Identity authentication moved into this separate package. Without it, the app couldn't sign in to Azure SQL with its managed identity.
2. **Resolved the version conflict it caused**: [`ea2956b`](https://github.com/SS-Academy-5564/Server/commit/ea2956b) "fix package versions mismatch", in [Pulse.DAL.csproj:6](https://github.com/SS-Academy-5564/Server/blob/12a783a74f984d7fd5f501c2a92ae4f1f0fb7ace/Pulse.DAL/Pulse.DAL.csproj#L6).
   - What it does: the new extension needs `Microsoft.Data.SqlClient` 7.0.2, but the project pinned 7.0.0, so NuGet reported a package downgrade. Bumping the direct reference to 7.0.2 aligned both packages on the same version.
3. **Removed a package and replaced it with the framework reference**: [`204a543`](https://github.com/SS-Academy-5564/Server/commit/204a543) "add http health endpoint for worker so it won't shut down in azure", in [Pulse.Worker.csproj:11](https://github.com/SS-Academy-5564/Server/blob/12a783a74f984d7fd5f501c2a92ae4f1f0fb7ace/Pulse.Worker/Pulse.Worker.csproj#L11).
   - What it does: the background worker needed a small HTTP health endpoint to stay alive on Azure. Instead of adding web packages on top, it removed the `Microsoft.Extensions.Hosting` 10.0.5 package and switched to `<FrameworkReference Include="Microsoft.AspNetCore.App" />`. That already includes hosting, so there's no duplicate or mismatched version.
4. **Lock file regenerated with new libraries (Pcbuilder)**: [`38837d5`](https://github.com/viktorpekhun/PcBuilder/commit/38837d5) "finish localization", in [frontend/package.json:18-23](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/frontend/package.json#L18).
   - What it does: adds `i18next`, `i18next-browser-languagedetector` and `react-i18next` with npm, and commits the regenerated `package-lock.json` (+97/−16) in the same commit. Every install (and `npm ci` in Docker) resolves exactly the same dependency tree.

**Coverage:** artifacts 1 and 3 cover updating the dependency configuration (adding a required library, and removing one in favor of the framework reference). Artifact 2 covers resolving a version conflict. Artifact 4 covers a regenerated lock file that reflects the dependency tree.

### Debug applications using debugging tools and techniques; `key`, `junior`

> **Description**: Investigate application issues by reproducing defects, analyzing the execution flow, and identifying the root cause within the assigned component. Apply appropriate debugging techniques to fix the problem and verify that the solution resolves the issue without introducing regressions.
>
> **Outcomes**:
> - Fixed defect in application module code;
> - Added targeted logging and validation checks;
> - Test case reproducing and verifying the fix;

**Repo:** Pcbuilder. The test outcome will be covered with the work repo.

1. **Wrong PSU recommendation from missing GPU wattage, traced to the scraped data**: commit [`baebe02`](https://github.com/viktorpekhun/PcBuilder/commit/baebe02) "Some fixes", in [RequiredPowerSupplyRule.cs:33](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/PcBuilds/PcBuilds.Application/Compatibility/Rules/RequiredPowerSupplyRule.cs#L33) and [DataCorrectionService.cs](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/Scraping/Scraping.Infrastructure/Services/DataCorrectionService.cs).
   - The defect: the power-supply rule added `(int)gpu.Wattage` unconditionally. Some scraped GPUs had a null or 0 wattage, so the rule either threw or under-counted the build's power draw and accepted a PSU that was too weak.
   - The fix in the rule: a validation check uses the wattage only if it's set and positive. Otherwise it falls back to the GPU's recommended PSU size (`PsuReccomended * 0.45`), and if both are missing the GPU adds nothing instead of crashing.
   - The root cause: the bad input came from the data correction step. Its lookup for a missing wattage used `FirstOrDefault`, which could pick another null-wattage card of the same model. It now takes only cards with a known wattage (`Where(... && Wattage != null).MinBy(...)`). A new pass back-fills `PsuReccomended` from other GPUs of the same model, so fewer cards reach the rule with missing data.
2. **Lost price offers for duplicate-named components, fixed with guards and logging**: commit [`9c13fd0`](https://github.com/viktorpekhun/PcBuilder/commit/9c13fd0) "fix: fixed scraping", in [ScraperService.cs](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/Scraping/Scraping.Infrastructure/Services/ScraperService.cs) (+45 lines).
   - The defect: when a scrape returned the same component under a different id (same name), the save loop kept only the first one, by name. The offers for the duplicate still pointed at the id that was never saved, so those prices were lost or failed to save.
   - The fix: before saving, it builds a "keeper id" per name (preferring the component already in the database) and remaps every offer from a duplicate's id to the keeper's id. Validation checks skip entries with an empty name or a missing `Guid` id. Targeted logging (`"Merged {Count} duplicate-named components for {Type}"`) records how many duplicates were merged on each run, so the fix can be confirmed in the logs.

**Coverage:** artifacts 1 and 2 cover fixed defects in module code (both with root-cause analysis) and added validation checks. Artifact 2 also adds targeted logging. The test that reproduces a fix will come from the work repo.

### Containerize application for simplified distribution; `middle`

> **Description**: Containerize the application to package in its runtime, dependencies, and configuration into a portable unit for distribution. Define the container structure and runtime boundaries so the application runs consistently across different environments. Validate that containerized application starts, executes core flows, and can be shared for testing or deployment without additional local setup.
>
> **Outcomes**:
> - Container configuration files added to repository;
> - Application builds and runs successfully in container;
> - Startup and environment configuration adapted for container runtime;

**Repo:** Pcbuilder

1. **Dockerfiles and compose added to the repository**: [backend/PcBuilder.Api/Dockerfile](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Api/Dockerfile#L1-L39), [frontend/Dockerfile](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/frontend/Dockerfile#L1-L34), [docker-compose.yml](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/docker-compose.yml) and [.dockerignore](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/.dockerignore#L1-L22) (commits `d1b6c4c`, `76a57ea`, `7c33c44`, `aeb5200`). The worker and text-moderation services follow the same pattern.
   - API image: a multi-stage build. The `sdk` stage copies only the `.csproj` files and runs `dotnet restore` before copying the source, so the restore layer is cached between builds. The small `aspnet` runtime stage contains only the published output.
   - Frontend image: `node:20-alpine` runs `npm ci` and the build, then `nginx:alpine` serves the static files, with a `HEALTHCHECK`.
   - `.dockerignore` keeps `bin`, `obj`, `node_modules` and `.env*` out of the build context. `docker-compose.yml` starts SQL Server, RabbitMQ, Azurite, the API, the scraper worker and the frontend with one command.
2. **Images build and run in CI/CD**: [.github/workflows/deploy.yml:23-81](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/.github/workflows/deploy.yml#L23-L81) (commits `7c33c44`, `dc31341`).
   - What it does: on each merge, a matrix job builds the api, scraper and frontend images, tags each with the git SHA and `latest`, pushes them to Azure Container Registry and rolls the Azure Container Apps to the new tag. The recent Deploy runs (PRs #39-#42) all finished successfully, so the images build and start in a real environment.
3. **Startup and configuration adapted for containers**: [Program.cs:87-88](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Api/Program.cs#L87-L88), [Program.cs:214](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Api/Program.cs#L214) and [frontend/Dockerfile:15-27](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/frontend/Dockerfile#L15-L27) with [nginx.conf.template](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/frontend/nginx.conf.template#L23).
   - Health: `AddHealthChecks().AddSqlServer(...)` and `MapHealthChecks("/health")` give the platform an endpoint to check that the API and its database connection are up.
   - Environment-driven config: connection strings and the RabbitMQ host come from environment variables (`ConnectionStrings__…`, `RabbitMq__HostName`). In the frontend, nginx's template feature fills in `API_UPSTREAM` (default `http://api:8080`, the compose service name) at container start. The filter is limited to that variable, so nginx's own `$host` and `$http_upgrade` aren't touched. The same image works locally in compose and in Azure.
   - Migrations run as a separate `migrate-db` job in the pipeline, not inside the API container, so several replicas can start without racing to migrate.

**Coverage:** artifact 1 covers container configuration files added to the repository. Artifact 2 covers the application building and running in containers. Artifact 3 covers startup and environment configuration adapted for the container runtime.

---

## Software - Framework Implementation

### Manage applications with framework command line interfaces; `key`, `trainee`

> **Description**: Use framework command line interfaces to create, run, and update application components based on the assigned task. Execute common commands to manage configuration, build processes, and local application lifecycle following team conventions.
>
> **Outcomes**:
> - Updated project configuration via CLI commands;
> - Generated and modified application files;

**Repo:** Pcbuilder

1. **New service scaffolded and added to the solution with the .NET CLI**: commit [`d1b6c4c`](https://github.com/viktorpekhun/PcBuilder/commit/d1b6c4c) "Separated scraping to worker service and added rabbitmq", with [PcBuilder.ScraperWorker.csproj](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.ScraperWorker/PcBuilder.ScraperWorker.csproj#L7) and `backend.sln` (+28 lines).
   - Commands: `dotnet new worker` created the worker project. The `UserSecretsId` value `dotnet-PcBuilder.ScraperWorker-<guid>` is the format that template writes. `dotnet new classlib` created `PcBuilder.Contracts` for the shared message types, and `dotnet sln add` registered both projects in `backend.sln`.
   - Configuration: user secrets were set up for the API and the worker (`UserSecretsId` in [PcBuilder.Api.csproj:7](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Api/PcBuilder.Api.csproj#L7)), so local connection strings and keys stay out of `appsettings`. Packages were added with `dotnet add package` (RabbitMQ client, hosting).
2. **Database migrations generated with `dotnet ef`**: [Migrations/](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Persistence/Migrations) (24 migrations plus the model snapshot), for example commit [`4d69654`](https://github.com/viktorpekhun/PcBuilder/commit/4d69654).
   - What was generated: `dotnet ef migrations add AddRolesGoogleAuthEmailVerification` produced the timestamped migration (+166 lines), its `Designer.cs` and an updated `ApplicationDbContextModelSnapshot`. They're committed together with the entity and configuration changes they come from (`Role.cs`, `User.cs`, `RoleConfiguration.cs`, `UserConfiguration.cs`). Later features follow the same pattern, for example `AddPcBuildPhotoUrl` (`19eed93`) and `AddUserPreferredLanguage` (`38837d5`).
3. **CLI commands used in the build and release lifecycle**: [deploy.yml:121-126](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/.github/workflows/deploy.yml#L121) (commit `7c33c44`), [ci.yml:25](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/.github/workflows/ci.yml#L25) and the README "Database migrations" section ([README.md:170-191](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/README.md#L170), commit `6c4d5d5`).
   - What it does: the pipeline applies migrations to Azure SQL with `dotnet ef database update --project … --startup-project … --connection …`, and CI runs `dotnet restore`, `npm run lint` and `npm run build`. The README documents the same `dotnet ef migrations add` / `database update` and `npm` commands as the team's local workflow.

**Coverage:** artifact 1 covers updating project configuration through CLI commands (`dotnet new`, `dotnet sln add`, user secrets). Artifact 2 covers generated application files. Artifact 3 shows the same CLI driving the build and release lifecycle.

### Apply security practices and approaches to protect the application with framework; `key`, `junior`

> **Description**: Apply built-in security practices provided by the framework to protect application components based on defined requirements. Configure authentication, authorization, input validation, and data protection mechanisms to prevent common vulnerabilities. Review and update existing code to address identified security gaps and ensure the application handles sensitive data safely.
>
> **Outcomes**:
> - Implemented authentication and authorization configuration in application code;
> - Added input validation and data protection logic to relevant modules;
> - Updated existing components to address identified security vulnerabilities;

**Repo:** Pcbuilder, plus one Pulse(server) artifact for hardening existing code.

1. **JWT authentication and role/ownership authorization (Pcbuilder)**: [Program.cs:152-180](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Api/Program.cs#L152) (commits `2cd1ce3`, `4d69654`, `2e73e3d`), [AdminController.cs:16](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Api/Controllers/AdminController.cs#L16) and [DeleteBuildCommandHandler.cs:27](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/PcBuilds/PcBuilds.Application/Handlers/DeleteBuildCommandHandler.cs#L27).
   - Authentication: ASP.NET Core JWT bearer validates the signing key and lifetime with `ClockSkew = TimeSpan.Zero`, so expired tokens are rejected immediately. Roles are read from the token. For SignalR, the token is accepted from the query string only on `/hubs` paths.
   - Authorization: `[Authorize(Roles = "Admin")]` on the admin controller, `[Authorize]` on user endpoints, and ownership checks that return 403 when a user acts on someone else's build, photo, price alert or comment. Admins can't change their own role or delete themselves.
2. **Input validation and data protection (Pcbuilder)**: [RegisterCommandHandler.cs:43](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/Auth/Auth.Application/Handlers/RegisterCommandHandler.cs#L43), [ResetPasswordCommandHandler.cs:28-41](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/Auth/Auth.Application/Handlers/ResetPasswordCommandHandler.cs#L28), [Program.cs:102-128](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Api/Program.cs#L102) and [PcBuildController.cs:257-267](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Api/Controllers/PcBuildController.cs#L257) (commits `9f5b4b8`, `9b2eba2`, `3eee7fe`).
   - Credentials: passwords are hashed with BCrypt. Login returns the same "Invalid email or password" for an unknown email and a wrong password, so attackers can't find out which emails exist. Reset tokens expire and work only once, and email verification tokens expire after 24 hours.
   - Abuse and input: fixed-window rate limiters (limits from config, 429 when exceeded), a CORS allow-list from config, and FluentValidation with a password-complexity policy. Uploads are checked for empty files, size (10 MB / 5 MB) and type (jpeg, png and webp only), then re-encoded to WebP so nothing else in the file is kept.
3. **Production database access hardened (Pulse(server))**: commit [`2956b9b`](https://github.com/SS-Academy-5564/Server/commit/2956b9b) "separate migration strings to ensure safety in production env" (PR #49, Issue 82), in [Program.cs:45-57](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Program.cs#L45).
   - The gap: the API ran its database migrations at startup with its normal `DefaultConnection`, so the identity used to serve requests also needed rights to change the schema.
   - The update: migrations now use a separate `MigrationConnection` with the privileged account, and the running app uses a least-privilege connection. Outside Development, startup fails if `MigrationConnection` is missing instead of silently falling back to the app connection. In the same PR, CORS origins moved from hardcoded values to per-environment config (`3787ae5`), and the Azure SQL connection switched to managed identity (`ad8bca6`), so no database password is stored.

**Coverage:** artifact 1 covers authentication and authorization configuration. Artifact 2 covers input validation and data protection. Artifact 3 covers updating an existing component to close a security gap (least privilege in production).

> **⚠️ Fix before the review (Pcbuilder):**
> - **Build update has no ownership check.** [UpdateBuildCommand](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/PcBuilds/PcBuilds.Application/Commands/UpdateBuildCommand.cs) doesn't carry the caller's user id, and [UpdateBuildCommandHandler.cs:22-36](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/PcBuilds/PcBuilds.Application/Handlers/UpdateBuildCommandHandler.cs#L22) loads the build by id only, so any logged-in user can edit (or publish) anyone's build through `PUT /update/{id}`. Add `UserId` to the command (`GetUserId()` in the controller) and return 403 when `pcBuild.UserId != request.UserId`, like the delete handler. With a test, this becomes a strong "fixed identified vulnerability" artifact on its own.
> - **Two protections are commented out:** `//[EnableRateLimiting("auth")]` on [AuthController.cs:14](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Api/Controllers/AuthController.cs#L14) and `//[Authorize(Roles = "Admin")]` on [ScraperController.cs:16](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Api/Controllers/ScraperController.cs#L16). Re-enable both.

### Use framework capabilities to implement basic navigation; `key`, `junior`

> **Description**: Use framework capabilities to implement basic navigation flows based on defined requirements, configure routes, and link views so users can move between screens consistently and without errors.
>
> **Outcomes**:
> - Navigation structure implemented in application code;
> - Routing configuration added for defined views;
> - Basic navigation tests covering main flows;

**Repo:** Todo (Angular frontend)

1. **Routing configuration for the app's views**: [app.routes.ts:5-26](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/app.routes.ts#L5) (commits `daf7ca7`, `699b806`).
   - What it does: the to-do screen sits under a shared `LayoutComponent` (sidebar and top bar) protected by `canActivate: [authGuard]`. Login and register are separate public routes. All three pages are lazy-loaded with `loadComponent`, so each page's code downloads only when the user opens it.
2. **Navigation structure: guard, redirects and links**: [auth.guard.ts:5-13](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/auth.guard.ts#L5), [auth.service.ts](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/auth.service.ts), [layout.component.html:6](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/core/layout/layout.component.html#L6), [login.component.html:61](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/login/login.component.html#L61) and [sidebar.component.html:19](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/core/sidebar/sidebar.component.html#L19) (commits `699b806`, `8bad369`, `9e78d47`).
   - Guard: unauthenticated users are sent to `/login` with a `UrlTree` (`router.createUrlTree(['/login'])`) instead of an imperative redirect, so the router handles it as a proper navigation.
   - Flow in code: after login, register or a token refresh the service navigates to `/todos`. After logout it navigates to `/login`, and since `9e78d47` it does so even if the logout request fails, so the user is never stuck on a protected page.
   - Linked views: a nested `<router-outlet>` in the layout, and `routerLink`s between login and register and to `/todos` from the sidebar.
3. **Navigation tests for the main flows**: [auth.guard.spec.ts:15-51](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/auth.guard.spec.ts#L15) and [auth.service.spec.ts:72-108](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/auth.service.spec.ts#L72) (commit `8bad369`).
   - Guard: "should return true" for a signed-in user, and "should return a UrlTree redirecting to /login" for a guest (checked with `router.serializeUrl(...)`).
   - Service: "should navigate to /todos after login", "should navigate to /todos after register" and "should POST to /api/auth/logout, clear token, and navigate to /login". Each spies on `router.navigate` and checks the target.

**Coverage:** artifact 1 covers routing configuration for the defined views. Artifact 2 covers the navigation structure in code (guard, programmatic navigation and links). Artifact 3 covers tests for the main navigation flows: access control, sign in, sign up and sign out.

### Extend basic server capabilities with middleware; `key`, `middle`

> **Description**: Extend server request handling by adding middleware components that introduce cross-cutting behaviors such as validation, logging, or authorization. Design and integrate middleware into the request processing pipeline, deciding how it interacts with existing handlers and execution order. Ensure the added behavior is consistent, testable, and does not break existing endpoints.
>
> **Outcomes**:
> - Middleware component integrated into request pipeline;
> - Updated server configuration registering new middleware;
> - Automated tests covering middleware behavior and edge cases;

**Repo:** Pcbuilder

1. **Custom exception-handling middleware**: [GlobalExceptionHandlerMiddleware.cs:17-76](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Api/Middleware/GlobalExceptionHandlerMiddleware.cs#L17) (commit `9f5b4b8`).
   - What it does: a conventional ASP.NET Core middleware (`RequestDelegate _next`, `InvokeAsync`) that wraps the rest of the pipeline in `try/catch`. It turns exceptions into consistent JSON responses for every endpoint (400 with the validation errors, 404, 409, 403, 401, or a masked 500) and logs handled cases as warnings and unexpected ones as errors. Controllers don't need their own `try/catch`.
2. **Pipeline registration and ordering**: [Program.cs:199-216](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Api/Program.cs#L199) (`UseMiddleware<GlobalExceptionHandlerMiddleware>()` at line 201, commits `9f5b4b8`, `38837d5`, `e5a1eaa`, `2e73e3d`) and MediatR behaviors at [Program.cs:51](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Api/Program.cs#L51) and [Program.cs:86](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Api/Program.cs#L86).
   - Order: request logging → exception middleware → localization → static files → CORS → rate limiter → authentication → authorization → endpoints (`/health`, controllers, SignalR hub). Logging and the exception handler sit outermost, so they also cover errors from CORS, the rate limiter and auth. Authentication runs before authorization.
   - Order inside the request pipeline: `ValidationBehavior` is registered before `CachingBehavior`, so an invalid request is rejected before it can be cached or served from the cache.
   - Not breaking endpoints: later additions such as request localization (`38837d5`) and the SignalR hub (`2e73e3d`) were slotted into this order, and the existing endpoints kept working.
3. **Tests for the validation step of the pipeline**: [ValidationBehaviorTests.cs:21-98](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Tests/SharedKernel/ValidationBehaviorTests.cs#L21) (commit `9f5b4b8`), run in CI at [ci.yml:30-31](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/.github/workflows/ci.yml#L30).
   - Cases: with no validators the request passes through to the next step; valid input passes through; invalid input stops the pipeline with `ValidationException` (the exception middleware turns it into a 400); and with several validators all their errors are collected into one response.

**Coverage:** artifact 1 covers a middleware component integrated into the request pipeline. Artifact 2 covers the server configuration that registers it, and the reasons for the order. Artifact 3 covers automated tests of pipeline behavior, including edge cases.

> **If asked:** the tests cover the MediatR `ValidationBehavior` (the request pipeline inside the app), not the ASP.NET exception middleware itself. A small `GlobalExceptionHandlerMiddlewareTests` using `DefaultHttpContext` and a `next` that throws each exception type would close that gap.

### Handle exceptions using framework capabilities; `key`, `middle`

> **Description**: Design and implement exception handling using built-in framework mechanisms to manage errors across application layers. Analyze different failure scenarios and choose appropriate handling strategies such as propagation, transformation, or recovery based on context. Structure error handling to provide meaningful feedback to consumers while preserving system stability and traceability.
>
> **Outcomes**:
> - Implemented centralized exception handling integrated into application code;
> - Refactor components to use consistent framework-based error handling patterns;
> - Document error classification and handling approach in a technical design note;

**Repo:** Pcbuilder

1. **Centralized handling in the ASP.NET Core pipeline**: [GlobalExceptionHandlerMiddleware.cs:17-76](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Api/Middleware/GlobalExceptionHandlerMiddleware.cs#L17), registered at [Program.cs:201](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Api/Program.cs#L201), with [ValidationBehavior.cs:34-35](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.SharedKernel/Behaviors/ValidationBehavior.cs#L34) (commit `9f5b4b8`).
   - What it does: one middleware near the start of the pipeline catches whatever the rest of the app throws. Validation failures (thrown by the MediatR validation step) become 400 with the error list. The remaining exception types map to 404, 409, 403 or 401, and anything unexpected becomes a 500 with a generic message, logged as an error. It replaced the separate `try/catch` blocks in every controller action, some of which returned `ex.Message` to the client.
2. **Refactored handlers to one consistent pattern, `Result<T>` + `Error`**: [Result.cs](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.SharedKernel/Result.cs) and [Error.cs](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.SharedKernel/Error.cs), with commits [`9b2eba2`](https://github.com/viktorpekhun/PcBuilder/commit/9b2eba2) (Components) and [`b7f329e`](https://github.com/viktorpekhun/PcBuilder/commit/b7f329e) (PcBuilds, Moderation and others).
   - What changed: expected business failures such as "not found", "forbidden" and "banned" stopped being thrown as exceptions. Handlers now return `Result.Failure(new Error("NotFound", "User not found.", 404))`. `9b2eba2` replaced the `throw new NotFoundException(...)` in the component handler, and `b7f329e` applied the same pattern across the Moderation and PcBuilds handlers (13 throws removed, about 40 `Result.Failure` returns added in the two commits).
   - Consistent mapping: every controller translates a failure the same way, `StatusCode(result.Error.StatusCode, new { Message = result.Error.Message })`, for example [PcBuildController.cs:39-40](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Api/Controllers/PcBuildController.cs#L39). Exceptions stay reserved for invalid input and unexpected faults, which the middleware in artifact 1 handles.
3. **Error-handling approach documented**: [README.md:110-121](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/README.md#L110) ("Request flow", commit `6c4d5d5`).
   - What it documents: the request path (controller → `ValidationBehavior` → `CachingBehavior` → handler → controller maps `Result<T>` to `IActionResult`) and the rule "Handlers always return a `Result<T>`; business errors are modeled as `Error` records rather than thrown exceptions".

**Coverage:** artifact 1 covers centralized exception handling in the application. Artifact 2 covers the refactor to one consistent error-handling pattern. Artifact 3 covers documenting the error classification and approach.

> **Weak spot:** artifact 3 is a short README section, not a full design note. A `docs/error-handling.md` would make it complete. It would include a table of failure classes (validation → 400 via exception; business `Error` → its status code via `Result`; unexpected → logged 500), when to use `Result` or `throw`, the log levels and the response shape.

---

## Software - Code-Based Testing

### Apply community-recommended practices and methodologies for automating testing; `key`, `junior`

> **Description**: Apply community-recommended practices and methodologies when writing and maintaining automated tests for assigned features. Structure, name, and organize tests according to accepted patterns to improve readability, reliability, and long-term maintainability of the test suite.
>
> **Outcomes**:
> - Automated tests implemented following recommended structure and conventions;
> - Existing tests refactored to align with accepted patterns;
> - Test coverage report reviewed with identified gaps addressed;

**Repo:** Todo. The coverage-review outcome isn't covered by any repo yet (see the note at the end).

1. **Backend suite written to one convention**: [GetToDoGroupsQueryHandlerTests.cs:45-80](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Groups/Queries/GetToDoGroupsQueryHandlerTests.cs#L45) and [RegisterCommandValidatorTests.cs](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Auth/Validators/RegisterCommandValidatorTests.cs) (commits `2003af9`, [`6938151`](https://github.com/viktorpekhun/ToDoList/commit/6938151), about 1,960 lines across 22 files).
   - Naming: `Method_Should_Result_When_Condition`, for example `Handle_Should_ReturnFirstPage_WhenPageNumberIs1` and `Should_HaveError_WhenEmailExceedsMaxLength`, so a failing test explains itself.
   - Structure: every test has explicit `// Arrange`, `// Act` and `// Assert` sections and checks one behavior. The test folders mirror the production code (`Auth`, `Groups`, `Tags`, `Todos` × `Commands`, `Queries`, `Validators`), and files are named `{Class}Tests.cs`.
   - Tooling: xUnit (a fresh class instance and fresh mocks per test, so tests are isolated), Moq with `MockQueryable` for EF `DbSet`s, FluentAssertions, and FluentValidation's `TestValidate`/`ShouldHaveValidationErrorFor` for validators.
2. **Existing tests refactored to these patterns**: commit [`220c2e0`](https://github.com/viktorpekhun/ToDoList/commit/220c2e0) "fix todo tests and add filtration and sorting", for example [UpdateToDoItemCommandHandlerTests.cs](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/tests/Application.UnitTests/Todos/Commands/UpdateToDoItemCommandHandlerTests.cs).
   - Stronger assertions: `result.Value.Should().Be(todoId)` only checked an id. It was replaced with field-by-field checks on the returned DTO (`Id`, `Title`, `Tags`), and the test name was updated to `..._ReturnDto_...` to match.
   - Simpler setup: hand-built mocks were replaced with `new List<ToDoItem> { existingTodo }.BuildMockDbSet()`.
   - Naming fix: `DeleteToDoItemCommandHandler.cs` in the test project was renamed to `DeleteToDoItemCommandHandlerTests.cs`.
   - The same commit expanded the query and validator tests (`GetToDoItemsQueryHandlerTests` +171 lines) for the new filtering and sorting.
3. **Frontend specs following Angular conventions**: [auth.service.spec.ts](https://github.com/viktorpekhun/ToDoList/blob/9e78d479b02f107947a57acc44756ae338751d03/src/frontend/src/app/auth/auth.service.spec.ts) (commit `8bad369`, 13 spec files).
   - `TestBed` with `provideHttpClientTesting()` and `provideRouter([])`, nested `describe` blocks per behavior, and `afterEach(() => httpMock.verify())` so a test fails if it leaves an unexpected HTTP call.

**Coverage:** artifacts 1 and 3 cover tests implemented to recommended structure and conventions. Artifact 2 covers refactoring existing tests to those patterns.

> **Gap: coverage report review (not found in any repo).** None of the repos collects or reviews coverage yet. The cheapest fix is the work repo, or here: `dotnet test --collect:"XPlat Code Coverage"` (coverlet is already referenced) plus `reportgenerator`. Then commit tests for the uncovered handlers you find, and say so in the PR description.
>
> **If asked:** one Todo test (`UpdateToDoItemCommandValidatorTests.Should_HaveError_WhenToDoGroupIdIsEmpty`) has been stale since `8bad369` made the group optional. Fixing its expectation would make the suite fully green.

### Structure tests using framework capabilities; `key`, `junior`

> **Description**: Structure automated tests using capabilities provided by the testing framework to organize cases, share setup logic, and manage test data for the assigned component. Apply grouping, lifecycle management, and reusable configurations to keep tests clear, isolated, and easy to maintain as the codebase evolves.
>
> **Outcomes**:
> - Test suite organized with logical grouping and shared setup;
> - Reusable test fixtures or helpers implemented in code;
> - Updated test coverage for new functionality without duplication;

**Repo:** Pulse(server), PR #65 (Issue 128, "update monitor"; commits `613d8d5`, `9f2940c`, merged as `ee91866`). All three test files are yours.

1. **Grouping and shared setup using xUnit's lifecycle**: [UpdateMonitor/](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor) with [UpdateMonitorHandlerTests.cs:16-37](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorHandlerTests.cs#L16).
   - Grouping: the feature's tests sit in one folder, `Features/Monitors/UpdateMonitor/`, which mirrors the production code. There's one class per layer: `UpdateMonitorControllerTests`, `UpdateMonitorHandlerTests` and `UpdateMonitorRequestValidatorTests`.
   - Shared setup: the handler tests set up their mocks in the constructor (the unit-of-work factory returns a mock unit of work, and the update command returns ids) and create the system under test (`_sut`) once. xUnit creates a new class instance for every test, so this setup is shared in code but each test gets fresh, isolated mocks.
2. **Reusable test data helpers**: [UpdateMonitorRequestValidatorTests.cs:11-14](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorRequestValidatorTests.cs#L11) and [UpdateMonitorHandlerTests.cs:39-42](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorHandlerTests.cs#L39).
   - `ValidRequest()` builds one known-good request. Each test changes only the field it's about with a record `with` expression, for example `ValidRequest() with { Url = url }`, so it's obvious what each test checks.
   - `ValidCommand(Guid? id = null)` and `ExistingRecord(Guid? id = null)` give the handler tests default data with optional overrides. The shared validator instance (`_validator`) is created once per class.
3. **New functionality covered without duplication through `[Theory]`**: [UpdateMonitorRequestValidatorTests.cs:45-56](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorRequestValidatorTests.cs#L45) and lines 93-151.
   - One parameterized test per rule instead of copy-pasted facts: invalid URLs (`""`, `"not-a-url"`, `"ftp://…"`), unsupported HTTP methods (`""`, `"TRACE"`), allowed statuses (`Enabled`, `Disabled`) and disallowed ones (`Error`, an out-of-range enum value). The result-path length is checked exactly at the boundary (255 passes, 256 fails).

**Coverage:** artifact 1 covers logical grouping and shared setup. Artifact 2 covers reusable test helpers. Artifact 3 covers coverage for the new update-monitor feature without duplicated tests.

### Use assertions to validate test outcomes; `key`, `junior`

> **Description**: Use assertions in automated tests to validate that implemented functionality produces the expected results based on requirements. Apply appropriate assertion types to check outputs, state changes, and error conditions so that defects are detected early and test behavior is explicit.
>
> **Outcomes**:
> - Test cases updated with appropriate assertions;
> - Implemented negative and edge case assertions in tests;
> - Failing and passing test results reflecting expected behavior;

**Repo:** Pulse(server)

1. **Appropriate assertion types for outputs, interactions and state**: [UpdateMonitorHandlerTests.cs:59-137](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorHandlerTests.cs#L59) (PR #65, commit `613d8d5`).
   - Outputs: FluentAssertions on the result and on each field of the returned monitor (`result.IsSuccess.Should().BeTrue()`, `result.Value.Id.Should().Be(MonitorId)`, …, `CurrentValue.Should().BeNull()`), not just "not null".
   - Interactions: Moq `Verify` checks that the handler passed the right input to the update command and committed the unit of work exactly once (`Times.Once`).
   - Error types: `result.Errors.Should().ContainSingle(e => e is NotFoundError)` checks the exact kind of failure, not only that it failed.
2. **Negative and edge-case assertions**: [UpdateMonitorHandlerTests.cs:59-70 and 127-137](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorHandlerTests.cs#L59), and [UpdateMonitorRequestValidatorTests.cs:45-56 and 115-133](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorRequestValidatorTests.cs#L115) (PR #65).
   - Negative: for a missing monitor, the test asserts a `NotFoundError` *and* that the update was never called (`Times.Never`), so nothing is written on failure.
   - Edges: the result path at exactly 255 characters must pass (`ShouldNotHaveValidationErrorFor`) and at 256 must fail (`ShouldHaveValidationErrorFor`). The `[Theory]` cases cover empty, malformed and `ftp://` URLs, `TRACE`, and an out-of-range status.
3. **A failing test updated to match new expected behavior, and passing CI**: commit [`4dacc6c`](https://github.com/SS-Academy-5564/Server/commit/4dacc6c) "fix test to correspond current logic" (PR #22), and the [PR #65 checks](https://github.com/SS-Academy-5564/Server/pull/65/checks).
   - Failing → passing: after the unreachable `Guid.Empty` branch was removed from registration (`22fd0d5`, see control flow), the test `Register_CreateAsyncReturnsEmptyGuid_ReturnsFailResult` failed, because it asserted behavior that no longer existed. It was rewritten as `Register_CreateAsyncThrows_ExceptionPropagatesAndMemberIsNotCreated`: the insert throws, the test asserts `await act.Should().ThrowAsync<Exception>()`, and it checks that no member was created (`Times.Never`).
   - Passing results: the PR #65 `unit-tests` CI job (`dotnet test` on every PR) finished green, along with the build and format checks.

**Coverage:** artifact 1 covers appropriate assertions for outputs, interactions and error types. Artifact 2 covers negative and edge-case assertions. Artifact 3 covers failing and passing results: a test that failed when the behavior changed, was updated to assert the new expected behavior, and the suite passing in CI.

### Use dummy data for testing; `key`, `junior`

> **Description**: Use dummy data to validate application behavior under different scenarios for the assigned feature or component. Create and maintain representative test inputs that simulate real-world and edge case conditions to verify correctness and prevent regressions.
>
> **Outcomes**:
> - Test cases implemented with representative dummy data;
> - Dummy data generators or fixtures added to test codebase;
> - Updated documentation describing covered scenarios;

**Repo:** Pulse(server)

1. **Representative and edge-case data in the update-monitor tests**: [UpdateMonitorRequestValidatorTests.cs:14-17, 58-80 and 158-170](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorRequestValidatorTests.cs#L14) (PR #65, commits `613d8d5`, `e59d82e`, `9f2940c`).
   - Realistic baseline: a monitor that looks like real use, `"EUR/USD Rate"` polling `https://api.example.com/data` with `GET`, reading `data.usd.rate`, every 300 s with a 10 s timeout.
   - Edge data at each limit, on both sides: polling interval 59 / 86 401 (fail) and 60 / 86 400 (pass); timeout 4 / 31 (fail) and 5 / 30 (pass); URL length 2083 (pass) and 2084 (fail); result path 255 / 256; a 65-character name. Invalid values include `""`, `"not-a-url"`, `ftp://`, `TRACE` and an out-of-range status (`(MonitorStatus)999`).
2. **Test data factories (fixtures) in the test code**: [UpdateMonitorHandlerTests.cs:23-55](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorHandlerTests.cs#L23), [GetMonitorByIdQueryHandlerTests.cs:23](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/GetMonitorById/GetMonitorByIdQueryHandlerTests.cs#L23) (PR #65) and [RegistrationRequestValidatorTests.cs:139](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Auth/Registration/RegistrationRequestValidatorTests.cs#L139) (PR #22).
   - `ValidCommand(Guid? id = null)` and `ExistingRecord(Guid? id = null)` build the "new" request and the "before" database row (`"Old Name"`, `https://old.example.com`, last modified 7 days ago), so the update test can show the change. Fixed static ids (`MonitorId`, `OrganizationId`) keep the data consistent across tests.
   - The get-by-id tests reuse the same pattern for found, not-found and other-organization cases, with data like `"Billing API"` at `/billing`.
   - The registration factory has a named default for every field (`ValidRequest(email: "john.doe@example.com", …, password: "SecurePass1")`), so a test overrides only one, for example `ValidRequest(email: new string('a', 251) + "@b.com")`.
3. **Covered scenarios described**: the [PR #65 description](https://github.com/SS-Academy-5564/Server/pull/65) (written by you) and inline comments in [UpdateMonitorRequestValidatorTests.cs:61 and 72](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorRequestValidatorTests.cs#L61).
   - The PR lists the fields that can be updated and a checked definition of done: the update flow is covered by tests, invalid or malformed URLs are rejected, table constraints are checked before persistence, and invalid requests get a clear validation failure. The comments explain how the boundary data is built (`"https://x.com/" (14) + 2069 chars = 2083 total`).

**Coverage:** artifact 1 covers test cases with representative and edge-case dummy data. Artifact 2 covers data factories added to the test code. Artifact 3 covers documenting the covered scenarios.

> **Weak spot:** artifact 3 is a PR description and code comments, not a dedicated document. A short "Test scenarios" table in the PR or a `docs/testing.md` (scenario → data used → expected result) would make it explicit.

### Use unit test techniques; `key`, `junior`

> **Description**: Write and execute unit tests for implemented functionality based on requirements and unexpected behavior. Cover typical flows, edge cases, and error conditions to verify that the code works as intended. Maintain and update tests when the related code changes to prevent regressions and keep the functionality reliable.
>
> **Outcomes**:
> - Implemented unit tests covering business logic scenarios;
> - Refactored code to improve testability;
> - Test suite run successfully with new tests;

**Repo:** Pulse(server)

1. **Unit tests for the monitor business logic**: [UpdateMonitorHandlerTests.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorHandlerTests.cs#L59) and [GetMonitorByIdQueryHandlerTests.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/GetMonitorById/GetMonitorByIdQueryHandlerTests.cs#L23) (PR #65, Issue 128; all lines yours).
   - Typical flow: an existing monitor is updated, the result carries the new values, the input is passed to the update command unchanged, and the unit of work commits once.
   - Error conditions: an unknown monitor id returns `NotFoundError` and nothing is written. Get-by-id covers found, not found, and a monitor from another organization.
   - Dependencies (`IMonitorQueries`, `IMonitorCommands`, `IUnitOfWorkFactory`) are mocked with Moq, so the tests check only the handler logic, with no database.
2. **Refactor that made the data layer testable**: PR #40 (Issue 70, squash `8813934`; commits `649f742`, `a9fbf86`, `cf57b48`, …), tested in [UnitOfWorkTests.cs:10-22](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Common/Repository/UnitOfWorkTests.cs#L10).
   - Before: `IUnitOfWork` exposed the raw `Connection` and `Transaction`, and handlers had to pass them to every repository call. So handler tests had to fake database objects, and the unit of work's async commit and rollback couldn't be faked at all (`IDbConnection` has no async methods).
   - After: handlers depend only on `IUnitOfWork` (`CommitAsync`), repositories get the session through an injected `IDbSessionAccessor`, and `UnitOfWork` takes the abstract `DbConnection`/`DbTransaction`. The tests now mock them directly (`new Mock<DbConnection>()`, `new Mock<DbTransaction>()`) and check commit, rollback and disposal without a real database. The handler tests only need a mock `IUnitOfWork`.
3. **Suite runs automatically and passes with the new tests**: the `unit-tests` job in [build-and-test.yml:30-39](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/.github/workflows/build-and-test.yml#L30), added by you in PR #50 (`a927d6e`), with the passing checks on [PR #40](https://github.com/SS-Academy-5564/Server/pull/40/checks) and [PR #65](https://github.com/SS-Academy-5564/Server/pull/65/checks).
   - What it does: on every pull request, CI restores the solution and runs `dotnet test`. The PRs that added these tests, #40 and #65, both finished with `unit-tests: pass`.

**Coverage:** artifact 1 covers unit tests for business-logic scenarios. Artifact 2 covers refactoring code to improve testability. Artifact 3 covers the test suite running successfully with the new tests.

---

## Software - Application Design

### Create components and modules using basic design techniques; `trainee`

> **Description**: Create components and modules based on given requirements using basic design techniques and team conventions. Structure the code clearly so it's easy to understand. Extend and integrate with other parts of the system.
>
> **Outcomes**:
> - Implemented component matching specific requirements;
> - Integrated module with existing codebase;

**Repo:** Pulse(server), PR #65 (Issue 128, "Add monitor edit functionality"; commits `613d8d5`, `e59d82e`, `9f2940c`, `2cf4340`, `fdf8f39`, merged as `ee91866`).

1. **Update-monitor feature built to the written requirements**: [UpdateMonitorController.cs:12-50](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Features/Monitors/UpdateMonitor/UpdateMonitorController.cs#L12), [UpdateMonitorHandler.cs:10-68](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.BL/Features/Monitors/UpdateMonitor/UpdateMonitorHandler.cs#L10) and `UpdateAsync` in [MonitorCommands.cs:42-75](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Commands/Monitors/MonitorCommands.cs#L42), with the migration `015_AddAuditColumnsToMonitors.sql`.
   - Requirements (from the [PR #65](https://github.com/SS-Academy-5564/Server/pull/65) description): update the name, URL, HTTP method, result path, status, polling interval and timeout; persist the changes; set `LastModifiedAt` to UTC now; validate URLs and table constraints in the API before saving; return a clear validation error for bad input.
   - Design: split by layer, one class per job. The **controller** (`PUT {id:guid}`, `[Validate]` request) only maps the request to a command and returns `ToActionResult(result)`. The **handler** holds the logic: it loads the monitor (returns `NotFoundError` if missing), runs the update in a unit of work, commits and returns a `Result`. The **data layer** runs one parameterized `UPDATE` with `LastModifiedAt = SYSUTCDATETIME()` and `OUTPUT` of the ids. Request, command and input are separate small types, so each layer has its own contract.
   - Team conventions: a vertical feature folder (`Features/Monitors/UpdateMonitor/`) in both the API and BL projects, `PulseControllerBase`, the shared `IAsyncHandler<TCommand, TResult>`, the Result pattern, constructor injection and XML docs on public members.
2. **Integrated with the existing code**: [GetMonitorByIdQueryHandler.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.BL/Features/Monitors/GetMonitorById/GetMonitorByIdQueryHandler.cs#L8), `GetByIdAsync` in [MonitorQueries.cs:118-146](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Queries/Monitors/MonitorQueries.cs#L118) and [MonitorValidationRules.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Common/Validation/MonitorValidationRules.cs#L10) (PR #65).
   - Extended existing modules instead of creating parallel ones: `GetByIdAsync` was added to the team's `MonitorQueries` and `UpdateAsync` to `MonitorCommands` (files shared with 4 other authors). A get-monitor-by-id endpoint was added, and the update handler reuses the same query to check that the monitor exists.
   - Plugged into the shared infrastructure without extra wiring: the handler is picked up by the generic `AddHandlersFromAssembly` registration, it uses the existing unit of work, and the response reuses the existing `MonitorListResult` shape. The create validator's rules were moved into `MonitorValidationRules`, so create and update validate the same way.
   - Tests for every new class (controller, handler and validator), all written by you.

**Coverage:** artifact 1 covers a component implemented to specific requirements with a clear layered design. Artifact 2 covers integrating the module with the existing codebase.

### Create reusable structures by applying design strategies and methodologies; `junior`

> **Description**: Create reusable structures by applying appropriate design strategies and methodologies based on functional and non-functional requirements. Structure components and interactions so they can be added or adapted without rework in similar scenarios. This work reduces duplication and supports consistent implementation across related features.
>
> **Outcomes**:
> - Implemented reusable component module used in multiple features;
> - Refactored existing code to apply a consistent design structure;
> - Tests covering the reusable structure with passing results;

**Repos:** Pcbuilder and Pulse(server) for the backend, Pulse(client) for the frontend.

1. **Pluggable compatibility-rule engine (Pcbuilder, Strategy pattern)**: [ICompatibilityRule.cs](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/PcBuilds/PcBuilds.Application/Compatibility/ICompatibilityRule.cs), [CompatibilityChecker.cs](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/PcBuilds/PcBuilds.Application/Compatibility/CompatibilityChecker.cs), the 15 classes in [Rules/](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/PcBuilds/PcBuilds.Application/Compatibility/Rules) and their registration in [DependencyInjection.cs:22-38](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/PcBuilds/PcBuilds.Infrastructure/DependencyInjection.cs#L22) (commits `aa971d4`, `886fe99`, `9f5b4b8`, `32042bc`).
   - Design: each check (CPU socket, RAM type and frequency, GPU length, PSU wattage and connectors, cooler height, fan slots, CPU/GPU bottleneck, …) is its own class behind one small interface (`Name`, `Check(PcBuild)`). `CompatibilityChecker` receives every registered rule through DI, runs them all and collects the results. A new rule is one new class plus one DI line; nothing else changes.
   - Reused in two features: the **compatibility check** endpoint (`CheckCompatibilityQueryHandler`) and the **auto-builder** (`GreedyAutoBuilderService`), which scores each candidate build with the same checker. A build suggested by the auto-builder can't fail the checks the user later sees.
   - Tests: [CpuMotherboardSocketRuleTests.cs](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Tests/Compatibility/CpuMotherboardSocketRuleTests.cs) and [RamMotherboardRuleTests.cs](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/PcBuilder.Tests/Compatibility/RamMotherboardRuleTests.cs) test rules on their own (matching, mismatched, missing data, too many modules, mixed frequencies). Each rule is a plain class, so it needs no database or DI.
2. **Generic handler abstraction with convention-based registration (Pulse(server))**: commit [`e97779b`](https://github.com/SS-Academy-5564/Server/commit/e97779b) "implement improved service registration logic via generics and use them in existing handlers" (PR #35, Issue 68), with [IAsyncHandler.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.BL/Common/Handlers/IAsyncHandler.cs) and [ServiceCollectionExtensions.cs:9-29](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.BL/DependencyInjection/ServiceCollectionExtensions.cs#L9).
   - Refactor of existing code: it deleted the one-off `ILoginHandler` and `IRegistrationHandler` interfaces and the empty `IHandler` marker. The existing handlers, controllers and tests were moved to one generic `IAsyncHandler<TCommand, TResult>` (12 files, +49/−66).
   - Reuse: `AddHandlersFromAssembly` scans the assembly once and registers every `IAsyncHandler<,>` / `IAsyncQueryHandler<>` implementation. The team's features now plug into it with no DI changes: **25 handler files** in `Pulse.BL` use it today, most written by teammates.
   - Tests: `LoginControllerTests`, `LoginHandlerTests` and `RegistrationHandlerTests` were updated in the same commit to mock the generic interface, and the PR #35 `unit-tests` check passed.
3. **`MonitorFormPanelComponent`, one form for create and edit (Pulse(client))**: [monitor-form-panel.component.ts](https://github.com/SS-Academy-5564/Client/blob/e1fc02e81e61568cbed0be28983890fc83851997/src/app/features/monitor/monitor-form-panel/monitor-form-panel.component.ts#L95) (298 lines, all yours) and [url.validator.ts](https://github.com/SS-Academy-5564/Client/blob/e1fc02e81e61568cbed0be28983890fc83851997/src/app/shared/validators/url.validator.ts), PR [#49](https://github.com/SS-Academy-5564/Client/pull/49) (Issue 129, squash `4eb1670`).
   - Design: a presentational component configured only through signal `input()`s and `output()`s: `subtitle`, `showStatus`, `initialValue`, `serverErrors`, `submitting`, `lastModifiedAt` and `isLoadingInitial` go in; `submitted` and `closed` come out. It owns the reactive form, the field validators (including the shared `urlValidator`), the server-error mapping and the in-flight guards. The parents only decide what to load and which API to call.
   - Refactor of existing code: the **create** panel (written earlier by a teammate) was rewritten to use the shared form. Its 162 lines of form markup were removed. The new **edit** panel uses the same component with `showStatus` and `initialValue`, so create and edit can't drift apart.
   - Tests: [monitor-form-panel.component.spec.ts](https://github.com/SS-Academy-5564/Client/blob/e1fc02e81e61568cbed0be28983890fc83851997/src/app/features/monitor/monitor-form-panel/monitor-form-panel.component.spec.ts) (19 cases: validation, pre-fill from `initialValue`, server errors, show/hide status, loading, submit and close guards, Escape) and [url.validator.spec.ts](https://github.com/SS-Academy-5564/Client/blob/e1fc02e81e61568cbed0be28983890fc83851997/src/app/shared/validators/url.validator.spec.ts). The PR #49 `test-and-build` and `e2e` checks passed.

4. **Unit of work with an ambient DB session (Pulse(server))**: [PR #40](https://github.com/SS-Academy-5564/Server/pull/40) (Issue 70, squash `8813934`; commits `649f742`, `a9fbf86`, `cf57b48`, `16e2ae5`, `8f21d44`, `0181320`), with [UnitOfWork.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Common/Repository/UnitOfWork.cs#L6), [UnitOfWorkFactory.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Common/Repository/UnitOfWorkFactory.cs#L19), [IDbSession.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Common/Repository/IDbSession.cs#L5), [DbSessionAccessor.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Common/Repository/DbSessionAccessor.cs#L3) and the registration in [DependencyInjection.cs:14-15](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/DependencyInjection/DependencyInjection.cs#L14). All 9 files in `Pulse.DAL/Common/Repository` are yours.
   - Design: one transaction boundary for any business operation. A handler asks the scoped `IUnitOfWorkFactory` for a unit of work (an open connection plus a transaction, with a chosen isolation level). Creating it publishes it as the *ambient* session in the request scope through `IDbSessionAccessor`. Any repository resolved in the same scope picks up that session automatically, so every command in the operation joins the same transaction without passing connections around. Handlers see only `IUnitOfWork.CommitAsync`, and repositories see only `IDbSession`. Uncommitted work is rolled back on dispose, and the accessor is cleared, so the session can't leak into the next operation. A second unit of work in the same scope is rejected.
   - Refactor of existing code: the original `IUnitOfWork` exposed `Connection` and `Transaction`, and handlers had to pass `uow` into every repository call (`CreateUserAsync(input, uow, ct)`). PR #40 split it into the handler-facing and repository-facing interfaces, and moved the existing `UserCommands`, `MemberCommands`, `RegistrationHandler` and factories to the new pattern.
   - Reuse: it's now the standard way the team writes to the database: **11 files** in `Pulse.BL` use `IUnitOfWorkFactory` (registration, monitor create/update, …), and **7** command/query classes in `Pulse.DAL` read the session through `IDbSessionAccessor`, including code written later by teammates.
   - Tests: [UnitOfWorkTests.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Common/Repository/UnitOfWorkTests.cs#L10) (9 cases, all yours) cover commit, rollback when not committed, no rollback after commit, cleanup always running, clearing the ambient session, and rejecting a second active unit of work, for both async and sync dispose. The PR #40 `unit-tests` check passed.

**Coverage:** artifacts 1, 3 and 4 cover reusable structures used in more than one feature (compatibility check + auto-builder; create + edit monitor; every handler that writes to the database). Artifacts 2, 3 and 4 cover refactoring existing code to one consistent structure. All four have tests for the reusable structure, with passing results in CI for 2, 3 and 4.

### Implement solutions based on different requirements types; `junior`

> **Description**: Implement solutions based on functional and non-functional requirements, translating them into working application behavior for the assigned scope. Handle different requirements such as business rules validation, performance expectations, and edge cases within a feature or component. Verify that the implemented solution satisfies the stated acceptance criteria and integrates correctly with existing parts of the system.
>
> **Outcomes**:
> - Implemented feature covering functional and non-functional requirements;
> - Added validation and error handling logic;
> - Test covering implemented scenarios in project;

**Repo:** Pulse(server), PR [#65](https://github.com/SS-Academy-5564/Server/pull/65) "Add monitor edit functionality" (Issue 128; commits `613d8d5`, `e59d82e`, `9f2940c`, `2cf4340`, `fdf8f39`, merged as `ee91866`).

1. **Feature built against the PR's acceptance criteria, functional and non-functional**: [UpdateMonitorHandler.cs:30-68](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.BL/Features/Monitors/UpdateMonitor/UpdateMonitorHandler.cs#L30), `UpdateAsync` in [MonitorCommands.cs:49-76](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Commands/Monitors/MonitorCommands.cs#L49) and [015_AddAuditColumnsToMonitors.sql](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Tables/015_AddAuditColumnsToMonitors.sql).
   - Functional, from the checked definition of done: update the name, URL, HTTP method, result path, status, polling interval and timeout; persist the changes; set `LastModifiedAt` to the current UTC time on every update. The update also clears the stale `CurrentValue` and sets `NextExecutionAt` to now, so an edited monitor is polled again straight away with its new settings instead of waiting for the old schedule.
   - Non-functional:
     - **Consistency:** the update runs inside the unit of work and commits once, so a failure leaves the monitor unchanged.
     - **Performance:** one parameterized `UPDATE` resolves the method and status ids with subqueries and returns the ids with `OUTPUT`. The response is built from the command plus those ids, with no second query to read the monitor back.
     - **Auditability and safe deployment:** the migration adds `CreatedAt`/`LastModifiedAt` with `IF NOT EXISTS` guards, so it can run more than once and on databases that already have the columns.
2. **Validation, business rules and error handling**: [UpdateMonitorRequestValidator.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Features/Monitors/UpdateMonitor/UpdateMonitorRequestValidator.cs#L11), [MonitorValidationRules.cs:95-132](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Common/Validation/MonitorValidationRules.cs#L95) and [UpdateMonitorHandler.cs:34-37](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.BL/Features/Monitors/UpdateMonitor/UpdateMonitorHandler.cs#L34).
   - Validation before persistence ("table constraints are validated in the API layer"): the request is checked through `[Validate]` against the same limits as the table: name length, URL (HTTPS, length, SSRF guard), HTTP method, result path at most 255, polling interval 60-86 400 s and timeout 5-30 s. Invalid input gets a 400 with a clear message per field and never reaches the database.
   - Business rule (yours): `ApplyStatusRules` only lets users set `Enabled` or `Disabled`. `Error` is a state the system sets after a failed poll, so a client can't put a monitor into it, and out-of-range enum values are rejected.
   - Edge case: an unknown id returns `NotFoundError` (404) before a transaction is opened, and nothing is written.
3. **Tests for the scenarios**: [UpdateMonitorHandlerTests.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorHandlerTests.cs#L59), [UpdateMonitorRequestValidatorTests.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorRequestValidatorTests.cs#L45) and [UpdateMonitorControllerTests.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorControllerTests.cs#L16) (all yours).
   - Handler: success returns the updated values, input is passed to the command unchanged, one commit, and a not-found case where the update is never called.
   - Validator (17 cases): both sides of every limit (interval 59/60/86 400/86 401, timeout 4/5/30/31, URL 2083/2084, result path 255/256), invalid URLs, an unsupported method, and allowed versus disallowed statuses (`Error`, an out-of-range value).
   - Controller: the request is mapped to the command and results are turned into the right HTTP responses.
   - The PR #65 `unit-tests` CI check passed.

**Coverage:** artifact 1 covers a feature that meets the stated functional and non-functional requirements. Artifact 2 covers validation, a business rule and error handling. Artifact 3 covers tests for the implemented scenarios.

> **Credit note:** the original URL, HTTPS, SSRF and polling-range rules were written by Mykhailo B; you extracted them into `MonitorValidationRules`, added the status rule and applied them to update. **If asked about a known limitation:** the existence check runs before the unit of work opens, so if the monitor is deleted at that exact moment, the `UPDATE` finds no row and `QuerySingleAsync` throws (a 500) instead of returning a 404. Moving the check inside the transaction, or treating "no row updated" as not found, would close it.

---

## Software - Data Storages

### Select data from a database using query language; `key`, `trainee`

> **Description**: Write and execute queries to retrieve required data from a database based on given requirements. Verify that the returned results match the expected fields and conditions for the assigned task.
>
> **Outcomes**:
> - Working queries retrieving required records;
> - Updated data access code returning filtered results;

**Repo:** Pulse(server) (raw SQL with Dapper)

1. **Get a monitor by id: a filtered SELECT with joins**: `GetByIdAsync` in [MonitorQueries.cs:117-146](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Queries/Monitors/MonitorQueries.cs#L117) (PR #65, commit `613d8d5`, merged as `ee91866`; lines 118-146 are yours).
   - The query: selects the monitor's fields from `dbo.Monitors` and joins the `HttpMethods` and `MonitorStatuses` lookup tables, so the result has readable names (`h.Name AS HttpMethod`, `s.Name AS Status`) instead of foreign-key ids. It's filtered with `WHERE m.Id = @Id` as a parameter, so there's no SQL injection, and it runs with Dapper's `QuerySingleOrDefaultAsync<MonitorRecord>`, which returns `null` when nothing matches.
   - Matching the expected fields: the column aliases match the `MonitorRecord` properties exactly, including the new audit columns (`CreatedAt`, `LastModifiedAt`), so Dapper maps them without extra code.
   - Updated data access code: it was added to the team's existing `MonitorQueries`/`IMonitorQueries`. It serves the new get-by-id endpoint and the update handler's existence check, and teammates reuse it in `CreateWidgetHandler`. Handler tests cover the found and not-found results (`GetMonitorByIdQueryHandlerTests`).
2. **Lookups by name inside the update**: `UpdateAsync` in [MonitorCommands.cs:60-62](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Commands/Monitors/MonitorCommands.cs#L60) (PR #65).
   - `HttpMethod = (SELECT Id FROM dbo.HttpMethods WHERE Name = @HttpMethod)` and `StatusId = (SELECT Id FROM dbo.MonitorStatuses WHERE Name = @Status)`: scalar subqueries find each lookup row by its name. The API can work with names like `"GET"` and `"Enabled"`, and the id lookup happens inside the same statement, with no separate queries.
3. **Existence checks and lookups in the seed scripts**: [001_SeedRoles.sql](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Seed/001_SeedRoles.sql) and [003_SeedDefaultUser.sql](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Dev/Seed/003_SeedDefaultUser.sql) (PR #7, commit `dbe2294`).
   - `INSERT … SELECT v.Id, v.Name FROM (VALUES …) AS v WHERE NOT EXISTS (SELECT 1 FROM Roles r WHERE r.Id = v.Id)`: a correlated subquery keeps only the roles that aren't there yet.
   - `IF NOT EXISTS (SELECT 1 FROM Users WHERE Email = …)` … `ELSE SELECT @UserId = Id FROM Users WHERE Email = …`: if the default user already exists, its real id is read into a variable and used for the membership check (`SELECT 1 FROM Members WHERE UserId = @UserId AND OrganizationId = @OrgId`). The script can run any number of times without duplicates.

**Coverage:** artifacts 1-3 cover working queries that retrieve the required records with filters, joins, subqueries and existence checks. Artifact 1 also covers updated data access code that returns filtered results.

> **If asked:** none of the tests run the SQL against a real database; the handler tests mock `IMonitorQueries`.

### Create and modify database objects; `key`, `junior`

> **Description**: Create and modify database objects such as tables, views, and indexes based on feature and change requirements. Update existing structures to support new functionality while preserving data correctness and system behavior.
>
> **Outcomes**:
> - Created and updated tables and indexes in codebase;
> - Migration scripts applied successfully without data issues;
> - Queries adjusted to reflect updated schema structure;

**Repo:** Pulse(server) (SQL scripts applied by DbUp on startup)

1. **Initial tables and indexes from the ER diagram**: PR #4 "Add sql scripts based on diagram" (commit [`bfefd7a`](https://github.com/SS-Academy-5564/Server/commit/bfefd7a), follow-ups `aff0e42`, `afc872c` in PR #5), with [Indexes/Users.sql](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Indexes/Users.sql), [Indexes/RefreshTokens.sql](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Indexes/RefreshTokens.sql) and [Indexes/Organizations.sql](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Indexes/Organizations.sql).
   - Tables: `Users`, `Organizations`, `Members` and `RefreshTokens`, with keys and constraints, for example `FK_Members_Users … ON DELETE CASCADE`, `UQ_Members_UserOrg UNIQUE (UserId, OrganizationId)` and a `CHECK` on the member role.
   - Indexes chosen for the lookups the app does: a **unique** index on `Users.Email` (login and registration look users up by email, and it enforces one account per email), a **unique** index on `RefreshTokens.Token` (token lookup on refresh), and an index on `Organizations.Name`. The scripts are numbered in the order they must run, and indexes run after all tables exist.
   - The table scripts were later restructured by a teammate, so cite `bfefd7a` for the originals. The three index files are still yours.
2. **Updated an existing table for registration**: [006_AddUserNameColumns.sql](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Tables/006_AddUserNameColumns.sql) and [007_AddUsersEmailConstraint.sql](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Tables/007_AddUsersEmailConstraint.sql) (PR #22, commits `1a31a14`, `ad20328`, merged as `7899af2`).
   - `ALTER TABLE Users ADD FirstName NVARCHAR(100) NOT NULL DEFAULT '', LastName NVARCHAR(100) NOT NULL DEFAULT ''`: the new required columns get a default, so existing user rows stay valid. A named unique constraint (`AK_Email`) was added on `Email`, which the data layer recognizes (SQL errors 2627/2601) to return a clean "email already exists" conflict.
   - Query adjusted: the registration `INSERT` in [UserCommands.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Commands/Users/UserCommands.cs#L30) now writes `FirstName` and `LastName`.
3. **Audit columns on `Monitors`, with the queries updated in the same change**: [015_AddAuditColumnsToMonitors.sql](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Tables/015_AddAuditColumnsToMonitors.sql) (PR #65, commit `e59d82e`, merged as `ee91866`).
   - Safe migration: each column is added only `IF NOT EXISTS` (checked in `sys.columns`), as `DATETIMEOFFSET NOT NULL DEFAULT SYSUTCDATETIME()`. Existing monitors get a value automatically instead of the migration failing on `NOT NULL`, and the script can run again without errors.
   - Queries adjusted: the update sets `LastModifiedAt = SYSUTCDATETIME()` ([MonitorCommands.cs:67](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Commands/Monitors/MonitorCommands.cs#L67)), `GetByIdAsync` selects `m.CreatedAt, m.LastModifiedAt` ([MonitorQueries.cs:136](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Queries/Monitors/MonitorQueries.cs#L136)), and `MonitorRecord` gained the two properties.
   - Applied successfully: the migrations run automatically when the API starts, and the [Deploy to Azure run for PR #65](https://github.com/SS-Academy-5564/Server/actions/workflows/deploy.yml) ("Issue 128: Add monitor edit functionality (#65)") finished with **success** against the existing production data.

**Coverage:** artifacts 1-3 cover creating and updating tables and indexes. Artifacts 2 and 3 cover migrations that keep existing rows valid (defaults, `IF NOT EXISTS`) and were applied successfully. Artifacts 2 and 3 also cover queries adjusted to the new schema.

> **If asked:** there are no views in your scripts. The `AK_Email` constraint (PR #22) duplicates the unique index `IDX_Users_Email` from PR #4. Both enforce the same rule, so one of them could be dropped.

### Generate Dummy Data for Testing Environments; `junior`

> **Description**: Create and maintain dummy datasets for testing environments on functional and data requirements. Ensure the generated data reflects realistic structure and edge cases so features can be validated reliably. Update datasets when data models or business rules change to keep tests relevant and stable.
>
> **Outcomes**:
> - Data generation module producing realistic datasets;
> - Automated seeding logic integrated into test setup;
> - Sample datasets documented for QA usage;

**Repo:** Pulse(server), plus one Event-book artifact for seeding inside test setup.

1. **Seeding module with dev-only data (Pulse(server))**: [DatabaseInitializer.cs:11-47](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Database/DatabaseInitializer.cs#L11), [appsettings.json:9-11](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/appsettings.json#L9), [Seed/001_SeedRoles.sql](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Seed/001_SeedRoles.sql), [Seed/002_SeedDefaultOrganization.sql](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Seed/002_SeedDefaultOrganization.sql), [Dev/Seed/003_SeedDefaultUser.sql](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Dev/Seed/003_SeedDefaultUser.sql) and [SeededIds.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Common/Constants/SeededIds.cs#L6) (PR #7 "Seed database with default users", commits `dbe2294`, `8bf55b4`, `6dab241`).
   - What it does: DbUp runs the schema and reference-data folders on every start. The **Dev/Seed** folder runs only when `Database:SeedDevData` is `true`, so test and development databases get sample data and production never does. The filter in `RunScripts` keeps the dev scripts out of the normal passes.
   - The data: realistic records that match the schema: the `User` and `Viewer` roles, a "Default" organization, and a user "John Doe" (`email@mail.com`) with a real password hash, linked to the organization as a `User` member. Fixed GUIDs in `SeededIds` let code and tests refer to the same rows. Every insert is guarded (`IF NOT EXISTS` / `WHERE NOT EXISTS`), so re-seeding never creates duplicates.
   - Kept up to date with the model: when registration started creating members, `SeededIds.Roles.User` and `SeededIds.Organizations.Default` were reused by the registration handler (PR #22), so new users join the same seeded organization.
2. **Seeding run inside test setup (Event-book)**: [IdentitySeederTests.cs](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/tests/SmartEventBooking.Infrastructure.IntegrationTests/Persistence/IdentitySeederTests.cs#L18) (PR #21, commits `a94cadb`, `237cb2a`; about 135 of 140 lines yours) with [IdentitySeeder.cs](https://github.com/Project-Stage-Academy/Smart-Event-Booking/blob/61548c492746e8899b71b5cb51db6a67f2ddca4b/src/api/SmartEventBooking.Infrastructure/Persistence/IdentitySeeder.cs#L34).
   - Test setup: each test opens an in-memory SQLite database, builds a real DI container with EF Core and ASP.NET Identity, creates the schema (`EnsureCreatedAsync`) and runs the app's own `IdentitySeeder`. Tests run on exactly the data the app seeds, not on hand-made mocks.
   - Scenarios: with admin settings, the seeder creates the `Admin` and `User` roles, a confirmed admin login with only the `Admin` role, and the matching domain user ("System Administrator"). Running it twice still leaves 2 roles and 1 user, so it's idempotent. Without admin settings it creates only the roles.
3. **Sample data documented for QA**: the [PR #7 description](https://github.com/SS-Academy-5564/Server/pull/7) (written by you, reviewed by the team).
   - It lists what is seeded and how to use it: the default user (`email@mail.com` / `123456`), the member roles (User, Viewer), the default organization ("Default"), and the user's membership with the User role, which is "seeded only in Development environment".

**Coverage:** artifact 1 covers a seeding module that produces realistic data for test and development environments. Artifact 2 covers automated seeding integrated into test setup. Artifact 3 covers documenting the sample data for QA.

> **Weak spot:** the dataset is small (one user, one organization, two roles) and has no edge-case records, such as an unverified user, a `Viewer`-only user, or long or Unicode names. The documentation lives in a PR description, not a README. Adding a few edge-case users to `Dev/Seed` and a "Test data" section in the README would close both.

### Order and group data from a database using query language; `key`, `junior`

> **Description**: Write database queries that order and group data according to feature requirements. Apply sorting and aggregation to return structured, meaningful results for reports, screens, and downstream processing. Verify that query output matches the expected business logic and handles common edge cases.
>
> **Outcomes**:
> - Implemented queries with ordering and grouping logic in the codebase;
> - Updated data access layer to return aggregated and sorted results;
> - Tests covering grouped and ordered query results;

**Repo:** Pcbuilder (LINQ that EF Core translates to SQL). Pulse(server) has no ordering or grouping queries of yours, and the test outcome isn't covered yet (see the note at the end).

1. **Admin users screen: sorted page plus a grouped count per user**: [GetAdminUsersQueryHandler.cs:36-50](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/Moderation/Moderation.Application/Handlers/GetAdminUsersQueryHandler.cs#L36) (commit `b7f329e`, PR #22).
   - Ordering: newest users first (`OrderByDescending(u => u.CreatedAt)`) with `Skip`/`Take` paging, plus a separate `CountAsync` for the total. All of it runs in SQL (`ORDER BY … OFFSET … FETCH`).
   - Grouping: the warning count for each user on the page is one grouped query, `Where(userIds.Contains(w.UserId)).GroupBy(w => w.UserId).Select(g => new { g.Key, Count = g.Count() })`, which becomes `GROUP BY UserId` with `COUNT(*)`. That replaces one query per user. Users with no warnings don't appear in the result and get `GetValueOrDefault(u.Id, 0)`.
2. **Build rating as a database aggregate**: [AddCommentCommandHandler.cs:74-78](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/PcBuilds/PcBuilds.Application/Handlers/AddCommentCommandHandler.cs#L74) (commit `7435d91` "add reviews and pcbuild ratings"), with the delete path in [DeleteCommentCommandHandler.cs:45](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/PcBuilds/PcBuilds.Application/Handlers/DeleteCommentCommandHandler.cs#L45).
   - After a review is saved, `Where(r => r.PcBuildId == …).AverageAsync(r => r.Rating)` computes the build's average in SQL (`AVG`), rounds it to 2 decimals and stores it on the build, so the gallery can sort and display ratings without recalculating.
   - Edge case: when a review is deleted, an empty review set is checked first, so a build with no reviews left doesn't call `AVG` on nothing.
3. **Multi-key ordering for the auto-builder's candidate lists**: [EfCoreCandidatePruner.cs:111-117](https://github.com/viktorpekhun/PcBuilder/blob/7513b6d948eb794fcc5cdf2f34729253275466a3/backend/Modules/PcBuilds/PcBuilds.Infrastructure/AutoBuilder/EfCoreCandidatePruner.cs#L111) and lines 155-194 (commit `32042bc`).
   - Power supplies are sorted by `OrderByDescending(p => p.Wattage).ThenBy(p => p.AveragePrice)` and limited with `Take(TopN * 5)`, all in SQL. The pool covers the full wattage range, and within the same wattage the cheapest comes first. Other parts use `ThenBy(AveragePrice)` as a tie-breaker, so the auto-builder gets the same order every run.

**Coverage:** artifacts 1-3 cover queries with ordering and grouping. Artifacts 1 and 2 cover data access code that returns aggregated and sorted results for a screen (admin users) and for stored data (build rating).

> **Gap: tests (not found in any repo).** None of these queries has a test. A small test on the EF Core InMemory or SQLite provider for `GetAdminUsersQueryHandler` would cover it. Seed three users with 0, 1 and 2 warnings and different `CreatedAt` values, then check the page order and the counts (including 0). That's also a candidate for the work repo.

### Implement and modify database structure; `key`, `middle`

> **Description**: Design and implement changes to the database structure based on evolving functional and non-functional requirements. Analyze data relationships and constraints to choose appropriate structures that support data integrity and performance. Modify existing schemas and related artifacts while preserving compatibility with current application behavior and stored data.
>
> **Outcomes**:
> - Updated schema definitions reflecting new requirements;
> - Implemented migration scripts adjusting existing structures;
> - Data validation results confirming structural consistency;

**Repo:** Pulse(server)

1. **Schema designed from the ER diagram, then revised with reasoned type and relationship choices**: [PR #4](https://github.com/SS-Academy-5564/Server/pull/4) "Add sql scripts based on diagram" (commit `bfefd7a`) and [PR #5](https://github.com/SS-Academy-5564/Server/pull/5) (commits `aff0e42`, `afc872c`).
   - Relationships and integrity (PR #4): `Members` links `Users` and `Organizations` with `ON DELETE CASCADE` foreign keys, so no orphan memberships are left behind. `UNIQUE (UserId, OrganizationId)` stops a user from joining the same organization twice. A unique index on `Users.Email` backs login lookups.
   - Revised for new requirements (PR #5): the hard-coded `CHECK (Role IN ('User','Viewer'))` was replaced with a `Roles` lookup table, so roles can be added without changing the schema. Keys moved to `NEWSEQUENTIALID()` (less index fragmentation than random GUIDs), and timestamps to `DATETIMEOFFSET` (time zone kept).
   - Choices argued in review: user-facing text (`Organizations.Name`, `Users.Email`) became `NVARCHAR`, while role names, refresh tokens and password hashes stayed `VARCHAR`. Your review replies explain why: "role names will contain only latin characters"; tokens are ASCII and created every time an access token expires, so the smaller type saves space; "most hashing algorithms create hash that is compatible with VARCHAR". The reviewer agreed.
2. **Migrations that change existing tables while keeping stored data and the app working**: [006_AddUserNameColumns.sql](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Tables/006_AddUserNameColumns.sql) (PR #22) and [015_AddAuditColumnsToMonitors.sql](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Tables/015_AddAuditColumnsToMonitors.sql) (PR #65, commit `e59d82e`).
   - Registration needed first and last names: `ALTER TABLE Users ADD FirstName …, LastName … NOT NULL DEFAULT ''`. Existing rows get a value, so adding a required column doesn't fail.
   - Monitor editing needed audit data: `CreatedAt` and `LastModifiedAt` were added as `DATETIMEOFFSET NOT NULL DEFAULT SYSUTCDATETIME()` (following the type convention agreed in PR #5), each under `IF NOT EXISTS` in `sys.columns`, so the script is safe on any database state and can be re-run.
   - Related artifacts updated in the same PRs: the registration `INSERT`, the monitor `UPDATE` (`LastModifiedAt = SYSUTCDATETIME()`), the `GetByIdAsync` select list and `MonitorRecord`. The old code keeps working throughout, because the new columns have defaults.
3. **Structural consistency checked on real data**: the [Deploy to Azure run](https://github.com/SS-Academy-5564/Server/actions/workflows/deploy.yml) for PR #65 ("Issue 128: Add monitor edit functionality (#65)": **success**). The deploy workflow didn't exist yet at PR #22.
   - DbUp applies the scripts in order when the API starts and records each one in its journal. A failing script stops startup and fails the deployment. The successful deploy shows the migrations ran against the existing production data and the app started on the new schema.

**Coverage:** artifact 1 covers schema definitions designed and updated for new requirements, with the relationship and type choices explained. Artifact 2 covers migrations that adjust existing tables safely. Artifact 3 covers confirmation that the structure applied cleanly.

> **Weak spot:** artifact 3 is indirect. A deployment that succeeded isn't a data validation report. A short post-migration check would make it explicit, for example `SELECT COUNT(*) FROM dbo.Monitors WHERE LastModifiedAt IS NULL` (expected 0), or a duplicate-email check before adding a unique constraint, with the output pasted into the PR. **If asked:** the `Roles` table idea and `NEWSEQUENTIALID` came up in the PR #5 review; your part was applying them and defending the `VARCHAR` choices.
