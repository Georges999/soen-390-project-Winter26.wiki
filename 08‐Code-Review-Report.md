This section documents code review activity for each release. For every release, links to top 5 pull requests that contain the most detailed and constructive review discussions will be presented in this section.

# Release 1

### Sprint 1
No PRs completed during Sprint 1.


### Sprint 2
Going forward in the next sprint, we will focus on making our PRs smaller in size, as in this sprint we compiled a lot of the User Stories in one major Pull Request, and that led to a lot of time spend on reviewing large amounts of code.

[PR for the Main app features](https://github.com/Georges999/soen-390-project-Winter26/pull/45), [PR for tests](https://github.com/Georges999/soen-390-project-Winter26/pull/42), [PR for map improvements](https://github.com/Georges999/soen-390-project-Winter26/pull/81).


***

# Release 2 

| Pull Request | Description / Feature | Issues Discussed During Review | Resolution |
|---------------|----------------------|--------------------------------|------------|
| PR [#219](https://github.com/Georges999/soen-390-project-Winter26/pull/219) | Indoor navigation pathfinding using Djikstra and A* | PR was extremely large and difficult to review. Reviewers requested removing unrelated file changes and reducing diff size to make the review manageable. | Author cleaned the PR by removing unnecessary changes, resolving merge conflicts, and focusing the diff only on the pathfinding implementation. |
| PR [#217](https://github.com/Georges999/soen-390-project-Winter26/pull/217) | Indoor map UI and floor plan rendering | Revieweres suggested separating floor-selection logic into smaller components and replacing emoji POI icons with vector icons for consistency. Concerns were also raised about future routing overlays on PNG maps. | Author refactored parts of the UI code, removed unused imports/constants, and replaced emoji icons with vector icons to improve UI consistency. |
| PR [#188](https://github.com/Georges999/soen-390-project-Winter26/pull/188) | Burndown chart automation pipeline | Review discussion about workflow robustness: ensuring artifact generation steps do not produce incomplete outputs if one step fails | Author clarified workflow design and maintained logic that ensures the dataset is committed even if visualization generation fails. |
| PR [#221](https://github.com/Georges999/soen-390-project-Winter26/pull/221) | Routing strategy refactor | Review focused on correctness of the routing strategy pattern implementation and unit tests. Ensuring each routing mode returned the correct strategy. | Unit tests were validated and routing logic modularized using the strategy pattern for maintainability. | 
| PR [#220](https://github.com/Georges999/soen-390-project-Winter26/pull/220) | Implement Room Highlight logic on IndoorMap | During the review, discussions focused on the code structure and maintainability of the indoor navigation implementation. Reviewers examined the organization of the routing logic and suggested improving readability by separating responsibilities across smaller modules. Potential risks related to complex logic and long functions were highlighted. | The author updated the implementation by cleaning up the structure of the affected files and improving code organization to make the routing logic easier ti maintain and extend. After these improvements were addressed, the pull request was approved and merged. |









### Sprint 3

[Fix: Map shows route when opening directions from Calendar or Next Class](https://github.com/Georges999/soen-390-project-Winter26/pull/184)

[extracted useEffects and design pattern from MapScreen
](https://github.com/Georges999/soen-390-project-Winter26/pull/115)

[Ci pipeline changes](https://github.com/Georges999/soen-390-project-Winter26/pull/110)

[UI tests](https://github.com/Georges999/soen-390-project-Winter26/pull/116)

[PR for the Google Calendar Authentication Integration](https://github.com/Georges999/soen-390-project-Winter26/pull/112)




# Release 3  

| Pull Request | Description / Feature | Issues Discussed During Review | Resolution |
|---------------|----------------------|--------------------------------|------------|
|PR [#](url) | | | |
|PR [#](url) | | | |
|PR [#](url) | | | |
|PR [#](url) | | | |
|PR [#](url) | | | |