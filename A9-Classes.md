## Assignment Folder

Place source code files for this assignment in a folder named _classes_ within your Cloud9 workspace. 

## Exercise 1: Number class (20 points)

Implement a number class in accordance with the following UML class diagram.

~~~
+---------------------------------------------------+
|                                                   |
|                      Number                       |
|                                                   |
+---------------------------------------------------+
|                                                   |
| - n : int                                         |
|                                                   |
+---------------------------------------------------+
|                                                   |
| + Number(n : int)                                 |
| + setValue(n : int)                               |
| + isPrime() : bool                                |
|                                                   |
+---------------------------------------------------+
~~~

The number class represents integers. The integer value it represents is passed into the constructor and stored in member variable _n_. The _setValue_ function takes an integer argument, which it copies into it's private member variable _n_. The _isPrime_ function returns _true_ if member variable _n_ is prime and _false_ if not prime.

In the main function of your program, provide test code for the isPrime function. Use assert statements for this purpose. Make sure that your test code executes every line of code in the function.

## Exercise 2: A rectangle class (20 points)

Provide an implementation of a rectangle class.  The class should be useable in the following program.  Include this program in your submitted work.  The rectangle class definition and main function should be in a single file named _ex1.cpp._

~~~
main() {
    Rectangle foo(3, 4);  // Create a rectangle with width of 3 and height of 4.
    Rectangle bar(5, 5);
    cout << "The area of rectangle foo is: " << foo.area() << endl;
    cout << "The area of rectangle bar is: " << bar.area() << endl;
}
~~~


## Exercise 2: A number class (20 points)

Develop a class called Number that represents an integer value. The class should have a constructor that takes the integer value as its only argument. The constructor should store this value in a private member variable.

Define a public member function called isPrime that takes no argument and returns a bool. If the number is a prime number, then isPrime returns true, otherwise it returns false.

Define another member function called isDivisibleBy that takes a single integer argument and returns a bool. If the integer passed into isDivisibleBy is a divisor for the number, then the function returns true, otherwise it returns false.

Test your implementation of the Number class using the following test code.

~~~
#include <iostream>
#include <cassert>
#include "Number.h"

using namespace std;

int main(int argc, char * argv[])
{
    Number nine(9);
    assert(!nine.isPrime());
    assert( nine.isDivisibleBy(1));
    assert(!nine.isDivisibleBy(2));
    assert( nine.isDivisibleBy(3));
    assert(!nine.isDivisibleBy(8));
    assert( nine.isDivisibleBy(9));

    Number seven(7);
    assert( seven.isPrime());
    assert( seven.isDivisibleBy(1));
    assert(!seven.isDivisibleBy(2));
    assert(!seven.isDivisibleBy(3));
    assert( seven.isDivisibleBy(7));

    Number seventySeven(77);
    assert(!seventySeven.isPrime());

    Number seventyThree(73);
    assert(seventyThree.isPrime());

    Number twentySeven(27);
    assert(!twentySeven.isPrime());
    assert(!twentySeven.isDivisibleBy(2));
    assert(twentySeven.isDivisibleBy(3));
    assert(twentySeven.isDivisibleBy(9));

    cout << "All tests passed.\n";
    cin.get();  // Use if debugging program in Visual Studio.
}
~~~

Your solution to this exercise should contain the following three files.

~~~
ex2.cpp     contains the test code given above
Number.h    contains the Number class declaration
Number.cpp  contains the implementation of the constructor and isPrime
~~~

Include a UML class diagram within a multi-line comment in Number.h.

## Submit your work

Submit your work by sending the url of your Cloud9 workspace to the teaching assistant and CC me.  The subject line of your email should be _201 Assignment: Classes_.

## Quiz questions

Instances of the Number class represent integers. The integer value they represent is passed into the constructor and stored in member variable n. The setValue function takes an integer argument, which it copies into it's private member variable n. The isPrime function returns true if member variable n is prime and false if not prime.  The UML class diagram for the number class is as follows.

~~~
+---------------------------------------------------+
|                                                   |
|                      Number                       |
|                                                   |
+---------------------------------------------------+
|                                                   |
| - n : int                                         |
|                                                   |
+---------------------------------------------------+
|                                                   |
| + Number(n : int)                                 |
| + setValue(n : int)                               |
| + isPrime() : bool                                |
|                                                   |
+---------------------------------------------------+
~~~

1) Provide an implementation of the constructor for the Number class.

2) Provide an implementation of the setValue function in the Number class.

3) Provide an implementation of the isPrime function for the Number class.

4) Provide test code for the isPrime function. Use assert statements for this purpose. Make sure
that your test code executes every line of code in the function.

