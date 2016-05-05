## Data input and output

~~~
cout << "What is the temperature? ";
int temperature;
cin >> temperature;
~~~

## _If_ statement

~~~
if (temperature <= 32) {
    cout << "Water will freeze." << endl;
}

if (temperature > 32) {
    cout << "Ice will melt." << endl;
}
~~~

## _If-else_ statement

~~~
cout << "What is the temperature? ";
int temperature;
cin >> temperature;

if (temperature <= 32) {
    cout << "Water will freeze." << endl;
} else {
    cout << "Ice will melt." << endl;
}
~~~


~~~
cout << "What is the temperature? ";
int temperature;
cin >> temperature;

if (temperature <= 32) {
    cout << "It's freezing." << endl;
else if (temperature <= 60) {
    cout << "It's cool." << endl;
} else {
    cout << "It's warm." << endl;
}
~~~


## Additional reading

* [Statements and Flow Control](http://www.cplusplus.com/doc/tutorial/control/)

