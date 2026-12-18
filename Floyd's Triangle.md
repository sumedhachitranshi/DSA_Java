## 01. Floyd's Triangle

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/floyds-triangle1222/1?source=dsa-step-by-step-learning)

### Problem Description

**Task:** Given a number n, print Floyd's triangle with n lines.Floyd’s Triangle is a pattern of consecutive natural numbers arranged in rows, where the i-th row contains i numbers.Examples:Input: n = 4

#### Examples

##### Example 1

- **Explanation:** The triangle has 4 rows, and each row i contains i numbers.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n^2)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-19 01:43:39
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    public void printFloydTriangle(int n) {
        int count=1;
       for( int i=0; i<n; i++)
       {
           for ( int j=0; j<=i; j++)
           {
               System.out.print(count+" ");
               count++;
           }
           System.out.println();

       }
        
    }
}
```

*Generated on: 19/12/2026, 01:44:13*