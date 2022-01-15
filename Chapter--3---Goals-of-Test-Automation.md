## Why Test?

Once we have given up on the principle of "keep the bar green to keep the code clean" much of the value of the automated tests is lost.
The author has divided the components of successful solutions into goals (things to achieve) and principles (ways to achieve them). Adherence to these goals and principles will result in automated tests that are easier to write, read and maintain.

## Economics of Test Automation

![](https://github.com/danielgalassi/xunit-test-patterns-notes/blob/main/Screenshot%20from%202022-01-11%2009.30.08%402x.jpeg)

If tests are difficult to write, are difficult to understand, and require frequent, expensive maintenance, the total cost of software development (the heights of the vertical arrows) goes up.

## Goals of Test Automation

Here are some high-level objectives that might apply:
* tests should help us improve quality
* tests should help us understand the SUT
* tests should reduce (and not introduce) risk
* tests should be easy to run
* tests should be easy to write and maintain
* tests should require minimal maintenance as the system evolves around them

### Tests Should Help Us Improve Quality

#### Goal: Tests as Specification
Our tests reflect how the SUT will actually be used.
The very act of thinking through various scenarios in enough detail to turn them into tests helps us identify those areas where the requirements are ambiguous or self-contradictory.

#### Goal: Defect Localisation
If our tests are fairly small (i.e., we test only a single behaviour in each one), we should be able to pinpoint the bug quickly based on which test fails. This specificity is one of the major advantages that unit tests enjoy over functional tests.
We call this phenomenon _Defect Localisation_.

#### Goal: Tests as Safety Net
The effectiveness of the safety net is determined by how completely our tests verify the behaviour of the system.

### Tests Should Be Easy To Run

Most developers just want to write code; testing is simply a necessary evil in our line of work. Automated tests provide a nice safety net so that we can write code more quickly.
What makes tests easy to run? Four specific goals answer this question:
* They must be _Fully Automated Tests_ so they can be run without any effort.
* They must be _Self-Checking Tests_ so they can detect and report any errors without manual inspection.
* They must be _Repeatable Tests_ so they can be run multiple times with the same result.
* Ideally, each test should be an _Independent Test_ that can be run by itself.

#### Goal: Fully Automated Tests
A test that can be run without any _[Manual Intervention](https://github.com/danielgalassi/xunit-test-patterns-notes/wiki/Chapter-16---Behaviour-Smells#manual-intervention)_.

#### Goal: Self-Checking Test
A Self-Checking Test has encoded within it everything that the test needs to verify that the expected outcome is correct.

#### Goal: Repeatable Test
A _Repeatable Test_ can be run many times in a row and will produce exactly the same results without any human intervention between runs.
The power of the red bar diminishes significantly when we see it regularly without good reasons.
When cleaning is necessary, the most consistent and foolproof strategy is to use a generic _Automated Teardown_ (503) mechanism.

### Tests Should Be Easy to Write and Maintain

#### Goal: Simple Tests
To avoid "biting off more than they can chew", our tests should be small and test one thing at a time. The major exception to the mandate to keep _Tests_ short occurs with functional tests that express real usage scenarios of the application.

#### Goal: Expressive Tests
The "expressiveness gap" can be addressed by building up a library of _Test Utilities_ that constitute a domain-specific testing language. Such a collection of methods allows test automation developers to express the concepts that they wish to test without having to translate their thoughts into much more detailed code.
Move most of the supporting code to _Test Utilities_, where it needs to be modified in only one place if it is affected by a change in the SUT.

#### Goal: Separation of Concerns
Separation of concerns applies in two dimensions:
1. We want to keep test code separate from our production code and
2. We want each test to focus on a single concern
to avoid _[Obscure Tests](https://github.com/danielgalassi/xunit-test-patterns-notes/wiki/Chapter-15---Code-Smells#obscure-tests)_.

#### Goal: Robust Test
We need to minimise overlap between tests. We also need to ensure that changes to the environment don't affect our tests; we do this by isolating the SUT from the environment as much as possible. This results in much more _Robust Tests_.
We should strive to _Verify One Condition per Test_.