## Scripted Test
_How do we prepare automated tests for our software?_
**We automate the tests by writing test programs.**

Automated tests serve several purposes. They can be used for regression testing software after it has been changed. Tests can help document the behaviour of the software. They can specify the behaviour of the software before it has been written.

## Data-Driven Test
_How do we prepare automated tests for our software? How do we reduce test code duplication?_
**We store all the information needed for each test in a data file and write an interpreter that read the file and executes the tests.**

Note: Data and code are separated, their lifecycles are completely different and the reusability of the process/test code is the key to "using" data for testing.

### How It Works

1. The testing framework retrieves data from the file (or database, or repository) and uses it to set up the test fixture.
2. One or more tests are executed using the retrieved data as arguments.
3. The actual results are compared with the expected results from the file (or database, or repository). If the results don't match, it marks the test as failed; if the SUT throws an exception, it catches the message and marked the test accordingly.
4. The testing framework tears down the fixture.

**Note:** unless a test 'passes' or it's successful... it should be marked as a failed test.

The book describes a series of variations of the Data-Driven Test pattern.

### Variation: Naive xUnit Test Interpreter
When we have a small number of Data-Driven Tests that we wish to run as part of a xUnit-based Scripted Test strategy, the simplest implementation is to write a test method/process containing a loop that reads one set of input data values from the file along with the expected results.

### Variation: Test Suite Object generator
A way to standardise the use of datasets for testing is to have a mechanism to fabricate the same Test Object structure as the built-in mechanism for _Test Discovery_.


## Test Automation Framework
_How do we make it easy to write and run tests written by different people?_
**We use a framework that provides all the mechanisms needed to run the test logic so the test writer needs to provide only the test-specific logic.**

Writing and running automated tests involves several steps, but many of these steps are the same for every test.
Using a _Test Automation Framework_ is a way to minimise the effort of writing _Fully Automated Tests_.

### How It Works?
We build a framework that implements all the mechanisms required to run suites of tests and record the results. These mechanisms include the ability to find individual tests, assemble them into a test suite, execute each test in turn, verify expected outcomes, collect and report any test failures or errors, and clean up when failures or errors do occur.

## Minimal Fixture
_Which fixture strategy should we use?_
**We use the smallest and simplest fixture possible for each test**

Every test needs some kind of test fixture. A key part of understanding a test is understanding the test fixture. Tests are much easier to understand if the fixture is small and simple.

### Implementation Notes
We design a fixture that includes only those objects that are absolutely necessary to express the behaviour that the test verifies.

"If the object is not important to understand the test, it is important NOT to include it in the fixture."

Two forms of "minimisation" can be considered:
* Elimination: if the object isn't necessary to prove something about the behaviour of the SUT, we don't include it at all.
* Simplification: we hide unnecessary attributes of the object when they don't contribute to the understanding of the expected behaviour.

## Standard Fixture
_Which fixture strategy should we use?_
**We reuse the design of the test fixture across many tests**

To execute an automated test, we require a fixture that is well understood and completely deterministic. Designing a custom test fixture for each test requires extra effort. A Standard Fixture offers a way to reuse the same fixture design in several tests without necessarily sharing the same fixture instance.

## Fresh Fixture
_Which fixture strategy should we use?_
**Each test construct its own brand-new test fixture for its own private use**

Every test needs a test fixture. It defines the state of the test environment before the test.
A fixture is considered a Fresh Fixture if we intend to use it a single time.

If we cannot use a Fresh Fixture because it slows the tests down too much, we should consider using an Immutable Shared Fixture before resorting to a Shared Fixture.

## Shared Fixture
_How can we avoid Slow Tests? Which fixture strategy should we use?_
**We reuse the same instance of the test fixture across many tests**

To execute an automated test, we require a test fixture that is well understood and completely deterministic. Setting up a Fresh Fixture can be time-consuming, especially when we are dealing with a complex system state stored in a test database.
We can make our tests run faster by reusing the same fixture for several of many tests.

### How It Works?
The basic concept is pretty simple: We create a Standard Fixture that outlasts the lifetime of a single Test. This approach allows multiple tests to reuse the same test fixture without destroying it and recreating it between tests.

### When to Use It
Regardless of why we use them, _Shared Fixtures_ come with some baggage that we should understand before we head down this path. The major issue with a Shared Fixture is that it can lead to interactions between tests, possibly resulting in _Erratic Tests_ if some tests depend on the outcomes of other tests.
A _Shared Fixture_ will often result in an _Obscure Test_ because the fixture is not constructed inside the test.

**Note:** I disagree with that last statement... When testing datasets or databases, externalising a fixture doesn't seem to be a good idea.

### Variation: Incremental Tests
We may also use _Shared Fixtures_ when we have a long, complex sequence of actions, each of which depends on the previous actions. In unit tests, it may be a sequence of method calls on the same object.
The alternative is to put each distinct action into a separate test that builds upon the actions of a previous test operating on a _Shared Fixture_.
