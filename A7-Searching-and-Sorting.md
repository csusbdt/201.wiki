## Assignment Folder

Place source code files for this assignment in a folder named _searching_ within your Cloud9 workspace.

## Exercise 1: Linear Search (10 points)

~~~
int search(int a[], int size, int k);
~~~

Implement a function that searches for a given value k in an array of integers. Do not assume the values are in order. If the value is found, the function returns the index of the value in the array; otherwise it returns -1. For example, for v = (-2, 4, 18, 6, -10) and k = 1, the function returns -1. and for k = 4 it returns 1. A declaration of the function is given above. Include test code with assertions.

## Exercise 2: Binary search (20 points)

~~~
bool binarySearch(int a[], int size, int k);
~~~

Write a function called binarySearch that finds an occurrence of an integer _k_ in an array _a_ using binary search. The function signature is given above. Write your own implementation of binary search; do not use the search function available in the C++ standard library.

Binary search assumes that the sequence of values (stored in a vector in our case) is either non-decreasing or non-increasing. Assume that the vector passed into binarySearch is non-decreasing, which means that each value beyond the first is either equal to or greater than the previous value.

Binary search is a natural search technique when the collection of items is stored in order. It is roughly the technique you would use to look up the meaning of a word in a dictionary or find a phone number in a telephone book.

Write test code that thoroughly tests your function. Express your tests using assertions.

## Exercise 3: More Binary Search (20 points)

~~~
int binarySearch(int a[], int size, int k);
~~~

Implement a function that uses binary search to find the index position of a given value k in an array of integers whose elements are in strictly increasing order. searches for a given value k in an array of integers. If the value is found, the function returns the index of the value in the array; otherwise it returns -1. For example, for v = (-2, 4, 5, 6, 8) and k = 1, the function returns -1. and for k = 4 it returns 1. A declaration of the function is given above. Include test code with assertions.

## Exercise 4: Sorting (20 points)

~~~
void mysort(vector<int> & v);
~~~

Write a function called mysort that rearranges elements of a vector v so that they form an increasing sequence of values. Allow for different vector positions to contain the same value.

Develop your own sorting algorithm; do not use a predefined sort routine from the standard library.

Implement a simple sorting algorithm rather than an efficient algorithm.

Write code that thoroughly tests your function. Express your tests using assertions.

## Exercise 5: Comparison (20 points)

For this exercise, create 2 programs defined in files _slow.cpp_ and _fast.cpp_.

In slow.cpp, generate a random vector of size 100,000 and pass it to your sorting algorithm. Run the program and observe that it never ends. Press CTRL C to terminate the process.

In fast.cpp, generate a random vector of size 100,000 and pass it to the sort routine that is part of the C++ standard library. The following code shows how you would call the sort function on a vector v.

~~~
sort(v.begin(), v.end());
~~~

If the above line fails to compile, you may need to include the algorithm header as follows.

~~~
#include <algorithm>
~~~

Run fast.cpp and notice how quickly it terminates. The reason for this is that the sorting function in the standard library is using is more efficient than the one you produced. How quickly algorithms terminate is within an area of computer science referred to as complexity theory.

## Submit Your Work

Submit your work by sending the url of your Cloud9 workspace to the teaching assistant and CC me.  The subject line of your email should be _201 Assignment: Searching and Sorting_.
