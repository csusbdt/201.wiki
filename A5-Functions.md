## Assignment Folder

Place source code files for this assignment in a folder named _functions_ within your Cloud9 workspace.

## Exercise 1: Pass by value (10 points)

Implement a function that returns an integer that is one greater than the integer passed into it. The function has the following signature.

~~~
int increment(int k);
~~~

Write test code with assertions to verify that you function is correctly implemented.

## Exercise 2: Pass by reference (10 points)

Implement a function that increases the value of an integer passed into it by 1. The function has the following signature.

~~~
void increment(int & k);
~~~

Write test code with assertions to verify that you function is correctly implemented.

## Exercise 3: Detecting prime numbers with functions (10 points)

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

## Exercise 4: Listing prime numbers with functions (10 points)

Write a program that computes and displays all the prime numbers inclusively between 2 and a number entered by the user. Your solution should use the _is_prime_ function you developed in the previous problem.

## Exercise 5: Random color values (10 points)

Implement a function that generates a random color value in hexadecimal notation.  The function should have the following signature.

~~~
string randomColor()
~~~

Write test code in the main function that calls the randomColor function 5 times and prints the results.  For example, the program will print something like the following.

~~~
0DE234
DA192B
43098A
11C956
0F0915
~~~

Make sure you seed that random number generator using the time function so that you get a different output each time you run the program.

Implement the function so that all color values are possible outputs.

## Submit Your Work

Submit your work by sending the url of your Cloud9 workspace to the teaching assistant and CC me.  The subject line of your email should be _201 Assignment: Functions_.
