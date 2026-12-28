# Product of Array Except Self

### Medium

## Problem

Problem List
Problem List

Pending...Judging...Cancel
Speed Up

Debugging...

255:07:46

Alla_Venkata_Sri_KarthikeyaAccess all features with our Premium subscription!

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

Accepted
Accepted

Editorial
Editorial

Solutions
Solutions

Submissions
Submissions

Code
Code

Testcase
Testcase

Test Result
Test Result

All Submissions

Accepted25 / 25 testcases passed

Alla_Venkata_Sri_Karthikeya
submitted at Dec 28, 2026 18:52

Go Premium and Save 56%
✨ Unlock the full LeetCode experience for just ₹666.58/mo.

Runtime

3ms
Beats31.91%

Memory

41.50MB
Beats34.66%

Code
C++

1class Solution {
2public:
3    vector<int> productExceptSelf(vector<int>& nums) {
4      int c=count(nums.begin(),nums.end(),0);
5      if(c>1)
6      {
7        return vector<int>(nums.size(),0);
8      }
9      long long p=1;
10      for(int i=0;i<nums.size();i++)
11      {
12            if(nums[i]!=0)
13            {
14                p*=nums[i];
15            }
16      }
17      vector<int>k;
18      for(int i=0;i<nums.size();i++)
19      {
20            if(nums[i]!=0)
21            {
22                if(c==1)
23                k.push_back(0);
24                else
25                k.push_back(p/nums[i]);
26            }
27            else
28            {
29                k.push_back(p);
30            }
31      }
32      return k;
33    }
34};

View more

More challenges

42. Trapping Rain Water
152. Maximum Product Subarray
2163. Minimum Difference in Sums After Removal of Elements

0/5

Runtime
Memory
Notes

28
Accepted
a few seconds ago

C++

3 ms

41.5 MB

Notes

27
Accepted
a few seconds ago

C++

3 ms

41.8 MB

Notes

26
Accepted
a few seconds ago

C++

4 ms

41.6 MB

Notes

25
Accepted
2 minutes ago

C++

3 ms

41.9 MB

Notes

24
Accepted
2 minutes ago

C++

2 ms

41.7 MB

Notes

23
Accepted
3 minutes ago

C++

2 ms

40.2 MB

Notes

22
Accepted
4 minutes ago

C++

2 ms

41.7 MB

Notes

21
Accepted
4 minutes ago

C++

5 ms

41.6 MB

Notes

20
Accepted
5 minutes ago

C++

4 ms

41.8 MB

Notes

19
Accepted
9 minutes ago

C++

3 ms

41.6 MB

Notes

18
Accepted
9 minutes ago

C++

2 ms

41.8 MB

Notes

17
Accepted
9 minutes ago

C++

4 ms

41.6 MB

Notes

16
Accepted
9 minutes ago

C++

3 ms

41.6 MB

Notes

15
Accepted
9 minutes ago

C++

4 ms

41.7 MB

Notes

14
Accepted
10 minutes ago

C++

4 ms

41.5 MB

Notes

13
Accepted
10 minutes ago

C++

4 ms

41.8 MB

Notes

12
Accepted
10 minutes ago

C++

3 ms

41.5 MB

Notes

11
Accepted
18 minutes ago

C++

3 ms

41.8 MB

Notes

10
Accepted
19 minutes ago

C++

2 ms

41.6 MB

Notes

9
Accepted
19 minutes ago

C++

3 ms

41.7 MB

Notes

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

class Solution {
public:
vector<int> productExceptSelf(vector<int>& nums) {
int c=count(nums.begin(),nums.end(),0);
if(c>1)
{
return vector<int>(nums.size(),0);
}
long long p=1;
for(int i=0;i<nums.size();i++)
{
if(nums[i]!=0)
{
p*=nums[i];
}
}
vector<int>k;
for(int i=0;i<nums.size();i++)

In the editor, Tab inserts indentation. Press Ctrl+M to toggle whether Tab moves focus out of the editor. Press Ctrl+' to run the code. Press Ctrl+Enter to submit.
Saved
Ln 1, Col 1

You must run your code first

FindHeaderBarSize
FindTabBarSize
FindBorderBarSize

Submission finished: Accepted, 25 / 25 testcases passed

## Problem Link

[Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/)
