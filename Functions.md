## Topics

The following illustrates the syntax of a function definition with a simple example.

~~~
void print(int x) {
    cout << x;
}

int main() {
    print(3); // prints 3
}
~~~

A function is a named block of code that can be executed by _calling_ the function.  When you call a function, you pass in zero or more arguments.  In the example above, the statement `print(3)` calls the print function with the value 3.  This assigns the value 3 to the parameter `x` and then execution goes to the first statement in the function.  After all the statements in the function complete, execution returns to the calling code.

The above example illustrates a _void_ function, which is a function whose invocation does not result in a value, and therefore can not be used within and expression.  To use a function in an expression, you need to _return_ a value when exiting the function.  The following illustrates this.

~~~
// Define the squareIt function.
double squareIt(double x) {
    double xSquared = x * x:
    return xSquared;
}

// Use the squareIt function.
int main() {
    double radius = 4.0;
    double area = pi * squareIt(radius);
}
~~~

In the above example, the function _squareIt_ is first defined, then it is used within the main function.  In the main function, squareIt is used by "calling" it with `squareIt(radius)`.  This call to squareIt is first completed so that it's return value can be used within the larger expression `pi * <the number returned from squareIt>`.

Note that in the function definition, the function name is preceded by the datatype that is returned.

* default parameter values
* pass by value versus pass by reference
* const references
* forward declarations
* recursive functions (factorial example)

## Reading

[Functions](http://www.cplusplus.com/doc/tutorial/functions/)

