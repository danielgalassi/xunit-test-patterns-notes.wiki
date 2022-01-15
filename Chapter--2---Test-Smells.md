# A Catalog of Smells

## Project Smells
Project smells are symptoms that something has gone wrong on the project.
The manager may become worried if the build fails too frequently, and especially if it takes more than a few minutes to fix the build.

## Behaviour Smells
Behaviour smells are encountered when we compile or run tests.
The most common behaviour smell is _Fragile Tests_. It arises when tests that once passed begin failing for some reason.

The root causes of _Fragile Tests_ can be classified into four broad categories:
* Interface sensitivity occurs when tests are broken by changes to the test programming API or the user interface used to automate the tests.
* Behaviour sensitivity occurs when tests are broken by changes to the behaviour of the SUT.
* Data sensitivity occurs when tests are broken by changes to the data already in the SUT. Data sensitivity is a special case of Context sensitivity where the context in question is a database.
* Context sensitivity occurs when tests are broken by differences in the environment surrounding the SUT.

_Data Sensitivity_ and _Context Sensitivity_ are examples of a special kind of _Fragile Test_, known as _Fragile Fixture_, in which changes to a commonly used test fixture cause multiple existing tests to fail. This scenario increases the cost of extending the _Standard Fixture_ (305) to support new tests and, in turn, discourages good test coverage.

_Assertion Roulette_ (224) can make it difficult to determine how and why tests failed during the integration build because the failure log does not include sufficient information to clearly identify which assertion failed.

These _Erratic Tests_ (228) are both very annoying and time-consuming to fix, because they have numerous possible causes.
A few causes are listed here:
* _Interacting Tests_ arise when several tests use a _[Shared Fixture](https://github.com/danielgalassi/xunit-test-patterns-notes/wiki/Chapter-18---Test-Strategy-Patterns#shared-fixture)_. They make it hard to run tests individually or to run several test suites as part of a larger _Suite of Suites_ (387).
* _Test Run Wars_ occur when several _Test Runners_ (377) run tests against a _Shared Fixture_ at the same time.
* _Unrepeatable Tests_ provide a different result between the first and subsequent *test runs*. They may force the test automated to perform a _Manual Intervention_ (250) between test runs.

## Code Smells
Sometimes it becomes difficult to tell what the test is trying to do, because it does not _Communicate Intent_ (41). This ambiguity increases the cost of test maintenance and can lead to _Buggy Tests_ when a *test maintainer* makes the wrong change to the test.
As testing needs emerge, it is important that the test automated factor out commonly used sequences of statements into _Test Utility Methods_ (599) that can be reused by various _Tests_ (348). _Test Code Duplication_ reduces the maintenance cost of tests in several ways.
