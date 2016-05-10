## Assignment Folder

Place source code files for this assignment in a folder named _classes_ within your Cloud9 workspace. 

## Exercise 1: Rectangle class (20 points)

Implement a rectangle class in accordance with the following UML class diagram.

~~~
+---------------------------------------------------+
|                                                   |
|                    Rectangle                      |
|                                                   |
+---------------------------------------------------+
|                                                   |
| - width : double                                  |
| - height : double                                 |
|                                                   |
+---------------------------------------------------+
|                                                   |
| + Rectangle(width : double, height : double)      |
| + area() : double                                 |
| + isSquare() : bool                               |
|                                                   |
+---------------------------------------------------+
~~~

The rectangle class should be useable in the following program.  Include this program in your submitted work.

~~~
main() {
    Rectangle foo(3, 4);  // Create a rectangle with width of 3 and height of 4.
    Rectangle bar(5, 5);  // Create a rectangle with width of 5 and height of 5.
    cout << "The area of rectangle foo is: " << foo.area() << endl;
    cout << "The area of rectangle bar is: " << bar.area() << endl;
    assert(foo.isSquare() == false);
    assert(bar.isSquare() == true);
}
~~~

## Exercise 2: Number class (20 points)

Implement a number class to represent integers in accordance with the following UML class diagram.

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
| + isLucky() : bool                                |
|                                                   |
+---------------------------------------------------+
~~~

The number class represents integers. The integer value it represents is passed into the constructor and stored in member variable _n_. The _setValue_ function takes an integer argument, which it copies into it's private member variable _n_. The _isPrime_ function returns _true_ if member variable _n_ is prime and _false_ if not prime. The _isLucky_ function returns _true_ if the member variable _n_ is divisible by 7.

In the main function of your program, provide test code for the _isPrime_ and _isLucky_ functions. Use assert statements for this purpose. Make sure that your test code executes every line of code in the 2 functions.

## Submit your work

Submit your work by sending the url of your Cloud9 workspace to the teaching assistant and CC me.  The subject line of your email should be _201 Assignment: Classes_.

## Example quiz questions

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

1) Provide an implementation of the constructor for the number class.

2) Provide an implementation of the _setValue_ function in the number class.

3) Provide an implementation of the _isPrime_ function for the number class.

4) Provide test code for the _isPrime_ function. Use assert statements for this purpose. Make sure
that your test code executes every line of code in the function.

