This section describes the testing strategy and reports for the Campus Guide application, including unit testing, integration testing, acceptance testing, and usability testing.

# Unit Testing
**Overview**

Unit tests verify that individual components and functions work correctly in isolation. We use Jest and React Testing Library for unit testing our React Native components.

**Test Framework**

- **Jest v29.7.0** - JavaScript testing framework
- **React Testing Library v13.3.3** - Testing utilities for React components

**Current Unit Tests**

| Test File | Component Tested | Test Description | Status |
|-----------|------------------|------------------|--------|
| `MapScreen.test.js` | MapScreen | Campus toggle switches map to Loyola coordinates | ✅ Pass |
| `Routing-Integration.test.js` | MapScreen | Walking route polyline renders when coordinates available | ✅ Pass |

**Test Results (Sprint 2)**

Test Suites: 2 passed, 2 total
Tests: 2 passed, 2 total
Time: 1.013 s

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

# US1.1
Links to [AT1.1](https://github.com/Georges999/soen-390-project-Winter26/issues/98)     


![AT1 1-ezgif com-video-to-gif-converter(1)](https://github.com/user-attachments/assets/7758e231-7660-4edb-8045-4b5a3b855143)

Links to [AT1.2](https://github.com/Georges999/soen-390-project-Winter26/issues/99)       

![AT1 2-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/0f19cac7-b389-492e-a3e8-09bfd219c483)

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

# System/End-2-End Tests

***
END-to-END tests will be added in sprint 3, as we couldn't get the Maestro emulator to work during this sprint. User stories were tested using Jest for this sprint, with each unit tests covering a part of each acceptance criteria.

# Metrics

**Code Quality Metrics (Sprint 2)**

| Metric | Current Value | Target | Status |
|--------|--------------|--------|--------|
| Quality Gate | Passed | Pass | ✅ |
| Security Rating | A | A | ✅ |
| Reliability Rating | C | B | ⚠️ |
| Maintainability Rating | A | A | ✅ |
| Test Coverage | 0% | 60% | ❌ |
| Code Duplication | 0% | <5% | ✅ |

**Lines of Code (Sprint 2)**
- **Total Lines:** ~2,500
- **Lines to Cover:** 501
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

**SonarQube Analysis Results (Sprint 2)**

**Analysis Date:** February 5, 2026  
**Quality Gate Status:**  Passed

| Metric | Value | Rating |
|--------|-------|--------|
| Security Issues | 0 | A |
| Reliability Issues (Bugs) | 16 | C |
| Maintainability Issues (Code Smells) | 37 | A |
| Security Hotspots | 3 | E |
| Test Coverage | 0.0% | - |
| Code Duplications | 0.0% | ● |
| Lines of Code Analyzed | 2,500+ | - |
| Files Analyzed | 45 | - |

**Summary**

- **Total Issues Found:** 56 (16 bugs + 37 code smells + 3 security hotspots)
- **No Security Vulnerabilities** detected
- **No Code Duplications** found
- **Test Coverage** needs improvement (currently at 0%)

# Analysis and actions

**Issues Summary**

**1. Reliability Issues (16 Bugs) - Rating: C**
These are coding errors that may lead to unexpected behavior at runtime.

**Common Issues Identified:**
- Unused variables and imports
- Missing null/undefined checks
- Improper error handling in async functions
- Potential race conditions in state updates

**Action Plan:**
- **Sprint 3:** Address critical bugs affecting core navigation features
- **Sprint 4:** Fix remaining reliability issues in secondary components

---

**2. Maintainability Issues (37 Code Smells) - Rating: A**
These are issues that make the code harder to understand and maintain.

**Common Issues Identified:**
- Functions with high cognitive complexity
- Magic numbers without named constants
- Missing JSDoc documentation
- Long functions that should be refactored

**Action Plan:**
- **Ongoing:** Address code smells during regular code reviews
- **Sprint 3-4:** Refactor complex functions identified by SonarQube
- Add documentation to public functions and components

---

**3. Security Hotspots (3) - Rating: E**
These are security-sensitive code areas that require manual review.

**Potential Areas:**
- API key handling in configuration files
- Location data permissions and storage
- External API communication security

**Action Plan:**
- **Immediate:** Review all 3 security hotspots manually
- Ensure API keys are properly secured using environment variables
- Validate all user inputs before processing

---

**4. Test Coverage (0.0%)**
No test coverage data was collected during this analysis.

**Action Plan:**
- **Sprint 3:** Implement unit tests for critical utility functions (`geo.js`, `locationService.js`)
- **Sprint 3:** Add component tests for `MapScreen` and `CampusToggle`
- **Sprint 4:** Achieve minimum 40% test coverage
- **Sprint 5:** Target 60%+ test coverage for quality gate compliance

---

**Priority Matrix**

| Priority | Issue Type | Count | Target Sprint |
|----------|-----------|-------|---------------|
| High | Security Hotspots | 3 | Sprint 3 |
| High | Critical Bugs | ~5 | Sprint 3 |
| Medium | Other Bugs | ~11 | Sprint 3-4 |
| Medium | Test Coverage | 0% → 40% | Sprint 3-4 |
| Low | Code Smells | 37 | Ongoing |

---

# Conclusion
The project has **passed the quality gate**, indicating acceptable code quality for the current sprint. However, the following improvements are prioritized:

1. **Immediate:** Review and address 3 security hotspots
2. **Short-term:** Fix 16 reliability bugs to improve rating from C to B
3. **Medium-term:** Implement test coverage (target: 60%)
4. **Ongoing:** Reduce code smells through refactoring during development

All issues will be tracked in GitHub Issues and addressed in upcoming sprints according to the priority matrix above.

***

# SonarCloud
The SonarCloud report can be found [here](https://sonarcloud.io/project/overview?id=Georges999_soen-390-project-Winter26).


