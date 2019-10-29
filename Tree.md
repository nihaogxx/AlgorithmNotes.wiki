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

**102. Binary Tree Level Order Traversal**

Given a binary tree, return the level order traversal of its nodes' values. (ie, from left to right, level by level).

For example:
Given binary tree [3,9,20,null,null,15,7],
    3
   / \
  9  20
    /  \
   15   7
return its level order traversal as:
[
  [3],
  [9,20],
  [15,7]
]

**Code:** O(n) - O(n)

    public List<List<Integer>> levelOrder(TreeNode root) {
        
        List<List<Integer>> res = new LinkedList<>();
        if (root == null) return res;
        List<Integer> list = new LinkedList<>();
        //q stores visited nodes 
        Queue<TreeNode> q = new LinkedList<>();
        q.add(root);
        list.add(root.val);
        res.add(new LinkedList(list)); // !!! must make a new copy of list !!!
        int count = list.size(); // number of children on the current level
        list.clear();
        
        while (!q.isEmpty()){
            
            TreeNode n = q.remove();
            count--;
            if (n.left != null) {
                list.add(n.left.val);// store children's values
                q.add(n.left);
            }
            if (n.right != null){
                list.add(n.right.val);
                q.add(n.right);
            }
            //nodes on the current level are all removed/processed
            if (count == 0){// now q and list are of the same length: q stores nodes, list stores corresponding values
                if (!list.isEmpty()){
                    res.add(new LinkedList(list));
                    count = list.size();
                    list.clear();
                }
                else break; // no children at the entire level
            }
            
        }
        return res;
    }

**Code2: Recursive** O(n) - O(n)

    List<List<Integer>> levels = new ArrayList<List<Integer>>();

    public void helper(TreeNode node, int level) {
        // start the current level
        if (levels.size() == level)
            levels.add(new ArrayList<Integer>());

         // fulfil the current level
         levels.get(level).add(node.val);

         // process child nodes for the next level
         if (node.left != null)
            helper(node.left, level + 1);
         if (node.right != null)
            helper(node.right, level + 1);
    }
    
    public List<List<Integer>> levelOrder(TreeNode root) {
        if (root == null) return levels;
        helper(root, 0);
        return levels;
    }

**100. Same Tree**

Given two binary trees, write a function to check if they are the same or not.

Two binary trees are considered the same if they are structurally identical and the nodes have the same value.

**Code:** Recursive

    public boolean isSameTree(TreeNode p, TreeNode q) {
        if (p == null && q == null) return true;
        if (p == null || q == null) return false;
        if (p.val != q.val) return false;
        
        return isSameTree(p.left, q.left) && isSameTree(p.right, q.right);
    }

**101. Symmetric Tree**

Given a binary tree, check whether it is a mirror of itself (ie, symmetric around its center).

For example, this binary tree [1,2,2,3,4,4,3] is symmetric:

    1
   / \
  2   2
 / \ / \
3  4 4  3

**Code:** Recursive

Time complexity : O(n). Because we traverse the entire input tree once, the total run time is O(n), where nn is the total number of nodes in the tree.

Space complexity : The number of recursive calls is bound by the height of the tree. In the worst case, the tree is linear and the height is in O(n). Therefore, space complexity due to recursive calls on the stack is O(n) in the worst case.

    public boolean isSymmetric(TreeNode root) {
        return isMirror(root, root);
    }
    
    public boolean isMirror(TreeNode t1, TreeNode t2) {
        if (t1 == null && t2 == null) return true;
        if (t1 == null || t2 == null) return false;
        return (t1.val == t2.val)
                && isMirror(t1.right, t2.left)
                && isMirror(t1.left, t2.right);
        //when t1, t2 are both the root, t1 has no right subtree, t2 has no left subtree, so both null, then isMirror(t1.left, t2.right) = true
    }

226. Invert Binary Tree

Invert a binary tree.

Example:

Input:

     4
   /   \
  2     7
 / \   / \
1   3 6   9
Output:

     4
   /   \
  7     2
 / \   / \
9   6 3   1

**Code: ** Recursive  O(n) - O(n): O(height) on stack, in worst case height = n

    public TreeNode invertTree(TreeNode root) {
        if (root == null) return root;
        
        TreeNode left = invertTree(root.left);
        TreeNode right = invertTree(root.right);
        root.left = right;
        root.right = left;
        return root;
    
    }

**257. Binary Tree Paths**

Given a binary tree, return all root-to-leaf paths.

Note: A leaf is a node with no children.

Example:

Input:

   1
 /   \
2     3
 \
  5

Output: ["1->2->5", "1->3"]

