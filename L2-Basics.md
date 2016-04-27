## Assignment Folder

The source code files for this assignment should be placed in a folder named _basics_ in your Cloud9 workspace.  The files should be named as _ex1.cpp_ for exercise 1, _ex2.cpp_ for exercise 2, and so on.

## Exercise 1: Practice with mathematical expressions (10 points)

Write a console program that prompts the user for 3 double precision floating point values x, y and z. Have the program compute and display the following values.

* the sum of x, y and z
* the sine of x
* the cosine of x plus y divided by z
* the average of x, y and z
* the log base 2 of x

To access the built-in functions sin, cos and log2, you need to include the cmath header at the top of your code.

~~~
#include <cmath>
~~~

## Exercise 2: The if Statement (10 points)

Write a C++ program that prompts the user to enter a number between 3 and 12, inclusive. If the user enters a number inside [3, 12], the program displays "good number", otherwise the program displays "bad number".

## Exercise 3: Looping (10 points)

Write a C++ program that prints every integer between 330 and 550, inclusive.

## Exercise 4: Modulo operator (10 points)

Write a C++ program that prompts the user for an integer. The program reads the integer and displays "even number" if the number is even or "odd number" if the number is odd.

Hint: use the modulo operator (%)

## Exercise 5: The else-if statement (10 points)

Write a C++ program that prompts the user for a temperature value. The program should print "cool" when the temperature is greater than 40 and less than or equal to 60, should print "warm" when the temperature is greater than 60 and less than or equal to 85 and should print "don't go outside" for all other temperature values.

## Exercise 6: Random numbers (10 points)

Write a program that generates a list of 100 random integers.

The C++ standard library contains a pseudo random number generator that you can use to solve this problem. The function rand returns a pseudo random number. To use rand in your programs, you need to include the cstdlib header as follows.

~~~
#include <cstdlib>
~~~

The function rand will return the same sequence of values for a given seed. You can change the sequence of values it returns by changing the seed as follows.

~~~
srand(719);  // Seed the random number generator with 719.
~~~

The following is an example of how you can use the return value of rand.

~~~
cout << rand();
~~~

You can vary the seed passed into srand by calling the time function. Calling the time function with 0 as an argument produces the number of seconds from a given epoch (January 1, 1970 by convention). The following code shows how to seed rand with this time.

~~~
srand(time(0));
~~~

Use a for loop to generate the 100 list item entries required by this problem.

You can save the program output by redirecting standard out to a file. To do this, run the program as follows.

~~~
./a.out > numbers.txt
~~~

Open numbers.txt in a text editor to see the result.

## Exercise 7: More random numbers (10 points)

Write a C++ program that prints 100 random numbers between 75 and 125.

## Exercise 8: Random floating point numbers (10 points)

Write a C++ program that prints a random floating point number between 0 and 1.

Hint: divide the random integer returned by rand() by RAND_MAX, Which is the maximum integer that can be stored in a variable of type int. Make sure you cast RAND_MAX to a double so that you get floating point division. RAND_MAX is defined in the climits header, so include it as follows.

~~~
#include <climits>
~~~

## Exercise 9: Random float in a range (10 points)

Write a program that prompts the user for a floating point number that will serve as a lower bound and a floating point number that will serve as an upper bound. Print a random floating point number that falls between the lower and upper bounds. All points in this range should be possible (and equally likely).

## Exercise 10: Unit conversion (10 points)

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

## Submit Your Work

Submit your work by sending the url of your Cloud9 workspace to the teaching assistant.  The subject line of your email should be _201 Assignment: Basics_.

