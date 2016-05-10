## Assignment folder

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

## Exercise 3: Strings (10 points)

A person's initials is the first letter of their first name, followed by a period, followed by the first letter of their last name, followed by a period.  For example, the initials for _David Turner_ are _D.T._.

Write a program that prompts the user for a first name and then prompt the user for a last name.  Have the program display the user's initials.

As part of your solution, define a function named _initials_, which takes 2 arguments: the first name and the last name.  The function returns the person's initials as a string.

Hint: use the _substr_ function of the string data type.

## Exercise 4: Random integers (10 points)

Write a program that prints a random integer.

The C++ standard library contains a pseudo random number generator that you can use to solve this problem. The function _rand_ returns a pseudo random number. To use _rand_ in your programs, you need to include the cstdlib header as follows.

~~~
#include <cstdlib>
~~~

The function _rand_ will return the same sequence of values for a given seed. You can change the sequence of values it returns by changing the seed as follows.

~~~
srand(719);  // Seed the random number generator with 719.
~~~

The following is an example of how you can use the return value of _rand_.

~~~
cout << rand();
~~~

You can vary the seed passed into _srand_ by calling the time function. Calling the time function with 0 as an argument produces the number of seconds from a given epoch (January 1, 1970 by convention). The following code shows how to seed _rand_ with this time.

~~~
srand(time(0));
~~~

You'll need to call _srand_ with the time function in order to get a different random number each time you run the program.

## Exercise 5: Random integer function (10 points)

Implement a function named _randomInteger_ that takes as arguments a lower bound _a_ and an upper bound _b_ of an interval _[a, b]_.  The function computes and returns a random integer that falls inside this interval.  

Write test code with assertions to verify that your function is correctly implemented.





MOVE THE FOLLOWING LATER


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

## Submit your work

Submit your work by sending the url of your Cloud9 workspace to the teaching assistant and CC me.  The subject line of your email should be _201 Assignment: Functions_.

## Example quiz questions

1) Implement a function that takes an integer value and returns true if the integer is a prime number and false otherwise. The function should have the following signature.
~~~
bool is_prime(int n)
~~~

2) Provide an implementation of the _mymaximum_ function whose declaration is shown below. The first argument of the function is an array of int and the second argument is the number of ints that are in the array. The function returns the largest int that is in the array.
~~~
int mymaximum(int a[], int numberOfElements)
~~~

3) Implement the function _countOccurrences_ whose declaration appears below. The first argument of the function is an array a of integers, the second argument _len_ is the number of elements in the array, and the third argument is an integer k. The function returns the number of times k occurs in a.
~~~
int countOccurrences(int a[], int len, int k)
~~~

4) Implement the function _isAllZeros_ that uses a loop nested inside another loop to determine whether a 2-dimensional array contains only zeros. A declaration of the function is shown above. The array passed into the function will have 50 rows and 100 columns.
~~~
bool isAllZeros(int a[50][100])
~~~

5) Write a predicate function that checks whether two arrays are identical (contain exactly the same elements in the same order). A declaration of the function is shown below. The function returns true if the two arrays are identical; otherwise it returns false.
~~~
bool areIdentical(int a[], int b[], int len)
~~~

6) Implement a function that determines if the unlucky number 13 appears in an array. The function returns true if 13 appears in the array at least once; otherwise it returns false. A declaration of the function is shown below.
~~~
bool isUnlucky(int a[], int len)
~~~

7) Write a predicate function called isStrictlyIncreasing that checks whether an array of integers contains values that are in strictly increasing order. A declaration of the function is shown below. The function returns true if the elements are in strictly increasing order; otherwise it returns false. For example, it will return true for (-2, 4, 5, 6, 8) and it will return false for (3, 4, 6, 6, 9).
~~~
bool isStrictlyIncreasing(int a[], int len)
~~~
