## Learning Objectives of this Assignment

* Learn how to work from the Linux command line.
* Learn a simple approach to compile and run console programs written in C++.

## Preparation

You will submit your assignments using a [Cloud9](https://c9.io/) workspace.  To get set up, do the following.

* Create a free Cloud9 account.
* Create a Cloud9 workspace named cse201 using the C/C++ project type.
* Share your cse201 workspace with the teaching assistant Juan Nevares and me. My Cloud9 id is _csusbdt_ and Juan's id is _jnevares_.

## Learn the Command Line Interface (20 points)

Complete the interactive [Codecademy command line tutorial](https://www.codecademy.com/en/courses/learn-the-command-line). You will need to create a free account with Codecademy for this purpose.

One helpful feature of the terminal window is called _command completion_. If you press tab in the command line, the system will try to complete what you are typing by looking for a matching filename.

Another helpful feature is called _command history_. This feature allows you to access a record of commands that you previously entered. Use the up and down arrow keys to scroll through the command history. Press enter at any previously entered command to run it again.

## Learn How to Use a Text Editor

Practice creating files with one of the text editors available on your system.

If you are working directly on a lab computer (not through SSH), then you can run programs that create windows, 
such as the text-editor called _gedit_. However, if you are working on a lab computer remotely (through SSH),
then you can not run programs that create windows, because the ssh program only gives you a text-based interface to the remote system. In this case, you need to use a text editor that runs inside a console window, such as _vi_ or _nano_.

> A program that creates a window is said to have a graphical user interface (GUI). In the early days of computers, GUIs did not exist, so all interaction with the computer was through character-based interfaces.

Nano is easier to understand than vi, but vi is the traditional text editor that comes pre-installed on practically all UNIX-like operating systems. For this reason, vi is an important tool for system administrators.

### Experience Working with C++ (10 points)

This section explains how to write, compile and run a simple C++ console program from the Linux command line. When the program runs, it prints _hello_.

Create a file named _hello.cpp_ with the following contents.

~~~
#include <iostream>

using namespace std;

int main(int argc, char * args[]) {
    cout << "hello\n";
}
~~~

From a terminal window, run the following command to compile _hello.cpp_.

~~~
c++ hello.cpp
~~~

The above command generates an executable file named _a.out_. To run this file, issue the following from the command line.

~~~
./a.out
~~~

Modify the source code in _hello.cpp_ so that it displays _Hello, Alice._ Test that your changes produce an executable file that runs as expected.

To use features that are part of the C++11 standard, use the following.

~~~
c++ hello.cpp -std=c++11
~~~

## Submit Your Work

To complete this lab, send an email to the teaching assistant that includes a link to your Codecademy profile and the URL of your Cloud9 cse201 workspace.  The subject line of your email should be __201 Assignment: Command Line__.

For full credit on this assignment, your Codecademy profile should list _Learn the Command Line_ as a completed skill and the hello program in your Cloud9 workspace should compile and run.

To get the Codecademy profile link, after completing all the exercises, you must:

1. Log in to Codecademy.
2. Move the mouse towards the upper-right hand corner of the screen. You should see a colorful, pixel icon that you can click on.
3. It should contain options to "View Profile" or Logout. Click on "View Profile".
4. After you are on your profile, copy the URL on top of the browser screen.

To get your Cloud9 cse201 Environment link:

After logging into Cloud9, open your cse201 workspace by clicking the Green _Open_ button.  Then copy the URL on top of the browser screen. It should look like the following: `https://ide.c9.io/[cloud9_id]/cse201`, where `[cloud9_id]` is represented as the username you chose when you made the account.