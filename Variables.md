## Variables

A variable names of a portion of memory that represents a value.

Variable names start with a letter or an underscore.  After the first character, variable names may also include digits.  Reserved words that can not be used for variable names.  These include _for_, _if_, _while_ and other names that are part of the C++ language.  See 

* Case sensitivity

## Types

* Fundamental types (See table in [Variables and Types](http://www.cplusplus.com/doc/tutorial/variables/).)
* See [numeric_limits](http://www.cplusplus.com/reference/limits/numeric_limits/).

The following code taken from [Variables and Types](http://www.cplusplus.com/doc/tutorial/variables/).

~~~
// initialization of variables

#include <iostream>

using namespace std;

int main () {
  int a=5;               // initial value: 5
  int b(3);              // initial value: 3
  int c{2};              // initial value: 2
  int result;            // initial value undetermined

  a = a + b;
  result = a - c;
  cout << result;

  return 0;
}
~~~

## auto and decltype

~~~
auto k = 3;     // k is of type int.
decltype(k) p;  // p has the same type as k.
~~~

## Strings

* Different ways to declare and initialize strings.
* Difference between endl and \n.

## Additional Reading

* [Variables and Types][1]

[1]: http://www.cplusplus.com/doc/tutorial/variables/

