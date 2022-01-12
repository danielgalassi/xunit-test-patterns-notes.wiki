This chapter introduces the xUnit terminology used throughout the book and explains how the xUnit framework operates beneath the covers and why it was built that way. It can help the designer of a new _Test Automation Framework_ (298) understand how to port xUnit.

By using a programming language with which the developers are familiar, less effort is required to learn how to automate _[Fully Automated Tests](https://github.com/danielgalassi/xunit-test-patterns-notes/wiki/Chapter-3---Goals-of-Test-Automation#goal-fully-automated-tests)_.

## Common Features
All members of the xUnit family implement a basic set of features. They all provide a way to perform the following tasks:
* Specify a test
* Specify the expected result for the test in the form of calls to Assertion methods.
* Aggregate the tests into test suites that can be run as a single operation.
* Run one or more tests to get a report on the results of a test run.

Because many members of the xUnit family support _Test Method Discovery_ (393), we do not have to use _Test Enumeration_ (399) in these members to manually add each test we want to run to a test suite. Some members also support some form of _Test Selection_ (403) to run subsets of test methods based on some criteria.

## The Bare Minimum
Here is the bare minimum we need to understand about how xUnit operates:
* How we define tests (373)
* How we can build up arbitrary Suites of Suites (suites of test suites) (387)
* How we run tests
* How we interpret the test results

### Defining Tests
Each test implements a single _Four-Phase Test_ (358) by following these steps:
* Setting up a test fixture
* Running the test
* Verifying that the expected outcome has occurred using calls to Assertion methods
* Tearing down the test fixture

The most common types of tests are the _Simple Success Test_ which verifies that the system has behaved correctly with valid inputs and the _Expected Exception Test_ which verifies that the system raises an exception when used incorrectly.

## What's a Fixture?
The **test fixture** is everything we need to have in place to test the system.

### Defining Suites of Tests
Most Test Runners "automagically" construct a test suite containing all of the tests. Sometimes we want to run all the tests for an entire application; at other times we want to run just those tests that focus on a specific subset of the functionality. Some members of the xUnit family implement _Test Discovery_ features in which the Test Runner finds the test suites by searching either the file system or an executable for test suites.
If we do not have this capability, we need to use _Test Suite Enumeration_, in which we define the overall test suite for the entire system as an aggregate of several smaller test suites.

### Running Tests
Tests are run by using a Test Runner.

### Test Results
The main reason for running automated tests is to determine the results. For the results to be meaningful, we need a standard way to describe them.

"No news is good news", focussing on the test failures rather than inspecting a bunch of passing tests as they roll by.
There should be no need to examine any output when a _[Self-Checking Test](https://github.com/danielgalassi/xunit-test-patterns-notes/wiki/Chapter-3---Goals-of-Test-Automation#goal-self-checking-test)_ passes.