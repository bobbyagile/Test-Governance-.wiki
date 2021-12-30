Test preparation will be based upon the test scenarios highlighted in the Analysis of test basis, which is categorised in priority order and will also consider, but will not be constrained or limited to, the use of the test techniques.

Agile testers' work together with a team of people who all feel responsible for delivering the best possible quality and who are all focused on testing the following:

* Business/customer-facing tests 
* Tests that define the business experts desired features and functionality 
* Test that critique the product and focus on discovering what might be lacking in the finished product so that it can be improved 

The enrichment of test scenarios on the Sprint test plan will use the Gherkin Language syntax for example;

**Requirement:**

* In order to access my Bank Account 
*   As a customer 
*   I want to be able to login, enter a valid OTP code and gain access to my account screen 

The scenarios for positive/ negative paths for System/ System integration test in the Gherkin syntax:

**Positive Path:**

**Scenario: Entering a valid OTP code allows login to Account summary page **

* Given I have navigated to my Bank login page 
* And I click the login button 
* And I enter valid details 
* When the Request an OTP code page is displayed 
* And I click the send SMS button 
* And I enter the OTP code 
* And I enter a password and click Next 
* Then I should see the my account screen

**Negative Path:**

* Given I have navigated to my Bank login page 
* And I click the login button 
* And I enter valid details 
* When the Request an OTP code page is displayed 
* And I click the send SMS button 
* And I enter an invalid OTP code "1" times 
* Then I should see the unsure face icon 
* Then I should see the OTP code Message "You've entered an incorrect code. Please try again."

This will allow for two things; all enriched tests can be anyone assigned to testing the solution and when some of the tests are determined to be automated the syntax can be added to the Test Automation framework.
 
During the enrichment of test scenarios, test data will be identified for all the test activities. Test data identified may not need to be a full data set from production, however, the test data should allow for full solutions functionally to be tested within a controlled test environment.

The test scenarios which are enriched will form the basis for:

* Functional test pack(s),
* Non-functional Test pack(s),
* Regression test pack(s),
* Smoke/live implementation test pack(s),
* Build Verification test pack(s).

**Test Automation**
To achieve speed and agility, it is important to automate all the testing processes and configure them to run automatically when the deployment is completed in the QA environment. Specialised Automation Testing tools(detail in Test tool section) and continuous integration tools are used to achieve this:

* QA efforts need to be aligned with the DevOps cycle 
* All test cases are automated to achieve near 100% code coverage 
* Test environments are standardised and deployment to QA boxes should be automated 
* Use of API Mocking/virtualisation, when integrating with 3rd party's API and/or cannot control the test data
* All pre-testing tasks, cleanups,post-testing tasks, etc. are automated and aligned with the Continuous integration cycle. 
* Test cases that are required to be executed for a particular build need to be identified 
* The QA and Dev need to sit together and identify the areas affected due to a particular build to identify the related test cases from regression test pack to execute plus a sanity test pass.




