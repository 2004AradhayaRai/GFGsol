## 01. Array Leaders

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/leaders-in-an-array-1587115620/1)

### Problem Description

**Task:** You are given an array arr of positive integers. Your task is to find all the leaders in the array. An element is considered a leader if it is greater than or equal to all elements to its right. The rightmost element is always a leader.Examples:Input: arr = [16, 17, 4, 3, 5, 2]

#### Examples

##### Example 1

- **Output:**
```text
[17, 5, 2]
```
- **Explanation:** Note that there is nothing greater on the right side of 17, 5 and, 2.

##### Example 2

- **Input:**
```text
arr = [10, 4, 2, 4, 1]
```
- **Output:**
```text
[10, 4, 4, 1]Explanation: Note that both of the 4s are in output, as to be a leader an equal element is also allowed on the right. sideInput: arr = [5, 10, 20, 40]Output: [40]Explanation: When an array is sorted in increasing order, only the rightmost element is leader.Input: arr = [30, 10, 10, 5]Output: [30, 10, 10, 5]Explanation: When an array is sorted in non-increasing order, all elements are leaders.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-11-30 22:50:08
- **Status:** Correct
- **Marks:** 0

```java
class Solution {
    static ArrayList<Integer> leaders(int arr[]) {
        // code here
        ArrayList <Integer> nums = new ArrayList<>();
        int max = arr[arr.length-1];
        nums.add(max);
        for(int i=arr.length-2;i>=0;i--){
            if(arr[i]>=max) {
                nums.add(arr[i]);
                max=arr[i];
            }
       }
        Collections.reverse(nums);
        return nums;
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-11-30 22:50:01
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    static ArrayList<Integer> leaders(int arr[]) {
        // code here
        ArrayList <Integer> nums = new ArrayList<>();
        int max = arr[arr.length-1];
        nums.add(max);
        for(int i=arr.length-2;i>=0;i--){
            if(arr[i]>=max) {
                nums.add(arr[i]);
                max=arr[i];
            }
       }
        Collections.reverse(nums);
        return nums;
    }
}
```

*Generated on: 30/11/2026, 23:02:24*