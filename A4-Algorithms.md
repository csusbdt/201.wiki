
## Exercise 9: Unit conversion (10 points)

Write a console program that converts meters into feet and inches. The program starts by asking the user for a measurement in meters. The program should accept a floating point number. After getting the number, the program computes the number of feet and inches equal to the specified number of meters. The program outputs feet and inches as whole numbers. The program should round the number of inches correctly. Test that your program produces the following outputs for the given inputs.

 Input |  Output
-------|----------
   1   | 3 ft 3 in
   2   | 6 ft 7 in
0.3049 | 1 ft 0 in
0.3048 | 1 ft 0 in
0.3047 | 1 ft 0 in

Note: There are 39.3700787 inches in a meter.

Hint: Read meters into a double. Convert to integer inches, adding .5 to round result to nearest whole inches.
