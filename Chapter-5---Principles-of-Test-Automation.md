## The Principles
The Test Automation Manifesto ([here](https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.454.4170&rep=rep1&type=pdf)) is a list of the qualities the authors would like to see in a test, not a set of patterns that can be directly applied.

### Principle: Write the Tests First
Test-driven development is an acquired habit.
There are two major arguments in favour of doing TDD:
1. The unit tests save us a lot of debugging effort -- an effort that often fully offsets the cost of automating the tests.
2. Writing the tests before we write the code forces to code to be designed for testability. We don't need to think about testability as a separate design condition; it just happens because we have written tests.

### Principle: Communicate Intent
_Fully Automated Tests_, especially _Scripted Tests_ (285), are programs. They need to implement whatever detailed logic is required to put the SUT into the appropriate starting state and to verify that the expected outcome has occurred. Tests that contain a lot of code or _Conditional Test Logic_ (200) are usually _Obscure Tests_ (186).

Tests can be made easier to understand and maintain if we _Communicate Intent_. We can do so by calling Tests with Intent-Revealing Names to set up our test fixture and to verify that the expected outcome has been realised. An Intent-Revealing Name describes the goal they would seek to fulfil, not the mechanism or algorithm used to fulfil it (the what, not the how).

### Principle: Don't Modify the SUT
(not too applicable to data)
Effective testing often requires us to replace a part of the application with a _Test Double_ or override part of the behaviour using a _Test-Specific Subclass_ (579). This may be because we need to gain control over its indirect inputs or because we need to perform _Behaviour Verification_ by intercepting its **indirect outputs**.
Modifying the SUT is a dangerous thing whether we are putting in _Test Hooks_ (709), overriding behaviour in a _Test-Specific Subclass_, or replacing a dependency with a _Test Double_.
We need to ensure that we are testing the software in a configuration that is truly representative of how it will be used in production.

### Principle: Keep Tests Independent
If tests are interdependent and (even worse) order dependent, we will deprive ourselves of the useful feedback that individual test failures provide.
An _Independent Test_ can be run by itself. It sets up its own _Fresh Fixture_ (311) to put the SUT into a state that lets it verify the behaviour it is testing. Tests that build a _Fresh Fixture_ are much more likely to be independent than tests that use a _Shared Fixture_ (317).

### Principle: Isolate the SUT
When our software depends on other software that may change over time, our tests may suddenly start failing because the behaviour of the other software has changed. This problem, which is called _Context Sensitivity_ is a form of _Fragile Test_.
Whatever we are testing, we should strive to isolate it as much as possible from all other parts of the software that we choose not to test. This isolation of elements allows us to _Test Concerns Separately_ and allows us to _Keep Tests Independent_ of one another. It also helps us create a _Robust Test_ by reducing the likelihood of _Context Snesitivity_ caused by too much coupling between our SUT and the software that surrounds it.

### Principle: Minimise Test Overlap
Proving that all of the functionality works correctly in all possible combinations and interaction scenarios is nearly impossible. Picking the tests to write is an exercise in risk management.
Having several tests verify the same functionality is likely to increase test maintenance costs and probably won't improve quality very much.
We do want to ensure that all test conditions are covered by the tests that we do use. Each test condition should be covered by exactly one test -- no more, no less. If it seems to provide value to test the code in several different ways, we may have identified several different test conditions.

### Principle Minimise Untestable Code
Some kinds of code are difficult to test using Fully Automated Tests. Some components or code can be "untestable" if they share this common problem: they are embedded in a context that makes it hard to instantiate or interact with them from automated tests.
We can refactor the untestable code to improve its testability by moving the logic we want to test out of the class/component that is causing the lack of testability.

### Principle: Verify One Condition per Test
Some tests require a starting state other than the default state of the SUT, and many operations of the SUT leave it in a different state from its original state.
There is a strong temptation to reuse the end state of one test condition as the starting state of the next test condition by combining the verification of the two test conditions into a single _Test_ because this makes testing more efficient.
This approach is not recommended, however, because when one assertion fails, the rest of the test will not be executed (in xUnit). As a consequence, it becomes more difficult to achieve _Defect Localisation_.

Each _Scripted Test_ should verify a single test condition. This single-mindedness is possible because the test fixture is set up programmatically rather than by a human. Programs can set up fixtures very quickly and they don't have trouble executing exactly the same sequence of steps hundreds of times! If several tests need the same test Fixture, we can use _Implicit Setup_ (424) or _Delegated Setup_ (411).
We design each test to have four distinct phases (358) that are executed in sequence:
1. **Fixture Setup**: setting up the test fixture (the "before" picture) that is required for the system to exhibit the expected behaviour as well as anything we need to put in place to observe the actual outcome (such as using a _Test Double_).
2. **Test Execution**: running the step to validate a single, distinct behaviour (_Single Condition Test_)
3. **Result Verification**: doing whatever is necessary to determine whether the expected outcome has been obtained and failing the test if it has not.
4. **Fixture Teardown**: tearing down the test fixture and putting the system back into the state in which we found it.

One possibly contentious aspect of _Verify One Condition per Test_ is what we mean by "one condition".

### Principle: Test Concerns Separately
The behaviour of a complex application consists of the aggregate of a large number of smaller behaviours.
Each of these behaviours is a different concern and may have a significant number of scenarios in which it needs to be verified.
The problem with testing several concerns in a single _Test_ is that this method will be broken whenever any of the tested concerns is modified.
Even worse, it won't be obvious which concern is the one at fault.
Testing our concerns separately allows a failure to tell us that we have a problem in a specific part of our system rather than simply saying that we have a problem somewhere.

### Principle: Ensure Commensurate Effort and Responsibility
The amount of effort it takes to write or modify tests should not exceed the effort it takes to implement the corresponding functionality. Likewise, the tools required to write or maintain the test should require no more expertise than the tools used to implement the functionality. <-- ideally, I guess.
