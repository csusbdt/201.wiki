## Reading

[Statements and Flow Control](http://www.cplusplus.com/doc/tutorial/control/)

## Branches

* if-else statements
* Braces can be used to define sub-statements.
* switch statements

## Loops

* while loop
* do while loop
* for loop

Example of a range-based for loop:
~~~
#include <iostream>

using namespace std;

int main() {
    string s = "This is it.";
    for (char c : s) {
        cout << c << endl;
    }
}
~~~

* continue statements
* break statements inside loops
