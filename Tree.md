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

**Approach1:**

1- use a queue to store visited nodes

2- use an int count for the number of nodes on current level

3- start from the root and get into the while loop

4- remove the head of the queue, and decrement count by 1. if has left child, add its value to list, and add the node to the queue. do the same with right child

5- keep doing step 4 till count = 0, which means all the nodes on current level are processed(removed from queue), and all the nodes on next level are added to the queue with their values added to the list. Thus we add the list to res, reset the count value to the size of the list, and clear the list for the children of next level.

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
            //  Or two while loops
            //  int size = q.size();
            //  List<Integer> list = new ArrayList<>();
            //  while(size-- > 0) {
            //    TreeNode node = q.poll();
            //    list.add(node.val);
            //    if(node.left != null)
            //      q.add(node.left);
            //    if(node.right != null)
            //      q.add(node.right);
            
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

**Approach2:** Top-Bottom DFS O(n) - O(n)

1- use a helper to pass current node and its level

2- if levels.size = its level (e.g. size is 3, level is 3, then this is the 4th level), then the current node is the start of a level, so we need to create a list for this level

3- get the list for current level and add the current node

4- recursive call on its children.

**Code2: **

    List<List<Integer>> levels = new ArrayList<List<Integer>>();

    public void helper(TreeNode node, int level) {
        // start the current level
        if (levels.size() == level) // the start of a level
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

**[PreOrder]**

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

**Approach:**

Two trees are a mirror reflection of each other if:

Their two roots have the same value.

The right subtree of each tree is a mirror reflection of the left subtree of the other tree.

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
        
    }

226. Invert Binary Tree 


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

**Approach:** Recursive  O(n) - O(n): O(height) on stack, in worst case height = n

1- invert left subtree and right subtree

2- switch the two children at the root;

