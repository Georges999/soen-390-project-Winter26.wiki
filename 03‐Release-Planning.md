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

### Summary Table - Sprint1
| Story ID | Description | SP | Status |
| -------- | ----------- | -- | ------ |
| [IF 1](https://github.com/Georges999/soen-390-project-Winter26/issues/189)   | Repository & CI setup | 10 | Done |
| [IF 2](https://github.com/Georges999/soen-390-project-Winter26/issues/190)   | Architecture diagrams | 8 | Done |
| [IF 3](https://github.com/Georges999/soen-390-project-Winter26/issues/191)   | Backlog & planning setup | 7 | Done |
| [IF 4](https://github.com/Georges999/soen-390-project-Winter26/issues/192)   | Initial UI mockups | 5 | Done |
| [IF 5](https://github.com/Georges999/soen-390-project-Winter26/issues/194)   | Sprint documentation | 2 | Done |
| [IF 6](https://github.com/Georges999/soen-390-project-Winter26/issues/193)   | Define Personas & Accessibility | 5 | Done |
| [IF 7](https://github.com/Georges999/soen-390-project-Winter26/issues/195)   | External Libraries & Framework Research | 3 | Done |

## Sprint 2 Planning 
- We discussed achievable user stories from the backlog
-Focus Areas for Sprint 2: campus exploration, outdoor routing, transportation mode, shuttle integration, current location


Note: No functional stories were completed this sprint

--add user stories table with status --

Project velocity after 1 sprint: 0

# Sprint 2 Summary
-Sprint duration: Jan 26-feb 8
-Goal: Implement interactive campus exploration and outdoor navigation features

**Features Implemented**
- Explore Campus Map
- Outdoor Directions 

**Unit Testing**
-----FIll in --------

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

**SonarQube Analysis**
----Fill in-----

### Sprint2 - Burndown Chart
 

<img width="600" height="371" alt="Sprint2 - Burndown Chart" src="https://github.com/user-attachments/assets/212bc84f-0a6a-4f8c-bc1d-4f0eb3e8624e" />

### Summary Table - Sprint2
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
| US 2.6   | Unit Testing | 8 | 75% Done, 15% Pushed to Sprint3 |
| US 2.7   | Automated System/ E2E Testing | 5 | 40% Done, 60% Pushed to Sprint3 | 
| US 2.8   | SonarQube Analysis | 3 | Done |
| US 2.9   | Code Review & PR | 3 | Done |
| [IF 2.1.1](https://github.com/Georges999/soen-390-project-Winter26/issues/74) | Prepare Sprint retrospective documentation | 2 | In Progress |
| [IF 2.1.2](https://github.com/Georges999/soen-390-project-Winter26/issues/75) | Class diagrams and design patterns documentation | 3 | Done |
| [IF 2.1.3](https://github.com/Georges999/soen-390-project-Winter26/issues/76) | Presentation preparation | 2 | Done | 
| [IF 2.1.4](https://github.com/Georges999/soen-390-project-Winter26/issues/77) | Structure Wiki pages | 2 | Done |
| [IF 2.1.5](https://github.com/Georges999/soen-390-project-Winter26/issues/78) | Redesign mockups based on feedback | 3 | Done |
| [IF 2.1.6](https://github.com/Georges999/soen-390-project-Winter26/issues/80) | Update personas | 2 | Done |
| [IF 2.1.7](https://github.com/Georges999/soen-390-project-Winter26/issues/79) | Plan Sprint3 | 2 | In Progress | 
| [AT 1.1](https://github.com/Georges999/soen-390-project-Winter26/issues/98)   | Campus map view  | 1 | Pushed to Sprint3 |
| [AT 1.2](https://github.com/Georges999/soen-390-project-Winter26/issues/99)   | Distinguish campus buildings | 1 | Pushed to Sprint3 |
| [AT 1.3](https://github.com/Georges999/soen-390-project-Winter26/issues/100)   | See current location | 1 | Pushed to Sprint3 | 
| [AT 1.4](https://github.com/Georges999/soen-390-project-Winter26/issues/101)   | View building information | 1 | Pushed to Sprint3 |
| [AT 2.1](https://github.com/Georges999/soen-390-project-Winter26/issues/102)   | Start & end destination inputs | 1 | Pushed to Sprint3 |
| [AT 2.2](https://github.com/Georges999/soen-390-project-Winter26/issues/103) | View route on map | 1 | Pushed to Sprint3 |
| [AT 2.3](https://github.com/Georges999/soen-390-project-Winter26/issues/104) | Transportation methods  | 1 | Pushed to Sprint3 | 
| [AT 2.4](https://github.com/Georges999/soen-390-project-Winter26/issues/105) | Navigation between campuses | 1 | Pushed to Sprint3 |
| [AT 2.5](https://github.com/Georges999/soen-390-project-Winter26/issues/106) | Concordia shuttle services | 1 | Pushed to Sprint3 |


## Sprint 3 Planning

### Sprint Duration
Feb 9 – Feb 22

### Sprint Goal
Deliver the **Next Class** feature (Google Calendar integration + next class detection + automatic routing), and finish quality work pushed from Sprint 2 (acceptance testing + remaining test work).

### Focus Areas
- Google Calendar OAuth + calendar listing/selection
- Detect next upcoming class (time-based)
- Parse classroom location and map to building coordinates
- Auto-generate route to next class
- Handle invalid/missing location formats
- Finish carry-over testing work (ATs / unit / E2E)

### Planned User Stories / Tasks
- US 3.1 – Google OAuth2 Authentication (Calendar Access)
- US 3.2 – Select Calendar & Detect Next Class
- US 3.3 – Extract Classroom & Generate Directions
- Carry-over: US 2.6 Unit Testing, US 2.7 Automated System/E2E Testing
- Carry-over: AT 1.1.1 → AT 2.5.1 (acceptance tests)

## Sprint 3 Summary

- **Sprint duration:** Feb 9 – Feb 22  
- **Goal:** Implement the **Next Class** feature (Google Calendar integration + next class detection + automatic routing) and complete carry-over quality work (Acceptance Testing + remaining testing tasks).

### Features Implemented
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

### Pull Requests and Code Reviews
- Team members were assigned for code reviews and provided actionable feedback.
- CI checks and SonarCloud quality gate were used to validate merges.
- Some changes were grouped into larger PRs; next sprint we will continue improving by splitting PRs by feature when possible.

### Architecture
- Refactoring improved separation of concerns (reduced complexity in large screens by extracting logic where applicable).
- Transport mode routing logic follows a clearer structure (strategy/factory approach), making it easier to extend.

### UI Mockups
- Sprint 3 implementation aligned with Sprint 3 mockups (next class detection, Google Calendar integration, and automatic routing flow).
- Any UI improvements discovered during implementation were noted for Sprint 4 refinement.

### Automated Testing
- Continued automated testing using **Jest** and **React Native Testing Library**.
- Added/extended tests around next class detection and classroom location parsing.
- Remaining work: expand E2E coverage for complex UI flows where unit/integration tests are limited.

### SonarQube Analysis
- SonarCloud **Quality Gate passed** during Sprint 3.
- No blocking security hotspots were reported in the PR checks.
- Any reported issues were reviewed and addressed where reasonable within sprint scope.

### Sprint 3 - Burndown Chart

<img width="600" height="371" alt="sprint3_burndown_template" src="https://github.com/user-attachments/assets/d0b38fee-8adc-4bf8-9bdb-b68c8b41573c" />


## Summary Table - Sprint3

| Story ID | Description | SP | Status |
|---|---|---:|---|
| US 3.1 | Google OAuth2 Authentication (Calendar Access) | 8 | Done |
| US 3.2 | Select Calendar & Detect Next Class | 5 | Done |
| US 3.3 | Extract Classroom & Generate Directions | 8 | Done |
| [AT 1.1](https://github.com/Georges999/soen-390-project-Winter26/issues/98)   | Campus map view  | 1 | Done |
| [AT 1.2](https://github.com/Georges999/soen-390-project-Winter26/issues/99)   | Distinguish campus buildings | 1 | Done |
| [AT 1.3](https://github.com/Georges999/soen-390-project-Winter26/issues/100)   | See current location | 1 | Done | 
| [AT 1.4](https://github.com/Georges999/soen-390-project-Winter26/issues/101)   | View building information | 1 | Done |
| [AT 2.1](https://github.com/Georges999/soen-390-project-Winter26/issues/102)   | Start & end destination inputs | 1 | Done |
| [AT 2.2](https://github.com/Georges999/soen-390-project-Winter26/issues/103) | View route on map | 1 | Done |
| [AT 2.3](https://github.com/Georges999/soen-390-project-Winter26/issues/104) | Transportation methods  | 1 | Done | 
| [AT 2.4](https://github.com/Georges999/soen-390-project-Winter26/issues/105) | Navigation between campuses | 1 | Done |
| [AT 2.5](https://github.com/Georges999/soen-390-project-Winter26/issues/106) | Concordia shuttle services | 1 | Done|
| TASK 3.1.1 | Implement Google OAuth2 Authentication | 3 | Done |
| TASK 3.1.2 | Handle Access Token Storage & Refresh Logic | 3 | Done |
| TASK 3.1.3 | Implement Calendar Event Retrieval Service | 3 | Done |
| TASK 3.1.4 | Add Error Handling for Authentication Failures | 2 | Done |
| TASK 3.2.1 | Fetch and List User Calendars | 2 | Done |
| TASK 3.2.2 | Implement Calendar Selection UI | 2 | Done |
| TASK 3.2.3 | Implement Next Upcoming Event Detection Logic | 3 | Done |
| TASK 3.2.4 | Handle Empty or Invalid Calendar Cases | 2 | Done |
| TASK 3.3.1 | Parse Classroom Location from Calendar Event | 3 | Done |
| TASK 3.3.2 | Map Classroom to Building Coordinates | 3 | Done |
| TASK 3.3.3 | Trigger Outdoor Route Generation Automatically | 3 | Done |
| TASK 3.3.4 | Integrate Indoor Routing if Classroom Known | 3 | Closed (wontfix) |
| TASK 3.3.5 | Handle Invalid or Missing Location Formats | 2 | Done |


### Risks / Notes
- Calendar event location formats vary a lot → need robust parsing + fallback flow.
- Indoor routing integration may be too large → treat TASK 3.3.4 as stretch / optional.

## Sprint 4 Planning

### Sprint Duration
Feb 23 – Mar 7

### Sprint Goal
Deliver **Indoor Navigation MVP** (floor maps + room locating + same-floor routing) and **Nearest POIs** feature near campus, plus finalize remaining testing/quality work.

### Focus Areas
- Indoor maps: building + floor selection
- Room search + highlight
- Indoor shortest-path MVP (same floor)
- Accessibility/POIs indoors (stretch)
- Nearest outdoor POIs (category + range) + directions to POI
- Improve coverage + stabilize CI

### Planned User Stories / Tasks
- Indoor: room locator, shortest path, multi-floor (stretch), accessibility (stretch)
- POIs: nearest category/range + directions to selected POI

### Summary Table - Sprint4

| Story ID | Description | SP | Status |
|---|---|---:|---|
| US 4.1 | Indoor Maps & Room Locator (building + floor) | 8 | Planned |
| US 4.2 | Indoor Shortest Path Directions (same floor MVP) | 8 | Planned |
| US 4.3 | Accessible Indoor Routing + Indoor POIs | 5 | Planned (stretch) |
| US 4.4 | Multi-floor Indoor Routing | 8 | Planned (stretch) |
| US 5.1 | Nearest Outdoor POIs (category + range) | 5 | Planned |
| US 5.2 | Directions to a Selected Outdoor POI | 5 | Planned |
| TASK 4.1.1 | Define indoor floor map data format + storage | 3 | Planned |
| TASK 4.1.2 | Build indoor map viewer (render + pan/zoom) | 3 | Planned |
| TASK 4.1.3 | Implement building/floor selector UI | 2 | Planned |
| TASK 4.1.4 | Implement room search + suggestion list | 2 | Planned |
| TASK 4.1.5 | Highlight selected rooms on indoor map | 2 | Planned |
| TASK 4.2.1 | Create indoor graph model (nodes/edges) | 3 | Planned |
| TASK 4.2.2 | Implement shortest path algorithm (Dijkstra/A*) | 3 | Planned |
| TASK 4.2.3 | Render indoor route overlay | 3 | Planned |
| TASK 4.3.1 | Add accessibility mode toggle | 2 | Planned |
| TASK 4.3.2 | Tag stairs/elevator edges for accessibility | 3 | Planned |
| TASK 4.3.3 | Accessible routing constraints | 3 | Planned |
| TASK 5.1.1 | Choose POI data source + define categories | 2 | Planned |
| TASK 5.1.2 | Implement POI search by category + range | 3 | Planned |
| TASK 5.1.3 | Render POI markers + POI info card | 2 | Planned |
| TASK 5.2.1 | Add "Get Directions" to POI card | 2 | Planned |
| TASK 5.2.2 | Generate route to selected POI (reuse routing) | 3 | Planned |