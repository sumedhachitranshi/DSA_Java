## 01. Decision Making

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/decision-making/1?source=dsa-step-by-step-learning)

### Problem Description

**Task:** Given two integers, n and m. The task is to check the relation between n and m. Print "less" if n < m, "equal" if n = = m, and "greater" if n > m.Examples : Input: n = 4, m = 8

#### Examples

##### Example 1

- **Output:**
```text
greater
```
- **Explanation:** 8 > 4 so print 'greater'.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-17 20:22:39
- **Status:** Correct
- **Marks:** 0

```java
import java.util.Scanner;

class GFG {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int m = sc.nextInt();
        if (n<m)
        System.out.print("less");
        else if(n>m)
        System.out.print("greater");
        else
        System.out.print("equal");
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-17 20:08:09
- **Status:** Correct
- **Marks:** 1

```java
import java.util.Scanner;

class GFG {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int m = sc.nextInt();
        if (n<m)
        System.out.print("less");
        else if(n>m)
        System.out.print("greater");
        else
        System.out.print("equal");
    }
}
```

*Generated on: 17/12/2026, 20:23:35*