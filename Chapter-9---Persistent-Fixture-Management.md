## Managing Persistent Fresh Fixtures
The Fresh Fixture strategy means that each run of each test (348) uses a newly created fixture. The intent is not to reuse the fixture.

## What Makes Fixtures Persistent?
A fixture, fresh or otherwise, can become persistent for one of two reasons. The first reason is that the system is a stateful object and "remembers" how it was used in the past. This scenario most often occurs when the system includes a database.
Some members of the xUnit family provide a mechanism to reload all classes at the beginning of each test run.

## Issues Caused by Persistent Fresh Fixtures
When fixtures are persistent, we may find that subsequent runs of the same test try to recreate a fixture that already exists. Violating unique key constraints in a database is the most common example of this problem. One way to avoid these _Unrepeatable Tests_ is to tear down the fixture at the end of each test; another is to use _Distinct Generated Values_ for identifiers.

## Tearing Down Persistent Fresh Fixtures
Fixture teardown code is purely a matter of good housekeeping.
We should avoid writing teardown code whenever we can.

### Automated Teardown
Hand-coded teardown is associated with two problems: Extra work is required to write the tests, and the teardown code is hard to get right and even harder to test. When the teardown goes wrong, it may lead to _Erratic Tests_ caused by _Resource Leakage_.

An automated teardown mechanism consists of three parts:
1. A well-tested mechanism to iterate over a list of objects that need to be deleted and catch/report any errors it encounters while ensuring that all the deletions are attempted.
2. A dispatching mechanism that invokes the deletion code appropriate to the kind of object to be deleted.
3. A registration mechanism to add newly created objects to the list of objects to be deleted.

### Database Teardown
When our persistent Fresh Fixture has been built entirely in a relational database, we can take advantage of certain features of the database to implement its teardown. _Table Truncation Teardown_ (661) is appropriate only when each Test Runner has its own _Database Sandbox_ (650). A somewhat less drastic approach is to use _Transaction Rollback Teardown_ (668) to undo all changes made within the context of the current test.

## Avoiding the Need for Teardown

### Avoiding Fixture Collisions
We can schedule a periodic cleansing of the persistence mechanism back to a known, minimalistic state.
_Delta Assertions_ work by taking a snapshot of a fixture before the test is run and verifying that the expected differences have appeared after we test the system.
Another option is ensuring that each test generates a different set of fixture objects each time it is run.

###  Avoiding Fixture Persistence
We seem to be going through a lot of trouble to undo the side effects caused by a persistent Fresh Fixture. Wouldn't it be nice if we could avoid all of this work?

One possibility is to replace the persistence mechanism with a _Test Double_ (522) that the test can wipe out at will (for instance, using a _Fake Database_ 551).

## Managing Shared Fixtures
_Managing Shared Fixtures_ has a lot in common with managing Persistent Fresh Fixtures, except that we deliberately choose not to tear the fixture down after every test so that we can reuse it in subsequent tests.

### Triggering Shared Fixture Construction
* If we are happy with the idea of creating the test fixture the first time any test needs it (and not before that), we can use _Lazy Setup_ (435).
* If we need to share the fixture more broadly, we could include a _Fixture Setup Testcase_ at the beginning of the test suite.
* If we need to be able to tear down the test fixture after running a test suite, we must use a fixture management mechanism that tells us when the last test has been run. Several members of the xUnit family support the concept of a setup method that runs just once for the test suite.
  * This _Suite Fixture Setup_ (441) method has a corresponding teardown method that is called when the last test has finished running.
* When we need to share the fixture beyond a single test suite, we can resort to using a _Setup Decorator_ (447) to bracket the running of the suites with the execution of the fixture setup and teardown.
* Externalising it, building the fixture well before the tests are run, that is, to employ a _Prebuilt Fixture_ (429).
  * This approach offers the most options regarding how the test fixture is actually constructed because the fixture setup need not be executed from within xUnit.
