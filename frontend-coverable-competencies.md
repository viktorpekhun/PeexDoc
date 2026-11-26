Competencies from the PEEX backend list that can be covered with frontend work (Angular) at the current project.
Excluded: CI/CD-based evidence, database-related items, server-side middleware, containerization.

Each item has an **Evidence ideas** line: where to look for artifacts in the work repository.

## Software - Coding and Programming

### Manage collections of data using language; `key`, `trainee`
**Description**: Manage collection of data in the code by creating, updating, and accessing them based on task requirements. Use appropriate collection types to store and process data correctly for the assigned functionality.

**Outcomes**:
- Implement a data collection handling in a signed module;
- updated logic to add, modify, and retrieve collection items correctly;

**Evidence ideas**: component/service state with arrays, `Map`/`Set`, lists rendered in templates; logic that adds, updates or removes items (tables, filters, selections).

### Store, reuse, and operate on basic data types; `key`, `trainee`
**Description**: Store values using basic data types and apply simple operations to them based on task requirements. Use appropriate types for numbers, text, and logical values to ensure the program produces correct and predictable results.

**Outcomes**:
- Variables and constants implemented using appropriate basic data types;
- Functions or code blocks performing correct operations on stored values;

**Evidence ideas**: typed properties, constants and enums in TypeScript; formatting, calculations, flags in components or pipes.

### Use and maintain language operators and comments; `key`, `trainee`
**Description**: Write and update code using appropriate language operators to implement required logic for assigned tasks. Add and maintain clear comments that explain the purpose of non-obvious code sections so others can understand and modify them safely.

**Outcomes**:
- Working code using appropriate language operators;
- Updated module with clear inline comments;

**Evidence ideas**: optional chaining / nullish coalescing, comparison and logical operators; PRs where you added comments to non-obvious logic.

### Use basic structures for storing and reusing information; `key`, `trainee`
**Description**: Use basic language structures such as variables and simple collections to store information required for the assigned task. Reuse the stored data within the program logic to avoid duplication and keep the solution clear and consistent.

**Outcomes**:
- Source code storing data in variables and collections;
- Program logic reusing stored values across functions;

**Evidence ideas**: shared constants/config objects, values stored in a service and reused across components or methods.

### Apply and maintain control flow structures; `key`, `junior`
**Description**: Apply control flow structures such as conditionals, loops, and branching logic to implement required behavior in assigned tasks. Maintain and update existing control flow to keep the code clear, correct, and aligned with changing requirements.

**Outcomes**:
- Implemented conditional and looping logic in assigned components;
- Refactored existing control flow to remove redundant or unreachable branches;
- Unit tests covering alternative execution paths passing successfully;

**Evidence ideas**: conditional rendering (`@if`/`*ngIf`, `@for`/`*ngFor`, `@switch`), branching in component logic; refactoring PRs that simplified conditions; tests for different branches.

### Handle exceptions using language capabilities; `key`, `junior`
**Description**: Handle runtime errors by applying the language's built-in exception mechanisms within the assigned feature or component. Structure error handling so failures are detected, reported, and managed in a way that prevents crashes and keeps the functionality predictable.

**Outcomes**:
- Implemented structured exception handling in the updated component;
- Added custom exception types for domain-specific errors;
- Added tests covering expected and failure scenarios;

**Evidence ideas**: `try/catch`, RxJS `catchError` around HTTP calls, error states in UI; tests for failed requests.

### Handle user interaction with events handlers; `junior`
**Description**: Handle user interactions by implementing and updating event handlers that respond to actions such as clicks, input changes, or submissions. Ensure that events trigger the correct behavior, update the application state as required, and prevent unintended side effects within the assigned functionality.

**Outcomes**:
- Implemented event handlers connected to UI elements for assigned feature;
- Updated component logic to reflect user-triggered state changes;
- Added tests covering expected event-driven behavior;

**Evidence ideas**: `(click)`, `(change)`, `(ngSubmit)` handlers, `@Output`/`EventEmitter`, `@HostListener`; tests triggering events.

### Reuse and encapsulate related data and behavior; `key`, `junior`
**Description**: Group related data and behavior into cohesive units to reduce duplication and improve clarity within the assigned component. Refactor existing code to reuse common logic and expose clear interfaces that make the functionality easier to understand and extend.

**Outcomes**:
- Refactored component introducing encapsulated data structures;
- Extracted shared logic into reusable modules;
- Updated unit tests covering new encapsulated behavior;

**Evidence ideas**: logic extracted into services, utility functions, pipes or directives; interfaces/models for related data.

### Use built-in iterators to traverse through different types of collections; `key`, `junior`
**Description**: Use built-in iterators to traverse different types of collections when implementing feature logic or data processing tasks. Apply iteration construct appropriately to access and transform elements, reducing manual index management and improving code clarity and correctness.

