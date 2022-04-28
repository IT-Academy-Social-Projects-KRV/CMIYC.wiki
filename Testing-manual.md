* Naming of test classes: [NameOfTestingClass][TypeOfTests]Tests - SearchControllerUnitTests
* Naming of methods: [Testing Method]_[Script]_[Expected behavior] - Sum_2Plus5_7Returned()
* watch code coverage - https://github.com/IT-Academy-Social-Projects-KRV/CMIYC/discussions/223

## JUnit 5
* Main annotations - https://junit.org/junit5/docs/current/user-guide/#writing-tests-annotations
* Assertions - https://howtodoinjava.com/junit5/junit-5-assertions-examples/
* Assumptions - https://howtodoinjava.com/junit5/junit-5-assumptions-examples/

Tutorials:
* Spring - https://spring.io/guides/gs/testing-web/
* Habr - https://habr.com/ru/post/590607/
* Mockito - https://www.javatpoint.com/methods-of-mockito

## Unit testing
Main rules:
* Test result not condition
* Test one thing at a time
* Isolated -  tests are self-contained, can be run in isolation (have no dependencies on external factors such as the file system or database).
* Relevant - the time to write a unit test should not significantly exceed the time to write the code under test.

You should do testing for:
* Complex code without dependencies
* Not very complex code with dependencies

## Integration testing
Test how your module works with other modules. You should start other modules to test this.

Strategies:
* "Big bang" - all modules are combined together, and then they are tested at once. Big risk of missing errors with a lot of modules .
* "Incremental" -  only a few separate modules that are logically closely related to each other. Separate program into several modular "bundles".

## Test tokens:
User admin:
eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCIsImtpZCI6ImtleS1pZCJ9.eyJ1c2VyX25hbWUiOiJhZG1pbl91QGdtYWlsLmNvbSIsInNjb3BlIjoiYWRtaW5fdXNlciIsImZ1bGxOYW1lIjoiQWRtaW4gVXNlciIsImV4cCI6MTY4MjE2NzMwNCwiYXV0aG9yaXRpZXMiOlsiYWRtaW5fdXNlciJdLCJqdGkiOiI2YjU0ZGQ5Ny1lMDkyLTQ2ZTUtYmU0Mi1lYWUyYjdjOTI0ZjEiLCJlbWFpbCI6ImFkbWluX3VAZ21haWwuY29tIiwiY2xpZW50X2lkIjoiY2xpZW50LXVpIn0.fJYnf5c0LEJdQ99-q1cNU2qrhnS-sjLoW9an0-reUCYQh9Nuhp87TlehWWL5ip6CfHsGz9WBCBnceCUvZ_vKseJXYV9C6Yd14Hy7jTdV8P4Cy8GYmwrCAKQMGR2RNV4oNDP47E-xegDZ4u_SVLyDoCne9LCFt_6FWPmWdQnKvPG02ITOejl5ugEIRezV9hnjpdS_BqkWix0yO5ZIDEaAKS_MA24myTxcuev-pWMF4zpDVuxdXyS7sVyrnShyNLOeePHiegBSCs8GcqcHYMbZ20Sg8q6ODwcAD8g6oWlYy9X68vD1XPnXdnas-2oXpr0rbBw4-piVgQ7WZjeA5seiIw


Schema admin:
eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCIsImtpZCI6ImtleS1pZCJ9.eyJ1c2VyX25hbWUiOiJhZG1pbl9zQGdtYWlsLmNvbSIsInNjb3BlIjoiYWRtaW5fc2NoZW1hIiwiZnVsbE5hbWUiOiJBZG1pbiBTY2hlbWEiLCJleHAiOjE2ODIxNjczNDMsImF1dGhvcml0aWVzIjpbImFkbWluX3NjaGVtYSJdLCJqdGkiOiIzZmU4M2MyNS1hMjk5LTRjMTctYWQ0Ny0wNmVjZDgxODA2ODQiLCJlbWFpbCI6ImFkbWluX3NAZ21haWwuY29tIiwiY2xpZW50X2lkIjoiY2xpZW50LXVpIn0.N93Fkrzs5sGht-bt5Be4nrF3KAE1KG981pYkOEWcDWIMcAO-uxaJBXSI1nUxL4f9ICkjN75uMaVDdItod4FDARQrITsIwx5fbLsjW09cxJhUesgQ8g3w61ddIQDZtKBx_VTtzi2MtJF29a7t_v8wWIzNNEh6Z09kDhqstgpYRaIWtoe1vmT44HgfX68B7fGTXTfoQHDBx-RLZ5CPfhp4F2zGI1Oub8G8liQ6fc-UCQtpAt9WHjqSufbfgbihSrmQDfpWfnLi6mSeYxV--P7bPJKYRCa1zKg2q5Thb0ItyoM3TY_HGeognIqJlFRKwvU6985VmYcIGd_EW8M4hdmuHA


User:
eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCIsImtpZCI6ImtleS1pZCJ9.eyJ1c2VyX25hbWUiOiJ1c2VyQGdtYWlsLmNvbSIsInNjb3BlIjoidXNlciIsImZ1bGxOYW1lIjoiVXNlciBGb28iLCJleHAiOjE2ODIxNjczNTksImF1dGhvcml0aWVzIjpbInVzZXIiXSwianRpIjoiYzFjNjg3NGItOTdmMi00NDVkLWJkYzUtMzFkZGIxNTU1MDM0IiwiZW1haWwiOiJ1c2VyQGdtYWlsLmNvbSIsImNsaWVudF9pZCI6ImNsaWVudC11aSJ9.V9sCrn8jCXoGLHtFUFjX_SauhDCKYxR0q57hWtNxJex_S9zUb10ZbVXTlLbI3ws2e-xZoJ33xnRBemLYvd9LJDIUQDf1-446wTkvFnCvzQjEtCIv3QTnrk0Jks1hz5n8U5NCwsoOwS9V6TCyvfjr4IGVXWsqSYlYYKCjiFXVODTLb2_UtqNUANayxFBQt-VG_qEGmABhmjeYvwTEoBjFwDg_kvdFhVU6oVVpIkFXQKj0r1REX8D23vlXbuVKI7P90CISigX6Y4QN11lMBLUWlD-nEQluUZnt7OLcNB0KAQt_NrFh-1OJxzB_T36cLy-GKWSkbHV4GI8tO9OcHhChuw