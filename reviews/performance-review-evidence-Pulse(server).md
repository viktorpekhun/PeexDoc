# Performance Review Evidence

Repo: `SS-Academy-5564/Server` · Identity: `viktorpekhun <129255792+viktorpekhun@users.noreply.github.com>` · Generated: 2026-11-24

## Software - Coding and Programming

### Manage collections of data using language; `key`, `trainee`

> **Description**: Manage collection of data in the code by creating, updating, and accessing them based on task requirements. Use appropriate collection types to store and process data correctly for the assigned functionality.
>
> **Outcomes**:
> - Implement a data collection handling in a signed module;
> - updated logic to add, modify, and retrieve collection items correctly;

- **Status:** Done
- **Verdict:** Partially covered (weak)
- **Evidence:**
  1. **Assembly-scanning handler registration.** It builds an `IEnumerable<(Type Interface, Type Implementation)>` with LINQ (`Where`, `SelectMany`, `Select`), then iterates it to register the handlers in DI.
     - Location: [Pulse.BL/DependencyInjection/ServiceCollectionExtensions.cs:11](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.BL/DependencyInjection/ServiceCollectionExtensions.cs#L11)
     - Commits: 7899af2 (Issue 28, PR #22), plus e97779b and f387c12 (Issue 68, PR #35), plus da00ed5.
     - Authorship: you wrote 25 of the 28 lines; mykhailo-bi wrote the other 3. *Spot-checked with blame.*
     - Snippet: `IEnumerable<(Type Interface, Type Implementation)> registrations = assembly.GetTypes().Where(t => t.IsClass && !t.IsAbstract).SelectMany(...)`
     - Fit with the topic: it creates and processes a collection, but it is DI plumbing, not business data.
  2. **DAL twin of the same scan.** It uses the same `IEnumerable<(Type, Type)>` and `SelectMany` over the `ICommands`/`IQueries` implementations.
     - Location: [Pulse.DAL/DependencyInjection/ServiceCollectionExtensions.cs:11](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/DependencyInjection/ServiceCollectionExtensions.cs#L11)
     - Commit: 7899af2 (PR #22). Authorship: you wrote all 25 lines.
     - Weak.
  3. **Role retrieval returning a collection.** `Task<IEnumerable<RoleRecord>> GetRolesAsync()` in `Pulse.DAL/Queries/Roles/RoleQueries.cs`, ending with `return roles.ToList();`.
     - Commits: 2dac253 and 5a1d582 (Issue 28, PR #22).
     - The file has since been removed, so this can only be cited from the commits. Weak.
  4. **Monitor edit and get-by-id (Issue 128, PR #65).** This is modify and retrieve on a single record, not on a collection. Weak.
     - Locations: [Pulse.BL/Features/Monitors/UpdateMonitor/UpdateMonitorHandler.cs:32](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.BL/Features/Monitors/UpdateMonitor/UpdateMonitorHandler.cs#L32) and `GetMonitorByIdQueryHandler.cs`.
     - Commits: ee91866, 613d8d5.
     - Authorship: you wrote all lines in both files.
- **Gaps:**
  - No code of yours creates, updates or accesses a `List`, `Dictionary` or `HashSet` as business data. The diffs were searched for `Dictionary<`, `HashSet`, `List<`, `ToDictionary`, `GroupBy`, `TryGetValue`, `.Add(` and `Concurrent`.
  - The worker did not check the PR #65 tests for collection use.
  - All evidence is weak.
- **Excluded:** None of the lines in these collection-heavy files are yours (*checked with blame*):
  - `SsrfGuard.cs`: mykhailo-bi.
  - `EmailVerificationEmailBuilder.cs`: koval.
  - `PasswordResetEmailBuilder.cs`: Olha Opanasiuk and koval.
  - `LanguageCodes.cs`: Olha Opanasiuk.
  - `GetWidgetsHandler.cs`: Oleksandra Shyshkanova and Ostap.
  - `GetMonitorsQueryHandler.cs`: Ostap, Saddy Yukino and mykhailo-bi.
  - `PagedResult.cs`: Ostap.
- **Suggestion:** Take a small task that handles a business-data collection. Two options:
  - A handler that groups an organization's monitors by status into a `Dictionary<MonitorStatus, List<...>>`.
  - Add/remove operations on a `HashSet` of monitor tags.

  Either one should come with unit tests.

### Store, reuse, and operate on basic data types; `key`, `trainee`

> **Description**: Store values using basic data types and apply simple operations to them based on task requirements. Use appropriate types for numbers, text, and logical values to ensure the program produces correct and predictable results.
>
> **Outcomes**:
> - Variables and constants implemented using appropriate basic data types;
> - Functions or code blocks performing correct operations on stored values;

- **Status:** Done
- **Verdict:** Partially covered
- **Evidence:**
  1. **Typed `int` constants and range validation for monitor settings.**
     - Location: [Pulse.API/Common/Validation/MonitorValidationRules.cs:12](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Common/Validation/MonitorValidationRules.cs#L12)
     - Commits: 613d8d5 and ee91866 (Issue 128, PR #65).
     - Authorship: you wrote all 157 lines (*spot-checked with blame*).
     - Snippet: `private const int MinPollingIntervalSeconds = 60; private const int MaxPollingIntervalSeconds = 24 * 60 * 60; ...`, used with `.InclusiveBetween(MinPollingIntervalSeconds, MaxPollingIntervalSeconds)`.
     - The same file also has `private static readonly string[] AllowedHttpMethods`, `MonitorStatus[] AllowedStatuses` and `.MaximumLength(2083)`.
     - Fit with the topic: these are constants of appropriate types, with a constant arithmetic expression and numeric range checks.
  2. **Typed values passed through the update flow.**
     - Location: [Pulse.BL/Features/Monitors/UpdateMonitor/UpdateMonitorHandler.cs:29](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.BL/Features/Monitors/UpdateMonitor/UpdateMonitorHandler.cs#L29)
     - Commit: 613d8d5 (PR #65). Authorship: you wrote all 69 lines.
     - Snippet: `(Guid id, Guid organizationId) commandResult = await _monitorCommands.UpdateAsync(new UpdateMonitorInput(..., command.Status.ToString(), command.PollingIntervalSeconds, ...), ct);`
     - Shows Guid, string, int, enum and nullable values being stored and passed along.
  3. **Registration handler: `bool` and `string` locals.**
     - Location: [Pulse.BL/Features/Auth/Registration/RegistrationHandler.cs:85](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.BL/Features/Auth/Registration/RegistrationHandler.cs#L85)
     - Commit: 7899af2 (Issue 28, PR #22).
     - Snippet: `bool userExists = await _userQueries.EmailExistsAsync(...); if (userExists) {...} string passwordHash = _passwordHasher.HashPassword(command.Password);`
     - *Orchestrator correction:* the worker credited you with the `DateTimeOffset now`/`expiresAt` arithmetic on lines 95–96. Blame shows those lines are koval's (eb9eaf3, PR #90), so they are not yours.
  4. **Seeded-ID constants.** Weak: these are named `Guid` constants with no operations on them.
     - Location: [Pulse.DAL/Common/Constants/SeededIds.cs:8](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Common/Constants/SeededIds.cs#L8)
     - Commits: eece296 and 156504d (Issue 28 work, PR #22).
     - Snippet: `public static readonly Guid User = Guid.Parse("A1000000-...-000000000001");`
- **Gaps:**
  - The only arithmetic is the constant expression `24 * 60 * 60` plus range checks.
  - Nothing shows a deliberate choice of numeric type, such as `decimal` vs `double`, or parsing and conversion.
  - The worker did not check `UpdateMonitorRequestValidatorTests` (161 lines) for boundary-value tests.
  - Evidence 3 and 4 are weak.
- **Excluded:**
  - The original 60/5/30 values and validators in `CreateMonitorRequestValidator` are by Mykhailo B (mykhailo-bi), in commits 437cc9b and 9d231de (PR #54). Your part is extracting and reusing them in `MonitorValidationRules.cs`.
  - The registration token-expiry lines are koval's (PR #90).
- **Suggestion:**
  - Cite your boundary-value tests in `Pulse.Tests.Unit` for 60, 86400, 5 and 30.
  - Or take a small task that computes on numeric types. One example is an uptime percentage (`decimal`) or a `TimeSpan`-based duration helper, with unit tests.

### Use and maintain language operators and comments; `key`, `trainee`

> **Description**: Write and update code using appropriate language operators to implement required logic for assigned tasks. Add and maintain clear comments that explain the purpose of non-obvious code sections so others can understand and modify them safely.
>
> **Outcomes**:
> - Working code using appropriate language operators;
> - Updated module with clear inline comments;

- **Status:** Done
- **Verdict:** Partially covered. Operators are covered; inline comments are thin.
- **Evidence:**
  1. **UnitOfWork ambient-session lifecycle with guard operators** (Issue 70, PR #40, "Improve UnitOfWork implementation").
     - Location: [Pulse.DAL/Common/Repository/UnitOfWork.cs:32](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Common/Repository/UnitOfWork.cs#L32)
     - Commits: 7899af2 and 8813934, plus pre-squash 649f742, a9fbf86, 8f21d44 and cf57b48.
     - Authorship: you wrote all 94 lines (*spot-checked with blame*).
     - Snippets:
       - `if (_sessionAccessor.Session is not null)`
       - `catch (Exception ex) when (ex is DbException or InvalidOperationException or ObjectDisposedException) { }` ([line 59](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Common/Repository/UnitOfWork.cs#L59))
       - `if (ReferenceEquals(_sessionAccessor.Session, this))` (line 64)
       - `if (!_committed)` (line 55)
     - Fit with the topic: it uses pattern operators (`is not null`, `is ... or ...`), an exception filter (`when`) and negation, and has complete XML docs.
  2. **UpdateMonitor handler.**
     - Location: [Pulse.BL/Features/Monitors/UpdateMonitor/UpdateMonitorHandler.cs:36](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.BL/Features/Monitors/UpdateMonitor/UpdateMonitorHandler.cs#L36)
     - Commits: ee91866 (Issue 128, PR #65), plus 613d8d5 and e59d82e. Authorship: you wrote all 69 lines.
     - Snippets: `if (existingMonitor is null) { return Result.Fail(new NotFoundError(...)); }` and the tuple deconstruction `(Guid id, Guid organizationId) commandResult = ...`.
     - The same null-pattern check is in [GetMonitorByIdQueryHandler.cs:27](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.BL/Features/Monitors/GetMonitorById/GetMonitorByIdQueryHandler.cs#L27).
  3. **Explanatory inline comments in tests.** This is the clearest "why" comment.
     - Location: [Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorRequestValidatorTests.cs:61](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorRequestValidatorTests.cs#L61)
     - Commits: ee91866 and 9f2940c (PR #65). Authorship confirmed with blame (*spot-checked*).
     - Snippet: `// "https://x.com/" (14) + 2069 chars = 2083 total`, followed by `Url = "https://x.com/" + new string('a', 2069)`. Line 72 has the matching comment for 2084.
     - Fit with the topic: the comment explains the boundary arithmetic behind the magic numbers.
  4. **Health-endpoint comment.** Weak, because it is short.
     - Location: [Pulse.API/Program.cs:80](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Program.cs#L80)
     - Commits: 12a783a and 3787ae5 (Issue 82, PR #49).
     - Snippet: `// Liveness probe endpoint for platform health checks` above `app.MapHealthChecks("/health");`.
  5. **Original registration flow.** Weak.
     - Commit: 7899af2 (Issue 28, PR #22).
     - It used `is null` and `Result.Fail` with inline comments, but those comments were task-style notes and were removed in 5edeade after review.
     - Only 23 of the 71 lines in the current [RegistrationHandler.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.BL/Features/Auth/Registration/RegistrationHandler.cs) are yours.
- **Gaps:**
  - Real inline "why" comments are rare. AGENTS.md discourages comments on self-evident code, so most of your comments are XML docs.
  - No use of `??`, `?.`, ternaries, switch expressions or bitwise operators.
  - The worker did not read the PR review discussions.
- **Excluded:**
  - The rule logic in `MonitorValidationRules.cs` (`InclusiveBetween`, `Uri.TryCreate ... && uri.Scheme == ...`, the SSRF guard) is by Mykhailo B (mykhailo-bi), from PR #54 and #55. You extracted it in 613d8d5, so blame shows 100% yours, but the logic isn't originally yours.
  - Most of the current `RegistrationHandler.cs` is by koval (kovalllllll), with 1 line by dianahavrysh.
- **Suggestion:** In `UnitOfWork`, add a "why" comment on the swallowed-rollback exception filter, explaining that it is there so the original exception isn't masked. Also use `??`, `?.` or a switch expression in a small helper you own.

### Use basic structures for storing and reusing information; `key`, `trainee`

> **Description**: Use basic language structures such as variables and simple collections to store information required for the assigned task. Reuse the stored data within the program logic to avoid duplication and keep the solution clear and consistent.
>
> **Outcomes**:
> - Source code storing data in variables and collections;
> - Program logic reusing stored values across functions;

- **Status:** Done
- **Verdict:** Partially covered
- **Evidence:**
  1. **Shared monitor validation rules** held in constants and static arrays and reused by both the Create and Update validators.
     - Location: [Pulse.API/Common/Validation/MonitorValidationRules.cs:12](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Common/Validation/MonitorValidationRules.cs#L12)
     - Reused at [CreateMonitorRequestValidator.cs:15](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Features/Monitors/CreateMonitor/CreateMonitorRequestValidator.cs#L15) and [UpdateMonitorRequestValidator.cs:11](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Features/Monitors/UpdateMonitor/UpdateMonitorRequestValidator.cs#L11).
     - Commits: 613d8d5 and ee91866 (Issue 128, PR #65).
     - Authorship (*spot-checked*): 613d8d5 adds 133 lines to `MonitorValidationRules.cs` and removes 48 duplicated lines from `CreateMonitorRequestValidator.cs`.
     - Snippet: `private static readonly string[] AllowedHttpMethods = [...]` is used both in `AllowedHttpMethods.Contains(method, StringComparer.OrdinalIgnoreCase)` and in `$"... one of: {string.Join(", ", AllowedHttpMethods)}."`.
     - Fit with the topic: each value is stored once and reused for both the check and the error message, and it is shared across validators through `ApplyMonitorNameRules`, `ApplyUrlRules` and `ApplyPollingIntervalRules`. This de-duplication matches the topic's wording.
  2. **`SeededIds` constants reused across handlers and tests.**
     - Location: [Pulse.DAL/Common/Constants/SeededIds.cs:6](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Common/Constants/SeededIds.cs#L6)
     - Commits: eece296 and 156504d, then 7899af2 (Issue 28, PR #22).
     - Authorship: you wrote all 16 lines (*spot-checked with blame*).
     - Snippet: `public static readonly Guid User = Guid.Parse("A1000000-...-000000000001");`
     - Your reuse: [RegistrationHandler.cs:123](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.BL/Features/Auth/Registration/RegistrationHandler.cs#L123) and [RegistrationHandlerTests.cs:140](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Auth/Registration/RegistrationHandlerTests.cs#L140).
  3. **Migration constants with a folder collection.** Weak to moderate.
     - Commits: 6dab241 ("move migration constants into separate class", PR #7) and dbe2294.
     - Snippet: `public static readonly string[] MigrationFolders = ...; public const string DevSeedFolder = ...;`. It replaced a private const in `DatabaseInitializer`.
     - *Orchestrator note:* the current `MigrationConstants.cs` is now entirely koval's (13 lines, checked with blame), so only the original commit counts.
  4. **Shared test fixtures.** Weak.
     - `private static readonly Guid MonitorId = Guid.NewGuid();` and `OrganizationId` are shared across the GetMonitorById and UpdateMonitor test classes.
     - Commits: 613d8d5 and fdf8f39 (PR #65).
- **Gaps:**
  - No collections (`Dictionary`, `List`, `HashSet`) are built at runtime to store and reuse computed data. Everything found is static constants or arrays.
  - Evidence 3 and 4 are weak.
- **Excluded:**
  - The original rule values in `CreateMonitorRequestValidator` are by Mykhailo B (mykhailo-bi), PR #54.
  - The current `MigrationConstants.cs` is by koval.
  - `DatabaseMigration.cs` is by Oleksandra Shyshkanova.
  - `GetDefaultOrganizationHandler` and `CreateOrganizationHandler` use your `SeededIds`, but others wrote them.
- **Suggestion:** Build a lookup (`Dictionary` or `HashSet`) once and reuse it across methods. One example is a per-run monitor lookup in the Worker, with tests.

### Apply and maintain control flow structures; `key`, `junior`

> **Description**: Apply control flow structures such as conditionals, loops, and branching logic to implement required behavior in assigned tasks. Maintain and update existing control flow to keep the code clear, correct, and aligned with changing requirements.
>
> **Outcomes**:
> - Implemented conditional and looping logic in assigned components;
> - Refactored existing control flow to remove redundant or unreachable branches;
> - Unit tests covering alternative execution paths passing successfully;

- **Status:** Done
- **Verdict:** Partially covered. Conditionals and tests are covered; the refactoring outcome is not found.
- **Evidence:**
  1. **UpdateMonitor handler: not-found guard with tests for both paths.**
     - Location: [Pulse.BL/Features/Monitors/UpdateMonitor/UpdateMonitorHandler.cs:36](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.BL/Features/Monitors/UpdateMonitor/UpdateMonitorHandler.cs#L36)
     - Commits: ee91866 and 613d8d5 (Issue 128, PR #65).
     - Snippet: `if (existingMonitor is null) { return Result.Fail(new NotFoundError("Monitor with this Id does not exist.")); }`
     - Tests: [Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorHandlerTests.cs:60](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorHandlerTests.cs#L60)
       - Not found: `HandleAsync_WhenMonitorNotFound_ReturnsNotFoundError`, `..._DoesNotCallUpdateCommand` (line 127)
       - Found: `HandleAsync_WhenMonitorExists_ReturnsUpdatedMonitor` (line 73), `..._PassesInputToCommands` (line 93), `..._CommitsUnitOfWork` (line 115)
     - Authorship: you wrote all 137 lines of the test file (*spot-checked with blame*).
     - Fit with the topic: these are unit tests covering the alternative execution paths.
  2. **Compound conditional with early return in URL validation.**
     - Location: [Pulse.API/Common/Validation/MonitorValidationRules.cs:149](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Common/Validation/MonitorValidationRules.cs#L149)
     - Commit: ee91866 (PR #65).
     - Snippet: `if (!Uri.TryCreate(url, UriKind.Absolute, out Uri? uri) || uri.Scheme != Uri.UriSchemeHttps) { return true; } return ssrfGuard.TryValidateHost(uri.Host, out _);`
     - The validator tests (`[Theory]`) are in the same PR but were not blamed.
     - Caveat: this logic was originally Mykhailo B's (PR #54 and #55), and you extracted it. See the topic on operators and comments.
  3. **Environment-based if/else-if for the migration connection string.** It has no tests.
     - Location: [Pulse.API/Program.cs:50](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Program.cs#L50)
     - Commits: 12a783a and 2956b9b (Issue 82, PR #49).
     - Snippet: `if (builder.Environment.IsDevelopment() && string.IsNullOrWhiteSpace(migrationConnectionString)) {...} else if (string.IsNullOrWhiteSpace(...)) { throw new InvalidOperationException(...); }`
     - Authorship: the condition lines are yours; the braces are by Saddy Yukino.
  4. **Script filtering branches and a dev-seed folder loop.** It has no tests.
     - Location: [Pulse.DAL/Database/DatabaseInitializer.cs:36](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Database/DatabaseInitializer.cs#L36)
     - Commits: dbe2294, 8bf55b4 and 6dab241 (PR #7).
     - Snippet: `if (!scriptName.Contains(folderFilter, ...)) { return false; } if (folderFilter == MigrationConstants.DevSeedFolder) { return true; } ...`
  5. **UnitOfWork rollback and session guards, plus the DI registration `foreach`.** Weak.
     - Locations: [UnitOfWork.cs:53](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Common/Repository/UnitOfWork.cs#L53) and [ServiceCollectionExtensions.cs:21](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.BL/DependencyInjection/ServiceCollectionExtensions.cs#L21)
     - Commits: 8813934, 649f742 and cf57b48 (PR #40); f387c12 (PR #35).
- **Gaps:**
  - No commit of yours was identified whose purpose was removing redundant or unreachable branches. The UnitOfWork `Dispose` fix (649f742, 8813934) might qualify but was not verified.
  - Looping logic is minimal, limited to simple `foreach` loops.
  - The code in items 3–5 has no dedicated tests.
  - The worker did not check PR reviews.
- **Excluded:**
  - `RegistrationHandler.cs`, lines 80–84 and 89–99: koval (PR #90).
  - The LINQ filter in `ServiceCollectionExtensions.cs`: mykhailo-bi.
  - The braces in `Program.cs` and `DatabaseInitializer.cs`: Saddy Yukino.
  - The `DatabaseInitializer` skeleton: Oleksandra Shyshkanova.
- **Suggestion:**
  - Run `git show 649f742 8813934` and `gh pr view 40` to see if the UnitOfWork fix simplified branching.
  - Or take a handler with nested if/else, flatten it with guard clauses, and add a test per path.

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
  1. **Custom domain exception `DuplicateKeyException`.** The DAL translated a SQL error into it, and the BL caught it and mapped it to a Result error.
     - Commit: 7899af2 (Issue 28, PR #22), plus follow-ups 4f708af and 5edeade.
     - Authorship: you added the file, confirmed from the diff (*spot-checked with `git show`*).
     - The class: `public class DuplicateKeyException : Exception { public string FieldName { get; } ... base($"Duplicate value for field '{fieldName}'.") }`
     - In the DAL: `catch (SqlException ex) when (ex.Number is 2627 or 2601) { throw new DuplicateKeyException("Email"); }`
     - In the BL: `catch (DuplicateKeyException ex) { return Result.Fail(new ConflictError($"A user with this {ex.FieldName} already exists.")); }`, which maps to HTTP 409.
     - The exception filter is still yours at [Pulse.DAL/Commands/Users/UserCommands.cs:44](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Commands/Users/UserCommands.cs#L44) (*spot-checked with blame*).
     - The class itself was deleted by koval, in commit f0bfb98, merged as eb9eaf3 (PR #90). It was replaced by `CreateUserResult`/`CreateUserStatus`. Cite it from commit 7899af2.
  2. **Exception-safe rollback and guarded session lifecycle in `UnitOfWork`.**
     - Location: [Pulse.DAL/Common/Repository/UnitOfWork.cs:53](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Common/Repository/UnitOfWork.cs#L53)
     - Commits: 649f742, 8f21d44, a9fbf86, cf57b48 and 8813934 (Issue 70, PR #40). Authorship: you wrote all 94 lines.
     - Snippet: `if (!_committed) { try { await _transaction.RollbackAsync(); } catch (Exception ex) when (ex is DbException or InvalidOperationException or ObjectDisposedException) { } }`, plus a constructor guard that throws `InvalidOperationException("A unit of work is already active in this scope.")`.
     - The PR #40 body says it "guards rollback in dispose against connection failures".
     - Tests: [Pulse.Tests.Unit/Common/Repository/UnitOfWorkTests.cs:77](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Common/Repository/UnitOfWorkTests.cs#L77)
       - Failure path: `Constructor_WhenSessionAlreadyActive_Throws`
       - Expected paths: `DisposeAsync_WhenNotCommitted_RollsBackAsync`, `DisposeAsync_WhenCommitted_DoesNotRollBack`
       - Authorship: you wrote all 103 lines of the test file (*spot-checked with blame*).
  3. **Result-pattern failure handling in registration.** Weak, because it is the Result pattern, not language exceptions.
     - The registration handler returns `Result.Fail(new ConflictError(...))`.
     - Test: `HandleAsync_EmailDeliveryFails_ReturnsInternalErrorWithoutLoggingToken` at [RegistrationHandlerTests.cs:213](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Auth/Registration/RegistrationHandlerTests.cs#L213). Its authorship is unverified.
- **Gaps:**
  - None of the custom exception types you wrote are in the current tree, because `DuplicateKeyException` was deleted.
  - The swallowed-rollback path in `UnitOfWork` has no test.
  - No dedicated test was found for the duplicate-key path from PR #22. This is unverified.
  - Evidence 3 is weak.
- **Excluded:**
  - `ExceptionHandlingMiddleware.cs` and its tests: Olha/Olia Opanasiuk, plus Saddy Yukino.
  - `AppError.cs` and its subclasses: Olia Opanasiuk, plus koval and dianahavrysh.
  - `MigrationFailedException.cs`: koval.
- **Suggestion:** Add a `UnitOfWorkTests` case that makes `RollbackAsync` throw a `DbException`, then asserts that `DisposeAsync` doesn't throw and still disposes the connection.

### Handle user interaction with events handlers; `junior`

> **Description**: Handle user interactions by implementing and updating event handlers that respond to actions such as clicks, input changes, or submissions. Ensure that events trigger the correct behavior, update the application state as required, and prevent unintended side effects within the assigned functionality.
>
> **Outcomes**:
> - Implemented event handlers connected to UI elements for assigned feature;
> - Updated component logic to reflect user-triggered state changes;
> - Added tests covering expected event-driven behavior;

- **Status:** Done
- **Verdict:** Not found for UI work. There is only a weak backend analogue.
  - *Orchestrator note:* the worker said "Partially covered". This repo has no UI code, so the topic's UI outcomes cannot be met here.
- **Evidence:** All of this is weak and indirect, because it is HTTP request handling for a user-submitted edit, not UI event handlers.
  1. **Update-monitor handler.** It runs when a user submits an edit, and it avoids side effects in two ways: it returns NotFound before touching any state, and it commits only inside a unit of work.
     - Location: [Pulse.BL/Features/Monitors/UpdateMonitor/UpdateMonitorHandler.cs:32](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.BL/Features/Monitors/UpdateMonitor/UpdateMonitorHandler.cs#L32)
     - Commits: 613d8d5 and ee91866 (Issue 128, PR #65). Authorship: you wrote all 69 lines.
     - Snippet: `if (existingMonitor is null) { return Result.Fail(new NotFoundError(...)); } await using IUnitOfWork uow = ...; ... await uow.CommitAsync(ct);`
  2. **Update-monitor controller.** It takes a `[Validate]` request and maps the result to HTTP.
     - Location: [Pulse.API/Features/Monitors/UpdateMonitor/UpdateMonitorController.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Features/Monitors/UpdateMonitor/UpdateMonitorController.cs)
     - Commit: 613d8d5 (PR #65).
     - Authorship: you wrote all 51 lines (*spot-checked with blame*).
  3. **Handler tests.** `HandleAsync_WhenMonitorNotFound_DoesNotCallUpdateCommand` (line 127) shows that no unintended side effect happens.
     - Location: [Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorHandlerTests.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorHandlerTests.cs)
     - Commit: PR #65. Authorship: you wrote all 137 lines.
     - `UpdateMonitorControllerTests.cs` (96 lines) is also in 613d8d5, but it was not blamed.
- **Gaps:**
  - "Event handlers connected to UI elements" and "component logic reflecting user-triggered state changes" are not supported, because there is no UI in this repo.
  - The other PRs' diffs were not read, because their subjects didn't look relevant.
- **Excluded:**
  - `UpdateMonitorStatus` (the quick enable/disable action): dianahavrysh (all 36 lines).
  - `TriggerMonitorCheck` (the manual check): Ostap (24 lines) and dianahavrysh (29 lines).
  - *Both spot-checked with blame.*
- **Suggestion:** The real evidence would be in the frontend repo, if you wrote UI event handlers there. Point a worker at that repo's path. Otherwise, you could take a small frontend task: for example, a form-submit handler with a component test.

### Reuse and encapsulate related data and behavior; `key`, `junior`

> **Description**: Group related data and behavior into cohesive units to reduce duplication and improve clarity within the assigned component. Refactor existing code to reuse common logic and expose clear interfaces that make the functionality easier to understand and extend.
>
> **Outcomes**:
> - Refactored component introducing encapsulated data structures;
> - Extracted shared logic into reusable modules;
> - Updated unit tests covering new encapsulated behavior;

- **Status:** Done
- **Verdict:** Covered
- **Evidence:**
  1. **UnitOfWork refactor (Issue 70, PR #40).** The DB connection, transaction, commit state and ambient session are encapsulated in one unit, and the interfaces are split into a handler-facing `IUnitOfWork` and a repository-facing `IDbSession`.
     - Locations: [Pulse.DAL/Common/Repository/UnitOfWork.cs:6](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Common/Repository/UnitOfWork.cs#L6) and [DbSessionAccessor.cs:3](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Common/Repository/DbSessionAccessor.cs#L3)
     - Commits: 8813934, plus 649f742, a9fbf86, 16e2ae5, 8f21d44 and cf57b48.
     - Authorship (*spot-checked with blame*): you wrote all 94 lines of `UnitOfWork.cs` and all 6 lines of `DbSessionAccessor.cs`.
     - Snippet: `public class UnitOfWork : IUnitOfWork, IDbSession, IDisposable { private readonly DbConnection _connection; private readonly DbTransaction _transaction; ... _sessionAccessor.Session = this;`
     - Repositories now resolve the session through the accessor, for example [UserCommands.cs:23](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Commands/Users/UserCommands.cs#L23): `IDbSession session = _sessionAccessor.Session ?? throw new InvalidOperationException("No active unit of work.");`
     - The refactor touched `UserCommands`, `MemberCommands`, `RegistrationHandler` and the factories.
     - PR #40 body: "splits `IUnitOfWork` into handler-facing (`IUnitOfWork`) and repository-facing (`IDbSession`) interfaces... fully removing `Connection`/`Transaction` from the handler's world."
     - Fit with the topic: this is a refactored component that introduces an encapsulated data structure behind a clear interface.
  2. **Tests for the encapsulated behavior.** About 9 `[Fact]`/`[Theory]` cases cover the commit, rollback, cleanup and guard lifecycle. `RegistrationHandlerTests` was updated in the same work.
     - Location: [Pulse.Tests.Unit/Common/Repository/UnitOfWorkTests.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Common/Repository/UnitOfWorkTests.cs)
     - Commits: 649f742, 16e2ae5 and cf57b48 (PR #40). Authorship: you wrote all 103 lines (*spot-checked*).
     - Fit with the topic: this is "updated unit tests covering new encapsulated behavior".
  3. **Generic handler registration (Issue 68, PR #35).** Shared logic was extracted into a reusable module.
     - Locations: [Pulse.BL/DependencyInjection/ServiceCollectionExtensions.cs:9](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.BL/DependencyInjection/ServiceCollectionExtensions.cs#L9) and [Pulse.BL/Common/Handlers/IAsyncHandler.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.BL/Common/Handlers/IAsyncHandler.cs)
     - Commits: e97779b, plus test renames in 54c00aa and 488fdff.
     - What changed: e97779b deleted the per-handler `ILoginHandler`/`IRegistrationHandler` and the empty `IHandler` marker. Handlers now implement the shared generic `IAsyncHandler<TCommand,TResult>`, and the controllers and tests were updated (12 files, +49/−66, *spot-checked*).
     - Authorship: you wrote 25 of the 28 lines in `ServiceCollectionExtensions.cs`; mykhailo-bi wrote 3.
  4. **Monitor validation rules extracted into a shared module (PR #65).** It is reused by the Create and Update validators. See the topic on basic structures for storing and reusing information.
     - Location: [Pulse.API/Common/Validation/MonitorValidationRules.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Common/Validation/MonitorValidationRules.cs)
     - Commit: 613d8d5. It adds 133 lines and removes 48 duplicated lines from `CreateMonitorRequestValidator`.
- **Gaps:**
  - `AddHandlersFromAssembly` has no dedicated unit test.
  - The ambient-session design was partly prompted by Copilot and CodeRabbit review comments (a9fbf86, "to fix copilot comments"). The implementation is yours.
  - No domain-level value object or entity refactor was found.
- **Excluded:**
  - 3 lines of `ServiceCollectionExtensions.cs`: mykhailo-bi.
  - The original rule logic in `MonitorValidationRules`: Mykhailo B (PR #54 and #55).
- **Suggestion:** Add a unit test asserting that `AddHandlersFromAssembly` registers command and query handlers as scoped.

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
  1. **LINQ iterator pipeline plus `foreach` deconstruction for handler registration (BL).** It uses `Where`, `SelectMany`, `Select` and tuple deconstruction in `foreach`, with no manual indexing.
     - Location: [Pulse.BL/DependencyInjection/ServiceCollectionExtensions.cs:14](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.BL/DependencyInjection/ServiceCollectionExtensions.cs#L14)
     - Commits: 7899af2 (Issue 28, PR #22), f387c12 (Issue 68, PR #35), plus e97779b and 5a1d582.
     - Authorship: lines 14, 15, 16, 19 and 21 are yours (*spot-checked with blame*).
     - Snippet: `assembly.GetTypes().Where(t => t.IsClass && !t.IsAbstract).SelectMany(t => t.GetInterfaces().Where(...).Select(i => (Interface: i, Implementation: t)));` and `foreach ((Type iface, Type impl) in registrations) ...`
  2. **The same pattern in the DAL.** `.Where(...).SelectMany(t => t.GetInterfaces().Where(i => i.Assembly == assembly && i != typeof(ICommands) ...).Select(...))`, followed by `foreach ((Type? iface, Type? impl) in registrations)`.
     - Location: [Pulse.DAL/DependencyInjection/ServiceCollectionExtensions.cs:11](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/DependencyInjection/ServiceCollectionExtensions.cs#L11)
     - Commit: 7899af2 (PR #22). Authorship: lines 11–18 are yours.
  3. **Refactor of the iterator filter in PR #35.** Weak. The filter was tightened to `i.IsGenericType && i.GetGenericTypeDefinition() == handlerType`. This refactors iterator logic but does not convert an index loop.
     - Commits: f387c12 and e97779b.
     - PR #35 body: "ServiceCollectionExtensions scans for closed generics of IAsyncHandler<,>".
  4. **Migration-folder loop.** Weak. A plain `foreach (var folder in MigrationConstants.MigrationFolders)`, not blamed against the current file.
     - Commits: dbe2294 and 6dab241 (PR #7).
  5. **Data-driven tests.** Weak: they iterate over test cases but do not validate iteration behavior. Example: `[Theory]`/`[InlineData(59)]`/`[InlineData(86_401)]` in the monitor validator tests.
     - Commit: ee91866 (PR #65).
- **Gaps:**
  - No `for`/index loop of yours was refactored into an iterator.
  - No tests validate iteration or traversal.
  - The only collections traversed are reflection types in the DI wiring, not feature or data-processing logic.
  - The worker did not check the BL feature handlers or the Worker.
- **Excluded:** Line 17 of the BL `ServiceCollectionExtensions.cs` is by mykhailo-bi (commit 3e5ee4f).
- **Suggestion:**
  - Add a unit test that builds a `ServiceCollection`, calls `AddHandlersFromAssembly`, and asserts with `Assert.All` that every closed `IAsyncHandler<,>` implementation resolves.
  - Or write a `Select`-based mapping of entity lists to DTOs in a feature handler, with a test.

### Create and use custom exceptions; `middle`

> **Description**: Design and implement custom exception types that represent specific error scenarios within the application domain. Replace generic error handling with these exceptions to make failure cases explicit and easier to understand. Structure exception usage consistently across modules to improve readability, traceability, and support for troubleshooting.
>
> **Outcomes**:
> - Implement custom exception classes integrated into modules;
> - Refactor existing error handling to use custom exceptions;
> - Unit tests covering custom exception scenarios;

- **Status:** Done
- **Verdict:** Partially covered. You wrote one real custom exception, with a test, and it was later removed from `main`.
- **Evidence:**
  1. **`DuplicateKeyException`**, a custom `Exception` subclass carrying `FieldName`.
     - File: `Pulse.DAL/Exceptions/DuplicateKeyException.cs`, added in 7899af2 (Issue 28, PR #22, with pre-squash commits 5edeade and 4f708af). Cite it with `git show 7899af2:Pulse.DAL/Exceptions/DuplicateKeyException.cs`.
     - Authorship: the diff shows the file was new in your commit (*spot-checked*).
     - PR #22 body: "`DuplicateKeyException` for translating SQL unique constraint violations into domain errors".
     - Snippet: `public class DuplicateKeyException : Exception { public string FieldName { get; } public DuplicateKeyException(string fieldName) : base($"Duplicate value for field '{fieldName}'.") {...} }`
  2. **Generic `SqlException` replaced by the domain exception in the DAL.** This is the "refactor error handling" outcome.
     - The 7899af2 version of `UserCommands.cs` has `catch (SqlException ex) when (ex.Number is 2627 or 2601) { throw new DuplicateKeyException("Email"); }`.
     - The filter line is still yours in the current file at [Pulse.DAL/Commands/Users/UserCommands.cs:44](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Commands/Users/UserCommands.cs#L44). The throw was later changed by koval (Artem Koval).
  3. **Cross-layer mapping in the BL** (7899af2 version of `RegistrationHandler.cs`).
     - Snippet: `catch (DuplicateKeyException ex) { return Result.Fail(new ConflictError($"A user with this {ex.FieldName} already exists.")); }`
     - This gives a traceable path from the DAL failure to HTTP 409.
  4. **Unit test for the custom exception scenario.**
     - Test: `Register_DuplicateEmail_ReturnsConflictErrorAndMemberIsNotCreated` in `Pulse.Tests.Unit/Features/Auth/Registration/RegistrationHandlerTests.cs`.
     - Added in 7899af2 (*spot-checked from the diff*), and renamed to `HandleAsync_...` in 488fdff/f387c12 (PR #35).
     - Snippet: `.ThrowsAsync(new DuplicateKeyException("Email")); ... result.Errors.Should().ContainSingle(e => e is ConflictError); _memberCommands.Verify(..., Times.Never);`
     - Later edited by dianahavrysh (PR #74).
  5. **Consistent use of typed `AppError` results with tests (PR #65).** Weak: these are Result types, not exceptions.
     - Snippet: `Result.Fail(new NotFoundError("Monitor with this Id does not exist."))`, tested by `HandleAsync_WhenMonitorNotFound_ReturnsNotFoundError`.
- **Gaps:**
  - `DuplicateKeyException` was deleted by koval (f0bfb98, merged as eb9eaf3, PR #90) and replaced with a result-based approach, so cite the 7899af2 version.
  - Only one custom exception class is yours, so the plural "types" and "consistently across modules" are thin.
  - AGENTS.md prefers the Result pattern over exceptions for business failures, which limits how much more exception-based evidence there can be in this repo.
  - Evidence 5 is weak.
- **Excluded:**
  - `MigrationFailedException.cs`: koval (Artem Koval), commits a8c771c and a3fc7a6.
  - The `AppError` hierarchy: Olha Opanasiuk (562135c, Issue 39), with later edits by Artem Koval and dianahavrysh.
  - `ExceptionHandlingMiddleware` and its tests: Olha Opanasiuk, plus Saddy Yukino.
- **Suggestion:** Add a domain exception for an unexpected infrastructure failure, for example a monitor-check failure in `Pulse.Worker`, which fits AGENTS.md because it is not an expected business error. Test that it is logged and handled, or mapped by `ExceptionHandlingMiddleware`.

## Software - Libraries Integration

### Generate documentation through tools or libraries; `key`, `middle`

> **Description**: Generate and maintain documentation using available tools or libraries to reflect the current structure and usage of the codebase. Decide how to structure the documentation content so it clearly explains public interfaces, the configuration options, and expected behaviors. Keep documentation aligned with code changes to support onboarding, integration, and long-term maintainability.
>
> **Outcomes**:
> - Configured automated documentation generation within the codebase;
> - Added structured documentation comments to public modules and interfaces;
> - Updated documentation outputs reflecting recent code changes;

- **Status:** Done
- **Verdict:** Partially covered. Structured doc comments are yours; doc generation and doc outputs are not.
- **Evidence:**
  1. **Complete XML doc comments on public interfaces.** Commit 4f708af, "chore: add documentation for public methods" (part of PR #22, Issue 28, merged as 7899af2).
     - Scope: 16 files, +83 lines, all doc comments. The files include `IRegistrationHandler`, `IUserCommands`, `IUserQueries`, `IMemberCommands`, `IUnitOfWork`, `IUnitOfWorkFactory`, `RegistrationController` and `ValidateRequestActionFilter`.
     - Authorship: [Pulse.DAL/Common/Repository/IUnitOfWorkFactory.cs:7](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Common/Repository/IUnitOfWorkFactory.cs#L7) is entirely yours (14 lines, *spot-checked with blame*). `IUnitOfWork.cs` is also entirely yours.
     - Snippet: `/// <summary>Creates a new unit of work with an open connection and an active transaction.</summary> /// <param name="ct">...</param> /// <returns>A new <see cref="IUnitOfWork"/>...</returns>`
     - The original `IUserCommands` had `/// <exception cref="Pulse.DAL.Exceptions.DuplicateKeyException">`. The blocks are complete (summary, param, returns, exception), as AGENTS.md requires.
     - `IPasswordHasher.cs` has moved since, so cite it from the 4f708af diff.
  2. **Docs kept aligned with a code change.** Weak, because it is small.
     - Location: [IUnitOfWorkFactory.cs:10](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Common/Repository/IUnitOfWorkFactory.cs#L10)
     - Commit: 8813934 (Issue 70, PR #40) added `<param name="isolationLevel">` when the signature changed.
  3. **Volume: about 184 of the roughly 2,938 `///` lines at HEAD blame to you** (about 6%). They are mostly the registration and unit-of-work interfaces.
- **Gaps:**
  - No automated doc generation is yours: there is no `GenerateDocumentationFile`, DocFX or similar.
  - None of the OpenAPI/Scalar setup is yours.
  - None of the AGENTS.md documentation policy is yours: its whole history is by Mykhailo B and mykhailo-bi (*spot-checked*).
  - No updated doc outputs.
  - The doc comments are limited to a single feature area.
- **Excluded:**
  - OpenAPI (`AddNativeOpenApi` and transformers): koval (5c184a6, PR #21, Issue 45).
  - `MapScalarApiReference`: Saddy Yukino (bf19d8f).
  - `MapOpenApi` scaffold: mykhailo-bi (80aa7a7).
  - AGENTS.md and its doc-comment rules (f0a5864, e183c43, PR #53, PR #60): Mykhailo B / mykhailo-bi.
  - Repo-wide XML doc commits by others:
    - Mykhailo B: ff3a45b, b0a0b05, 9f3ede3, 65cac63, ff40d49, 03ac5b4
    - dianahavrysh: 4f9b1fb, a5d0c68, b20026a, 129e8ce
    - Artem Koval: 384d937, e40fc3d
    - Olia: 5be87f1
- **Suggestion:** Enable `<GenerateDocumentationFile>true</GenerateDocumentationFile>` in a `Directory.Build.props`, and treat CS1591 (missing XML doc comment) as a warning or error. Then wire the XML comments into the OpenAPI document so Scalar shows them. Together these cover the "configured automated generation" and "updated outputs" outcomes.

### Simplify database management using libraries; `key`, `middle`

> **Description**: Design and employ library-based abstractions to simplify how the application draws its databases. Analyze existing data access patterns, choose appropriate library capabilities, and structure usage to reduce repetitive code and configuration. Own the approach for organizing database interactions so that data operations are clear, more consistent, and easier to evolve.
>
> **Outcomes**:
> - Integrated data access library into application code;
> - Refactored data access modules to use standardized abstractions;
> - Design note describing chosen database interaction approach;

- **Status:** Done
- **Verdict:** Partially covered. Standardized abstractions and the refactor are yours; the library integration is someone else's; the design note is only a PR description.
- **Evidence:**
  1. **Unit of Work and ambient DB session abstraction over Dapper/SqlClient** (Issue 70, PR #40).
     - Locations: [Pulse.DAL/Common/Repository/UnitOfWork.cs:6](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Common/Repository/UnitOfWork.cs#L6), [IDbSession.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Common/Repository/IDbSession.cs), [UnitOfWorkFactory.cs:19](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Common/Repository/UnitOfWorkFactory.cs#L19) and [DbSessionAccessor.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Common/Repository/DbSessionAccessor.cs).
     - Commits: 8813934 (squash), plus a9fbf86, 649f742, 8f21d44, 0181320, 16e2ae5 and cf57b48. Base: 7899af2 (PR #22).
     - Authorship: you wrote all 9 files in `Pulse.DAL/Common/Repository`, 190 lines in total (*spot-checked with blame*).
     - Snippets: `await connection.OpenAsync(ct); DbTransaction transaction = await connection.BeginTransactionAsync(isolationLevel, ct);` and `_sessionAccessor.Session = this;`
     - Fit with the topic: repositories no longer open or pass around connections.
  2. **Dapper commands refactored to use the session abstraction** (PR #40).
     - Location: [Pulse.DAL/Commands/Users/UserCommands.cs:23](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Commands/Users/UserCommands.cs#L23)
     - Commit: 8813934. The same commit also changed `MemberCommands`.
     - Authorship: lines 11–16, 23–25 and 39 are yours.
     - Snippet: `IDbSession session = _sessionAccessor.Session ?? throw new InvalidOperationException("No active unit of work.");`, then `transaction: session.Transaction`
     - Fit with the topic: this is the "refactored data access modules to use standardized abstractions" outcome.
  3. **Convention-based DI registration of DAL commands and queries** (Issue 28, PR #22).
     - Location: [Pulse.DAL/DependencyInjection/ServiceCollectionExtensions.cs:9](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/DependencyInjection/ServiceCollectionExtensions.cs#L9)
     - Commits: 7899af2, plus 2dac253, 1792d2b and 6f57f3b.
     - Authorship: you wrote all 25 lines, plus the `ICommands` and `IQueries` marker interfaces.
     - Snippet: `AddCommandsAndQueriesFromAssembly ... typeof(ICommands).IsAssignableFrom(t) || typeof(IQueries)... services.AddScoped(iface, impl)`
     - Fit with the topic: it removes per-repository DI configuration.
  4. **Design rationale in the PR #40 description.** This is the closest thing to a design note. Weak, because it is not a standalone document.
     - Quote: "splits `IUnitOfWork` into handler-facing and repository-facing (`IDbSession`)... ambient session pattern via `IDbSessionAccessor` so repositories resolve the active session from DI... removes Connection/Transaction from the handler's world."
  5. **UnitOfWork tests**, covering commit, rollback and cleanup.
     - Location: `Pulse.Tests.Unit/Common/Repository/UnitOfWorkTests.cs`, updated in 8813934. Authorship: you wrote all 103 lines.
- **Gaps:**
  - You did not integrate the data-access library itself: Dapper, the connection factory and DbUp were all added by others.
  - The UoW is a hand-written abstraction on top of the libraries; you did not adopt a new library capability.
  - No standalone design note exists.
  - SQL is still hand-written in each method, with a repeated `session ?? throw` pattern.
  - In `UserCommands.cs`, lines 4, 10, 13–17, 28 and 31–37 are koval's.
- **Excluded:**
  - The Dapper infrastructure (`IDbConnectionFactory`, `SqlConnectionFactory`): Oleksandra/Sasha Shyshkanova (8a0f565, merged as c2d41d6, PR #6).
  - The DbUp migration setup, `DatabaseInitializer` and `DatabaseMigration`: Artem Koval (a3fc7a6).
  - The connection-factory extension: koval (5ade02b).
  - The solution scaffold: Mykhailo B (PR #2).
  - The login query code: dianahavrysh.
  - The worker UoW scope fix: Ostap (8ed3bfa, PR #91). It shows your abstraction is used in `PollerWorker`.
- **Suggestion:**
  - Write `docs/data-access.md` explaining the UoW, `IDbSession`, the ambient accessor, the `ICommands`/`IQueries` scanning, and why you chose Dapper over EF.
  - Add a shared Dapper helper that resolves the session and builds a `CommandDefinition` with the transaction and cancellation token. It would remove the repeated `session ?? throw` / `transaction:` boilerplate.
  - Also check the Doc repo's issues #68 and #70.

### Validate data with tools and libraries; `middle`

> **Description**: Design and implement data validation logic using appropriate tools and libraries to enforce input constraints and business rules. Analyze validation requirements, choose suitable approaches, and integrate them into the application flow to prevent incorrect or inconsistent data from propagating. Evaluate validation coverage and edge cases to ensure data integrity across defined boundaries.
>
> **Outcomes**:
> - Implemented validation rules integrated into application modules;
> - Refactored data models to enforce structured constraints;
> - Automated tests covering validation scenarios and edge cases;

- **Status:** Done
- **Verdict:** Covered for validation rules and tests. The "refactored data models" outcome is weak.
- **Evidence:**
  1. **Registration validation with a reusable password-rules extension, plus tests** (Issue 28, PR #22). Built with FluentValidation.
     - Locations:
       - [Pulse.API/Features/Auth/Registration/RegistrationRequestValidator.cs:10](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Features/Auth/Registration/RegistrationRequestValidator.cs#L10)
       - [Pulse.API/Common/Validation/PasswordValidationRules.cs:7](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Common/Validation/PasswordValidationRules.cs#L7)
       - [Pulse.Tests.Unit/Features/Auth/Registration/RegistrationRequestValidatorTests.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Auth/Registration/RegistrationRequestValidatorTests.cs)
     - Commits: 7899af2 and 0f3506b. `MustContainUppercase` first appears in your commit 0979bfa.
     - Authorship: you wrote all lines in all three files (31, 21 and 150 lines; *spot-checked with blame*).
     - Snippets: `RuleFor(r => r.Email).NotEmpty()...MaximumLength(256)...EmailAddress()`, `RuleFor(r => r.Password)...MinimumLength(8).MaximumLength(256).MustContainUppercase().MustContainLowercase().MustContainDigit();` and `public static IRuleBuilderOptions<T, string> MustContainUppercase<T>(...) => rule.Matches(@"[A-Z]")`
     - Tests: 12 `[Fact]` tests, for example `Validate_EmailExceeds256Chars_FailsWithLengthMessage`, `Validate_PasswordUnder8Chars_...` and `Validate_PasswordMissingDigit_...`.
     - Fit with the topic: these are original rules, with a reusable rule set and tests for edge cases.
  2. **Update-monitor validation: shared rule set, new status rule, and a 206-line test suite** (Issue 128, PR #65).
     - Locations:
       - [Pulse.API/Common/Validation/MonitorValidationRules.cs:35](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Common/Validation/MonitorValidationRules.cs#L35)
       - [Pulse.API/Features/Monitors/UpdateMonitor/UpdateMonitorRequestValidator.cs:11](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Features/Monitors/UpdateMonitor/UpdateMonitorRequestValidator.cs#L11)
       - [Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorRequestValidatorTests.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorRequestValidatorTests.cs)
     - Commits: 613d8d5, 9f2940c, e59d82e and fdf8f39 (merged as ee91866).
     - Authorship: you wrote all 206 lines of the test file (*spot-checked with blame*).
     - What is yours (*verified*): `ApplyStatusRules`, the `AllowedStatuses` whitelist, the extraction into shared extension methods, the update validator, and its tests. The pre-extraction `CreateMonitorRequestValidator` has no status rule.
     - Snippet: `.IsInEnum().WithMessage("Status must be a valid monitor status.").Must(status => AllowedStatuses.Contains(status))`
     - Tests: `[Theory]` boundary cases, for example `Validate_UrlAtMaxLength_...`, `Validate_UrlExceedsMaxLength_...`, `Validate_PollingIntervalAtBounds_...`, `Validate_DisallowedStatus_...` and `Validate_UnsupportedHttpMethod_...`.
  3. **Business-rule check in the update handler, with tests.** Weak, because it is a single existence check.
     - Location: [Pulse.BL/Features/Monitors/UpdateMonitor/UpdateMonitorHandler.cs:34](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.BL/Features/Monitors/UpdateMonitor/UpdateMonitorHandler.cs#L34)
     - Snippet: `if (existingMonitor is null) return Result.Fail(new NotFoundError(...))`
     - Tests: you wrote the handler tests (137 lines) and the controller tests (96 lines).
  4. **Email-uniqueness validation through the `DuplicateKeyException` → `ConflictError` mapping** (7899af2, PR #22). See the "Create and use custom exceptions" topic. The PR body says: "Email uniqueness is validated".
- **Gaps:**
  - "Refactored data models to enforce structured constraints" is weak. There are no DB `CHECK` constraints or model-level constraint changes of yours; the only refactor is the validation-rule extraction.
  - None of the `[Validate]`/`[AutoValidate]`/`ValidateRequestActionFilter` infrastructure is yours. c33be0f only synced the filter from main.
  - The worker did not read the PR #22 and #65 review discussions.
- **Excluded:**
  - The original monitor rules (name, URL, method, result path, polling ranges), the HTTPS-only check (a6cae3b) and the SSRF protection (PR #55): Mykhailo B (mykhailo-bi). Blame credits them to you only because you extracted them.
  - The Login, PasswordReset, EmailVerification, widget and options validators and their tests: others. None of their lines are yours.
- **Suggestion:**
  - Add a migration with `CHECK` constraints on monitor polling interval, timeout and name length, so the DB mirrors the API validation. That would cover the "structured constraints" outcome.
  - Check `gh pr view 22 --comments` and `gh pr view 65 --comments` for review discussion of validation design.

## Software - Development Environment

### Manage project dependencies with package managers; `key`, `junior`

> **Description**: Manage project dependencies using package managers to add, update, and remove libraries required for assigned features or fixes. Resolve version conflicts and ensure compatibility between dependencies and existing codebase. Keep dependency definitions consistent and up-to-date to prevent build or runtime issues.
>
> **Outcomes**:
> - Updated dependency configuration with required libraries;
> - Resolved version conflicts and adjusted dependency constraints in codebase;
> - Regenerated lock file reflecting consistent dependency tree;

- **Status:** Done
- **Verdict:** Partially covered. Adding, removing and version-aligning packages is evidenced; the lock-file outcome cannot be met, because the repo has no lock files.
- **Evidence:**
  1. **Added the Azure managed-identity package and fixed a SqlClient version mismatch** (Issue 82, PR #49).
     - Location: [Pulse.DAL/Pulse.DAL.csproj:6](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Pulse.DAL.csproj#L6)
     - Commits: ad8bca6 ("install designated package for Active Directory Managed Identity to work") and ea2956b ("fix package versions mismatch"), merged as 12a783a.
     - Authorship: lines 6–7 are yours (*spot-checked with blame*).
     - Snippet: `<PackageReference Include="Microsoft.Data.SqlClient" Version="7.0.2" />` and `<PackageReference Include="Microsoft.Data.SqlClient.Extensions.Azure" Version="7.0.2" />`. SqlClient went from 7.0.0 to 7.0.2 to match the extension.
     - Fit with the topic: you added a library a feature required and resolved a version incompatibility.
  2. **Replaced a package with a framework reference in the Worker** (PR #49).
     - Location: [Pulse.Worker/Pulse.Worker.csproj:11](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Worker/Pulse.Worker.csproj#L11)
     - Commits: 204a543, merged as 12a783a. Authorship: line 11 is yours.
     - Change: `-<PackageReference Include="Microsoft.Extensions.Hosting" Version="10.0.5" />` became `+<FrameworkReference Include="Microsoft.AspNetCore.App" />`. It was needed for the Worker's `/health` endpoint on Azure.
     - Fit with the topic: you removed a library and kept the dependency definitions consistent.
  3. **Registration-feature package changes** (Issue 28, PR #22). Weak: the later commits are mostly cleanup, and the current file was not blamed.
     - Location: `Pulse.BL/Pulse.BL.csproj`
     - Commits: 5a1d582, eece296, 0f3506b and 22fd0d5.
     - Changes: 5a1d582 added `Microsoft.AspNetCore.Identity 2.3.11`. eece296 replaced it with `<FrameworkReference Include="Microsoft.AspNetCore.App" />`. 0f3506b regrouped the `FluentResults`/`Resend` references.
- **Gaps:**
  - The repo has no `packages.lock.json`, `Directory.Packages.props`, `Directory.Build.props`, `global.json`, `nuget.config` or Dependabot config (*spot-checked*). So "regenerated lock file" and "dependency constraints" beyond per-project versions can't be shown.
  - Only one version conflict is evidenced (SqlClient 7.0.0 → 7.0.2).
  - The merge commit a1c4607, which touches project files, was not inspected.
- **Excluded:** Other people's package changes:
  - DAL `dbup-sqlserver` / `Microsoft.Extensions.*`: Oleksandra Shyshkanova (c2d41d6)
  - `Microsoft.OpenApi` vulnerability fix: Oleksandra Shyshkanova (7b36087)
  - FluentValidation: Saddy Yukino (b98f74d)
  - Email/password-reset/OpenAPI packages: koval
  - JWT/Worker packages: Ostap
  - Login packages: dianahavrysh
  - Error-handling packages: Olia
  - Initial project files: mykhailo-bi
- **Suggestion:** Enable `<RestorePackagesWithLockFile>true</RestorePackagesWithLockFile>`, or central package management with `Directory.Packages.props`. Commit the generated `packages.lock.json` files and switch the Docker and CI restores to `--locked-mode`. A NuGet Dependabot config would also fit.

### Containerize application for simplified distribution; `middle`

> **Description**: Containerize the application to package in its runtime, dependencies, and configuration into a portable unit for distribution. Define the container structure and runtime boundaries so the application runs consistently across different environments. Validate that containerized application starts, executes core flows, and can be shared for testing or deployment without additional local setup.
>
> **Outcomes**:
> - Container configuration files added to repository;
> - Application builds and runs successfully in container;
> - Startup and environment configuration adapted for container runtime;

- **Status:** Done
- **Verdict:** Partially covered. Others created the container files; you adapted the startup for the container runtime and built the image pipeline. Present this as adapting and operationalizing the containers, not creating them.
- **Evidence:**
  1. **Pipeline that builds, publishes and deploys the container images** (Issue 82, PR #49).
     - Location: [.github/workflows/deploy.yml:13](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/.github/workflows/deploy.yml#L13)
     - Commit: 12a783a. Authorship: you wrote all 58 lines (*spot-checked with blame*).
     - It runs a matrix of `pulse-backend` (`Pulse.API/Dockerfile`) and `pulse-worker` (`Pulse.Worker/Dockerfile`) through `docker/build-push-action@v6`, pushes to `ghcr.io/ss-academy-5564/<image>:latest` and `:${{ github.sha }}`, then calls the Azure webhooks.
     - A comment explains the build context: "Both Dockerfiles COPY Pulse.slnx and every .csproj from the repo root, so the build context must be the repo root".
     - *Orchestrator check:* the 5 most recent `Deploy to Azure` runs all completed successfully (latest 2026-08-14, `gh run list`). This shows the images build and deploy.
  2. **CI job that checks both containers build on every PR** (Issue 95, PR #50).
     - Location: [.github/workflows/build-and-test.yml:5](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/.github/workflows/build-and-test.yml#L5)
     - Commits: a927d6e, ae1ed89 and 2848434. Authorship: you wrote all 39 lines (*spot-checked*).
     - The `build-images` job builds both Dockerfiles with `push: false`, and `unit-tests` depends on it (`needs: build-images`).
  3. **API startup adapted for the container runtime** (PR #49).
     - Location: [Pulse.API/Program.cs:23](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Program.cs#L23)
     - Commits: 3787ae5 ("move cors to config and add healthcheck") and 2956b9b ("separate migration strings"), merged as 12a783a.
     - Changes: `builder.Services.AddHealthChecks();` and `app.MapHealthChecks("/health");` (lines 80–81). CORS origins moved from a hardcoded `localhost:4200` to `Cors:AllowedOrigins` in config. `MigrationConnection` became required outside Development, falling back to `DefaultConnection` in Development.
  4. **Worker adapted so its container stays alive on Azure** (PR #49).
     - Location: [Pulse.Worker/Program.cs:63](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Worker/Program.cs#L63)
     - Commit: 204a543 ("add http health endpoint for worker so it won't shut down in azure"). Authorship: lines 63–75 are yours (*spot-checked*).
     - Snippet: `services.AddHealthChecks(); builder.ConfigureWebHostDefaults(webBuilder => { webBuilder.Configure(app => { app.UseRouting(); app.UseEndpoints(e => e.MapHealthChecks("/health")); }); });`
     - The same work switched the Worker project file to the web SDK and added the worker's port mapping `8081:8080` to `docker-compose.yml`.
  5. **README update on local connection-string setup** (PR #49, 4 lines). Weak.
- **Gaps:**
  - You did not create the container files: the Dockerfiles, `.dockerignore` and the original `docker-compose.yml`.
  - No test runs the core flows inside a running container. The deploy runs show the images build and deploy, not that the flows work.
  - Your `docker-compose.yml` change is only a 2-line port mapping.
  - `.env.example` was not checked.
- **Excluded:**
  - `Pulse.API/Dockerfile`, `Pulse.Worker/Dockerfile` and `.dockerignore`: Saddy Yukino / pichus (all lines, *spot-checked*). Commits 76560f4, 8bf1bd5, a20951f, 06f8303 and 0ae72dc, merged as bdf84b9 (PR #24, "Issue 41: Containerize the backend part of the application with docker").
  - `docker-compose.yml`: created in PR #24, then edited by dianahavrysh (PR #25) and Ostap (PR #88 and the worker-to-API commits).
  - `format.yml`: Saddy Yukino / pichus.
- **Suggestion:** Add a container smoke test to CI. It would run `docker compose up`, poll `/health` on the API and the Worker, and make one login request against the container. A README section on running the app in Docker would also help.

## Software - Framework Implementation

### Manage applications with framework command line interfaces; `key`, `trainee`

> **Description**: Use framework command line interfaces to create, run, and update application components based on the assigned task. Execute common commands to manage configuration, build processes, and local application lifecycle following team conventions.
>
> **Outcomes**:
> - Updated project configuration via CLI commands;
> - Generated and modified application files;

- **Status:** Done
- **Verdict:** Partially covered (weak). Git can't prove a CLI was used, so this is inferred from the shape of the changes and from CI commands.
- **Evidence:**
  1. **Package added to project config, consistent with `dotnet add package`** (PR #49). Inferred.
     - Location: [Pulse.DAL/Pulse.DAL.csproj:7](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Pulse.DAL.csproj#L7)
     - Commits: ad8bca6 ("install designated package for Active Directory Managed Identity to work") and ea2956b (version alignment).
     - Authorship: verified with blame.
     - Snippet: `<PackageReference Include="Microsoft.Data.SqlClient.Extensions.Azure" Version="7.0.2" />`
  2. **CI workflow running the `dotnet` CLI for restore and test** (PR #50).
     - Location: [.github/workflows/build-and-test.yml:37](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/.github/workflows/build-and-test.yml#L37)
     - Commit: a927d6e. Authorship: you wrote all 39 lines (*verified earlier*).
     - Snippet: `dotnet-version: '10.x'`, `- run: dotnet restore Pulse.slnx`, `- run: dotnet test Pulse.slnx --no-restore --verbosity normal`
     - Fit with the topic: this matches "manage ... build processes".
  3. **Image build pipeline** in [.github/workflows/deploy.yml](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/.github/workflows/deploy.yml) (PR #49). You wrote all 58 lines. It builds with Docker, not the `dotnet` CLI directly.
  4. **Worker project file changed** (PR #49). Weak: the BOM and whitespace changes point to an IDE edit, not the CLI.
     - Location: [Pulse.Worker/Pulse.Worker.csproj](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Worker/Pulse.Worker.csproj)
     - Change: `Microsoft.Extensions.Hosting` replaced by `<FrameworkReference Include="Microsoft.AspNetCore.App" />`.
  5. **README local-setup tweak** about `MigrationConnection` (PR #49). Weak.
- **Gaps:**
  - No commit or PR text mentions a CLI command.
  - No scaffolding (`dotnet new`, `dotnet sln add`, `dotnet add reference`).
  - No `.config/dotnet-tools.json`.
  - "Generated application files" is not shown.
  - Who wrote `<UserSecretsId>` is unchecked.
- **Excluded:**
  - `.github/workflows/format.yml` (`dotnet format --verify-no-changes`): Saddy Yukino.
  - The Dockerfiles (`dotnet restore`, `dotnet publish`): Saddy Yukino / pichus.
- **Suggestion:**
  - Add a "Local development" section to the README listing the CLI commands, for example `dotnet user-secrets set "ConnectionStrings:MigrationConnection" ...` and `dotnet run --project Pulse.API`.
  - Or add `.config/dotnet-tools.json` (e.g. with `dotnet-format`) and name the commands you used in your next PR description.

### Apply security practices and approaches to protect the application with framework; `key`, `junior`

> **Description**: Apply built-in security practices provided by the framework to protect application components based on defined requirements. Configure authentication, authorization, input validation, and data protection mechanisms to prevent common vulnerabilities. Review and update existing code to address identified security gaps and ensure the application handles sensitive data safely.
>
> **Outcomes**:
> - Implemented authentication and authorization configuration in application code;
> - Added input validation and data protection logic to relevant modules;
> - Updated existing components to address identified security vulnerabilities;

- **Status:** Done
- **Verdict:** Partially covered. Input validation, data protection and config hardening are yours; none of the authentication or authorization configuration is.
- **Evidence:**
  1. **Registration input validation and password-strength rules** (PR #22).
     - Locations: [Pulse.API/Common/Validation/PasswordValidationRules.cs:7](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Common/Validation/PasswordValidationRules.cs#L7) and [Pulse.API/Features/Auth/Registration/RegistrationRequestValidator.cs:10](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Features/Auth/Registration/RegistrationRequestValidator.cs#L10)
     - Commits: 7899af2, 0f3506b and 0979bfa. Authorship: you wrote all lines in both files (*verified*).
     - Snippet: `.MinimumLength(8).MaximumLength(256).MustContainUppercase().MustContainLowercase().MustContainDigit()`, `.EmailAddress()` and `rule.Matches(@"[A-Z]")`
     - Tests: `RegistrationRequestValidatorTests.cs`, all 150 lines yours.
  2. **Separate privileged migration connection string, with fail-fast** (PR #49).
     - Location: [Pulse.API/Program.cs:45](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Program.cs#L45)
     - Commit: 2956b9b ("separate migration strings to ensure safety in production env"), merged as 12a783a.
     - Snippet: `GetConnectionString("MigrationConnection")`, which falls back to `DefaultConnection` only in Development and otherwise throws `InvalidOperationException("Connection string 'MigrationConnection' is required in non-Development environments...")`.
     - Fit with the topic: least privilege, because the app runtime and migrations use different DB identities.
     - Related: `Microsoft.Data.SqlClient.Extensions.Azure` added for passwordless managed-identity SQL access (ad8bca6).
  3. **CORS origins moved from hardcoded values to per-environment config** (PR #49).
     - Location: [Pulse.API/Program.cs:31](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Program.cs#L31)
     - Commit: 3787ae5.
     - Snippet: `string[] allowedOrigins = builder.Configuration.GetSection("Cors:AllowedOrigins").Get<string[]>() ?? []; ... policy.WithOrigins(allowedOrigins)`
     - Authorship: 15 of lines 31–57 in `Program.cs` are yours (*spot-checked*). The CORS policy itself is Oleksandra Shyshkanova's.
  4. **Password hashing used in registration** (7899af2, PR #22).
     - Snippet: `string passwordHash = _passwordHasher.HashPassword(command.Password);`
     - PR #22 body: "Password is securely hashed before saving", "Password is never returned in API responses".
     - *Orchestrator correction:* the worker credited you with the anti-enumeration `Result.Ok` on an existing email. Your 7899af2 version returned `Result.Fail(new ConflictError("A user with this Email already exists."))`. koval changed it to `Result.Ok` in eb9eaf3 (PR #90), so that pattern is not yours.
  5. **Dev-only seeding of default users** (PR #7, commits dbe2294, 6dab241 and 8bf55b4). Weak.
- **Gaps:**
  - No JWT, `AddJwtBearer`, `[Authorize]` policy, refresh-token, rate-limiting, HSTS or SSRF code is yours, so the first outcome (authentication and authorization configuration) isn't supported.
  - "Updated components to address vulnerabilities" is weak: the CORS and migration-string changes are hardening, not fixes for identified vulnerabilities.
  - The worker did not read the PR #22 and #49 review discussions.
- **Excluded:**
  - JWT login and `PasswordHasher`/`IPasswordHasher`: dianahavrysh (a18311f, 6b7f934; Issue 29, PR #25).
  - Email verification, tokens and the current `RegistrationHandler` (including the anti-enumeration change): koval (eb9eaf3, PR #90).
  - The original CORS policy: Oleksandra Shyshkanova (51a1839).
  - The SSRF guard: mykhailo-bi.
  - The rate-limiting attributes and refresh-token rotation (PR #67) were not attributed by the worker; treat them as not yours.
- **Suggestion:**
  - Add an `[Authorize]` policy or role/organization check on an endpoint, with tests. Or add HSTS, `UseHttpsRedirection` and security headers in `Program.cs`.
  - Check `gh pr view 22 --comments` and `gh pr view 49 --comments` for security fixes made during review.

### Use framework capabilities to implement basic navigation; `key`, `junior`

> **Description**: Use framework capabilities to implement basic navigation flows based on defined requirements, configure routes, and link views so users can move between screens consistently and without errors.
>
> **Outcomes**:
> - Navigation structure implemented in application code;
> - Routing configuration added for defined views;
> - Basic navigation tests covering main flows;

- **Status:** Done
- **Verdict:** Not found. This repo has no UI, views or client router. API route configuration is only a weak backend analogue, so if you cite it, call it "API route configuration", not "navigation".
- **Evidence:** All of this is weak and indirect.
  1. **Route configuration on your monitor controllers** (Issue 128, PR #65).
     - Locations: [Pulse.API/Features/Monitors/UpdateMonitor/UpdateMonitorController.cs:13](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Features/Monitors/UpdateMonitor/UpdateMonitorController.cs#L13) and [GetMonitorByIdController.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Features/Monitors/GetMonitorById/GetMonitorByIdController.cs)
     - Commits: 613d8d5, 2cf4340 and ee91866.
     - Snippet: `[Route("api/monitors")]`, `[HttpPut("{id:guid}")]` with `[FromRoute] Guid id`, and `[HttpGet("{id:guid}")]`.
     - Authorship: you wrote all lines in both files (51 and 38; *spot-checked*).
  2. **Controller tests.** They call the controllers directly, so they test status codes and route-id mapping, not routing or navigation.
     - Locations: [UpdateMonitorControllerTests.cs:29](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorControllerTests.cs#L29) and [GetMonitorByIdControllerTests.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/GetMonitorById/GetMonitorByIdControllerTests.cs)
     - Authorship: you wrote all lines in both files (96 and 93; *spot-checked*).
     - Tests: `UpdateMonitor_MapsRouteIdAndRequestFieldsToCommand` and `UpdateMonitor_WhenNotFound_Returns404`.
  3. **`/health` endpoint mapping** (PR #49).
     - Locations: [Pulse.API/Program.cs:81](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Program.cs#L81) and [Pulse.Worker/Program.cs:70](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Worker/Program.cs#L70)
     - Snippet: `app.MapHealthChecks("/health")` in the API, and `UseRouting`/`UseEndpoints` in the Worker.
- **Gaps:**
  - No navigation structure, view routing or screen links.
  - No navigation-flow tests.
  - No `CreatedAtAction` or `Location` header linking resources.
- **Excluded:**
  - `UseRouting`/`MapControllers` in the API: Ostap and mykhailo-bi.
  - `MapHub`: Ostap.
  - `RegistrationControllerTests`: koval (all lines).
  - `RegistrationController`: mixed; you wrote 28 lines, koval 26, dianahavrysh 3.
- **Suggestion:**
  - The real evidence would be in the frontend repo; the CORS policy is named "AngularPolicy". Look there for the router config, `routerLink` and navigation specs.
  - In this repo, you could add a `WebApplicationFactory` integration test asserting that routes resolve: `GET /health` returns 200, and a non-GUID id on `/api/monitors/{id}` returns 404.

### Extend basic server capabilities with middleware; `key`, `middle`

> **Description**: Extend server request handling by adding middleware components that introduce cross-cutting behaviors such as validation, logging, or authorization. Design and integrate middleware into the request processing pipeline, deciding how it interacts with existing handlers and execution order. Ensure the added behavior is consistent, testable, and does not break existing endpoints.
>
> **Outcomes**:
> - Middleware component integrated into request pipeline;
> - Updated server configuration registering new middleware;
> - Automated tests covering middleware behavior and edge cases;

- **Status:** Done
- **Verdict:** Partially covered (weak). Your work is pipeline configuration (health endpoints, CORS config); you wrote no custom middleware class and no middleware tests.
- **Evidence:**
  1. **Health-check endpoint registered in the API pipeline** (PR #49).
     - Locations: [Pulse.API/Program.cs:23](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Program.cs#L23) and [Pulse.API/Program.cs:80](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Program.cs#L80)
     - Commits: 3787ae5, merged as 12a783a.
     - Snippet: `builder.Services.AddHealthChecks();` and `app.MapHealthChecks("/health");`
     - Execution order (*spot-checked*): it is mapped after `UseRouting()` (line 78) and before `UseCors` (83), `UseRateLimiter` (84) and `UseAuthentication` (86), so health probes skip rate limiting and auth.
     - That ordering is visible in the code but not documented in the PR.
  2. **HTTP pipeline built for the Worker host, which previously had none** (PR #49).
     - Location: [Pulse.Worker/Program.cs:63](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Worker/Program.cs#L63)
     - Commit: 204a543 ("so it won't shut down in azure"). Authorship: lines 63–75 are yours.
     - Snippet: `builder.ConfigureWebHostDefaults(webBuilder => { webBuilder.Configure(app => { app.UseRouting(); app.UseEndpoints(e => e.MapHealthChecks("/health")); }); });`
  3. **CORS middleware origins moved into configuration** (PR #49). Weak: the CORS policy and `UseCors` are Oleksandra Shyshkanova's.
     - Location: [Pulse.API/Program.cs:31](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Program.cs#L31)
     - Commit: 3787ae5.
  4. **Doc comments on `ValidateRequestActionFilter`** (4f708af). Very weak: it is an MVC filter, you only added docs, and current blame credits the whole file to Saddy Yukino after a reformat.
- **Gaps:**
  - No custom middleware class is yours. Both classes in `Pulse.API/Middleware` are by others (*spot-checked*).
  - No middleware tests are yours.
  - There are no tests for the health endpoints.
  - Your middleware-ordering decisions are not documented.
- **Excluded:**
  - `ExceptionHandlingMiddleware`: Olha/Olia Opanasiuk (99 lines), plus Saddy Yukino (2).
  - Its tests: Olha/Olia Opanasiuk, plus Saddy Yukino.
  - `ResponseLoggingMiddleware`: Ostap (15 lines), plus Saddy Yukino (2).
  - `UseRateLimiter` / IP rate limiting (Issue 36), `UseResponseLogging` and `UseRouting`: Ostap.
  - `UseExceptionHandling` registration: koval (5c184a6).
  - CORS policy: Oleksandra Shyshkanova.
- **Suggestion:** Write a small custom middleware, for example a request correlation ID or request-timing log. Register it in `Program.cs` and add xUnit tests in `Pulse.Tests.Unit/Middleware` for pass-through, header present/absent and exception propagation. Add a `WebApplicationFactory` test asserting that `/health` skips rate limiting and auth.

### Handle exceptions using framework capabilities; `key`, `middle`

> **Description**: Design and implement exception handling using built-in framework mechanisms to manage errors across application layers. Analyze different failure scenarios and choose appropriate handling strategies such as propagation, transformation, or recovery based on context. Structure error handling to provide meaningful feedback to consumers while preserving system stability and traceability.
>
> **Outcomes**:
> - Implemented centralized exception handling integrated into application code;
> - Refactor components to use consistent framework-based error handling patterns;
> - Document error classification and handling approach in a technical design note;

- **Status:** Done
- **Verdict:** Partially covered. You handled errors in your own layers (transformation, recovery, fail-fast); the centralized handling itself and a design note are not yours.
- **Evidence:**
  1. **DAL exception translated to a domain exception, then to a Result error** (7899af2, PR #22).
     - Commits: 0f3506b ("add result pattern to register logic"), 4f708af and 5edeade.
     - DAL: `catch (SqlException ex) when (ex.Number is 2627 or 2601) { throw new DuplicateKeyException("Email"); }`
     - BL: `catch (DuplicateKeyException ex) { return Result.Fail(new ConflictError($"A user with this {ex.FieldName} already exists.")); }`, which maps to HTTP 409.
     - PR #22 body: "`DuplicateKeyException` for translating SQL unique constraint violations into domain errors".
     - Fit with the topic: the "transformation" strategy across layers.
     - koval later rewrote it (f0bfb98, db71aed, eb9eaf3 / PR #90), so cite the original commits. Only the filter line survives, at [UserCommands.cs:44](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Commands/Users/UserCommands.cs#L44).
  2. **Recovery: resilient rollback in `UnitOfWork`** (8813934, PR #40).
     - Locations: [Pulse.DAL/Common/Repository/UnitOfWork.cs:59](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Common/Repository/UnitOfWork.cs#L59) and [UnitOfWork.cs:82](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Common/Repository/UnitOfWork.cs#L82)
     - Authorship: both lines are yours (*spot-checked*).
     - Snippet: `catch (Exception ex) when (ex is DbException or InvalidOperationException or ObjectDisposedException) { }`, plus guards that throw `InvalidOperationException`. `UnitOfWorkTests` asserts `Throw<InvalidOperationException>()`.
     - PR #40: "guards rollback in dispose against connection failures".
     - Weak in one respect: the exception is swallowed without logging.
  3. **Fail-fast on missing production configuration** (PR #49). *Orchestrator finding; the worker missed it.*
     - Location: [Pulse.API/Program.cs:54](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Program.cs#L54)
     - Commit: 2956b9b. Authorship: lines 54–56 are yours (*verified*).
     - Snippet: `else if (string.IsNullOrWhiteSpace(migrationConnectionString)) { throw new InvalidOperationException("Connection string 'MigrationConnection' is required in non-Development environments..."); }`
  4. **Consistent `AppError` classification in new handlers, with tests** (ee91866, PR #65). It applies the existing pattern rather than creating it.
     - Locations: [UpdateMonitorHandler.cs:38](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.BL/Features/Monitors/UpdateMonitor/UpdateMonitorHandler.cs#L38) and [GetMonitorByIdQueryHandler.cs:29](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.BL/Features/Monitors/GetMonitorById/GetMonitorByIdQueryHandler.cs#L29)
     - Snippet: `return Result.Fail(new NotFoundError("Monitor with this Id does not exist."));`
     - Test: `HandleAsync_WhenMonitorNotFound_ReturnsNotFoundError`, which asserts `e is NotFoundError`.
- **Gaps:**
  - The centralized exception handling (`ExceptionHandlingMiddleware`, `ResultMapper`, `ApiResponse`, the `AppError` hierarchy) is not yours.
  - No technical design note: only the PR #22 and #40 descriptions, which are weak.
  - "Refactor components to a consistent pattern" is weak, because you applied the pattern in new features rather than refactoring existing ones.
  - No Worker error handling of yours.
- **Excluded:**
  - `ExceptionHandlingMiddleware`, `ResultMapper`, `ApiResponse` and the Result-pattern configuration: Olia/Olha Opanasiuk (e362a7e, d2c344d — *verified Olia's* — a7e628e, a9f683f, 562135c, e5fd5e8, 50d31d6; PR #27).
  - The `AppError` hierarchy: Olia Opanasiuk, plus koval and dianahavrysh.
  - Replacement of `DuplicateKeyException` with a DAL result: Artem Koval (PR #87 and #90).
- **Suggestion:**
  - Write a short "Error handling and classification" design note covering: Result/`AppError` → HTTP mapping, DAL exception translation, middleware as the fallback for unexpected exceptions, and the Worker policy.
  - In code, add `ILogger` logging to the swallowed rollback catch in `UnitOfWork`, with a test.

## Software - Code-Based Testing

### Apply community-recommended practices and methodologies for automating testing; `key`, `junior`

> **Description**: Apply community-recommended practices and methodologies when writing and maintaining automated tests for assigned features. Structure, name, and organize tests according to accepted patterns to improve readability, reliability, and long-term maintainability of the test suite.
>
> **Outcomes**:
> - Automated tests implemented following recommended structure and conventions;
> - Existing tests refactored to align with accepted patterns;
> - Test coverage report reviewed with identified gaps addressed;

- **Status:** Done
- **Verdict:** Partially covered. Your tests follow the conventions, and you did one refactor of existing tests; there is no coverage report review.
- **Evidence:**
  1. **UpdateMonitor handler tests: one behaviour per test, `Method_State_Expected` naming, Moq mocks and FluentAssertions** (Issue 128, PR #65).
     - Location: [Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorHandlerTests.cs:59](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorHandlerTests.cs#L59)
     - Commits: 613d8d5, 9f2940c and fdf8f39 (merged as ee91866).
     - Authorship: you wrote all 137 lines (*verified*).
     - Tests: `HandleAsync_WhenMonitorNotFound_ReturnsNotFoundError`, `..._ReturnsUpdatedMonitor`, `..._PassesInputToCommands`, `..._CommitsUnitOfWork` and `..._DoesNotCallUpdateCommand`.
     - Snippet: `result.Errors.Should().ContainSingle(e => e is NotFoundError); _uowMock.Verify(x => x.CommitAsync(It.IsAny<CancellationToken>()), Times.Once);`
  2. **Data-driven validator tests and UnitOfWork tests**, all 100% yours.
     - Validator: [UpdateMonitorRequestValidatorTests.cs:45](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorRequestValidatorTests.cs#L45), `[Theory]` with `[InlineData("")]`, `("not-a-url")` and `("ftp://example.com/data")`.
     - Registration: [RegistrationRequestValidatorTests.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Auth/Registration/RegistrationRequestValidatorTests.cs), 150 lines (PR #22).
     - UnitOfWork: [UnitOfWorkTests.cs:24](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Common/Repository/UnitOfWorkTests.cs#L24), 103 lines (PR #40), with tests such as `DisposeAsync_WhenNotCommitted_RollsBackAsync` and `Constructor_WhenSessionAlreadyActive_Throws`.
  3. **Existing tests refactored to the naming convention** (Issue 68, PR #35).
     - Commit: 488fdff ("chore: update unit test methods' names"). You renamed 6 tests in `LoginHandlerTests.cs` and `RegistrationHandlerTests.cs` (*spot-checked*).
     - Example: `LoginAsync_WhenCredentialsValid_ReturnsTokenAsync` became `HandleAsync_WhenCredentialsValid_ReturnsTokenAsync`.
     - The same PR (e97779b) updated the tests to mock the new generic `IAsyncHandler<,>`.
  4. **Test automation and hygiene.**
     - CI `unit-tests` job in [build-and-test.yml](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/.github/workflows/build-and-test.yml) runs `dotnet test` on every PR (a927d6e, PR #50).
     - da00ed5 changed `.editorconfig` so it stops suggesting async names in tests.
     - 4dacc6c ("fix test to correspond current logic") kept tests in step with code changes.
- **Gaps:**
  - No coverage report was reviewed, and no coverage tooling is yours. `coverlet.collector` came from Mykhailo B's scaffold (80aa7a7, 2bf223d; *spot-checked*), and CI runs without `--collect`.
  - Arrange/Act/Assert is only implicit: there are no AAA markers.
  - The refactor of existing tests is small (6 renames).
- **Excluded:**
  - The rest of `RegistrationHandlerTests.cs` (mixed authorship: about 104 of 261 lines are yours).
  - The `coverlet.collector` reference and the scaffold: Mykhailo B.
  - The original `.editorconfig` rules: Saddy Yukino (bf19d8f, PR #26).
- **Suggestion:**
  - Add `--collect:"XPlat Code Coverage"` plus a reportgenerator summary to the CI `unit-tests` job (coverlet is already referenced). Review the report, then write tests for the uncovered handlers you find.
  - Optionally, add `// Arrange / Act / Assert` markers.

### Structure tests using framework capabilities; `key`, `junior`

> **Description**: Structure automated tests using capabilities provided by the testing framework to organize cases, share setup logic, and manage test data for the assigned component. Apply grouping, lifecycle management, and reusable configurations to keep tests clear, isolated, and easy to maintain as the codebase evolves.
>
> **Outcomes**:
> - Test suite organized with logical grouping and shared setup;
> - Reusable test fixtures or helpers implemented in code;
> - Updated test coverage for new functionality without duplication;

- **Status:** Done
- **Verdict:** Covered. Shared setup and helpers are strong; no heavier xUnit fixtures such as `IClassFixture` or `[Trait]`.
- **Evidence:**
  1. **UpdateMonitor validator tests:** a shared validator instance, a reusable valid-request factory, and `[Theory]` grouping (PR #65).
     - Location: [Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorRequestValidatorTests.cs:11](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorRequestValidatorTests.cs#L11)
     - Commits: 613d8d5 and 9f2940c. Authorship: you wrote all 206 lines.
     - Snippet: `private static UpdateMonitorRequest ValidRequest() => new("EUR/USD Rate", "https://api.example.com/data", "GET", "data.usd.rate", MonitorStatus.Enabled, 300, 10);` (*spot-checked*). Each test varies one field, e.g. `ValidRequest() with { Name = "" }`.
     - Theories at lines 45, 80 and 93.
  2. **UpdateMonitor handler tests:** constructor-based shared mock setup, static fixtures, and factory helpers.
     - Location: [UpdateMonitorHandlerTests.cs:16](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorHandlerTests.cs#L16)
     - Commit: 613d8d5.
     - Snippet: the constructor sets up `_uowFactoryMock.Setup(...).ReturnsAsync(_uowMock.Object)` and `_sut = new UpdateMonitorHandler(...)`. The helpers are `ValidCommand(Guid? id = null)` and `ExistingRecord(Guid? id = null)`.
     - Fit with the topic: xUnit creates a fresh class instance per test, so each test is isolated.
  3. **UnitOfWorkTests:** constructor sets up shared transaction and connection mocks and a session accessor.
     - Location: [UnitOfWorkTests.cs:10](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Common/Repository/UnitOfWorkTests.cs#L10)
     - Commits: 649f742, 8f21d44, 0181320, 16e2ae5 and cf57b48 (PR #40). Authorship: you wrote all 103 lines.
  4. **RegistrationRequestValidatorTests:** factory with optional parameters.
     - Location: [RegistrationRequestValidatorTests.cs:139](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Auth/Registration/RegistrationRequestValidatorTests.cs#L139)
     - Commit: 0f3506b (PR #22). Authorship: you wrote all 150 lines.
     - Snippet: `ValidRequest(string email = "john.doe@example.com", string firstName = "John", ..., string password = "SecurePass1")`, used as `ValidRequest(email: "not-an-email")`.
  5. **UpdateMonitorControllerTests:** the same setup/helper pattern.
     - Location: [UpdateMonitorControllerTests.cs:16](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorControllerTests.cs#L16)
     - Authorship: you wrote all 96 lines.
     - Tests are grouped by feature folder (`Features/Monitors/UpdateMonitor/`), with separate Controller, Handler and Validator test classes.
- **Gaps:**
  - No `IClassFixture`, `ICollectionFixture`, `IAsyncLifetime`, `[Trait]`, `[MemberData]` or `TheoryData` of yours.
  - Each test class defines its own `ValidRequest()`/`ValidCommand()`, with no shared builder.
  - No explicit commit that removes duplicate tests.
- **Excluded:**
  - `RegistrationControllerTests.cs`: koval (all 83 lines).
  - `RegistrationHandlerTests.cs`: mixed authorship.
  - The other validator test files using `[Theory]` were not attributed to you.
- **Suggestion:**
  - Extract a shared `MonitorTestData` builder used by both the UpdateMonitor handler and controller tests.
  - Move the `UnitOfWorkTests` setup into `IAsyncLifetime`.
  - Convert the repeated name-length `[Fact]`s to a `[Theory]` with `TheoryData<>`.

### Use assertions to validate test outcomes; `key`, `junior`

> **Description**: Use assertions in automated tests to validate that implemented functionality produces the expected results based on requirements. Apply appropriate assertion types to check outputs, state changes, and error conditions so that defects are detected early and test behavior is explicit.
>
> **Outcomes**:
> - Test cases updated with appropriate assertions;
> - Implemented negative and edge case assertions in tests;
> - Failing and passing test results reflecting expected behavior;

- **Status:** Done
- **Verdict:** Covered
- **Evidence:**
  1. **UpdateMonitor handler tests:** output, interaction and error assertions (PR #65).
     - Location: [Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorHandlerTests.cs:59](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorHandlerTests.cs#L59)
     - Commits: 613d8d5, fdf8f39 and ee91866. Authorship: you wrote all 137 lines.
     - Negative case: `result.IsFailed.Should().BeTrue(); result.Errors.Should().ContainSingle(e => e is NotFoundError);`
     - Output: `result.Value.Name.Should().Be("EUR/USD Rate"); result.Value.CurrentValue.Should().BeNull();`
     - Interaction: `_uowMock.Verify(x => x.CommitAsync(...), Times.Once);` and `_commandsMock.Verify(x => x.UpdateAsync(...), Times.Never);` (the update is never called when the monitor isn't found).
     - Argument matching: `It.Is<UpdateMonitorInput>(i => i.Id == MonitorId && ... i.PollingTimeoutSeconds == 10)`
  2. **Validator tests:** negative and boundary assertions.
     - Location: [UpdateMonitorRequestValidatorTests.cs:44](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorRequestValidatorTests.cs#L44)
     - Boundary pair: a 2083-character URL gives `ShouldNotHaveValidationErrorFor(x => x.Url)`, and a 2084-character URL gives `ShouldHaveValidationErrorFor`.
     - Negative theories: `""`, `"not-a-url"`, `"ftp://..."` and `"TRACE"`; also disallowed status and out-of-range polling interval.
     - Positive cases: `get`, `POST` and `HEAD`.
  3. **Controller tests:** HTTP outcome assertions.
     - Location: [UpdateMonitorControllerTests.cs:41](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorControllerTests.cs#L41)
     - Snippets: `response.Data.Should().BeEquivalentTo(updated)`, `objectResult.StatusCode.Should().Be(404)` and `.Be(400)`.
  4. **UnitOfWork tests:** exception, state and paired interaction assertions (PR #40).
     - Location: [UnitOfWorkTests.cs:82](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Common/Repository/UnitOfWorkTests.cs#L82)
     - Exception: `act.Should().Throw<InvalidOperationException>().WithMessage("A unit of work is already active in this scope.")` (*spot-checked*).
     - State: `_sessionAccessor.Session.Should().BeNull();`
     - Paired interaction: `Rollback` verified with `Times.Once` when not committed and `Times.Never` when committed.
  5. **Passing results in CI.** *Orchestrator check:* `gh pr checks 65` shows `unit-tests` pass, `Build pulse-backend` and `Build pulse-worker` pass, and `format-check` pass ([run](https://github.com/SS-Academy-5564/Server/actions/runs/31000845003)).
- **Gaps:**
  - No record of a test that failed first and was then fixed. 4dacc6c ("fix test to correspond current logic") may show one, but it was not read.
  - The `RegistrationRequestValidatorTests` assertions were not quoted.
- **Excluded:** `RegistrationHandlerTests.cs` (mixed authorship) was not attributed.
- **Suggestion:** Add a test that reproduces a bug, commit it while it fails, then fix the bug in the next commit. Cite both CI runs as the failing-then-passing evidence.

### Use dummy data for testing; `key`, `junior`

> **Description**: Use dummy data to validate application behavior under different scenarios for the assigned feature or component. Create and maintain representative test inputs that simulate real-world and edge case conditions to verify correctness and prevent regressions.
>
> **Outcomes**:
> - Test cases implemented with representative dummy data;
> - Dummy data generators or fixtures added to test codebase;
> - Updated documentation describing covered scenarios;

- **Status:** Done
- **Verdict:** Covered. Representative and edge-case data plus fixtures are strong; the "documentation of covered scenarios" outcome is weak.
- **Evidence:**
  1. **UpdateMonitor validator tests: realistic `ValidRequest()` builder plus boundary and invalid-value theories** (PR #65).
     - Location: [Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorRequestValidatorTests.cs:14](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorRequestValidatorTests.cs#L14)
     - Commits: 613d8d5, e59d82e, 9f2940c and fdf8f39. Authorship: you wrote all 206 lines.
     - Builder: `new("EUR/USD Rate", "https://api.example.com/data", "GET", "data.usd.rate", MonitorStatus.Enabled, 300, 10)`, overridden per test with `with { Name = new string('a', 65) }`.
     - Edge cases:
       - Polling interval: `[InlineData(59)]`/`[InlineData(86_401)]` fail and `60`/`86_400` pass.
       - Timeout: `4`/`31` fail and `5`/`30` pass.
       - URL length: 2083 characters pass and 2084 fail.
       - Invalid values: `"TRACE"`, `MonitorStatus.Error` and `(MonitorStatus)999`.
  2. **UpdateMonitor handler tests: static ID fixtures and factories for "before" and "after" data.**
     - Location: [UpdateMonitorHandlerTests.cs:26](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorHandlerTests.cs#L26)
     - Authorship: you wrote all 137 lines.
     - Snippet: `ExistingRecord(...) => new(id ?? MonitorId, OrganizationId, "Old Name", "https://old.example.com", ..., DateTimeOffset.UtcNow.AddDays(-7), ...)` alongside `ValidCommand(...)`.
  3. **GetMonitorById tests: the same factory pattern for the found, not-found and other-organization cases** (PR #65).
     - Location: [GetMonitorByIdQueryHandlerTests.cs:23](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/GetMonitorById/GetMonitorByIdQueryHandlerTests.cs#L23)
     - Authorship: you wrote all 91 lines (*spot-checked*), plus all 93 lines of the controller tests.
     - Snippet: `ExistingRecord(...) => new(..., "Billing API", "https://api.example.com/billing", "GET", "data.value", "99%", ...)`
  4. **Registration validator: builder with named-parameter overrides** (PR #22).
     - Location: [RegistrationRequestValidatorTests.cs:139](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Auth/Registration/RegistrationRequestValidatorTests.cs#L139)
     - Authorship: you wrote all 150 lines.
     - Snippet: `ValidRequest(string email = "john.doe@example.com", ... string password = "SecurePass1")`, used as `ValidRequest(email: new string('a', 251) + "@b.com")` and `ValidRequest(firstName: new string('a', 101))`.
  5. **Dev seed data: default user and organization with fixed IDs, inserted idempotently with `IF NOT EXISTS`** (PR #7).
     - Locations: [Pulse.DAL/Scripts/Dev/Seed/003_SeedDefaultUser.sql:1](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Dev/Seed/003_SeedDefaultUser.sql#L1) and [SeededIds.cs:6](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Common/Constants/SeededIds.cs#L6)
     - Commits: dbe2294 ("Seed database with default users (#7)", *verified yours*), plus 8bf55b4 and 7899af2.
     - Authorship: you wrote all 19 lines of the seed script and all 16 lines of `SeededIds.cs` (*spot-checked*).
- **Gaps:**
  - No document describes the covered scenarios. The only descriptions are the test names, the PR #65 Definition-of-Done checklist and two inline boundary comments. Weak.
  - There is no shared test-data library and no `TheoryData`, AutoFixture or Bogus; each test class defines its own factories.
- **Excluded:**
  - `004_SeedMonitors.sql`: Saddy Yukino and mykhailo-bi.
  - `005`–`007` seed scripts: Ostap (3813587).
  - `LoginHandlerTests` (6 of 296 lines are yours), `PollingServiceTests`, `SsrfConnectionFactoryTests` and the email/password-reset validator tests: others.
- **Suggestion:**
  - Extract a shared `Pulse.Tests.Unit/Common/TestData/MonitorTestData.cs` builder to replace the duplicated `ExistingRecord`/`ValidRequest` factories.
  - Add a short "Covered scenarios" section to the PR description or a test README.

### Use unit test techniques; `key`, `junior`

> **Description**: Write and execute unit tests for implemented functionality based on requirements and unexpected behavior. Cover typical flows, edge cases, and error conditions to verify that the code works as intended. Maintain and update tests when the related code changes to prevent regressions and keep the functionality reliable.
>
> **Outcomes**:
> - Implemented unit tests covering business logic scenarios;
> - Refactored code to improve testability;
> - Test suite run successfully with new tests;

- **Status:** Done
- **Verdict:** Covered
- **Evidence:**
  1. **55 `[Fact]`/`[Theory]` test methods in 7 test files that are entirely yours** (*count spot-checked*):

     | File | Tests | Lines (all yours) | PR |
     | --- | --- | --- | --- |
     | [UpdateMonitorRequestValidatorTests.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorRequestValidatorTests.cs) | 17 | 206 | #65 |
     | [RegistrationRequestValidatorTests.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Auth/Registration/RegistrationRequestValidatorTests.cs) | 14 | 150 | #22 |
     | [UnitOfWorkTests.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Common/Repository/UnitOfWorkTests.cs) | 9 | 103 | #40 |
     | [UpdateMonitorHandlerTests.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorHandlerTests.cs) | 5 | 137 | #65 |
     | [UpdateMonitorControllerTests.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/UpdateMonitor/UpdateMonitorControllerTests.cs) | 4 | 96 | #65 |
     | [GetMonitorByIdControllerTests.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/GetMonitorById/GetMonitorByIdControllerTests.cs) | 3 | 93 | #65 |
     | [GetMonitorByIdQueryHandlerTests.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Features/Monitors/GetMonitorById/GetMonitorByIdQueryHandlerTests.cs) | 3 | 91 | #65 |

     They cover the typical flows, edge cases (validation boundaries) and error conditions (not found, invalid input, an already-active session). Example: `HandleAsync_WhenMonitorNotFound_ReturnsNotFoundError` mocks `GetByIdAsync` to return `null` and asserts `ContainSingle(e => e is NotFoundError)`.
  2. **Refactor for testability: UnitOfWork split into injectable abstractions** (Issue 70, PR #40).
     - Commits: 649f742, a9fbf86, cf57b48, 16e2ae5, 8f21d44 and 0181320.
     - The split creates `IUnitOfWork`, `IDbSession` and `IDbSessionAccessor`, so `DbConnection`/`DbTransaction` can be mocked.
     - Snippet: `_uow = new UnitOfWork(_connection.Object, _transaction.Object, _sessionAccessor);`
     - The same change (649f742) updated `UnitOfWorkTests` and `RegistrationHandlerTests`.
  3. **Refactor for testability: per-handler interfaces replaced with a generic `IAsyncHandler<TCommand,TResult>`** (Issue 68, PR #35).
     - Commit: e97779b, with follow-up rename 488fdff.
     - Controller tests now mock one generic interface. The change also updated `LoginControllerTests`, `LoginHandlerTests` and `RegistrationHandlerTests`.
  4. **Tests maintained as the code changed.**
     - 4dacc6c ("fix test to correspond current logic"), 5edeade, 14b173f and da00ed5 (PR #22).
     - The mock setup, constructor and helpers in `RegistrationHandlerTests.cs` are yours: 104 of 261 lines.
  5. **Suite ran successfully: `unit-tests` passed on all six of your PRs**: #22, #35, #40 (*spot-checked*), #49, #50 and #65 (`gh pr checks`). The `unit-tests` job itself is from your PR #50.
- **Gaps:**
  - No regression test written after a bug.
  - No tests of yours for the Worker, polling or DAL queries.
  - `TimeProvider` injection is not yours.
  - No local `dotnet test` run was captured; the run evidence is from CI only.
- **Excluded:**
  - koval: the password-reset, email-verification and polling tests, and 152 of 261 lines of `RegistrationHandlerTests`.
  - dianahavrysh: the `LoginHandler`/`LoginController` tests (only 6 of 296 and 6 of 170 lines are yours).
  - The other 71 test files: other authors.
- **Suggestion:** Add a regression test on `UpdateMonitorHandler` for a case that previously misbehaved, or tests for the `DbSessionAccessor` ambient-session guard (cf57b48).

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
  1. **Update-monitor feature built to written requirements across all layers, following team conventions** (Issue 128, PR #65).
     - Commits: 613d8d5, e59d82e, 9f2940c, 2cf4340 and fdf8f39 (merged as ee91866).
     - PR #65 requirements: update Name, URL, HttpMethod, ResultPath, Status, PollingIntervalSeconds and PollingTimeoutSeconds.
     - PR #65 Definition of Done: tests, persistence, `LastModifiedAt` set to the current UTC time, URL validation, constraints validated in the API layer, and a clear validation failure for bad input.
     - Controller: [Pulse.API/Features/Monitors/UpdateMonitor/UpdateMonitorController.cs:12](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Features/Monitors/UpdateMonitor/UpdateMonitorController.cs#L12). You wrote all 51 lines. It extends `PulseControllerBase`, uses `[HttpPut("{id:guid}")]` and `[Validate]`, and has no business logic: `return ToActionResult(await _handler.HandleAsync(command, ct));`.
     - Handler: [Pulse.BL/Features/Monitors/UpdateMonitor/UpdateMonitorHandler.cs:10](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.BL/Features/Monitors/UpdateMonitor/UpdateMonitorHandler.cs#L10). You wrote all 69 lines. It uses `IAsyncHandler<,>`, constructor DI, the Result pattern and the unit of work.
     - DAL: `UpdateAsync` in [Pulse.DAL/Commands/Monitors/MonitorCommands.cs:49](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Commands/Monitors/MonitorCommands.cs#L49). Lines 42–75 are yours (*spot-checked*) in a file shared with 4 other authors. It uses parameterized SQL, `LastModifiedAt = SYSUTCDATETIME()` and `OUTPUT INSERTED.Id, INSERTED.OrganizationId`. `UpdateMonitorInput.cs` (11 lines) is also yours.
     - Migration: `Pulse.DAL/Scripts/Tables/015_AddAuditColumnsToMonitors.sql` is yours (*spot-checked*).
     - Tests: you wrote all of `UpdateMonitorHandlerTests`, `UpdateMonitorControllerTests` and `UpdateMonitorRequestValidatorTests`.
  2. **Get-monitor-by-id component, integrated with the update flow** (PR #65).
     - Locations: [GetMonitorByIdQueryHandler.cs:8](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.BL/Features/Monitors/GetMonitorById/GetMonitorByIdQueryHandler.cs#L8) (50 lines yours) and [GetMonitorByIdController.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Features/Monitors/GetMonitorById/GetMonitorByIdController.cs) (38 lines yours).
     - DAL: `GetByIdAsync` in [MonitorQueries.cs:118](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Queries/Monitors/MonitorQueries.cs#L118). Lines 118–146 are yours; the file is mostly Ostap's.
     - Integration: `UpdateMonitorHandler` reuses `IMonitorQueries.GetByIdAsync`.
     - Tests: you wrote all lines of both test files (93 and 91 lines).
  3. **Shared `MonitorValidationRules` module, integrated into the Create and Update validators** (613d8d5). You extracted it; the original rule values are Mykhailo B's.
  4. **Registration feature: controller, handler, validator, DAL commands and tests** (Issue 28, PR #22, 7899af2).
     - It is integrated with the codebase through the new DI registration convention (6f57f3b).
     - The current `RegistrationHandler` was rewritten by koval in PR #90, so cite the original commits.
  5. **Generic handler registration that every new handler now plugs into** (PR #35, e97779b).
     - It introduced `AddHandlersFromAssembly`, called at [DependencyInjection.cs:20](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.BL/DependencyInjection/DependencyInjection.cs#L20).
- **Gaps:**
  - The design techniques are visible in the code (layering, Result pattern, unit of work, shared rule extensions), but there is no design write-up.
  - The worker did not read the PR #65 review thread.
- **Excluded:**
  - `UpdateMonitorStatus` (the full feature): dianahavrysh.
  - The rest of `MonitorCommands.cs`/`MonitorQueries.cs`: Ostap, mykhailo-bi, dianahavrysh, Oleksandra Shyshkanova and Saddy Yukino.
  - The current `RegistrationHandler`: koval.
  - `UpdateMonitorAfterPollInput`: Ostap and Oleksandra Shyshkanova.
- **Suggestion:** Quote your replies to reviewers from `gh pr view 65 --comments`. Add a short design rationale (layers, why the unit of work, why the shared rules) to your next feature PR.

### Create reusable structures by applying design strategies and methodologies; `junior`

> **Description**: Create reusable structures by applying appropriate design strategies and methodologies based on functional and non-functional requirements. Structure components and interactions so they can be added or adapted without rework in similar scenarios. This work reduces duplication and supports consistent implementation across related features.
>
> **Outcomes**:
> - Implemented reusable component module used in multiple features;
> - Refactored existing code to apply a consistent design structure;
> - Tests covering the reusable structure with passing results;

- **Status:** Done
- **Verdict:** Covered
- **Evidence:**
  1. **UnitOfWork and ambient DB session, a reusable data-access module used across many features** (Issue 70, PR #40).
     - Location: [Pulse.DAL/Common/Repository/UnitOfWork.cs:6](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Common/Repository/UnitOfWork.cs#L6), plus 8 sibling files.
     - Commits: 8813934, 649f742, a9fbf86 and cf57b48. Authorship: you wrote all 9 files.
     - Reuse: 18 non-test production files depend on `IUnitOfWorkFactory`/`IDbSessionAccessor` (*spot-checked*). They span auth, monitors, widgets, organization and polling.
     - Examples of other people's code using it:
       - `CreateWidgetHandler`: Oleksandra Shyshkanova and Ostap
       - `PollingService`: Ostap
       - `ResendEmailVerificationHandler`: koval
       - `WidgetCommands`: Oleksandra Shyshkanova and mykhailo-bi
     - Snippet: `public class UnitOfWork : IUnitOfWork, IDbSession, IDisposable`, with a guard against nested units of work.
  2. **Refactor to a consistent design: generic handler interface plus convention-based registration** (Issue 68, PR #35, and PR #22).
     - Locations: [Pulse.BL/DependencyInjection/ServiceCollectionExtensions.cs:9](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.BL/DependencyInjection/ServiceCollectionExtensions.cs#L9) and [Pulse.DAL/DependencyInjection/ServiceCollectionExtensions.cs:9](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/DependencyInjection/ServiceCollectionExtensions.cs#L9)
     - Commits: e97779b, 54c00aa and 488fdff (PR #35), and 6f57f3b (PR #22).
     - Authorship: you wrote 25 of 28 lines and 25 of 25 lines in the two files.
     - The per-handler interfaces and manual DI were replaced by `IAsyncHandler<,>` and assembly scanning. 48 files now reference `IAsyncHandler<`, and new handlers need no wiring.
  3. **`MonitorValidationRules`, shared by the Create and Update validators** (613d8d5, PR #65). You extracted the shared structure; the rule logic is Mykhailo B's.
  4. **`PasswordValidationRules`, reused in two auth features.**
     - Location: [PasswordValidationRules.cs:5](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Common/Validation/PasswordValidationRules.cs#L5) (PR #22, all 21 lines yours).
     - Your use: `RegistrationRequestValidator`.
     - Reuse by someone else: [ResetPasswordRequestValidator.cs:17](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Features/Auth/PasswordReset/ResetPasswordRequestValidator.cs#L17). That file is koval's (all 25 lines, *spot-checked*), so your module is being adopted by others.
  5. **Tests of the reusable structure, with passing results.** [UnitOfWorkTests.cs](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.Tests.Unit/Common/Repository/UnitOfWorkTests.cs) has 9 tests (all yours). `unit-tests` passed on PR #35 (*spot-checked*), #40 and #65.
- **Gaps:**
  - The scanning registration (`AddHandlersFromAssembly`) and `PasswordValidationRules` have no dedicated tests.
  - The worker did not read the review discussion for PRs #35, #40 and #65.
- **Excluded:**
  - The consumer handlers and commands, which are others' work:
    - Ostap: `PollingService`, most of `MonitorCommands`
    - Oleksandra Shyshkanova: widgets, `WidgetCommands`
    - koval: email verification, `ResetPasswordRequestValidator`
    - mykhailo-bi: the original monitor rules
    - dianahavrysh: part of `MonitorCommands`
  - 3 lines of `ServiceCollectionExtensions.cs`: mykhailo-bi.
- **Suggestion:** Add tests for the scanning registration (every `IAsyncHandler<,>` resolves) and for `PasswordValidationRules`, so each reusable module has its own tests.

### Implement solutions based on different requirements types; `junior`

> **Description**: Implement solutions based on functional and non-functional requirements, translating them into working application behavior for the assigned scope. Handle different requirements such as business rules validation, performance expectations, and edge cases within a feature or component. Verify that the implemented solution satisfies the stated acceptance criteria and integrates correctly with existing parts of the system.
>
> **Outcomes**:
> - Implemented feature covering functional and non-functional requirements;
> - Added validation and error handling logic;
> - Test covering implemented scenarios in project;

- **Status:** Done
- **Verdict:** Covered for functional and non-functional requirements, validation, error handling and tests. Performance expectations: not found.
- **Evidence:**
  1. **Monitor edit feature (functional) mapped to the PR #65 Definition of Done** (Issue 128).
     - Commits: 613d8d5, e59d82e, 9f2940c, 2cf4340 and fdf8f39 (merged as ee91866).
     - DoD items and the code that meets them:
       - "Update flow covered by automated tests": the 5 test files, all yours (UpdateMonitor handler/controller/validator, GetMonitorById controller/handler).
       - "Updated fields persisted": `MonitorCommands.UpdateAsync` plus `uow.CommitAsync`.
       - "`LastModifiedAt` updated to current UTC on every update": `LastModifiedAt = SYSUTCDATETIME()` ([MonitorCommands.cs:56](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Commands/Monitors/MonitorCommands.cs#L56)), plus your additive, idempotent migration `015_AddAuditColumnsToMonitors.sql` (`IF NOT EXISTS ... ALTER TABLE dbo.Monitors ADD LastModifiedAt ...`).
       - "Invalid requests return a clear validation failure": `UpdateMonitorRequestValidator` through `[Validate]`.
     - Business rule (yours): the status whitelist `ApplyStatusRules` at [MonitorValidationRules.cs:95](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Common/Validation/MonitorValidationRules.cs#L95).
     - Edge case: a missing monitor returns `NotFoundError`, mapped to 404 ([UpdateMonitorHandler.cs:34](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.BL/Features/Monitors/UpdateMonitor/UpdateMonitorHandler.cs#L34)). Two tests cover it: `..._ReturnsNotFoundError` and `..._DoesNotCallUpdateCommand`.
     - The update SQL also sets `CurrentValue = NULL` and `NextExecutionAt = SYSUTCDATETIME()`, so an edited monitor is polled again right away.
  2. **Azure deployment: non-functional requirements (security, deployability, availability)** (Issue 82, PR #49).
     - Fail-fast least-privilege migration connection: [Program.cs:54](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Program.cs#L54) (*verified yours*).
     - `/health` endpoints in the API and the Worker. The Worker's commit says it was added "so it won't shut down in azure".
     - CORS origins in config, and the managed-identity SQL package.
     - PR DoD: "Azure SQL Database correctly accepts connections using both standard SQL credentials and Managed Identity auth".
     - The deploy workflow is yours (58 lines), and its recent runs all succeeded.
  3. **UnitOfWork: non-functional requirements (reliability and maintainability)** (Issue 70, PR #40).
     - Location: [UnitOfWork.cs:34](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Common/Repository/UnitOfWork.cs#L34)
     - Guard: `throw new InvalidOperationException("A unit of work is already active in this scope.")`.
     - Rollback guarded against connection failures at lines 59 and 82.
     - PR DoD: "Rollback in `DisposeAsync` is wrapped in try/catch", "`CommitAsync` and `DisposeAsync` use async APIs with cancellation token".
  4. **Registration (Issue 28, PR #22): validation rules, password hashing, a duplicate-key error mapped to a conflict response, and tests.** The current files were rewritten by koval in PR #90, so cite the original commits.
  5. **CI build job (Issue 95, PR #50) and generic handler registration (Issue 68, PR #35).** Non-functional: reliability and maintainability.
- **Gaps:**
  - **Performance expectations: not found.** There are no benchmarks, caching, query tuning or load requirements. The concurrency work in Worker PR #85 is not yours.
  - **Check-then-act gap in `UpdateMonitorHandler`:** the existence check (`GetByIdAsync`) runs before the unit of work opens, so a monitor deleted in between isn't caught inside the transaction (*verified in code*).
  - The URL, HTTPS, SSRF and polling-range acceptance rules are Mykhailo B's.
  - *Orchestrator correction:* the worker said the handler has 8 test cases and no not-found test. It has 5 tests, 2 of them for not-found (verified earlier).
- **Excluded:**
  - The original rule values in `MonitorValidationRules`: Mykhailo B.
  - The registration rewrite: koval (PR #90).
  - Email verification (PR #90), Worker concurrency (PR #85), dashboard widgets (PRs #84 and #89) and the UoW scope fix (PR #91): other authors.
- **Suggestion:**
  - Move the existence check inside the unit of work, or use the `UPDATE ... OUTPUT` row count to detect not-found, with a test.
  - For performance: add an index on the monitors query path and record before/after query timings in the PR, or give the update endpoint a stated latency target with a check.

## Software - Data Storages

### Select data from a database using query language; `key`; `trainee`

> **Description**: Write and execute queries to retrieve required data from a database based on given requirements. Verify that the returned results match the expected fields and conditions for the assigned task.
>
> **Outcomes**:
> - Working queries retrieving required records;
> - Updated data access code returning filtered results;

- **Status:** Done
- **Verdict:** Partially covered. You wrote one solid filtered multi-table SELECT; the rest is thin, and no test runs the SQL itself.
- **Evidence:**
  1. **`MonitorQueries.GetByIdAsync`: a filtered SELECT that joins lookup tables** (Issue 128, PR #65).
     - Location: [Pulse.DAL/Queries/Monitors/MonitorQueries.cs:118](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Queries/Monitors/MonitorQueries.cs#L118)
     - Commit: 613d8d5, merged as ee91866. Authorship: lines 118–146 are yours (*verified with blame*).
     - Snippet:
       ```sql
       SELECT m.Id, m.OrganizationId, m.Name, m.Url, h.Name AS HttpMethod, m.ResultPath, m.CurrentValue,
              s.Name AS Status, m.PollingIntervalSeconds, m.PollingTimeoutSeconds,
              m.LastCheckedAt, m.NextExecutionAt, m.CreatedAt, m.LastModifiedAt
       FROM dbo.Monitors m
       JOIN HttpMethods AS h ON m.HttpMethod = h.Id
       JOIN MonitorStatuses AS s ON m.StatusId = s.Id
       WHERE m.Id = @Id;
       ```
     - It is executed with `QuerySingleOrDefaultAsync<MonitorRecord>(new CommandDefinition(sql, new { Id = id }, cancellationToken: ct))`.
     - Fit with the topic: it retrieves the required record by a filter, with the joined names aliased to match `MonitorRecord`.
     - Used by your `GetMonitorByIdQueryHandler` and `UpdateMonitorHandler`, and by Oleksandra/Ostap's [CreateWidgetHandler.cs:59](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.BL/Features/DashboardWidgets/CreateWidget/CreateWidgetHandler.cs#L59) (*spot-checked*).
  2. **Handler-level checks of the query results.**
     - `GetMonitorByIdQueryHandlerTests` (all 91 lines yours) tests the found case (`.ReturnsAsync(record)`) and the not-found case (`.ReturnsAsync((MonitorRecord?)null)`).
     - The query is mocked, so these tests don't run the SQL.
  3. **Lookup subselects in the update command** (same PR): `HttpMethod = (SELECT Id FROM dbo.HttpMethods WHERE Name = @HttpMethod)`, `StatusId = (SELECT Id FROM dbo.MonitorStatuses WHERE Name = @Status)`, filtered by `WHERE Id = @Id`. They fall within your verified lines 42–75 of `MonitorCommands.cs`.
  4. **Original `EmailExistsAsync`** (7899af2/22fd0d5, PR #22). Weak.
     - Your original SQL: `SELECT TOP 1 CAST(1 AS BIT) FROM Users WHERE Email = @Email`.
     - The current SQL was rewritten by dianahavrysh (a18311f). Of lines 17–25 in [UserQueries.cs:17](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Queries/Users/UserQueries.cs#L17), 6 are yours (the method skeleton) and 3 are hers (*spot-checked*).
  5. **Deleted `RoleQueries`** (`SELECT * FROM Roles WHERE Name = @Name`, commits 2dac253/5a1d582). Weak, because the code no longer exists.
- **Gaps:**
  - There is only one current retrieval query that is fully yours, a single-row lookup. There are no list, search or paging queries.
  - No test runs the SQL against a database.
  - No modification of an existing query to return filtered results.
- **Excluded:**
  - Polling query: Ostap, Oleksandra Shyshkanova, mykhailo-bi and Saddy Yukino.
  - `GetByIdForPollingAsync`: dianahavrysh and Ostap.
  - `GetMonitorsLookupAsync`: Ostap.
  - `UserQueries.GetByEmailForAuthAsync`: dianahavrysh, Ostap, Oleksandra and koval.
- **Suggestion:** Add a filtered list query, `GetByOrganizationAsync(orgId, status?, search?)`, with `WHERE m.OrganizationId = @OrganizationId AND (@Status IS NULL OR s.Name = @Status)`. Or add an integration test for `GetByIdAsync` against a test database.

### Create and modify database objects; `key`, `junior`

> **Description**: Create and modify database objects such as tables, views, and indexes based on feature and change requirements. Update existing structures to support new functionality while preserving data correctness and system behavior.
>
> **Outcomes**:
> - Created and updated tables and indexes in codebase;
> - Migration scripts applied successfully without data issues;
> - Queries adjusted to reflect updated schema structure;

- **Status:** Done
- **Verdict:** Covered. Tables, indexes, constraints and query adjustments are yours; no views.
- **Evidence:**
  1. **Monitor audit columns: an idempotent migration plus the queries adjusted in the same change** (Issue 128, PR #65).
     - Migration: [Pulse.DAL/Scripts/Tables/015_AddAuditColumnsToMonitors.sql:1](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Tables/015_AddAuditColumnsToMonitors.sql#L1)
     - Commit: e59d82e, merged as ee91866. Authorship: the whole file is yours (*spot-checked*).
     - Snippet: `IF NOT EXISTS (SELECT 1 FROM sys.columns WHERE object_id = OBJECT_ID(N'dbo.Monitors') AND name = 'CreatedAt') BEGIN ALTER TABLE dbo.Monitors ADD CreatedAt DATETIMEOFFSET NOT NULL DEFAULT SYSUTCDATETIME(); END;`, with the same for `LastModifiedAt`.
     - Queries adjusted:
       - [MonitorCommands.cs:67](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Commands/Monitors/MonitorCommands.cs#L67): `LastModifiedAt = SYSUTCDATETIME()`
       - [MonitorQueries.cs:136](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Queries/Monitors/MonitorQueries.cs#L136): selects `m.CreatedAt, m.LastModifiedAt`
       - `MonitorRecord` was extended to match.
     - Fit with the topic: the `NOT NULL DEFAULT` backfills existing rows, and `IF NOT EXISTS` makes the script safe to re-run.
  2. **User name columns and email unique constraint, plus the registration insert adjusted** (Issue 28, PR #22).
     - Commits: 1a31a14 and ad20328, merged as 7899af2.
     - Scripts:
       - [006_AddUserNameColumns.sql:1](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Tables/006_AddUserNameColumns.sql#L1): `ALTER TABLE Users ADD FirstName NVARCHAR(100) NOT NULL DEFAULT '', LastName NVARCHAR(100) NOT NULL DEFAULT '';`
       - [007_AddUsersEmailConstraint.sql:1](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Tables/007_AddUsersEmailConstraint.sql#L1): `ALTER TABLE Users ADD CONSTRAINT AK_Email UNIQUE (Email)`
       - Authorship: both files are entirely yours (*spot-checked*).
     - Insert adjusted: [UserCommands.cs:30](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Commands/Users/UserCommands.cs#L30) now inserts `FirstName, LastName`.
     - The unique constraint backs PR #22's "email uniqueness" requirement, and `DuplicateKeyException` maps SQL errors 2627/2601 to a domain error.
  3. **Initial schema and indexes from the ER diagram** (PR #4, "Add sql scripts based on diagram", commit bfefd7a, *verified yours*; follow-ups aff0e42 and afc872c in PR #5).
     - Tables: `Users`, `Organizations`, `Members`, `RefreshTokens` and `CreateDatabase.sql`. Example DDL: `CONSTRAINT FK_Members_Users FOREIGN KEY (UserId) REFERENCES Users (Id) ON DELETE CASCADE, CONSTRAINT UQ_Members_UserOrg UNIQUE (UserId, OrganizationId), CONSTRAINT CK_Members_Role CHECK (Role IN ('User','Viewer'))`.
     - Indexes, all still yours:
       - [Indexes/Users.sql:1](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Indexes/Users.sql#L1): `CREATE UNIQUE INDEX IDX_Users_Email ON Users (Email);` (*spot-checked*)
       - [Indexes/Organizations.sql](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Indexes/Organizations.sql): `IDX_Organizations_Name`
       - [Indexes/RefreshTokens.sql](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Indexes/RefreshTokens.sql): `IDX_RefreshTokens_Token`
     - PR #4: "Each file for table scripts is numerated in the order it needs to be applied. All indexes are applied after all tables are created."
     - The current `Tables/001–005` were rewritten by Oleksandra Shyshkanova (c2d41d6, 146efa0), so cite the original commit.
  4. **Base seed scripts:** `Seed/001_SeedRoles.sql` and `Seed/002_SeedDefaultOrganization.sql`. Weak: these are data, not DDL.
  5. **Migrations applied successfully.** Weak and indirect: the `Deploy to Azure` runs are green (migrations run on API startup), and the scripts are idempotent.
- **Views:** none found in your scripts.
- **Gaps:**
  - None of your indexes is on a later feature table.
  - "Applied without data issues" is shown only indirectly.
  - 007 adds `UNIQUE (Email)` with no check for existing duplicates, so it would fail on dirty data.
- **Excluded:**
  - The current `Tables/001–005`: Oleksandra Shyshkanova.
  - `UserCommands.cs` lines 28 and 31–37: koval.
  - Later table scripts (monitors 010/011, poll results, dashboard, email verification, password reset, login attempts, refresh-token refactor) and the later index scripts: others.
  - DbUp setup: Artem Koval.
- **Suggestion:** Add an idempotent covering index on `Monitors (OrganizationId, NextExecutionAt)` for the Worker's due-monitor query (`IF NOT EXISTS` on `sys.indexes`), or a `vw_MonitorStatusSummary` view used by a query.

### Generate Dummy Data for Testing Environments; `junior`

> **Description**: Create and maintain dummy datasets for testing environments on functional and data requirements. Ensure the generated data reflects realistic structure and edge cases so features can be validated reliably. Update datasets when data models or business rules change to keep tests relevant and stable.
>
> **Outcomes**:
> - Data generation module producing realistic datasets;
> - Automated seeding logic integrated into test setup;
> - Sample datasets documented for QA usage;

- **Status:** Done
- **Verdict:** Partially covered. The config-gated dev seeding and the seed scripts are yours; the dataset is small, with no edge cases and no seeding in test setup.
- **Evidence:**
  1. **Dev-only seeding logic in `DatabaseInitializer`** (PR #7, "Seed database with default users").
     - Location: [Pulse.DAL/Database/DatabaseInitializer.cs:11](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Database/DatabaseInitializer.cs#L11)
     - Commits: dbe2294 (squash), 8bf55b4 ("move default user seeding to dev environment") and 6dab241.
     - Authorship: lines 11, 19–23, 34–36, 38, 40–41, 43 and 45–47 are yours (*spot-checked lines 20–22*).
     - Snippet: `public static void RunMigrations(string connectionString, bool seedDevData = false) ... if (seedDevData) { RunScripts(connectionString, MigrationConstants.DevSeedFolder); } ... return !scriptName.Contains(MigrationConstants.DevSeedFolder, ...)`
     - Fit with the topic: dev data runs only when enabled, and the normal passes skip the Dev folder.
  2. **Config switch that turns dev seeding on** (PR #7).
     - [Pulse.API/appsettings.json:9](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/appsettings.json#L9): `"Database": { "SeedDevData": false }`. Lines 9–11 are yours (*spot-checked*).
     - [DatabaseMigration.cs:25](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Database/DatabaseMigration.cs#L25): passes `seedDevData` through. This line is yours (*spot-checked*).
     - *Orchestrator correction:* the line that reads the flag from config now lives at [Program.cs:65](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.API/Program.cs#L65), and blame credits Saddy Yukino (bf19d8f), who moved it. Your original version is in dbe2294.
     - 8bf55b4 also set `SeedDevData: true` in a Development settings file, which is no longer tracked.
  3. **Seed datasets you wrote** (dbe2294, f51634f, 2bfd2dd).
     - [Dev/Seed/003_SeedDefaultUser.sql:1](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Dev/Seed/003_SeedDefaultUser.sql#L1): all 19 lines yours. It inserts `IF NOT EXISTS (SELECT 1 FROM Users WHERE Email = 'email@mail.com') ... INSERT INTO Users ... ('John', 'Doe', <hash>)`, plus a Members link with the "User" role.
     - [Seed/001_SeedRoles.sql](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Seed/001_SeedRoles.sql): User and Viewer roles, inserted with `WHERE NOT EXISTS`.
     - [Seed/002_SeedDefaultOrganization.sql](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Seed/002_SeedDefaultOrganization.sql): the "Default" organization.
     - The data uses fixed GUIDs from `SeededIds.cs` (all yours) and is safe to re-run.
  4. **Documented for QA in the PR #7 description:** "default User (email: email@mail.com, password: 123456) / Member Roles (User, Viewer) / default Organization (name: Default) / default User as a Member of default Organization with 'User' Role (seeded only in Development environment)". It was reviewed by kovalllllll, Shyshkanova2005 and others.
  5. **`MigrationConstants` with the dev-seed folder constant** (6dab241). Supporting only: the current file is koval's.
- **Gaps:**
  - The dataset is tiny (1 user, 1 organization, 2 roles) and there is no generator module.
  - No edge-case data, such as an unverified user, a Viewer-role user, or long or Unicode names.
  - You haven't updated your seed data since: the later dev seeds 004–007 are others'.
  - No test-setup integration (no integration-test fixture calls the seeding).
  - The documentation exists only in the PR description; there is no README.
- **Excluded:**
  - `Dev/Seed/004_SeedMonitors.sql`: Saddy Yukino and mykhailo-bi.
  - `005`–`007`: Ostap.
  - The `DatabaseInitializer` base: Oleksandra Shyshkanova.
  - Later `DatabaseInitializer` edits: Saddy Yukino and koval.
  - The current `MigrationConstants.cs`: koval.
- **Suggestion:**
  - Add a "Development seed data" section to the README covering the user's credentials, organization and role, the `Database:SeedDevData` flag and the `Scripts/Dev/Seed` folder.
  - Add an edge-case dev seed script, for example an unverified user, a Viewer-role user and Unicode names.
  - Add an integration-test fixture that calls `RunMigrations(cs, seedDevData: true)`.

### Order and group data from a database using query language; `key`, `junior`

> **Description**: Write database queries that order and group data according to feature requirements. Apply sorting and aggregation to return structured, meaningful results for reports, screens, and downstream processing. Verify that query output matches the expected business logic and handles common edge cases.
>
> **Outcomes**:
> - Implemented queries with ordering and grouping logic in the codebase;
> - Updated data access layer to return aggregated and sorted results;
> - Tests covering grouped and ordered query results;

- **Status:** Done
- **Verdict:** Not found
- **Evidence:**
  - None. The worker searched all your commits (`--all`, including the deleted `RoleQueries`) for `ORDER BY`, `GROUP BY`, `COUNT(`, aggregates, `OFFSET/FETCH`, `HAVING` and LINQ `OrderBy`/`GroupBy`. No line of yours uses any of them.
  - The pattern matches it did find were false positives: `MIN`/`MAX`/`SUM` matched inside `DATETIMEOFFSET`/`SYSUTCDATETIME()` in migration and seed scripts.
  - The DAL work closest to this topic is single-row lookups and writes (`GetByIdAsync`, PR #65), which do no ordering or grouping.
  - *Orchestrator correction:* the worker said none of the index scripts are yours. Blame shows you wrote `Indexes/Users.sql`, `Organizations.sql` and `RefreshTokens.sql` in PR #4 (bfefd7a). They are not ordering or grouping work, so the verdict stands.
- **Gaps:**
  - No ordering or grouping queries.
  - No aggregated or sorted results in the DAL.
  - No tests of ordered or grouped results.
- **Excluded:**
  - Polling query `ORDER BY`: Ostap, Oleksandra Shyshkanova, mykhailo-bi and Saddy Yukino.
  - `GetByEmailForAuthAsync` (`ORDER BY m.JoinedAt DESC`): dianahavrysh, Ostap, Oleksandra and koval.
  - `OFFSET/FETCH` pagination: Ostap (PRs #57, #64, #72 and #81).
  - The later index scripts: Oleksandra Shyshkanova (#73), mykhailo-bi (#68), Artem Koval (#70) and Ostap (#41).
- **Suggestion:** Add a "monitor summary" query in `MonitorQueries.cs`, such as a count of monitors per status per organization using `GROUP BY` and `COUNT(*)` with `ORDER BY` for a stable order. Map it to a DTO in a BL handler, and test it for an empty organization and for ties. Another option is a "recent poll results" query with `ORDER BY ... DESC` and a per-monitor failure count.

### Implement and modify database structure; `key`, `middle`

> **Description**: Design and implement changes to the database structure based on evolving functional and non-functional requirements. Analyze data relationships and constraints to choose appropriate structures that support data integrity and performance. Modify existing schemas and related artifacts while preserving compatibility with current application behavior and stored data.
>
> **Outcomes**:
> - Updated schema definitions reflecting new requirements;
> - Implemented migration scripts adjusting existing structures;
> - Data validation results confirming structural consistency;

- **Status:** Done
- **Verdict:** Partially covered. Your schema design and additive migrations are solid; "data validation results" is indirect only.
- **Evidence:**
  1. **Initial schema designed from the ER diagram** (PR #4, commit bfefd7a, *verified yours*).
     - Files: `Users`, `Organizations`, `Members`, `RefreshTokens`, `CreateDatabase.sql` and the indexes.
     - Original `03_Members.sql`: `FOREIGN KEY (UserId) REFERENCES Users (Id) ON DELETE CASCADE`, `FOREIGN KEY (OrganizationId) REFERENCES Organizations (Id) ON DELETE CASCADE`, `UNIQUE (UserId, OrganizationId)`, `CHECK (Role IN ('User','Viewer'))`.
     - Fit with the topic: the cascades prevent orphan memberships, the composite unique key prevents duplicate memberships, and the CHECK limits roles. A PasswordHash length constraint was added after review.
     - [Indexes/Users.sql:1](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Indexes/Users.sql#L1) `CREATE UNIQUE INDEX IDX_Users_Email` is still entirely yours.
  2. **Schema revision with design decisions defended in review** (PR #5, aff0e42/afc872c; *PR author and replies verified*).
     - Changes: the Members `Role` CHECK was replaced with a `Roles` lookup table, `NEWID()` with `NEWSEQUENTIALID()`, and `DateTime2` with `DateTimeOffset`; `VARCHAR` became `NVARCHAR` for `Organizations.Name` and `Users.Email`.
     - You weighed each suggestion and kept `VARCHAR` where it was justified. Your replies:
       - "role names will contain only latin characters"
       - "tokens won't have characters from NVARCHAR, saves some space (considering that usually we create new refresh token each time old access token expires)"
       - "most hashing algorithms create hash that is compatible with VARCHAR"
     - The reviewer agreed.
     - Fit with the topic: this is analysing data types and relationships against storage and performance needs.
  3. **Migration that adjusts an existing table while keeping stored data valid** (PR #22, 7899af2).
     - [006_AddUserNameColumns.sql:1](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Tables/006_AddUserNameColumns.sql#L1): `NOT NULL DEFAULT ''` backfills existing rows.
     - [007_AddUsersEmailConstraint.sql:1](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Tables/007_AddUsersEmailConstraint.sql#L1): `ADD CONSTRAINT AK_Email UNIQUE (Email)`.
     - Both files are entirely yours.
     - The app was adjusted to match: [UserCommands.cs:44](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Commands/Users/UserCommands.cs#L44) `catch (SqlException ex) when (ex.Number is 2627 or 2601)` handles a unique violation, and the insert now writes `FirstName`/`LastName`.
  4. **Idempotent audit-column migration on `Monitors`** (PR #65, e59d82e/ee91866).
     - Location: [015_AddAuditColumnsToMonitors.sql:1](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Tables/015_AddAuditColumnsToMonitors.sql#L1)
     - It adds the columns under `IF NOT EXISTS (SELECT 1 FROM sys.columns ...)`, as `DATETIMEOFFSET NOT NULL DEFAULT SYSUTCDATETIME()`, following the type convention agreed in PR #5. Existing rows are backfilled.
     - The update command and read query were adjusted to use the new columns.
  5. **Reference-data seeds for the `Roles` table and the default organization** (PR #7).
     - Files: [Seed/001_SeedRoles.sql:1](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Seed/001_SeedRoles.sql#L1) (all 9 lines yours, *spot-checked*) and [002_SeedDefaultOrganization.sql:1](https://github.com/SS-Academy-5564/Server/blob/8ed3bfafa78f9778d8f1b15a345279e86e3c402a/Pulse.DAL/Scripts/Seed/002_SeedDefaultOrganization.sql#L1).
     - They insert fixed GUIDs guarded by `WHERE NOT EXISTS`, so they are safe to re-run.
- **Gaps:**
  - No explicit data validation result. The only evidence is the green `Deploy to Azure` runs (migrations run on API startup), and those runs include other people's migrations too.
  - Risks:
    - 007 doesn't check for or remove existing duplicate emails first. It also duplicates the earlier `IDX_Users_Email` unique index, which is why the practical risk is low.
    - 006 leaves legacy users with blank names.
    - 015 has no down-migration.
  - In the PR #4 review, kovalllllll asked for indexes on foreign-key columns, and no reply of yours appears. Those indexes came later from others (`014/015_Add_IDX_Members_*`).
  - The `NEWSEQUENTIALID` performance idea came from the reviewer Pichus, not from you.
- **Excluded:**
  - The current `Tables/001–005`, `003_Roles` and `004_Members`: rewritten by Oleksandra Shyshkanova (c2d41d6 in PR #6, and 146efa0).
  - DbUp wiring and fixes: Oleksandra Shyshkanova and Artem Koval.
  - The PR #5 design suggestions came from reviewers Pichus and kovalllllll. You implemented and defended them but did not originate them.
  - Migrations 008–013 and 016+: others.
- **Suggestion:** In your next migration PR, run a check before the change (for example `SELECT Email, COUNT(*) FROM Users GROUP BY Email HAVING COUNT(*) > 1` before adding a unique constraint) and paste the output into the PR description as data-validation evidence. Add a matching rollback script.

## Summary

| Topic | Verdict | Best artifact |
| --- | --- | --- |
| Manage collections of data using language | Partially covered (weak) | `Pulse.BL/DependencyInjection/ServiceCollectionExtensions.cs` (7899af2, PR #22/#35) |
| Store, reuse, and operate on basic data types | Partially covered | `Pulse.API/Common/Validation/MonitorValidationRules.cs` (613d8d5/ee91866, PR #65) |
| Use and maintain language operators and comments | Partially covered | `Pulse.DAL/Common/Repository/UnitOfWork.cs` (PR #40) |
| Use basic structures for storing and reusing information | Partially covered | `Pulse.API/Common/Validation/MonitorValidationRules.cs` extraction (613d8d5, PR #65) |
| Apply and maintain control flow structures | Partially covered | `UpdateMonitorHandler.cs` + `UpdateMonitorHandlerTests.cs` (ee91866, PR #65) |
| Handle exceptions using language capabilities | Partially covered | `UnitOfWork.cs` rollback guard + `UnitOfWorkTests.cs` (PR #40); `DuplicateKeyException` (7899af2, PR #22, since deleted) |
| Handle user interaction with events handlers | Not found (UI); weak backend analogue | `UpdateMonitorHandler.cs` (PR #65), indirect |
| Reuse and encapsulate related data and behavior | Covered | `UnitOfWork`/`IDbSession` refactor + tests (PR #40) |
| Use built-in iterators to traverse through different types of collections | Partially covered | LINQ + `foreach` deconstruction in `ServiceCollectionExtensions.cs` (7899af2/f387c12, PR #22/#35) |
| Create and use custom exceptions | Partially covered | `DuplicateKeyException` + DAL throw + BL mapping + test (7899af2, PR #22; since removed) |
| Generate documentation through tools or libraries | Partially covered | XML doc comments commit 4f708af (PR #22); `IUnitOfWorkFactory.cs` |
| Simplify database management using libraries | Partially covered | `Pulse.DAL/Common/Repository/*` UoW + `IDbSession` abstraction (8813934, PR #40) |
| Validate data with tools and libraries | Covered | `RegistrationRequestValidator` + `PasswordValidationRules` + 150-line tests (PR #22); update-monitor validator + 206-line tests (PR #65) |
| Manage project dependencies with package managers | Partially covered | `Pulse.DAL.csproj` SqlClient Azure package + version fix (ad8bca6/ea2956b, PR #49) |
| Containerize application for simplified distribution | Partially covered | `.github/workflows/deploy.yml` image build/push/deploy (PR #49, green runs) + container health endpoints |
| Manage applications with framework command line interfaces | Partially covered (weak, inferred) | `build-and-test.yml` dotnet restore/test (PR #50); csproj package add (ad8bca6, PR #49) |
| Apply security practices and approaches to protect the application with framework | Partially covered | Registration + password validators (PR #22); `MigrationConnection` least-privilege + CORS-to-config (PR #49) |
| Use framework capabilities to implement basic navigation | Not found (no UI); weak API-route analogue | `UpdateMonitorController` routes (PR #65) |
| Extend basic server capabilities with middleware | Partially covered (weak) | `/health` endpoint in API pipeline + Worker HTTP pipeline (PR #49); no custom middleware |
| Handle exceptions using framework capabilities | Partially covered | `DuplicateKeyException` → `ConflictError` translation (PR #22); `UnitOfWork` rollback recovery (PR #40) |
| Apply community-recommended practices and methodologies for automating testing | Partially covered | `UpdateMonitorHandlerTests.cs` conventions (PR #65); test rename refactor 488fdff (PR #35); no coverage review |
| Structure tests using framework capabilities | Covered | `ValidRequest()` + `with` helpers, constructor setup, `[Theory]` in UpdateMonitor tests (PR #65) |
| Use assertions to validate test outcomes | Covered | UpdateMonitor handler/validator/controller tests + `UnitOfWorkTests` (PR #65, #40); green CI on PR #65 |
| Use dummy data for testing | Covered | `ValidRequest()`/`ExistingRecord()` builders + boundary `[InlineData]` (PR #65); dev seed `003_SeedDefaultUser.sql` (PR #7) |
| Use unit test techniques | Covered | 55 tests in 7 fully-owned test files (PR #22/#40/#65); UoW testability refactor (PR #40); green CI on all PRs |
| Create components and modules using basic design techniques | Covered | Update-monitor feature across API/BL/DAL + migration 015 + tests (PR #65) |
| Create reusable structures by applying design strategies and methodologies | Covered | `UnitOfWork`/`IDbSession` used by 18 production files across auth/monitors/widgets/org/polling, many by other authors (PR #40); generic handler registration (PR #35) |
| Implement solutions based on different requirements types | Covered (no performance work) | PR #65 DoD mapped to code + tests; non-functional PR #49 / #40 |
| Select data from a database using query language | Partially covered | `MonitorQueries.GetByIdAsync` JOIN + WHERE (613d8d5, PR #65) |
| Create and modify database objects | Covered (no views) | Migration 015 + adjusted queries (PR #65); 006/007 (PR #22); initial schema + indexes (PR #4) |
| Generate Dummy Data for Testing Environments | Partially covered | Config-gated dev seeding in `DatabaseInitializer` + `003_SeedDefaultUser.sql` (PR #7) |
| Order and group data from a database using query language | Not found | — |
| Implement and modify database structure | Partially covered | ER-diagram schema (PR #4) + design defended in review (PR #5); additive migrations 006/007/015 |
