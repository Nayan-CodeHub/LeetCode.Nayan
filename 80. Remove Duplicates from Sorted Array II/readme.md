You are given an integer array nums sorted in non-decreasing order, remove some duplicates in-place such that each unique element appears at most twice. The relative order of the elements should be kept the same.

Since it is impossible to change the length of the array in some languages, you must instead have the result be placed in the first part of the array nums. More formally, if there are k elements after removing the duplicates, then the first k elements of nums should hold the final result. It does not matter what you leave beyond the first k elements.

Return k after placing the final result in the first k slots of nums.

Do not allocate extra space for another array. You must do this by modifying the input array in-place with O(1) extra memory.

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

Input: nums = [1,1,1,2,2,3]
Output: 5, nums = [1,1,2,2,3,_]
Explanation: Your function should return k = 5, with the first five elements of nums being 1, 1, 2, 2 and 3 respectively.
It does not matter what you leave beyond the returned k (hence they are underscores).
Example 2:

Input: nums = [0,0,1,1,1,1,2,3,3]
Output: 7, nums = [0,0,1,1,2,3,3,_,_]
Explanation: Your function should return k = 7, with the first seven elements of nums being 0, 0, 1, 1, 2, 3 and 3 respectively.
It does not matter what you leave beyond the returned k (hence they are underscores).
 

Constraints:

1 <= nums.length <= 3 * 104
-104 <= nums[i] <= 104
nums is sorted in non-decreasing order.

code|python
class Solution(object):
    def removeDuplicates(self, nums):
        n = len(nums)
        if n <= 2:
            return n

        j = 2
        for i in range(2 ,n):
            if j == 1 or nums[i] != nums[j - 2]:
                nums[j] = nums[i]
                j  += 1
        return j        


        
               
 code | explantion


### 2\. Initial values

Input:

```python
nums = [1,1,1,2,2,3]
```

Initially:

* `n = 6` → Total array length.

* `j = 2` → Next unique element ko store karne ki position.

* `i = 2` → Checking index 2 se start hogi.

Important: Pehle 2 elements already allowed hain, isliye `i` aur `j` dono initially 2 hain.

### 3\. Dry Run – Step by Step

### Iteration 1

`i = 2`, `j = 2`

Array:

`[1,1,1,2,2,3]`

Condition:

```python
nums[i] != nums[j - 2]
```

Values put karo:

```python
nums[2] != nums[0]
1 != 1
```

False

Isliye `if` execute nahi hoga.

* `j` same rahega = 2

* `i` next iteration mein 3 ho jayega.

Array:

`[1,1,1,2,2,3]`

### Iteration 2

`i = 3`, `j = 2`

Condition:

```python
nums[3] != nums[0]
2 != 1
```

True

Ab execute hoga:

```python
nums[2] = nums[3]
```

Matlab:

* `nums[2] = 2`

* Index 2 par 2 store ho jayega.

Array:

`[1,1,2,2,2,3]`

Ab:

```python
j += 1
```

`j = 3`

### Iteration 3

`i = 4`, `j = 3`

Condition:

```python
nums[4] != nums[1]
2 != 1
```

True

Ab:

```python
nums[3] = nums[4]
```

Matlab:

\- `nums[3] = 2`

Array:

`[1,1,2,2,2,3]`

Ab:

`j = 4`

### Iteration 4

`i = 5`, `j = 4`

Condition:

```python
nums[5] != nums[2]
3 != 2
```

True

Ab:

```python
nums[4] = nums[5]
```

Matlab:

\- `nums[4] = 3`

Array:

`[1,1,2,2,3,3]`

Ab:

`j = 5`

Loop complete.

### 4\. Complete iteration table

| i   | j   | nums[i] | nums[j-2] | Condition | Action   |
| --- | --- | ------- | --------- | --------- | -------- |
| 2   | 2   | 1       | 1         | False     | No store |
| 3   | 2   | 2       | 1         | True      | Store 2  |
| 4   | 3   | 2       | 1         | True      | Store 2  |
| 5   | 4   | 3       | 2         | True      | Store 3  |

### 5\. Final output

Final array

### 1

Index 0

### 1

Index 1

### 2

Index 2

### 2

Index 3

### 3

Index 4

k = 5

Index 5 par extra value hai, usko ignore karna hai.

### 6\. Sabse important line samjho

```python
if nums[i] != nums[j - 2]:
```

Iska matlab hai:

Current element ko us element se compare karo jo result array mein 2 positions pehle hai.

Agar dono different hain, toh current element ko store kar do.

Example:

```python
nums[i] = 2
nums[j-2] = 1

2 != 1  # True
```

Isliye 2 store hoga.

Lekin:

```python
nums[i] = 1
nums[j-2] = 1

1 != 1  # False
```

Isliye third `1` store nahi hoga.

### 7\. `i` aur `j` mein difference

| Variable | Work                                                              |
| -------- | ----------------------------------------------------------------- |
| i        | Original array ko check karta hai.                                |
| j        | Unique elements ko store karta hai.                               |
| j-2      | Check karta hai ki same number already 2 times toh nahi aa chuka. |

Ek important concept yaad rakho:

* `i` har iteration mein increase hota hai.

* `j` sirf condition True hone par increase hota hai.

* `j-2` ki help se maximum 2 occurrences maintain hoti hain.

Ab tumhe `Remove Duplicates I` aur `Remove Duplicates II` dono mein two-pointer approach ka difference samajh aa jayega.       