## Inorder traversal:
## preorder traversal
## post-order traversal:
`class Solution {
    public: void traverse(Node * node, vector < int > & ans)
    {
        if (node == NULL)
            return;
        // ans.push_back(node->data); 
        traverse(node -> left, ans);

        traverse(node -> right, ans);
        ans.push_back(node -> data);
    }
    // Function to return a list containing the postorder traversal of the tree.
    vector < int > postOrder(Node * root) {
        // Your code here
        vector < int > ans;
        traverse(root, ans);
        return ans;

    }
};`

The time complexity of this code is **O(n)**, where **n** is the number of nodes in the binary tree.

### Breakdown:
- The `traverse` function follows a **postorder traversal** (left → right → root).
- Each node is visited **once**, and the operations performed at each node (checking for NULL, recursive calls, pushing data into the vector) take **constant time** **O(1)**.
- Since the function recursively calls itself for each node in the tree exactly **once**, the total number of operations is **proportional to the number of nodes**.

Thus, the overall complexity is **O(n)**, making it an efficient traversal approach for a binary tree.

Let me know if you need further clarification!