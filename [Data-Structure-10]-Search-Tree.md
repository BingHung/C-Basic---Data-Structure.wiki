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

## [Insert] 2-3 Tree

## [Delete] 2-3 Tree

# 2-3-4 Tree

# B Tree