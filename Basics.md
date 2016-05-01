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

## Literal Constants

The number 5 in the following code is called a literal constant.

~~~
k = 5;
~~~

The following illustrates how to represent the number 75 using three different bases.

~~~
16        // decimal      -- base 10
020       // octal        -- base 8
0x10      // hexadecimal  -- base 16
~~~

WARNING: if you precede an integer literal with a zero, the compiler assumes it's an octal value.  This could lead to bugs.

Use __sizeof()__ to determine the size of a variable.

~~~
cout << sizeof(int) << endl;  // should print 4

int k;
cout << sizeof(k) << endl;  // should print 4
~~~

## Character and string literals

The following are examples of character and string literals.

~~~
char c = 'x';  // character literal

const char * s = "xyz";  // character string literal 

const char * t = "Dear John,\nHow are you?\n"; // In a string literal, \n is a newline character.

cout << "\\"; // prints a single backslash

cout << "\""; // prints a single quote character

cout << "This is "  "a single "
        "line of characters\n";

~~~

## Multi-byte characters

~~~
#include <iostream>

using namespace std;

int main() {
        cout << sizeof("hi")         << endl;  //  3 bytes; ascii characters
        cout << sizeof(u8"hi")       << endl;  //  3 bytes; utf8 characters
        cout << sizeof(u8"\xce\xa3") << endl;  //  3 bytes; utf8 characters
        cout << u8"\xce\xa3"         << endl;  //  prints greek letter sigma
        cout << sizeof(u"hi")        << endl;  //  6 bytes; char16_t characters
        cout << sizeof(U"hi")        << endl;  // 12 bytes; char32_t characters
        cout << sizeof(L"hi")        << endl;  // 12 bytes; wchar_t characters
}
~~~

## Constants

The following illustrates different ways of using a constant value in a program.

~~~
cout << 2 * 3.1415926 * r << endl;

const double pi = 3.1415926;
cout << 2 * pi * r << endl;

#define PI 3.1415926
cout << 2 * PI * r << endl;
~~~


## Additional Reading

* [Variables and Types][1]
* [Constants][2]

[1]: http://www.cplusplus.com/doc/tutorial/variables/
[2]: http://www.cplusplus.com/doc/tutorial/constants/

