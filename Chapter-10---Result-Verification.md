## Making Tests Self-Checking
One of the key characteristics of tests automated using xUnit is that they can be (and should be) _Self-Checking Tests_.
Most members of the xUnit family come with a collection of built-in assertions.
A key challenge in coding the assertions is getting access to the information we want to compare with the expected results.
Some test automation developers put assertions after the fixture setup phase of the test to ensure that the fixture is set up correctly.
One possible place to put calls to Assertion methods is in the teardown method used in _Implicit Teardown_ (516).

## Verify State or Behaviour?
Ultimately, test automation is about verifying the behaviour of the system.

_State Verification_ is done using assertions and is the simpler of the two approaches. _Behaviour Verification_ is more complicated and builds on the assertion techniques we use for verifying state.

## State Verification
It is the "normal" way to verify the expected outcome has occurred. State Verification can be done by writing a sequence of assertions that pick apart the end state of the system and verify that it is as expected.

## Verifying Behaviour
It is more complicated than verifying the state because behaviour is dynamic. Two basic styles of behaviour verification are worth discussing: Procedural Behaviour Verification and Expected Behaviour.

## Procedural Behaviour Verification
We capture the behaviour of the system as it is tested and save that data for later retrieval. Each output is compared with the corresponding expected output.

## Expected Behaviour Specification
Build an object to compare with the actual object returned by the system.
