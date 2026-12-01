## 01. Union of Arrays with Duplicates

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/union-of-two-arrays3538/1)

### Problem Description

**Task:** You are given two arrays a[] and b[], return the union of both the arrays in any order. Elements of a[] and b[] are not necessarily distinct, but output should have only distinct elements. The returned union may have elements in any order, the driver code will print the result in sorted order only.Examples:Input: a[] = [1, 2, 3, 2, 1], b[] = [3, 2, 2, 3, 3, 2]

#### Examples

##### Example 1

- **Output:**
```text
[1, 2, 3]
```
- **Explanation:** Union set of both the arrays will be 1, 2 and 3.

##### Example 2

- **Input:**
```text
a[] = [1, 2, 3], b[] = [4, 5, 6] Output: [1, 2, 3, 4, 5, 6]
```
- **Explanation:** Union set of both the arrays will be 1 and 2.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n + m)
- **Expected Auxiliary Space Complexity:** O(n + m)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-01 17:20:29
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public static ArrayList<Integer> findUnion(int[] a, int[] b) {
        ArrayList <Integer> arr = new ArrayList<>();
        // code here
        Arrays.sort(a);
        Arrays.sort(b);
        int i=0;
        int j=0;
        while(i<a.length && j<b.length) {
            if(a[i] <= b[j]){
                if(arr.isEmpty() || arr.get(arr.size()-1) != a[i]) {
                    arr.add(a[i]);
                }
                i++;
            }   
                else{
                    if(arr.isEmpty() || arr.get(arr.size()-1) != b[j]) {
                        arr.add(b[j]);
                    }
                    j++;
                }
            
        }
        while(i<a.length) {
            if(arr.isEmpty() || arr.get(arr.size()-1) != a[i]) {
                 arr.add(a[i]);
            }i++;
            
        }
        while(j<b.length) {
            if(arr.isEmpty() || arr.get(arr.size()-1) != b[j]) {
                        arr.add(b[j]);
                    }
            j++;
            
        }
        return arr;
    }
}
```

*Generated on: 01/12/2026, 17:21:12*