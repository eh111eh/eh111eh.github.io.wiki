# Arrays
## Kadane's Algorithm
- Designed to calculate a subarray with the maximum sum.
- Typical Qs: Find a non-empty subarray with the largest sum.
- Edge cases: Input array with only negative integers, empty/nonempty?

### Brute Force Method
With two pointers starting at the beginning of the input array, we'll run two loops (outer, inner) to calculate `cursum` and compare with `maxsum`. If `cursum` is greater than `maxsum`, update `maxsum`. Otherwise, keeping calculating `cursum`.
```python
def bruteforce(nums):
    maxsum = num[0]

    for i in range(len(nums)):
        cursum = 0
        for j in range(i, len(nums)):
            cursum += nums[j]
            maxsum = max(maxsum, cursum)
    return maxsum
```

- Time complexity $O(n^2)$, Space complexity $O(1)$

### Optimised Method

### Sliding Window




### Brainstorming steps
1. What can be constraints? Any assumptions?
2. Example input/output & edge cases
3. Design of the algorithm - Verbally explain it before coding
4. Code up
5. Time/Space complexity
5. Check validity with test cases