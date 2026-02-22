This section documents the high-level system design of the Campus Guide application.

# Overview of the Architecture 
**Selected Style:** Layered Client-Server Architecture

**Justification:**
We selected a Layered Client-Server architecture to strictly separate the mobile user interface (Presentation Layer) from the data processing logic (Business Logic Layer).
* **Separation of Concerns:** The Frontend (React Native) focuses solely on presentation and map rendering, while the Backend (Express.js) handles complex tasks like pathfinding algorithms and data aggregation.
* **Scalability:** Using Supabase (Postgres) allows the database to scale independently of the application server.
* **Maintainability:** The frontend team can work on Expo UI while the backend team works on API logic simultaneously.


# Domain Model
<img width="1161" height="841" alt="domain drawio" src="https://github.com/user-attachments/assets/0becb443-c2dd-4b69-8a6f-11c9c15ab570" />


# Class Diagram
<img width="2631" height="1467" alt="classdiagram drawio" src="https://github.com/user-attachments/assets/18a935fa-e1d4-4531-8b03-8e9fc26f79b4" />

# Component Diagram
<img width="1435" height="1043" alt="component drawio" src="https://github.com/user-attachments/assets/4067cc1a-c53d-4671-bc0e-f33752939004" />


# Design Patterns

| Pattern (Type) | Where we’d use it | Why it helps |
|---|---|---|
| **Adapter (Structural)** | Wrap external services (Google Maps/Directions, Places/POIs, Calendar, Open Data, GPS/location). | Keeps core app code independent from APIs, so changes/swaps are isolated; also easier to mock/test. |
| **Strategy (Behavioral)** | Routing logic choices (Outdoor vs Indoor vs Shuttle; Walk/Transit; Accessible vs Standard indoor). | Avoids if/else logic; add new routing modes by adding a new strategy, not rewriting existing code. |
| **Observer (Behavioral)** | Auto-updates from events (location/time → current building + next-class; start/destination → refresh directions). | Makes the UI reactive and keeps features loosely coupled so updates happen automatically without tight dependencies. |



# External Libraries

| Tool / API | What we’re using & Why (Pros / Cons) | Alternatives (Pros / Cons)
-- | -- | --
| Tool / API | What we're using & Why (Pros / Cons) | Alternatives (Pros / Cons) | Why we chose it |
-- | -- | -- | --
| Tool / API | What we're using & Why (Pros / Cons) | Alternatives (Pros / Cons) | Why we chose it |
|--|--|--|--|
| Mobile runtime: Expo | Pros: Fast setup, excellent developer tooling, unified APIs for location, speech, assets, and permissions. Cons: Advanced native features may require Dev Client or Bare workflow. | **React Native CLI (Bare)** Pros: Full native control, easier custom native modules. Cons: Slower setup, higher maintenance cost. **Flutter** Pros: Strong performance, consistent UI. Cons: New language/ecosystem, higher learning curve. | The team needed to move fast with shared APIs for location, speech, and permissions all built-in, without managing native build configurations. |
| Maps & Routing: Google Maps Platform | Pros: Reliable directions, strong POI coverage, multi-modal routing (walk, drive, transit). Cons: Usage-based pricing at scale. | **Mapbox** Pros: Advanced map styling, good performance. Cons: Routing and POIs may require additional services. **OpenStreetMap + routing engine** Pros: Open data, cost control. Cons: More setup and maintenance. | Best-in-class multi-modal routing and strong Montreal-area POI data, essential for campus navigation across walking, driving, and transit modes. |
| Maps rendering: react-native-maps | Pros: Mature map component for React Native; supports polygons, markers, polylines, and user location. Cons: Performance depends on platform and map provider. | **Mapbox GL** Pros: Highly customizable visuals. Cons: More complex setup and API surface. | Most mature and well-supported map rendering library in React Native, with native support for the building polygons and route polylines central to the app. |
| Location: expo-location | Pros: Simple, cross-platform access to GPS coordinates and permissions; integrates cleanly with Expo. Cons: Limited low-level control compared to native APIs. | **Native location APIs** Pros: Maximum control and optimization. Cons: Platform-specific code and higher complexity. | Seamless Expo integration with straightforward real-time GPS access needed for current building detection and navigation. |
| Speech: expo-speech | Pros: Text-to-speech support for navigation instructions; improves accessibility and hands-free usage. Cons: Voice quality and language support depend on device. | **Native TTS APIs** Pros: More customization options. Cons: Platform-specific implementations. | Enables hands-free turn-by-turn navigation with zero additional setup, directly improving accessibility for users on the move. |
| Polyline decoding: @mapbox/polyline | Pros: Lightweight, reliable decoding of encoded polyline strings from the Google Directions API into drawable coordinates. Cons: Limited to polyline decoding only. | **Custom polyline decoding** Pros: Full control over implementation. Cons: Reinventing a well-tested solution. | Google Directions API returns encoded polylines that must be decoded to render routes — this library handles it reliably with minimal overhead. |
| Assets: expo-asset | Pros: Efficient management and preloading of local assets (icons, logos). Cons: Tied to Expo ecosystem. | **Manual asset handling** Pros: No dependency. Cons: More boilerplate and error-prone. | Consistent, error-free loading of local assets across platforms within the Expo ecosystem. |
| Icons: @expo/vector-icons | Pros: Standardized icon library with easy integration in React Native UI components. Cons: Limited to available icon packs. | **Custom SVG icons** Pros: Full design control. Cons: More setup and maintenance. | Fast, consistent icon usage across the UI without the overhead of managing custom SVG assets. |
| Testing: Jest | Pros: Industry-standard testing framework for unit and integration testing of JavaScript logic and hooks. Cons: UI and map interactions require additional tooling for full end-to-end coverage. | **Mocha / Vitest** Pros: Flexible test runners. Cons: Less common in React Native projects. | De facto standard for React Native testing, already familiar to the team and well-supported by the ecosystem. |
| Formatting: Prettier | Pros: Automatic code formatting; enforces consistent style across the team. Cons: Formatting only (no linting rules). | **ESLint formatting rules** Pros: Linting + formatting in one tool. Cons: More configuration overhead. | Enforces a single consistent code style across all team members automatically, reducing review friction. |



# API Specification (Draft)

**Endpoints**

**1. Buildings Resource**
* **GET** `/api/buildings`
    * *Description:* Retrieves a list of all buildings with their coordinates for the map.
    * *Query Params:* `campus` (SGW | Loyola)
    * *Response:* `200 OK` - Array of Building Objects.

**2. Shuttle Resource**
* **GET** `/api/shuttle/next`
    * *Description:* Calculates the next shuttle departure based on server time.
    * *Query Params:* `from` (SGW | Loyola)
    * *Response:* JSON with `next_departure` and `eta_minutes`.

**3. Directions Resource**
* **POST** `/api/directions/indoor`
    * *Description:* Calculates the shortest indoor path between rooms.
    * *Body:* `{ "start_room": "H-937", "end_room": "H-820" }`
    * *Response:* Array of path nodes (x, y coordinates).