**Outcomes**:
- Implemented collection traversal using built-in iterators;
- Refactored manual loops to iterator-based logic;
- Tests validating correct iteration behavior;

**Evidence ideas**: `map`/`filter`/`reduce`/`find`/`some`, `for...of`, `Object.entries`; RxJS operators over streams; refactoring index loops.

### Create and use custom exceptions; `middle`
**Description**: Design and implement custom exception types that represent specific error scenarios within the application domain. Replace generic error handling with these exceptions to make failure cases explicit and easier to understand. Structure exception usage consistently across modules to improve readability, traceability, and support for troubleshooting.

**Outcomes**:
- Implement custom exception classes integrated into modules;
- Refactor existing error handling to use custom exceptions;
- Unit tests covering custom exception scenarios;

**Evidence ideas**: classes extending `Error` for domain/API errors, mapping `HttpErrorResponse` to typed app errors; tests for those cases.

## Software - Libraries Integration

### Generate documentation through tools or libraries; `key`, `middle`
**Description**: Generate and maintain documentation using available tools or libraries to reflect the current structure and usage of the codebase. Decide how to structure the documentation content so it clearly explains public interfaces, the configuration options, and expected behaviors. Keep documentation aligned with code changes to support onboarding, integration, and long-term maintainability.

**Outcomes**:
- Configured automated documentation generation within the codebase;
- Added structured documentation comments to public modules and interfaces;
- Updated documentation outputs reflecting recent code changes;

**Evidence ideas**: API documentation for the complex page (25 API calls) written to enable migration from the old Angular to the new one: structure, endpoints, request/response contracts, how the team used it. Mention the tool used (Confluence, Markdown, Swagger/OpenAPI, Compodoc/TypeDoc). If it was written by hand, add JSDoc/TSDoc comments to the related services as supporting evidence.

### Validate data with tools and libraries; `middle`
**Description**: Design and implement data validation logic using appropriate tools and libraries to enforce input constraints and business rules. Analyze validation requirements, choose suitable approaches, and integrate them into the application flow to prevent incorrect or inconsistent data from propagating. Evaluate validation coverage and edge cases to ensure data integrity across defined boundaries.

**Outcomes**:
- Implemented validation rules integrated into application modules;
- Refactored data models to enforce structured constraints;
- Automated tests covering validation scenarios and edge cases;

**Evidence ideas**: Reactive Forms `Validators`, custom/async validators, schema validation of API responses (e.g. Zod); tests for invalid input.

## Software - Development Environment

### Manage environments using built-in operating system tools; `key`, `trainee`
**Description**: Set up and manage development environments using built-in operating system tools based on the requirements of the assigned task. Configure system settings, environment variables, and local resources so the application runs correctly and consistently during development.

**Outcomes**:
- Shell scripts configuring environment variables;
- Configuration files updated for local development setup;

**Evidence ideas**: `environment.*.ts`, `proxy.conf.json`, npm scripts, terminal setup of the project in DevBox.

### Manage project dependencies with package managers; `key`, `junior`
**Description**: Manage project dependencies using package managers to add, update, and remove libraries required for assigned features or fixes. Resolve version conflicts and ensure compatibility between dependencies and existing codebase. Keep dependency definitions consistent and up-to-date to prevent build or runtime issues.

**Outcomes**:
- Updated dependency configuration with required libraries;
- Resolved version conflicts and adjusted dependency constraints in codebase;
- Regenerated lock file reflecting consistent dependency tree;

**Evidence ideas**: PRs changing `package.json` and the lock file; peer dependency conflicts you resolved.

### Debug applications using debugging tools and techniques; `key`, `junior`
**Description**: Investigate application issues by reproducing defects, analyzing the execution flow, and identifying the root cause within the assigned component. Apply appropriate debugging techniques to fix the problem and verify that the solution resolves the issue without introducing regressions.

**Outcomes**:
- Fixed defect in application module code;
- Added targeted logging and validation checks;
- Test case reproducing and verifying the fix;

**Evidence ideas**: bug tickets + fix PRs; investigation via DevTools, network tab, breakpoints, Angular DevTools; a test reproducing the bug.

### Use version control tools to manage source code changes; `key`, `junior`
**Description**: Use version control tools to track, commit, and organize source code changes for assigned tasks, manage branches, resolve conflicts, and keep the repository history clear so that team members can collaborate without losing or overwriting work. Maintain a structured commit history that reflects implemented changes and supports traceability.

**Outcomes**:
- Committed feature changes to repository;
- Resolved merge conflicts in source code;
- Branch containing isolated task-specific modifications;

**Evidence ideas**: merged PRs, feature branches per ticket, PRs with resolved conflicts.

