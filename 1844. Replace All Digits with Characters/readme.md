You are given a 0-indexed string s that has lowercase English letters in its even indices and digits in its odd indices.

You must perform an operation shift(c, x), where c is a character and x is a digit, that returns the xth character after c.

For example, shift('a', 5) = 'f' and shift('x', 0) = 'x'.
For every odd index i, you want to replace the digit s[i] with the result of the shift(s[i-1], s[i]) operation.

Return s after replacing all digits. It is guaranteed that shift(s[i-1], s[i]) will never exceed 'z'.

Note that shift(c, x) is not a preloaded function, but an operation to be implemented as part of the solution.

 

Example 1:

Input: s = "a1c1e1"
Output: "abcdef"
Explanation: The digits are replaced as follows:
- s[1] -> shift('a',1) = 'b'
- s[3] -> shift('c',1) = 'd'
- s[5] -> shift('e',1) = 'f'
Example 2:

Input: s = "a1b2c3d4e"
Output: "abbdcfdhe"
Explanation: The digits are replaced as follows:
- s[1] -> shift('a',1) = 'b'
- s[3] -> shift('b',2) = 'd'
- s[5] -> shift('c',3) = 'f'
- s[7] -> shift('d',4) = 'h'
 

Constraints:

1 <= s.length <= 100
s consists only of lowercase English letters and digits.
shift(s[i-1], s[i]) <= 'z' for all odd indices i.



code|Python:

class Solution(object):
    def replaceDigits(self, s):
        s = list(s)

        for i in range(1, len(s), 2):
            s[i] = chr(ord(s[i-1]) + int(s[i]))

        return "".join(s)


code|Explanation:

Here is the complete code with explanations. You can copy it directly into your notes.

#### Replace Digits with Characters – Python.....

Code:

```python

class Solution(object):
    def replaceDigits(self, s):

        # Step 1: Convert string into list
        s = list(s)

        # Step 2: Traverse odd indexes
        for i in range(1, len(s), 2):

            # Step 3: Replace digit with shifted character
            s[i] = chr(ord(s[i-1]) + int(s[i]))

        # Step 4: Convert list back into string
        return "".join(s)
```

### Explanation

Step 1: Convert string into list

```python
s = list(s)
```

* Converts the string into a list of characters.

* Strings are immutable, so we use a list to modify characters.

Example: `"a1c1e1"` becomes `['a','1','c','1','e','1']`.

Step 2: Traverse odd indexes

```python
for i in range(1, len(s), 2):
```

* `1` → Starting index.

* `len(s)` → Length of string.

* `2` → Increment by 2.

Loop runs at indexes `1, 3, 5`.

Step 3: Replace digit with character

```python
s[i] = chr(ord(s[i-1]) + int(s[i]))
```

* `s[i-1]` → Previous character.

* `ord()` → Converts character into ASCII value.

* `int()` → Converts digit into integer.

* `chr()` → Converts ASCII value back into character.

Example:

```python
ord('a') = 97
int('1') = 1
chr(97 + 1) = 'b'
```

Step 4: Convert list into string

```python
return "".join(s)
```

Converts the list back into a string.

##### Dry Run

Input: `s = "a1c1e1"`

| Index | Original | Operation | Result |
| ----- | -------- | --------- | ------ |
| 0     | a        | No change | a      |
| 1     | 1        | a + 1     | b      |
| 2     | c        | No change | c      |
| 3     | 1        | c + 1     | d      |
| 4     | e        | No change | e      |
| 5     | 1        | e + 1     | f      |

Output:

```python
"abcdef"
```

Complexity:

* Time Complexity: O(n)

* Space Complexity: O(n)





