## Assignment Folder

Place source code files for this assignment in a folder named _algorithms_ within your Cloud9 workspace. The files should be named as _ex1.cpp_ for exercise 1, _ex2.cpp_ for exercise 2, and so on.


## Exercise 9: Unit conversion (10 points)

Write a console program that converts meters into feet and inches. The program starts by asking the user for a measurement in meters. The program should accept a floating point number. After getting the number, the program computes the number of feet and inches equal to the specified number of meters. The program outputs feet and inches as whole numbers. The program should round the number of inches correctly. Test that your program produces the following outputs for the given inputs.

 Input |  Output
-------|----------
   1   | 3 ft 3 in
   2   | 6 ft 7 in
0.3049 | 1 ft 0 in
0.3048 | 1 ft 0 in
0.3047 | 1 ft 0 in

Note: There are 39.3700787 inches in a meter.

Hint: Read meters into a double. Convert to integer inches, adding .5 to round result to nearest whole inches.

## Exercise 3: Listing prime numbers (10 points)

Write a console program that reads a positive integer entered by the user. The program computes and displays all the prime numbers between 2 and the number entered.

To solve this problem, you need to nest an inner loop within an outer loop.

Develop test cases and include them in a multi-line comment.

## Exercise 4: Factoring numbers (10 points)

Write a console program that asks the user to enter a positive integer greater than 1. The program computes the prime factors of the number and prints them. For example, if the user enters 100, the program displays 2 2 5 5.

Develop 8 test cases and verify that your program runs correctly for them. The test cases should contain some prime numbers as well as non-prime numbers. Include tests for edge cases, such as the numbers 2 (the first prime) and 4 (the first non-prime). Develop test cases that try to break your program so that you are sure your code is correct.

Include a description of your test cases in a multi-line comment near the top of your source code. Make sure the comment is nicely organized and easy to read and understand.


## Exercise 5: Detecting prime numbers with functions (10 points)

Implement a function that takes an integer value and returns true if the integer is a prime number and false otherwise. The function should have the following signature.

~~~
bool is_prime(int n)
~~~

Use an assert statement inside the function to check the precondition that n is greater than one.

Include the function in a console program that calls the is_prime function with a range of values that test several common cases as well as the boundary cases. Use an assert statement for each test case. For example, the following tests that the function returns false for the value 100.

~~~
assert(is_prime(100) == false);
~~~

You need to include the cassert header in your code in order to use the assert function.

~~~
#include <cassert>
~~~

## Exercise 6: Listing prime numbers with functions (10 points)

In Exercise 3, you wrote a console application that computes and displays all the prime numbers inclusively between 2 and a number entered by the user. Write a program that has the same inputs and outputs as this previous exercise, but this time use the is_prime function you developed in the previous problem to simplify your code. Specifically, replace the inner loop by a call to is_prime so that your new program uses a single loop inside the main function rather than a loop nested within another loop.

## Submit Your Work

Submit your work by sending the url of your Cloud9 workspace to the teaching assistant.  The subject line of your email should be _201 Assignment: Algorithms_.
