# Morris Traversal 

**Morris Traversal** is a way to traverse a binary tree in **O(1) extra space**.

- No Recursion means No Stack 
- No Extra Space as well 

It works by **temporarily modifying the tree** (creating “threads”) so you can return to a node after visiting its left subtree.

## Core idea (intuition)

Normally, inorder traversal needs a stack:

```cpp
go left---> process ---> go right
```

**Problem : **After going left, how do you come back?

**Morris Answer : ** Use the tree itself to remember the path. 

## How?

For each node:

- Find its **inorder predecessor** (rightmost node in left subtree)
- Make it point back to current node

```
pred->right = curr   (temporary thread)
```

So later, you can come back **without a stack.**

## Common Steps (Morris Traversal)

For every node:

1. If `left == NULL`
   → visit node
   → move to `right`
2. Else:
   - Find **predecessor** (rightmost node in left subtree)
   - If `pred->right == NULL`
     → create thread (`pred->right = root`)
     → move to `left`
   - Else (thread exists)
     → remove thread (`pred->right = NULL`)
     → move to `right`

### Inorder (L → N → R)

Visit node **AFTER coming back from left subtree**

**Where do we add?**

- If `left == NULL` → add
- If thread exists (`pred->right != NULL`) → add

Complete Code : https://leetcode.com/problems/binary-tree-inorder-traversal/submissions/1982682890

```cpp
if(!root->left){
    ans.push_back(root->val);
    root = root->right;
}else{
    TreeNode* pred = predecessor(root);
    if(pred->right){
        ans.push_back(root->val); // visit here
        pred->right = NULL;
        root = root->right;
    }else{
        pred->right = root;
        root = root->left;
    }
}
```

### Preorder (N → L → R)

Visit node **BEFORE going to left subtree**

**Where do we add?**

- If `left == NULL` → add
- If thread is being created (`pred->right == NULL`) → add

Complete Code : https://leetcode.com/problems/binary-tree-preorder-traversal/submissions/1982687900

```cpp
if(!root->left){
    ans.push_back(root->val);
    root = root->right;
}else{
    TreeNode* pred = predecessor(root);
    if(pred->right){
        pred->right = NULL;
        root = root->right;
    }else{
        ans.push_back(root->val); // visit here
        pred->right = root;
        root = root->left;
    }
}
```

### 🔥 Key Difference (One Line)

- **Inorder:** add when **coming back** (thread exists)
- **Preorder:** add when **going down** (thread created)

### Postorder (L → R  → N)

Start from Preorder Template

```cpp
if(!root->left){
    ans.push_back(root->val);
    root = root->right;
}else{
    TreeNode* pred = predecessor(root);
    if(pred->right){
        pred->right = NULL;
        root = root->right;
    }else{
        ans.push_back(root->val);
        pred->right = root;
        root = root->left;
    }
}
```

#### (ONLY 3 edits)

##### 1. Add dummy node (mandatory)

```cpp
TreeNode* dummy = new TreeNode(0);
dummy->left = root;
root = dummy;
```

##### 2. Remove ALL `push_back`

 No direct visiting in postorder

##### 3. Replace “thread break” logic

**Before (preorder):**

```cpp
if(pred->right){
    pred->right = NULL;
    root = root->right;
}
```

**After (postorder):**

```cpp
if(pred->right){
    addReverse(root->left, pred, ans);  // ⭐ ONLY NEW LINE
    pred->right = NULL;
    root = root->right;
}
```

Complete Code : https://leetcode.com/problems/binary-tree-postorder-traversal/submissions/1982711235

## Some Standard BST Problems

### 1. [Kth Smallest Element in BST](https://leetcode.com/problems/kth-smallest-element-in-a-bst/description/)

Solution : https://leetcode.com/problems/kth-smallest-element-in-a-bst/submissions/1982723673

### 2. [Recover Binary Search Tree](https://leetcode.com/problems/recover-binary-search-tree/description/)

Solution : https://leetcode.com/problems/recover-binary-search-tree/submissions/1982830922

### 3. [Flatten Binary Tree To LL](https://leetcode.com/problems/flatten-binary-tree-to-linked-list/)

Solution : https://leetcode.com/problems/flatten-binary-tree-to-linked-list/submissions/1982923232