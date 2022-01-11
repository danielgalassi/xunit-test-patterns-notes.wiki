## Some Philosophical Differences

### Test First or Last?
Access to the state of the object for the purposes of fixture setup and result verification comes much more naturally if the software is written: "test first."
The ability to substitute dependencies with _Test Doubles_ (522) for the purpose of verifying the outcome is also greatly enhanced because **substitutable dependency** is designed into the software from the start.

###Test-byTest or Test All-at-Once?
Fine-grained testing and incremental development leave little doubt about why tests are failing; the tests provide _Defect Localisation_ (_Goals of Test Automation_ 22) while the last change we made (which caused the problem) is still fresh in our minds.

