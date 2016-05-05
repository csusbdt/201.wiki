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

See [numeric_limits](http://www.cplusplus.com/reference/limits/numeric_limits/) for a way of determining minimum and maximum values that a C++ type can represent.  Note that these may change based on the target hardware.

Use __sizeof()__ to determine the size of a variable in bytes.

~~~
cout << sizeof(int) << endl;  // normally prints 4

int k;
cout << sizeof(k) << endl;  // normally prints 4
~~~

## Variable initialization

There are various ways to initialize variables; the following shows one way and contrasts with an uninitialized variable.

~~~
#include <iostream>

using namespace std;

int main () {
  int k = 3;  // Declares an integer k and initializes it to 3.
  int n;      // Declares an integer n with an undetermined value.

  cout << k;  // prints 3
  cout << n;  // output undetermined
}
~~~

## Literal constants

The number 75 in the following code is called a literal constant.

~~~
k = 16;
~~~

The following illustrates how to represent the number 16 using three different bases.

~~~
16        // decimal      -- base 10
020       // octal        -- base 8
0x10      // hexadecimal  -- base 16
~~~

~~~
cout << 16;   // Prints "16".
cout << 020;  // Prints "16".
cout << 0x10; // Prints "16".
~~~

WARNING: if you precede an integer literal with a zero, the compiler assumes it's an octal value.  This could lead to bugs.

## Strings

A string is not a primitive datatype; it is a complex datatype.  The dot operator is used with complex datatypes to access functionality of that datatype. The code below illustrates how to declare strings and work with them.

~~~
#include <iostream>

using namespace std;

int main () {
  string s = "hi;  // Declares a string s and initializes it to "hi".
  string t;        // Declares a string t and initializes it to empty.

  cout << s.size();  // Prints "2".
  cout << t.size();  // Prints "0".

  s += " bob";
  cout << s;  // Prints "hi bob".

  // Use substr(start_index, number_of_chars) to extract substrings.
  cout << s.substr(3, 0); // Prints "bo".
}
~~~

The type _char_ is a primitive type; it represents a single byte that can be treated as a character (letter, number, punctuation).  Strings are made up of sequences of chars.

~~~
char c = 'x';  // Character literals are demarcated with apostrophes.

const char * s = "xyz";  // String literals are demarcated with quotes.

// Special characters -- such as the new line character -- start with 
// a backslash and are followed by one or more other characters.
const char * t = "Dear John,\nHow are you?\n"; // '\n' is a newline character.

// To include a backslash in a string you need to escape it with a backslash.
cout << "\\"; // prints a single backslash

// To include a quote in a string you need to escape it with a backslash.
cout << "\""; // prints a single quote character

// String literals can be spread out into multiple chunks across multiple lines.
cout << "This is "  "a single "
        "line of characters\n";
~~~

## Constants

The following illustrates different ways of defining and using constant values in a program.

~~~
cout << 2 * 3.1415926 * r << endl;

const double pi = 3.1415926;
cout << 2 * pi * r << endl;

#define PI 3.1415926
cout << 2 * PI * r << endl;
~~~

## Assignment operator

~~~
int k;
k = 3;  // Assigns the value of 3 to k.

int n;
n = k;  // Assigns to n the value represented by k.

int m;
m = n = k = 3;  // They're all set to 3.
~~~

## Arithmetic operators

~~~
int k = 3;
k = k + 1; // k becomes 4.
k += 2;    // k becomes 6.
++k;       // k becomes 7.
k++;       // k becomes 8.
--k;       // k becomes 7.

cout << ++k;  // Prints 8 because increment is done before k is used.
cout << k++;  // Prints 8 because increment is done after k is used.
cout << k;    // Prints 9.

int n = 2;
n = n * 2;  // n becomes 4
n *= 2;     // n becomes 8
n /= 2;     // n becomes 4

cout << 5 % 2;  // Prints 1 because 5 divided by 2 produces a remainder of 1.

cout << 5 / 2;   // Prints 2 because numerator and denominator are both integers.
cout << 5 / 2.0; // Prints 2.5 because numerator and/or denominator are floating point numbers.
~~~

## Boolean operators

 a | b | a &amp;&amp; b
:-:|:-:|:-------------:
 T | T | T
 T | F | F
 F | T | F
 F | F | F

 a | b | a &#124;&#124; b
:-:|:-:|:---------------:
 T | T | T
 T | F | T
 F | T | T
 F | F | F

 a | !a 
:-:|:--:
 T | F
 F | T

## Operator precedence

* See table in [Operators](http://www.cplusplus.com/doc/tutorial/operators/)

## Streams

identifier | description                                | redirect from/to file
-----------|--------------------------------------------|------------------------------------------------
    cin    | standard input stream; keyboard by default | `./a.out < file.txt`
   cout    | standard output stream; console by default | `./a.out > file.txt`<br>(use >> to concatenate)
   cerr    | standard error stream; console by default  | `./a.out 2> file.txt`

~~~
#include <iostream>

using namespace std;

int main() {
    cout << "Enter an integer: ";
    int n;
    cin >> n; // This will extract an integer from the input stream and copy into n.

    cout << "Enter a floating point number: ";
    double x;
    cin >> x; // This will extract a double from the input stream and copy into x.

    cout << "Enter a line with spaces between words:" << endl;
    string s;
    getline(cin, s);  // This will extract characters until end of line or end of file and copy into s.
}
~~~

Use __stringstream__ to convert a string into a stream.  See the following.

~~~
#include <iostream>
#include <sstream>
#include <cassert>

using namespace std;

int main() {
    stringstream ss("Amount: 4");

    string s;
    ss >> s;
    assert(s == "Amount:");

    int i;
    ss >> i;
    assert(i == 4);

    cout << "All tests passed." << endl;
}
~~~

## Additional Reading

* [Variables and Types][1]
* [Constants][2]
* [Operators][3]
* [Basic Input/Output][4]

[1]: http://www.cplusplus.com/doc/tutorial/variables/
[2]: http://www.cplusplus.com/doc/tutorial/constants/
[3]: http://www.cplusplus.com/doc/tutorial/operators/
[4]: http://www.cplusplus.com/doc/tutorial/basic_io/
