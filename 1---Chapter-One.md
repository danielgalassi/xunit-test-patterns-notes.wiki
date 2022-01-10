## Development Process

By organising the unit tests and functional tests into separate **test suites**, we ensure that we can run just the unit tests or the functional tests if necessary. The unit tests should always pass before we check them in; this is what we mean by the phrase "keep the bar green." To ensure that the unit tests are run frequently, we can include them in the Smoke Tests that are run as part of the Integration Build.

Note: functional tests are called "customer tests" in the book

## Functional Tests

Enumerating the tests before we begin their development is an important step, whether or not we actually automate the tests.
We can automate the tests using _Scripted Tests_ (285) or _Data-Driven Tests_ (288).

Long tests are often _Obscure Tests_ (186) and tend not to provide very good _Defect Localisation_ (22). We can also use well-written _Tests as Documentation_ (23) to identify how the system is supposed to work.

Every test needs a starting point. As part of our testing plan, we take care that each test sets up this starting point, known as the _test fixture_, each time the test is run. This _Fresh Fixture_ (311) helps us avoid _Interacting Tests_ (see _Erratic Test_) (228) by ensuring that tests do not depend on anything they did not set up themselves. We avoid using a _Shared Fixture_ (317), unless it is an _Immutable Shared Fixture_, to avoid starting down the slippery slope to _Erratic Tests_.

If at all possible, we avoid using _Chained Tests_ (454) -- they are just the test smell _Interacting Tests_ in disguise.

## Unit Tests

