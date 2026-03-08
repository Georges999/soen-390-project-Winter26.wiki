This section tracks code quality metrics collected at the end of each sprint to monitor maintainability, reliability, and technical health of the project.

The following metrics will be measured:
* code size
* duplication
* documentation coverage
* complexity
* technical debt
* security vulnerabilities
* code convention violations

***

## Sprint 1:
For **Sprint 1** , no production code was implemented; therefore, no quality metrics are available for this sprint.



***


## Sprint 2:
* code size: 18k lines total.

* duplication: 0.8%, mostly in some unit tests that require some common setup code.

* documentation coverage: 1.5% comments

* complexity: Average Cyclomatic Complexity observed in most files is around 10, however some unit test files had higher CC > 10.
<img width="1129" height="494" alt="image" src="https://github.com/user-attachments/assets/5e7fbb5f-0df6-417c-8c4c-a4b36ec352f8" />

* technical debt: Our debt is measured around 5h 47min according to the SonarCloud report.
<img width="286" height="249" alt="image" src="https://github.com/user-attachments/assets/e3ac785c-d19c-4d9c-a393-faf53206b1a3" />

* security vulnerabilities: There were 3 observed major security hotspots, these issues are planned to be addressed in the next sprint. However, these issues are minor security issues that just need a simple workaround ( for example refactoring our regex to be safe from DDOS):
<img width="308" height="201" alt="image" src="https://github.com/user-attachments/assets/000acf13-945a-4573-9051-3497958e17bf" />

* code convention violations: We observed 12 convention violations, mostly due to some HTML operations that were mishandled. These issues will be addressed in sprint to reduce most violations where possible.

A link to a SonarCloud report completed at the end of sprint 2, can be found here: 
[Report](https://sonarcloud.io/component_measures?metric=Security&view=list&id=Peter7168_soen-390-project-Winter26)


***


## Sprint 3:
•	code size: 4.2k lines of code total.

•	duplication: 0.6%

•	documentation coverage: 2.5% comments

•	complexity: Average Cyclomatic Complexity : Majority of files had a CC between 5 and 15, some files like MapScreen.js had a much higher CC due to the complex calculations inside.



•       technical debt: Our debt is measured around 3d 1h according to the SonarCloud report.

<img width="295" height="269" alt="image" src="https://github.com/user-attachments/assets/31bf09f4-b082-4068-be29-27ef0a92be36" />


* Security hotspot: we need to refactor the regex to prevent a DOS



<img width="297" height="123" alt="image" src="https://github.com/user-attachments/assets/4578bdea-2cc6-4f05-966f-704266babbbf" />

* code convention violations: We observed 4 convention violations, mostly due to the use of outdated global JavaScript functions and unnamed arrow functions instead of modern ES2015 standards. These issues will be addressed in the upcoming sprint to reduce most violations where possible.

A link to a SonarCloud report completed at the end of sprint 3, can be found here: 
https://sonarcloud.io/summary/new_code?id=Georges999_soen-390-project-Winter26&branch=main

## Sprint 4
Code quality was monitored using **SonarCloud**, this section shows the commits and pull requests in which technical debt, security vulnerabilities, and code convention violations were addressed during sprint 4.
| Category | Pull Request / Commit | Issue Addressed | Motivation |
|----------|----------------------|-----------------|-------------------------|
| Technical Debt | PR [#236](https://github.com/Georges999/soen-390-project-Winter26/pull/236) | Refactored indor navigation logic to replace hardcoded floor data with JSON-based mapping files and refined the system for finding the path | Separating data from logic improves maintainability, scalability, and makes future updates to indoor maps easier to manage |
| Technical Debt | PR [#221](https://github.com/Georges999/soen-390-project-Winter26/pull/221) | Refactored routing strategy implementation and added unit tests for multiple route strategies | Improves modularity and reduces code complexity, making the routing system easier to maintain and extend |
| Code Quality / Maintainability | PR [#220](https://github.com/Georges999/soen-390-project-Winter26/pull/220) | Introduced structured logic to support highlighting rooms in the indoor map view and added supporting tests | Improves readability and maintainability of the indoor navigation UI by isolating room-highlight functionality into dedicated components |
| Code Quality / Reliability | PR [#237](https://github.com/Georges999/soen-390-project-Winter26/pull/237) | Added automated maestro UI tests for key navigation features such as the map viewer and building selector | Automated tests improve reliability and reduce the risk of regressions when modifying core navigation features |

**Security Monitoring:** SonarCloud security Hotspot detected 1 security hotspot requiring manial review.The hotspot is currently marked "To Review" and will be evaluated during future refactoring.