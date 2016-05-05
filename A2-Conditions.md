## Assignment Folder

The source code files for this assignment should be placed in a folder named _conditions_ in your Cloud9 workspace.  The files should be named as _ex1.cpp_ for exercise 1, _ex2.cpp_ for exercise 2, and so on.

## Exercise 1: Practice with mathematical expressions (10 points)

Write a console program that prompts the user for 2 double precision floating point values x and y. Have the program compute and display the sine of the average of x and y.

## Exercise 2: Strings (10 points)

Write a program that prompts the user for a first name and then prompt the user for a last name.  Have the program display the user's initials.  

A person's initials is the first letter of their first name, followed by a period, followed by the first letter of their last name, followed by a period.  For example, the initials for _David Turner_ are _D.T._.

Hint: use the _substr_ function of the string data type.

## Exercise 3: The _if_ Statement (10 points)

Write a C++ program that prompts the user to enter a number between 3 and 12, inclusive. If the user enters a number inside [3, 12], the program displays "good number", otherwise the program displays "bad number".

Hint: use an _if_ statement.

## Exercise 4: Modulo operator (10 points)

Write a C++ program that prompts the user for an integer. The program reads the integer and displays "even number" if the number is even or "odd number" if the number is odd.

Hint: use the modulo operator (%)

## Exercise 5: The if-else statement (10 points)

Write a C++ program that prompts the user for a temperature value. The program should print "cool" when the temperature is greater than 40 and less than or equal to 60, should print "warm" when the temperature is greater than 60 and less than or equal to 85 and should print "don't go outside" for all other temperature values.

Hint: use an _if-else_ statement

## Exercise 6: Random integers (10 points)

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

You'll need to call srand with the time function in order to get a different random number each time you run the program.

## Exercise 7: More random numbers (10 points)

Write a C++ program that prints a random number between 75 and 125.

Hint: compute 75 plus random number in [0, 50]

## Exercise 8: Random floating point numbers (10 points)

Write a C++ program that prints a random floating point number between 0 and 1.

Hint: divide the random integer returned by _rand_ by _RAND_MAX_, Which is the maximum integer that can be stored in a variable of type int. Make sure you cast _RAND_MAX_ to a double so that you get floating point division.  You do this as follows.

~~~
rand() / (double) RAND_MAX
~~~

## Exercise 9: Random float in a range (10 points)

Write a program that prompts the user for a floating point number that will serve as a lower bound and a floating point number that will serve as an upper bound. Print a random floating point number that falls between the lower and upper bounds.

Hint: this problem is similar to exercise 6.

## Submit Your Work

Submit your work by sending the url of your Cloud9 workspace to the teaching assistant and CC me.  The subject line of your email should be _201 Assignment: Basics_.

## Quiz questions

1) Write code that prompts the user to enter a number between 3 and 12, inclusive. If the user enters a number inside [3, 12], the program displays "good number", otherwise the program displays "bad number".

2) Suppose that t is an integer variable. Write code that prints "cool" when t is greater than 40
and less than or equal to 60, and prints "warm" when t is greater than 60 and less than or equal to 85. For all other values for t, print "don't go outside".
