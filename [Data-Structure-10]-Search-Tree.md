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
* LL -> Left child -> Left Tree
* RR
* LR
* RL

### LL

# 2-3 Tree

# 2-3-4 Tree

# B Tree