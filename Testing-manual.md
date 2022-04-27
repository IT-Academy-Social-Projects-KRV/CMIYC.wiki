* Naming of test classes: [NameOfTestingClass][TypeOfTests]Tests - SearchControllerUnitTests
* Naming of methods: [Testing Method]_[Script]_[Expected behavior] - Sum_2Plus5_7Returned()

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