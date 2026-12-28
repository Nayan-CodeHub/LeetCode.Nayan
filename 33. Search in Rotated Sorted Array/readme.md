There is an integer array nums sorted in ascending order (with distinct values).

Prior to being passed to your function, nums is possibly left rotated at an unknown index k (1 <= k < nums.length) such that the resulting array is [nums[k], nums[k+1], ..., nums[n-1], nums[0], nums[1], ..., nums[k-1]] (0-indexed). For example, [0,1,2,4,5,6,7] might be left rotated by 3 indices and become [4,5,6,7,0,1,2].

Given the array nums after the possible rotation and an integer target, return the index of target if it is in nums, or -1 if it is not in nums.

You must write an algorithm with O(log n) runtime complexity.

 

Example 1:

Input: nums = [4,5,6,7,0,1,2], target = 0
Output: 4
Example 2:

Input: nums = [4,5,6,7,0,1,2], target = 3
Output: -1
Example 3:

Input: nums = [1], target = 0
Output: -1
 

Constraints:

1 <= nums.length <= 5000
-104 <= nums[i] <= 104
All values of nums are unique.
nums is an ascending array that is possibly rotated.
-104 <= target <= 104


code|python

class Solution(object):
    def search(self, nums, target):
        n = len(nums)
        low = 0
        high = n - 1
        while low <= high:
            mid = (low + high) // 2
            if nums[mid] == target:
                return mid
            elif nums[low] <= nums[mid]:
                if nums[low] <= target <= nums[mid]:
                    high = mid - 1
                else:
                    low = mid + 1
            else:
                if nums[mid] <= target <= nums[high]:
                    low = mid + 1
                else:
                    high = mid - 1  



        return -1              
        
code |explnation

### 2\. Dry Run (putting values)

Input:

```python
nums = [4, 5, 6, 7, 0, 1, 2]
target = 0
```

Step 1: Initial values

```python
low = 0
high = 6
mid = (0 + 6) // 2
mid = 3
```

Array with index:

### 4

0

### 5

1

### 6

2

### 7

3

### 0

4

### 1

5

### 2

6

Index 3 par mid hai. nums\[mid\] = 7

Check:

```python
nums[mid] == target
7 == 0  # False
```

Now check:

```python
nums[low] <= nums[mid]
4 <= 7  # True
```

Matlab left half sorted hai.

Now:

```python
nums[low] <= target < nums[mid]
4 <= 0 < 7  # False
```

Therefore:

```python
low = mid + 1
low = 4
```

Ab left half eliminate ho gaya.

Step 2: Second iteration

```python
low = 4
high = 6

mid = (4 + 6) // 2
mid = 5
```

### 4

0

### 5

1

### 6

2

### 7

3

### 0

4

### 1

5

### 2

6

mid = 5, nums\[mid\] = 1

Check:

```python
nums[mid] == target
1 == 0  # False
```

Now:

```python
nums[low] <= nums[mid]
0 <= 1  # True
```

Left half sorted hai.

Check:

```python
nums[low] <= target < nums[mid]
0 <= 0 < 1  # True
```

Therefore:

```python
high = mid - 1
high = 4
```

Step 3: Third iteration

```python
low = 4
high = 4

mid = (4 + 4) // 2
mid = 4
```

### 4

0

### 5

1

### 6

2

### 7

3

### 0

4

### 1

5

### 2

6

mid = 4, nums\[mid\] = 0

Check:

```python
nums[mid] == target
0 == 0  # True
```

Therefore:

```python
return mid
return 4
```

Final Output: 4

### 3\. Important conditions samjho

Condition 1:

```python
if nums[mid] == target:
    return mid
```

Middle element target ke equal hai toh uska index return karo.

Condition 2:

```python
elif nums[low] <= nums[mid]:
```

Check karta hai ki left half sorted hai ya nahi.

Condition 3:

```python
if nums[low] <= target < nums[mid]:
    high = mid - 1
```

Agar target left half ke andar hai toh right side eliminate karo.

Condition 4:

```python
else:
    low = mid + 1
```

Agar target left half mein nahi hai toh left side eliminate karo.

Condition 5:

```python
else:
```

Jab left half sorted nahi hai, iska matlab right half sorted hai.

```python
if nums[mid] < target <= nums[high]:
    low = mid + 1
else:
    high = mid - 1
```

Target right half mein hai toh left side eliminate karo, warna right side eliminate karo.

### 4\. Complexity

* Time Complexity: `O(log n)`

* Space Complexity: `O(1)`

