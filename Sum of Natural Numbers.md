## 01. Sum of Natural Numbers

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/reverse-coding2452/1?source=dsa-step-by-step-learning)

### Problem Description

**Task:** Given an integer n, compute the sum of all natural numbers from 1 to n (inclusive).Examples:Input: n = 6

#### Examples

##### Example 1

- **Output:**
```text
10
```
- **Explanation:** The sum of natural numbers up to 4 is: 1 + 2 + 3 + 4 = 10.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-18 00:26:09
- **Status:** Correct
- **Marks:** 1

```java
import java.util.Scanner;

class GFG {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int sum=0;
        for (int i=0; i<=n; i++)
        {
          sum=sum+i;  
        }
        System.out.println(sum);
        
    }
}
```

*Generated on: 18/12/2026, 00:27:16*