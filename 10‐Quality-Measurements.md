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
•	complexity: Average Cyclomatic Complexity  
<img width="325" height="67" alt="image" src="https://github.com/user-attachments/assets/6e5853a5-7d74-4ea2-b7ae-53f6fe623c8a" />

•	  file with the highest CC 
<img width="975" height="49" alt="image" src="https://github.com/user-attachments/assets/c9d5a483-db71-4114-bd48-3bf46432a2aa" />


<img width="295" height="269" alt="image" src="https://github.com/user-attachments/assets/31bf09f4-b082-4068-be29-27ef0a92be36" />


<img width="297" height="123" alt="image" src="https://github.com/user-attachments/assets/4578bdea-2cc6-4f05-966f-704266babbbf" />

* Security hotspot: we need to refactor the regex to prevent a DOS

* code convention violations: We observed 4 convention violations, mostly due to the use of outdated global JavaScript functions and unnamed arrow functions instead of modern ES2015 standards. These issues will be addressed in the upcoming sprint to reduce most violations where possible.

A link to a SonarCloud report completed at the end of sprint 3, can be found here: 
https://sonarcloud.io/summary/new_code?id=Georges999_soen-390-project-Winter26&branch=main

