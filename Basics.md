## Variables

A variable names of a portion of memory that represents a value.

Variable names start with a letter or an underscore.  After the first character, variable names may also include digits.  Reserved words that can not be used for variable names.  These include _for_, _if_, _while_ and other names that are part of the C++ language.  See [Variables and Types](http://www.cplusplus.com/doc/tutorial/variables/) for a list of reserved words.

All programmer chosen identifiers, which includes variable names, are case sensitive.  This means `Alice` and `alice` are different names.

## Types

An item of data used in a program has a _type_.   The fundamental data types that we will use in this course are as follows.

 type  | typical size in bytes
-------|----------------------
char   | 1 byte
int    | 4 bytes
double | 8 bytes
bool   | 4 bytes (because it's an int)

See [numeric_limits](http://www.cplusplus.com/reference/limits/numeric_limits/) for a way of determining minimum and maximum values the a C++ type can represent.  Note that these may change based on the target hardware.

There are various ways to initialize variables; the following shows one way and contrasts with an unitialezed variable.
~~~
// Variable declaration.

#include <iostream>

using namespace std;

int main () {
  int k = 3;  // Declares an integer k and initializes i to 3.
  int n;      // Declares an integer n with an undetermined value.

  cout << k;  // prints 3
  cout << n;  // output undetermined
}
~~~

## Strings

A string is not a primitive datatype; it is a complex datatype.  The dot operator is used with complex datatypes to access functionality of that datatype.

~~~
// Strings.

#include <iostream>

using namespace std;

int main () {
  string s = "hi;  // Declares a string s and initializes it to "hi".
  string t;        // Declares a string t and initializes it to empty.

  cout << s.size();  // Prints 2.
  cout << t.size();  // Prints 0.
}
~~~

## Additional Reading

* [Variables and Types][1]

[1]: http://www.cplusplus.com/doc/tutorial/variables/

