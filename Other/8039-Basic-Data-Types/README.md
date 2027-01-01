# Basic Data Types

## Problem

|
Prepare
C++
Introduction
Basic Data Types

Exit Full Screen View

Problem
Submissions
Leaderboard
Discussions
Editorial

Some C++ data types, their format specifiers, and their most common bit widths are as follows:

Int ("%d"): 32 Bit integer

Long ("%ld"): 64 bit integer

Char ("%c"): Character type

Float ("%f"): 32 bit real value

Double ("%lf"): 64 bit real value

Reading

To read a data type, use the following syntax:

scanf("`format_specifier`", &val)

For example, to read a character followed by a double:

char ch;
double d;
scanf("%c %lf", &ch, &d);

For the moment, we can ignore the spacing between format specifiers.

Printing

To print a data type, use the following syntax:

printf("`format_specifier`", val)

For example, to print a character followed by a double:

char ch = 'd';
double d = 234.432;
printf("%c %lf", ch, d);

Note: You can also use cin and cout instead of scanf and printf; however, if you are taking a million numbers as input and printing a million lines, it is faster to use scanf and printf.

Input Format

Input consists of the following space-separated values: int, long, char, float, and double, respectively.

Output Format

Print each element on a new line in the same order it was received as input. Note that the floating point value should be correct up to 3 decimal places and the double to 9 decimal places.

Sample Input

3 12345678912345 a 334.23 14049.30493

Sample Output

3
12345678912345
a
334.230
14049.304930000

Explanation

Print int ,

followed by long ,

followed by char ,

followed by float ,

followed by double .

Change Theme

LanguageC++20

1

2

3

4

5

6

7

8

9

10

11

12

13

14

15

16

17

18

19

20

21

22

23

24

25

#include <iostream>
#include<iomanip>
using namespace std;

int main() {
int a;
long long b;
char c;
float d;
double e;
cin >> a;
cout << a << "\n";
cin >> b;
cout << b << "\n";
cin >> c;
cout << c << "\n";
cin >> d;
cout << fixed << setprecision(3) << d << "\n";
cin >> e;
cout << fixed << setprecision(9) << e << "\n";

return 0;
}

Line: 25 Col: 1

Test against custom input

CongratulationsYou solved this challenge. Would you like to challenge your friends?

Next Challenge

Compiler Message
Success

Input (stdin)
3 12345678912345 a 334.23 14049.30493

Expected Output
3

12345678912345

a

334.230

14049.304930000

## Problem Link

[Basic Data Types](https://www.hackerrank.com/challenges/c-tutorial-basic-data-types/problem)
