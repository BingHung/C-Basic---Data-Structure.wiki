*BST
 * Search , Insert , Delete ... the performance depend on the height of the tree 
 * if there are n nodes in the tree (max height : n , min height : log2n + 1 )
 * Tree structure more complete , the performance is much better 
 * Here comes up a concept called "Height Balanced Binary Tree" from "Adelson-Velskii" and "Landis" -> AVL Tree
 
# AVL Tree
* Def : If it is not an empty tree , and its height balanced 
 * TL , TR are also height balanced tree
 * math.abs(TL.height-TR.height) <= 1

## Balance Factor (BF) 
* -> (-1 , 0 , 1 ) ， TL.h - TR.h

## Adjustment (since insert or delete , the tree may incline , we adjust the tree depend on the position that node insert or delete ...)
* LL -> Left child -> Left Tree (10-5) -> 1 Case
* RR -> Right child -> Right Tree (10-7) -> 1 Case
* LR -> Left child -> Right Tree (10-9) -> 2 Cases
* RL -> Right child -> Left Tree (10-13) -> 2 Cases

# 2-3 Tree
* degree of the node (2~3) -> 2 node / 3 node 
* interior node must be 2-node
* 2-node(1 key) (L , R)
* 3-node(2 keys) (L , M , R)
* All nodes are on the same level
* height is lower (log2(n+1) or log3(n+1))
* time complexity same as AVL O(logn) depend on the height 

## [Search] 2-3 Tree
* Null means search fail 
* time complexity O(logn)

## [Insert] 2-3 Tree
* Case1 => Search first -> have blank space -> just insert
* Case2 => Search First -> Full -> Push the mid to parent 
* time complexity O(logn)

## [Delete] 2-3 Tree
* Case1 Delete interior node
* Case2 Delete leaf node 
 * Case 2-1 (10-23) 
 * Case 2-2 (R has 2 keys)(10-23) -> rotate (R , CCW)
 * Case 2-3 (L has 2 keys)(10-24) -> rotate (L , CW)
 * Case 2-4 (LMR, all of them just have one key) (10-24 ~ 25) -> merge 
      * Case 2-4-1 -> delete mid -> merge right  
      * Case 2-4-2 -> delete left -> merge left
      * Case 2-4-3 -> delete right -> merge right

# 2-3-4 Tree
* degree of interior node (2~3~4) -> 2 node , 3 node , 4 node 
* similar as 2-3 tree ...

# B Tree

## m-way search tree 
* interior node degree <= m
* include (BST , AVL , 2-3 , 2-3-4 ...)

## B tree Definition 
* order = 3 B tree = 2-3 Tree
* order = 4 B tree * 2-3-4 Tree 

## [Searching] B Tree
* similar to 2-3 and 2-3-4 tree

## [Insert] B Tree
* similar to 2-3 and 2-3-4 tree

## [Delete] B Tree 
* similar to 2-3 and 2-3-4 tree