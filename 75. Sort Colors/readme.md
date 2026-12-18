You are given an array nums with n objects colored red, white, or blue, sort them in-place so that objects of the same color are adjacent, with the colors in the order red, white, and blue.

We will use the integers 0, 1, and 2 to represent the color red, white, and blue, respectively.

You must solve this problem without using the library's sort function.

 

Example 1:

Input: nums = [2,0,2,1,1,0]

Output: [0,0,1,1,2,2]

Explanation:

The array has two 0s, two 1s, and two 2s. Sorting them in-place places all 0s first, then all 1s, then all 2s.

Example 2:

Input: nums = [2,0,1]

Output: [0,1,2]

Explanation:

The array has one each of 0, 1, and 2, arranged in-place in the order 0, 1, 2.



### code|python
### in this code i have used selection sort alogorithm

class Solution(object):
    def sortColors(self, nums):
        n = len(nums)
        for i in range(0 , n):

            mini_index = i

            for j in range(i + 1, n):

                if nums[j] < nums[mini_index]:

                    mini_index = j
            nums[i], nums[mini_index] = nums[mini_index], nums[i]


### 2\. Line-by-line Explanation

1\. `class Solution(object):`

* Creates a class named `Solution`.

* LeetCode requires this class to execute the solution.

2\. `def sortColors(self, nums):`

* Defines a function named `sortColors`.

* `nums` is the input array.

* `self` refers to the current object of the class.

3\. `n = len(nums)`

* Finds the total number of elements in the array.

* Example: `[2, 0, 2, 1, 1, 0]`

* Here, `n = 6`.

4\. `for i in range(0, n):`

* Outer loop selects the current position.

* It starts from index 0 and moves towards the last index.

5\. `min_index = i`

* Assumes that the current element is the smallest element.

* Stores its index in `min_index`.

6\. `for j in range(i + 1, n):`

* Inner loop checks the remaining elements.

* It starts from the next position after `i`.

7\. `if nums[j] < nums[min_index]:`

* Compares the current element with the smallest element.

* If a smaller element is found, the condition becomes true.

8\. `min_index = j`

\- Updates `min_index` with the index of the smallest element found.

9\. `nums[i], nums[min_index] = nums[min_index], nums[i]`

* Swaps the smallest element with the current element.

* Places the smallest element at its correct position.

### 3\. Dry Run

Input:

```python
nums = [2, 0, 2, 1, 1, 0]
```

| Pass | Smallest element | Array after swapping |
| ---- | ---------------- | -------------------- |
| 1    | 0                | [0, 2, 2, 1, 1, 0]   |
| 2    | 0                | [0, 0, 2, 1, 1, 2]   |
| 3    | 1                | [0, 0, 1, 2, 1, 2]   |
| 4    | 1                | [0, 0, 1, 1, 2, 2]   |
| 5    | 2                | [0, 0, 1, 1, 2, 2]   |

### 4\. Final Output

```python
[0, 0, 1, 1, 2, 2]
```

### 5\. Time and Space Complexity

* Time Complexity: O(n²) – Because we use two nested loops.

* Space Complexity: O(1) – Because we sort the array in-place without using another array.
