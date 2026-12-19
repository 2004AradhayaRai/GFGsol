## 01. Wave Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/wave-array-1587115621/1)

### Problem Description

**Task:** Given an sorted array arr[] of integers. Sort the array into a wave-like array (In Place). In other words, arrange the elements into a sequence such that : arr[0] ≥ arr[1] ≤ arr[2] ≥ arr[3] ≤ arr[4] ≥ ... and so on. If there are multiple solutions, find the lexicographically smallest one.Note: The given array is sorted in ascending order, and modify the given array in-place without returning a new array.Examples:Input: arr[] = [1, 2, 3, 4, 5]

#### Examples

##### Example 1

- **Output:**
```text
[4, 2, 8, 7, 10, 9]
```
- **Explanation:** Array elements after sorting it in the waveform are 4, 2, 8, 7, 10, 9.Input: arr[] = [1]Output: [1]

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-19 21:47:46
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public void sortInWave(int arr[]) {
        // code here
        for(int i=0;i<arr.length-1;i+=2) {
            int tmp=arr[i];
            arr[i]=arr[i+1];
            arr[i+1]=tmp;
        }
    }
}
```

*Generated on: 19/12/2026, 21:48:16*