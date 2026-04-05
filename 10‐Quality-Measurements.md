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


***


## Sprint 4:
<img width="1378" height="508" alt="image" src="https://github.com/user-attachments/assets/0fe41dde-827b-4688-8d6d-21b4dc9350bb" />

•	code size: 6.8k lines of code total.

•	duplication: 1.0%

•	documentation coverage: 2.5% comments

•	complexity: Average Cyclomatic Complexity : Majority of files had a CC between 5 and 15, some files like MapScreen.js and Indoor floor plans files had a much higher CC due to the complex calculations inside.



•       technical debt: Our debt is measured around 2h 49min according to the SonarCloud report, and we were able to reduce this debt from 3d previously by addressing the Maintainability and Reliability issues in this [PR](https://github.com/Georges999/soen-390-project-Winter26/pull/204),  and by reviewing the remaining outstanding issues, and addressing the accepted issues, or any false-positives. (Related issues: [Reliability](https://github.com/Georges999/soen-390-project-Winter26/issues/205), [Maintainability](https://github.com/Georges999/soen-390-project-Winter26/issues/207)

<img width="297" height="305" alt="image" src="https://github.com/user-attachments/assets/1e603fac-46af-4a9d-9d8c-9649f695692f" />


* Security hotspot: There is currently 1 outstanding security hotspot related to DOS, this issue is planned to be addressed in sprint 5.



<img width="297" height="123" alt="image" src="https://github.com/user-attachments/assets/4578bdea-2cc6-4f05-966f-704266babbbf" />

* code convention violations: We observed 37 convention violations, due to objects missing in props validation. These issues are simple, and will be addressed in the upcoming sprint to reduce most violations where possible.

A link to a SonarCloud report completed at the end of sprint 4, can be found here: 
https://sonarcloud.io/summary/new_code?id=Georges999_soen-390-project-Winter26&branch=main




***


## Sprint 5:
<img width="1374" height="537" alt="image" src="https://github.com/user-attachments/assets/346e1b2c-a382-4f6b-8df9-686d1a715266" />

•	code size: 14k lines of code total.

•	duplication: 0.3%

•	documentation coverage: 2.1% comments

•	complexity: Average Cyclomatic Complexity : Majority of files had a CC between 5 and 15, some files like MapScreen.js and Indoor floor plans files had a much higher CC due to the complex calculations inside.



•       technical debt: Our debt is measured around 4h 47min according to the SonarCloud report, and we were able to reduce this debt  by addressing the Maintainability and Reliability issues in this [PR](https://github.com/Georges999/soen-390-project-Winter26/pull/299),  and by reviewing the remaining outstanding issues, and addressing the accepted issues, or any false-positives. (Related issues: [Reliability](https://github.com/Georges999/soen-390-project-Winter26/issues/290), [Maintainability](https://github.com/Georges999/soen-390-project-Winter26/issues/289)

<img width="305" height="304" alt="image" src="https://github.com/user-attachments/assets/4fe4c1c4-93b5-4d91-b42a-860c1bfca201" />

* Security hotspot: There is currently no outstanding security hotspots. The previous security hotspot of DOS regex was reviewed and addressed in this sprint.



* code convention violations: We observed 38 convention violations. These issues are simple, and will be addressed in the upcoming sprint to reduce most violations where possible.

A link to a SonarCloud report completed at the end of sprint 5, can be found here: 
https://sonarcloud.io/summary/new_code?id=Georges999_soen-390-project-Winter26&branch=main




***


## Sprint 6:
<img width="768" height="236" alt="Screenshot 2026-04-04 at 10 25 02 PM" src="https://github.com/user-attachments/assets/dd2be08d-7523-4e30-94bf-6d9630db33b7" />

•	code size: 17k lines of code total.

•	duplication: 0.0%

•	documentation coverage: 3.5% comments

•	complexity: Average Cyclomatic Complexity : Majority of files had a CC between 5 and 15, some files like MapScreen.js and Indoor floor plans files had a much higher CC due to the complex calculations inside, which is what brought up our CC in SonarQube.



•       technical debt: Our debt is measured around 1h 5min according to the SonarCloud report, and we were able to reduce this debt by addressing the Maintainability and Reliability issues in these pull requests: [PR](https://github.com/Georges999/soen-390-project-Winter26/pull/342),[PR](https://github.com/Georges999/soen-390-project-Winter26/pull/310),[PR](https://github.com/Georges999/soen-390-project-Winter26/pull/311),  and by reviewing the remaining outstanding issues, and addressing the accepted issues, or any false-positives. (Related issues: [Reliability](https://github.com/Georges999/soen-390-project-Winter26/issues/309), [Maintainability](https://github.com/Georges999/soen-390-project-Winter26/issues/312)

<img width="182" height="219" alt="Screenshot 2026-04-04 at 10 28 46 PM" src="https://github.com/user-attachments/assets/1055a2e2-d99d-49f8-a73e-51094a5435cd" />

* Security hotspot: There is currently no outstanding security hotspots. 


* code convention violations: There are no code convention violations.

A link to a SonarCloud report completed at the end of sprint 6, can be found here: 
https://sonarcloud.io/summary/new_code?id=Georges999_soen-390-project-Winter26&branch=main
