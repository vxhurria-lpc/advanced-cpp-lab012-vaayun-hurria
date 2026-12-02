# Binary Search Tree Analysis Laboratory

## Core goal
Students must implement a binary search tree storing integer values and supporting insertion, search, removal, height, traversal, and balancing checks.

## Required operations
Students must implement and analyze:

- `insert(value)`
- `remove(value)`
- `contains(value)`
- `search(value)`
- `min()` and `max()`
- `height()`
- `isBalanced()`
- `clear()`
- traversal methods: inorder, preorder, postorder, and level-order

## Analysis expectations
Students should explain:

- average-case and worst-case complexity of insertion, search, and deletion;
- how tree shape affects cost;
- why balanced trees improve performance;
- traversal behavior and the ordering guarantees of different traversals;
- what happens when the tree becomes skewed.

## Big-O focus
Students should describe Big-O for:

- insert
- search
- remove
- min/max traversal
- height
- inorder/preorder/postorder
- level-order traversal

A rigorous answer should include both average and worst-case behavior.

## BST Analysis

In this section, **n** is the number of nodes and **h** is the tree's height. My `height()` counts edges, so an empty tree has height −1 and a single node has height 0.

### Big-Oh Summary

| Operation | Average (balanced, h ≈ log n) | Worst (skewed, h ≈ n) |
|---|---|---|
| `insert` | O(log n) | O(n) |
| `contains` / `search` | O(log n) | O(n) |
| `remove` | O(log n) | O(n) |
| `min` / `max` | O(log n) | O(n) |
| `height` | O(n) | O(n) |
| `isBalanced` | O(n log n) | O(n²) |
| `clear` | O(n) | O(n) |
| `inorder` / `preorder` / `postorder` | O(n) | O(n) |
| `levelOrder` | O(n) | O(n) |

### Why Shape Determines Cost

Insert, search, remove, min and max each follow a single path downward from the root. At every node, the BST ordering (smaller values go left, larger values go right) tells the operation which way to go, so it never has to check both sides. Each of these operations therefore costs **O(h)**.

- **Balanced tree:** each level roughly doubles the number of nodes, so h ≈ log₂ n. A balanced tree with a million nodes is only about 20 levels deep.
- **Skewed tree:** when values arrive in sorted order, every node gets only one child, the tree becomes a chain, and h = n − 1. The path-based operations then drop to **O(n)**, no better than a linked list. The tests show this: inserting `9, 8, 7, …, 1` produces a height of 8, while seven values inserted in mixed order produce a height of only 2.

A skewed tree also makes the recursion as deep as the tree, so a very large sorted insert risks a stack overflow.

**Notes on specific operations:**
- `insert` and `remove` call `containsRecursive` first, to reject duplicates or missing values. That makes two trips down the tree instead of one, but 2·O(h) is still O(h).
- `remove` handles three cases. A leaf is simply deleted. A node with one child is replaced by that child. A node with two children takes its in-order successor's value (the leftmost node of its right subtree), and then that successor is removed. All three stay within one root-to-leaf path, so removal is O(h).
- `min` and `max` just follow left or right pointers to the end of the tree, which is O(h).

### Why Balancing Helps

Balanced trees such as AVL trees and red-black trees rotate nodes after insertions and removals to keep h at O(log n), whatever order the data arrives in. That guarantees O(log n) insert, search and remove even for sorted input. My BST doesn't rebalance itself; `isBalanced()` only checks whether every node's left and right heights differ by at most 1. That check calls `height` at every node, so it costs O(n log n) on a balanced tree and O(n²) on a skewed one.

### Operations That Visit Every Node

`height`, `clear` and all four traversals must touch each node exactly once, so they cost **O(n)** no matter what shape the tree has. Shape only changes how much memory they need: the recursive ones use O(h) stack space, and `levelOrder` uses a queue that holds up to one full level, which can be about n/2 nodes in a balanced tree.

### What Each Traversal Guarantees

| Traversal | Visit Order | Guarantee or Use |
|---|---|---|
| Inorder | left, node, right | Values come out in **sorted ascending order**, which is the BST's key property |
| Preorder | node, left, right | The root comes first; inserting the values in this order rebuilds the same tree, so it's useful for copying a tree |
| Postorder | left, right, node | Children come before their parent; this is why `clear` deletes in postorder, so no node is freed while its children are still reachable |
| Level-order | top to bottom, left to right | Visits nodes by depth using a queue; shows the tree's shape level by level |

### Conclusion

Every BST operation that follows one path costs O(h). The tree's shape therefore decides its performance: O(log n) when it's balanced and O(n) when it's skewed. Traversals, `height` and `clear` are always O(n). A plain BST has no protection against sorted input, which is why balanced trees exist.