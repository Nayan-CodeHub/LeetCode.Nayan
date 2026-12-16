Given an integer x, return true if x is a palindrome, and false otherwise.

 

Example 1:

Input: x = 121
Output: true
Explanation: 121 reads as 121 from left to right and from right to left.
Example 2:

Input: x = -121
Output: false
Explanation: From left to right, it reads -121. From right to left, it becomes 121-. Therefore it is not a palindrome.
Example 3:

Input: x = 10
Output: false
Explanation: Reads 01 from right to left. Therefore it is not a palindrome.
 


 code | python

 class Solution(object):
    def isPalindrome(self, x):
        num = x
        result = 0
        while num > 0 :
             id = num % 10 
             result = (result * 10) + id
             num = num // 10
        return x == result


code | explantion

### Explanation (Step by Step)

1\. `num = x`

* Stores the original number in another variable.

* We use `num` to reverse the number without changing `x`.

2\. `result = 0`

\- Initializes the variable that will store the reversed number.

3\. `while num > 0:`

\- Runs the loop until `num` becomes 0.

4\. `ld = num % 10`

* Extracts the last digit of the number.

* Example: `121 % 10 = 1`

5\. `result = (result * 10) + ld`

* Adds the extracted digit to the reversed number.

* Example: `0 * 10 + 1 = 1`

6\. `num = num // 10`

* Removes the last digit.

* Example: `121 // 10 = 12`

7\. `return x == result`

* Compares the original number with the reversed number.

* If both are equal, returns `True`.

* Otherwise, returns `False`.

### Dry Run: x = 121

| Step | num | ld  | result |
| ---- | --- | --- | ------ |
| 1    | 121 | 1   | 1      |
| 2    | 12  | 2   | 12     |
| 3    | 1   | 1   | 121    |
| End  | 0   | -   | 121    |

Output: True

