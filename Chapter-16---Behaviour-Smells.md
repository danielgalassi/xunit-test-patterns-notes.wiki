## Manual Intervention
**A test requires a person to perform some manual action each time it is run**

### Possible Solution
We need to make sure that we are writing Fully Automated Tests. This may require opening up test-specific APIs to allow tests to set up the fixture. Where the issue is related to an inability to run the software in the development environment, we may need to refactor the software to decouple the SUT from the steps that would otherwise need to be done manually.

We can ensure that our tests are all self-checking by including result verification logic such as calls to Assertion Methods within the Test Methods.

The best solution is to find ways to test the software that do not require a real person to do the manual actions. If the events are reported to the SUT through asynchronous events, we can have the Test Method invoke the SUT directly, passing it a simulated event object. If the SUT experiences the situation as a synchronous response from some other part of the system, we can get control of the indirect inputs by replacing some part of the SUT with a Test Stub that simulates the circumstances to which we want to expose the SUT.
