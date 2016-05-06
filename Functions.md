## Functions that return void

A function is a named block of code that can be executed by _calling_ the function.  When you call a function, you pass in zero or more arguments.

The following illustrates the syntax of a function definition with a simple example.

~~~
// Define the print function.
void print(int x) {
    cout << "The number is: ";
    cout << x;
    cout << endl;
}

int main() {
    // Call the print function.
    print(3);
    cout << "Done." << endl;
}
~~~

In the example above, the statement `print(3)` calls the print function with the value 3. This causes the parameter `x` to be assigned the value 3 and then execution goes to the first statement in the function.  After all the statements in the function complete, execution returns to the calling code.  The result for the above example is the following output.

~~~
The number is: 3
Done.
~~~

## Functions that return values

The above example illustrates a _void_ function, which is a function whose invocation does not result in a value, and therefore can not be used within an expression.  To use a function in an expression, you need to _return_ a value when exiting the function.  The following illustrates this.

~~~
// Define the squareIt function.
double squareIt(double x) {
    double xSquared = x * x:
    return xSquared;
}

// Use the squareIt function in an expression.
int main() {
    double radius = 4.0;
    double area = pi * squareIt(radius);
}
~~~

In the above example, the function _squareIt_ is first defined, then it is used within the main function.  In the main function, squareIt is used by "calling" it with `squareIt(radius)`.  The expression `squareIt(radius)` evaluates 16, which is then used to evaluate the expression in which it appears, which would become `pi * 16`.

Note that in the function definition, the function name is preceded by the datatype that is returned.

## Default parameter values

~~~
void greet(string name = "friend") {
    cout << "Hello " << name << endl;
}

int main() {
   greet("Alice"); // Prints "Hello Alice"
   greet();        // Prints "Hello friend"
}
~~

## pass by value versus pass by reference


## const references


## forward declarations

## Reading

[Functions](http://www.cplusplus.com/doc/tutorial/functions/)

