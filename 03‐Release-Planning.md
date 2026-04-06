# Sprint 1 Summary
- Sprint Duration: Jan 12- 25
- Goal: establish project foundation, documentation structure, backlog and system design for future feature implementation 

**Repository and Workflow Setup**
- Created and configured GitHub repository 
- Setup Github workflows using .yml scripts

**Wiki organization**
- Structured the Wiki according to the SOEN 390 documentation template 

**Product Backlog**
- Completed a product backlog in Github Projects including: user stories, acceptance criteria for each user story.

**Personas**
- Multiple personas representing potential users of the campus navigation app were created 
- Accessibility considerations were included 

**UI Mockups**
- mockups created for the first 2 features implemented in sprint 2 including: campus map exploration, Building Selection, Directions generation, campus toggle

**Architecture and System Design**
- documented the initial design of the application including: domain model, component diagram
- Researched and evaluated external technologies 

### Sprint1 - Burndown Chart 
<img width="600" height="371" alt="Sprint1 - Burndown Chart" src="https://github.com/user-attachments/assets/3f69c5a1-c146-4fca-be8b-75d5b5dbef3a" />

**Summary**

Sprint 1 focused on foundational and infrastructure work required to prepare the project for development. This included repository and CI setup, architectural design, backlog planning, initial UI mockups, persona definition, accessibility considerations, and framework research. These tasks established the technical and organizational foundation for future feature implementation and accounted for 40 story points in total.

## Sprint 2 Planning 
- We discussed achievable user stories from the backlog
-Focus Areas for Sprint 2: campus exploration, outdoor routing, transportation mode, shuttle integration, current location


Note: No functional stories were completed this sprint


Project velocity after 1 sprint: 0

# Sprint 2 Summary
-Sprint duration: Jan 26-feb 8
-Goal: Implement interactive campus exploration and outdoor navigation features

**Features Implemented**
- Explore Campus Map
- Outdoor Directions 

**Pull Requests and Code Reviews**
- A single PR was done for all of sprint 2 branch instead of creating a PR for each feature implemented (this will be improved next sprint)
- Team members assigned for code reviews
- Active discussions for improvements before merging

**Architecture**
- Updated class diagram, component diagram, design patterns and domain model

**UI Mockups** 
- fixed sprint 1 mockups based on PO feedback 
- Created mockups for sprint 3 such as : next class detection, google calendar integration, profile page, automatic route to next class

**Automated testing** 

Used Jest to create a Testing Pyramid where we used bottom unit tests to test pure functions, data validation, and isolated components, then Middle integration tests for hooks and testing component interactions, used react native testing library for that, which made us achieve around 43% test coverage, with 100% success rate, the coverage is low since the UI component, MapScreen.js, is large and complex, and will need E2E testing, which will bring us to a coverage rate close to 100%.

### Sprint2 - Burndown Chart
 

<img width="600" height="371" alt="Sprint2 - Burndown Chart" src="https://github.com/user-attachments/assets/212bc84f-0a6a-4f8c-bc1d-4f0eb3e8624e" />

