LeetCode 1480 – Running Sum of 1D Array

- Difficulty: Easy
- Topic: Arrays
- Language: Java

Problem Description

Given an array "nums", calculate the running sum of the array.

The running sum at each index is obtained by adding the current element to the sum of all previous elements.

Example:

Input: [1, 2, 3, 4]

Output: [1, 3, 6, 10]

Approach 1: In-place Modification

In this approach, we start traversing the array from index 1.

At each position, we add the previous element to the current element. Since the previous element already stores the running sum, we get the required result.

Complexity Analysis:

- Time Complexity: O(n)
- Space Complexity: O(1)

Approach 2: Using a Separate Sum Variable

In this approach, we initialize a variable named "sum" with 0.

We traverse the array from the first element. At every position, we add the current element to the sum variable and update the current array element with the new sum.

We continue this process until all elements are traversed.

Complexity Analysis:

- Time Complexity: O(n)
- Space Complexity: O(1)

Learning Outcome

Learned how to calculate the running sum of an array using two different approaches and understood how in-place array modification works.