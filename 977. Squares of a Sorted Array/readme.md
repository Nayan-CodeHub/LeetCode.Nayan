Given an integer array nums sorted in non-decreasing order, return an array of the squares of each number sorted in non-decreasing order.

 

Example 1:

Input: nums = [-4,-1,0,3,10]
Output: [0,1,9,16,100]
Explanation: After squaring, the array becomes [16,1,0,9,100].
After sorting, it becomes [0,1,9,16,100].
Example 2:

Input: nums = [-7,-3,2,3,11]
Output: [4,9,9,49,121]
 

Constraints:

1 <= nums.length <= 104
-104 <= nums[i] <= 104
nums is sorted in non-decreasing order.


code|python
class Solution(object):
    def sortedSquares(self, nums):
      
        n = len(nums)
        b = []
        for i in range(0 , n):
            
            square = nums[i] ** 2
            b.append(square)  
        b.sort()     
        return b
                
             
output |
Accepted

Case 1

Input
nums =[-4,-1,0,3,10]
Output=[0,1,9,16,100]
Expected=[0,1,9,16,100]