### Distribute source code and changes using version control tools; `key`, `middle`
**Description**: Distribute source code and incremental changes through a version control system by structuring commits, branches, and integration for assigned features or fixes. Analyze and resolve conflicts when integrating parallel work, preserving a clear and traceable history of changes. Manage repository structure and change sets to support collaboration, rollback, and auditability across the codebase.

**Outcomes**:
- Structured commits and branches containing implemented changes;
- Integrated changes with the resolved merge conflicts in the codebase;
- Repository history showing traceable changes linked to tasks;

**Evidence ideas**: commit messages / branch names linked to tickets, rebases or conflict resolution while integrating parallel work.

## Software - Framework Implementation

### Manage applications with framework command line interfaces; `key`, `trainee`
**Description**: Use framework command line interfaces to create, run, and update application components based on the assigned task. Execute common commands to manage configuration, build processes, and local application lifecycle following team conventions.

**Outcomes**:
- Updated project configuration via CLI commands;
- Generated and modified application files;

**Evidence ideas**: `ng generate`, `ng serve`/`ng build`/`ng test`, `ng update`, changes in `angular.json`.

### Apply security practices and approaches to protect the application with framework; `key`, `junior`
**Description**: Apply built-in security practices provided by the framework to protect application components based on defined requirements. Configure authentication, authorization, input validation, and data protection mechanisms to prevent common vulnerabilities. Review and update existing code to address identified security gaps and ensure the application handles sensitive data safely.

**Outcomes**:
- Implemented authentication and authorization configuration in application code;
- Added input validation and data protection logic to relevant modules;
- Updated existing components to address identified security vulnerabilities;

**Evidence ideas**: route guards (`canActivate`), auth interceptors adding tokens, role-based UI, form validation, `DomSanitizer` / avoiding `innerHTML`.

### Use framework capabilities to implement basic navigation; `key`, `junior`
**Description**: Use framework capabilities to implement basic navigation flows based on defined requirements, configure routes, and link views so users can move between screens consistently and without errors.

**Outcomes**:
- Navigation structure implemented in application code;
- Routing configuration added for defined views;
- Basic navigation tests covering main flows;

**Evidence ideas**: route configuration, lazy-loaded routes, `routerLink`, `Router.navigate`, route params/query params; navigation tests.

### Handle exceptions using framework capabilities; `key`, `middle`
**Description**: Design and implement exception handling using built-in framework mechanisms to manage errors across application layers. Analyze different failure scenarios and choose appropriate handling strategies such as propagation, transformation, or recovery based on context. Structure error handling to provide meaningful feedback to consumers while preserving system stability and traceability.

**Outcomes**:
- Implemented centralized exception handling integrated into application code;
- Refactor components to use consistent framework-based error handling patterns;
- Document error classification and handling approach in a technical design note;

**Evidence ideas**: custom `ErrorHandler`, HTTP error interceptor, RxJS `catchError`/`retry` strategies, user-facing error notifications.

## Software - Markup and Styling

### Add styling to template document; `middle`
**Description**: Add styling rules to a template document based on provided requirements and team conventions. Apply layout, typography, and visual adjustments so the document displays correctly and matches the expected design.

**Outcomes**:
- Updated template file with applied styling rules;
- Styled document renders correctly according to requirements;

**Evidence ideas**: component SCSS/CSS matching designs, screenshots before/after.

### Handle overflowing content on a page; `middle`
**Description**: Handle overflowing content on a page by applying appropriate markup and styling adjustments based on the signed requirements. Ensure that text, media, and containers display correctly within their boundaries and do not break the page layout.

**Outcomes**:
- Updated markup and styles to control overflow behavior;
- Page sections render correctly without layout breakage;

**Evidence ideas**: `overflow`, `text-overflow: ellipsis`, scrollable tables/containers, fixes for long text breaking layout.

### Use basic box model and handle margin collapsing; `middle`
**Description**: Use the basic box model to control spacing, borders, and element dimensions in assigned layout tasks. Handle margin collapsing correctly to avoid unexpected gaps and ensure that page structure matches the provided design.

**Outcomes**:
- Styled layout applying box model properties;
- Fixed margin collapsing issues in page styles;

**Evidence ideas**: spacing/padding/border fixes, `box-sizing`, layout bugs caused by margins.

## Software - Code-Based Testing

### Apply community-recommended practices and methodologies for automating testing; `key`, `junior`
**Description**: Apply community-recommended practices and methodologies when writing and maintaining automated tests for assigned features. Structure, name, and organize tests according to accepted patterns to improve readability, reliability, and long-term maintainability of the test suite.

**Outcomes**:
- Automated tests implemented following recommended structure and conventions;
- Existing tests refactored to align with accepted patterns;
- Test coverage report reviewed with identified gaps addressed;

