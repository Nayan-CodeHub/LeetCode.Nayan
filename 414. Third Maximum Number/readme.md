You are given an integer array nums.

Return the third distinct maximum number in this array. If the third maximum does not exist, return the maximum number.

 

Example 1:

Input:
nums = [3, 2, 1]

Output: 1
Explanation:
The first distinct maximum is 3.
The second distinct maximum is 2.
The third distinct maximum is 1.
Example 2:

Input:
nums = [1, 2]

Output: 2
Explanation:
The first distinct maximum is 2.
The second distinct maximum is 1.
The third distinct maximum does not exist, so the maximum (2) is returned instead.
Example 3:

Input:
nums = [2, 2, 3, 1]

Output: 1
Explanation:
The first distinct maximum is 3.
The second distinct maximum is 2 (both 2's are counted together since they have the same value).
The third distinct maximum is 1.
 

Constraints:

1 <= nums.length <= 104
-231 <= nums[i] <= 231 - 1
 

Follow up: Can you find an O(n) solution?


code|python
class Solution(object):
    def thirdMax(self, nums):
        largest = float ("-inf")
        s_largest = float ("-inf")
        t_largest = float ("-inf")
        n =  len(nums)
        for i in range (0 , n):
            if nums[i] > largest:
                t_largest = s_largest
                s_largest = largest
                largest = nums[i]
            elif nums[i] > s_largest and nums[i] != largest:
                t_largest = s_largest
                s_largest = nums[i]
            elif nums[i] > t_largest and nums[i] != largest and nums[i] != s_largest:
               
                t_largest = nums[i]
        if t_largest == float ("-inf"):
            return largest
        return t_largest                           

           