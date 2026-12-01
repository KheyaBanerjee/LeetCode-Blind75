The tree traversal falls into 2 main categories:


# 1. Depth-First Search (DFS)
DFS explores as far down a branch as possible before backtracking. 
It is typically implemented using recursion or an explicit stack and has three standard variants for binary trees based on when the root node is visited:

## • Preorder (Root → Left → Right). Visits the current node first, then the left subtree, and finally the right subtree.
        It is commonly used to create a copy of a tree or generate prefix expressions.
        
## • Inorder (Left → Root → Right). Visits the left subtree first, then the current node, and finally the right subtree. 
        On a Binary Search Tree (BST), this retrieves node values in ascending sorted order.

## • Postorder (Left → Right → Root). Visits the left subtree, then the right subtree, and processes the current node last. 
        It is used to safely delete a tree from leaves to root or evaluate postfix expressions.


# 2. Breadth-First Search (BFS)
BFS explores the tree horizontally rather than vertically, using a First-In, First-Out (FIFO) queue.

## • Level-Order Traversal. Visits nodes level by level from top to bottom, moving left to right across each depth.         
        It is useful for finding the shortest path in an unweighted tree, calculating maximum width, or serializing a tree.
