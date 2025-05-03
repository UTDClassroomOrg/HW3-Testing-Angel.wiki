### a. Write a brief functional description for the function. 
The function takes two parameters one an int value k, and the other an int array list. The function seems to be taking the first k elements of an integer array list and getting the average of them.
* It first determines n, which is the minimum value between k and the array's length, to avoid out-of-bounds errors.
* If n is greater than 0, it sums the first n elements of the array and then divides the total sum by n to compute the average.
* If n is 0 (meaning either k is 0 or the list is empty), it returns 0 immediately without performing any addition or division as average is initialized as 0.

### b. Generate functional test case based on functional description.
Functional testing provides the appropriate input and verifies the output against the functional requirements of the application.<br/>
In this case we plug in valid **k** and **int[] list** and make sure the correct output is given. Here are some test cases:
|Test Case|Input|Expected Output|Explaination|
|-|-|-|-|
|1|k = 0, list = [1,2,3,4]|average = 0|k is the minimum value therefore n = 0, therefore the initial value of average is outputted since it fails to enter the if statement.|
|2|k = 2, list = []|average = 0|list.length is the minimum value therefore n = 0, therefore the initial value of average is outputted since it fails to enter the if statement.|
|3|k = 2, list = [3,5,8,9]|average = 4|k is the minimum value then the average is calculated by first 2 elements of the array.|
|4|k = 3, list = [2,2]|average = 2|list.length is the minimum value therefore n = 2, and the average is computed for the first 2 elements.|
|5|k = 1, list = [10]|average = 10|list.length = k so minimum value is one therefore n = 1, the average equals the only element in array.|
  

### c. Identify and specify the partitions and generate partition test cases.
Partition inputs by their possible behaviors, since we only have two inputs which are:  
* k: # of elements to be averaged
* int[] list: array of integers

Partitions based on **k**:
1. K = 0 
2. K > list.length
3. 0 < k $\le$ list.length

Partitions based on **int[] list**:
1. list.length = 0(empty list)
2. list.length > 0(has stuff)

Partitions based on element values(positive/negative)
1. All positive values
2. All negative values
3. Mixed values

Test Case Examples:
|Test Case|Partitions|Inputs|Expected Outputs|
|-|-|-|-|
|1|k = 0, list.length > 0, all positive|k = 0, list = [1,2,3,4]|average = 0|
|2|k > list.length, list.length = 0, all positive|k = 4, list = 0|average = 0|
|3|0 < k < length.lsit, list.length > 0, all positive|k = 3, list = [2,3,4,8,10]|average = 3|
|4|k > list.length, list.length > 0, all positive|k = 10, list = [1,2,3,4]|average = 2|
|5|0 < k < list.length, list.length > 0, all negative|k = 4, list = [-2,-4,-6,-8]|average = -5|
|6|0 < k < list.length, list.length > 0, mixed values|k = 3, list = [1,-3,9]|average = 2|    

### d. Generate boundary value test cases.
Boundary value testing checks for the input values near the boundary that have a higher chance of error.<br/>
Identified Boundaries:
* k = 0 (minimum allowed value of k)
* k = 1 (just above the minimum)
* k = list.length (maximum value without overflow)
* list.length = 0 (empty list)
* list.length = 1 (smallest non-empty list)

Test Case Examples:
|Test Case|Input|Expected Output|
|-|-|-|
|1|k = 0, list = [1,2,3,4]|average = 0|
|2|k = 1, list = [1,2,3,4]|average = 1|
|3|k = list.length, list = [1,2,3,4]|average = 2|
|4|k = 2, list = []|average = 0||
|5|k = 5, list = [4]|average = 4||

### e. Implement the average function in a class Average and generate test cases using Junit. (Please also submit this part of the assignment in your individual GitHub classroom code)
Code has been added to Github Classroom code.

### f. Compile and run the test cases. Record any failures and errors that are reported. Analyze and briefly explain why each of the failures and errors occurs and how you fix them. Correct all the failures and errors until the CUT (Component Under Test) passes all the test cases.
> _**1. In case there is no failure, please inject a fault yourself and complete the section f. (That means you need to inject a fault in this average method, and see if your tests can find the fault. For example, instead of i=0, change the code to i=1, or instead of min , use max .. these faults cause the function to not behave as you describe in the section a, and since you design your tests according to this description , your test should be able to reveal the fault and fail. but if your test did not fail after you inject the fault, then you need to redesign and add a new test to reveal your injected fault.)**_

![image](https://github.com/user-attachments/assets/4e5da24e-a963-487c-aeef-55df3e56b7d4)

* Failure 1: For the first test case failure testAverageNormal, this fails because the average is initialized with one rather than zero. So, the value of the first element is added to the average changing the average in this case **average = (1 + 2)/ 1 = 3** when the expected output would be **average = 2 / 1 = 2**
* Failure 2: For the second test case failure testAverageEmptyList, this fails because the average is initialized with one rather than zero. So, one is returned as the value of average after failing to enter the if statement. 
* Failure 3: For the last test case failure testAverageZeroK, this fails because the average is initialized with one rather than zero. So, one is returned as the value of average after failing to enter the if statement.
<br/>

**All of these failures can be fixed by initializing the value of average with zero.**

### g. Measure the code coverage using a code coverage tools such as EclEmma. Your test case must achieve 100% branch coverage.
> _**1. Cobertura is described in Appendix C**_ <br/>
> _**2. EclEmma is a Java code coverage analysis for the Eclipse IDE. Check http://www.eclemma.org/ for updates, documentation and support.**_

* Here is averageTest.java being run using EclEmma after all fixes we made:
![image](https://github.com/user-attachments/assets/07dea974-37b0-456b-ae7a-3535e13676bb)
