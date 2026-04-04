This section tracks refactoring work performed each sprint. Refactoring commits should be clearly identifiable and linked to the modified files/lines in GitHub.

_**Team convention: refactoring commits should use the prefix [Refactoring] in the commit message and include a short description of the refactoring type and intent. + When linking a commit, use the GitHub URL that includes the #diff-...R### suffix so it opens directly on the refactored lines.**_

***

For **Sprint 1**, no refactoring activity was recorded.
 

***

For **Sprint 2**, no refactoring activity was recorded.

***

# Sprint 3 Refactoring Report - MapScreen Refactor

**Overview**: The MapScreen component was refactored from a large, multi-responsibility screen into a modular and maintainable architecture composed of utility modules, UI components, custom hooks, and routing strategies.

**Goals**
* Improve readability and separation of concerns
* Reduce complexity and code smells (Large Class doing too many things, Long Methods)
* Enable easier testing and future extensions
* Explicitly apply software design patterns

**Result**: The refactor achieved clearer responsibilities, improved testability, and reduced risk when evolving routing and navigation features.


**_Phase 1 — Extract Pure Utilities_**

- Commit: [Utility extraction](https://github.com/Georges999/soen-390-project-Winter26/pull/111/changes/f486d5029cf8ecea34ddb527e69a303d36e3e97a) 

- Related Pull Request: [Refactor 1-2: Extract utilities & components from MapScreen #111](https://github.com/Georges999/soen-390-project-Winter26/pull/111)

**Description**: Non-React, computation-only logic was extracted into standalone utility modules.

**Extracted Modules** : _geoUtils.js, getPolygonCenter, distanceMeters, buildDotCoords, textUtils.js, normalizeText, stripHtml, shuttleUtils.js, Shuttle schedule normalization, Departure time calculation_

**Refactoring Types**
* Extract Method
* Move Function
* Extract Module

**Impact**
* Reduced logic density in MapScreen
* Utility functions became independently unit-testable
* Improved readability and reuse across the codebase


_**Phase 2 — Split UI into Components**_

- Commit: [UI components extraction](https://github.com/Georges999/soen-390-project-Winter26/pull/111/changes/05d36bb2a9794a5f96625b4f63308d023ac9c6a9) 

- Related Pull Request: [Refactor 1-2: Extract utilities & components from MapScreen #111](https://github.com/Georges999/soen-390-project-Winter26/pull/111)

**Description**: Presentational UI was separated from state management and orchestration logic.

**Extracted Components:** _SearchBox, BuildingBottomSheet, DirectionsPanel, ShuttleModal_

-> MapScreen now acts primarily as a container component, passing state and callbacks.

**Refactoring Types**
* Extract Component
* Separate Presentation from Container

**Impact**
* Cleaner JSX structure
* Improved UI maintainability and reuse
* No intentional behaviour changes


_**Phase 3 — Extract SideEffects into Hooks**_

- Commit: [Side-effects into hooks](https://github.com/Georges999/soen-390-project-Winter26/pull/115/changes/de5df073502780198b3cc81426c50b3d6f666d09) 

- Related Pull Request: [Refactor 3-4: extracted useEffects and design pattern from MapScreen #115](https://github.com/Georges999/soen-390-project-Winter26/pull/115)

**Description**: Side-effect-heavy logic previously embedded in MapScreen was moved into custom hooks.

**Extracted Hooks** : _useUserLocation, useCurrentBuilding, useNavigationSteps, useSimulation_

-> MapScreen now orchestrates behaviour instead of directly managing all side effects.

**Refactoring Types**
* Extract Hook
* Separate Concerns

**Impact**
* Reduced complexity of useEffect logic
* Improved debuggability


_**Phase 4 — Routing Strategy Pattern**_

- Commit: [Route strategy patterns](https://github.com/Georges999/soen-390-project-Winter26/pull/115/changes/8743b096537107d26afecb78ce6bb2f001383fc1) 

- Related Pull Request: [Refactor 3-4: extracted useEffects and design pattern from MapScreen #115](https://github.com/Georges999/soen-390-project-Winter26/pull/115)

**Description**: Routing logic was refactored to explicitly apply the Strategy Pattern, replacing large conditional blocks.

**Implementation:**

_routeStrategy.js_

Concrete strategies: _WalkingRouteStrategy, DrivingRouteStrategy, BikingRouteStrategy, PublicTransitRouteStrategy, ShuttleRouteStrategy_

Factory and normalized interface: _getRoutingStrategy(...), getRoute(...)_

**Refactoring Types**
* Replace Conditional with Polymorphism
* Strategy Pattern

**Impact**
* Isolated shuttle and public transit complexity
* Cleaner travel-mode switching logic
* Improved testability of routing decisions

**Overall Result**

The codebase is now:
* Easier to reason about
* Safer to extend
* Better structured for testing and evolution

|Refactoring Type|Commit|
|----------------|------|
|Utility Extraction|[Commit 1](https://github.com/Georges999/soen-390-project-Winter26/commit/f486d5029cf8ecea34ddb527e69a303d36e3e97a)|
|Component Extraction|[Commit 2](https://github.com/Georges999/soen-390-project-Winter26/commit/05d36bb2a9794a5f96625b4f63308d023ac9c6a9)|
|SideEffects Extraction|[Commit 3](https://github.com/Georges999/soen-390-project-Winter26/commit/de5df073502780198b3cc81426c50b3d6f666d09)|
|Strategy Design Pattern for Routing|[Commit 4](https://github.com/Georges999/soen-390-project-Winter26/commit/8743b096537107d26afecb78ce6bb2f001383fc1)|



# Sprint 4 Refactoring Report 

**Overview**: This sprint's refactoring activity focused on improving code maintainability and increasing automated test coverage without altering runtime behaviour. It included extracting presentation logic from MapScreen, removing a duplicated conditional code smell in the routing strategy layer, and expanding unit test coverage for both routing strategies and Google OAuth authentication flows.

**Goals**
* Reduce component complexity and improve readability
* Remove identified code smells
* Increase automated test coverage of critical logic

**Result**: The refactor improved modularity, clarified some responsibilities between components, and significantly increased test coverage for routing and authentication logic.


**_Phase 1 — Extract Styles from MapScreen_**

- Commit: [extract styles refactoring](https://github.com/Georges999/soen-390-project-Winter26/pull/215/changes/32333aaa3d4205d64dfcbd121779fad28a99516f)

- Related Pull Request: [Refactoring sprint 4](https://github.com/Georges999/soen-390-project-Winter26/pull/215)

**Description**: Inline styling definitions were moved out of MapScreen into a dedicated styles module. This change simplifies the screen component and isolates UI styling from application logic.

**Extracted Modules** : _MapScreen.styles.js‎_

**Refactoring Types**
* Extract Module
* Separate Concerns

**Impact**
* Improved readability of MapScreen
* Cleaner separation between styling and logic
* Easier UI maintenance

_**Phase 2 — Extract Route Rendering from MapScreen**_

- Commit: [extracted the route drawing JSX from MapScreen into a reusable component and added its own test file to maintain coverage](https://github.com/Georges999/soen-390-project-Winter26/pull/215/changes/dd2f64f9bd7105df7a0ce85c0482508388c23ffe)

- Related Pull Request: [Refactoring sprint 4](https://github.com/Georges999/soen-390-project-Winter26/pull/215) 

**Description**: Route visualization JSX was extracted from MapScreen into a dedicated RouteOverlay component and a new tests were created to cover this file. Previously, route rendering logic existed inside a large conditional rendering block handling walking, mixed, and default route modes. The new component receives pre-computed route data from MapScreen through props and focuses solely on visual rendering.

**Extracted Components:** _RouteOverlay.js‎, RouteOverlay.test.js‎_

-> _RouteOverlay.js_ is responsible for rendering route polylines, segment circles and displaying walking and mixed route modes. **MapScreen** fetches route data, applies routing strategy logic and then passes the processed data to **RouteOverlay**.

**Refactoring Types**
* Extract Component
* Separate Presentation from Container

**Impact**
* Reduced JSX complexity in MapScreen
* Clear separation between route computation and rendering
* Improved component-level testability
* No behaviour changes


_**Phase 3 —  Routing Strategy Cleanup & Unit Tests**_

- Commit: [Small refactor in strategy pattern and unit tests added](https://github.com/Georges999/soen-390-project-Winter26/pull/221/changes/9950911e5ed68aead8086aa9b010e8f9f98bc6a5)

- Related Pull Request: [Refactoring Sprint 4 - Part 2](https://github.com/Georges999/soen-390-project-Winter26/pull/221)

**Description**: A duplicated nested conditional block was removed from the shuttle segment snapping logic inside routeStrategy.js. The duplicated condition was redundant. Behaviour was intentionally preserved while improving maintainability.
Additionally, a dedicated unit test suite was introduced for the routing strategy layer.

**New/Updated Files** : _routeStrategy.js_, _routeStartegy.test.js_

-> Tests now validate routing strategy selection and behaviour across walking, driving, bicycling, public transit, and shuttle modes, including fallback logic and explicit strategy overrides.

**Refactoring Types**
* Remove Duplicate Conditional
* Improve Test Coverage
* Strategy Pattern Validation

**Impact**
* Eliminated redundant logic
* Increased confidence when modifying routing logic
* Reduced reliance on UI integration tests


_**Phase 4 — Google OAuth Authentication Test Coverage**_

- Commit: [OAuth tests for googleCalendarAuth](https://github.com/Georges999/soen-390-project-Winter26/pull/221/changes/6b8a39c7f4a033d7353ef03296b28e25f2260d16)

- Related Pull Request: [Refactoring Sprint 4 - Part 2](https://github.com/Georges999/soen-390-project-Winter26/pull/221)

**Description**: The authentication service **googleCalendarAuth.js** previously had low statement coverage because most tests executed in development mock-auth mode. A new test suite was created to exercise the real OAuth logic branches safely.

**New/Updated Files** : _googleCalendarAuth.oauthFlow.test.js_

-> Tests now cover the main OAuth authentication flows including authorization code exchange, direct token handling, cancellation, error responses, Expo proxy authentication, and exception handling.

**Refactoring Types**
* Test Coverage Improvement
* Add Unit Tests
* Improve Testability

**Impact**
* Coverage for googleCalendarAuth.js increased to approximately:
Statements: ~90.59% - Lines: ~90.59%
* No runtime logic was modified

**Overall Result**

This sprint improved both code structure and automated testing reliability. Automated test coverage across the codebase increased from approximately 83% to 90% as a result of the newly added routing strategy and OAuth authentication test suites.

|Refactoring Type|Commit|
|----------------|------|
|Style Extraction|[Commit 1](https://github.com/Georges999/soen-390-project-Winter26/pull/215/changes/32333aaa3d4205d64dfcbd121779fad28a99516f)|
|Component Extraction|[Commit 2](https://github.com/Georges999/soen-390-project-Winter26/pull/215/changes/dd2f64f9bd7105df7a0ce85c0482508388c23ffe)|
|Remove Duplicate Conditional (Code Smell Cleanup)|[Commit 3](https://github.com/Georges999/soen-390-project-Winter26/pull/221/changes/9950911e5ed68aead8086aa9b010e8f9f98bc6a5)|
|Test Coverage Expansion|[Commit 4](https://github.com/Georges999/soen-390-project-Winter26/pull/221/changes/6b8a39c7f4a033d7353ef03296b28e25f2260d16)|


# Sprint 5 Refactoring Report — MapScreen Decomposition into Routing Hooks

**Overview**: MapScreen component refactoring was applied by extracting routing-related logic into a dedicated hook module. The goal was to eliminate the “God Class” pattern of the class that held too many responsibilities by separating UI rendering from routing domain logic, side effects, and action handlers.

**Goals**
* Reduce complexity/responsibility of MapScreen
* Improve separation between UI, domain logic, and side effects
* Increase testability of routing behavior
* Reduce coupling and overall regression risks

**Result**: MapScreen was transformed into a presentation-focused component/screen class, while routing logic was centralized into a modular hook.


_**Phase 1 — Extract Hook Scaffold**_
- Commit: [useMapRoutingController for derived routing value](https://github.com/Georges999/soen-390-project-Winter26/pull/271/changes/2c71cd36b70f5a3c52df521a73920ec21ff7055e)
- Related Pull Request: [Refactoring sprint 5 - route logic, side-effects, and actions moved into hooks](https://github.com/Georges999/soen-390-project-Winter26/pull/271)

**Description**: A new hook useMapRoutingController was introduced to begin separating routing logic from MapScreen.

**Extracted Logic**: _isCrossCampusTrip, directionsMode, shuttleRouting_

**Refactoring Types**
* Hook extraction
* Separated Concerns
* Behaviour preserving code refactor

**Impact**
* Introduced clear boundary between UI and routing logic
* Low risk code change

_**Phase 2 — Extract Routing Strategy & Computation**_
- Commit:￼[move routing strategy calculation into routing controller](https://github.com/Georges999/soen-390-project-Winter26/pull/271/changes/8763b9b0435dd686e29669b5ad1f2ec26b33f51b)
- Related Pull Request: [Refactoring sprint 5 - route logic, side-effects, and actions moved into hooks](https://github.com/Georges999/soen-390-project-Winter26/pull/271)

**Description**: Routing strategy selection and route computation (getRoutingStrategy, getRoute) were moved out of MapScreen.

**Extracted Logic**: strategy selection, route computation & output normalization

**Refactoring Types**
* Function Extraction
* Separate Domain Logic from UI

**Impact**
* Removed routing decision logic out of MapScreen
* Simplified the screen class by reducing the amount of inlined computation
* Centralized routing behaviour -> The rules and logic route selection, processing, and actions are managed in a single routing controller module instead of being distributed across the UI component

**_Phase 3 — Extract Routing Side Effects_**
- Commit: [routing side effects moved out of mapscreen into map routing controller hook](https://github.com/Georges999/soen-390-project-Winter26/pull/271/changes/0f4fdda6b3754675c8afa5eb4df839151dea5a41)
- Related Pull Request: [Refactoring sprint 5 - route logic, side-effects, and actions moved into hooks](https://github.com/Georges999/soen-390-project-Winter26/pull/271)

**Description**: multiple useEffect blocks were removed from MapScreen and centralized in a controller hook.

**Extracted Effects**:
_* Directions panel visibility/reset_
_* Simulation-based transit menu collapse_
_* Travel mode fallback logic_
_* Follow-user/center map camera behaviourr_
_* Auto-fit route (fitToCoordinates)_

**Refactoring Types**
* Logic extraction
* Separation & grouping of side effects

**Impact**
* Reduced # of useEffect blocks in MapScreen
* Clearer structure for handling side effects -> Easier to understand when and how they are triggered

_**Phase 4 — Extract Routing Actions (Handlers)**_
- Commit: [routing action handlers moved into hook](https://github.com/Georges999/soen-390-project-Winter26/pull/271/changes/305f23f90d5ef111bcd13c8b34c44caaf8645500)
- Related Pull Request: [Refactoring sprint 5 - route logic, side-effects, and actions moved into hooks](https://github.com/Georges999/soen-390-project-Winter26/pull/271)

**Description**: Routing-related handlers were moved into useMapRoutingActions, including navigation and simulation controls.

**Extracted Handlers:** _handleGoPress (navigation start, speech, map fit/center), handleSimulatePress (simulation toggle)_

**Refactoring Types**
* Extracted routing action handlers
* Decoupled UI event handling from routing logic -> therefore keeping MapScreen focused on rendering
* Modularization: grouped actions into reusable module with a clear interface for the screen to consume

**Impact**
* Removed routing business logic from UI event handlers
* Centralized actions within a reusable hook module
* Simplified MapScreen & improved maintainability

_**Phase 5 — Parameter Object Refactor After PR Review**_

- Commit: [refactor group routing side-effect hook params](https://github.com/Georges999/soen-390-project-Winter26/pull/271/changes/51af7cb9d97242b69f6a8c390e7fecc3f6745067)
- Related Pull Request: [Refactoring sprint 5 - route logic, side-effects, and actions moved into hooks](https://github.com/Georges999/soen-390-project-Winter26/pull/271)

**Description:**
After a reviewer's feedback, the hook call interface was simplified by replacing a long flat parameter list with grouped/bundled parameter objects. This helped reduce call-site noise and made the API easier to read and extend.

**Refactoring Types**
* Introduce Parameter Object
* Improve API readability
* Maintainability refactor while preserving behaviour

**Impact**
* Lower cognitive load when reading hook calls
* Easier to add new inputs without expanding redundant long argument lists
* Clear separation of related data passed to hooks

**Overall Result**

The MapScreen component effectively refactored from a multi-responsibility “God component” into a modular architecture composed of:
* Routing controller hook (_useMapRoutingController_)
* Side-effect hook (_useMapRoutingSideEffects_)
* Action handler hook (_useMapRoutingActions_)
-> **Resulting in a UI-focused MapScreen**

|Refactoring Type|Commit|
|----------------|------|
|Hook Foundation/skeleton|[Commit 1](https://github.com/Georges999/soen-390-project-Winter26/pull/271/changes/2c71cd36b70f5a3c52df521a73920ec21ff7055e)|
|Routing Strategy + Route Computation extracted|[Commit 2](https://github.com/Georges999/soen-390-project-Winter26/pull/271/changes/8763b9b0435dd686e29669b5ad1f2ec26b33f51b)|
|Routing Side Effects|[Commit 3](https://github.com/Georges999/soen-390-project-Winter26/pull/271/changes/0f4fdda6b3754675c8afa5eb4df839151dea5a41)|
|Routing Action Handlers|[Commit 4](https://github.com/Georges999/soen-390-project-Winter26/pull/271/changes/305f23f90d5ef111bcd13c8b34c44caaf8645500)|
|Testability Improvement: useMapRoutingController unit tests|[Commit 5](https://github.com/Georges999/soen-390-project-Winter26/pull/271/changes/65a8bbce9503680f4550f39d50d4458299c7ca64)|
|Parameter Objects instead of long parameter args|[Commit 5](https://github.com/Georges999/soen-390-project-Winter26/pull/271/changes/51af7cb9d97242b69f6a8c390e7fecc3f6745067)|


#  Sprint 6 Refactoring Report — Domain Extraction & UI Decomposition

**Overview**

This sprint focused on improving maintainability, reducing cognitive complexity, and strengthening domain separation by extracting calendar logic into a centralized module, simplifying authentication flow orchestration, and further decomposing large UI screens into pure presentational components.

**Goals**

* Centralize duplicated domain logic (calendar/event processing)
* Reduce cognitive complexity in authentication flow
* Improve separation between UI and business logic
* Increase testability and code coverage
* Reduce large component size and complexity

**Result**
The refactor significantly improved code structure by:
* establishing a single source of truth for calendar logic
* simplifying complex authentication flows
* reducing screens sizes and extracting reusable UI components
* improving overall readability, maintainability, and testability


_**Phase 1 — Calendar Domain Extraction**_

- Related Pull Request: [Refactoring sprint 6 - Calendar Logic](https://github.com/Georges999/soen-390-project-Winter26/pull/330/changes)

**Description:**
Duplicated calendar logic was removed from presentation layers and moved into a centralized domain module responsible for recurrence, date handling, and event computations.

**Refactoring Types**
* Extracted Module
* Consolidate Duplicate Logic
* Domain Layer Separation

**Impact**
* Improved consistency across calendar views and next-class feature
* Enabled direct unit testing of pure domain functions
* Reduced duplication and future maintenance effort


_**Phase 2 — Google Authentication Flow Refactor**_

- Related Pull Request: [refactor googleCalendarAuth](https://github.com/Georges999/soen-390-project-Winter26/pull/334)

**Description:**
The _authenticateWithGoogle_ function was refactored by extracting heavy logic into helper functions and replacing nested conditionals with early returns -> a refactoring technique where invalid, special, or edge-case conditions are checked at the beginning of a function and return or exit immediately


**Extracted Helpers**: 
_runAuthRequest, getAuthFailureResult_

**Refactoring Types**
* Function extraction
* Replaced nested Conditionals
* Reduce Cognitive Complexity

**Impact**
* Simplified authentication flow orchestration
* success and failure paths easier to follow
* Improved maintainability of auth logic
* Achieved higher test coverage of authentication flows

_**Phase 3 — MapScreen & IndoorMapScreen UI Decomposition**_

- Related Pull Request: [Refactoring of screens into ui components](https://github.com/Georges999/soen-390-project-Winter26/pull/340)

**Description:**
Large inline JSX sections were extracted into pure presentational components, separating rendering logic from state and business logic.

**Metrics**
MapScreen reduced ~14% 
Components created: 11 total (7 MapScreen, 4 IndoorMapScreen)

**Refactoring Types**
* Component extraction
* Separated Presentation UI from Container
* Component Decomposition

**Impact**
* Reduced cognitive load in large screen components
* Improved testability through smaller, focused units
* Increased UI reusability across screens
* Maintained full behaviour (no functional changes)


**Overall Result**

The codebase is now:
* More modular with clearer domain boundaries
* Easier to test due to smaller, isolated units
* Less complex and safer to modify
* Better structured in case for future feature expansions


| Refactoring Type | PR |
|-----------------|--------|
| Calendar Logic Extraction | [Refactoring sprint 6 - Calendar Logic](https://github.com/Georges999/soen-390-project-Winter26/pull/330/changes) |
| Auth Flow Simplification | [refactor googleCalendarAuth](https://github.com/Georges999/soen-390-project-Winter26/pull/334) |
| UI Component Extraction from Screens | [Refactoring of screens into ui components](https://github.com/Georges999/soen-390-project-Winter26/pull/340) |