Sprint 4 – Design Patterns in Source Code and How They Evolved
During Sprint 4, we moved indoor navigation from a mostly static/mock setup to a JSON-driven, extensible architecture. The implementation relies on a few practical design patterns that were extended as requirements changed.

1) Adapter + Normalization Pattern (Indoor Data Layer)
Implemented in:

frontend/src/data/indoorFloorData.js
What we did:

We created a normalization layer (normalizeNode, normalizeRoom, normalizeEdge) to convert raw floor JSON into one consistent internal format.
This acts like an Adapter: different source files/floor exports are transformed into the same structure before the rest of the app uses them.
We also centralized floor/building metadata and aliases to map external naming differences to internal IDs.
How it evolved:

Initial goal: load floor data from JSON instead of mock arrays.
Later requirement changes (Loyola floors, room label handling, accessibility attributes) were absorbed in normalization without breaking UI/pathfinding consumers.
This reduced coupling and made later PRs easier.
2) Facade Pattern (Data Access API)
Implemented in:

frontend/src/data/indoorFloorData.js
What we did:

Exposed small, stable access functions (getFloorGraphData, getRoomsForFloor, getAllNodesForFloor).
Screens and routing code do not need to know raw JSON structure or file-level details.
How it evolved:

As new fields and behaviors were added (dimensions, metadata, accessibility), callers stayed mostly unchanged because the facade contract stayed stable.
This helped us add features with minimal UI breakage.
3) Builder Pattern (Graph Construction)
Implemented in:

frontend/src/utils/pathfinding/graphBuilder.js
What we did:

buildGraph/buildMultiFloorGraph construct adjacency graphs from normalized floor data.
Node merging and edge construction are isolated from routing algorithms.
How it evolved:

Originally just graph connectivity and weights.
Extended to carry accessibility on edges and infer non-accessible transitions for stairs/escalator paths.
This allowed new routing behavior without rewriting pathfinding structure.
4) Strategy Pattern (Routing Behavior)
Implemented in:

frontend/src/utils/pathfinding/pathfinding.js
frontend/src/routing/routeStrategy.js (mode-level routing design)
What we did:

Routing algorithm selection is strategy-based (A* vs Dijkstra).
We added accessibleOnly mode as a strategy variation (filtering inaccessible edges at runtime rather than duplicating graph models).
How it evolved:

Base pathfinding worked for normal indoor walking.
New requirement (Task 4.3.1/4.3.2) introduced accessibility routing.
We extended the strategy inputs/options instead of creating a second routing engine.
5) Stateful UI Orchestration Pattern (Screen Layer)
Implemented in:

frontend/src/screens/IndoorDirectionsScreen.js
What we did:

UI state coordinates user intent (start/destination selection, map tapping mode, walking/accessibility toggle).
Screen acts as orchestrator between data facade and routing strategy, not as data transformer.
How it evolved:

Added accessibility toggle near walking mode.
Kept screen behavior backward-compatible while routing logic changed under the hood.
PR Evolution in Sprint 4
PR for JSON-driven indoor data (and follow-up fixes)
Replaced mock-heavy data flow with normalized JSON source of truth.
Introduced/strengthened adapter + facade layers in indoorFloorData.
Improved consistency across Hall/JMSB/Loyola mappings.
PR #259 – Tag edge accessibility and add accessible routing mode
Added accessibility tagging support and routing filter behavior.
Extended graph builder + pathfinding strategy instead of creating separate duplicated logic.
Added targeted tests for graph building and accessible-only routing.
Updated IndoorDirections UI to expose accessibility mode.
Why this design held up
New requirements were handled by extending existing pattern boundaries (normalization, graph builder, routing options), not by patching random screen logic.
This lowered regression risk and kept feature work incremental.
Test coverage grew alongside pattern extensions, especially in pathfinding and graph construction.