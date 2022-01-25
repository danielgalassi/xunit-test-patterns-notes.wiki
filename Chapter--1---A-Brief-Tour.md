## Development Process

By organising the unit tests and functional tests into separate **test suites**, we ensure that we can run just the unit tests or the functional tests if necessary. The unit tests should always pass before we check them in; this is what we mean by the phrase "keep the bar green." To ensure that the unit tests are run frequently, we can include them in the Smoke Tests that are run as part of the Integration Build.

Note: functional tests are called "customer tests" in the book

## Functional Tests

Enumerating the tests before we begin their development is an important step, whether or not we actually automate the tests.
We can automate the tests using _[Scripted Tests](https://github.com/danielgalassi/xunit-test-patterns-notes/wiki/Chapter-18---Test-Strategy-Patterns#scripted-test)_ or _[Data-Driven Tests](https://github.com/danielgalassi/xunit-test-patterns-notes/wiki/Chapter-18---Test-Strategy-Patterns#data-driven-test)_.

Long tests are often _Obscure Tests_ (186) and tend not to provide very good _[Defect Localisation](https://github.com/danielgalassi/xunit-test-patterns-notes/wiki/Chapter-3---Goals-of-Test-Automation#goal-defect-localisation)_. We can also use well-written _Tests as Documentation_ to identify how the system is supposed to work.

Every test needs a starting point. As part of our testing plan, we take care that each test sets up this starting point, known as the _test fixture_, each time the test is run. This _[Fresh Fixture](https://github.com/danielgalassi/xunit-test-patterns-notes/wiki/Chapter-18---Test-Strategy-Patterns#fresh-fixture)_ helps us avoid _Interacting Tests_ (see _Erratic Test_) (228) by ensuring that tests do not depend on anything they did not set up themselves. We avoid using a _[Shared Fixture](https://github.com/danielgalassi/xunit-test-patterns-notes/wiki/Chapter-18---Test-Strategy-Patterns#shared-fixture)_, unless it is an _Immutable Shared Fixture_, to avoid starting down the slippery slope to _Erratic Tests_.

If at all possible, we avoid using _Chained Tests_ (454) -- they are just the test smell _Interacting Tests_ in disguise.

## Unit Tests

For our unit tests to be effective, each one should be a _[Fully Automated Test](https://github.com/danielgalassi/xunit-test-patterns-notes/wiki/Chapter-3---Goals-of-Test-Automation#goal-self-checking-test)_ that does a **round-trip test** against a class through its public interface. Each test is a _Single-Condition Test_ (45). We should also write our tests so that each part of the _Four-Phase Test_ (358) is easily recognisable.

We use a _Fresh Fixture_ strategy so that we do not have to worry about _Interacting Tests_ or **fixture teardown**.

Each _Test_ (Test Method in the book) can use _Delegated Setup_ (411) to build a _Minimal Fixture_ (302) that makes the tests easily understood by calling well-named _Creation Methods_ (415) to build the objects required for each test fixture.

To make the tests self-checking, we express the expected outcome of each test as one or more _Expected Objects_ (_State Verification_ 462) and compare them with the actual objects returned by the **system under test** using the built-in _Equality Assertions_ (362) or _Custom Assertions_ (474) that implement our own **test-specific equality**.