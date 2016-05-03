## Learning Objectives of this Assignment

* Learn how to work from the Linux command line.
* Learn a simple approach to compile and run console programs written in C++.

## Preparation

You will submit your assignments using a [Cloud9](https://c9.io/) workspace.  To get set up, do the following.

* Create a free Cloud9 account.
* Create a Cloud9 workspace named cse201 using the C/C++ project type.
* Share your cse201 workspace with the teaching assistant Juan Nevares and me. My Cloud9 id is _csusbdt_ and Juan's id is _jnevares_.

Although you will submit your work using Cloud9, there are several other environments that you can work in, which are described as follows.

__1) On a Lab Machine__

The lab rooms (JB 358 and 359) contain computers that are running the Linux operating system.
You can simply log into one of these computers and work in the lab.  You can also access Cloud9 from these computers.

The lab instructor will give you a username and password for these computers, or will explain how to get one. 

__2) On a Lab Machine but Remotely__

You can also work on a lab computer from a remote computer. You have 2 choices for working on a lab machine remotely.

* [How to work remotely using SSH](http://csusbdt.github.com/201b/ssh.html) Gives access to console interface only.
* [How to use SSH X11 Forwarding](http://cse.csusb.edu/labs/#how-to-access-the-lab-computers-remotely) Gives access to GUI interface.

__3) In OS X__

You can easily use a Mac to do the assignments in this course. However, you will need to install Xcode to have access to a C++ compiler. You can get XCode for free from the App Store.

On a Mac, I recommend that you use work from the command line in the way that I demonstrate in lecture
rather than using the graphical user interface of XCode. However, it is good to learn the XCode graphical interface, so you have the time and interest, I encourage you to do this.

__4) In Linux__

If you have access to a computer that runs the Linux operating system, you will need to install the GNU C++ compiler if not already installed. Try the following command to find out.

~~~~
c++ -v
~~~~

If the above command is not found, then you need to install the GNU C++ compiler. How you do this depends on your system. If you have a GUI-based package manager, you can use that. If your system uses <code>yum</code>, then run the following.

~~~~
yum install gcc-c++
~~~~

If your system uses _apt-get_, then run the following.

~~~~
apt-get install gcc-c++
~~~~

There are also other possible ways to install the Gnu C++ compiler, which are not covered here.

__5) In Windows__

Doing the work in this course on a Windows computer is more complicated than the other options.  The simplest way to work from Windows is to use Cloud9 as described above.

If you want to do the assignments in this course directly on a Windows computer, there are several free alternatives. One alternative is to use the student edition of Visual Studio called Visual Studio Express (for desktop development). Another alternative is to use an open source development system such as CodeBlocks or other IDE. You can also install MinGW and work in a UNIX-like environment from the command line.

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