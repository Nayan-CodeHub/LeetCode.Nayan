You are given two integer arrays nums1 and nums2, sorted in non-decreasing order, and two integers m and n, representing the number of elements in nums1 and nums2 respectively.

Merge nums1 and nums2 into a single array sorted in non-decreasing order.

The final sorted array should not be returned by the function, but instead be stored inside the array nums1. To accommodate this, nums1 has a length of m + n, where the first m elements denote the elements that should be merged, and the last n elements are set to 0 and should be ignored. nums2 has a length of n.

 

Example 1:

Input:
nums1 = [1, 2, 3, 0, 0, 0]
m = 3
nums2 = [2, 5, 6]
n = 3

Output: [1,2,2,3,5,6]
Explanation: The arrays we are merging are [1,2,3] and [2,5,6].
The result of the merge is [1,2,2,3,5,6] with the underlined elements coming from nums1.
Example 2:

Input:
nums1 = [1]
m = 1
nums2 = []
n = 0

Output: [1]
Explanation: The arrays we are merging are [1] and [].
The result of the merge is [1].
Example 3:

Input:
nums1 = [0]
m = 0
nums2 = [1]
n = 1

Output: [1]
Explanation: The arrays we are merging are [] and [1].
The result of the merge is [1].
Note that because m = 0, there are no elements in nums1. The 0 is only there to ensure the merge result can fit in nums1.
 

Constraints:

nums1.length == m + n
nums2.length == n
0 <= m, n <= 200
1 <= m + n <= 200
-109 <= nums1[i], nums2[j] <= 109
 


 Code|Python

 class Solution(object):
    def merge(self, nums1, m, nums2, n):
        for i in range(0,n):
            nums1[m + i] = nums2[i]
        nums1.sort()
      

code|Explanation

### 2\. Line-by-line explanation

Line 1:

```python
class Solution(object):
```

Creates a class named `Solution`. LeetCode uses this class structure.

Line 2:

```python
def merge(self, nums1, m, nums2, n):
```

* `nums1` = First array.

* `m` = Number of valid elements in first array.

* `nums2` = Second array.

* `n` = Number of elements in second array.

* `self` = Refers to the current object.

Line 3:

```python
for i in range(0, n):
```

Loop runs from `0` to `n-1`.

Matlab second array ke har element ko access karenge.

Line 4:

```python
nums1[m + i] = nums2[i]

Chalo, is line ko ekdum basic se samajhte hain. 😊

```python
nums1[m + i] = nums2[i]
```

Iska meaning hai: nums2 ke elements ko nums1 ke empty positions mein copy karna.

### 1\. Pehle example dekho

```python
nums1 = [1, 2, 3, 0, 0, 0]
m = 3

nums2 = [2, 5, 6]
n = 3
```

Yahan:

* `m = 3` means nums1 mein 3 valid elements hain.

* `i = 0` se loop start hoga.

* `nums1` ke empty positions index 3, 4, 5 hain.

### 2\. Ab line ko break karte hain

```python
nums1[m + i] = nums2[i]
```

First iteration: i = 0

```python
nums1[3 + 0] = nums2[0]
nums1[3] = 2
```

Result:

```python
[1, 2, 3, 2, 0, 0]
```

Second iteration: i = 1

```python
nums1[3 + 1] = nums2[1]
nums1[4] = 5
```

Result:

```python
[1, 2, 3, 2, 5, 0]
```

Third iteration: i = 2

```python
nums1[3 + 2] = nums2[2]
nums1[5] = 6
```

Result:

```python
[1, 2, 3, 2, 5, 6]
```





### 3\. Dry Run Example

Suppose:

```python
nums1 = [1, 2, 3, 0, 0, 0]
m = 3

nums2 = [2, 5, 6]
n = 3
```

Loop execution:

| i   | m + i | nums2[i] | nums1 after insertion |
| --- | ----- | -------- | --------------------- |
| 0   | 3     | 2        | [1,2,3,2,0,0]         |
| 1   | 4     | 5        | [1,2,3,2,5,0]         |
| 2   | 5     | 6        | [1,2,3,2,5,6]         |

After sorting:

Final Output

```python
[1, 2, 2, 3, 5, 6]
```
