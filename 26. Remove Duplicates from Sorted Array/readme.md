You are given an integer array nums sorted in non-decreasing order. Let k be the number of distinct elements in nums.

Your task is to:

Modify nums in-place so that its first k elements contain each distinct value exactly once, in sorted order.
Return k.
Only the first k elements of nums are checked. The remaining elements can have any value, and you do not need to change the length of the array.

Custom Judge:

The judge will test your solution with the following code:

int[] nums = [...]; // Input array
int[] expectedNums = [...]; // The expected answer with correct length

int k = removeDuplicates(nums); // Calls your implementation

assert k == expectedNums.length;
for (int i = 0; i < k; i++) {
    assert nums[i] == expectedNums[i];
}
If all assertions pass, then your solution will be accepted.

 

Example 1:

Input: nums = [1,1,2]
Output: 2, nums = [1,2,_]
Explanation: Your function should return k = 2, with the first two elements of nums being 1 and 2 respectively.
It does not matter what you leave beyond the returned k (hence they are underscores).
Example 2:

Input: nums = [0,0,1,1,1,2,2,3,3,4]
Output: 5, nums = [0,1,2,3,4,_,_,_,_,_]
Explanation: Your function should return k = 5, with the first five elements of nums being 0, 1, 2, 3, and 4 respectively.
It does not matter what you leave beyond the returned k (hence they are underscores).
 

Constraints:

1 <= nums.length <= 3 * 104
-100 <= nums[i] <= 100
nums is sorted in non-decreasing order.


code|python

class Solution(object):
    def removeDuplicates(self, nums):
        n = len(nums)
        if n == 1:
            return 1
        i = 0
        j = i + 1
        while j < n:
            if nums[j] != nums[i]:
                i += 1
                nums[i],nums[j] = nums[j],nums[i]
            j += 1
        return i + 1      

        
code | explanation

### 2\. Initial values

Input array:

```python
nums = [0,0,1,1,1,2,2,3,3,4]
```

Initially:

* `n = 10` → Array ki length.

* `i = 0` → First unique element ka index.

* `j = 1` → Next element check karega.

### 3\. Dry Run – Every iteration

Iteration 1

`i = 0`, `j = 1`

* `nums[j] = 0`

* `nums[i] = 0`

* Check: `0 != 0` → False

Isliye swap nahi hoga.

Ab `j += 1`

`j = 2`

Array: `[0,0,1,1,1,2,2,3,3,4]`

Iteration 2

`i = 0`, `j = 2`

* `nums[j] = 1`

* `nums[i] = 0`

* Check: `1 != 0` → True

Ab:

`i += 1` → `i = 1`

Swap:

```python
nums[1], nums[2] = nums[2], nums[1]
```

Matlab:

* `nums[1] = 1`

* `nums[2] = 0`

Array:

`[0,1,0,1,1,2,2,3,3,4]`

Ab `j += 1` → `j = 3`

Iteration 3

`i = 1`, `j = 3`

* `nums[3] = 1`

* `nums[1] = 1`

* Check: `1 != 1` → False

Swap nahi hoga.

`j = 4`

Iteration 4

`i = 1`, `j = 4`

* `nums[4] = 1`

* `nums[1] = 1`

* Check: `1 != 1` → False

Swap nahi hoga.

`j = 5`

Iteration 5

`i = 1`, `j = 5`

* `nums[5] = 2`

* `nums[1] = 1`

* Check: `2 != 1` → True

Ab:

`i = 2`

Swap:

```python
nums[2], nums[5] = nums[5], nums[2]
```

Array:

`[0,1,2,1,1,0,2,3,3,4]`

`j = 6`

Iteration 6

`i = 2`, `j = 6`

* `nums[6] = 2`

* `nums[2] = 2`

* Check: `2 != 2` → False

`j = 7`

Iteration 7

`i = 2`, `j = 7`

* `nums[7] = 3`

* `nums[2] = 2`

* Check: `3 != 2` → True

`i = 3`

Swap:

```python
nums[3], nums[7] = nums[7], nums[3]
```

Array:

`[0,1,2,3,1,0,2,1,3,4]`

`j = 8`

Iteration 8

`i = 3`, `j = 8`

* `nums[8] = 3`

* `nums[3] = 3`

* Check: `3 != 3` → False

`j = 9`

Iteration 9

`i = 3`, `j = 9`

* `nums[9] = 4`

* `nums[3] = 3`

* Check: `4 != 3` → True

`i = 4`

Swap:

```python
nums[4], nums[9] = nums[9], nums[4]
```

Array:

`[0,1,2,3,4,0,2,1,3,1]`

`j = 10`

Now `j < n` is False. Loop stops.

### 4\. Complete iteration table

| Iteration | i   | j   | nums[j] | Condition | Action  |
| --------- | --- | --- | ------- | --------- | ------- |
| 1         | 0   | 1   | 0       | False     | No swap |
| 2         | 1   | 2   | 1       | True      | Swap    |
| 3         | 1   | 3   | 1       | False     | No swap |
| 4         | 1   | 4   | 1       | False     | No swap |
| 5         | 2   | 5   | 2       | True      | Swap    |
| 6         | 2   | 6   | 2       | False     | No swap |
| 7         | 3   | 7   | 3       | True      | Swap    |
| 8         | 3   | 8   | 3       | False     | No swap |
| 9         | 4   | 9   | 4       | True      | Swap    |

### 5\. Final output

Original array

` [0,0,1,1,1,2,2,3,3,4]`

After removing duplicates (first 5 elements)

### 0

### 1

### 2

### 3

### 4

k = i + 1 = 4 + 1 = 5

Remaining elements don't matter.

### 6\. Sabse important baat

* `i` → Unique elements ko store karne ki position.

* `j` → Array mein next element check karta hai.

* `if nums[j] != nums[i]` → Naya unique element mila ya nahi.

* `i += 1` → Unique element ke liye next position.

* `swap` → Naya unique element us position par store karta hai.

* `j += 1` → Next element check karta hai.

Yaad rakho: `i` tabhi increase hota hai jab naya unique element milta hai, lekin `j` har iteration mein increase hota hai.