**Summary Table - Sprint2**
| Story ID | Description | SP | Status |
| -------- | ----------- | -- | ------ |
| [US 1.1](https://github.com/Georges999/soen-390-project-Winter26/issues/8?issue=Georges999%7Csoen-390-project-Winter26%7C46)   | View campus maps | 5 | Done |
| [US 1.2](https://github.com/Georges999/soen-390-project-Winter26/issues/8?issue=Georges999%7Csoen-390-project-Winter26%7C47)   | Distinguish campus buildings | 5 | Done |
| [US 1.3](https://github.com/Georges999/soen-390-project-Winter26/issues/8?issue=Georges999%7Csoen-390-project-Winter26%7C48)   | See my current location | 8 | Done |
| [US 1.4](https://github.com/Georges999/soen-390-project-Winter26/issues/8?issue=Georges999%7Csoen-390-project-Winter26%7C49)   | View building information | 5 | Done |
| [US 2.1](https://github.com/Georges999/soen-390-project-Winter26/issues/6?issue=Georges999%7Csoen-390-project-Winter26%7C50)   | Select start & end destination | 8 | Done |
| [US 2.2](https://github.com/Georges999/soen-390-project-Winter26/issues/6?issue=Georges999%7Csoen-390-project-Winter26%7C51)   | View route on map | 8 | Done |
| [US 2.3](https://github.com/Georges999/soen-390-project-Winter26/issues/6?issue=Georges999%7Csoen-390-project-Winter26%7C52)   | Choose transportation method | 5 | Done |
| [US 2.4](https://github.com/Georges999/soen-390-project-Winter26/issues/6?issue=Georges999%7Csoen-390-project-Winter26%7C53)   | Navigate between campuses | 5 | Done |
| [US 2.5](https://github.com/Georges999/soen-390-project-Winter26/issues/6?issue=Georges999%7Csoen-390-project-Winter26%7C54)   | Support Concordia shuttle service | 8 | Done |

**Sprint 2- Infra summary**

In addition to implementing core navigation and campus exploration features, Sprint 2 included infrastructure and quality assurance work such as unit testing, automated system/E2E testing setup, SonarQube analysis, documentation updates, and wiki restructuring. These tasks supported code quality, maintainability, and delivery preparation. A total of 32 story points were allocated to infrastructure and QA activities during this sprint.

## Sprint 3 Planning

**Sprint Duration**
Feb 9 – Feb 22

**Sprint Goal**

Deliver the **Next Class** feature (Google Calendar integration + next class detection + automatic routing), and finish quality work pushed from Sprint 2 (acceptance testing + remaining test work).

**Focus Areas**
- Google Calendar OAuth + calendar listing/selection
- Detect next upcoming class (time-based)
- Parse classroom location and map to building coordinates
- Auto-generate route to next class
- Handle invalid/missing location formats
- Finish carry-over testing work (ATs / unit / E2E)

**Planned User Stories / Tasks**
- US 3.1 – Google OAuth2 Authentication (Calendar Access)
- US 3.2 – Select Calendar & Detect Next Class
- US 3.3 – Extract Classroom & Generate Directions
- Carry-over: US 2.6 Unit Testing, US 2.7 Automated System/E2E Testing
- Carry-over: AT 1.1.1 → AT 2.5.1 (acceptance tests)

## Sprint 3 Summary

- **Sprint duration:** Feb 9 – Feb 22  
- **Goal:** Implement the **Next Class** feature (Google Calendar integration + next class detection + automatic routing) and complete carry-over quality work (Acceptance Testing + remaining testing tasks).

**Features Implemented**
- **Google Calendar integration (OAuth2)**
  - Implemented Google OAuth2 authentication
  - Token storage/refresh handling + authentication failure handling
- **Next Class workflow**
  - Fetch and list user calendars
  - Calendar selection UI
  - Detect next upcoming class (time-based)
- **Automatic routing to next class**
  - Parse classroom location from calendar event
  - Map classroom/building to coordinates
  - Trigger outdoor route generation automatically
  - Handle missing/invalid location formats gracefully
- **Acceptance Testing (carry-over from Sprint 2)**
  - Completed acceptance tests for: campus map view, distinguish campus buildings, see current location, view building information, start/end destination inputs, view route on map, transportation methods, navigation between campuses, Concordia shuttle services

**Pull Requests and Code Reviews**
- Team members were assigned for code reviews and provided actionable feedback.
- CI checks and SonarCloud quality gate were used to validate merges.
- Some changes were grouped into larger PRs; next sprint we will continue improving by splitting PRs by feature when possible.

**Architecture**
- Refactoring improved separation of concerns (reduced complexity in large screens by extracting logic where applicable).
- Transport mode routing logic follows a clearer structure (strategy/factory approach), making it easier to extend.

**UI Mockups**
- Sprint 3 implementation aligned with Sprint 3 mockups (next class detection, Google Calendar integration, and automatic routing flow).
- Any UI improvements discovered during implementation were noted for Sprint 4 refinement.

**Automated Testing**
- Continued automated testing using **Jest** and **React Native Testing Library**.
- Added/extended tests around next class detection and classroom location parsing.
- Remaining work: expand E2E coverage for complex UI flows where unit/integration tests are limited.

**SonarQube Analysis**
- SonarCloud **Quality Gate passed** during Sprint 3.
- No blocking security hotspots were reported in the PR checks.
- Any reported issues were reviewed and addressed where reasonable within sprint scope.

### Sprint 3 - Burndown Chart

<img width="600" height="371" alt="sprint3_burndown_template" src="https://github.com/user-attachments/assets/d0b38fee-8adc-4bf8-9bdb-b68c8b41573c" />


**Summary Table - Sprint3**

| Story ID | Description | SP | Status |
|---|---|---:|---|
| [US 3.1](https://github.com/Georges999/soen-390-project-Winter26/issues/36) | Google OAuth2 Authentication (Calendar Access) | 8 | Done |
| [US 3.2](https://github.com/Georges999/soen-390-project-Winter26/issues/37) | Select Calendar & Detect Next Class | 5 | Done |
| [US 3.3](https://github.com/Georges999/soen-390-project-Winter26/issues/38) | Extract Classroom & Generate Directions | 8 | Done |


**Sprint 3- Infra summary**

In addition to implementing calendar integration and automated classroom detection features, Sprint 3 included technical improvements such as code refactoring and acceptance test coverage. These tasks improved system stability, maintainability, and verification of previously implemented features. A total of 14 story points were allocated to infrastructure and technical improvements during this sprint.


**Risks / Notes**
- Calendar event location formats vary a lot → need robust parsing + fallback flow.
- Indoor routing integration may be too large → treat TASK 3.3.4 as stretch / optional.

## Sprint 4 Planning

**Sprint Duration**
Feb 23 – Mar 7

**Sprint Goal**

Deliver **Indoor Navigation MVP** (floor maps + room locating + same-floor routing) and **Nearest POIs** feature near campus, plus finalize remaining testing/quality work.

**Focus Areas**
- Indoor maps: building + floor selection
- Room search + highlight
- Indoor shortest-path MVP (same floor)
- Accessibility/POIs indoors (stretch)
- Nearest outdoor POIs (category + range) + directions to POI
- Improve coverage + stabilize CI

**Planned User Stories / Tasks**
- Indoor: room locator, shortest path, multi-floor (stretch), accessibility (stretch)
- POIs: nearest category/range + directions to selected POI

**Summary Table - Sprint4**

| Story ID | Description | SP | Status |
|---|---|---:|---|
| [US 4.1](https://github.com/users/Georges999/projects/2/views/3?pane=issue&itemId=3929731186&issue=Georges999%7Csoen-390-project-Winter26%7C95) | Indoor Maps & Room Locator (building + floor) | 8 | Planned |
| [US 4.2](https://github.com/users/Georges999/projects/2/views/3?pane=issue&itemId=3929732263&issue=Georges999%7Csoen-390-project-Winter26%7C96) | Indoor Shortest Path Directions (same floor MVP) | 8 | Planned |
| [US 4.3](https://github.com/users/Georges999/projects/2/views/3?pane=issue&itemId=3929733666&issue=Georges999%7Csoen-390-project-Winter26%7C97) | Accessible Indoor Routing + Indoor POIs | 5 | Planned (stretch) |
| [US 4.4](https://github.com/users/Georges999/projects/2/views/3?pane=issue&itemId=3858485342&issue=Georges999%7Csoen-390-project-Winter26%7C21) | Multi-floor Indoor Routing | 8 | Planned (stretch) |
| [US 4.5](https://github.com/users/Georges999/projects/2/views/3?pane=issue&itemId=3858487033&issue=Georges999%7Csoen-390-project-Winter26%7C22) | Multi-floor Indoor Routing | 8 | Planned (stretch) |
| [US 4.6](https://github.com/users/Georges999/projects/2/views/3?pane=issue&itemId=3858485342&issue=Georges999%7Csoen-390-project-Winter26%7C23) | Multi-floor Indoor Routing | 8 | Planned (stretch) |
| [US 4.7](https://github.com/users/Georges999/projects/2/views/3?pane=issue&itemId=3858485342&issue=Georges999%7Csoen-390-project-Winter26%7C24) | Multi-floor Indoor Routing | 8 | Planned (stretch) |
| [US 4.8](https://github.com/users/Georges999/projects/2/views/3?pane=issue&itemId=3858485342&issue=Georges999%7Csoen-390-project-Winter26%7C25) | Multi-floor Indoor Routing | 8 | Planned (stretch) |
| [US 4.9](https://github.com/users/Georges999/projects/2/views/3?pane=issue&itemId=3858485342&issue=Georges999%7Csoen-390-project-Winter26%7C26) | Multi-floor Indoor Routing | 8 | Planned (stretch) |

# Sprint 4 Summary
- **Sprint Duration:** Feb 23 – Mar 7
- **Goal:** Deliver **Indoor Navigation MVP** (floor maps + room locating + same-floor routing) and finalize core shortest-path algorithms for indoor use.

**Features Implemented**
- **Indoor Map & Room Locator**
  - Interactive building and floor selection for SGW and Loyola campuses.
  - Search functionality for room numbers and labels across multiple buildings.
  - Real-time room highlighting on floor plan images.
  - Points of Interest (POI) legend for washrooms, elevators, and stairs.
- **Indoor Pathfinding (MVP)**
  - Implemented **Dijkstra** and **A*** algorithms for indoor shortest-path calculations.
  - Developed a multi-floor graph builder to handle building layout data.
  - Support for same-floor routing with coordinate-based path generation.

**Architecture**
- Logic for indoor navigation was separated into dedicated pathfinding and graph-building modules to ensure maintainability.
- Used a strategy-ready approach in `findShortestPath` to allow switching between Dijkstra and A* algorithms.

**Automated Testing**
- Unit tests were developed for the core pathfinding logic, including heap-based priority queue operations.
- Integration tests cover room selection and floor switching logic within the `IndoorMapScreen`.

**SonarQube Analysis**
- SonarCloud analysis was integrated into the CI pipeline to track technical debt and security hotspots for newly added indoor navigation logic.

### Sprint 4 - Burndown Chart
Based on the project's tracking data, the sprint started with 150 story points. Activity accelerated significantly in the final days, with remaining points dropping to 116 by March 6.



**Summary Table - Sprint 4**

| Story ID | Description | SP | Status |
| :--- | :--- | :--- | :--- |
| [US 4.1](https://github.com/Georges999/soen-390-project-Winter26/issues/95) | Indoor Maps & Room Locator (building + floor) | 8 | Done |
| [US 4.2](https://github.com/Georges999/soen-390-project-Winter26/issues/96) | Indoor Shortest Path Routing (same floor MVP) | 8 | Done |
| [US 4.3](https://github.com/Georges999/soen-390-project-Winter26/issues/97) | Accessibility & Indoor POIs | 5 | Done |
| [US 4.4](https://github.com/Georges999/soen-390-project-Winter26/issues/21) | Define indoor map data format (floor plans) | 8 | Done |
| [US 4.5](https://github.com/Georges999/soen-390-project-Winter26/issues/22) | Build indoor map viewer | 8 | Done |
| [US 4.6](https://github.com/Georges999/soen-390-project-Winter26/issues/23) | Implement building and floor selector UI + state | 8 | Done |
| [US 4.7](https://github.com/Georges999/soen-390-project-Winter26/issues/24) | Implement room search and suggestion list | 8 | Done |
| [US 4.8](https://github.com/Georges999/soen-390-project-Winter26/issues/25) | Highlight selected room on indoor map | 8 | Done |
| [US 4.9](https://github.com/Georges999/soen-390-project-Winter26/issues/26) | Create initial indoor room dataset | 8 | Done |

**Sprint 4 - Infra Summary**

Infrastructure work this sprint focused on building the graph data structures necessary for indoor routing and expanding the CI pipeline to include E2E UI tests for the new indoor screens. A total of 34 story points were completed during this sprint, with several complex multi-floor and accessibility tasks moving into Sprint 5 as planned.

**Sprint 4 - Burndown Chart**

<img width="1000" height="600" alt="burndown_sprint4" src="https://github.com/user-attachments/assets/023697a0-9c79-4225-946e-ef4ba56c541b" />


## Sprint 5 

**Sprint Duration** Mar 9 – Mar 22

**Sprint Goal**

Deliver the **Indoor Routing Engine** and **Nearest POIs**, covering building-to-building navigation, multi-floor navigation, accessibility routing, outdoor POI discovery, and directions to a selected POI.

**Focus Areas**
- Building-to-building routing in same campus
- Multi-floor routing via stairs/elevators
- Accessibility-friendly routing mode
- Nearby outdoor POI discovery (category + range filter)
- Directions to a selected POI

**Planned User Stories / Tasks**
- Indoor Routing: compute shortest path, multi-floor routing, accessibility mode
- Outdoor POIs: discover nearby POIs by category/range + get directions to POI

**Summary Table - Sprint 5**

| Story ID | Description | SP | Status |
|---|---|---:|---|
| [US 5.1](https://github.com/Georges999/soen-390-project-Winter26/issues/29) | Multi-Floor Indoor Routing | 8 | Done |
| [US 5.2](https://github.com/Georges999/soen-390-project-Winter26/issues/250) | Indoor directions from SGW to Loyola and vice versa. | 8 | Done |
| [US 6.1](https://github.com/Georges999/soen-390-project-Winter26/issues/240) | Discover Nearby Outdoor POIs | 8 | Done |
| [US 6.2](https://github.com/Georges999/soen-390-project-Winter26/issues/241) | Get Directions to a POI | 5 | Done |

**Sprint 5 - Infra Summary**

Infrastructure work this sprint focused on addressing critical bugs and improving overall system stability across the application. Key fixes included resolving authentication issues in the calendar integration, correcting inconsistencies in room node highlighting across buildings and floors, and implementing proper error handling for invalid building searches. Additional UI improvements addressed layout overflow issues that caused amenities to be partially hidden. The sprint also included code refactoring efforts to separate UI logic from business logic, improving maintainability and testability of the codebase. A total of 9 story points were completed during this sprint for infrastructure tasks.



**Sprint 5 - Burndown Chart**
Total story points completed: 86

![](https://raw.githubusercontent.com/Georges999/soen-390-project-Winter26/89b7c4ac9b24f4954a53c112b11f9ad5d3c6ab7b/data/burndown_sprint5.png)


## Sprint 6 Planning 

**Sprint Duration** Mar 23 – Apr 5

**Sprint Goal**

The goal of the next sprint is to address usability issues and refine the overall application now that all core features have been completed. The focus will be on improving user experience, ensuring consistency across components, and resolving any remaining friction points, with particular attention given to enhancing the indoor navigation feature.

**Focus Areas**

-Improve UI accessibility (e.g., POI button placement)

-Simplify indoor navigation instructions

-Fix multi-floor navigation logic

-Improve floor transition guidance

-Align indoor and outdoor navigation flows

-Standardize icons and visual elements

-Streamline search and navigation flow

-Fix room tap interaction issues

-Reduce cognitive load in the UI

-Improve overall system consistency

**Planned User Stories / Tasks**
All planned user stories have been completed in previous sprints. This sprint is focused entirely on infrastructure work, including bug fixes, usability improvements, and code refactoring.


**Sprint 6 - Infra Summary**
Sprint 6 focused on stabilizing and refining the application following the completion of core features in earlier sprints. The team prioritized improving usability, fixing critical bugs, and ensuring consistency across indoor navigation workflows.

Key accomplishments include:
	•	Successful implementation and validation of multi-floor indoor routing (AT5.1)
	•	Implementation of cross-building indoor navigation within the same campus (AT5.2)
	•	Resolution of multiple UI and interaction bugs, including room selection, dropdown behavior, and POI panel overlaps
	•	Improvements to indoor navigation flow and instructions, reducing redundancy and enhancing clarity
	•	Enhancements to integration between indoor and outdoor navigation systems
	•	Ongoing efforts to improve code quality and maintainability, including addressing SonarQube issues and refactoring components

Additionally, infrastructure and testing reliability were strengthened through:
	•	Debugging and stabilizing Maestro end-to-end tests
	•	Fixing CI/CD pipeline issues related to Android Gradle builds and dependency resolution
	•	Improving overall test coverage and consistency across navigation features



**Sprint 6 - Burndown Chart**

<img width="1000" height="600" alt="burndown_sprint6-2" src="https://github.com/user-attachments/assets/96caf60d-22b3-4087-b87c-4263bcddd1e2" />

Total story points completed: 67
