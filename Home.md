Welcome to the C-DataStructure wiki!
Array, Linked List, Tree, Graph, Sorting and Searching
### 1. Array, Linked List
: Stack, Queue(Circular/Non-circular), Priority Queue
### 2. Binary Tree
1. Perfect Binary Tree
    - Internal node: 2 childeren
    - External(Leaf) node: 0 child node
2. Full Binary Tree
    - Perfect Binary Tree that every Leaf node has same level(depth)
3. Complete Binary Tree
    - until (L-1): Full Binary Tree
    - Last level nodes should exist from the left
### 3. Height-balanced Tree: AVL, BST, RB Tree, T Tree, 2-3 Tree
### 4. Multi-degree Tree: Quad Tree
### 5. k-d Tree, Trie, ...
### 6. Sorting Algorithms and Performace(Time/Space Complexity)
0. Sorting
    - Internal / External
      - Internal Sort: general sorting (in main memory)
      - External Sort: sorted data resides in main memory and secondary memory
    - In-place and Stable
      - In-place Sort / Non In-place Sort: Need more memory or not
      - Stable Sort / Unstable Sort: Keep eqaul elements in original sequence or not
    - Advantages
      - Fast join of multiple tables (in a relational database)
      - Binary search (O(log2 n) performance)
      - Speedy sequential search (that can stop in the middle of a search)
## 1. Insertion Sort
- ![image](https://user-images.githubusercontent.com/77564623/167179635-0f22c4a0-a7ab-4e86-b4dc-3914980fd53b.png)
- https://www.youtube.com/watch?v=OGzPmgsI-pQ&list=PLqM7alHXFySHrGIxeBOo4-mKO4H8j2knW&index=3
- Average & Worst Case: O(n^2)
- Best Case: O(n) = Already sorted case.
- Space Complexity: O(1) (in-place sort)
- Stable Sorting
  - Good when the list is already partially sorted.

## 2. Selection Sort
- ![image](https://user-images.githubusercontent.com/77564623/167179971-d597c83e-1152-4bf6-a83e-64ce5b8eb378.png)
- https://www.youtube.com/watch?v=xWBP4lzkoyM
- Best, Average, Worst: O(n^2) (n is the number of keys in the list)
- Space Complexity: O(1) (in-place sort)
  - generally worse than insertion sort


## 3. Merge Sort
- ![image](https://user-images.githubusercontent.com/77564623/167180126-eeef7d51-8583-4bd1-a6c3-b8dd855d09e9.png)
- https://www.youtube.com/watch?v=JSceec-wEyw&list=PLqM7alHXFySHrGIxeBOo4-mKO4H8j2knW&index=4
- https://www.geeksforgeeks.org/merge-sort/

## 4. Quick Sort
- ![image](https://user-images.githubusercontent.com/77564623/167180742-1035b412-8af4-4eac-99c4-e0f3376a79a3.png)
- https://www.youtube.com/watch?v=PgBzjlCcFvc&list=PLqM7alHXFySHrGIxeBOo4-mKO4H8j2knW&index=2

## 5. Bubble Sort
- https://www.geeksforgeeks.org/bubble-sort/
- https://www.youtube.com/watch?v=nmhjrI-aW5o&list=PLqM7alHXFySHrGIxeBOo4-mKO4H8j2knW&index=6

## 6. Heap Sort
-
-

## 7. Counting Sort
-
![image](https://user-images.githubusercontent.com/77564623/168609593-04654476-2548-49a0-9cc5-10ae106cc891.png)

-

## 8. Radix Sort
-
-
