# nlog(n) Sorting Algorithm
## Heap Sort
Designed to quickly find and move the max element; very useful to access the max/min element; in-place algorithm. <br/><br/>
i. Convert the input array into a max heap using `heapify`. <br/>
ii. Extract the max element (root of the heap) repeatedly and place it at the end of the array. <br/>
iii. Rebuild the heap after each extraction.

*Max heaps have the largest value at the root node, and min heaps have the smallest value at the root node. <br/>
*Heaps may contain duplicate values.

<img width="672" alt="Screenshot 2024-11-20 at 15 43 26" src="https://github.com/user-attachments/assets/6f128bd7-9ed7-4d75-8f11-ab76dcec9ce9">

leftChild = **2i+1** <br/>
rightChild = **2i+2** <br/>
parent = **(i-2)/2** <br/>

| Operation   | Big-O Time | Big-O Space |
| ----------- | ---------- | ----------- |
| Get min/max | $O(1)$     | $O(1)$ (happens in-place) |
| Push        | $O(logn)$  | $O(1)$ (happens in-place) |
| Pop         | $O(logn)$  | $O(1)$ (happens in-place) |
| Heapify     | $O(n)$     | $O(1)$ (happens in-place) |
* Building a heap of size $n$ by pushing each element one by one runs $O(nlogn)$ time - $O(n)$ for building a heap, $O(logn)$ for heapify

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
- [Task Scheduler](https://neetcode.io/problems/task-scheduling)
- [Design Twitter](https://neetcode.io/problems/design-twitter-feed)

Practice code
```python
# ------- Heap Sort -------
# implementation of a heap
class Heap:
    # push - min heap
    def push(self, val):
        # append the input value into the endpoint of the queue
        self.heap.append[val]
        # our pointer i points `val`, which is very end of the queue
        i = len(self.heap) - 1

        # percolate up
        while i > 1 and self.heap[i] < self.heap[(i-2)//2]:
            tmp = self.heap[i]
            self.heap[i] = self.heap[(i-2)//2]
            self.heap[(i-2)//2] = tmp
            # update our point i
            i = (i-2)//2

    # pop - min heap
    def pop(self):
        """
        i. structural property
        ii. order property
        """
        # edge cases
        if len(self.heap) == 1:
            return None
        if len(self.heap) == 2:
            return self.heap.pop()

        # store root node (min element)
        res = self.heap[1]
        # swap the root node and the last child node
        self.heap[1] = self.heap.pop()
        # our pointer
        i = 1

        """
        i. both children (left & right)
        ii. left child only
        iii. no child
        """
        # percolate down as long as we have left child
        while 2*i + 1 < len(self.heap):
            # scenario i: both children
            if (2*i + 2) < len(self.heap) and self.heap[2*i + 2] < self.heap[2*i + 1] and self.heap[2*i + 2] < self.heap[i]:
                tmp = self.heap[i]
                self.heap[i] = self.heap[2*i + 2]
                self.heap[2*i + 2] = tmp
                i = 2*i + 2
            # scenario 2: left child only
            elif self.heap[i] > self.heap[2*i + 1]:
                tmp = self.heap[i]
                self.heap[i] = self.heap[2*i + 1]
                self.heap[2*i + 1] = tmp
                i = 2*i + 1
            # scenario 3: no child
            else:
                break
        return res
    
    def heapify(self, arr):
        """
        Heapify chages a randomly sorted array into heap.

        i. We calculate the index of the first non-leaf node,
        which is n/2, where n is the number of elements in the heap.
        ii. Starting from the first non-leaf node, we will percolate down,
        the exact same way we did in the pop() function.
        iii. After each iteration, we are going to decrement
        the index by 1 so we can perform percolate down on the next non-leaf node.
        iv. We will continue this process until we reach the root node.
        """
        # move the root node at index 0 to the end
        arr.append(arr[0])

        self.heap = arr

        # set the pointer (round down)
        ptr = len(self.heap) - 1 // 2

        # percolate down
        while ptr > 0:
            """
            Assuming we consider complete binary tree,
            possible scenarios:
                i. Both left/right child exist
                ii. Left child
                iii. No child
            """
            i = ptr
            while 2*i < len(self.heap):
                if (2*i+1 < len(self.heap) and
                    self.heap[2*i] > self.heap[2*i+1] and 
                    self.heap[i] > self.heap[2*i+1]):
                    tmp = self.heap[i]
                    self.heap[i] = self.heap[2*i+1]
                    self.heap[2*i+1] = tmp
                    i = 2*i+1
                elif self.heap[i] > self.heap[2*i]:
                    tmp = self.heap[i]
                    self.heap[i] = self.heap[2*i]
                    self.heap[2*i] = tmp
                    i = 2*i
                else:
                    break
            ptr -= 1
```

## Quicksort
Divide and conquer algorithm; break the problem down into smaller, more manageable parts. <br/><br/>

i. Pick indices `pivot`, `i`(iterated through the loop), `s`. <br/>
ii. Divide the array into two roughly equal halves; element smaller than pivot goes left side, element greater than pivot goes to right side.

<img width="662" alt="Screenshot 2024-11-22 at 21 51 02" src="https://github.com/user-attachments/assets/8756448f-0be4-4e42-91a4-0f6522d3f234">


|      Operation       | Big-O Time | Big-O Space |
| -------------------- | ---------- | ----------- |
| Partitioning (Best)  | $O(nlogn)$ | $O(logn)$   |
| Partitioning (Worst) | $O(n^2)$   | $O(n)$      |

*Each partition takes $O(n)$ time and number of levels in tree is $O(logn)$

Stability <br/>
Not stable because it exchanges non-adjacent element.

Common Qs
- [Kth Largest Element in an Array](https://neetcode.io/problems/kth-largest-element-in-an-array)
- [K Closest Points to Origin](https://neetcode.io/problems/k-closest-points-to-origin)

Practice Code
```python
# ------- Quick Sort -------
# implementation of a quick sort
def quickSort(arr, s, e):
    """
    i. set up pointers: pivot, left
    ii. partitioning
    iii. move pivot in between left & right paritions
    iv. quick sort left & right partitions
    """
    # edge case
    if e - s + 1 <= 1:
        return arr

    pivot = arr[e]
    left = s

    # partitioning: put elements smaller than pivot on left side
    for i in range(s, e):
        if arr[i] < pivot:
            tmp = arr[left]
            arr[left] = arr[i]
            arr[i] = tmp
            left += 1
    
    # move pivot in between left&right partition
    arr[e] = arr[left]
    arr[left] = pivot

    # quick sort left partition
    quickSort(arr, s, left - 1)

    # quick sort right partition
    quickSort(arr, left + 1, e)

    return arr
```


## Merge Sort

# Trees
## Various Trees
Binary tree / N-ary tree / Trie-tree / Red-Black tree / Splay tree / AVL tree

### Binary Tree
![IMG_188B6FD61199-1](https://github.com/user-attachments/assets/e97c9119-d150-4bcd-b8c8-fa74a59c5669)
- Effective in priority queues, sorting algorithms

```python
class TreeNode:
    def __init__(self, val):
        self.val = val
        self.left = None
        self.right = None
```

### N-ary Tree
<img width="543" alt="Screenshot 2024-11-22 at 23 44 52" src="https://github.com/user-attachments/assets/11f3b068-abba-4dc6-8973-6241a19b366f"> <br/>

- Many children at every node.
- The number of children for each node is not known.
- Effective in scenarios where each node may have multiple possible paths or branches: hierarchical data structures or decision trees.

```python
class Node:
    def __init__(self, data):
        self.data = data
        self.children = []
```

### Trie (Prefix Tree)
Very efficient to search a word (with prefix).

<img width="593" alt="Screenshot 2024-11-23 at 02 01 18" src="https://github.com/user-attachments/assets/6296ad96-a422-41bc-bce3-96bf1c5e6487">

- Since there're 26 letters (a-z), each node can have at most 26 children.
- Different from hashmap: hasmap isn't possible to do prefix search, i.e., Q. Is there any word starting with "a"?

Complexity <br/>
*where $w$ is the length of the word

|    Operation  | Time Complexity |
| ------------- | --------------- |
|  Insert Word  |      $O(w)$     |
|  Search Word  |      $O(w)$     | 
| Search Prefix |      $O(w)$     |

- Common Qs

Practice Code:
```python
# ------- Trie Tree -------
# implementation of a trie tree

class TrieNode:
    """
    i. Empty root, children of a node is hashmap (flexible)
    ii. Boolean value for each node to determine if it's the end of the word.
    iii. It's redundant to initalise the nodes with letters.
    """
    def __init__(self):
        self.children = {}
        self.word = False

class Trie:
    def __init__(self):
        self.root = TrieNode
    
    def insert(self, word):
        # insert a word if tree doesn't have one
        curr = self.root
        for c in word:
            if c not in curr.children:
                curr.children[c] = TrieNode()
            curr = curr.children[c] # update pointer
        # set endpoint
        curr.word = True

    def search(self, word):
        curr = self.root
        for c in word:
            if c not in curr.children:
                return False
            curr = curr.children[c]
        return curr.word
    
    def startsWith(self, prefix):
        curr = self.root
        for c in prefix:
            if c not in curr.children:
                return False
            curr = curr.children[c]
        return True
```

### Red-Black Tree
Self-balancing binary search tree; each node has an additional attribute, colour (black/red). Due to its efficient data retrieval/manipulation, it's useful when you do fairly frequent inserts, deletes, and retrievals on the tree.
- Guaranteed height of $O(logn)$ for $n$ items.
- Nodes require one storage bit to keep track of colour.
- The longest path (too to farthest NIL) is no more than twice the length of the shortest path (root to nearest NIL).
  - Shortest path: all black nodes
  - Longest path: alternating red and black
- Operations: Search, Insert, Remove -- Insert and Remove require rotation.

<img width="560" alt="Screenshot 2024-11-23 at 19 56 25" src="https://github.com/user-attachments/assets/15cb7123-f12b-49c9-8f70-ce9f2afdc5a4">

Rules
- A node is either red or black.
- The root and leaves (NIL) are black.
- If a node is red, then its children are black.
- All paths from a node to its NIL descendants contain the same number of black nodes (excluding the starting node).

|   Operation   | Time Complexity | Space Complexity |
| ------------- | --------------- | ---------------- |
|     Search    |   $O(logn)$     |       $O(n)$     |
|     Insert    |   $O(logn)$     |       $O(n)$     |
|     Remove    |   $O(logn)$     |       $O(n)$     |

## Tree Traversal Algorithms: BFS & DFS

## Basic tree construction: Traversal & Manipulation algorithms.

## Inorder, postorder and preorder


# Sliding Window & Two Pointers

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
3. Design of the algorithm - Verbally/visually explain it before actually coding it up
4. Code up
5. Time/Space complexity
5. Check validity with test cases