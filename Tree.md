**144. Binary Tree Preorder Traversal**

Given a binary tree, return the preorder traversal of its nodes' values.

Example:

Input: [1,null,2,3]
   1
    \
     2
    /
   3

Output: [1,2,3]

**Code: Recursive** (faster)

List<Integer> list = new ArrayList<>();
    
    public List<Integer> preorderTraversal(TreeNode root) {
        if (root != null){
            list.add(root.val);  
            preorderTraversal(root.left);
            preorderTraversal(root.right);
        }
        
        return list;
    }

**Code2: DFS with stack** Top -> Bottom, Left -> Right

    public List<Integer> preorderTraversal(TreeNode root) {
        
        Stack<TreeNode> stack = new Stack<>(); // Stack for DFS
        List<Integer> list = new ArrayList<>();
        if (root == null) return list;
        stack.push(root);

        while (!stack.isEmpty()){
            TreeNode node = stack.pop();
            list.add(node.val);
            if (node.right != null) { // push right before left since FILO
                stack.push(node.right);
            }
            if (node.left != null){
                stack.push(node.left);
            }
          
        }
        
        return list;
    }

**94. Binary Tree Inorder Traversal**  Left > root > right

Given a binary tree, return the inorder traversal of its nodes' values.

Example:

Input: [1,null,2,3]
   1
    \
     2
    /
   3

Output: [1,3,2]

**Code1** Recursive

    List<Integer> list = new ArrayList<>();
    public List<Integer> inorderTraversal(TreeNode root) {
        
        if (root != null) {
            inorderTraversal(root.left);
            list.add(root.val);
            inorderTraversal(root.right);
        }
        
        return list;
    }

**Code2:** Stack + DFS

    public List<Integer> inorderTraversal(TreeNode root) {
        List<Integer> list = new ArrayList<>();
        Stack<TreeNode> stack = new Stack<>();
        TreeNode cur = root;
        while (cur != null || !stack.isEmpty()){
            // if cur != null find the far left bottom and push all the left children alongside
            while (cur != null) {
                stack.push(cur); 
                cur = cur.left;
            }
            //pop the top and add to the list
            cur = stack.pop();
            list.add(cur.val);
            // check if it has a right child
            // if not, then not going to the inside loop but keep popping the stack in the next round
            // if yes, then go thru the above process 
            cur = cur.right; 
            
        }
        
        return list;
    }

**145. Binary Tree Postorder Traversal** Bottom > Top, Left > Right

Given a binary tree, return the postorder traversal of its nodes' values.

Example:

Input: [1,null,2,3]
   1
    \
     2
    /
   3

Output: [3,2,1]

**Code1:** Stack + DFS

    public List<Integer> postorderTraversal(TreeNode root) {
        List<Integer> list = new ArrayList<>();
        Stack<TreeNode> stack = new Stack<>();
        TreeNode cur = root;
        
        // when cur = null: 1.the root is null, OR 2. the previous top has no right child and is added to the list already
        while (cur != null || !stack.isEmpty()){
            // if cur != null find the far left bottom and push all the left children alongside
            while (cur != null) {
                stack.push(cur); 
                cur = cur.left;
            }
            //peek the top and see if it has a right child
            cur = stack.peek();
            // if no right child, pop the current and to the list.
            if (cur.right == null){
                stack.pop();
                list.add(cur.val);
                cur = cur.right;// cur = null now
            }
            // if has right child, add the right part in the next round
            // but before that we should set cur.right to null, otherwise infinite loop
            // since after adding its right part, it will check if it has right child again, we dont want it to add the right part again.
            else {
                TreeNode temp = cur.right;
                cur.right = null;
                cur = temp;
            }
             
            
        }
        return list;    
    }