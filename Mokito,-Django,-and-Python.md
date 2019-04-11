Mokito is a mock framework that allows us to create and configure simulated interactions or objects to test the website. Since we are using Django and Python we will be applying it in the following ways.

# Tips for Mokito in Python
### In General
* unittest.mock is a library for testing in Python. It allows you to replace parts of your system under test with mock objects and make assertions about how they have been used, it also allows a reduction of having a bunch of test stubs.
* There is a feature called _patch()_ which serves as a module for class attributes in the respective scope of a test

When patch are passed in know that they are applied in a bottom up fashion and it matters that patch objects are set in the namespace that they will be looked up by.
[Patching Placement](https://docs.python.org/3/library/unittest.mock.html#where-to-patch)
* _side_effect_ is a feature that allows exceptions to be thrwon when mocks are called

The remaining steps if we chose to go this route is connected to the link for Mokito and Python. It sets up a way to use Mock within Python.


---
### For External API
* Be wary of using 3rd party API if the service does not agree with applications that can work with (in our case) Django and Python
- a recommended API is OAuth: OAuth requires your application to communicate with an external server, it involves real user data, and your application relies on its success in order to gain access to its APIs. 

### Steps
* Begin by setting up a new development environment to hold your project code. Create a new virtual environment and then install the following libraries:

`pip install nose request`

** The mock library is used for testing Python code by replacing parts of your system with mock objects. NOTE: The mock library is part of the unit test if you are using Python 3.3 or greater.
** The nose library extends the built-in Python unit test module to make testing easier. You can use unit test or other third-party libraries such as pytest to achieve the same results
** The requests library greatly simplifies HTTP calls in Python.

The remaining steps if we chose to go this route is connected to the link for External API's in Python. It sets up a way to test the JSON component of our code (which may have a tie into mapping for us) while using python and mokito principles.



---
### References
* [Mock Unit Tests in Python](https://docs.python.org/3/library/unittest.mock.html)
* [Mocking External API's in Python](https://realpython.com/testing-third-party-apis-with-mocks/)
* [Mock Unit Tests/Patching in Django](https://williambert.online/2011/07/how-to-unit-testing-in-django-with-mocking-and-patching/)
* [Mokito with Pytest](https://mockito-python.readthedocs.io/en/latest/)
* [Django Unit Test Framework](https://docs.djangoproject.com/en/dev/internals/contributing/writing-code/unit-tests/)