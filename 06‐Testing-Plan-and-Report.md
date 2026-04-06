This section describes the testing strategy and reports for the Campus Guide application, including unit testing, integration testing, acceptance testing, and usability testing.

# Unit Testing 

**Overview**

Unit tests verify that individual components and functions work correctly in isolation. We use Jest and React Testing Library for unit testing our React Native components.

**Test Framework**

- **Jest v29.7.0** – JavaScript testing framework
- **React Testing Library v13.3.3** – Testing utilities for React components

**Test Coverage**

## Test Coverage Report - Sprint 4

**Summary**

| Metric | Sprint 2 | Sprint 3 | Sprint 4 |
|--------|----------|----------|----------|
| Test Suites | 2 passed | 26 passed | **38 passed** |
| Tests | 2 passed | 319 passed | **529 passed** |
| Line Coverage | 29% (276/930) | 83% (778/930) | **91.77% (1484/1617)** |

**Test Results (Sprint 4)**

- **Test Suites:** 38 passed, 38 total
- **Tests:** 529 passed, 529 total
- **Time:** ~4.5s

**Coverage by Module**

| Module | Statements | Branch | Functions | Lines |
|--------|-----------|--------|-----------|-------|
| components | 96.61% | 90% | 90.47% | 97.32% |
| config | 100% | 100% | 100% | 100% |
| data | 90.95% | 68.6% | 91.66% | 97.68% |
| hooks | 88.88% | 65.73% | 95.12% | 90.95% |
| navigation | 40% | 100% | 14.28% | 40% |
| routing | 98.46% | 83.07% | 100% | 100% |
| screens | 88.77% | 73.28% | 88.33% | 90.28% |
| services | 84.8% | 67.16% | 95.83% | 85.27% |
| utils | 100% | 95.55% | 100% | 100% |
| utils/pathfinding | 98.91% | 92.15% | 100% | 100% |

<img width="900" height="1000" alt="Screenshot 2026-03-08 at 20-03-53 Code Coverage Report - All Files" src="https://github.com/user-attachments/assets/170f8dd1-9d8a-4dde-a5f0-73c17d98504a" />


**Changes Made**

**12 new test files added**

- `RouteOverlay.test.js` — Route overlay component tests
- `indoorFloorData.test.js` — Indoor floor data module tests
- `indoorRoomHighlightData.test.js` — Room highlight data tests
- `routeStrategy.test.js` — Route strategy pattern tests
- `IndoorDirectionsScreen.test.js` — Indoor directions screen tests (39 tests)
- `IndoorMapScreen.test.js` — Indoor map screen tests (33 tests)
- `googleCalendarAuth.oauthFlow.test.js` — OAuth flow tests
- `geoUtils.test.js` — Geo utility tests
- `graphBuilder.test.js` — Graph builder tests
- `pathfinding.test.js` — A*/Dijkstra pathfinding tests
- `priorityQueue.test.js` — MinHeap priority queue tests
- `textUtils.test.js` — Text utility tests

6 existing test files updated with additional assertions and alignment fixes.

**13 new source files added**

- `IndoorMapScreen.js` — Full indoor map viewer with search, campus toggle, building/floor selectors, room highlight
- `IndoorDirectionsScreen.js` — Walking directions with A* pathfinding, SVG route overlay, step-by-step navigation
- `indoorFloorData.js` — JSON-driven floor data loader (rooms, nodes, edges, POIs)
- `indoorRoomHighlightData.js` — Room coordinate mapping and label formatting
- `graphBuilder.js` — Adjacency graph builder from floor JSON
- `pathfinding.js` — Dijkstra & A* shortest path algorithms
- `priorityQueue.js` — MinHeap priority queue for pathfinding
- `RouteOverlay.js` — Extracted route drawing component
- `MapScreen.styles.js` — Extracted MapScreen styles

**Key improvements and test coverage over Sprint 3**

- **+12 test suites** (26 → 38)
- **+210 tests** (319 → 529)
- **+8.77% line coverage** (83% → 91.77%)
- **+687 total lines covered** (778 → 1484)
- No application code regressions — all 529 tests pass


**Test Results (Sprint 3)**

Test Suites: 26 passed, 26 total Tests: 319 passed, 319 total Time: ~8s

**Changes Made**

- **18 new test files** added across components, screens, hooks, services, utils, and navigation
- **Updated jest.setup.js** with proper virtual mocks for expo-auth-session, expo-web-browser, expo-secure-store, @expo/vector-icons, and added `fitToCoordinates` to the MapView mock
- **No application code was modified** — all changes are test-only

# Test Coverage Report - Sprint 5 

**Summary**

|Metric|Sprint 2|Sprint 3|Sprint 4|Sprint 5|
|------|--------|--------|--------|--------|
|Test Suites|2 passed|26 passed|38 passed|54 passed|
|Tests|2 passed|319 passed|529 passed|839 passed|
|Line Coverage|29% (276/930)|83% (778/930)|91.77% (1484/1617)|**96.77%**|

