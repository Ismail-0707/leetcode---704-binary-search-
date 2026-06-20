# 704. Binary Search

## Problem Statement
Given a sorted array of integers `nums` in ascending order and an integer `target`, return the index of `target` if it exists in the array. Otherwise, return `-1`.

You must write an algorithm with **O(log n)** runtime complexity.

## Approach
Use **Binary Search** to efficiently find the target element.

1. Initialize two pointers:
   - `left = 0`
   - `right = nums.length - 1`

2. While `left <= right`:
   - Calculate the middle index:
     ```java
     int mid = left + (right - left) / 2;
     ```
   - If `nums[mid] == target`, return `mid`.
   - If `nums[mid] < target`, search in the right half.
   - Otherwise, search in the left half.

3. If the target is not found, return `-1`.

## Optimal Solution

```java
class Solution {
    public int search(int[] nums, int target) {
        int left = 0;
        int right = nums.length - 1;

        while (left <= right) {
            int mid = left + (right - left) / 2;

            if (nums[mid] == target) {
                return mid;
            } else if (nums[mid] < target) {
                left = mid + 1;
            } else {
                right = mid - 1;
            }
        }

        return -1;
    }
}
```

## Dry Run

### Input
```text
nums = [-1,0,3,5,9,12]
target = 9
```

### Iteration 1
```text
left = 0, right = 5
mid = 2
nums[mid] = 3

9 > 3
left = mid + 1 = 3
```

### Iteration 2
```text
left = 3, right = 5
mid = 4
nums[mid] = 9

Target found!
return 4
```

## Complexity Analysis

- **Time Complexity:** O(log n)
- **Space Complexity:** O(1)

## Key Points

- Binary Search works only on a **sorted array**.
- Each iteration eliminates half of the search space.
- Using `left + (right - left) / 2` prevents integer overflow.

## Tags

`Array` `Binary Search`
