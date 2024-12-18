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

## Binary Search Trees
BST = Binary trees + sorted property
- Every node in the left subtree is smaller than the root and every node in the right subtree is greater than the root.
- Recursive property: property applies to all subtrees.
- It's more efficient than sorted array when inserting/deleting; BST takes $O(logn)$ vs sorted array takes $O(n)$.

|              Operation               | Time Complexity |
| ------------------------------------ | --------------- |
| Search/Insertion/Deletion (balanced) |    $O(logn)$    |
| Search/Insertion/Deletion (skewed)   |    $O(h)$       |

*where h is the height of the tree

Common Qs
- [Search In A Binary Search Tree](https://leetcode.com/problems/search-in-a-binary-search-tree/description/)
- [Insert into a Binary Search Tree](https://leetcode.com/problems/insert-into-a-binary-search-tree/description/)
- [Delete Node in a BST](https://leetcode.com/problems/delete-node-in-a-bst/description/)

```python
# ------- Binary Search Tree -------
# implementation of a binary search tree
class TreeNode:
    def __init__(self, val):
        self.val = val
        self.left = None
        self.right = None

class BinarySearchTree:
    #  O(logn) if balanced
    def search(root, target):
        """
        Compare the target and the root,
        and eliminate half (left/right) of subtrees;
        Recursive method
        """
        # base case: null or no bst
        if not root:
            return False
        
        if target > root.val:
            return BinarySearchTree.search(root.right, target)
        elif target < root.val:
            return BinarySearchTree.search(root.left, target)
        else:
            return True

    #  O(logn) if balanced
    def insert(root, val):
        """
        Insert a new node and return the root of the BST.
        """
        if not root:
            return TreeNode(val)
        
        if val > root.val:
            return BinarySearchTree.insert(root.right, val)
        elif val < root.val:
            return BinarySearchTree.insert(root.left, val)
        return root
    
    def minValueNode(root):
        curr = root
        while curr and curr.left:
            curr = curr.left
        return curr
    
    #  O(logn) if balanced
    def remove(root, val):
        """
        Remove a node and return the root of the BST.

        Two cases:
        i. The target node has 0 or 1 child
           - 0 child: pointer of its parent will point null
           - 1 child: pointer of its parent will point its child
        ii. The target node has 2 children
           - Find minimum value of the right subtree
           - Replace the root node to the min value
           - Remove that minimum value
        """
        if not root:
            return None
        
        # recursively call remove function
        # to search for the node to remove
        if val > root.val:
            root.right = BinarySearchTree.remove(root.right, val) # update right child after remove operation
        elif val < root.val:
            root.left = BinarySearchTree.remove(root.left, val)
        else:
            # node has no left child
            if not root.left:
                return root.right
            # node has no right child
            elif not root.right:
                return root.left
            # node has two children
            else:
                minNode = BinarySearchTree.minNode(root.right)
                root.val = minNode.val
                root.right = BinarySearchTree.remove(root.right, minNode.val)
        return root
```

## Tree Traversal Algorithms: DFS & BFS
### Depth-First Search (DFS)
It goes as deep as possible before backtrack/other operations.

We repeat the following three steps until we visit every node in a tree:
1. Pick the direction (left/right)
2. A pointer goes as deep down left as before it reaches null
3. A pointer backtracks to the root, and goes to right

Methods to traverse a tree in DFS:
- Inorder: left --> root --> right; efficient when getting nodes of BST in non-decreasing order
- Preorder: root --> left --> right: efficient when making a copy
- Postorder: left --> right --> root: efficient when deleting a tree
```
         Inorder                    Preorder           Postorder
       <3>  4                    <1>   4                        <6>  4    
          /    \                     /    \                       /     \
   <2>   3      6  <5>        <2>   3      6  <4>          <2>   3       6  <5>
        /      / \                 /      / \                   /       / \
  <1>  2  <4> 5   7  <6>    <3>   2  <5> 5   7  <6>      <1>   2  <3>  5   7  <4>
```

Complexity
- Time: $O(n)$
- Space: $O(logn)$ for balanced, $O(n)$ for skewed tree

Common Qs
- [Binary Tree Inorder Traversal](https://leetcode.com/problems/binary-tree-inorder-traversal/description/)
- [Kth Smallest Element In a Bst](https://neetcode.io/problems/kth-smallest-integer-in-bst)
- [Construct Binary Tree From Preorder And Inorder Traversal](https://neetcode.io/problems/binary-tree-from-preorder-and-inorder-traversal)

Practice Code
```python
class DFS:
    # left --> root --> right
    def inorder(root):
        # base case
        if not root:
            return
        # use recursion
        DFS.inorder(root.left)
        print(root.val)
        DFS.inorder(root.right)
    
    # root --> left --> right
    def preorder(root):
        # base case
        if not root:
            return
        
        print(root.val)
        DFS.preorder(root.left)
        DFS.preorder(root.right)

    # left --> right --> root
    def postorder(root):
        # base case
        if not root:
            return
        
        DFS.postorder(root.left)
        DFS.postorder(root.right)
        print(root.val)
```

### Breadth-First Search (BFS)
Visits all nodes on the same level before moving to the next level; traverse level by level
- Use ***queue***, specifically deque: remove elements from the head, append elements to the tail.

Complexity
- Time & Space: $O(n)$

Steps:
1. Append root to the queue
2. Enter while loop as long as the queue isn't empty
3. Remove the node in current level from queue
4. If the node has children, append them to queue
5. After current loop is done, increment level by 1

<img width="575" alt="Screenshot 2024-11-24 at 02 05 31" src="https://github.com/user-attachments/assets/ba125f85-117d-43c8-83d9-8f1999712cb3">

Common Qs
- [Binary Tree Level Order Traversal](https://neetcode.io/problems/level-order-traversal-of-binary-tree)
- [Binary Tree Right Side View](https://neetcode.io/problems/binary-tree-right-side-view)

Practice Code
```python
# ------- BFS: Breadth First Search -------
# implementation of a breadth first search
from collections import deque

def bfs(root):
    """
    i. append root to queue.
    ii. enter while loop as long as queue is not empty.
    iii. remove node in current level from queue.
    iv. if node has children, append them to queue.
    v. increment level by 1 after current loop is done.
    """
    # step i
    queue = deque()
    level = 0
    if root:
        queue.append(root)
    
    # step ii
    while len(queue) > 0:
        print("level: ", level)
        for i in range(len(queue)):
            # step iii
            curr = queue.popleft()
            print(curr.val)
            #step iv
            if curr.left:
                queue.append(curr.left)
            if curr.right:
                queue.append(curr.right)
        # step v
        level += 1
```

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
Helpful [video](https://youtu.be/qvZGUFHWChY?si=hNe0BKyrDkx9Ubhc) & [code](https://github.com/msambol/dsa/blob/master/trees/red_black_tree.py) links

Self-balancing binary search tree; each node has an additional attribute, colour (black/red). Due to its efficient data retrieval/manipulation, it's useful when you do fairly frequent inserts, deletes, and retrievals on the tree.
- Guaranteed height of $O(logn)$ for $n$ items.
- Nodes require one storage bit to keep track of colour.
- The longest path (too to farthest NIL) is no more than twice the length of the shortest path (root to nearest NIL).
  - Shortest path: all black nodes
  - Longest path: alternating red and black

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

**Operations**
- Search, Insert, Remove: Insert and Remove require rotation.
1. Rotation: Rearranging subtrees to decrease the height of the tree
   - Doesn't affect the order of elements
   - $O_t(1)$
     ```
             Left-rotation                       Right-rotation
         x                    y                x               y
          \                  / \              /               / \
           y       --->     x   b            y        --->   a   x                            
          / \               \               / \                  /        
         a   b               a             a   b                b
     ```
2. Insertion
   ```
             Z's relationships

                    B   <-- grandparent
                   / \
       uncle -->  D   A  <-- parent
                      /
                     z
   ```
   - Strategy: Insert Z and color it red --> recolor and rotate nodes to fix violation.
     1. Z = root -> color black
     2. Z.uncle = red -> recolor
     3. Z.uncle = black(triangle) -> rotate Z.parent
     4. Z.uncle = black(line) -> rotate Z.grandparent & recolor
   - $O_t(logn)$

3. Deletion
   - $O_t(logn)$
   - Transplant: Helps us move subtrees within the tree
   - Delete: Delete the node
   - Delete_fixup: Fix any red-black violations

Practice Code:
```python
# ------- Red-Black Tree -------
# implementation of a red-black tree

BLACK = True
RED = False

class Node:
    def __init__(self, key):
        """
        key: value stored in the node.
        p: parent node.
        color: new node is initialised in color red.
        left: left child of the node.
        right: right child of the node.
        """
        self.key = key
        self.p = None # parent
        self.color = RED
        self.left = None
        self.right = None

class RedBlackTree:
    def __init__(self):
        self.NIL = Node(99999)
        self.NIL.color = BLACK
        self.NIL.left = None
        self.NIL.right = None
        self.root = self.NIL
    
    # O(1)
    def left_rotate(self, x):
        y = x.right
        x.right = y.left

        if y.left != self.NIL:
            y.left.p = x
        
        y.p = x.p

        if x.p is None:
            self.root = y
        elif x == x.p.left:
            x.p.left = y
        else:
            x.p.right = y 

        y.left = x 
        x.p = y

    # O(1)
    def right_rotate(self, x):
        y = x.left 
        x.left = y.right 

        if y.right != self.NIL:
            y.right.p = x

        y.p = x.p 

        if x.p is None:
            self.root = y 
        elif x == x.p.right:
            x.p.right = y 
        else:
            x.p.left = y 

        y.right = x 
        x.p = y

    # O(logn) total
    def insert(self, key):
        """
        Four possible scenarios
        1. Z = root -> color black
        2. Z.uncle = red -> recolor
        3. Z.uncle = black(triangle) -> rotate Z.parent
        4. Z.uncle = black(line) -> rotate Z.grandparent & recolor
        """
        z = Node(key)
        z.left = self.NIL
        z.right = self.NIL

        y = None 
        x = self.root
        
        while x != self.NIL:
            y = x
            if z.key < x.key:
                x = x.left 
            else:
                x = x.right 
        
        z.p = y 
        if y == None:
            self.root = z 
        elif z.key < y.key: 
            y.left = z 
        else:
            y.right = z

        self.insert_fixup(z)

    # O(logn)
    def insert_fixup(self, z):
        while z.p and z.p.color == RED:
            if z.p == z.p.p.left:
                y = z.p.p.right 
                if y.color == RED:
                    z.p.color = BLACK
                    y.color = BLACK 
                    z.p.p.color = RED
                    z = z.p.p
                else:
                    if z == z.p.right:
                        z = z.p 
                        self.left_rotate(z)
                    z.p.color = BLACK
                    z.p.p.color = RED 
                    self.right_rotate(z.p.p)
            else:
                y = z.p.p.left 
                if y.color == RED:
                    z.p.color = BLACK
                    y.color = BLACK
                    z.p.p.color = RED
                    z = z.p.p
                else:
                    if z == z.p.left:
                        z = z.p 
                        self.right_rotate(z)
                    z.p.color = BLACK
                    z.p.p.color = RED 
                    self.left_rotate(z.p.p)
            if z == self.root:
                break
        self.root.color = BLACK

    # O(logn) total
    def delete(self, k):
        """
        Three possible scenarios:
        i. left child is NIL
        ii. right child is NIL
        iii. neither child is NIL
        """
        z = self.search(k)

        if z == self.NIL:
            return "Key not found!"

        y = z
        y_orig_color = y.color 
        
        # case 1
        if z.left == self.NIL:
            x = z.right 
            self.transplant(z, z.right)
        # case 2
        elif z.right == self.NIL:
            x = z.left
            self.transplant(z, z.left)
        # case 3
        else:
            y = self.minimum(z.right)
            y_orig_color = y.color
            x = y.right 
            
            if y.p == z:
                x.p = y
            else:
                self.transplant(y, y.right)
                y.right = z.right
                y.right.p = y
            
            self.transplant(z, y)
            y.left = z.left 
            y.left.p = y 
            y.color = z.color 
        
        if y_orig_color == BLACK:
            self.delete_fixup(x)

    # O(logn)
    def delete_fixup(self, x):
        while x != self.root and x.color == BLACK:
            if x == x.p.left:
                w = x.p.right
                # type 1
                if w.color == RED:
                    w.color = BLACK
                    x.p.color = RED
                    self.left_rotate(x.p)
                    w = x.p.right
                # type 2
                if w.left.color == BLACK and w.right.color == BLACK:
                    w.color = RED 
                    x = x.p 
                else:
                    # type 3
                    if w.right.color == BLACK:
                        w.left.color = BLACK
                        w.color = RED
                        self.right_rotate(w)
                        w = x.p.right
                    # type 4
                    w.color = x.p.color 
                    x.p.color = BLACK 
                    w.right.color = BLACK 
                    self.left_rotate(x.p)
                    x = self.root
            else:
                w = x.p.left
                # type 1
                if w.color == RED:
                    w.color = BLACK
                    x.p.color = RED
                    self.right_rotate(x.p)
                    w = x.p.left
                # type 2
                if w.right.color == BLACK and w.left.color == BLACK:
                    w.color = RED 
                    x = x.p 
                else:
                    # type 3
                    if w.left.color == BLACK:
                        w.right.color = BLACK
                        w.color = RED
                        self.left_rotate(w)
                        w = x.p.left
                    # type 4
                    w.color = x.p.color 
                    x.p.color = BLACK 
                    w.left.color = BLACK 
                    self.right_rotate(x.p)
                    x = self.root
        x.color = BLACK

    # O(1)
    def transplant(self, u, v):
        if u.p == None:
            self.root = v
        elif u == u.p.left:
            u.p.left = v 
        else:
            u.p.right = v
        v.p = u.p

    # O(h) = O(logn) for RB trees
    def search(self, k):
        x = self.root
        while x != self.NIL and k != x.key:
            if k < x.key:
                x = x.left
            else:
                x = x.right
        return x
```

### Splay tree

### AVL tree

# Linked Lists

### Singly Linked Lists

They can be stored in memory not contiguously; not in the order of reference.

```
|   ListNode   |
|--------------|
| value | next |
```
- value: stores value of the node
- next: stores reference to the next node

```python
# ------- Singly Linked Lists -------
# implementation of singly linked lists

class ListNode:
    def __init__(self, val):
        self.val = val
        self.next = None
```

Traversal
```python
# traversal
cur = ListNode1
while cur:
    cur = cur.next
```

Operations with two pointers: `head`, `tail`
1. Appending
```python
# appending
tail.next = ListNode4
tail = ListNode4
```

<img width="539" alt="Screenshot 2024-11-25 at 00 21 46" src="https://github.com/user-attachments/assets/557cc38a-afcb-4294-bb4b-1e4e5e283825">

2. Deleting
```python
# deleting
head.next = head.next.next
```

<img width="539" alt="Screenshot 2024-11-25 at 00 21 58" src="https://github.com/user-attachments/assets/bd6f4299-b9d9-4be4-9163-6b5c612ac5a5">

Complexity
| Operation | Big-O Time | Note |
| --------- | ---------- | ---- |
| Access    | $O(n)$     |      |
| Search    | $O(n)$     |      |
| Insertion | $O(1)^*$   |      |
| Deletion  | $O(1)^*$   |      |
 * $O(1)^*$: Assuming you already have a reference to the node at the desired position

Common Qs
- [Reverse Linked List](https://neetcode.io/problems/reverse-a-linked-list)
- [Merge Two Sorted Lists](https://neetcode.io/problems/merge-two-sorted-linked-lists)

### Doubly Linked Lists

```
|       ListNode      |
|---------------------|
| prev | value | next |
```
- prev: stores reference to the previous node
- value: stores value of the node
- next: stores reference to the next node

Operations
1. Insertion End
```python
tail.next = ListNode4
ListNode4.prev = tail
tail = tail.next
```
<img width="539" alt="Screenshot 2024-11-25 at 00 33 05" src="https://github.com/user-attachments/assets/d31aaf90-b2ba-402e-a80a-c773bc9de1ff">

2. Insertion Front
```python
Listnode4.next = head
ListNode1.prev = ListNode4
head = ListNode4
```

3. Deletion End
```python
ListNode2 = tail.prev
ListNode2.next = null
tail = ListNode2
```

4. Deletion Front
```python
head.next.prev = null
head = head.next
```

Complexity <br/>
As same as singly linked list

Common Qs
- [Design Linked List](https://leetcode.com/problems/design-linked-list/description/)
- [Design Browser History](https://leetcode.com/problems/design-browser-history/description/)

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

## Sliding Window & Two Pointers

### Sliding Window (Fixed)
Maintain two pointers that are k apart from each other. <br/>
Use `hash sets` for $O(1)$ lookup, removal, and add.

Complexity
- Time: $O_t(1)$ due to hash set.
- Space: $O_s(k)$ because we store at most k distinct elements in our hash set.

Common Qs
- [Contains Duplicate II](https://leetcode.com/problems/contains-duplicate-ii/description/)
- [Number of Sub Arrays of Size K and Avg Greater than or Equal to Threshold](https://leetcode.com/problems/number-of-sub-arrays-of-size-k-and-average-greater-than-or-equal-to-threshold/description/)

```python
# ------- Sliding Window (Fixed) -------
# implementation of sliding window (fixed)

"""
Q. Given an array, return true if there are two elements
within a window of size k that are equal.

* Two pointers L and R start from different positions in this case.
"""

def closeDuplicates(nums, k):
    """
    Set window of size <=k using hash sets.
        - Efficiently check if we have any duplicates in the window

    Possible Scenarios:
    i. Window size is greater than k
        --> shift L by incrementing by 1 & remove element L is pointing from the set.
    ii. Duplicate found --> return true
    iii. Otherwise, simply add the element R pointer is pointing to the set.
    """
    window = set()
    L = 0

    for R in range(len(nums)):
        if R - L + 1 > k:
            window.remove(nums[L])
            L += 1
        if nums[R] in window:
            return True
        window.add(nums[R])

    return False
```

### Sliding Window (Variable Size)
When we don't have a fixed window size and we need to keep expanding our window as long as our window meets a certain constraint.

Complexity
- Time: $O_t(n)$ because the inner loop don't necessarily run $n$ times at every iteration.

Common Qs
- [Minimum Size Subarray Sum](https://leetcode.com/problems/minimum-size-subarray-sum/description/)
- [Longest Substring Without Repeating Characters](https://neetcode.io/problems/longest-substring-without-duplicates)
- [Longest Repeating Character Replacement](https://neetcode.io/problems/longest-repeating-substring-with-replacement)

```python
# ------- Sliding Window (Variable Size) -------
# implementation of sliding window (variable size)

def longestSubarray(nums, k):
    """
    Q. Find the length of the longest subarray
    with the same value in each position.

    * we can initialise two pointers L and R at the same position.

    i. If nums[L] = nums[R]: store max window size.
    ii. If not, shift L pointer to R.
    """
    length = 0
    L = 0

    for R in range(len(nums)):
        if nums[L] != nums[R]:
            L = R
        length = max(length, R - L + 1)
    return length

def shortestSubarray(nums, target):
    """
    Q. Find the minimum length subarray, where the sum is greater than or equal
    to the target. Assume all values are positive.

    * we can initialise two pointers L and R at the same position.

    i. Check if window has a sum greater than or equal to the target.
       - expanding window from the right.
    ii. Once window satisfies the condition, minimise the window size by
        shrinking window from the left.
    """
    L, total = 0, 0
    length = float("inf")

    for R in range(len(nums)):
        total += nums[R]
        while total >= target:
            length = min(length, R - L + 1)
            total -= nums[L]
            L += 1
    return 0 if length == float("inf") else length
```

### Two Pointers
Take care of two individual elements that two pointers are pointing at, rather than the window.

Complexity
- Time: $O(n)$ because we only visit each element once.

Common Qs
- [Valid Palindrome](https://neetcode.io/problems/is-palindrome)
- [Two Sum II Input Array is Sorted](https://neetcode.io/problems/two-integer-sum-ii)
- [Remove Duplicates From Sorted Array](https://leetcode.com/problems/remove-duplicates-from-sorted-array/description/)
- [Remove Duplicates From Sorted Array II](https://leetcode.com/problems/remove-duplicates-from-sorted-array-ii/description/)
- [Container With Most Water](https://neetcode.io/problems/max-water-container)
- [Trapping Rain Water](https://neetcode.io/problems/trapping-rain-water)

```python
# ------- Two Pointers -------
# implementation of two pointers

# O_t(n)
def isPalindrome(word):
    """
    Q. Check if an array is palindrome.

    i. Initialise two pointers L, R at the edges of given array.
    ii. Check if word[L] = word[R] as long as L and R don't cross each other.
    """
    L, R = 0, len(word) - 1

    while L < R:
        if word[L] != word[R]:
            return False
        L += 1
        R -= 1
    return True

# O_t(n)
def targetSum(nums, target):
    """
    Q. Given a sorted input array, return the two indicies of two
    elements which sums up to the target value. Assume there's
    exactly one solution.

    i. Initialise two pointers L, R at the edges of given array.
    ii. Sum nums[L] + nums[R]
        - If sum > target, then decrement R
        - If sum < target, then increment L
    """
    L, R = 0, len(nums) - 1

    while L < R:
        if nums[L] + nums[R] > target:
            R -= 1
        elif nums[L] + nums[R] < target:
            L += 1
        else:
            [L, R]
```

# Graphs
- well-known graph algorithms for distance, search, connectivity, cycle-detection.
- 3 basic ways to represent a graph in memory: objects & pointers, matrix, adjacency list.
-  basic graph traversal algorithms, breadth-first search and depth-first search.

## Basics

Graph consists of:
- Vertices: which is referred to as nodes in trees/linked lists.
- Edges: pointers connecting nodes.
- *Complete graph*: a graph with $V$ vertices and $V^2$ edges.

$$E <= V^2,$$
where $E$ is the number of edges and $V$ is the number of vertices, assuming no duplicate edges.

| Directed Graph                             |      Undirected Graph   |
| ------------------------------------------ | ----------------------- |
| Pointers connecting edges have a direction | Edges have no direction |
| trees, linked lists                        |                         |

Common Formats of Graphs: Matrix, Adjacency Matrix, Adjacency List
1. Matrix
- $O_s(n*m)$, where $n, m$ are # of rows and columns 
- `0`s are vertices.

```python
grid = [[0, 0, 0, 0],
        [1, 1, 0, 0],
        [0, 0, 0, 1],
        [0, 1, 0, 0]]
```
<img width="440" alt="Screenshot 2024-11-25 at 01 41 54" src="https://github.com/user-attachments/assets/19062f24-e72a-4acc-9a91-855bd033fa06">


2. Adjacency Matrix
- Index of the array represents a vertex itself.
- Always square matrix
- $O_s(V^2)$, where $V$ is # of vertices.

```python
adjMatrix = [[0, 0, 0, 0],
             [1, 1, 0, 0],
             [0, 0, 0, 1],
             [0, 1, 0, 0]]

# an edge exists from v1 to v2
adjMatrix[v1][v2] = 1

# an edge exists from v2 to v1
adjMatrix[v2][v1] = 1

# No edge exists from v1 to v2
adjMatrix[v1][v2] = 0

# No edge exists from v2 to v1
adjMatrix[v2][v1] = 0
```

<img width="580" alt="Screenshot 2024-11-25 at 01 53 48" src="https://github.com/user-attachments/assets/333d9c05-7ea3-458b-8a10-4e1ccdbd5c5d">


3. Adjacency List
- More space efficient compared to an adjacency matrix.
- $O_s(V+E)$

```python
# GraphNode used for adjacency list
class GraphNode:
    def __init__(self, val):
        self.val = val
        self.neighbors = []
```

## Matrix DFS, BFS

### Matrix - DFS
- We move in all four directions: up, down, left and right.
- DFS is recursive in nature.

Say our question is:
```
Q: Count the unique paths from the top left to the bottom right.
A single path may only move along 0's and can't visit the same cell more than once.

matrix = [[0,0,0,0],
          [1,1,0,0],
          [0,0,0,1],
          [0,1,0,0]]
```

Base cases
1. A unique path doesn't exist: return `0`
- Going out of bounds: `c` / `r` becomes negative OR go goes beyond the length of matrix.
- Already visited that coordinate; hash set
- Coordinate `1`.

2. A unique path does exist: return `1`
- Path exists from `matrix[0][0]` to `matrix[3][3]`
- increment the total number of valid paths by 1

Think of this practice code (especially backtrack) carefully:
```python
# Matrix (2D Grid)
grid = [[0, 0, 0, 0],
        [1, 1, 0, 0],
        [0, 0, 0, 1],
        [0, 1, 0, 0]]

# Count paths (backtracking)
def dfs(grid, r, c, visit):
    ROWS, COLS = len(grid), len(grid[0])
    if (min(r, c) < 0 or
        r == ROWS or c == COLS or
        (r, c) in visit or grid[r][c] == 1):
        return 0
    if r == ROWS - 1 and c == COLS - 1:
        return 1

    visit.add((r, c))

    count = 0
    count += dfs(grid, r + 1, c, visit)
    count += dfs(grid, r - 1, c, visit)
    count += dfs(grid, r, c + 1, visit)
    count += dfs(grid, r, c - 1, visit)

    visit.remove((r, c))
    return count
```

Complexity
- Time: $O_t(n*m)$, where $n$, $m$ are # of rows and columns.
- Space: $O_s(4^{nm})$

Common Qs
- [Number of Islands](https://neetcode.io/problems/count-number-of-islands)
- [Max Area of Island](https://neetcode.io/problems/max-area-of-island)

### Matrix - BFS
- Commonly used to find the shortest path in a graph.
- Allow ourselves to move in 4 directions (horizontally and vertically).
- Use a hash set: keep track of visited vertices.
- Use a double ended queue: keep track of all visited vertices at each level and keep track of the current level.

Say our question is:
```
Q: Find the length of the shortest path
from top left of the grid to the bottom right.

# Matrix (2D Grid)
grid = [[0, 0, 0, 0],
        [1, 1, 0, 0],
        [0, 0, 0, 1],
        [0, 1, 0, 0]]
```

```python
# Shortest path from top left to bottom right
def bfs(grid):
    ROWS, COLS = len(grid), len(grid[0])
    visit = set()
    queue = deque()
    queue.append((0, 0))
    visit.add((0, 0))

    length = 0
    while queue:
        for i in range(len(queue)):
            r, c = queue.popleft()
            if r == ROWS - 1 and c == COLS - 1:
                return length

            neighbors = [[0, 1], [0, -1], [1, 0], [-1, 0]]
            for dr, dc in neighbors:
                if (min(r + dr, c + dc) < 0 or
                    r + dr == ROWS or c + dc == COLS or
                    (r + dr, c + dc) in visit or grid[r + dr][c + dc] == 1):
                    continue
                queue.append((r + dr, c + dc))
                visit.add((r + dr, c + dc))
        length += 1
```

<img width="595" alt="Screenshot 2024-11-25 at 03 20 04" src="https://github.com/user-attachments/assets/3df553c3-e1a4-4c50-b82e-4bd403e45196">

Complexity
- Time: $O_t(n*m)$
- Space: $O_s(n*m)$

Common Qs
- [Shortest Path in Binary Matrix](https://leetcode.com/problems/shortest-path-in-binary-matrix/description/)
- [Rotting Oranges](https://neetcode.io/problems/rotting-fruit)

## Adjacency List
- Unlike matrix graph, no need to worry about going out of bounds.
- Use `haspmap = { "vertex": [neighbors(=vertices)] }`, assuming all values of keys are unique.

```python
# ------- Adjacency List -------
# implementation of adjacency list

# GraphNode used for adjacency list
class GraphNode:
    def __init__(self, val):
        self.val = val
        self.neighbor = []

# Or use a HashMap
adjList = { "A": [], "B": [] }

# Given directed edges, build an adjacency list
edges = [["A", "B"], ["B", "C"], ["B", "E"], ["C", "E"], ["E", "D"]]

adjList = {}

for src, dst in edges:
    if src not in adjList:
        adjList[src] = []
    if dst not in adjList:
        adjList[dst] = []
    adjList[src].append(dst)
```

### DFS on an adjacency list
Say we want to count the number of paths that lead from a source to destination.

```python
# DFS on an adjacency list
def dfs(node, target, adjList, visit):
    """
    i. Recursively run DFS until we reach the target node.
       --> return `1` after reaching
    ii. Once found a path, backtrack by removing nodes from
        visit hashmap and return count
    """
    if node in visit:
        return 0
    if node == target:
        return 1
    
    count = 0
    visit.add(node)
    # recursively fun DFS until we reach the target
    for neighbor in adjList[node]:
        count += dfs(neighbor, target, adjList, visit)
    # once found a path, backtrack
    visit.remove(node)

    return count
```

Complexity
- Time: $O_t(N^v)$, where $N$ and $v$ are # of edges and height of the tree.
  - Very inefficient; exponential growth

### BFS on an adjacency list
Say we want to find the shortest path from node to target. <br/>
--> We keep increasing the length at each level until we find the target vertex.

```python
# BFS on an adjacency list
# Shortest path from node to target
def bfs(node, target, adjList):
    """
    Keep increasing the length at each level, 
    until we find the target vertex.

    i. Set and initialise variables: length, queue, visit
    ii. Run BFS as long as queue is not empty
        - Pop node (starting point) from queue
        - If node has neighbor that we haven't visited,
          add to `visit` and `queue`
        - When moving to next level, increment length by 1
        - When curr == target, return length
    """
    length = 0
    queue = deque()
    queue.add(node)
    visit = set()
    visit.add(node)

    while queue:
        for i in range(len(queue)):
            curr = queue.leftpop()
            if curr == target:
                return length
            
            for neighbor in adjList[curr]:
                if neighbor not in visit:
                    visit.add(neighbor)
                    queue.append(neighbor)
        
        length += 1
    return length
```

Complexity
- Time: $O_t(V+E)$ where $V$ and $E$ are # of vertices and edges.

Common Qs
- [Clone Graph](https://neetcode.io/problems/clone-graph)
- [Course Schedule](https://neetcode.io/problems/course-schedule)

### Summary
- Matrix vs Adjacency List
  - Matrix: Every coordinate of matrix works as a node/vertex
  - Adjacency List: Use hash map to store vertex and its neighbors

- Matrix DFS/BFS vs Adjacency DFS/BFS (&Big-O)

|                |            DFS          |          BFS         |
| -------------- | ----------------------- | -------------------- | 
|     Matrix     | $O_t(n*m), O_s(4^{nm})$ | $O_t(n*m), O_s(n*m)$ |
| Adjacency List |    $O_t(N^V), O_s(N)$   | $O_t(V+E), O_s(V+E)$ |

# Brainstorming steps
1. What can be constraints? Any assumptions?
2. Example input/output & edge cases
3. Design of the algorithm - Verbally/visually explain it before actually coding it up
4. Code up
5. Time/Space complexity
5. Check validity with test cases