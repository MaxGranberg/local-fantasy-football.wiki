## Description
The goal of the test plan and test specification is to ensure that the web application functions correctly and meets the established requirements. By designing and executing test cases that cover all the key features of the application, I can identify and address any deficiencies and improve the user experience.

## Test Plan
### Functional Testing:
Manual test cases will be used to test the application's functionalities and ensure that they meet the established requirements.
Testers will follow step-by-step instructions in the test cases to carry out these tests. To support manual testing of the API, Postman will be used, which allows testers to easily make requests to the API and evaluate the responses. 

### Automated Testing:
* **Unit and Integration Testing:** Jest will serve as the testing framework to create and execute automated unit tests and integration tests in JavaScript. These tests aim to cover the critical paths of the application logic and ensure that components work correctly both in isolation and when integrated. Automated tests can be run by opening the terminal, navigating to the project directory, and executing the command npm test.
* **Postman for Automated Regression Testing:** In addition to manual testing, Postman collections can be integrated into an automated regression testing strategy. By using Postman’s collection runner we can automate the execution of API tests with each build.