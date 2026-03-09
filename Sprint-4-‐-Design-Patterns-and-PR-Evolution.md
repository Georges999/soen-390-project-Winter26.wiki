## Sprint 4 - Design Patterns and PR Evolution

## Overview
During **Sprint 4**, we moved indoor navigation from a mostly static/mock setup to a **JSON-driven, extensible architecture**. The implementation relies on practical design patterns that were **extended as requirements evolved**.

---

## Design Patterns in Source Code

### 1) Adapter + Normalization Pattern (Indoor Data Layer)

**Implemented in:**  
`frontend/src/data/indoorFloorData.js`

**What we did**
- Added normalization functions to convert raw floor JSON into a **consistent internal format**.
- Acts as an **adapter**, allowing different source floor exports to be consumed uniformly.
- Centralized **floor/building metadata and aliases** to safely handle naming differences.

**How it evolved**
- Initially replaced mock arrays with **JSON loading**.
- Later changes (Loyola handling, room labels, accessibility fields) were **absorbed in normalization** without breaking consumers.

---

### 2) Facade Pattern (Data Access API)

**Implemented in:**  
`frontend/src/data/indoorFloorData.js`

**What we did**
- Exposed **stable access methods** used by screens and pathfinding:
  - floor graph data
  - rooms
  - nodes
- Consumers do **not need to know the raw JSON structure**.

**How it evolved**
- As requirements introduced **metadata and accessibility behavior**, the facade interface remained **stable**, minimizing UI refactoring.

---

### 3) Builder Pattern (Graph Construction)

**Implemented in:**  
`frontend/src/utils/pathfinding/graphBuilder.js`

**What we did**
- Built **adjacency graphs** from normalized floor data.
- Separated **node merging and edge construction** from routing algorithms.

**How it evolved**
- Initially handled **connectivity and weights**.
- Later extended to support **accessibility edge handling** (e.g., stair/escalator logic) without redesigning the routing pipeline.

---

### 4) Strategy Pattern (Routing Behavior)

**Implemented in:**
- `frontend/src/utils/pathfinding/pathfinding.js`
- `frontend/src/routing/routeStrategy.js`

**What we did**
- Routing algorithms were kept **strategy-based** (A* / Dijkstra behavior).
- Added **accessible-only routing** as a mode option instead of creating a separate routing engine.

**How it evolved**
- Base routing supported **standard indoor walking navigation**.
- Accessibility requirements were integrated using **strategy options and edge filtering**.

---

### 5) Stateful UI Orchestration Pattern (Screen Layer)

**Implemented in:**  
`frontend/src/screens/IndoorDirectionsScreen.js`

**What we did**
- Screen state coordinates:
  - user start/destination selection
  - map tapping
  - routing mode toggles
- The screen **orchestrates the data facade and routing strategy**, rather than performing data transformations itself.

**How it evolved**
- Added **accessibility mode** alongside standard walking UI.
- Maintained existing behavior while introducing the **new routing option**.

---

## Sprint 4 PR Evolution

### JSON-Driven Indoor Data and Follow-Up Fixes
- Replaced mock-based indoor data paths with **normalized JSON sources**.
- Strengthened **adapter and facade boundaries** in the indoor data layer.
- Improved consistency across **Hall, JMSB, and Loyola** floor data.

### PR #259 — Tag Edge Accessibility and Add Accessible Routing Mode
- Added **accessibility attributes to graph edges**.
- Extended **graph builder and pathfinding strategy** in a backward-compatible way.
- Added **targeted tests** for graph and routing behavior.
- Updated **Indoor Directions UI** to expose accessibility mode.

---

## Validation

- Added and executed **targeted tests** for:
  - graph building
  - pathfinding behavior
- Verified **indoor directions flow** after introducing accessibility routing.
- Ensured **standard walking routing remains unchanged** when accessibility mode is disabled.

---

## Summary

Sprint 4 remained maintainable because new requirements were implemented by **extending existing patterns**:

- normalization layer
- graph builder
- routing strategy

Instead of patching unrelated UI logic.

This approach **reduced regressions**, **kept architecture clean**, and allowed **incremental feature growth**.