**Code: ** 

    public TreeNode invertTree(TreeNode root) {
        if (root == null) return root;
        // if is a leaf, return root (work without it)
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

**Approach 1:** Top-Bottom DFS O(n）- O(n) 

1- use a helper to pass current node, current path and res

2- if current node is not null, then add current node to path. if its a leaf, then current path is complete, we add it to res. Or else, we extend the path by passing the current path to recursive calls on its children.

**Code:** 

Space complexity : O(N). Here we use the space for a stack call and for a paths list to store the answer. paths contains as many elements as leafs in the tree and hence couldn't be larger than logN for the trees containing more than one element. Hence the space complexity is determined by a stack call. In the worst case, when the tree is completely unbalanced, e.g. each node has only one child node, the recursion call would occur N times (the height of the tree), therefore the storage to keep the call stack would be O(N). But in the best case (the tree is balanced), the height of the tree would be log(N). Therefore, the space complexity in the best case would be O(log(N)).

    
      public void construct_paths(TreeNode root, String path, LinkedList<String> paths) {
        if (root != null) {
            path += Integer.toString(root.val);
            if ((root.left == null) && (root.right == null))  // if reach a leaf
                paths.add(path);  // update paths
            else {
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

**Approach 2:** Not Preferable  O(n^2) - O(n)

1- get the res of left subtree and right subtree

2- for each path in these two trees, add the root to the head of it

**Code:** 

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

**Approach1:** 

1- if current node is not a leaf, then get the target sum for its subtree(s), which is (sum - root.val), and pass it to recursive calls on its children: hasPathSum(root.left, sum) || hasPathSum(root.right, sum);

2- when reach a leaf, check if its value = its target sum, if yes, return true 

**Code1:**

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

**Code2: ** 

    //must be public so all recursive call share the same info 
    public boolean found = false;
    public boolean hasPathSum(TreeNode root, int sum) {
        
        helper(root, 0, sum);
        return found;
            
    }
    
    public void helper(TreeNode root, int curSum, int sum){
        if (found) return;// every recursive call return true once found.
        if (root != null) {
            curSum += root.val;
            
            if (root.left == null && root.right == null){// reach to a leaf
                if (curSum == sum)  {
                    found = true;
                    return;
                }
            }
            else {// if pass found as a parameter, found will always be false. 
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
                    path.remove(path.size()-1); // list is not like boolean or string (compare with                                                                                                                  previous problem)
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

**111. Minimum Depth of Binary Tree**

Given a binary tree, find its minimum depth.

The minimum depth is the number of nodes along the shortest path from the root node down to the nearest leaf node.

Note: A leaf is a node with no children.

Example:

Given binary tree [3,9,20,null,null,15,7],

    3
   / \
  9  20
    /  \
   15   7

**Approach1:** Recursion  O(height) on stack, in worst case height = n

**Code:** O(n) - O(n): 

    public int minDepth(TreeNode root) {
        // base case
        if (root == null) return 0;
        
        // work without this line but slower
        if (root.left == null && root.right == null) {// leaf
            return 1;
        }
        
        // only has one child
        if (root.left == null && root.right != null) {
            return 1 + minDepth(root.right);
        }
        if (root.right == null && root.left != null) {
            return 1 + minDepth(root.left);
        }
        // has two children
        return 1 + Math.min(minDepth(root.left), minDepth(root.right));
    }

**Approach2:** **DFS Iteration**

Time complexity : in the worst case for a balanced tree we need to visit all nodes level by level up to the tree height, that excludes the bottom level only. This way we visit N/2 nodes, and thus the time complexity is O(N).

Space complexity : is the same as time complexity here O(N).

**Code:**

  public int minDepth(TreeNode root) {
    LinkedList<Pair<TreeNode, Integer>> stack = new LinkedList<>();
    if (root == null) {
      return 0;
    }
    else {
      stack.add(new Pair(root, 1));
    }

    int current_depth = 0;
    while (!stack.isEmpty()) {
      Pair<TreeNode, Integer> current = stack.poll();
      root = current.getKey();
      current_depth = current.getValue();
      if ((root.left == null) && (root.right == null)) {
        break;
      }
      if (root.left != null) {
        stack.add(new Pair(root.left, current_depth + 1));
      }
      if (root.right != null) {
        stack.add(new Pair(root.right, current_depth + 1));
      }
    }
    return current_depth;
  }

**[PostOrder]**

104. Maximum Depth of Binary Tree (height)

Given a binary tree, find its maximum depth.

The maximum depth is the number of nodes along the longest path from the root node down to the farthest leaf node.

Note: A leaf is a node with no children.

Example:

Given binary tree [3,9,20,null,null,15,7],

    3
   / \
  9  20
    /  \
   15   7
return its depth = 3.

**Approach1:** Bottom -> Top   O(n) - O(n): O(height) on stack, in worst case height = n

**Code:** 

    public int maxDepth(TreeNode root) {
        
        if (root == null) return 0;
        
        if (root.left == null && root.right == null){// work without this line but slower
            
            return 1;
        }
        
        return 1 + Math.max(maxDepth(root.left), maxDepth(root.right));
        
    }

**Approach2:** Top -> Bottom

**Code:**

class Solution {
    int maxD = 0;
    public int maxDepth(TreeNode root) {
        
        getD(root, 1);
        
        return maxD;
    }
    
    public void getD(TreeNode p, int depth){
        
        if (p != null){
            
            maxD = Math.max(maxD, depth);
            getD(p.left, depth + 1);
            getD(p.right, depth +1);
        }
        
    }
}

**110. Balanced Binary Tree**

Given a binary tree, determine if it is height-balanced.

For this problem, a height-balanced binary tree is defined as:

a binary tree in which the left and right subtrees of every node differ in height by no more than 1.

 

Example 1:

Given the following tree [3,9,20,null,null,15,7]:

    3
   / \
  9  20
    /  \
   15   7

**Approach:** Recursion

1- a tree is balanced if its left subtree is balanced and its right subtree is balance, and also their difference in height <= 1.

2- write a height function which is the same as 104. Maximum Depth of Binary Tree.

**Code:**

    public boolean isBalanced(TreeNode root) {
        if (root == null) return true;
        
        return isBalanced(root.left) && isBalanced(root.right) && (Math.abs(height(root.left) - height(root.right))) <= 1;
    }
    
    public int height(TreeNode root) {// same as MaxDepth
    // An empty tree has height -1
    if (root == null) {
        return -1;
    }
    if (root.left == null && root.right == null){// work without this line but slower
        return 0;
    }    
        
    return 1 + Math.max(height(root.left), height(root.right));
  }

**250. Count Univalue Subtrees**

Given a binary tree, count the number of uni-value subtrees.

A Uni-value subtree means all nodes of the subtree have the same value.

Example :

Input:  root = [5,1,5,5,5,null,5]

              5
             / \
            1   5
           / \   \
          5   5   5

Output: 4

**Approach:** DFS

1- write a isUni function to determine if a subtree is a uni value tree.

2- a tree is uni value when:

case1: The node has no children (base case)

case2: All of the node's children are univalue subtrees, and the node and its children all have the same value

3- have a global int variable to count the number of univalue trees


**Code:**

    public int count = 0;
    public int countUnivalSubtrees(TreeNode root) {
        
        if (root == null) return 0;
        isUni(root);
               
        return count;
    }
    
    public boolean isUni(TreeNode p){

        if (p == null) return true;
        if (p.left == null && p.right == null) {//case 1:  a leaf is a uniValue subtree
            count++;
            return true;
        }

        boolean isUni = false;   
        // if not get a reference first, this line may not be run(so count wont be updated) cuz of the || operator
        boolean uniL = isUni(p.left); 
        boolean uniR = isUni(p.right);
        //case 2: both left and right children are univalue subtrees, and the node and its children all have the same value
        if (p.left == null || (uniL && p.val == p.left.val)){
            isUni = true;
        } 
        if(isUni && p.right != null) {
            if (p.right.val != p.val || !uniR) {
                isUni = false;
            }
        }
        if (isUni) {
            count++;
        }
        
        return isUni;
    }

**366. Find Leaves of Binary Tree**

Given a binary tree, collect a tree's nodes as if you were doing this: Collect and remove all leaves, repeat until the tree is empty.

**Approach1:**  O(nlogn) - O(n^2)

1- use a helper to get all the current leaves, add them to a list, and remove them from the tree

2- while the root is not null, keep calling the helper, and add the complete list to the res

3- !!!when current node is root, update the root reference to null in the main function after removed it from the tree, otherwise root will always != null


**Code:**  

  public List<List<Integer>> findLeaves(TreeNode root) {

    List<List<Integer>> res = new LinkedList<>();

    while(root != null){
      System.out.println(root.val);
      List<Integer> list = new LinkedList<>();
      TreeNode p = helper(root, null, list); // complete the list and remove the leaves
      //check if the latest removed leaf is root
      if (p == null) {
        root = null;// without this line the while loop will go infinitely !!!
      }
      res.add(list);

    }

    return res;
  }

  public TreeNode helper(TreeNode p, TreeNode parent, List<Integer> list){

    if (p != null) {

      if (p.left == null && p.right == null) { // a leaf
        // add to the list
        list.add(p.val);
        // remove from tree
        if (parent == null) {// p is the root
          p = null;

        }
        else {
          if (p == parent.left) {
            parent.left = null;
          }
          else parent.right = null;
        }
      }

      else {
        helper(p.left, p, list);
        helper(p.right, p, list);

      }
    }
    return p;
  }

**Approach2:**

1- use a global hash map to store <height, nodes of this height>

2- use an global int maxH to track the max height

3- in the height function: get the height of each node (maxDepth), if the map contains this height, get the list and add the node to it, if not, create a new list. then compare maxH to current height and update maxH.

4- in the main function: call height(root) to get the maxH updated. traverse the map and add each layer of the map to the res.

**107. Binary Tree Level Order Traversal II** (compare to 102)

Given a binary tree, return the bottom-up level order traversal of its nodes' values. (ie, from left to right, level by level from leaf to root).

For example:
Given binary tree [3,9,20,null,null,15,7],
    3
   / \
  9  20
    /  \
   15   7

return its bottom-up level order traversal as:
[
  [15,7],
  [9,20],
  [3]
]

**Approach1:** BFS with queue(same as 102)

**Code:**

    public List<List<Integer>> levelOrderBottom(TreeNode root) {
        List<List<Integer>> res = new LinkedList<>();
        if (root == null) return res;
        Queue<TreeNode> q = new LinkedList<>();
        q.add(root);
        
        while(!q.isEmpty()){
            int size = q.size();
            List<Integer> list = new LinkedList<>();
            while(size-- > 0) {
                TreeNode n = q.remove();
                list.add(n.val);
                if (n.left != null) {
                    q.add(n.left);
                }
                if (n.right != null){
                    q.add(n.right);
                }
            }
            res.add(0,list); // add at the head
        }
        
        return res;
    }
 

Approach2: DFS + recurssion

1- get the max height while creating a new list for each level

2- traverse the tree and add nodes to their corresponding list by their level

**Code:**

class Solution {
    
    public int maxH = -1; // height: -1    depth: 0
    public List<List<Integer>> levelOrderBottom(TreeNode root) {
        List<List<Integer>> res = new LinkedList<>();
        if (root == null) return res;
        getHeight(root, 0, res);
        addNodes(root, res, 0);
        return res;
    }
    
    public void getHeight(TreeNode p, int height, List<List<Integer>> res) { // top -> bottom
        
        if (p != null) {
            
            if (height > maxH) {
                res.add(new LinkedList<>());
                maxH = height;
            }
            
            getHeight(p.left, height + 1, res);
            getHeight(p.right, height + 1, res);
        }
        
    }
    public void addNodes(TreeNode p, List<List<Integer>> res, int level) {
        
        if (p != null){
            
            List<Integer> list = res.get(maxH - level);
            list.add(p.val);
            addNodes(p.left, res, level+1);
            addNodes(p.right, res, level + 1);
        }
    }
    
}


**103. Binary Tree Zigzag Level Order Traversal**

Given a binary tree, return the zigzag level order traversal of its nodes' values. (ie, from left to right, then right to left for the next level and alternate between).

For example:
Given binary tree [3,9,20,null,null,15,7],
    3
   / \
  9  20
    /  \
   15   7
return its zigzag level order traversal as:
[
  [3],
  [20,9],
  [15,7]
]

**Approach:** BFS  same as 102, 107

1- use a boolean to track if the current level should be reversed

2- if yes, add the nodes at the head of the list

**Code:**

    public List<List<Integer>> zigzagLevelOrder(TreeNode root) {
        
        List<List<Integer>> res = new LinkedList<>();
        if (root == null) return res;
        boolean reverse = false;
        Queue<TreeNode> q = new LinkedList<>();
        q.add(root);
        
        while(!q.isEmpty()){
            int size = q.size();
            List<Integer> list = new LinkedList<>();
            while(size-- > 0) {
                TreeNode n = q.remove();
                if (reverse){
                    list.add(0, n.val);// adding at the head. the only change here
                }
                else list.add(n.val);
                if (n.left != null) {
                        q.add(n.left);
                    }
                    if (n.right != null){
                        q.add(n.right);
                    }
            }
            reverse = !reverse;
            res.add(list); 
        }
        
        return res;
        
    }

199. Binary Tree Right Side View

Given a binary tree, imagine yourself standing on the right side of it, return the values of the nodes you can see ordered from top to bottom.

Example:

Input: [1,2,3,null,5,null,4]
Output: [1, 3, 4]
Explanation:

   1            <---
 /   \
2     3         <---
 \     \
  5     4       <---

**Code:**

    public List<Integer> rightSideView(TreeNode root) {
        
        List<Integer> res = new LinkedList<>();
        if (root == null) return res;
        LinkedList<TreeNode> q = new LinkedList<>(); // Queue doesnt support get()
        q.add(root);

        
        while (!q.isEmpty()){
            int size = q.size();
            TreeNode farRightNode = q.getLast();
            res.add(farRightNode.val); 
            
            while(size-- > 0){
                TreeNode n = q.remove();
                if (n.left != null) {
                    q.add(n.left);
                }
                if (n.right != null){
                    q.add(n.right);
                }
            }
        }
        return res;
    }

**98. Validate Binary Search Tree**

Given a binary tree, determine if it is a valid binary search tree (BST).

Assume a BST is defined as follows:

The left subtree of a node contains only nodes with keys less than the node's key.
The right subtree of a node contains only nodes with keys greater than the node's key.
Both the left and right subtrees must also be binary search trees.
 

Example 1:

    2
   / \
  1   3

Input: [2,1,3]
Output: true

**Approach:**

1- if left subtree is valid then get its biggest node(the far right one), and see if it's smaller than root

2- if yes, then check if right subtree is valid(recursion) and if its smallest number if bigger than root

3- if still yes, return true.


**Code: **

    public boolean isValidBST(TreeNode root) {
        boolean valid = false;
        if (root == null) return true;
        
        // even the biggest node of left subtree is smaller than the root, 
        //then all nodes on left subtree must be smaller than the root.
        if (root.left == null || (isValidBST(root.left) && getFarRight(root.left).val < root.val)) {
            valid = true;
        }
        
        if (valid && root.right != null) {
            // even the smallest node the right subtree is bigger than the root,
            // then all nodes on the right subtree must be bigger than the root.
            if (!isValidBST(root.right) || getFarLeft(root.right).val <= root.val){
                valid = false;
            }
        }
        
        return valid;
    }
    
    public TreeNode getFarLeft(TreeNode root) {
        if (root == null) return root;
        
        while(root.left != null) {
            root = root.left;
        }
        
        return root;
    }
    
    public TreeNode getFarRight(TreeNode root){
        if (root == null) return root;
        
        while (root.right != null) {
            root = root.right;
        }
        return root;
    }


**235. Lowest Common Ancestor of a Binary Search Tree**

Given a binary search tree (BST), find the lowest common ancestor (LCA) of two given nodes in the BST.

According to the definition of LCA on Wikipedia: “The lowest common ancestor is defined between two nodes p and q as the lowest node in T that has both p and q as descendants (where we allow a node to be a descendant of itself).”


Example 1:

Input: root = [6,2,8,0,4,7,9,null,null,3,5], p = 2, q = 8
Output: 6
Explanation: The LCA of nodes 2 and 8 is 6.

**Approach:**

1- base case: if p, q are on the different subtrees of root, or if one of them is the root, then their lowestCommonAncestor is the root

2- if they are on the same subtree of root, then call recursively on the root's left/right child 

**Code:**

    public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
        if (root == null) return root;
        if(q == p) return q;
        // p and q are on different subtrees of root
        if ((q.val > root.val && p.val < root.val) || (p.val > root.val && q.val < root.val) 
            || q.val == root.val || p.val == root.val){ // or at least one of them is root
            return root;
        }
        else{
            if ((q.val > root.val && p.val > root.val)) {// both on right subtree
                TreeNode node = lowestCommonAncestor(root.right, p, q);
                return node;
            }
            if ((q.val < root.val && p.val < root.val)) {// both on left subtree
                TreeNode node = lowestCommonAncestor(root.left, p, q);
                return node;
            }
        }
        return root;
    }


**236. Lowest Common Ancestor of a Binary Tree**

Given a binary tree, find the lowest common ancestor (LCA) of two given nodes in the tree.

According to the definition of LCA on Wikipedia: “The lowest common ancestor is defined between two nodes p and q as the lowest node in T that has both p and q as descendants (where we allow a node to be a descendant of itself).”

Given the following binary tree:  root = [3,5,1,6,2,0,8,null,null,7,4]

Example 1:

Input: root = [3,5,1,6,2,0,8,null,null,7,4], p = 5, q = 1
Output: 3
Explanation: The LCA of nodes 5 and 1 is 3.

**Approach 1: Recursive Approach**

Intuition

The approach is pretty intuitive. Traverse the tree in a depth first manner. The moment you encounter either of the nodes p or q, return some boolean flag. The flag helps to determine if we found the required nodes in any of the paths. The least common ancestor would then be the node for which both the subtree recursions return a True flag. It can also be the node which itself is one of p or q and for which one of the subtree recursions returns a True flag.

Algorithm

Start traversing the tree from the root node.
If the current node itself is one of p or q, we would mark a variable mid as True and continue the search for the other node in the left and right branches.
If either of the left or the right branch returns True, this means one of the two nodes was found below.
If at any point in the traversal, any two of the three flags left, right or mid become True, this means we have found the lowest common ancestor for the nodes p and q.

**Code:**

class Solution {
    public TreeNode res;
    public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
        
        findNodes(root, p, q);
        return res;
    }
    
    public boolean findNodes(TreeNode root, TreeNode p, TreeNode q){
        if (root == null) return false;
        // base case: find one of them
        int mid = (root == p || root == q) ? 1:0;
        
        int left = findNodes(root.left, p, q) ? 1:0;
        int right = findNodes(root.right, p, q) ? 1:0;
        if (mid + left + right >= 2) {
            res = root;
        }
        return (mid + left + right > 0);
        
    }
}

**Approach 2: Iterative using parent pointers**

Intuition

If we have parent pointers for each node we can traverse back from p and q to get their ancestors. The first common node we get during this traversal would be the LCA node. We can save the parent pointers in a dictionary as we traverse the tree.

Algorithm

Start from the root node and traverse the tree.
Until we find p and q both, keep storing the parent pointers in a dictionary.
Once we have found both p and q, we get all the ancestors for p using the parent dictionary and add to a set called ancestors.
Similarly, we traverse through ancestors for node q. If the ancestor is present in the ancestors set for p, this means this is the first ancestor common between p and q (while traversing upwards) and hence this is the LCA node.

**Code:**

class Solution {

    public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {

        // Stack for tree traversal
        Deque<TreeNode> stack = new ArrayDeque<>();

        // HashMap for parent pointers
        Map<TreeNode, TreeNode> parent = new HashMap<>();

        parent.put(root, null);
        stack.push(root);

        // Iterate until we find both the nodes p and q
        while (!parent.containsKey(p) || !parent.containsKey(q)) {

            TreeNode node = stack.pop();

            // While traversing the tree, keep saving the parent pointers.
            if (node.left != null) {
                parent.put(node.left, node);
                stack.push(node.left);
            }
            if (node.right != null) {
                parent.put(node.right, node);
                stack.push(node.right);
            }
        }

        // Ancestors set() for node p.
        Set<TreeNode> ancestors = new HashSet<>();

        // Process all ancestors for node p using parent pointers.
        while (p != null) {
            ancestors.add(p);
            p = parent.get(p);
        }

        // The first ancestor of q which appears in
        // p's ancestor set() is their lowest common ancestor.
        while (!ancestors.contains(q))
            q = parent.get(q);
        return q;
    }

}

**108. Convert Sorted Array to Binary Search Tree**

Given an array where elements are sorted in ascending order, convert it to a height balanced BST.

For this problem, a height-balanced binary tree is defined as a binary tree in which the depth of the two subtrees of every node never differ by more than 1.

Example:

Given the sorted array: [-10,-3,0,5,9],

One possible answer is: [0,-3,9,-10,null,5], which represents the following height balanced BST:

      0
     / \
   -3   9
   /   /
 -10  5

**Code:**

class Solution {
    public TreeNode sortedArrayToBST(int[] nums) {
        if (nums.length == 0) return null;
        if (nums.length == 1) return new TreeNode(nums[0]);
        return constructTree(nums, 0, nums.length - 1);
    }
    
    public TreeNode constructTree(int[] nums, int start, int end) {
        
        int mid = (start + end)/2;
        TreeNode root = new TreeNode(nums[mid]);
        TreeNode left;
        TreeNode right;
        int len = end - start + 1;
        if (len > 2){
            left = constructTree(nums, start, mid - 1);
        } else {
            left = null;
        }
        if (len >= 2) {
            right = constructTree(nums, mid + 1, end);
        } else {
            right = null;
        }

        root.left = left;
        root.right = right;
        return root;
    }
    
}