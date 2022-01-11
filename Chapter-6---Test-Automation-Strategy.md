## What's Strategic?

Any decision that could ost a large amount of effort to change is strategic.
Common strategic decisions include the following considerations:
* Which kinds of tests to automate?
* Which tools to use to automate them?
* How to manage the test fixture?
* How to ensure that the system is easily tested and how do the tests interact with the SUT?

If you find yourself using a different kind of Test Automation Framework (298), remember that most of what you learn in regard to xUnit may still be applicable.

## Which Kinds of Tests Should We Automate?
Roughly speaking, we can divide tests into the following two categories:
* Functional tests verify the behaviour of the SUT in response to a particular stimulus.
* Cross-functional tests verify various aspects of the system's behaviour that cut across specific functionality.

### Functional Tests
**Functional Tests** verify the directly observable behaviour of a piece of software. The functionality can be business related or related to operational requirements. Most of these requirements can also be expressed as **use cases, features, user stories, or test scenarios**.

#### Unit Tests
Unit tests verify the behaviour of a single component that is a consequence of a design decision. These tests are written by engineers for their own use; they help engineers describe what "done looks like" by summarising the behaviour of the unit in the form of tests.

#### Integration Tests
Integration tests verify groups of components that collectively provide some service.

### Cross-Functional Tests
#### Performance Tests
Performance tests verify various "nonfunctional" requirements of the system These kinds of tests include:
* response time tests
* capacity tests
* stress tests

Warning: the xUnit framework is not particularly well suited to automating performance tests.

#### Usability Tests
Usability tests verify "fitness for purpose" by confirming that real users can use the software application to achieve the stated goals. These tests are very difficult to automate because they require subjective assessment by people.

#### Exploratory Testing
Exploratory testing is a way to determine whether the product is self-consistent.

## The xUnit Sweet Spot
The xUnit family works best when we can organise our tests as a large set of small tests, each of which requires a small test fixture that is relatively easy to set up.
This allows us to create a separate test for each scenario of each object. The test fixture should be managed using a _Fresh Fixture_ (311) strategy by setting up a new _Minimal Fixture_ (302) for each test.

## Which Test Fixture Strategy Do We Use?
Throughout the book, the terms "test fixture" and "fixture" mean "the pre-conditions of the test".
Most often, the _Back Door Setup_ is used with databases or when we need to use a _Mock Object_ (544) or _Test Double_ (522); these concepts are covered in more detail in Chapter 13.

### Major Fixture Strategies
The first and simplest fixture management strategy requires us to define how we will organise the code to build the fixture for each test. Do we put this code in our _Tests_ or factor it into a _Test Utility_ that we call from our _Tests_?

A second strategy involves the use of _Fresh Fixtures_ that, for one reason or another, persist beyond the single _Test_ that uses it. _Persistent Fresh Fixtures_ require explicit code to tear them down at the end of each test.
This requirement brings into play the fixture teardown patterns.

A third strategy involves persistent fixtures that are deliberately reused across many tests. This _Shared Fixture_ strategy is often used to improve the execution speed of tests that use a _Persistent Fresh Fixture_ but comes with a fair amount of baggage. These tests require the use of one of the fixture construction and teardown triggering patterns.

### Transient Fresh Fixtures
In this approach, each test creates a temporary _Fresh Fixture_ as it runs. Because the test fixture visibility is restricted to the one test alone, we ensure that each test is completely independent because it cannot depend, either accidentally or on purpose, on the output of any other tests that use the same fixture.

### Persistent Fresh Fixtures
We are "forced" into this strategy when we are testing components that are tightly coupled to a database or other persistence mechanism.
The key difference between this strategy and the _Transient Fresh Fixtures_ is the need for code to tear down the fixture after each test.

### Shared Fixture Strategies
Many Tests reuse the same instance of a test fixture.
A _Prebuilt Fixture_ can be set up outside the test run, thereby avoiding the entire cost of setting up the fixture as part of the test run.
This strategy is most commonly used with a _Database Sandbox_ (650) that is initialised using a database script; once the fixture is corrupted, it must be reinitialised by rerunning the script.

_Chained Tests_ represent another option for setting up a _Shared Fixture_, one that involves running the tests in a predefined order and letting each test use the previous test's results as its test fixture. Unfortunately, once one test fails, many of the tests that follow will provide erratic results because their pre-conditions have not been satisfied.
