## Assignment Folder

Place source code files for this assignment in a folder named _algorithms_ within your Cloud9 workspace. The files should be named as _ex1.cpp_ for exercise 1, _ex2.cpp_ for exercise 2, and so on.


## Exercise 1: Unit conversion (10 points)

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

## Exercise 2: Factoring numbers (10 points)

Write a console program that asks the user to enter a positive integer greater than 1. The program computes the prime factors of the number and prints them. For example, if the user enters 100, the program displays 2 2 5 5.

Develop 8 test cases and verify that your program runs correctly for them. The test cases should contain some prime numbers as well as non-prime numbers. Include tests for edge cases, such as the numbers 2 (the first prime) and 4 (the first non-prime). Develop test cases that try to break your program so that you are sure your code is correct.

Include a description of your test cases in a multi-line comment near the top of your source code. Make sure the comment is nicely organized and easy to read and understand.

## Exercise 3: Computing change (10 points)

Write a program that prompts the user to enter in a number of cents less than 100 and prints out the equivalent in quarters, dimes, nickels and pennies.  Verify the correctness of your code with the following test cases.

cents | quarters | dimes | nickels | pennies
:----:|:--------:|:-----:|:-------:|:------:
__99__|     3    |   2   |    0    |    4
__17__|     0    |   1   |    1    |    2
__30__|     1    |   0   |    1    |    0
__12__|     0    |   1   |    0    |    2

## Submit Your Work

Submit your work by sending the url of your Cloud9 workspace to the teaching assistant.  The subject line of your email should be _201 Assignment: Algorithms_.

## Example quiz questions

Same as questions from [[A4 Loops]].