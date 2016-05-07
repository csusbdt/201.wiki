## Single dimensional arrays

An array is a sequence of values stored in computer memory.  The following code show one way to declare an array initialized to store 5 specific integers.

~~~
int a[] = { 3, 22, 5, 14, 6 };
~~~

Values in the array are indexed starting with 0.  In the above example, the value in position 0 is 3, the value in position 1 is 22, that value in position 2 is 5, and so on.

Remember: array indexes always start at 0.

You can access the values in an array using the syntax `a[i]` where `i` is an integer greater than or equal to 0 and less than the number of values in the array.  The following code will print all of the values of the example array give above.

~~~
cout << a[0];  // prints 3
cout << a[1];  // prints 22
cout << a[2];  // prints 5
cout << a[3];  // prints 14
cout << a[4];  // prints 6
~~~

Typically, one uses loops to access the values in an array.  The following code shows an alternative way to print the 5 values in the array given above using a _for_ loop.

~~~
for (int i = 0; i < 5; ++i) {
    cout << a[i];
}
~~~

Notice that the index is now an integer variable rather than a integer literal.

## Multi-dimensional arrays

~~~
#include <iostream>
#include <cassert>

using namespace std;

int main() {
    int a[3][4] { };

    for (int r = 0; r < 3; ++r) {
        for (int c = 0; c < 4; ++c) {
            assert(a[r][c] == 0);
        }
    }
}
~~~

## Standard library arrays

~~~
#include <iostream>
#include <cassert>
#include <array>

using namespace std;

int main() {
    array<int, 3> a { 1, 2, 3 };

    assert(a.size() == 3);

    assert(a[0] == 1);
    assert(a[1] == 2);
    assert(a[2] == 3);

    for (int k : a) {
        cout << k << endl;
    }
}
~~~

## Additional reading

[Arrays](http://www.cplusplus.com/doc/tutorial/arrays/)

