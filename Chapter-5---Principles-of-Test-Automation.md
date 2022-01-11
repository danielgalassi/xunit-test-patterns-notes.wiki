## The Principles
Test Automation Manifesto: [here](https://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.454.4170&rep=rep1&type=pdf)
The manifesto is a list of the qualities the authors would like to see in a test, not a set of patterns that can be directly applied.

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