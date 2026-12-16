Given an array of integers nums, sort the array in ascending order and return it.

You must solve the problem without using any built-in functions in O(nlog(n)) time complexity and with the smallest space complexity possible.

 

Example 1:

Input: nums = [5,2,3,1]
Output: [1,2,3,5]
Explanation: After sorting the array, the positions of some numbers are not changed (for example, 2 and 3), while the positions of other numbers are changed (for example, 1 and 5).
Example 2:

Input: nums = [5,1,1,2,0,0]
Output: [0,0,1,1,2,5]
Explanation: Note that the values of nums are not necessarily unique.
 

Constraints:

1 <= nums.length <= 5 * 104
-5 * 104 <= nums[i] <= 5 * 104


code|python

class Solution(object):
    def sortArray(self, nums):
        if len(nums) <= 1:
            return nums
        mid = len(nums) // 2
        left_nums = nums [ : mid]
        right_nums = nums [mid : ]
        left = self.sortArray(left_nums)
        right = self.sortArray(right_nums)
        return self.merge_nums(left , right)


    def merge_nums(self , left , right):
        result = []
        i , j = 0, 0
        n , m = len(left), len(right)
        while i < n and j < m :
            if left[i] <= right[j]:
                result.append(left[i])
                i += 1
            
            else:
                result.append(right[j])
                j += 1

        if i < n:
            while i < n:
                result.append(left[i])
                i += 1
        if j < m:
            while j < m:
                result.append(right[j])
                j += 1
        return result                   



        