**Test Results**
**Test Suites**: 54 passed, 54 total
**Tests**: 839 passed, 839 total
**Time**: ~7.34s

**Overall Coverage**: 
* Statements 95.48%
* Branches 82.69 
* Functions 96.37%
* Lines 96.77%

**Coverage by Module**
|Metric|Statements|Branch|Functions|Lines|
|------|----------|------|---------|-----|
| components | 97.22% | 93.52% | 93.33% | 97.82% |
| config | 100% | 100% | 100% | 100% |
| data | 92.48% | 71.66% | 91.66% | 97.68% |
| hooks | 97.00% | 78.33% | 98.30% | 98.49% |
| navigation | 100% | 100% | 100% | 100% |
| routing |100% | 92.30% | 100% | 100% |
| screens | 95.24% | 83.02% | 96.76% | 96.46% |
| services | 89.57% | 74.18% | 95.91% | 89.86% |
| shims | 100% | 100% | 66.66% | 100% |
| utils | 100% | 98.36% | 100% | 100% |
| utils/pathfinding | 98.47% | 87.39% | 100% | 100% |

**Key Improvements Over Sprint 4**
* +16 test suites (38 → 54)
* +310 tests (529 → 839)
* **+5.00% line coverage** (91.77% → 96.77%)
* All tests passing (839/839)

<img width="867" height="715" alt="image" src="https://github.com/user-attachments/assets/296620b1-3d95-4d6b-8667-57ffcccb7710" />
<img width="925" height="253" alt="image" src="https://github.com/user-attachments/assets/9d085bc4-1d6a-4b3d-92ff-8af610e08615" />

# Test Coverage Report - Sprint 6

**Summary**

|Metric|Sprint 2|Sprint 3|Sprint 4|Sprint 5|Sprint 6|
|------|--------|--------|--------|--------|--------|
|Test Suites|2 passed|26 passed|38 passed|54 passed|68 passed|
|Tests|2 passed|319 passed|529 passed|839 passed|1005 passed|
|Line Coverage|29% (276/930)|83% (778/930)|91.77% (1484/1617)|96.77%|98.25% (2984/3037)|

**Test Results**

**Test Suites**: 68 passed, 68 total  
**Tests**: 1005 passed, 1005 total  
**Time**: ~20.29s

**Overall Coverage**

- Statements: 97.09%
- Branches: 86.61%
- Functions: 98.27%
- Lines: 98.25%

**Coverage by Module**

|Metric|Statements|Branch|Functions|Lines|
|------|----------|------|---------|-----|
|components|96.73%|90.71%|96.91%|98.84%|
|config|100.00%|100.00%|100.00%|100.00%|
|data|95.03%|79.69%|93.94%|99.27%|
|hooks|98.69%|83.61%|100.00%|100.00%|
|navigation|100.00%|100.00%|100.00%|100.00%|
|routing|98.46%|87.69%|100.00%|100.00%|
|screens|97.85%|86.04%|99.64%|99.82%|
|services|84.79%|70.34%|94.12%|84.90%|
|shims|100.00%|100.00%|66.67%|100.00%|
|utils|99.50%|91.28%|100.00%|99.40%|
|utils/pathfinding|99.12%|89.59%|100.00%|100.00%|

**Key Improvements Over Sprint 5**
* +14 test suites (54 → 68)
* +166 tests (839 → 1005)
* **+1.48% line coverage** (96.77% → 98.25%)
* Current pass rate: **100%%** (1005/1005)