**Evidence ideas**: `*.spec.ts` following Arrange-Act-Assert, clear test names, coverage report (`ng test --code-coverage`).

### Structure tests using framework capabilities; `key`, `junior`
**Description**: Structure automated tests using capabilities provided by the testing framework to organize cases, share setup logic, and manage test data for the assigned component. Apply grouping, lifecycle management, and reusable configurations to keep tests clear, isolated, and easy to maintain as the codebase evolves.

**Outcomes**:
- Test suite organized with logical grouping and shared setup;
- Reusable test fixtures or helpers implemented in code;
- Updated test coverage for new functionality without duplication;

**Evidence ideas**: `describe` grouping, `beforeEach` with `TestBed`, shared mocks/helpers.

### Use assertions to validate test outcomes; `key`, `junior`
**Description**: Use assertions in automated tests to validate that implemented functionality produces the expected results based on requirements. Apply appropriate assertion types to check outputs, state changes, and error conditions so that defects are detected early and test behavior is explicit.

**Outcomes**:
- Test cases updated with appropriate assertions;
- Implemented negative and edge case assertions in tests;
- Failing and passing test results reflecting expected behavior;

**Evidence ideas**: `expect(...).toEqual/toHaveBeenCalledWith/toThrow`, negative and edge case checks.

### Use dummy data for testing; `key`, `junior`
**Description**: Use dummy data to validate application behavior under different scenarios for the assigned feature or component. Create and maintain representative test inputs that simulate real-world and edge case conditions to verify correctness and prevent regressions.

**Outcomes**:
- Test cases implemented with representative dummy data;
- Dummy data generators or fixtures added to test codebase;
- Updated documentation describing covered scenarios;

**Evidence ideas**: mock API responses, fixture files, factory functions for test models.

### Use unit test techniques; `key`, `junior`
**Description**: Write and execute unit tests for implemented functionality based on requirements and unexpected behavior. Cover typical flows, edge cases, and error conditions to verify that the code works as intended. Maintain and update tests when the related code changes to prevent regressions and keep the functionality reliable.

**Outcomes**:
- Implemented unit tests covering business logic scenarios;
- Refactored code to improve testability;
- Test suite run successfully with new tests;

**Evidence ideas**: unit tests for services/components/pipes, spies and mocked dependencies, refactors for testability (DI, pure functions).

## Software - Application Design

### Create components and modules using basic design techniques; `trainee`
**Description**: Create components and modules based on given requirements using basic design techniques and team conventions. Structure the code clearly so it's easy to understand. Extend and integrate with other parts of the system.

**Outcomes**:
- Implemented component matching specific requirements;
- Integrated module with existing codebase;

**Evidence ideas**: new Angular components/modules (or standalone components) integrated into existing pages.

### Create reusable structures by applying design strategies and methodologies; `junior`
**Description**: Create reusable structures by applying appropriate design strategies and methodologies based on functional and non-functional requirements. Structure components and interactions so they can be added or adapted without rework in similar scenarios. This work reduces duplication and supports consistent implementation across related features.

**Outcomes**:
- Implemented reusable component module used in multiple features;
- Refactored existing code to apply a consistent design structure;
- Tests covering the reusable structure with passing results;

**Evidence ideas**: shared components with `@Input`/`@Output`, directives, pipes, services used in several features; patterns aligned with the migration to the new Angular.

### Implement solutions based on different requirements types; `junior`
**Description**: Implement solutions based on functional and non-functional requirements, translating them into working application behavior for the assigned scope. Handle different requirements such as business rules validation, performance expectations, and edge cases within a feature or component. Verify that the implemented solution satisfies the stated acceptance criteria and integrates correctly with existing parts of the system.

**Outcomes**:
- Implemented feature covering functional and non-functional requirements;
- Added validation and error handling logic;
- Test covering implemented scenarios in project;

**Evidence ideas**: a ticket with acceptance criteria + PR; performance work (`OnPush`, `trackBy`, lazy loading), validation and error handling.

## Software - Cloud Environment

### Access cloud environment for developing and debugging; `junior`
**Description**: Access the assigned cloud environment to develop, run, and debug application functionality based on task requirements. Configure project settings and credentials to connect the application to required cloud resources and verify the changes can be tested in that environment. Identify and resolve environment-related issues that block development to enable smooth feature implementation and troubleshooting.

**Outcomes**:
- Application configured to run in cloud development environment;
- Updated project configuration enabling remote debugging sessions;
- Documented environment access and setup steps for the team;

**Evidence ideas**: daily development and debugging in DevBox: access setup, credentials, running and debugging the app remotely, environment issues you solved, any setup notes you wrote for the team.
