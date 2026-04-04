# Bug Report Process

When submitting a bug, make sure the report includes all relevant details (steps to reproduce, expected behavior, actual behavior, and screenshots or logs if available).

--- 

# Bug Handling Approaches

Bugs can be handled in three different ways depending on their impact and urgency.

_**1. Fix now**_

This is for bugs that significantly impact the application.

Examples:
- The application crashes or stops working
- A critical feature cannot be used
- The issue disrupts the user experience

Action:
- Add the bug to the current sprint
- Assign a developer immediately
- Prioritize fixing it as soon as possible
- Mark the issue as **fixnow**

---

_**2. Fix later**_

Use this for bugs that do not critically affect functionality.

Examples:
- Minor UI inconsistencies
- Small usability issues
- Issues that do not block user tasks

Action:
- Add the bug to the backlog
- Schedule it for a future sprint
- Mark the issue as **fixlater**

---

_**3. Won’t Fix**_

Some issues may not be addressed due to low impact or project decisions.

Examples:
- The behavior is acceptable under current requirements
- Fixing it provides little value compared to the effort
- The related feature will be replaced or removed

Action:
- Document the issue
- Mark the issue as **wontfix**

# Sprint Bug Summary

## Sprint 1
No bugs were reported during this sprint. The work primarily focused on project setup and planning, with no feature implementations.

## Sprint 2
One bug was identified during a pull request review.

- **Issue:** Map route did not display the correct path.
- **Resolution:** The issue was fixed before the pull request was merged.

## Sprint 3
No functional bugs were reported. However, some issues related to CI pipelines and SonarCloud were encountered.

Examples:
- **UI Test**
- **Add Google Calendar OAuth Integration (Tasks [82](https://github.com/Georges999/soen-390-project-Winter26/issues/82),[83](https://github.com/Georges999/soen-390-project-Winter26/issues/83), [85](https://github.com/Georges999/soen-390-project-Winter26/issues/85))**

These issues were addressed within their respective pull requests and resolved before merging.

## Sprint 4

**Bug 1 – Invalid Building Bug**
- **Issue:** Refer to GitHub Issue [#216](https://github.com/Georges999/soen-390-project-Winter26/issues/216)
- **Description:** The system does not validate building names, allowing users to search for buildings that do not exist without receiving any feedback.  
- **Strategy:** Fix Later  
- **Status:** closed

**Bug 2 - UI Overflow Bug**
- **Issue:** Refer to GitHub Issue [#260](https://github.com/Georges999/soen-390-project-Winter26/issues/260)
- **Description:** When viewing indoor maps, the amenities bar is clipped on both sides of the screen, causing some icons and labels to be partially hidden.  
- **Strategy:** Fix Later  
- **Status:** Closed

**Bug 3 – Calendar Authentication Bug**
- **Issue:** Refer to GitHub issue [#266](https://github.com/Georges999/soen-390-project-Winter26/issues/266)
- **Description:** When attempting to connect a calendar, the authentication process fails with an “Access Blocked” error when running the app through Expo Go. This prevents users from completing the calendar connection.  
- **Strategy:** Fix Later  
- **Status:** Closed

**Bug 4 – Room Highlight Persistence Bug**
- **Issue:** Refer to GitHub issue [#267](https://github.com/Georges999/soen-390-project-Winter26/issues/267)
- **Description:** When a room is selected in the Indoor Maps view, the highlight persists when switching floors within the same building. However, the highlight disappears when switching to a different building or campus, resulting in inconsistent selection behavior.  
- **Strategy:** Fix Later  
- **Status:** closed


## Sprint 5

Bug 2 and Bug 3 from **Sprint 4** were fixed in this sprint by Ahmed Eskaff and Ana Rostam

**Bug 5 – Room Tap Not Working**
- **Issue:** Refer to GitHub issue [#275](https://github.com/Georges999/soen-390-project-Winter26/issues/275)
- **Description:** In the Indoor Maps feature, tapping a room does not work on the first interaction unless "Get Directions" is selected first and the user is navigated to a different page.
- **Strategy:** Fix Later
- **Status:** closed

**Bug 6 – Cannot unselect room**
- **Issue:** Refer to GitHub issue [#291](https://github.com/Georges999/soen-390-project-Winter26/issues/291)
- **Description:** In the Indoor Maps feature, at first when a user selects a room, they cannot unselect it unless they switch to a different page/view then it is unselected by default. So there is no accurate way to delete one's choice.
- **Strategy:** Fix Later
- **Status:** closed

**Bug 7 – No Default Location for Indoor Navigation**
- **Issue:** Refer to GitHub issue [#293](https://github.com/Georges999/soen-390-project-Winter26/issues/293)
- **Description:** In the Indoor Maps feature, when a user opens Indoor Navigation and selects a room, no default start location is provided and the user is given no guidance on setting one.
- **Strategy:** Fix Later
- **Status:** closed

**Bug 8 – No Room Dropdown During Active Indoor Navigation**
- **Issue:** Refer to GitHub issue [#295](https://github.com/Georges999/soen-390-project-Winter26/issues/295)
- **Description:** In the Indoor Maps feature, when a user is in an active indoor navigation session and searches for a different room, no dropdown with room options appears, making it impossible to change the destination without exiting navigation.
- **Strategy:** Fix Later
- **Status:** closed

**Bug 9 – Walking Button Overlaps Room Search Dropdown**
- **Issue:** Refer to GitHub issue [#296](https://github.com/Georges999/soen-390-project-Winter26/issues/296)
- **Description:** In the Indoor Directions view, the "Walking" mode button overlaps the room search dropdown, obscuring some results and making them hard to select.
- **Strategy:** Fix Now
- **Status:** closed

**Bug 10 – POI Panel Overlaps Directions Panel**
- **Issue:** Refer to GitHub issue [#297](https://github.com/Georges999/soen-390-project-Winter26/issues/297)
- **Description:** In the Map view, when the directions panel is open and the user taps the POI button, the Outdoor POIs panel renders on top of the directions panel, causing both to overlap simultaneously.
- **Strategy:** Fix Later
- **Status:** closed

**Bug 11 – Sunday Missing from Calendar Week View**
- **Issue:** Refer to GitHub issue [#298](https://github.com/Georges999/soen-390-project-Winter26/issues/298)
- **Description:** In the Calendar view, Sunday is not rendered in the week day strip, leaving users unable to view or select events scheduled on Sundays.
- **Strategy:** Fix Later
- **Status:** closed

## Sprint 6

**Bug 12 – POI Button Too Large, Needs to Be Rearranged**
- **Issue:** Refer to GitHub issue [#300](https://github.com/Georges999/soen-390-project-Winter26/issues/300)
- **Description:** The POI info button is too large and takes up too much of the screen, and the background of the POI panel is not well fitted, needing rearranging.
- **Strategy:** Fix Now
- **Status:** Closed

**Bug 13 – App Crash Due to POI Category Selection**
- **Issue:** Refer to GitHub issue [#302](https://github.com/Georges999/soen-390-project-Winter26/issues/302)
- **Description:** After selecting a POI category, picking a place, and opening the POI panel while directions are active, tapping a category inside the panel causes the app to crash.
- **Strategy:** Fix Now
- **Status:** Closed

**Bug 14 – Indoor Interchange Switch Covers the Clear Button**
- **Issue:** Refer to GitHub issue [#307](https://github.com/Georges999/soen-390-project-Winter26/issues/307)
- **Description:** In the Indoor navigation view, the start and end room swap button overlaps and covers the bottom clear button, making it inaccessible.
- **Strategy:** Fix Now
- **Status:** Closed

