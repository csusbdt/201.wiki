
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
