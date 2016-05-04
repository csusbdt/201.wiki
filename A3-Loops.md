## Assignment Folder

The source code files for this assignment should be placed in a folder named _loops_ in your Cloud9 workspace.  The files should be named as _ex1.cpp_ for exercise 1, _ex2.cpp_ for exercise 2, and so on.

## Exercise 1: 'For' Loops (10 points)

Write a C++ program that prints every integer between 330 and 550, inclusive.

Hint: use a _for_ loop.

## Exercise 2: Guess-the-Number Game (10 points)

Write a program that implements Guess-the-Number game. The program should enter a loop that starts by printing "What is the number?" After printing this, it reads the user response. (Use cin >> n to read the user response.) If the user enters a value less than 1776, the program prints "too small" and continues the loop. If the user enters a number larger than 1776, the program prints "too big" and continues the loop. If the user enters the number 1776, the program prints "you got it" and then terminates. 

## Exercise 3: Random integers (10 points)

Write a program that generates a list of 100 random integers in [0, 100].

Save the program output by redirecting the standard output stream to a file. To do this, run the program as follows.

~~~
./a.out > numbers.txt
~~~

Open numbers.txt in a text editor to see the result.

## Exercise 4: Detecting prime numbers (10 points)

Write a console program that asks the user to enter an integer greater than 1. The program determines if the number entered is prime and writes a message to standard output stream stating whether the number is prime or not. For example, if the user enters 42, the program displays "42 is not prime." If the user enters 47, the program displays "47 is prime."

Develop 8 test cases and verify that your program runs correctly for them. The test cases should contain some prime numbers as well as non-prime values. Include test cases that try to break your program so that you are sure you have implemented the code correctly.

Include the 8 test cases within a multi-line comment near the top of your source code file. Make sure the comment is nicely organized and easy to read and understand.  Here is an example:

~~~
/*
   n       result
  ---    ------------
    2    prime
    3    prime
    4    not prime
...
*/
~~~

## Exercise 4: Listing prime numbers (10 points)

Write a console program that reads a positive integer entered by the user. The program computes and displays all the prime numbers between 2 and the number entered.

To solve this problem, you need to nest an inner loop within an outer loop.

Develop test cases and include them in a multi-line comment.

## Submit Your Work

Submit your work by sending the url of your Cloud9 workspace to the teaching assistant and CC me.  The subject line of your email should be _201 Assignment: Loops_.

## Quiz questions


__Figure 1:__
~~~
int i = 3;
while (i < 27) {
    cout << i + 1;
    i = i * 3;
}
~~~

1) When the code in Figure 1 runs what does it print?

__Figure 2:__
~~~
int n = -1;
int k = n++ * -3;
cout << ++n * 4 + k;
~~~

2) When the code in Figure 2 runs what does it print?

__Figure 3:__
~~~
int n = 10;
for (int i = 0; i < 40; ++i) {
    n = n + 3;
}
cout << n + 2;
~~~

3) When the code in Figure 3 runs what does it print?

__Figure 4:__
~~~
int i = 5;
while (i > 0) {
    i = i - 2;
}
cout << i;
~~~

4) When the code in Figure 4 runs what does it print?

__Figure 5:__
~~~
cout << 1 / 3 + 1 / 3.0;
~~~

5) When the code in Figure 5 runs what does it print?

__Figure 6:__
~~~
int i = 4;
for (int k = 0; k < 300; ++k) {
    i = i + 3;
}
cout << i;
~~~

6) When the code in Figure 6 runs what does it print?

7) Write code that prints 220 random integers that are greater than or equal to 0 and strictly less than 200.

8) Suppose that n is an integer greater than 1. Write code that determines whether n is prime.
The program should print "prime" when n is prime and "not prime" when n is not prime.

