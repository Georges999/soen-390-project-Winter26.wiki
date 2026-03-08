This section describes the testing strategy and reports for the Campus Guide application, including unit testing, integration testing, acceptance testing, and usability testing.

# Unit Testing 

**Overview**

Unit tests verify that individual components and functions work correctly in isolation. We use Jest and React Testing Library for unit testing our React Native components.

**Test Framework**

- **Jest v29.7.0** – JavaScript testing framework
- **React Testing Library v13.3.3** – Testing utilities for React components

**Test Coverage**

| Metric | Sprint 2 | Sprint 3 |
|--------|----------|----------|
| Test Suites | 2 passed | 26 passed |
| Tests | 2 passed | 319 passed |
| Line Coverage | 29% (276/930) | 83% (778/930) |


**Test Results (Sprint 3)**

Test Suites: 26 passed, 26 total Tests: 319 passed, 319 total Time: ~8s

**Changes Made**

- **18 new test files** added across components, screens, hooks, services, utils, and navigation
- **Updated jest.setup.js** with proper virtual mocks for expo-auth-session, expo-web-browser, expo-secure-store, @expo/vector-icons, and added `fitToCoordinates` to the MapView mock
- **No application code was modified** — all changes are test-only

***

# Acceptance Testing Gifs

* [US 1.1 - View Campus maps](https://github.com/Georges999/soen-390-project-Winter26/issues/98)
* [US 1.2 -Distinguish campus buildings](https://github.com/Georges999/soen-390-project-Winter26/issues/47)
* [US 1.3 - See my current location](https://github.com/Georges999/soen-390-project-Winter26/issues/48)
* [US 1.4 - View building information](https://github.com/Georges999/soen-390-project-Winter26/issues/49)
* [US 2.1 - Select start & end destination](https://github.com/Georges999/soen-390-project-Winter26/issues/50)
* [US 2.2 - View route on map](https://github.com/Georges999/soen-390-project-Winter26/issues/51)
* [US 2.3 - Choose transportation method](https://github.com/Georges999/soen-390-project-Winter26/issues/52)
* [US 2.4 - Navigate between campuses](https://github.com/Georges999/soen-390-project-Winter26/issues/53)
* [Us 2.5 - Support for Concordia shuttle service](https://github.com/Georges999/soen-390-project-Winter26/issues/54)
* [US 3.1 – Connect to Google Calendar](https://github.com/Georges999/soen-390-project-Winter26/issues/36)
* [US 3.2 – Select Calendar & Detect Next Class](https://github.com/Georges999/soen-390-project-Winter26/issues/37)
* [US 3.3 – Extract Classroom & Generate Directions](https://github.com/Georges999/soen-390-project-Winter26/issues/38)
* [US 4.1 – Indoor Room Locator & Floor Maps](https://github.com/Georges999/soen-390-project-Winter26/issues/95)
* [US 4.2 – Indoor Shortest Path Routing](https://github.com/Georges999/soen-390-project-Winter26/issues/96)
* [US 4.3 – Accessibility & Indoor POIs](https://github.com/Georges999/soen-390-project-Winter26/issues/97)
* [US 4.4: Define indoor map data format (floor plans)](https://github.com/Georges999/soen-390-project-Winter26/issues/21)
* [US 4.5 - Build indoor map viewer (render floor map)](https://github.com/Georges999/soen-390-project-Winter26/issues/22)
* [US 4.6 - Implement building & floor selector UI + state](https://github.com/Georges999/soen-390-project-Winter26/issues/23)
* [US 4.7 - Implement room search + suggestion list](https://github.com/Georges999/soen-390-project-Winter26/issues/24)
* [US 4.8 - Highlight selected room on indoor map](https://github.com/Georges999/soen-390-project-Winter26/issues/25)

Links to [AT1.1](https://github.com/Georges999/soen-390-project-Winter26/issues/98)     


![AT1 1-ezgif com-video-to-gif-converter(1)](https://github.com/user-attachments/assets/7758e231-7660-4edb-8045-4b5a3b855143)

Links to [AT1.2](https://github.com/Georges999/soen-390-project-Winter26/issues/99)       

![AT1 2-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/0f19cac7-b389-492e-a3e8-09bfd219c483)      
Links to [AT1.3](https://github.com/Georges999/soen-390-project-Winter26/issues/100)       
![At1 3-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/774c44fd-1441-467f-a2d2-7153537ecc1c)       

Links to [AT1.4](https://github.com/Georges999/soen-390-project-Winter26/issues/101)      

![AT1 4-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/8430b2cb-6c54-4be5-a362-1e7a28ea03b5)

Links to [AT2.1](https://github.com/Georges999/soen-390-project-Winter26/issues/102)      

![AT2 1-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/be8f8c15-5e35-4458-9706-8d87aba63df5)


Links to [AT2.2](https://github.com/Georges999/soen-390-project-Winter26/issues/103)        

![AT2 2-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/3304d0ad-bb08-4a3b-8e58-7a3fcece7148)

Links to [AT2.3](https://github.com/Georges999/soen-390-project-Winter26/issues/104)          

![AT2 3-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/a6ea0c1a-36da-4842-9355-561fcd15124f)

Links to [AT2.4](https://github.com/Georges999/soen-390-project-Winter26/issues/105)[AT2.5](https://github.com/Georges999/soen-390-project-Winter26/issues/106)         
![2 4-2 5-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/076bdff8-c2e2-400c-a065-342293fbd41e)



Links to [AT3.1](https://github.com/Georges999/soen-390-project-Winter26/issues/166)
![3 1 1-ezgif com-optimize](https://github.com/user-attachments/assets/9130f06a-9bfc-49cc-9d62-107ac049b30f)
![3 1 2-ezgif com-optimize](https://github.com/user-attachments/assets/207ebc54-3967-4db3-a051-d9c19901185f)
![3 1 3-ezgif com-optimize](https://github.com/user-attachments/assets/9a75f07b-40e8-43bd-9460-4096c6b11119)

Links to [AT3.2](https://github.com/Georges999/soen-390-project-Winter26/issues/167)
![Open-profile](https://github.com/user-attachments/assets/7dbfe8d0-7ef9-4037-ae62-43c53c085e4a)
![Calendar](https://github.com/user-attachments/assets/9579f5be-5d38-4ea2-9140-738755679b39)
![Next-Class](https://github.com/user-attachments/assets/7d937a0b-0ac5-4ed3-a89e-b676ce97aba2)

Links to [AT3.3](https://github.com/Georges999/soen-390-project-Winter26/issues/168) 

![OpenCalendar](https://github.com/user-attachments/assets/5b9bd170-44ae-4f62-a28d-ec432920ed75)
![OpenCalendar+Route](https://github.com/user-attachments/assets/12afa7e2-2135-419b-b299-bc6d33787bd9)
![DirectionsToClass](https://github.com/user-attachments/assets/f596f4b5-6e1c-4f2b-a607-8b424f4422d6)
![InvalidInput](https://github.com/user-attachments/assets/68bd5c33-3ffa-4e66-9b67-856cc96061ce)

Links t0 [AT4.2](https://github.com/Georges999/soen-390-project-Winter26/issues/170)
![AT4 2-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/e33fc6f1-c231-4fa3-9373-4b3b312c7acc)

Links to [AT4.3](https://github.com/Georges999/soen-390-project-Winter26/issues/174)
![AT4 3-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/7e30f7ed-e8fc-4d2f-8fe5-e17bd1c6dbf0)

Links to [AT4.5](https://github.com/Georges999/soen-390-project-Winter26/issues/176)
![at4 5-ezgif com-gif-to-mp4-converter](https://github.com/user-attachments/assets/5dd85a6c-e274-4e66-952f-81da876db871)

Links to [AT4.6](https://github.com/Georges999/soen-390-project-Winter26/issues/177)
![AT4 6-ezgif com-optimize](https://github.com/user-attachments/assets/838711e9-1914-48e0-a4b6-f5c855d52f94)

Links to [AT4.7](https://github.com/Georges999/soen-390-project-Winter26/issues/178)
![ezgif-559be9b6b47cde97](https://github.com/user-attachments/assets/42bcde01-3653-49f1-977b-190ff2be62c7)

Links to [AT4.8](https://github.com/Georges999/soen-390-project-Winter26/issues/179)
![AT4 8](https://github.com/user-attachments/assets/f62cd2d7-14f2-449f-be3f-0e7cede1c397)



**US-01: Explore Campus Map**

| Criteria | Test | Status |
|----------|------|--------|
| User can view the campus map | Manual verification on iOS Simulator | ✅ Pass |
| Map displays SGW campus by default | Visual inspection | ✅ Pass |
| Map displays building markers | Visual inspection | ✅ Pass |
| User can toggle between SGW and Loyola | CampusToggle unit test + manual | ✅ Pass |

**US-02: Get Outdoor Walking Directions**
| Criteria | Test | Status |
|----------|------|--------|
| User can select a destination building | Manual testing | ✅ Pass |
| Walking route is displayed on map | Integration test + manual | ✅ Pass |
| Route shows estimated time and distance | Manual verification | ✅ Pass |
| Route polyline is visible on map | Automated test | ✅ Pass |

**Acceptance Test Procedure**

1. Launch the app on iOS Simulator via `npm start`
2. Verify map loads with campus buildings visible
3. Test campus toggle between SGW and Loyola
4. Select a destination and verify route appears
5. Confirm route information panel displays correctly

**Acceptance Criteria Summary**

- **Total Acceptance Criteria:** 8
- **Passed:** 8
- **Failed:** 0
- **Pass Rate:** 100%

***
# Usability Testing    
## Metrics
The objective of this usability testing is to evaluate:
- **Learnability**: Can new users complete tasks easily?
- **Efficiency**: How long does it take a user to complete a task?
- **Error frequency**: Which tasks do users struggle with?
- **Help requests**: How many times a user asks for help while doing a task?
- **User satisfaction**: How satisfied are the users with the overall experience?

The testing focuses on core features of the Campus Guide application:
1. Explore the campus map
2. Outdoor directions
3. Directions to the next class
4. Directions to the next class 
5. Indoor directions 
6. Outdoor Points of interest 

## Tools
| Tool | Primary Research Type | Data Collected | Mobile Support (iOS/Android) | In-Person Testing Suitability | Subscription | Setup & Technical Effort | Strengths for Campus Guide | Limitations | 
|------|----------------------|----------------|-----------------------------------------|------------------------------|-------------------|-------------------------|----------------------------|----------------|
| **Maze** | Unmoderated task-based usability testing | Task success rate, time-on-task, misclicks, navigation paths, drop-off points | iOS & Android | ⭐⭐ Moderate (users follow shared tasks while observed) | Free Tier (1 active study at a time, limited responses) | Low | Provides quantitative task metrics for search and navigation flows | No audio/video capture, limited qualitative feedback | 
| **Lookback** | Moderated qualitative usability testing (think-aloud) | Screen recording, audio, optional face video, observer notes, timestamps | iOS & Android | ⭐⭐⭐⭐ Excellent (think-aloud) | Free Trial (60 days) | Very Low | Best for observing user reasoning and interaction struggles | No automated tak metrics, manual analysis required | 
| **Hotjar** | Behavioral analytics & session replay (web-focused) | Heatmaps (tap/click), scroll maps, session replay, interaction density | iOS/Android only via web/PWA; Not native | ⭐⭐ Limited (Visual replay only, no audio) | Free Plan (limited sessions/month) | Medium (script integration required | Shows interaction density for interface elements (web version) | Not suitable for native apps, limited usability insight | 
| **Firebase Analytics** | Event-based quantitative app analytics | Custom events, screen views, funnels, retention, engagement, metrics | iOS & Android | ⭐ Low (no live session capture | Always Free | Medium (requires event instrumentation | Tracks real-world feature usage and drop-ff funnels | No session replay or qualitative capture | 
| **Google Forms** | Structured survey & feedback collection | Task success (self-reported) satisfaction scores, open comments | iOS & Android | ⭐⭐⭐⭐ Excellent (easy to collect data post-task) | Always Free | Very Low (create and share form) | Easy structured quantitative + qualitative participant feedback | Self-reported responses only, not direct behavior capture | 
--- 
After carefully comparing different tools we decided to use a combination of tools for better coverage of the app and the usability. We chose **Lookback** and **Google Forms**.

Lookback is mainly to observe how users interact with the application in real time while performing key tasks such as exploring the campus map, navigating to the next class, and finding indoor or outdoor directions. And the free trial of Lookback is a perfect fit for our project. To complement these observations, the participants will complete a short questionnaire using Google Forms after finishing the tasks. This survey collects structured feedback about usability, task difficulty, and overall satisfaction with the application.

This combination provides both behavioral data and subjective user feedback, and allow us to evaluate learnability, efficiency, error frequency, help requests, and user satisfaction.            

For using Lookback this link is required for participants to start the session [Lookback-participate-Link](https://participate.lookback.io/Vpj6MC)          
This is the Link to our Google Questionnaire: [GoogleForm-CampusGuide](https://docs.google.com/forms/d/e/1FAIpQLSc7BxlYChrg-j8rX7lD_X7hEMEpF3HwVlYQhs0FK5R3L5zlRA/viewform?usp=publish-editor)    

## User Group Characteristics
The usability test for sprint 3 and 4 involved **5 participants**. We chose university students who are familiar with mobile apps and frequently use them. The participant had no prior experience with the Campus Guide App, which ensured the test measured first-time usability and learnability.
The characteristics of the participants are:
- **Age:** 18-25 years old
- **Gender:** Mixed
- **Technical Expertise:** Moderate familiarity with smartphones and mobile applications
- **Experience with the Campus Guide app:** No prior experience with app.
The participants are not necessarily from Concordia University, however their characteristics closely match the intended end-user of the application (Students who rely on mobile apps to navigate through campus).            



     
Testing sessions were conducted remotely using **Lookback participate** application to observe and record the interaction of the user with the Campus Guide App. Participants accessed the application through the **Expo Go** application on their mobile devices.     
Screen recordings and think aloud comments were used to analyze user behavior during task completion.

## Test Results
A set of predefined tasks was given to users to perform while using the Campus Guide app. Each session was recorded using **Lookback**, allowing observation of user interactions and think-aloud comments. After completing the tasks, participants filled out a Google Forms questionnaire to provide feedback on usability and satisfaction.

### Task Completion Results

| Task | Description | Success Rate | Average Completion Time | Observed Issues |
|-----|-------------|-------------|------------------------|----------------|
| Task 1 | Explore the campus map | 5/5 | 20 seconds | No major issues |
| Task 2 | Navigate to another building (outdoor) | 4/5 | 35 seconds | One user struggled with remembering the building name and got confused|
| Task 3 | Find directions to the next class | 3/5 | 60 seconds | Some users struggled with connecting to their google calendar and seeing their courses |
| Task 4 | Locate a room using indoor directions | 3/5 | 50 seconds | Some users found it difficult to find the indoor search interface |
| Task 5 | Find nearby outdoor points of interest (Planned for sprint5)| - | - | - |

### User Satisfaction Results

Participants rated their experience using a google form after finishing their tasks. The results are summarized below.

| Question | Average Rating (1–5) |
|---------|---------------------|
| Ease of learning the app | 4.4 |
| Ease of navigation | 4.8 |
| Clarity of the interface | 4.8 |
| Complete tasks without confusion | 4.0 |
| Overall satisfaction | 4.2 |

Overall, the results indicate that users were able to complete most tasks successfully, but improvements can be made to increase the visibility of certain features such as the **Next Class navigation option**.

## Analysis and actions
To be Implemented in Sprint 5,6
***

# Metrics

**Code Quality Metrics (Sprint 3)**

| Metric | Current Value | Target | Status |
|--------|--------------|--------|--------|
| Quality Gate | Passed | Pass | ✅ |
| Security Rating | A | A | ✅ |
| Reliability Rating | A | B | ✅ |
| Maintainability Rating | A | A | ✅ |
| Test Coverage | 76.8% | 60% | ✅ |
| Code Duplication | 0.5% | <5% | ✅ |

**Lines of Code (Sprint 3)**
- **Total Lines:** ~8,000
- **Lines to Cover:** 1,100
- **Files Analyzed:** 45

# Tools
**Static Code Analysis**

- **SonarQube Community Build v26.2.0** - Used for continuous code quality inspection
  - Detects bugs, vulnerabilities, and code smells
  - Tracks code coverage and duplications
  - Provides quality gate pass/fail status

**Testing Frameworks**

- **Jest v29.7.0** - JavaScript testing framework for unit tests
- **React Testing Library v13.3.3** - Testing utilities for React Native components

**Development Tools**

- **Expo CLI** - Development server and build tools
- **ESLint v8.50.0** - JavaScript linting for code quality
- **Prettier v3.0.0** - Code formatting

# Test Results

**SonarQube Analysis Results (Sprint 3)**

**Analysis Date:** February 22, 2026  
**Quality Gate Status:**  Passed

| Metric | Value | Rating |
|--------|-------|--------|
| Security Issues | 0 | A |
| Reliability Issues (Bugs) | 228 | A |
| Maintainability Issues (Code Smells) | 270 | A |
| Security Hotspots | 0 | A |
| Test Coverage | 76.8 % | - |
| Code Duplications | 0.5% | A |
| Lines of Code Analyzed | 8,000+ | - |
| Files Analyzed | 21 | - |

**Summary**

- **Total Issues Found:** 498 (228 bugs + 270 code smells)
- **No Security Vulnerabilities** detected
- **Test Coverage** improved drastically from sprevious sprint up to 76.8% from 33%.

# Analysis and actions

**Issues Summary**

**1. Reliability Issues - Rating: A**
These are coding errors that may lead to unexpected behavior at runtime.

**Common Issues Identified:**
- Unused variables and imports
- Missing null/undefined checks
- Improper error handling in async functions
- Potential race conditions in state updates

**Action Plan:**
- **Sprint 4:** Fix remaining reliability issues in secondary components

---

**2. Maintainability Issues (Code Smells) - Rating: A**
These are issues that make the code harder to understand and maintain.

**Common Issues Identified:**
- Functions with high cognitive complexity
- Magic numbers without named constants
- Missing JSDoc documentation
- Long functions that should be refactored

**Action Plan:**
- **Ongoing:** Address code smells during regular code reviews
- **Sprint 4:** Refactor complex functions identified by SonarQube
- Add documentation to public functions and components.

---

**4. Test Coverage (76.8%)**

**Action Plan:**
- **Sprint 4:** Kepp our test coverage above 70%.
- **Sprint 5:** Target 80%+ test coverage for quality gate compliance

---

**Priority Matrix**

| Priority | Issue Type | Count | Target Sprint |
|----------|-----------|-------|---------------|
| Medium | Test Coverage | 76.8% → 80%+ | Sprint 4 |
| Low | Code Smells | 270 | Ongoing |

---

# Conclusion
The project has **passed the quality gate**, indicating acceptable code quality for the current sprint. However, the following improvements are prioritized:
1) Lower the number of code smells by refactoring.
2) Lower the number of bugs by testing the logic that we missed.

All issues will be tracked in GitHub Issues and addressed in upcoming sprints according to the priority matrix above.

***

# SonarCloud
The SonarCloud report can be found [here](https://sonarcloud.io/project/overview?id=Georges999_soen-390-project-Winter26).


