Given a non-empty array of integers nums, every element appears twice except for one. Find that single one.

You must implement a solution with a linear runtime complexity and use only constant extra space.

 

Example 1:

Input: nums = [2,2,1]

Output: 1

Example 2:

Input: nums = [4,1,2,1,2]

Output: 4

Example 3:

Input: nums = [1]

Output: 1

 

Constraints:

1 <= nums.length <= 3 * 104
-3 * 104 <= nums[i] <= 3 * 104
Each element in the array appears twice except for one element which appears only once.

code|python

class Solution(object):
    def singleNumber(self, nums):
        n = len(nums)
        a = 0
        for i in range(0 , n):
            a = a ^ nums[i]
        return a    

code| python 
# diffrent approch

class Solution(object):
    def singleNumber(self, nums):
        n = len(nums)
        for i in nums:
            if nums.count(i) == 1:
                return i

time complexity = o(n2)
space complexity = 0(1)