## Obscure Tests
**It is difficult to understand the test at a glance**

Automated tests should serve at least two purposes. First, they should act as documentation of how the system under test (SUT) should behave; we call this _Tests as Documentation_. Second, they should be a self-verifying executable specification. These two goals are often contradictory because the level of detail needed for tests to be executable may make the test so verbose as to be difficult to understand.

### Possible Solutions
When the tests are automated, it is better to have a suite of independent Single-Condition Tests as these provide much better Defect Localization.

Using a Fresh Fixture (page 311) built using In-line Setup (page 408) is the obvious solution for a Mystery Guest. When applied to the file example, this would involve creating the contents of the file as a string within our test so that the contents are visible and then writing them out to the file system [Setup External Resource (page 772) refactoring] or putting it into a file system Test Stub (page 529) as part of the fixture setup. To avoid Irrelevant Information, we may want to hide the details of the construction behind one or more evocatively named Creation Methods (page 415) that append to the file's contents.
If we must use a Shared Fixture or Implicit Setup, we should consider using evocatively named Finder Methods (see Test Utility Method on page 599) to access the objects in the fixture. If we must use external resources such as files, we should put them into a special folder or directory and give them names that make it obvious what kind of data they hold.

