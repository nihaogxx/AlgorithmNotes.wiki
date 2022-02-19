**144. Binary Tree Preorder Traversal** root > Left > right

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
            } // now cur has no left child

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

**145. Binary Tree Postorder Traversal** Bottom > Top, Left > Right || Left > right > rootΩ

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
            // since after adding its right part, it will check if it has right child again, we don't want it to add the right part again.
            else {
                TreeNode temp = cur;
                cur = cur.right;
                temp.right = null;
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
            9   20
              /    \
             15     7
return its level order traversal as:
[
  [3],
  [9,20],
  [15,7]
]

**Approach1:**

1- use a queue to store visited nodes

**Code:** O(n) - O(n)

    public List<List<Integer>> levelOrder(TreeNode root) {
        
        List<List<Integer>> res = new LinkedList<>();
        if (root == null) return res;
        
        //q stores the nodes on current level
        Queue<TreeNode> q = new LinkedList<>();
        q.add(root);
        
        while (!q.isEmpty()){
            
            List<Integer> list = new LinkedList<>();
            int size = q.size();
            while (size-- > 0){
                TreeNode n = q.remove();// poll()
                list.add(n.val);
                if (n.left != null) {
                    q.add(n.left);
                }
                if (n.right != null){
                    q.add(n.right);
                }
            }
            res.add(new LinkedList(list));
            
        }
        return res;
    }

**Approach2:** Top-Bottom DFS O(n) - O(n)

1- use a helper to pass current node and its level

2- if levels.size = its level (e.g. size is 3, level is 3, then this is the 4th level), then the current node is the start of a level, so we need to create a list for this level

3- get the list for current level and add the current node

4- recursive call on its children.

**Code2: **

    public List<List<Integer>> levelOrder(TreeNode root) {

        List<List<Integer>> levels = new ArrayList<List<Integer>>();
        if (root == null) return levels;
        helper(root, 1, levels);
        return levels;
    }
    
    public void helper(TreeNode node, int level, List<List<Integer>> levels) {
    // start the current level
    if (level == levels.size() + 1) // the start of a level
        levels.add(new ArrayList<Integer>());

     // fulfill the current level
     levels.get(level-1).add(node.val);

     // process child nodes for the next level
     if (node.left != null)
        helper(node.left, level + 1, levels);
     if (node.right != null) // if node has left child, then the list for node.right is already created
        helper(node.right, level + 1, levels);
    }

**429. N-ary Tree Level Order Traversal** Medium

Given an n-ary tree, return the level order traversal of its nodes' values.

Nary-Tree input serialization is represented in their level order traversal, each group of children is separated by the null value (See examples).

Example 1:

Input: root = [1,null,3,2,4,null,5,6]
Output: [[1],[3,2,4],[5,6]]

**Code:**

/*
// Definition for a Node.
class Node {
    public int val;
    public List<Node> children;

    public Node() {}

    public Node(int _val) {
        val = _val;
    }

    public Node(int _val, List<Node> _children) {
        val = _val;
        children = _children;
    }
};
*/
class Solution {
    public List<List<Integer>> levelOrder(Node root) {
        
        List<List<Integer>> res = new LinkedList<>();
        if (root == null) return res;
        
        Queue<Node> q = new LinkedList<>();
        q.add(root);
        
        while (!q.isEmpty()){
            LinkedList<Integer> list = new LinkedList<>();
            int size = q.size();
            while (size-- > 0){
                Node cur = q.poll();
                list.add(cur.val);
                for (Node child : cur.children){
                    q.add(child);
                }
                
            }
            res.add(list);
        }
        
        return res;
    }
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
        // when at the root, there is no subtree at the same level to compare, so we make it compare to itself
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
        if (root == null) return root;// Or if (root != null) {...} return root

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
        // the base case is not: if (root == null) paths.add(path)
        // because when reaching a null node, its parent may have right child, in which case we do not add the cur path as it's not finished yet

        if (root != null) {
            path += Integer.toString(root.val);// String.valueOf(root.val)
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


**112. Path Sum**

Given a binary tree and a sum, determine if the tree has a root-to-leaf path such that adding up all the values along the path equals the given sum.

Alteration: two subtrees can share one node. same code.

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

**// similar code **

    public boolean hasPathSum(TreeNode root, int sum) {
        
        if (root == null) return false;
        
        sum = sum - root.val;
        
        if (root.left == null && root.right == null) {
            if (sum == 0) return true;
        }
        
        return hasPathSum(root.left, sum) || hasPathSum(root.right, sum);
        
    }

**Code2: ** 

    public boolean hasPathSum(TreeNode root, int sum) {     
        return helper(root, 0, sum);       
    }
    
    public boolean helper(TreeNode root, int curSum, int sum){
        
        if (root != null) {
            curSum += root.val;
            
            if (root.left == null && root.right == null){// reach to a leaf
                if (curSum == sum)  {
                    return true;
                }
            }
            else {
                return helper(root.left, curSum, sum) || helper(root.right, curSum, sum);
            } 
        }
        return false;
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

    public List<List<Integer>> pathSum(TreeNode root, int targetSum) {
        List<List<Integer>> res = new LinkedList<List<Integer>>();
        List<Integer> path = new LinkedList<Integer>();
        helper(root, targetSum, res, path);
        return res;
    }
    
    public void helper(TreeNode root, int sum, List<List<Integer>> res, List<Integer> path){
        
        if (root != null) {
            sum -= root.val;
            path.add(root.val);
            if (root.left == null && root.right == null){// reach a leaf
                if (sum == 0) {
                    res.add(new LinkedList<Integer>(path));
                }
                
            }
            else {
                if (root.left != null) {// if null, then path wont add more node, but still move the last in the path
                    helper(root.left, sum, res, path);
                    path.remove(path.size()-1); // list is passed by reference
                }
                if (root.right != null){
                    helper(root.right, sum, res, path);
                    path.remove(path.size()-1);
                }
            }
        }
    }

**938. Range Sum of BST** Easy

Given the root node of a binary search tree, return the sum of values of all nodes with value between L and R (inclusive).

The binary search tree is guaranteed to have unique values.

Example 1:

Input: root = [10,5,15,3,7,null,18], L = 7, R = 15
Output: 32
Example 2:

Input: root = [10,5,15,3,7,13,18,1,null,6], L = 6, R = 10
Output: 23
 
Note:

The number of nodes in the tree is at most 10000.
The final answer is guaranteed to be less than 2^31.

**Code:**

/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode(int x) { val = x; }
 * }
 */
class Solution {
    public int rangeSumBST(TreeNode root, int L, int R) {
        
        if (root == null) return 0;
        
        if (root.val < L) {
            return rangeSumBST(root.right, L, R);
        }
        if (root.val > R) {
            return rangeSumBST(root.left, L, R);
        }
        return root.val + rangeSumBST(root.right, L, R)
                + rangeSumBST(root.left, L, R);
              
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
            9   20
              /    \
             15     7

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
            return 1 + minDepth(root.right);// cannot compare to minDepth(root.left) which returns 0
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
            9   20
              /    \
             15     7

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
    int max = 0;
    public int maxDepth(TreeNode root) {
        helper(root, 0);
        return max;
        
    }
    
    public void helper(TreeNode p, int len){
        
        if (p != null){
            
            len++;
            max = Math.max(max, len);
            helper(p.left, len);
            helper(p.right, len);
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
            9   20
              /    \
             15     7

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

**250. Count UniValue Subtrees**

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

class Solution {

    public int count = 0;
    public int countUnivalSubtrees(TreeNode root) {
        
        if (root == null) return 0;
        isUni(root);
        
        
        return count;
    }
    
    public boolean isUni(TreeNode p){

        if (p == null) return true;

        boolean uniL = isUni(p.left); // if not get a reference first, this line may not be run cuz of the || operator
        boolean uniR = isUni(p.right);
        
        boolean isUni = (uniL && uniR && (p.left == null || p.val == p.left.val) && (p.right == null || p.right.val == p.val));
        
        if (isUni) {
            count++;
        }
        
        return isUni;
    }
}

**366. Find Leaves of Binary Tree** (compare to 107)

Given a binary tree, collect a tree's nodes as if you were doing this: Collect and remove all leaves, repeat until the tree is empty.

For example:
Given binary tree [3,9,20,null,null,15,7]

              3
             / \
            9   20
              /    \
             15     7


[
  [9,15,7],
  [20],
  [3]
]

**Approach** PostOrder
Need to exhaust each branch to get to the leaves and then add nodes from there

**Code:**  Bottom -> Top, Left -> Right

class Solution {
    
    public List<List<Integer>> findLeaves(TreeNode root) {
        List<List<Integer>> result = new ArrayList<List<Integer>>();
        getHeight(root, result);
        
        return result;
    }
    
    public int getHeight(TreeNode root, List<List<Integer>> result){
        if(root == null){
            return -1;
        }
        
        int lHeight = getHeight(root.left, result); // exhaust left
        int rHeight = getHeight(root.right, result); // exhaust right
        
        int nodeHeight = Math.max(lHeight, rHeight) + 1;
        
        if(nodeHeight >= result.size()){
            result.add(new ArrayList<Integer>());
            
        } 
        result.get(nodeHeight).add(root.val);
        
        return nodeHeight;
    }
}


**107. Binary Tree Level Order Traversal II** (compare to 102)

Given a binary tree, return the bottom-up level order traversal of its nodes' values. (ie, from left to right, level by level from leaf to root).

For example:
Given binary tree [3,9,20,null,null,15,7],
              3
             / \
            9   20
              /    \
             15     7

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

1- build the List<List<Integer>> res by adding a new empty list when the current level >= res.size()

2- traverse the tree and add nodes to their corresponding list by their level

3- difference with 102: in 102 we add nodes to current level lists as we build the list, in this problem we build the whole res list and then add nodes

**Code:**

class Solution {
    
       public List<List<Integer>> levelOrderBottom(TreeNode root) {
        List<List<Integer>> res = new LinkedList<>();
        if (root == null) return res;
        createList(root, 0, res);
        addNodes(root, res, 0);
        return res;
    }
    
    public void createList(TreeNode p, int height, List<List<Integer>> res) { // top -> bottom
        
        if (p != null) {
            
            if (height >= res.size()) {
                res.add(new LinkedList<>());
            
            }
            
            createList(p.left, height + 1, res);
            createList(p.right, height + 1, res);
        }
        
    }
    public void addNodes(TreeNode p, List<List<Integer>> res, int level) {
        
        if (p != null){
            
            List<Integer> list = res.get(res.size()-1 - level);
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
            9   20
              /    \
             15     7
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

**Approach1:** BFS with queue  O(n)-O(n)

**Code:** 

class Solution {

    public List<Integer> rightSideView(TreeNode root) {
        
        List<Integer> res = new LinkedList<>();
        if (root == null) return res;
        Queue<TreeNode> q = new LinkedList<>(); // Queue doesn't support get()
        q.add(root);

        
        while (!q.isEmpty()){
            int size = q.size();
            
            while(size-- > 0){
                TreeNode n = q.remove();
                if (size == 0){ // n is the last element
                    res.add(n.val);
                }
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
}

**Approach2:**  DFS O(n)-O(1)

1. perform a traversal of the tree, visit the right subtree first then the left, passing the level of node as parameter

2. keep track of the max level, once the level of current node > max, add the node to list

**Code:**

class Solution {
    
    int max = -1;
    public List<Integer> rightSideView(TreeNode root) {
        
        List<Integer> res = new LinkedList<>();
        helper(res, root, 0);
        return res;
    }
    
    public void helper(List<Integer> list, TreeNode root, int level){
        
        if (root != null) {
            
            if (level > max){ // start of a new level (right is the front)
                list.add(root.val); 
                max = level;
            }
            
            helper(list, root.right, level+1);
            helper(list, root.left, level+1);
        }
    }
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

class Solution {
    
    public boolean isValidBST(TreeNode root) {

        if (root == null) return true;
        
        TreeNode greatest = getFarRight(root.left);
        TreeNode smallest = getFarLeft(root.right);
        return (isValidBST(root.left) && isValidBST(root.right) && 
                (smallest == null || smallest.val > root.val) && (greatest == null || greatest.val < root.val));
        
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

**Code:** DFS

class Solution {

    public TreeNode res;
    public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
        
        findNodes(root, p, q);
        return res;
    }
    // we get the res when flags from two subtrees both return true at one node, not when we find both nodes
    // so we need a helper function returning a boolean
    public boolean findNodes(TreeNode root, TreeNode p, TreeNode q){ 
        if(res != null) return false; // return right away when res is found. work without this line
        if (root == null) return false;
        // base case: find one of them
        int mid = (root == p || root == q) ? 1:0;
        
        int left = findNodes(root.left, p, q) ? 1:0; // 2
        int right = findNodes(root.right, p, q) ? 1:0; // 0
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

**Code:** BFS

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


**Approach**

1- since the array is sorted, so we get the mid number as the root, so that all the numbers on the left is smaller than it and on the right are bigger than it.

2- then we call recursively on the left part and right part to get the root of the left subtree and of the right subtree.

3- connect the root with its children

**Code:**

class Solution {
    public TreeNode sortedArrayToBST(int[] nums) {
        if (nums == null || nums.length == 0) return null;
        return helper(nums, 0, nums.length-1);
    }
    
    public TreeNode helper(int[] nums, int start, int end){
        
        if (start == end) {
            return new TreeNode(nums[start]);
        }
        
        if (start + 1 == end) {
            TreeNode node = new TreeNode(nums[start]);
            TreeNode right = new TreeNode(nums[end]);
            node.right = right;
            return node;
        }
        int mid = (start + end) / 2;
        TreeNode n = new TreeNode(nums[mid]);
        TreeNode left = helper(nums, start, mid-1);
        TreeNode right = helper(nums, mid +1, end);
        n.left = left;
        n.right = right;
        return n;
    }
}

**109. Convert Sorted List to Binary Search Tree**

Given a singly linked list where elements are sorted in ascending order, convert it to a height balanced BST.

For this problem, a height-balanced binary tree is defined as a binary tree in which the depth of the two subtrees of every node never differ by more than 1.

Example:

Given the sorted linked list: [-10,-3,0,5,9],

One possible answer is: [0,-3,9,-10,null,5], which represents the following height balanced BST:

      0
     / \
   -3   9
   /   /
 -10  5

**Code: **

    public TreeNode sortedListToBST(ListNode head) {

        if (head == null) return null;
        if (head.next == null) {
            return new TreeNode(head.val);
        }
        if (head.next.next == null){ // so that prev and slow.next will never be null 
            TreeNode n = new TreeNode (head.val);
            TreeNode right = new TreeNode(head.next.val);
            n.right = right;
            return n;
        }
        
        ListNode slow = head;
        ListNode fast = head;
        ListNode prev = null;
        
        // prev and slow.next will never be null 
        while (fast != null && fast.next != null){ // when break: prev -> slow -> fast -> null
            prev = slow;
            slow = slow.next;
            fast = fast.next.next;
        }
        // slow is the mid node
        TreeNode n = new TreeNode (slow.val);
        prev.next = null;
        TreeNode right = sortedListToBST(slow.next); // this is why we don't need a helper function as we do with sorted array which needs start and end index to be passed.
        TreeNode left = sortedListToBST(head);
        n.left = left;
        n.right = right;
        return n;
    }

**173. Binary Search Tree Iterator**

Implement an iterator over a binary search tree (BST). Your iterator will be initialized with the root node of a BST.

Calling next() will return the next smallest number in the BST.

BSTIterator iterator = new BSTIterator(root);

iterator.next();    // return 3

iterator.next();    // return 7

iterator.hasNext(); // return true

iterator.next();    // return 9

iterator.hasNext(); // return true

iterator.next();    // return 15

iterator.hasNext(); // return true

iterator.next();    // return 20

iterator.hasNext(); // return false
 

Note:

next() and hasNext() should run in average O(1) time and uses O(h) memory, where h is the height of the tree.
You may assume that next() call will always be valid, that is, there will be at least a next smallest number in the BST when next() is called.

**Approach1:** Time O(n)  Space O(n)

1- it's the same with in-order iteration (using a stack) without recursion

**Code:**

class BSTIterator {

    Stack<TreeNode> s;
    
    public BSTIterator(TreeNode root) {
        this.s = new Stack<>();
        addLeftChildren(root);
        
    }
    public void addLeftChildren(TreeNode root){
        while (root != null) {
            s.push(root);
            root = root.left; 
        }
    } 
    
    /** @return the next smallest number */
    public int next() {
        
        TreeNode n = s.pop();
        if (n.right != null) {
            addLeftChildren(n.right);
        }
        return n.val; 
    }
    
    /** @return whether we have a next smallest number */
    public boolean hasNext() {
        return !s.isEmpty(); // faster than size()
    }
}

  
****Approach2：**** Time O(n)  Space O(n)

1- in-order traverse the tree to add each node in ascending order to a list

2- next() returns the next element in the list.

3- check the current index to see if there is a next number

**Code:**

class BSTIterator {

    ArrayList<Integer> arr;
    int index;
    public BSTIterator(TreeNode root) {
        this.arr = new ArrayList<>();
        index = -1;
        inOrderSort(root);
    }
    
    public void inOrderSort(TreeNode root) {
        if (root != null) {
            inOrderSort(root.left);
            arr.add(root.val);
            inOrderSort(root.right);
        }
        
        
    }
    
    /** @return the next smallest number */
    public int next() {
        
        return arr.get(++index);
    }
    
    /** @return whether we have a next smallest number */
    public boolean hasNext() {
        return (index+1) < arr.size();
    }
}

**230. Kth Smallest Element in a BST**

Given a binary search tree, write a function kthSmallest to find the kth smallest element in it.

Note:
You may assume k is always valid, 1 ≤ k ≤ BST's total elements.

Example 1:

Input: root = [3,1,4,null,2], k = 1
   3
  / \
 1   4
  \
   2
Output: 1
Example 2:

Input: root = [5,3,6,2,4,null,null,1], k = 3
       5
      / \
     3   6
    / \
   2   4
  /
 1
Output: 3

Follow up:
What if the BST is modified (insert/delete operations) often and you need to find the kth smallest frequently? How would you optimize the kthSmallest routine?

**Approach:** O(n) - O(n)

1- same as in-order iteration with a stack, but use an int to count the smallest numbers, and a boolean to track if the kth smallest number is found

**Code:**

class Solution {
    int count = 0;
    int res = 0;
    public int kthSmallest(TreeNode root, int k) {
        
        if (root == null) return -1;
        Stack<TreeNode> s = new Stack<>();
        while ((!s.isEmpty() || root != null) && (count < k)) {
            
            while(root != null){
                s.push(root);
                root = root.left;
            }
            TreeNode n = s.pop();
            count++;
            res = n.val;
            root = n.right;
        }
        return res;
    }

    
}

**Follow-up:**

1- use an arrayList to store numbers in ascending order as a dictionary

2- when insert/delete a node(which takes O(h) time) in the tree, we get the index of its parent in the list, and insert/delete it in the list. total time is O(h + k)

3- without the list, each time we would use O(h) time to insert/delete + O(h + k) time to find the kth smallest number, total is O(2h + k)


**297. Serialize and Deserialize Binary Tree** Hard/Freq

Serialization is the process of converting a data structure or object into a sequence of bits so that it can be stored in a file or memory buffer, or transmitted across a network connection link to be reconstructed later in the same or another computer environment.

Design an algorithm to serialize and deserialize a binary tree. There is no restriction on how your serialization/deserialization algorithm should work. You just need to ensure that a binary tree can be serialized to a string and this string can be deserialized to the original tree structure.

Example: 

You may serialize the following tree:

    1
   / \
  2   3
     / \
    4   5

as "[1,2,3,null,null,4,5]"
Clarification: The above format is the same as how LeetCode serializes a binary tree. You do not necessarily need to follow this format, so please be creative and come up with different approaches yourself.

Note: Do not use class member/global/static variables to store states. Your serialize and deserialize algorithms should be stateless.

**Approach:**

the following code is following the format mentioned above, but a more efficient way is to preorder traverse the tree as in "1,2,null,null,3,4,null,null,5,null,null," (See Code2)

**Code1:**

public class Codec {
    
    // Encodes a tree to a single string.
    public String serialize(TreeNode root) {

        if (root == null) return "[]";
        Queue<TreeNode> q = new LinkedList<>();
        List<String> list = new ArrayList<>();
        q.add(root);
        list.add(root.val + "");
        while(!q.isEmpty()){
            //int size = q.size();
           // while (size-- > 0) {
                TreeNode n = q.remove();
                if (n.left != null) {
                    q.add(n.left);
                    list.add(n.left.val + "");
                } else {
                    list.add("null");
                }
                if (n.right != null) {
                    q.add(n.right);
                    list.add(n.right.val + "");
                }else {
                    list.add("null");
                }
          //  }    
        }
        // remove the "null" children of the leaves at the bottom level
        while (list.get(list.size() - 1).equals("null")){
            list.remove(list.size() - 1);
        }
        String s = "[";
        for (String str : list){
            s += str + ",";
        }
        s = s.substring(0, s.length() - 1); // cut off the last ","
        s += "]";
        return s;
    }

    // Decodes your encoded data to tree.
    public TreeNode deserialize(String data) {
        data = data.substring(1, data.length()-1);// cut off "[]";
        if (data.isEmpty()) return null;
        
        String[] arr = data.split(",");
        
        TreeNode root = new TreeNode(Integer.valueOf(arr[0]));
        Queue<TreeNode> q = new LinkedList<>();
        q.add(root);
        
        for (int i = 1; i < arr.length; i++) {
            if (!q.isEmpty()){
                TreeNode n = q.remove();
                // left child
                if (!arr[i].equals("null")){
                    n.left = new TreeNode(Integer.valueOf(arr[i]));
                    q.add(n.left);
                } else n.left = null;
                
                i++; // right child
                if (i < arr.length && !arr[i].equals("null")) {
                    n.right = new TreeNode(Integer.valueOf(arr[i]));
                    q.add(n.right);
                }
                // tree finishes at its left child (i = arr.length) OR arr[i].equals("null")
                else n.right = null;
                
            }
        }
        // update the children's data of the leaves at the bottom level
        while (!q.isEmpty()) {
            TreeNode n = q.remove();
            n.left = null;
            n.right = null;
        }
        return root;
    }
}

**Code2:**

// Serialization

public class Codec {

  public String rserialize(TreeNode root, String str) {

    // Recursive serialization.
    if (root == null) {
      str += "null,";
    } else {
      str += str.valueOf(root.val) + ",";
      str = rserialize(root.left, str); // must reset str to pass the complete string, or use a list since list is passed by reference.
      str = rserialize(root.right, str);
    }
    return str;
  }

  // Encodes a tree to a single string.

  public String serialize(TreeNode root) {
    // global variable is not allowed so need a helper function to pass str 
    return rserialize(root, "");
  }
}

public class Codec {

  public TreeNode rDeserialize(List<String> l) {

    // Recursive deserialization.
    if (l.get(0).equals("null")) { // return when reaches a "null", which mean this path is done
      l.remove(0);
      return null;
    }

    TreeNode root = new TreeNode(Integer.valueOf(l.get(0)));
    l.remove(0);
    root.left = rdeserialize(l); // first build all left nodes
    root.right = rdeserialize(l); // then build all right nodes

    return root;
  }

  // Decodes your encoded data to tree.
  public TreeNode deserialize(String data) {

    String[] data_array = data.split(",");
    //since cannot use class member/global/static variables to store states, so we cannot use a global int to track index of the array, that's why we copy it to a linked list.
    List<String> data_list = new LinkedList<String>(Arrays.asList(data_array));
    return rdeserialize(data_list);
  }
};

**285. Inorder Successor in BST** Medium

Given a binary search tree and a node in it, find the in-order successor of that node in the BST.

The successor of a node p is the node with the smallest key greater than p.val.

Example 1:

Input: root = [2,1,3], p = 1
Output: 2
Explanation: 1's in-order successor node is 2. Note that both p and the return value is of TreeNode type.

Example 2:


Input: root = [5,3,6,2,4,null,null,1], p = 6
Output: null
Explanation: There is no in-order successor of the current node, so the answer is null.
 

Note:

If the given node has no in-order successor in the tree, return null.
It's guaranteed that the values of the tree are unique.

**Approach:**

1- if node p has a right child, then the successor of node p is the smallest node on its right subtree

2- if it has no right child, then its successor is the parent of (its lowest left-child ancestor || itself if it is a left child). so we need a variable to track that parent.


3- while looking for node p, if p is smaller than current node, then the next node we are visiting should be its left child. so we set the variable parent to the current node, and call recursively on its left child.

4- if p is bigger than current node, then no need to update parent, just call recursively on its right child.

5- once we found node p, return its successor(res) according to above cases. 

6- since we need to pass res all the way back upwards, we need to make it global so each recursive call returns the same value. 

e.g.

                              11 
                              /
                             8
                            / \
                           7  10
target = 10: 10 has no right child, so its successor is 11, which is the parent of 10's lowest left-child ancestor - 8
target = 7: 7 has no right child, and itself is a left child, so its successor is its parent.

**Code:**

class Solution {

    // if not use recursion but while loop then no need for res variable.
    public TreeNode parent = null;
    public TreeNode res = null;
    public TreeNode inorderSuccessor(TreeNode root, TreeNode p) {
        
        if (root == null) return null;
        
        if (p.val == root.val) {
            if (root.right != null) {// if has right child, return the smallest node on the right subtree
                res = getSmallest(root.right);
            }
            else res = parent;
            return res;// if no right child, return the parent of its lowest ancestor who is a left child.
        }
        if (p.val < root.val) {
            parent = root;
            inorderSuccessor(root.left, p);
        }
        else if (p.val > root.val){
            inorderSuccessor(root.right, p);
        }
        
        return res;
    }
    
    public TreeNode getSmallest(TreeNode root) {
        if (root == null) return root;
        
        while(root.left != null) {
            root = root.left;
        }
        
        return root;
    }
    
}

**270. Closest Binary Search Tree Value** Easy

Given a non-empty binary search tree and a target value, find the value in the BST that is closest to the target.

Note:

Given target value is a floating point.
You are guaranteed to have only one unique value in the BST that is closest to the target.

Example:

Input: root = [4,2,5,1,3], target = 3.714286

    4
   / \
  2   5
 / \
1   3

Output: 4

**Approach:**  O(h) O(1)

1- we create three variables: 1. parent to track the parent of the current node, so that when we go beyond the tree, we still have the access to the last visited node; 2. parentL to store the parent of the current node's lowest left-child ancestor(the smallest number greater than parent), we need that if the target is greater than the last visited node; 3. parentR to store the parent of the current node's lowest right-child ancestor (the greatest number smaller than parent), we need that if the target is smaller than the last visited node.

2- if the target is greater than the last visited node(parent), then we get the difference between its value and parent's value, also we get the diff between its value and parentL's value (the smallest number greater than parent), then compare the two diffs. Because parentL is the smallest node greater than parent.

3- if the target is smaller than the last visited node(parent), then we get the difference between its value and parent's value, also we get the diff between its value and parentR's value, then compare the two diffs. Because parentR is the greatest node smaller than parent.

**Code:**

    public int closestValue(TreeNode root, double target) {

        if (root == null) return -1;
        
        TreeNode parentL = null;
        TreeNode parentR = null;
        TreeNode parent = null;
        
        while (root != null) {
            if (target > root.val){ // right child
                parentR = root;
                parent = root;
                root = root.right;
                
            }
            else if (target < root.val) {
                parentL = root;
                parent = root;
                root = root.left;
            }
            else {//  if (target == root.val)
                return root.val;
            }
        }
        if (target < parent.val) {
            
            if (parentR == null) return parent.val; // no number is smaller than it
            
            double diff1 = Math.abs((double)parent.val - target);
            double diff2 = Math.abs((double)parentR.val - target);
            return diff1 < diff2 ? parent.val : parentR.val;
        }
        
        if (target > parent.val) {
            if (parentL == null) return parent.val;
            double diff1 = Math.abs((double)parent.val - target);
            double diff2 = Math.abs((double)parentL.val - target);
            return diff1 < diff2 ? parent.val : parentL.val;
        }
        return -1;
    }

**Approach2:**  Slower  O(n), O(n)

1- Build an inorder traversal array.

2- Find the closest to target element in that array.

**Code:**

class Solution {
    
  public void inorder(TreeNode root, List<Integer> nums) {
      
    if (root == null) return;
      
    inorder(root.left, nums);
    nums.add(root.val);
    inorder(root.right, nums);
  }

  public int closestValue(TreeNode root, double target) {
      
    List<Integer> nums = new ArrayList();
    inorder(root, nums);
    return Collections.min(nums, new Comparator<Integer>() {
        
      @Override
      public int compare(Integer o1, Integer o2) {
        return Math.abs(o1 - target) < Math.abs(o2 - target) ? -1 : 1;
      }
    });
  }
}

**116. Populating Next Right Pointers in Each Node** Medium

You are given a perfect binary tree where all leaves are on the same level, and every parent has two children. The binary tree has the following definition:

struct Node {

  int val;
  Node *left;
  Node *right;
  Node *next;
}

Populate each next pointer to point to its next right node. If there is no next right node, the next pointer should be set to NULL.

Initially, all next pointers are set to NULL.

**Approach1:** DFS Recursive O(n) O(1) 

1- make use of the variable .next to connect two nodes of different parents.

2- if the current root has no next node, then its right child has no next node

3- else, its right child's next node is its next node's left child.

**Code:**

/*
// Definition for a Node.
class Node {

    public int val;
    public Node left;
    public Node right;
    public Node next;

    public Node() {}

    public Node(int _val,Node _left,Node _right,Node _next) {
        val = _val;
        left = _left;
        right = _right;
        next = _next;
    }
};
*/
class Solution {
    
    public Node connect(Node root) {
        
        if (root == null) return null;
        
        if (root.left != null){
            root.left.next = root.right;
            connect(root.left);
        }
        if (root.right != null) {
            if (root.next != null) {
                root.right.next = root.next.left;
            }
            connect(root.right);
        }
        return root;
        
    }
}

**Approach2** BFS

    public Node connect(Node root) {
        
        if (root == null) return null;
        LinkedList<Node> q = new LinkedList<>();
        q.add(root);
        
        while (!q.isEmpty()){
            // no need to track size of the queue cuz we r not doing anything at the end of each level. 
            // if n.next is null then it is the end of cur level and no need to modify its next pointer(remain null)
            // at each level we modify the next pointers of nodes on the next level.
            // so when we visit next level, we know if a given node has a next node
            Node n = q.remove(); // q.poll() 
            if (n.left != null) {
                n.left.next = n.right;
                q.add(n.left);
            }
            if (n.right != null){
                q.add(n.right);
                if (n.next != null) {
                    n.right.next = n.next.left; // since it is a perfect binary tree, if n.next != null, then n.next must have a left child
                }
            }
            
        }
        return root;
        
    }

**117. Populating Next Right Pointers in Each Node II** Medium

Given a binary tree

struct Node {

  int val;
  Node *left;
  Node *right;
  Node *next;
}

Populate each next pointer to point to its next right node. If there is no next right node, the next pointer should be set to NULL.

Initially, all next pointers are set to NULL.

**Approach:** O(n) - O(1)

1- We can make use of the next pointers that we already computed to traverse the tree breadth-first.

2- Since it is not a perfect binary tree, n.right.next doesn't necessarily point to n.next.left 

3 - When going from right to left on a given level (instead of left to right), we can just keep track of the next right neighbor for the nodes to the left while updating the next pointers. 

**Code:**

class Solution {
    public Node connect(Node root) {
        if (root == null) return null;
        
        Queue<Node> q = new LinkedList<>();
        q.add(root);
        Node next = null; // for each level
        while (!q.isEmpty()){
            int size = q.size(); // need variable size since we are resetting next for each level
            while (size-- > 0){
                Node n = q.poll();
                // traverse from right to left because we need to keep track of the next right pointer
                if (n.right != null){// always point to next
                    q.add(n.right);
                    n.right.next = next;
                    next = n.right;
                }
                if (n.left != null){// always point to next
                    q.add(n.left);
                    n.left.next = next;
                    next = n.left;
                }
            }
            //reset for next level
            next = null;
        }
        return root;
    }
}


**314. Binary Tree Vertical Order Traversal** Medium

Given a binary tree, return the vertical order traversal of its nodes' values. (ie, from top to bottom, column by column).

If two nodes are in the same row and column, the order should be from left to right.

Examples 1:

Input: [3,9,20,null,null,15,7]

                  3
                 / \
                /   \
               9    20
                    / \
                   /   \
                  15    7 

Output:

[
  [9],
  [3,15],
  [20],
  [7]
]

**Approach:** BFS O(n) O(n)

1- At first I used DFS, however, since the order should be vertical, which means for the same column nodes at a higher level should be processed first, thus we should go with BFS instead of DFS

2- use two queues, one to store nodes to be visited, one to store their column number. since this is no recursion where we can just pass pos+1/pos-1 to next recursive call, so we need a queue for the column number. 

**Code:**

class Solution {

    int min = 0;
    int max = 0;
    public List<List<Integer>> verticalOrder(TreeNode root) {
        List<List<Integer>> res = new ArrayList<>();
        if (root == null) return res;
        // construct res
        calculateMinMax(root, 0);
        for (int i = min; i <= max; i++) {
            res.add(new ArrayList<>());
        }
        // BFS 
        Queue<TreeNode> queue = new LinkedList<>();
        Queue<Integer> level = new LinkedList<>();
        queue.add(root);
        level.add(-min);
        while (!queue.isEmpty()) {
            TreeNode curr = queue.poll();
            int lv = level.poll();
            res.get(lv).add(curr.val);
            if (curr.left != null) {
                queue.add(curr.left);
                level.add(lv - 1);
            }
            if (curr.right != null) {
                queue.add(curr.right);
                level.add(lv + 1);
            }
        }
        return res;
    }
    
    private void calculateMinMax(TreeNode root, int index) {
        if (root == null) return ;
        min = Math.min(min, index);
        max = Math.max(max, index);
        calculateMinMax(root.left, index - 1);
        calculateMinMax(root.right, index + 1);
    }
}

**96. Unique Binary Search Trees** Medium

Given n, how many structurally unique BST's (binary search trees) that store values 1 ... n?

Example:

Input: 3
Output: 5

Explanation:
Given n = 3, there are a total of 5 unique BST's:

   1         3     3      2      1
    \       /     /      / \      \
     3     2     1      1   3      2
    /     /       \                 \
   2     1         2                 3

**Approach:**

Given a sequence 1 ... n, we pick a number i out of the sequence as the root, then the number of unique BST with the specified root defined as F(i, n)F(i,n), is the cartesian product of the number of BST for its left and right subtrees.

For example, F(3, 7)F(3,7), the number of unique BST tree with the number 3 as its root. To construct an unique BST out of the entire sequence [1, 2, 3, 4, 5, 6, 7] with 3 as the root, which is to say, we need to construct a subtree out of its left subsequence [1, 2] and another subtree out of the right subsequence [4, 5, 6, 7], and then combine them together (i.e. cartesian product). Now the tricky part is that we could consider the number of unique BST out of sequence [1,2] as G(2)G(2), and the number of of unique BST out of sequence [4, 5, 6, 7] as G(4)G(4). For G(n)G(n), it does not matter the content of the sequence, but the length of the sequence. Therefore, F(3,7)=G(2)⋅G(4). 

**Code1:** O(n^n)

    public int numTrees(int n) {
        if (n == 0) return 1;// not 0, otherwise 0 * any number will be 0
        if (n == 1) return 1;
        int res = 0;
        for (int i = 1; i <= n; i++){
            res += numTrees(i-1) * numTrees(n-i); // call itself n times at each loop.
        }
        return res;
    }

**Code2:** O(n^2) to avoid recursive call on same length n, we use dp to store the result of numTrees(int n) when n is 1, 2,...n

    public int numTrees(int n) {
        int[] dp = new int[n+1]; // one more for 0
        dp[0] = 1; 
        dp[1] = 1;
        
        for (int i = 2; i <= n; i++){// when length is 1, 2,..., n
            for (int j = 1; j <= i; j++){ // j is the root
                dp[i] += dp[j-1] * dp[i-j];
            }
        }
        return dp[n];
    }

**Implement Binary search tree (using sorted or unsorted list)**

   public static void main(String[] args) {

        ListNode n0 = new ListNode(8);
        ListNode n1 = new ListNode(2);
        ListNode n2 = new ListNode(3);
        ListNode n3 = new ListNode(4);
        ListNode n4 = new ListNode(5);
        ListNode n5 = new ListNode(6);

        n0.next = n2;
        n2.next = n4;
        n4.next = n1;
        n1.next = n3;
        n3.next = n5;

        BST bst = new BST(n0);
        System.out.println("root value: " + bst.getRoot().val);
   }

   public static class TreeNode {
        int val;
        TreeNode left;
        TreeNode right;

        TreeNode(int x) {
            val = x;
        }
    }

    public static class ListNode {
        int val;
        ListNode next;

        ListNode(int x) {
            this.val = x;
            this.next = null;
        }
    }


    public static class BST {
        private ListNode head;
        private TreeNode root;

        BST(ListNode head) {
            this.head = sortList(head);
            root = listToBST(head);
        }

        public TreeNode getRoot() {

            return root;
        }

        private ListNode sortList(ListNode head){
            if (head == null || head.next == null) return head;

            ListNode middle = getMiddle(head);
            ListNode next = middle.next;
            middle.next = null;

            ListNode l1 = sortList(head);
            ListNode l2 = sortList(next);
            head = merge(l1, l2);

            return head;

        }

        private ListNode merge(ListNode l1, ListNode l2) {

            ListNode dummy = new ListNode(0);
            ListNode prev = dummy;
            while (l1 != null && l2 != null){

                if (l1.val < l2.val){
                    prev.next = l1;
                    l1 = l1.next;
                }
                else {
                    prev.next = l2;
                    l2 = l2.next;
                }
                prev = prev.next;
            }
            prev.next = (l1 != null) ? l1 : l2;

            return dummy.next;
        }

        public ListNode getMiddle(ListNode head){
            if (head == null)
                return head;

            ListNode slow = head, fast = head;

            while (fast.next != null && fast.next.next != null) {
                slow = slow.next;
                fast = fast.next.next;
            }
            return slow;
        }

        private TreeNode listToBST(ListNode head) {
            if (head == null) return null;
            if (head.next == null) {
                return new TreeNode(head.val);
            }
            else if (head.next.next == null) {
                TreeNode n = new TreeNode(head.val);
                n.right = new TreeNode(head.next.val);
                return n;
            }

            ListNode slow = head;
            ListNode fast = head;
            ListNode prev = null;

            // prev and slow.next will never be null
            while (fast != null && fast.next != null){ // when size = 3 and break: prev -> slow -> fast -> null
                prev = slow;
                slow = slow.next;
                fast = fast.next.next;
            }
            // slow is the mid node
            TreeNode n  = new TreeNode (slow.val);
            prev.next = null;
            n.right = listToBST(slow.next);
            n.left = listToBST(head);
            System.out.println("n value: " + n.val);
            return n;
        }
    }


**543. Diameter of Binary Tree**
Easy

Given a binary tree, you need to compute the length of the diameter of the tree. The diameter of a binary tree is the length of the longest path between any two nodes in a tree. This path may or may not pass through the root.

Example:

Given a binary tree

          1
         / \
        2   3
       / \     
      4   5    
Return 3, which is the length of the path [4,2,1,3] or [5,2,1,3].

Note: The length of path between two nodes is represented by the number of edges between them.

**Algorithm**

- the longest path can cross any node as the turning node (there is only one turning node in each longest path)
- traverse the tree with DFS. From bottom to top, at each node return the longest path it can contribute.
- at each node, after its right and left child return, the longest path crossing this node = left longest path + right longest path. then update the max 

**Method:** DFS  Time O(n) - Space O(h)  https://www.youtube.com/watch?v=3vZV-6qPDmE

count edges, the leaf returns 1 since there is one edge between it and its parent

class Solution {

    int max = 0;

    public int diameterOfBinaryTree(TreeNode root) {
        helper(root);
        return max;
    }
    
    public int helper(TreeNode root){
        //base case 
        if (root == null) return 0; // there is no edge between this (null) node and its parent
        int l = helper(root.left);
        int r = helper(root.right);
        
        // when right child returns, we check the current node as a turning node 
        //there is only one turning node in each longest path
        max = Math.max(max, l+r);
        
        // current node returns to its parent the most edges it can contribute
        return Math.max(l, r) + 1; 
    }
}

**889. Construct Binary Tree from Preorder and Postorder Traversal** Medium

Return any binary tree that matches the given preorder and postorder traversals.

Values in the traversals pre and post are distinct positive integers.

Example 1:

Input: pre = [1,2,4,5,3,6,7], post = [4,5,2,6,7,3,1]
Output: [1,2,3,4,5,6,7]
 
Note:

1 <= pre.length == post.length <= 30
pre[] and post[] are both permutations of 1, 2, ..., pre.length.
It is guaranteed an answer exists. If there exists multiple answers, you can return any of them.

**Code:** Recursion

/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode(int x) { val = x; }
 * }
 */
class Solution {
    public TreeNode constructFromPrePost(int[] pre, int[] post) {
        
        if (pre == null || pre.length == 0) return null;
        
        TreeNode root = new TreeNode(pre[0]);
        int n = pre.length;
        if (n == 1) return root;
        
        // pre: root - left subtree(starting with left child) - right subtree
        // post: left subtree(ending with left child) - right subtree - root
        // use recursion to find the left child and right child by finding the range 
        // of left subtree and right subtree in the two arrays
        
        int l = 0;
        for (int i = 0; i < n ; i++){
            // since the val is unique to each node
            // left child in pre is at position 1
            if (post[i] == pre[1]){ // found the left child in post
                l = i + 1; // the index of the last node in left subtree in pre
            }
        }
        
        root.left = constructFromPrePost(Arrays.copyOfRange(pre, 1, l+1),
                                        Arrays.copyOfRange(post, 0, l));// exclusive
        root.right = constructFromPrePost(Arrays.copyOfRange(pre, l+1, n),
                                         Arrays.copyOfRange(post, l, n-1)); // root is at n-1 in post
        
        return root;
        
    }
}

**Assign Tree**

Given a list/array of "Assign" trees with integers, operators and variables, return the result of the requested "Result" tree expression.

Example:


"Assign"
  /  \
"x"  "+"
    /   \ 
   2     3

"Assign"
  /  \
"y"  "-"
    /   \ 
  5000  30

"Assign"
  /  \
"z"  "*"
    /   \ 
  50     x

"Return"
  \
  "-"
  /  \    
 z   "*"
     / \
    1   y


class node {

    public String value;
    public node L, R;
    public node(String value) {
        this.value = value;
    }
    public int getInt() {
        return Integer.valueOf(value);
    }
}

**Approach:**  time O(numberOfNodes) - Space on stack O(height of the highest tree) 

1- node = "Assign": update map with new key-value pair and then return 0

2- node = variable (a leaf): return its value in map

3- node = integer (a leaf): return its integer value

4- node = operator: calculate with its left and right children and return the result

5- node = "Result": return value of its right child 

**Code:**

// "x" -> 5; "y" -> 4970; "z" -> 250

HashMap<String, Integer> lookup = new HashMap<String, Integer>();

public int eval(node n) {

        if (n == null) return 0;
        // base case: a leaf
        if (n.L == null && n.R == null) { // a string or an int
            try {
                return n.getInt(); // "1" -> 1
            } catch (NumberFormatException e) { "y" cannot -> int
                //lookup symbol table
                return lookup.get(n.value);
            }
        }

        if (isOperator(n)) {
            int l = eval(n.L);
            int r = eval(n.R);
            switch (n.value.charAt(0)) { // n.val is a string
                case '+': return l + r;
                case '-': return l - r;
                case '*': return l * r;
                case '/': return l / r;
            }
        } else if (n.value.equals("Assign")) {
            lookup.put(n.L.value, eval(n.R));
            return 0;
        } else if (n.value.equals("Return")) {
            int result = eval(n.R);
            return result;
        }

        throw new IllegalArgumentException("unknown node value " + n.value);// return 0
    }

    public boolean isOperator(node n) {

        return n.value.equals("+") || n.value.equals("-") || n.value.equals("*") || n.value.equals("/");
    }


**Distance Between 2 Nodes in BST**

Write a function that given a BST, it will return the distance (number of edges) between 2 nodes.

For example, given this tree

         5
        / \
       3   6
      / \   \
     2   4   7
    /         \
   1           8
The distance between 1 and 4 is 3: [1 -> 2 -> 3 -> 4]

The distance between 1 and 8 is 6: [1 -> 2 -> 3 -> 5 -> 6 -> 7 -> 8]

**Code:**

Time complexity: O(h), where h is the height of the tree.
Space complexity: O(h).

public int bstDistance(TreeNode root, int node1, int node2) {

    if (root == null) return -1;
    TreeNode lca = lca(root, node1, node2); // lowest common ancestor
    return getDistance(lca, node1) + getDistance(lca, node2);
}

private int getDistance(TreeNode src, int dest) {
    // if (src == null) return Integer.MIN_VALUE  not found dest
    if (src.val == dest) return 0;
    TreeNode node = src.left;
    if (src.val < dest) {
        node = src.right;
    }
    return 1 + getDistance(node, dest);
}

private TreeNode lca(TreeNode root, int node1, int node2) {

    while (true) {
        if (root.val > node1 && root.val > node2) {
            root = root.left;
        } else if (root.val < node1 && root.val < node2) {
            root = root.right;
        } else {
            return root;
        }
    }
}

**Distance Between 2 Nodes in Binary Tree**

**Approach:**   O(n) - O(h)

1- use a helper function which returns a boolean indicating if any target node is found

2- use mid, left, right = 0 as flags

3- preOrder traverse the tree, at each node, if cur node is one of the two target nodes, then mid = 1.
then call recursively on its right and left child, if node is found in left subtree, then left = 1, 
if node is found in right subtree, then right = 1. 

4- if mid = 1 and left+right = 1, it means the cur node is one of the two targets, and the other target
is in cur node's subtree. so the distance should be [(the distance between root and the lower node)- (the distance between root and the higher node)]

5- if mid = 0 and left + right = 2, it means the cur node is the lowest common ancestor of the two targets, so the distance should be (the distance between cur node and one node) + (the distance between cur node and the other node)

**Code:** 

    static int res = -1;
    static int lenP = -1;
    static int lenQ = -1;
    public static int distanceBinaryTree(TreeNode root, TreeNode p, TreeNode q){
        if (p == q) return 0;
        foundNode(root, p, q, 0);

        return res;
    }

    public static boolean foundNode(TreeNode root, TreeNode p, TreeNode q, int len){
        if (root == null) return false;
        int mid = 0;
        if (root == p)  {
            lenP = len;
            mid = 1;
        }
        else if (root == q) {
            lenQ = len;
            mid = 1;
        }

        int left = foundNode(root.left, p, q, len + 1) ? 1 : 0;
        int right = foundNode(root.right, p, q, len + 1) ? 1 : 0;

        // one node is the other node's ancestor
        if (mid == 1 && (left + right) == 1) {
            res = Math.abs(lenP - lenQ);
        }
        // cur node is the lowest common ancestor of p and q
        else if (left + right == 2) {
            res = lenP + lenQ - (len * 2);
        }

        return (mid + left + right > 0) 
    }

**Construct Tree from ancestor matrix**

Given an ancestor matrix mat[n][n] where Ancestor matrix is defined as below.

   mat[i][j] = 1 if i is ancestor of j
   mat[i][j] = 0, otherwise 

It may be assumed that the input provided the program is valid and tree can be constructed out of it.

Many Binary trees can be constructed from one input. The program will construct any one of them.

Input: 0 1 1
       0 0 0 
       0 0 0 
Output: Root of one of the below trees.
    0                0
  /   \     OR     /   \
 1     2          2     1

Input: 
0 0 0 0 0 0 
       
1 0 0 0 1 0 
       
0 0 0 1 0 0 
       
0 0 0 0 0 0 
       
0 0 0 0 0 0 
       
1 1 1 1 1 0

Output: Root of one of the below trees.

      5              5               5
   /    \           / \            /   \
  1      2   OR    2   1    OR    1     2  OR ....
 /  \   /        /    /  \       / \    /
0   4  3        3    0    4     4   0  3

There are different possible outputs because ancestor
matrix doesn't store that which child is left and which
is right.

**Approach:**

The rows that correspond to leaves have all 0’s

The row that corresponds to root has maximum number of 1’s.

Count of 1’s in i’th row indicates number of descendants of node i.

The idea is to construct the tree in bottom up manner.

1) Create an array of node pointers node[].

2) Store row numbers that correspond to a given count. We have used treeMap(ascendingly sorted) for this purpose.

3) Process all entries of treeMap from smallest count to largest (Note that entries in map and multimap can be traversed in sorted order). Do following for every entry.

…….a) Create a new node for current row number.

…….b) If this node is not a leaf node, consider all those descendants of it whose parent is not set, make current node as its parent.

4) The last processed node (node with maximum sum) is root of tree.

**Code:**

class Main {

	public static void insertIntoMultiMap(Map<Integer,List<Integer>> map,
              Integer key, Integer value) {
		if (!map.containsKey(key)) {
			map.put(key, new ArrayList<>());
		}
		map.get(key).add(value);
	}

	public static Node constructBT(int[][] mat)
	{
		// get number of rows in the matrix
		int N = mat.length;

		// create an empty multi-map
		Map<Integer, List<Integer>> multimap = new TreeMap<>();

		// Use sum as key and row numbers as values in the multi-map
		for (int i = 0; i < N; i++)
		{
			// find the sum of the current row
			int sum = **Arrays.stream(mat[i]).sum();**

			// insert the sum and row number into the multimap
			insertIntoMultiMap(multimap, sum, i);
		}

		// node[i] will store node for i in constructed tree
		Node[] node = new Node[N];
		int last = 0; // the number of the node that is processed last

		// the value of parent[i] is true if parent is set for i'th node
		boolean[] parent = new boolean[N];

		// Traverse the TreeMap in sorted order (default behavior)
		for (Map.Entry<Integer, List<Integer>> entry: multimap.entrySet())// key : keyset -> row : map.get(key)
		{
			for (int row: entry.getValue())
			{
				last = row; 
				// create a new node
				node[row] = new Node(row);

				// if leaf node, do nothing
				if (entry.getKey() == 0) {
					continue;
				}

				// traverse row
				for (int i = 0; i < N; i++)
				{
					// do if parent is not set and ancestor exits
					if (parent[i] == false && mat[row][i] == 1)
					{
						// check for the unoccupied node
						if (node[row].left == null) {
							node[row].left = node[i];
						} else {
							node[row].right = node[i];
						}

						// set parent for i'th node
						parent[i] = true;
					}
				}
			}
		}

		// last processed node is the root
		return node[last];
	}

	// Construct a Binary Tree from Ancestor Matrix
	public static void main(String[] args)
	{
		int[][] mat =
		{
			{ 0, 0, 0, 0, 0 },
			{ 1, 0, 0, 0, 0 },
			{ 0, 0, 0, 1, 0 },
			{ 0, 0, 0, 0, 0 },
			{ 1, 1, 1, 1, 0 }
		};

		Node root = constructBT(mat);
	}
}


**Post-order Traversal Sequences of Binary Search Trees**

**Approach:**

1- the last element should be the root cuz it's post order

2- find the first element that is > than root, and check if all the elements after it are greater than root, if so then the part before root can be partitioned as all those on the left are smaller than root and all those on the right r greater than root.

3- if can be partitioned, check if the left and right parts are both post oder

4- use if (l>r) to deal with cases when there is no left or right child.

**Code:**

    public boolean isPostOrder(int[] arr){

        return helper(arr, 0, arr.length-1);
    }

    private boolean helper(int[] arr, int l, int r) {
        // when there is no numbers/subtree for this part
        if (l > r) return true;

        int root = arr[r];
        int i = l;
        // find the first value > root
        while (i < r && arr[i] < root){
            i++;
        }

        // found the first number that is greater than root
        // check if all the numbers after it are greater than root
        if (!allGreater(arr, i, r-1, root)) return false;

        // check if left part and right part are both postOrder
        // l could > i-1 when i = l, there is no left child; i could > r-1 when i = r, there is no right child
        return helper(arr, l, i-1) && helper(arr, i, r-1);
    }

    private boolean allGreater(int[] arr, int s, int e, int target) {
        for (int i = s; i <= e; i++){
            if (arr[i] < target) return false;
        }
        return true;
    }


**Construct Binary Tree from given Parent Array representation**

Given an array that represents a tree in such a way that array indexes are values in tree nodes and array values give the parent node of that particular index (or node). The value of the root node index would always be -1 as there is no parent for root. Construct the standard linked representation of given Binary Tree from this given representation.

Examples:

Input: parent[] = {1, 5, 5, 2, 2, -1, 3}
Output: root of below tree
          5
        /  \
       1    2
      /    / \
     0    3   4
         /
        6 
Explanation: 
Index of -1 is 5.  So 5 is root.  
5 is present at indexes 1 and 2.  So 1 and 2 are
children of 5.  
1 is present at index 0, so 0 is child of 1.
2 is present at indexes 3 and 4.  So 3 and 4 are
children of 2.  
3 is present at index 6, so 6 is child of 3.


**Code:**   DFS

    public TreeNode getBinaryTreeFromParents(int[] parents){
        Map<Integer, List<Integer>> map = new HashMap<>(); // parent -> children
        for (int i =0; i < parents.length; i++){
            if (!map.containsKey(parents[i])){
                map.put(parents[i], new LinkedList<>());
            }
            map.get(parents[i]).add(i);
        }
        List<Integer> list = map.get(-1);
        // has no root or more than one root
        if (list == null || list.size() != 1) return null;
        
        TreeNode root = new TreeNode(list.get(0));
        return helper(map, root);
    }

    private TreeNode helper(Map<Integer, List<Integer>> map, TreeNode root) {
        
        if (root != null){
            int val = root.val;
            List<Integer> children = map.get(val);
            
            if (children.size() > 0) { // if not a leaf
                root.left = new TreeNode(children.get(0));
                
                if (children.size() > 1) {
                    root.right = new TreeNode(children.get(1));
                }
                helper(map, root.left);
                helper(map, root.right);
            }
        }
        
        
        return root;
    }


**1008. Construct Binary Search Tree from Preorder Traversal** Medium

Return the root node of a binary search tree that matches the given preorder traversal.

(Recall that a binary search tree is a binary tree where for every node, any descendant of node.left has a value < node.val, and any descendant of node.right has a value > node.val.  Also recall that a preorder traversal displays the value of the node first, then traverses node.left, then traverses node.right.)


Example 1:

Input: [8,5,1,7,10,12]
Output: [8,5,10,1,7,null,12]


Note: 

1 <= preorder.length <= 100
The values of preorder are distinct.

**Code:**   worst case Time  O(n^2) - Space worst case O(n) best case O（lgn)

/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode(int x) { val = x; }
 * }
 */
class Solution {

    public TreeNode bstFromPreorder(int[] preorder) {
        
        return helper(preorder, 0, preorder.length -1);
        
    }
    
    public TreeNode helper(int[] arr, int from, int to){
        
        if (arr == null || from > to) return null;
        
        TreeNode root = new TreeNode(arr[from]);
        int i = from + 1;
        while (i <= to && arr[i] < root.val){
            i++;
        }
        // found the first element greater than root
        // split the array into two halfs from there
        
        root.left = helper(arr, from+1, i-1);
        root.right = helper(arr, i, to);
        return root;
        
    }
}

**Convert a given Binary Tree to Doubly Linked List | Set 1**

Given a Binary Tree (Bt), convert it to a Doubly Linked List(DLL). The left and right pointers in nodes are to be used as previous and next pointers respectively in converted DLL. The order of nodes in DLL must be same as Inorder of the given Binary Tree. The first node of Inorder traversal (left most node in BT) must be head node of the DLL.

**Approach:**

do inorder traversal of the binary tree. While doing inorder traversal, keep track of the previously visited node in a variable say prev. For every visited node, make it next of prev and previous of this node as prev.

**Code:**

class BinaryTree  
{ 
    Node root; 
       
    // head --> Pointer to head node of created doubly linked list 
    Node head; 
       
    // Initialize previously visited node as NULL. This is 
    // static so that the same value is accessible in all recursive 
    // calls 
    static Node prev = null; 
   
    // A simple recursive function to convert a given Binary tree  
    // to Doubly Linked List 
    // root --> Root of Binary Tree 
    void BinaryTree2DoubleLinkedList(Node root)  
    { 
        // Base case 
        if (root == null) 
            return; 
   
        // Recursively convert left subtree 
        BinaryTree2DoubleLinkedList(root.left); 
   
        // Now convert this node 
        if (prev == null)  
            head = root; 
        else
        { 
            root.prev = prev; 
            prev.next = root; 
        } 
        prev = root; 
   
        // Finally convert right subtree 
        BinaryTree2DoubleLinkedList(root.right); 
    } 

**1120. Maximum Average Subtree** Medium

Given the root of a binary tree, find the maximum average value of any subtree of that tree.

(A subtree of a tree is any node of that tree plus all its descendants. The average value of a tree is the sum of its values, divided by the number of nodes.)


Example 1:

              5
             / \
            6   1

Input: [5,6,1]
Output: 6.00000
Explanation: 
For the node with value = 5 we have an average of (5 + 6 + 1) / 3 = 4.
For the node with value = 6 we have an average of 6 / 1 = 6.
For the node with value = 1 we have an average of 1 / 1 = 1.
So the answer is 6 which is the maximum.
 

Note:

The number of nodes in the tree is between 1 and 5000.
Each node will have a value between 0 and 100000.
Answers will be accepted as correct if they are within 10^-5 of the correct answer.

**Code:**

/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode(int x) { val = x; }
 * }
 */
class Solution {
    
    double max = 0;
    public double maximumAverageSubtree(TreeNode root) {
        helper(root);
        return max;
        
    }
    public class Item{
        int count;
        double sum;
        
        public Item(int count, double sum){
            this.count = count;
            this.sum = sum;
        }
    }
    
    public Item helper(TreeNode root){
        
        if (root == null){
            return new Item(0, 0.0);
        }

        Item left = helper(root.left);
        Item right = helper(root.right);
        int totalCount = 1 + left.count + right.count;
        double totalSum = root.val + left.sum + right.sum;
        double ave = totalSum/totalCount;
        max = Math.max(ave, max);
            
        return new Item(totalCount, totalSum);
    }
}

**124. Binary Tree Maximum Path Sum** Hard

Given a non-empty binary tree, find the maximum path sum.

For this problem, a path is defined as any sequence of nodes from some starting node to any node in the tree along the parent-child connections. The path must contain at least one node and does not need to go through the root.

Example 1:

Input: [1,2,3]

       1
      / \
     2   3

Output: 6
Example 2:

Input: [-10,9,20,null,null,15,7]

   -10
   / \
  9  20
    /  \
   15   7

Output: 42

**Code:** O(n) -O(n)

/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode(int x) { val = x; }
 * }
 */
class Solution {

    int max = Integer.MIN_VALUE;
    public int maxPathSum(TreeNode root) {
        
        helper(root);
        return max;
    }
    
    public int helper(TreeNode root){
        
        if (root == null) return 0;
        
        int left = helper(root.left);
        int right = helper(root.right);
        // the max path sum that passes the cur node
        max = Math.max(max, root.val + left + right, 0);
        
        return root.val + Math.max(left, right);// max path sum ending at the cur node, at most one child can be used
    }
}

**863. All Nodes Distance K in Binary Tree** Medium

We are given a binary tree (with root node root), a target node, and an integer value K.

Return a list of the values of all nodes that have a distance K from the target node.  The answer can be returned in any order.

Example 1:

Input: root = [3,5,1,6,2,0,8,null,null,7,4], target = 5, K = 2

Output: [7,4,1]

Explanation: 
The nodes that are a distance 2 from the target node (with value 5)
have values 7, 4, and 1.

Note that the inputs "root" and "target" are actually TreeNodes.
The descriptions of the inputs above are just serializations of these objects.
 
Note:

The given tree is non-empty.
Each node in the tree has unique values 0 <= node.val <= 500.
The target node is a node in the tree.
0 <= K <= 1000.

**Code:**

class Solution {

    public List<Integer> distanceK(TreeNode root, TreeNode target, int K) {
        List<Integer> res = new LinkedList<>();
        if (K < 0) return res;
        // build connections between each node and its neighbors
        Map<TreeNode, List<TreeNode>> map = new HashMap<>();// node -> neighbours
        buildGraph(map, root, null);
        
        // perform BFS on the graph
        Queue<TreeNode> q = new LinkedList<>();
        Set<TreeNode> visited = new HashSet<>();
        // starting from the target node
        q.add(target);
        
        while(!q.isEmpty()){
            
            int size = q.size();
            // distance = K
            if (K == 0) {
                //add each node on this level to res
                while (size-- > 0){ 
                    TreeNode n = q.poll();
                    res.add(n.val);
                }
                return res;
            }
            // on the way
            while (size-- > 0){ 
                TreeNode n = q.poll();
                visited.add(n);
                for (TreeNode node : map.get(n)){
                    if (!visited.contains(node)){
                        q.add(node);
                    }
                }
            }

            K--;
        }
        return res;
    }
    
    private void buildGraph(Map<TreeNode, List<TreeNode>> map, TreeNode root, TreeNode parent){
        if (root != null){
            if (!map.containsKey(root)){
                map.put(root, new LinkedList<>());
            }
            // building two-way connection between current node and parent
            if (parent != null){
                map.get(root).add(parent);
                // its parent must exist in map as a key already
                map.get(parent).add(root);
            }
            
            buildGraph(map, root.left, root);
            buildGraph(map, root.right, root);
        }
        
    }
}

