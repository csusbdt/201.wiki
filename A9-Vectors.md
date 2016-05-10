## Assignment Folder

Place source code files for this assignment in a folder named _vectors_ within your Cloud9 workspace. The files should be named as _ex1.cpp_ for exercise 1, _ex2.cpp_ for exercise 2, and so on.

## Exercise 1: Finding the maximum value (10 points)

~~~
int mymaximum(const vector<int> & v);
~~~

Provide an implementation of the mymaximum function whose declaration is shown above. The only argument of the function is a vector _v_ of int. The function returns the largest int that is in the vector _v_.

Write test code that thoroughly tests the function. The test code should use assertions.

## Exercise 2: Appending integers (10 points)

~~~
void append(vector<int> & v, int n);
~~~

Provide an implementation of the function whose declaration is shown above. The first argument of the function is a vector of int and the second argument is the number of consecutive integers to append to the vector starting from 0 and ending at n - 1. The function appends onto the vector v the values 0, 1, 2, ..., n - 1. (Hint: use the _push\_back_ function of vector to append these values to v.) (5 points)

Write test code that thoroughly tests the function. The test code should use assertions.

## Exercise 3: Appending vectors (10 points)

~~~
void appendVector(vector<int> & v, const vector<int> & w);
~~~

Provide an implementation of the appendVector function whose declaration is shown above. Both arguments of the function are vectors of int. The function should modify vector v by appending to it all the elements of w. For example, if v = (4, 2, 5) and w = (11, 3), then v will become (4, 2, 5, 11, 3) as a result of calling the function. Hint: the vector class has a function called push_back that appends values passed into it.

Write test code that thoroughly tests the function. The test code should use assertions.

## Exercise 4: Vector insertion (10 points)

Suppose a vector v contains a sequence of integers ordered from lowest to highest. For example, v might contain the values 3, 6, 7, 12. Write a function called insert that takes this vector v as a first argument and an integer k as the second argument. The function inserts k into the vector so that it preserves the order of elements. For example, if v were (3, 6, 7, 12) and k were 5, then after calling the function, v would be (3, 5, 6, 7, 12). In your implementation of insert, do not use the insert function of the vector class (v.insert).

Write test code that thoroughly tests the function. The test code should use assertions.

## Exercise 5: Counting occurrences (10 points)

~~~
int countOccurrences(const vector<int> & v, int k);
~~~

Implement the function countOccurrences whose declaration appears above. The first argument of the function is a vector v of integers and the second argument is an integer k. The function returns the number of times k occurs in v.

Write test code that thoroughly tests the function. The test code should use assertions.

## Exercise 6: Identical Vectors (10 points)

~~~
bool areIdentical(const vector<int> & a, const vector<int> & b);
~~~

Write a predicate function that checks whether two vectors are identical (contain exactly the same elements in the same order). A declaration of the function is shown above. The function returns true if the two vectors are identical; otherwise it returns false.

Write test code that tests every statement in the function. Use assertions in your test code.

## Exercise 7: Unlucky Vectors (10 points)

~~~
bool isUnlucky(vector<int> & v);
~~~

Implement a function that determines if the unlucky number 13 appears in a vector. The function returns true if 13 appears in the vector at least once; otherwise it returns false. 

Write test code that tests every statement in the function. Use assertions in your test code.

## Exercise 8: Ordered Vectors (10 points)

~~~
bool isStrictlyIncreasing(const vector<int> & v);
~~~

Write a predicate function called isStrictlyIncreasing that checks whether a vector of integers contains values that are in strictly increasing order. A declaration of the function is shown above. The function returns true if the elements are in strictly increasing order; otherwise it returns false. For example, it will return true for (-2, 4, 5, 6, 8) and it will return false for (3, 4, 6, 6, 9).

Write test code that tests every statement in the function. Use assertions in your test code.

## Exercise 9: Probability of a prime number (10 points)

~~~
int countPrimes(const vector<Number> & v);
~~~

Write a function named countPrimes that takes a vector of Number class instances and returns the number of prime numbers in the the vector. Use the Number class you defined in the [[A8 Classes]] assignment. The declaration of countPrimes is given above.

Use the following code for your main function.

~~~
int main() {
        srand(time(0));
        int N = 1000000;
        vector<Number> v;
        for (int i = 0; i < N; ++i) {
                int r;
                do { r = rand(); } while (r < 2); // Make sure r is not 0 or 1.
                v.push_back(Number(r));
        }
        cout    << "The percentage of primes in [2, " << N << ") is "
                << countPrimes(v) / (double) N 
                << endl;
}
~~~

## Exercise 10: Probability of a lucky number (10 points)

Do the problem 9 exercise again but instead of counting prime numbers, count lucky numbers (as defined in the [[A8 Classes]] assignment).

## Submit Your Work

Submit your work by sending the url of your Cloud9 workspace to the teaching assistant.  The subject line of your email should be _201 Assignment: Vectors_.

## Example quiz questions

1) Any of the above problems may appear on a quiz.

2) Any of the problems from [[A6 Arrays]] formulated with vectors may appear on a quiz.

3) Any of the problems from [[A7 Searching and Sorting]] formulated with vectors may appear on a quiz.

4) Implement a function that replaces in a vector each occurrence of the number 0 with the
number 1 and the number 13 with the number 7 and leaves all other values unchanged. For
example, the function would convert (13, 1, 0, 26, 7) to (7, 1, 1, 26, 7). A declaration of the
function is as follows.

~~~
void cleanse(vector<int> & v);
~~~
