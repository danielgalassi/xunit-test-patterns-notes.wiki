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
**Unit tests** verify the behaviour of a single component that is a consequence of a design decision. These tests are written by engineers for their own use; they help engineers describe what "done looks like" by summarising the behaviour of the unit in the form of tests.

#### Integration Tests
**Integration tests** verify groups of components that collectively provide some service.

### Cross-Functional Tests
