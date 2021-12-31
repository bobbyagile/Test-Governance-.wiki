The main purpose of test case design techniques is to test the functionalities and features of the software with the help of effective test cases. The test case design techniques are broadly classified into three major categories.

### 1. Specification-Based techniques 
This technique leverages the external description of the software such as technical specifications, design and client's requirements to design test cases. The technique enables testers to develop test cases that provide full test coverage. The Specification-based or black-box test case design techniques are divided further into 5 categories. These categories are as follows:

**Boundary Value Analysis(BVA):**
This technique is applied to explore errors at the boundary of the input domain. BVA catches any input errors that might interrupt with the proper functioning of the program.

**Equivalent Partitioning(EP):**
In Equivalence partitioning, the test input data is partitioned into a number of classes having an equivalent number of data. The test cases are then designed for each class or partition. This helps to reduce the number of test cases. 

**Decision Table Testing:**
In this technique, test cases are designed on the basis of the decision tables that are formulated using different combinations of inputs and their corresponding outputs based on various conditions and scenarios adhering to different business rules.

**State Transition Diagrams:**
In this technique, the software under test is perceived as a system having a finite number of states of different types. The transition from one state to another is guided by a set of rules. The rules define the response to different inputs. This technique can be implemented on systems that have certain workflows within them.

**Use Case Testing:**
A use case is a description of a particular use of the software by a user. In this technique, the test cases are designed to execute different business scenarios and end-user functionalities. Use case testing helps to identify test cases that cover the entire system.

### 2. Structure-Based or White-Box techniques
The structure-based or white-box technique designs test cases based on the internal structure of the software. This technique exhaustively tests the developed code. Developers who have complete information of the software code, its internal structure and help to design the test cases. This technique is further divided into five categories. 

**Statement Testing & Coverage: **
This technique involves the execution of all the executable statements in the source code at least once. The percentage of the executable statements is calculated as per the given requirement. This is the least preferred metric for checking test coverage.

**Decision Testing Coverage:**
This technique is also known as branch coverage is a testing method in which each one of the possible branches from each decision point is executed at least once to ensure all teachable code is executed. This helps to validate all the breaches in the code. This helps to ensure that no branch leads to the unexpected behaviour of the application.

**Condition Testing:**
Condition testing also is known as Predicate coverage testing, each Boolean expression is predicted as TRUE or FALSE. All the testing outcomes are at least tested once. This type of testing involves 100% coverage of the code. The test cases are designed such that the condition outcome is easily executed.

**Multiple Condition Testing:**
The purpose of Multiple condition testing is to test the different combinations of conditions to get 100% coverage. To ensure complete coverage, two or more test scripts are required which requires more effort.

**All Path Testing:**
In this technique, the source code of a program is leveraged to find every executable path. This helps to determine all the faults within a particular code.

### 3. Experience-Based techniques
These techniques are highly dependent on the tester's experience to understand the most important areas of the software. The outcome of these techniques is based on the skills, knowledge and expertise of the people involved. The types of experience-based techniques are the following:

**Error Guessing:**
In this technique, the testers anticipate errors based on their experience, availability of data and their knowledge of product failure. Error guessing is dependent on the skills, initiation and experience of the testers. 

**Exploratory Testing:**
This technique is used to test the application without any formal documentation. There is minimum time available for testing and a maximum for test execution. In exploratory testing, the test design and test execution are performed concurrently. 

[Test design techniques](https://www.guru99.com/software-testing-techniques.html)