<img width="747" height="926" alt="image" src="https://github.com/user-attachments/assets/721b7d55-4e43-43f4-b42c-08733a67d36e" />
<img width="779" height="461" alt="image" src="https://github.com/user-attachments/assets/1d43f461-1298-4b19-b06a-ca0d2048d2df" />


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
* [US 4.1 - Indoor Room Locator & Floor Maps](https://github.com/Georges999/soen-390-project-Winter26/issues/95)
* [US 4.2 – Indoor Shortest Path Routing](https://github.com/Georges999/soen-390-project-Winter26/issues/96)
* [US 4.3 – Accessibility & Indoor POIs](https://github.com/Georges999/soen-390-project-Winter26/issues/97)
* [US 4.5 - Build indoor map viewer (render floor map)](https://github.com/Georges999/soen-390-project-Winter26/issues/22)
* [US 4.6 - Implement building & floor selector UI + state](https://github.com/Georges999/soen-390-project-Winter26/issues/23)
* [US 4.7 - Implement room search + suggestion list](https://github.com/Georges999/soen-390-project-Winter26/issues/24)
* [US 4.8 - Highlight selected room on indoor map](https://github.com/Georges999/soen-390-project-Winter26/issues/25)
* [US 4.9 - Create initial indoor room dataset (minimum demo set)](https://github.com/Georges999/soen-390-project-Winter26/issues/26)
* [US 5.1 - Multi-Floor Indoor Routing](https://github.com/Georges999/soen-390-project-Winter26/issues/29)
* [US 5.2 - Indoor directions from SGW Hall to SGW JMSB](https://github.com/Georges999/soen-390-project-Winter26/issues/250)
* [US 6.1 - Discover Nearby Outdoor POIs](https://github.com/Georges999/soen-390-project-Winter26/issues/240)
* [US 6.2 - Get Directions to a POI](https://github.com/Georges999/soen-390-project-Winter26/issues/241)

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

Links to [AT4.1](https://github.com/Georges999/soen-390-project-Winter26/issues/95?issue=Georges999%7Csoen-390-project-Winter26%7C169)[AT4.9](https://github.com/Georges999/soen-390-project-Winter26/issues/26?issue=Georges999%7Csoen-390-project-Winter26%7C180)
![ScreenRecording2026-04-05at1 21 38PM-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/f05f4d73-39bc-44bf-8b3f-682a01a3f4b0)       


Links to [AT4.2](https://github.com/Georges999/soen-390-project-Winter26/issues/170)
![Untitled-ezgif com-optimize](https://github.com/user-attachments/assets/0a0d2797-dbb7-4c31-96f3-7bfc27f6a78f)

Links to [AT4.3](https://github.com/Georges999/soen-390-project-Winter26/issues/174)
![4 3-ezgif com-optimize](https://github.com/user-attachments/assets/b39ddbdd-03be-458c-8446-91d8dc946ece)

Links to [AT4.5](https://github.com/Georges999/soen-390-project-Winter26/issues/176)
![4 5-ezgif com-optimize](https://github.com/user-attachments/assets/c5c7c01b-a3af-4829-8dd4-c3e1393cea52)

Links to [AT4.6](https://github.com/Georges999/soen-390-project-Winter26/issues/177)
![4 6-ezgif com-optimize](https://github.com/user-attachments/assets/a5f947ae-a868-45f3-b3cc-cb6d1763d9f5)

Links to [AT4.7](https://github.com/Georges999/soen-390-project-Winter26/issues/178)
![4 7-ezgif com-optimize](https://github.com/user-attachments/assets/df16ce9d-7fed-474b-a6a3-bd864d8eefba)

Links to [AT4.8](https://github.com/Georges999/soen-390-project-Winter26/issues/179)
![4 8-ezgif com-optimize](https://github.com/user-attachments/assets/3c0038f9-1bc9-46f4-978c-f815705d4e4c)

Links to [AT5.1](https://github.com/Georges999/soen-390-project-Winter26/issues/182)
![5 1-ezgif com-optimize](https://github.com/user-attachments/assets/e291e757-e311-457c-a397-40729bd1b3cd)

Links to [AT5.2](https://github.com/Georges999/soen-390-project-Winter26/issues/257)
![5 2-ezgif com-optimize (1)](https://github.com/user-attachments/assets/6435884b-86ee-46c9-bba9-38cce7cbec36)

Links to [AT6.1](https://github.com/Georges999/soen-390-project-Winter26/issues/247)
![at6 1-ezgif com-optimize](https://github.com/user-attachments/assets/7280c761-b3fb-4346-be19-46db622d8da5)

Links to [AT6.2](https://github.com/Georges999/soen-390-project-Winter26/issues/235)
![6 2-ezgif com-optimize](https://github.com/user-attachments/assets/de57d074-3487-46a6-97c1-73bfa1bff22f)

***
# Usability Testing    
**Metrics**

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

**Tools**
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

**User Group Characteristics**

The usability test for sprint 3 and 4 involved **5 participants**. We chose university students who are familiar with mobile apps and frequently use them. The participant had no prior experience with the Campus Guide App, which ensured the test measured first-time usability and learnability.
The characteristics of the participants are:
- **Age:** 18-25 years old
- **Gender:** Mixed
- **Technical Expertise:** Moderate familiarity with smartphones and mobile applications
- **Experience with the Campus Guide app:** No prior experience with app.
The participants are not necessarily from Concordia University, however their characteristics closely match the intended end-user of the application (Students who rely on mobile apps to navigate through campus).            



     
Testing sessions were conducted remotely using **Lookback participate** application to observe and record the interaction of the user with the Campus Guide App. Participants accessed the application through the **Expo Go** application on their mobile devices.     
Screen recordings and think aloud comments were used to analyze user behavior during task completion.

## Test Results (Sprint 4)
A set of predefined tasks was given to users to perform while using the Campus Guide app. Each session was recorded using **Lookback**, allowing observation of user interactions and think-aloud comments. After completing the tasks, participants filled out a Google Forms questionnaire to provide feedback on usability and satisfaction.

**Task Completion Results**

| Task | Description | Success Rate | Average Completion Time | Observed Issues |
|-----|-------------|-------------|------------------------|----------------|
| Task 1 | Explore the campus map | 5/5 | 20 seconds | No major issues |
| Task 2 | Navigate to another building (outdoor) | 4/5 | 35 seconds | One user struggled with remembering the building name and got confused|
| Task 3 | Find directions to the next class | 3/5 | 60 seconds | Some users struggled with connecting to their google calendar and seeing their courses |
| Task 4 | Locate a room using indoor directions | 3/5 | 50 seconds | Some users found it difficult to find the indoor search interface |
| Task 5 | Find nearby outdoor points of interest (Planned for sprint5)| - | - | - |

**User Satisfaction Results**

Participants rated their experience using a google form after finishing their tasks. The results are summarized below.

| Question | Average Rating (1–5) |
|---------|---------------------|
| Ease of learning the app | 4.4 |
| Ease of navigation | 4.8 |
| Clarity of the interface | 4.8 |
| Complete tasks without confusion | 4.0 |
| Overall satisfaction | 4.2 |

Overall, the results indicate that users were able to complete most tasks successfully, but improvements can be made to increase the visibility of certain features such as the **Next Class navigation option**.

## Test Results & Analysis and actions (Sprint 5 and 6)                
For sprint 5 which the main portion of the usability test was taken place. During this sprint the user size was expanded to 15 people. the characteristics of the users remain the same as sprint 3 and 4.        
- **Age:** 18-25 years old
- **Gender:** Mixed
- **Technical Expertise:** Moderate familiarity with smartphones and mobile applications
- **Experience with the Campus Guide app:** No prior experience with app.
The participants are not necessarily from Concordia University, however their characteristics closely match the intended end-user of the application (Students who rely on mobile apps to navigate through campus).          
The Analysis of Usability Testing results show that the Campus Guide application performs well in terms of:          
- **Explore the Campus Map**  
- **Navigate to another building (outdoor)**  
- **Find nearby outdoor points of interest**         

However, it presents several challenges in:       
- **Find directions to the next class**  
- **Locate a room using indoor directions**     

This is an example of how the usability test was conducted and evaluated:      

<img width="2000" height="600" alt="Screenshot 2026-03-29 at 01-17-11 SelfTest with Julie" src="https://github.com/user-attachments/assets/b7aefbd0-268e-404d-814d-ac972e3f85c0" />      

This video is a short example of how the recordings work and shows a user trying one of one the given tasks:       

![ScreenRecording2026-04-05at3 41 52PM-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/567a3d80-01ed-4252-8580-e3ce4b6289f6)



**Efficiency**

During the tests the time taken to complete each task was calculated using **Lookback**. At the end of each task, the user was asked to pause the session, this way we calculated the time based on the saved minutes shown on the notes section. We considered tasks that would take longer for a user to complete, has a difficult layout for the users and needs adjustment in order for the app to be more successful and adopt to more users and their needs.   

 1. Explore the campus map -> 38 seconds
 2. Navigate to another building (outdoor) -> 50 seconds
 3. Find directions to the next class -> 66 seconds 
 4. Locate a room using indoor directions -> 194 seconds
 5. Find nearby outdoor points of interest -> 46 seconds       

The results are shown in this chart:      

<img width="600" height="371" alt="Average Time Taken vs  Task(2)" src="https://github.com/user-attachments/assets/ddf52a21-f02f-4ace-af4c-0c2ff5799a81" />

This is a comparison between the lowest & highest time taken to finish a task by the user:

<img width="600" height="371" alt="Minimum Time (Seconds) and Maximum Time (Seconds)" src="https://github.com/user-attachments/assets/a2adc98b-34a8-4aa6-af52-49115b7fcc36" />




The observations suggest that:   
- Outdoor navigation tasks are completed quickly, indicating an efficient and well-structured interface.  
- Indoor navigation and class routing tasks require significantly more time, suggesting inefficient interaction flows.  
- Increased completion time is mainly caused by:
  - unclear navigation hierarchy  
  - repeated input requirements  
  - lack of guidance during task progression  

The full data retrieved from Lookback is as follows:
| User | Explore Campus Map | Outdoor Navigation | Next Class Navigation | Indoor Navigation | POI |
|------|------------------|------------------|-----------------|-----------------|----------|
| U1   | 36 | 46 | 68 | 188 | 43 |
| U2   | 40 | 49 | 66 | 202 | 45 |
| U3   | 32 | 47 | 64 | 190 | 44 |
| U4   | 46 | 50 | 68 | 207 | 47 |
| U5   | 33 | 45 | 62 | 182 | 42 |
| U6   | 37 | 49 | 65 | 198 | 46 |
| U7   | 34 | 47 | 64 | 193 | 45 |
| U8   | 42 | 51 | 69 | 212 | 48 |
| U9   | 36 | 44 | 61 | 180 | 41 |
| U10  | 41 | 52 | 70 | 215 | 49 |
| U11  | 39 | 46 | 63 | 189 | 43 |
| U12  | 50 | 62 | 82 | 203 | 44 |
| U13  | 28 | 35 | 54 | 156 | 39 |
| U14  | 34 | 49 | 68 | 209 | 46 |
| U15  | 41 | 76 | 64 | 193 | 70 |
| AVG  | 37.9 | 49.86 | 65.87 | 194.45 | 46 | 

**Error Frequency**

During the observations, we assessed how many times users would make a mistake before they are able to complete the task correctly. The observations were counted based on the video recorded of the user's screen and the teammate who was present with the potential users at the moment of testing. That is how frequent it is for a user to click on wrong buttons before they find the correct button for the functionality they're looking for.     

 1. Explore the campus map -> Very low error rate = 1
 2. Navigate to another building (outdoor) -> Low error rate = 4
 3. Find directions to the next class -> Moderate error rate = 9
 4. Locate a room using indoor directions -> High error rate = 33
 5. Find nearby outdoor points of interest -> Low error rate = 3
<img width="600" height="371" alt="Total Number of Misclicks vs  Task(2)" src="https://github.com/user-attachments/assets/34a44bf6-7707-45fb-b3bd-cd9235442ef1" />


<img width="600" height="371" alt="Lowest Error and Highest Error (Each user)" src="https://github.com/user-attachments/assets/fad96bbb-cf76-4cf5-8a14-1dd8b052412f" />




The observations suggest that: 
- Users frequently interacted with incorrect buttons before accessing the correct navigation functionality in indoor features.  
- The POI `i` button on the map caused confusion due to unclear labeling and meaning.  
- Multi-floor navigation resulted in the highest error frequency:
  - Users interacted with multiple controls that produced identical or unclear results  
  - Several buttons appeared non-functional or redundant  

These findings indicate issues with **interface clarity, control functionality, and feedback consistency**.

The full data retrieved from Lookback is as follows:
| User | Explore Campus Map | Outdoor Navigation | Next Class Navigation | Indoor Navigation | POI |
|------|------------------|------------------|-----------------|-----------------|----------|
| U1   | 0 | 0 | 1 | 2 | 0 |
| U2   | 0 | 1 | 0 | 1 | 0 |
| U3   | 0 | 0 | 2 | 3 | 0 |
| U4   | 0 | 1 | 1 | 1 | 1 |
| U5   | 0 | 0 | 1 | 2 | 0 |
| U6   | 0 | 0 | 0 | 2 | 0 |
| U7   | 0 | 0 | 1 | 2 | 0 |
| U8   | 0 | 1 | 0 | 4 | 0 |
| U9   | 0 | 0 | 1 | 1 | 0 |
| U10  | 0 | 1 | 0 | 2 | 1 |
| U11  | 0 | 0 | 0 | 3 | 0 |
| U12  | 0 | 0 | 1 | 2 | 0 |
| U13  | 0 | 0 | 0 | 1 | 1 |
| U14  | 0 | 0 | 1 | 2 | 0 |
| U15  | 0 | 0 | 0 | 5 | 0 |
| Total | 0 | 4 | 9 | 33 | 3 |


**Help requests**

During the observations and using the `think-aloud` method, the questions of the users were recorded and then used as a metric to evaluate if the layout is difficult for the users to navigate through that feature. 
Total number of help requests:
 1. Explore the campus map -> No help required = 0
 2. Navigate to another building (outdoor) -> Minimal help required = 2
 3. Find directions to the next class -> Moderate help required = 6
 4. Locate a room using indoor directions -> High help required = 28
 5. Find nearby outdoor points of interest -> Minimal help required = 2

Average number of help requests: 
<img width="600" height="371" alt="AVG Number of Questions Asked" src="https://github.com/user-attachments/assets/0194bd4b-6987-47a5-959d-917201692ae0" />


The observations suggest that:    
- Outdoor navigation features required little to no assistance, indicating intuitive design.  
- Indoor navigation tasks generated a significantly higher number of help requests.  
- Common user questions included:
  - *“What should I do next?”*  
  - *“Where should I click?”*  
  - *“How does this feature work?”*  

This suggests that indoor navigation lacks **clear guidance, intuitive flow, and user feedback**.  


The full data retrieved from Lookback is as follows:
| User | Explore Campus Map | Outdoor Navigation | Next Class Navigation | Indoor Navigation | POI |
|------|------------------|------------------|-----------------|-----------------|----------|
| U1   | 0 | 0 | 1 | 2 | 0 |
| U2   | 0 | 0 | 0 | 1 | 0 |
| U3   | 0 | 0 | 1 | 2 | 0 |
| U4   | 0 | 1 | 1 | 3 | 1 |
| U5   | 0 | 0 | 0 | 1 | 0 |
| U6   | 0 | 0 | 0 | 2 | 0 |
| U7   | 0 | 0 | 0 | 2 | 0 |
| U8   | 0 | 0 | 1 | 3 | 0 |
| U9   | 0 | 0 | 0 | 1 | 0 |
| U10  | 0 | 1 | 1 | 2 | 1 |
| U11  | 0 | 0 | 0 | 1 | 0 |
| U12  | 0 | 0 | 0 | 2 | 0 |
| U13  | 0 | 0 | 0 | 1 | 0 |
| U14  | 0 | 0 | 1 | 2 | 0 |
| U15  | 0 | 0 | 0 | 3 | 0 | 
| AVG  | 0 | 0.13 |  0.4 | 1.86 | 0.13 | 


**Learnability**

The results of the learnability of the Campus Guide application demonstrates that the overall Learnability of the application is high and users find it easy to complete tasks on their own.   
However there is some inconsistencies for some features. The learnability metric was calculated based on the results from the previously scored metrics: Efficiency, Errors, Help requests. Each of the scores are summed and then the average is calculated to measure the learnability of each task. After careful review of the tests performed by **Lookback** and the notes taken while the users where performing different tasks, and as well as the calculations, the results show the following:       

 1. Explore the campus map -> High
 2. Navigate to another building (outdoor) -> High 
 3. Find directions to the next class -> Moderate
 4. Locate a room using indoor directions -> Low
 5. Find nearby outdoor points of interest -> High

The observations suggest that:  
- Outdoor navigation and POI features are intuitive and require minimal learning effort.     
- Indoor navigation features exhibit lower learnability due to unclear UI structure and interaction flow.      
- The two-layer search process for indoor navigation significantly reduces discoverability and increases confusion for first-time users.     


<img width="600" height="371" alt="Difficulty and Learnability _" src="https://github.com/user-attachments/assets/e70dd89b-2839-4a7f-bc86-a3d8a70f76b6" />          


<img width="600" height="371" alt="Difficulty and Learnability" src="https://github.com/user-attachments/assets/e2f9e02d-e622-4864-a90e-f4a279e60d7b" />      

<img width="600" height="371" alt="Learnability Scaled vs  Task" src="https://github.com/user-attachments/assets/75da0232-c03a-4715-a1e3-204224cb527c" />



The score of learnability was calculated with the logic:
- Efficiency Score = Task Time / Max Time   
- Error Score = Task Errors / Max Errors     
- Help Score = Task Help / Max Help     


| Task | Efficiency | Errors | Help Requests | AVG Score (Difficulty) | 
|------|-------------|-----------|------------------| ----------- |
| Explore Campus Map | 0.19 | 0.03 | 0.00 | 0.07 |
| Outdoor Navigation | 0.26 | 0.12 | 0.07 | 0.15 |
| Next Class Navigation | 0.34 | 0.27 | 0.21 | 0.27 |
| Indoor Navigation | 1.00 | 1.00 | 1.00 | 1.00 |
| POI | 0.24 | 0.09 | 0.07 | 0.13 |

The next step of calculations is to measure learnability which is how easy it is to perform a task. The calculated Score from the previous step is the difficulty of the task.  
- Learnability = 1 - Avg Score   
- LearnabilityScaled = L_min + (1 - Avg Score) × (L_max - L_min)  

| Task | Difficulty | Learnability | Learnability Scaled | Level | 
|------| ---------- | ------------ | ------------------- | ------ | 
| Explore Campus Map | 0.07 | 0.93 | 84% | High |
| Outdoor Navigation | 0.15 | 0.85 | 77% | High | 
| Next Class Navigation | 0.27 | 0.73 | 66% | Moderate | 
| Indoor Navigation | 1.00 | 0.00 | 10% | Low | 
| POI | 0.13 | 0.87 | 79% | High | 


**User satisfaction**

This part was evaluated based on the post test google form that was filled by the users. 

 1. Explore the campus map -> 4.8
 2. Navigate to another building (outdoor) -> 4.8
 3. Find directions to the next class -> 3.3
 4. Locate a room using indoor directions -> 2.8
 5. Find nearby outdoor points of interest -> 4.6

The observations suggest that:
- Users expressed high satisfaction with core features such as map exploration and outdoor navigation.  
- Lower satisfaction scores were associated with indoor navigation features.  
- Feedback indicates that usability challenges are primarily related to **UI layout, interaction flow, and feature discoverability**, rather than system functionality.

<img width="1429" height="3400" alt="combined" src="https://github.com/user-attachments/assets/63334a01-28eb-4852-990e-7b9bac988f19" />

--- 
## Actions and Improvements
After evaluating the usability testing, the team decided to improve some layouts regarding the application. These changes are mostly related to the indoor navigation page. 
We added the parts that can be improved during sprint 6 as new issues and planned them to be done as final touch ups to make our app more user-friendly and efficient.     
These changes are crucial for our app usability and efficiency for users to encourage them to actually use the application.  
  
---
**Improvement of indoor search layout**  [issue1](https://github.com/Georges999/soen-390-project-Winter26/issues/281)      

The layout of the indoor navigation is planned through two layer of search, where the user has to search the destination room once and then continue to another page and search for the starting point. This layout increased error rate and cognitive load while users were performing the tasks. 
This issue was found by the increased time taken by a user to find the correct path and the increase in number of questions during performing the task. Questions such as "What happened to the search?", "Why is there two different pages?"        
           

The proposed solution by the team was to remove the first layer and keep only one layer to help with the app flow and user experience.           

**The previous Layout:**

<img width="379" height="802" alt="Screenshot 2026-03-29 at 11 27 10 AM" src="https://github.com/user-attachments/assets/f23ba24d-df3b-42aa-8aa9-985c0078fd11" />     


**The new Layout after changes from usability testing:**       
  


<img width="387" height="802" alt="Screenshot 2026-04-03 at 3 22 53 PM" src="https://github.com/user-attachments/assets/38ba4461-f6fa-401c-b7e6-ced981d148d3" />        


---
**Improving consistency between map icons and instructions** [issue2](https://github.com/Georges999/soen-390-project-Winter26/issues/282)        

The indoor map had apple icon emojis for the amenities on the map. This caused a lot of confusion for the users because the amenities bar shown under the map uses vector icons. This increased the number of questions about the map.  
This issue was found when the users asked "What is this sign on the map?", "Why the icons are not the same on the bar and on the map?" during completing the task of indoor navigation.     
         

The solution proposed by the team for this problem was to change the icon and match them with the ones shown in the amenities bar. This change helped the users to feel less confused while using the map.            


**The old layout:**        

 
<img width="375" height="781" alt="Screenshot 2026-03-29 at 11 27 27 AM" src="https://github.com/user-attachments/assets/d2a95eac-86b6-4637-a506-00da785448ab" />      


**The new Layout after changes from usability testing:**       


<img width="376" height="806" alt="Screenshot 2026-03-29 at 4 59 38 PM" src="https://github.com/user-attachments/assets/f4a10045-f4f4-4791-980b-a2c587bee110" />       

---     

**Improving integration between indoor and outdoor navigation flows** [issue3](https://github.com/Georges999/soen-390-project-Winter26/issues/283)                 
During the usability the team discovered that the flow between outdoor and indoor navigation is not smooth. The layout increased the time a user took to complete an indoor navigation task. The questions that were asked during the usability testing was "Where should I click now?", "How can I switch?", and some other comments regarding "I don't know what to do!". The layout increased the the errors by the user where they would click on the wrong button and couldn't find the correct button to click.      
The proposed solution by the team was to improve the flow and redesign the code. The previous code was not considering any default location for the user or any fall-backs if the user misses a required input. The new design of the code considers fall-backs so if the user decides to complete the task in a non conventional way (not have start point or destination point) the application wouldn't fail.       

This task is considered in the design of the code and its functionalities and not the style (No before and after picture).

---

**Fixing multi-floor navigation behavior and transition guidance**  [issue4](https://github.com/Georges999/soen-390-project-Winter26/issues/284)      

The layout for moving between floor was not clear. There was a separate layout to ask the user which transition method they want to use but it wasn't clear for the user where to click and the buttons for changing the map were not clear and looked like text only. This confused the users and caused extra question "What should I do?", "Where is the next step?", "Is it working?".         
The proposed solution for this was to make the buttons more clear and mark them with step numbers. This would reduce cognitive load and the users can intuitively find the correct path. 

 **The old layout:**      
<img width="372" height="781" alt="Screenshot 2026-03-29 at 11 28 30 AM" src="https://github.com/user-attachments/assets/bf379f70-15af-4df9-972d-4c25471db2b2" />



 **The new Layout after changes from usability testing:**   
<img width="375" height="804" alt="Screenshot 2026-04-03 at 4 50 26 PM" src="https://github.com/user-attachments/assets/a4ecea28-0784-4384-b06d-5bbed3f68653" />

  


---
**Reducing redundant navigation instructions** [issue5](https://github.com/Georges999/soen-390-project-Winter26/issues/285)         
During the usability testing it was observed that the instructions in the indoor section can be redundant at some point and confuse the user with repetitive steps that are not changing. This increases cognitive load and overhead for the user while completing the tasks.    
The issue was found when the user asked "Why are there so many of the same instruction?"     
    

**The old layout:**     

<img width="376" height="780" alt="Screenshot 2026-03-29 at 11 28 13 AM" src="https://github.com/user-attachments/assets/6d08061f-787e-493f-8be0-9c987d54cbb0" />

**The new Layout after changes from usability testing:**     

<img width="370" height="789" alt="Screenshot 2026-03-29 at 10 21 25 PM" src="https://github.com/user-attachments/assets/6375d565-0869-4272-998f-f3b872f24b7d" />     


---
**Improving placement of POI button** [issue6](https://github.com/Georges999/soen-390-project-Winter26/issues/286)         

The POI button was relatively small and it made users confused where to click. They felt confused while looking for the button and they asked "Where can I find this functionality?", "Is the functionality for this task in the app?". This made the flow to be less smooth and cause friction.         
The proposed solution for this problem was to increase the size of the button and a different color so it doesn't blend in with the other parts of the map. This change makes it easier for the user to find the button and not feel confused.     

**The old layout:**     

<img width="363" height="788" alt="Screenshot 2026-03-29 at 11 29 54 AM" src="https://github.com/user-attachments/assets/e35f9f62-b123-4381-aaef-8b9b03cda153" />
 
**The new Layout after changes from usability testing:**     

<img width="383" height="795" alt="Screenshot 2026-04-05 at 12 13 46 AM" src="https://github.com/user-attachments/assets/60ac5be8-786a-46d1-8a40-a5c397007bfd" />


---

These improvements aim to:
- reduce cognitive load  
- improve navigation clarity  
- enhance interaction efficiency  
- increase overall user satisfaction  

Ultimately, these changes are critical to delivering a more intuitive and reliable user experience.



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


***
**Code Quality Metrics (Sprint 4)**

| Metric | Current Value | Target | Status |
|--------|--------------|--------|--------|
| Quality Gate | Passed | Pass | ✅ |
| Security Rating | A | A | ✅ |
| Reliability Rating | A | B | ✅ |
| Maintainability Rating | A | A | ✅ |
| Test Coverage | 85.2% | 80% | ✅ |
| Code Duplication | 1.0% | <5% | ✅ |


***
**Code Quality Metrics (Sprint 5)**

| Metric | Current Value | Target | Status |
|--------|--------------|--------|--------|
| Quality Gate | Passed | Pass | ✅ |
| Security Rating | A | A | ✅ |
| Reliability Rating | A | B | ✅ |
| Maintainability Rating | A | A | ✅ |
| Test Coverage | 90.4% | 80% | ✅ |
| Code Duplication | 0.3% | <5% | ✅ |

***



**Code Quality Metrics (Sprint 6)**

| Metric | Current Value | Target | Status |
|--------|--------------|--------|--------|
| Quality Gate | Passed | Pass | ✅ |
| Security Rating | A | A | ✅ |
| Reliability Rating | A | B | ✅ |
| Maintainability Rating | A | A | ✅ |
| Test Coverage | 92.8% | 80% | ✅ |
| Code Duplication | 0.0% | <5% | ✅ |

***
 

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


***

**SonarQube Analysis Results (Sprint 4)**


**Analysis Date:** March 08, 2026  
**Quality Gate Status:**  Passed

| Metric | Value | Rating |
|--------|-------|--------|
| Security Issues | 0 | A |
| Reliability Issues (Bugs) | 17| A |
| Maintainability Issues (Code Smells) | 59| A |
| Security Hotspots | 1 | A |
| Test Coverage | 85.2 % | - |
| Code Duplications | 1.0% | A |
| Lines of Code Analyzed | 8,500+ | - |
| Files Analyzed | 40 | - |

**Summary**

- **Total Issues Found:** 76(17 bugs + 59 code smells)
- 1 **Security Hotspot** detected.
- **Test Coverage** improved from sprevious sprint up to 85.2% from 76.8%.

***

**SonarQube Analysis Results (Sprint 5)**


**Analysis Date:** March 08, 2026  
**Quality Gate Status:**  Passed

| Metric | Value | Rating |
|--------|-------|--------|
| Security Issues | 0 | A |
| Reliability Issues (Bugs) | 2| A |
| Maintainability Issues (Code Smells) | 38| A |
| Security Hotspots | 0 | A |
| Test Coverage | 90.3 % | - |
| Code Duplications | 0.3% | A |
| Lines of Code Analyzed | 14,000+ | - |
| Files Analyzed | 40 | - |

**Summary** 

- **Total Issues Found:** 40(2 bugs + 38 code smells)
- 0 **Security Hotspots** detected.
- **Test Coverage** improved from sprevious sprint up to 90.3% from 85.2%.

***

**SonarQube Analysis Results (Sprint 6)**


**Analysis Date:** April 04, 2026  
**Quality Gate Status:**  Passed

| Metric | Value | Rating |
|--------|-------|--------|
| Security Issues | 0 | A |
| Reliability Issues (Bugs) | 0| A |
| Maintainability Issues (Code Smells) | 3| A |
| Security Hotspots | 0 | A |
| Test Coverage | 92.8 % | - |
| Code Duplications | 0.0% | A |
| Lines of Code Analyzed | 17,000+ | - |
| Files Analyzed | 68 | - |

**Summary** 

- **Total Issues Found:** 3
- 0 **Security Hotspots** detected.
- **Test Coverage** improved from sprevious sprint up to 92.8% from 90.3%. 


# Analysis and actions

**Issues Summary**

**1. Reliability Issues - Rating: A**
These are coding errors that may lead to unexpected behavior at runtime.

**Common Issues Identified:**
- Unused variables and imports
- Missing null/undefined checks


**Action Plan:**
- **Sprint 6:** Fix remaining reliability issues in secondary components, most issues were prop validation issues, which are simple to fix.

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
- **Sprint 6:** Refactor complex functions identified by SonarQube

---

**3.Test Coverage**

**Action Plan:**
- **Sprint 6:** Keep 90%+ test coverage for quality gate compliance.

---

**Priority Matrix**

| Priority | Issue Type | Count | Target Sprint |
|----------|-----------|-------|---------------|
| High | Test Coverage | 90%+ | Sprint 6 |
| Medium| Code Smells | 38| Ongoing |

---

# Conclusion
The project has **passed the quality gate**, indicating acceptable code quality for the current sprint. However, the following improvements are prioritized:
1) Lower the number of code smells by refactoring.
2) Lower the number of bugs by testing the logic that we missed.

All issues will be tracked in GitHub Issues and addressed in upcoming sprints according to the priority matrix above.

***

# SonarCloud
The SonarCloud report can be found [here](https://sonarcloud.io/project/overview?id=Georges999_soen-390-project-Winter26).


