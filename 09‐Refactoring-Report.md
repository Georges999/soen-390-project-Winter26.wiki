This section tracks refactoring work performed each sprint. Refactoring commits should be clearly identifiable and linked to the modified files/lines in GitHub.

_**Team convention: refactoring commits should use the prefix [Refactoring] in the commit message and include a short description of the refactoring type and intent. + When linking a commit, use the GitHub URL that includes the #diff-...R### suffix so it opens directly on the refactored lines.**_

***

For **Sprint 1**, no refactoring activity was recorded.


***

For **Sprint 2**, no refactoring activity was recorded.

***

# Sprint 3 Refactoring Report - MapScreen Refactoring

**Overview** : The MapScreen component was refactored from a large, multi-responsibility screen into a modular and maintainable architecture composed of utility modules, UI components, custom hooks, and routing strategies.

**Goals**
* Improve readability and separation of concerns
* Reduce complexity and code smells (Large Class doing too many things, Long Methods)
* Enable easier testing and future extensions
* Explicitly apply software design patterns

**Result**: The refactor achieved clearer responsibilities, improved testability, and reduced risk when evolving routing and navigation features.


### **_Phase 1 — Extract Pure Utilities_**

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


### _**Phase 2 — Split UI into Components**_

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


### _**Phase 3 — Extract SideEffects into Hooks**_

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


### _**Phase 4 — Routing Strategy Pattern**_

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