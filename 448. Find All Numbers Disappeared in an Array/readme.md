given an array nums of n integers where nums[i] is in the range [1, n], return an array of all the integers in the range [1, n] that do not appear in nums.

 

Example 1:

Input: nums = [4,3,2,7,8,2,3,1]
Output: [5,6]
Example 2:

Input: nums = [1,1]
Output: [2]
 

Constraints:

n == nums.length
1 <= n <= 105
1 <= nums[i] <= n

code|python

class Solution(object):
    def findDisappearedNumbers(self, nums):
        n = len(nums)
        a = set()
        b = []

        for i in range(n):
            a.add(nums[i])

        for i in range(n):
            if i + 1    not in a:
                b.append(i + 1)
                
        return b            
            


output |

Accepted
Case 1
Input
nums =[4,3,2,7,8,2,3,1]
Output =[5,6]
Expected =[5,6]