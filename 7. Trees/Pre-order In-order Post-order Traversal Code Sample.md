# 1. PREORDER (Root -> Left -> Right)

```
def preorder(root):
    if not root: return []
    result, stack = [], [root]    
    while stack:
        node = stack.pop()
        result.append(node.val)       # Record immediately
        if node.right: stack.append(node.right)
        if node.left:  stack.append(node.left)        
    return result
```


# 2. INORDER (Left -> Root -> Right)

```
def inorder(root):
    result, stack = [], []
    curr = root    
    while curr or stack:
        while curr:                   # Drill all the way down left
            stack.append(curr)
            curr = curr.left
        curr = stack.pop()            # Backtrack to parent
        result.append(curr.val)       # Record after left is done
        curr = curr.right             # Shift to right subtree
    return result
```


# 3. POSTORDER (Left -> Right -> Root)

```
def postorder(root):
    if not root: return []
    result, stack = [], [root]    
    while stack:
        node = stack.pop()
        result.append(node.val)       # Record in reverse order
        # Push LEFT first so RIGHT is processed before LEFT
        if node.left:  stack.append(node.left)
        if node.right: stack.append(node.right)
```     
    return result[::-1]               # Reverse (Root->Right->Left) to get (Left->Right->Root)
'''
