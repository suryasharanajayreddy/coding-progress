# Assign Umbrella on Rainy Days

### Easy

## Problem

Problem List
Problem List

Pending...Judging...Cancel
Speed Up

Debugging...

177:32:59

Surya Sharan Ajay Reddy ChintaAccess all features with our Premium subscription!

My Lists

Favorites

Notes

Progress

Points

Try New Features

Orders

My Playgrounds

Settings

Appearance

Appearance

System Default

Light

Dark

Sign Out

System Default

Light

Dark

Premium

Description
Description

Editorial
Editorial

Solutions
Solutions

Submissions
Submissions

Testcase
Testcase

Test Result
Test Result

Accepted
Accepted

Code
Code

Runtime
Memory
Notes

11
Accepted
a few seconds ago

C++

4 ms

37.4 MB

Notes

10
Accepted
a few seconds ago

C++

8 ms

37.7 MB

Notes

9
Accepted
2 minutes ago

C++

5 ms

37.6 MB

Notes

8
Accepted
3 minutes ago

C++

5 ms

37.7 MB

Notes

7
Accepted
3 minutes ago

C++

4 ms

37.9 MB

Notes

6
Accepted
3 minutes ago

C++

7 ms

38 MB

Notes

5
Accepted
3 minutes ago

C++

6 ms

37.8 MB

Notes

4
Accepted
3 minutes ago

C++

3 ms

37.9 MB

Notes

3
Wrong Answer
14 minutes ago

C++

N/A

N/A

Notes

2
Wrong Answer
31 minutes ago

C++

N/A

N/A

Notes

1
Wrong Answer
37 minutes ago

C++

N/A

N/A

Notes

All Submissions

Accepted999 / 999 testcases passed

Surya Sharan Ajay Reddy Chinta
submitted at Dec 30, 2026 12:47

Go Premium and Save 56%
✨ Unlock the full LeetCode experience for just ₹666.58/mo.

Runtime

4ms
Beats63.38%

Memory

37.36MB
Beats56.67%

Code
C++

1class Solution {
2public:
3    vector<string> assignUmbrella(vector<int>& rain) {
4        vector<string> s;
5        int count = 0;
6        int alicecount = 0, bobcount = 0;
7        for(int i = 0; i < rain.size(); i++) {
8            if(rain[i] == 0) s.push_back("None");
9            else {
10                if(rain.size() - 1 > i && rain[i + 1] == 1 && alicecount <= bobcount) {
11                        s.push_back("Alice");
12                        alicecount++;
13                }
14                else {
15                        s.push_back("Bob");
16                        bobcount++;
17                }
18            }
19        }
20        return s;
21    }
22};

View more

More challenges

3411. Maximum Subarray With Equal Products
3804. Number of Centered Subarrays
3821. Find Nth Smallest Integer With K One Bits

0/5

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

class Solution {
public:
vector<string> assignUmbrella(vector<int>& rain) {
vector<string> s;
int count = 0;
int alicecount = 0, bobcount = 0;
for(int i = 0; i < rain.size(); i++) {
if(rain[i] == 0) s.push_back("None");
else {
if(rain.size() - 1 > i && rain[i + 1] == 1 && alicecount <= bobcount) {
s.push_back("Alice");
alicecount++;
}
else {
s.push_back("Bob");
bobcount++;
}
}
}
return s;
}
};

In the editor, Tab inserts indentation. Press Ctrl+M to toggle whether Tab moves focus out of the editor. Press Ctrl+' to run the code. Press Ctrl+Enter to submit.
Saved
Ln 1, Col 1

FindHeaderBarSize
FindTabBarSize
FindBorderBarSize

Submission finished: Accepted, 999 / 999 testcases passed

## Problem Link

[Assign Umbrella on Rainy Days](https://leetcode.com/problems/assign-umbrella-on-rainy-days/)
