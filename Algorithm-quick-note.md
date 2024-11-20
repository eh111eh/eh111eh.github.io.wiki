# nlog(n) Sorting Algorithm
## Heap Sort
Designed to quickly find and move the max element; very useful to access the max/min element; in-place algorithm. <br/><br/>
i. Convert the input array into a max heap using `heapify`. <br/>
ii. Extract the max element (root of the heap) repeatedly and place it at the end of the array. <br/>
iii. Rebuild the heap after each extraction.

*Max heaps have the largest value at the root node, and min heaps have the smallest value at the root node.
*Heaps may contain duplicate values.

<img width="591" alt="Screenshot 2024-11-20 at 14 45 47" src="https://github.com/user-attachments/assets/235b9dc5-ae52-43ae-b8f3-29d47a7c9640">

The left child of an element at index $i$ is at $$2i+1$$ and the right child is at $2i+2$.

| Time Complexity                 | Space Complexity          |
| ------------------------------- | ------------------------- |
| Building the heap: $O(n)$       | $O(1)$ (in-place sorting) |
| Extracting elements: $O(nlogn)$ |                           |

Example
- Input: [4, 10, 3, 5, 1]
1. Build max heap: [10, 5, 3, 4, 1]
2. Swap 10 with 1: [1, 5, 3, 4, 10], heapify: [5, 4, 3, 1, 10]
3. Swap 5 with 1: [1, 4, 3, 5, 10], heapify: [4, 1, 3, 5, 10]
4. Swap 4 with 1: [1, 3, 4, 5, 10], heapify: [3, 1, 4, 5, 10]
5. Swap 3 with 1: [1, 3, 4, 5, 10], sorted.

Common Qs
- [Kth Largest Element In a Stream](https://neetcode.io/problems/kth-largest-integer-in-a-stream)
- [Kth Largest Element In An Array](https://neetcode.io/problems/kth-largest-element-in-an-array)
- [K Closest Points to Origin](https://neetcode.io/problems/k-closest-points-to-origin)
- [Last Stone Weight](https://neetcode.io/problems/last-stone-weight)

### Merge Sort
### Quicksort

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