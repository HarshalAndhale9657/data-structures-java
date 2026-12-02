# Data Structures and Algorithms in Java

Practice implementations of common data structures and algorithms, written while learning DSA. Each folder is a topic; most files are a single class with a `main` method that runs a small demo. Many were written along a course, so some files use `java.util` classes to demonstrate the library alongside hand-written versions.

## What is implemented

Complexities are the standard ones for the algorithm used; only a few are stated in the code's own comments.

| Topic | File | Contents |
|---|---|---|
| Arrays / ArrayList | `Arraylist/Arraylist1.java` | `ArrayList` operations demo (add, insert, get, remove, set) |
| | `Arraylist/ContainerWithMostWater.java` | Two-pointer container-with-most-water, O(n) |
| Linked list | `LinkedList/LinkedList.java` | Singly linked list: add first/last/at index, remove first/last, iterative and recursive search, reverse, delete Nth from end, find middle, palindrome check |
| | `LinkedList/DoubleLL.java` | Doubly linked list: add first, remove first, reverse, print |
| | `LinkedList/checkCycle.java` | Cycle detection (Floyd) and cycle removal |
| | `LinkedList/mergeSort.java` | Merge sort on a linked list, O(n log n) |
| | `LinkedList/javaCollectionFramework.java` | `java.util.LinkedList` demo |
| Stack | `Stacks/StackB.java` | Stack backed by `ArrayList` (push, pop, peek) |
| | `Stacks/Stackc.java` | Stack backed by a linked list |
| | `Stacks/StockSpanProblem.java`, `nextGreaterElement.java`, `validParenthesis.java` | Monotonic-stack and bracket-matching problems |
| | `Stacks/reverseStack.java`, `usingFramework.java` | Push-at-bottom, reverse a stack, reverse a string with `java.util.Stack` |
| Queue | `queue/QueueA.java` | Circular queue on a fixed array (add, remove, peek, isFull, isEmpty) |
| | `queue/QueueLL.java` | `Queue` via `ArrayDeque` demo |
| Binary tree | `Binary Tree/Binary Tree 1/BinaryTree.java`, `BinaryTreesB.java` | Build from preorder array; preorder, inorder, postorder, level-order; height, count, sum; diameter (O(n^2) and O(n) versions) |
| | `Binary Tree/Binary Tree 1/Classroom.java` | Sum of level K, K-th ancestor, transform to sum tree |
| | `Binary Tree/Binary Tree 1/BinaryTreeQuestions.java` | Univalued-tree check, delete |
| Binary search tree | `BinarySearchTree/BST.java` | Insert, inorder, largest BST in a binary tree |
| Heap / priority queue | `Priority Queue/Classroom.java` | `java.util.PriorityQueue` with a `Comparable` class; a partial heap `add` |
| Hash map | `Hashmap/Classroom.java` | `java.util.HashMap` operations and longest zero-sum subarray |
| | `Hashmap/HashMapCode.java` | Hash map with chaining, started but incomplete (constructor, hash function and search helper only) |
| Graphs | `Graphs/Classroom.java` | Adjacency-list graph; BFS, DFS, path exists; cycle detection (undirected and directed); bipartite check; topological sort (DFS and Kahn's); union-find; Prim's MST |
| | `Graphs/kruskals.java` | Kruskal's MST with union-find |
| | `Graphs/questions.java` | Connect cities at minimum cost (Prim's) |
| | `Graphs/graph2.java` | Cycle detection with BFS |
| Dynamic programming | `Dynamic Programming/Classroom1.java` | Fibonacci (memoised and tabulated), 0/1 knapsack (memoised and tabulated), target-sum subset |
| | `Dynamic Programming/coinChange.java` | Number of ways to make a sum (tabulation, O(n * sum)) |
| Greedy | `greedy Algorithm/` | Activity selection, fractional knapsack, chocola (cutting) problem, minimum absolute difference of pairs |
| Backtracking | `Backtracking1/` | N-Queens, subsets of a string, permutations, grid paths, array backtracking demo |
| OOP | `oops/` | Classes, constructors, copy constructor, getters/setters, inheritance (single, multilevel, hierarchical), abstract classes |

## Known gaps

- Empty or placeholder files: `Backtracking1/Sudoku.java`, `Stacks/duplicateParenthesis.java`, `Stacks/maxAreaOfHistogram.java`, `Striver DSA list/basics/patterns.java`.
- `HashMapCode.java` and the heap in `Priority Queue/Classroom.java` are unfinished.
- Not every file has been checked for correct output. Two worth a second look before relying on them: `ContainerWithMostWater.storeWater2` (uses the larger of the two heights) and `GridProblem.gridWays` (the first recursive call passes `+1` instead of `i + 1`).
- `LinkedList/mergeSort.java` does not compile as committed (`ll.mergeSort` is not found on the list class).
- The repository also holds early C and Python practice files (`c language cwh/`, `PythonChp1/`) and committed `.class`/`.exe` binaries.

## Compile and run

Requires a JDK (the code was compiled here with JDK 22). Files are in the default package, and several folders reuse class names such as `Classroom`, so compile one folder at a time.

```bash
cd "Graphs"
javac Classroom.java
java Classroom
```

Some folders contain several files that define the same helper class (for example `oops/`); compile those files individually, e.g. `javac inheritance.java && java inheritance`.

## Licence

MIT, see [LICENSE](LICENSE).