**Code:** Recursive1 O(n）- O(n) 

Space complexity : O(N). Here we use the space for a stack call and for a paths list to store the answer. paths contains as many elements as leafs in the tree and hence couldn't be larger than logN for the trees containing more than one element. Hence the space complexity is determined by a stack call. In the worst case, when the tree is completely unbalanced, e.g. each node has only one child node, the recursion call would occur N times (the height of the tree), therefore the storage to keep the call stack would be O(N). But in the best case (the tree is balanced), the height of the tree would be \log(N)log(N). Therefore, the space complexity in the best case would be O(log(N)).

  public void construct_paths(TreeNode root, String path, LinkedList<String> paths) {
    if (root != null) {
      path += Integer.toString(root.val);
      if ((root.left == null) && (root.right == null))  // if reach a leaf
      {
        paths.add(path);  // update paths
      } else {
        path += "->";  // extend the current path
        construct_paths(root.left, path, paths);
        construct_paths(root.right, path, paths);
      }
    }
  }

  public List<String> binaryTreePaths(TreeNode root) {
    LinkedList<String> paths = new LinkedList();
    construct_paths(root, "", paths);
    return paths;
  }

**Code:** Recursive2  O(n^2) - O(n)

    public List<String> binaryTreePaths(TreeNode root) {
        List<String> res = new LinkedList<String>();
        if (root == null) {
            return res;
        }
        // base case: is a leaf
        if (root.right == null && root.left == null) {
            res.add("" + root.val);
            return res;
        }
        List<String> l1= binaryTreePaths(root.left);
        List<String> l2 = binaryTreePaths(root.right);
        for (int i = 0; i < l1.size(); i++){
            String s = root.val + "->" + l1.get(i);
            l1.set(i, s);
        }
        
        for (int j = 0; j < l2.size(); j++){
            String s = root.val + "->" + l2.get(j);
            l2.set(j, s);
        }
        l1.addAll(l2); // return boolean, so cant return l1.addAll(l2) but l1
        res = l1;
        
        return res;
    }

**112. Path Sum**

Given a binary tree and a sum, determine if the tree has a root-to-leaf path such that adding up all the values along the path equals the given sum.

Note: A leaf is a node with no children.

Example:

Given the below binary tree and sum = 22,

      5
     / \
    4   8
   /   / \
  11  13  4
 /  \      \
7    2      1

**Code1:** Recursive

    public boolean hasPathSum(TreeNode root, int sum) {
        
        if (root == null) return false;
        // base case
        if (root.left == null && root.right == null) {// reach a leaf
            if (root.val == sum) return true;
        }
        else {
            sum = sum - root.val;
        }
        return hasPathSum(root.left, sum) || hasPathSum(root.right, sum);
        
    } 

**Code2: ** RecursiveII

//unlike a linkedList, we cannot pass it to helper as a parameter, otherwise when its value updated, 
    //it wont affect the following recursive call.
    public boolean found = false;
    public boolean hasPathSum(TreeNode root, int sum) {
        
        helper(root, 0, sum);
        return found;
            
    }
    
    public void helper(TreeNode root, int curSum, int sum){
        if (found) return;
        if (root != null) {
            curSum += root.val;
            
            if (root.left == null && root.right == null){// reach to a leaf
                if (curSum == sum)  {
                    found = true;
                    return;
                }
            }
            else {
                helper(root.left, curSum, sum);
                helper(root.right, curSum, sum);
            } 
        }
        
   }



**113. Path Sum II**

Given a binary tree and a sum, find all root-to-leaf paths where each path's sum equals the given sum.

Note: A leaf is a node with no children.

Example:

Given the below binary tree and sum = 22,

      5
     / \
    4   8
   /   / \
  11  13  4
 /  \    / \
7    2  5   1
Return:

[
   [5,4,11,2],
   [5,8,4,5]
]

**Code:** BackTracking (compare with 131)


    public List<List<Integer>> pathSum(TreeNode root, int sum) {
        List<List<Integer>> res = new LinkedList<List<Integer>>();
        List<Integer> path = new LinkedList<Integer>();
        helper(root, 0, sum, res, path);
        return res;
    }
    
    public void helper(TreeNode root, int curSum, int sum, List<List<Integer>> res, List<Integer> path){
        
        if (root != null) {
            curSum += root.val;
            path.add(root.val);
            if (root.left == null && root.right == null){// reach a leaf
                if (curSum == sum) {
                    res.add(new LinkedList<Integer>(path));
                }
                
            }
            else {
                if (root.left != null) {// if null,then path wont add more node, but still move the last in the path
                    helper(root.left, curSum, sum, res, path);
                    path.remove(path.size()-1);
                }
                if (root.right != null){
                    helper(root.right, curSum, sum, res, path);
                    path.remove(path.size()-1);
                }
            }
            
        }
        
    }

**298. Binary Tree Longest Consecutive Sequence**

Given a binary tree, find the length of the longest consecutive sequence path.

The path refers to any sequence of nodes from some starting node to any node in the tree along the parent-child connections. The longest consecutive path need to be from parent to child (cannot be the reverse).

Example 1:

Input:

   1
    \
     3
    / \
   2   4
        \
         5

Output: 3

Explanation: Longest consecutive sequence path is 3-4-5, so return 3.

**Code:** Top Down Depth-first Search    O(n) - O(n)(recursive call on stack)

    public int max = 0;
    public int longestConsecutive(TreeNode root) {
        helper(root, null, 0);
        return max;
    }
    
    public void helper(TreeNode p, TreeNode parent, int len){
        
      if (p != null){
          len = (parent != null && parent.val + 1 == p.val) ? len + 1 : 1; // not len++ !!!
          max = Math.max(max, len); 
          helper(p.left, p, len);
          helper(p.right, p, len);
        
      }
        
    }
