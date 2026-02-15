# Sprint 1 Summary
- Sprint Duration: Jan 12- 25
- Goal: establish project foundation, documentation structure, backlog and system design for future feature implementation 

### Repository and Workflow Setup
- Created and configured GitHub repository 
- Setup Github workflows using .yml scripts

### Wiki organization
- Structured the Wiki according to the SOEN 390 documentation template 

### Product Backlog
- Completed a product backlog in Github Projects including: user stories, acceptance criteria for each user story.

### Personas
- Multiple personas representing potential users of the campus navigation app were created 
- Accessibility considerations were included 

### UI Mockups 
- mockups created for the first 2 features implemented in sprint 2 including: campus map exploration, Building Selection, Directions generation, campus toggle

### Architecture and System Design
- documented the initial design of the application including: domain model, component diagram
- Researched and evaluated external technologies 

### Sprint1 - Burndown Chart 
<img width="600" height="371" alt="Sprint1 - Burndown Chart" src="https://github.com/user-attachments/assets/3f69c5a1-c146-4fca-be8b-75d5b5dbef3a" />


## Sprint 2 Planning 
- We discussed achievable user stories from the backlog
-Focus Areas for Sprint 2: campus exploration, outdoor routing, transportation mode, shuttle integration, current location


Note: No functional stories were completed this sprint

--add user stories table with status --

Project velocity after 1 sprint: 0

# Sprint 2 Summary
-Sprint duration: Jan 26-feb 8
-Goal: Implement interactive campus exploration and outdoor navigation features

### Features Implemented
- Explore Campus Map
- Outdoor Directions 

### Unit Testing 
-----FIll in --------

### Pull Requests and Code Reviews 
- A single PR was done for all of sprint 2 branch instead of creating a PR for each feature implemented (this will be improved next sprint)
- Team members assigned for code reviews
- Active discussions for improvements before merging

### Architecture 
- Updated class diagram, component diagram, design patterns and domain model

### UI Mockups 
- fixed sprint 1 mockups based on PO feedback 
- Created mockups for sprint 3 such as : next class detection, google calendar integration, profile page, automatic route to next class

### Automated testing 
Used Jest to create a Testing Pyramid where we used bottom unit tests to test pure functions, data validation, and isolated components, then Middle integration tests for hooks and testing component interactions, used react native testing library for that, which made us achieve around 43% test coverage, with 100% success rate, the coverage is low since the UI component, MapScreen.js, is large and complex, and will need E2E testing, which will bring us to a coverage rate close to 100%.

### SonarQube Analysis
----Fill in-----

### Sprint2 - Burndown Chart
 

<img width="600" height="371" alt="Sprint2 - Burndown Chart" src="https://github.com/user-attachments/assets/212bc84f-0a6a-4f8c-bc1d-4f0eb3e8624e" />



