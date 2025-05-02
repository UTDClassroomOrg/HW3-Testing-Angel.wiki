### a. (10 pts) Write a brief functional description for the function. 
The code seems to be taking the first 'k' elements of a list and getting the average of them.

### b. (10 pts) Generate functional test case based on functional description.

### c. (10 pts) Identify and specify the partitions and generate partition test cases.

### d. (10 pts) Generate boundary value test cases.

### e. (10 pts) Implement the average function in a class Average and generate test cases using Junit. (Please also submit this part of the assignment in your individual GitHub classroom code)

### f. (25 pts) Compile and run the test cases. Record any failures and errors that are reported. Analyze and briefly explain why each of the failures and errors occurs and how you fix them. Correct all the failures and errors until the CUT (Component Under Test) passes all the test cases.
1. In case there is no failiure, please inject a fault yourself and complete the section f. (That means you need to inject a fault in this average method, and see if your tests can find the fault. For example, instead of i=0, change the code to i=1, or instead of min , use max .. these faults cause the function to not behave as you describe in the section a, and since you design your tests according to this description , your test should be able to reveal the fault and fail. but if your test did not fail after you inject the fault, then you need to redesign and add a new test to reveal your injected fault.)

### g. (25 pts) Measure the code coverage using a code coverage tools such as EclEmma. Your test case must achieve 100% branch coverage.
1. Cobertura is described in Appendix C
2. EclEmma is a Java code coverage analysis for the Eclipse IDE. Check http://www.eclemma.org/ for updates, documentation and support.