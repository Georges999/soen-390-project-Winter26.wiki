
| Pattern (Type) | Where we’d use it | Why it helps |
|---|---|---|
| **Adapter (Structural)** | Wrap external services (Google Maps/Directions, Places/POIs, Calendar, Open Data, GPS/location). | Keeps core app code independent from APIs, so changes/swaps are isolated; also easier to mock/test. |
| **Strategy (Behavioral)** | Routing logic choices (Outdoor vs Indoor vs Shuttle; Walk/Transit; Accessible vs Standard indoor). | Avoids if/else logic; add new routing modes by adding a new strategy, not rewriting existing code. |
| **Observer (Behavioral)** | Auto-updates from events (location/time → current building + next-class; start/destination → refresh directions). | Makes the UI reactive and keeps features loosely coupled so updates happen automatically without tight dependencies. |
