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
    return rserialize(root, "");
  }
}

public class Codec {

  public TreeNode rDeserialize(List<String> l) {

    // Recursive deserialization.
    if (l.get(0).equals("null")) {
      l.remove(0);
      return null;
    }

    TreeNode root = new TreeNode(Integer.valueOf(l.get(0)));
    l.remove(0);
    root.left = rdeserialize(l);
    root.right = rdeserialize(l);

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

**1. Two Sum**
Easy

Given an array of integers, return indices of the two numbers such that they add up to a specific target.

You may assume that each input would have exactly one solution, and you may not use the same element twice.

Example:

Given nums = [2, 7, 11, 15], target = 9,

Because nums[0] + nums[1] = 2 + 7 = 9,
return [0, 1].

**Approach1:** Tow-Pass Hash  O(2n) - O(n)

1- use a hashmap to record each number's index, if duplicates, always update with the latest occurrence

2- Iterate the array, if found the complement number we need in the map, check up its index, if not the same as the current position in the iteration (in case it's the same number, check if there is one more of it), then we found it.

3- no need for another hash map to store each number's counts for duplicates.

**Code:**

public int[] twoSum(int[] nums, int target) {
        
        int[] res = new int[2];
      
        HashMap<Integer, Integer> mapIndex = new HashMap<>();
        
        for (int i = 0; i< nums.length; i++) {
        
            mapIndex.put(nums[i], i);// for duplicates, always store the latest occurrence
        }
        
        for (int i = 0; i< nums.length; i++){
            
            int num = target - nums[i];
            // since there is a unique solution, so if target is 4, and the solution is 2 + 2, then there can be only two 2s, otherwise there exists more than one solution
            if (mapIndex.containsKey(num) && mapIndex.get(num) != i) { 
                
                res[0] = i;
                res[1] = mapIndex.get(num);
                return res;
            }
       
        }
        
        return res;
    }

**Approach2:** One-Pass Hash  O(n) - O(n)

It turns out we can do it in one-pass. While we iterate and inserting elements into the table, we also look back to check if current element's complement already exists in the table. If it exists, we have found a solution and return immediately.

**Code:**

public int[] twoSum(int[] nums, int target) {

    Map<Integer, Integer> map = new HashMap<>();
    for (int i = 0; i < nums.length; i++) {
        int complement = target - nums[i];
        if (map.containsKey(complement)) {
            return new int[] { map.get(complement), i }; 
        }
        map.put(nums[i], i);
    }
    return null;
}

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

**125. Valid Palindrome **Easy

Given a string, determine if it is a palindrome, considering only alphanumeric characters and ignoring cases.

Note: For the purpose of this problem, we define empty string as valid palindrome.

Example 1:

Input: "A man, a plan, a canal: Panama"
Output: true

    public boolean isPalindrome(String s) {
        
        s = s.toLowerCase();
        
        int i = 0;
        int j = s.length() - 1;
        
        while (i < j && i < s.length() && j >= 0) {
            
            if (!(Character.isDigit(s.charAt(i)) || Character.isLetter(s.charAt(i)))) {
                
                i++;
            } 
            else if (!(Character.isDigit(s.charAt(j)) || Character.isLetter(s.charAt(j)))){
                
                j--;
            }    
            else if (s.charAt(i) == s.charAt(j)){
                i++;
                j--;
            }
            else return false;
        }
        
        return true;
    }

**344. Reverse String**

Write a function that reverses a string. The input string is given as an array of characters char[].

Do not allocate extra space for another array, you must do this by modifying the input array in-place with O(1) extra memory.

You may assume all the characters consist of printable ascii characters.

**Code:**

public void reverseString(char[] s) {
        
        if (s.length == 0) return;
        
        int l = 0;
        int r = s.length - 1;
        
        while (l < r) {
            
            char temp = s[l];
            s[l] = s[r];
            s[r] = temp;
            
            l++;
            r--;
        }
    }

**232. Implement Queue using Stacks** Easy

Implement the following operations of a queue using stacks.

push(x) -- Push element x to the back of queue.
pop() -- Removes the element from in front of queue.
peek() -- Get the front element.
empty() -- Return whether the queue is empty.

**Code:** Push O(n) Pop/Peek O(n) - Space O(n)

class MyQueue {

    /** Initialize your data structure here. */
    Stack<Integer> s; // true
    Stack<Integer> revS;
    boolean flag = true;
    public MyQueue() {
        this.s = new Stack<>();
        this.revS = new Stack<>();
    }
    
    /** Push element x to the back of queue. */
    public void push(int x) {
        if (!flag) {
            while(!revS.isEmpty()){
                s.push(revS.pop());
            }
            flag = true;
        }
        s.push(x);
    }
    
    /** Removes the element from in front of queue and returns that element. */
    public int pop() {
        if (flag){
            while(!s.isEmpty()){
                revS.push(s.pop());
            }
            flag = false;
        }
        return revS.pop();
    }
    
    /** Get the front element. */
    public int peek() {
       if (flag){
            while(!s.isEmpty()){
                revS.push(s.pop());
            }
            flag = false;
        }
        return revS.peek();    
    }
    
    /** Returns whether the queue is empty. */
    public boolean empty() {
        if(flag) return s.isEmpty();
        return revS.isEmpty();
    }
}

**225. Implement Stack using Queues** Easy

Implement the following operations of a stack using queues.

push(x) -- Push element x onto stack.
pop() -- Removes the element on top of the stack.
top() -- Get the top element.
empty() -- Return whether the stack is empty.

Example:

MyStack stack = new MyStack();

stack.push(1);
stack.push(2);  
stack.top();   // returns 2
stack.pop();   // returns 2
stack.empty(); // returns false

Notes:

You must use only standard operations of a queue -- which means only push to back, peek/pop from front, size, and is empty operations are valid.
Depending on your language, queue may not be supported natively. You may simulate a queue by using a list or deque (double-ended queue), as long as you use only standard operations of a queue.
You may assume that all operations are valid (for example, no pop or top operations will be called on an empty stack).


**Code:** Push O(1) Pop/Peek O(n) - Space O(n)

class MyStack {// Queue is an interface

    /** Initialize your data structure here. */
    Queue<Integer> q; // true
    Queue<Integer> revQ;
    boolean flag = true;
    public MyStack() {
        this.q = new LinkedList<>();
        this.revQ = new LinkedList<>();
    }
    
    /** Push element x onto stack. */
    public void push(int x) {
        if (flag) {
            q.add(x);
        }
        else revQ.add(x);
    }
    
    /** Removes the element on top of the stack and returns that element. */
    public int pop() {
        if (flag) {
            flag = false;// reset flag first, otherwise if return, flag wont be reset
            while(!q.isEmpty()){
                int i = q.poll();
                if (q.isEmpty()){// last element
                    return i;
                }
                revQ.add(i); 
            }
            
        } else {
            flag = true;
            while(!revQ.isEmpty()){
                int i = revQ.poll();
                if (revQ.isEmpty()){// last element
                    return i;
                }
                q.add(i); 
            }
            
        }
        return -1;
    }
    
    /** Get the top element. */
    public int top() {
        if (flag) {
            flag = false;
            while(!q.isEmpty()){
                int i = q.poll();
                revQ.add(i); 
                if (q.isEmpty()){// last element
                    return i;
                }
                
            }
            
        } else {
            flag = true;
            while(!revQ.isEmpty()){
                int i = revQ.poll();
                q.add(i); 
                if (revQ.isEmpty()){// last element
                    return i;
                }
            }
            
        }
        return -1;
    }
    
    /** Returns whether the stack is empty. */
    public boolean empty() {
        if(flag) return q.isEmpty();
        return revQ.isEmpty();
        
    }
}

**697. Degree of an Array**

Given a non-empty array of non-negative integers nums, the degree of this array is defined as the maximum frequency of any one of its elements.

Your task is to find the smallest possible length of a (contiguous) subarray of nums, that has the same degree as nums.

Example 1:

Input: [1, 2, 2, 3, 1]

Output: 2

**Code:**

public int findShortestSubArray(int[] nums) {
        
    Map<Integer, Integer> counts = new HashMap<>(), start = new HashMap<>(), end = new HashMap<>();

    int degree = Integer.MIN_VALUE;

    for (int i = 0; i < nums.length; i++) {

      int num = nums[i];

      if (!start.containsKey(nums[i])) { // start.get(num) == null

        start.put(num, i);

      }

      end.put(num, i);
      int count = counts.getOrDefault(num, 0) + 1;
      counts.put(num, count);

      if (degree < count) {

        degree = count;
      }

    }

    // degree = Collections.max(counts.values());

    int length = nums.length;
    for (int num : counts.keySet()) {

      if (counts.get(num) == degree) {

        length = Math.min(length, end.get(num) - start.get(num) + 1);

      }

    }

    return length;

  }

**Implement Integer.parseInt(String)**

    public static int parseInt(String s){
        int sign = 1;
        int res = 0;
        if (s.charAt(0) == '-'){
            sign = -1;
        }
        int i = 0;
        if(!Character.isDigit(s.charAt(0))){
            i = 1;
        }
        for (; i < s.length(); i++){
            int digit = s.charAt(i)-'0';
            if (sign == 1){
                if (res > (Integer.MAX_VALUE - digit)/10){
                    //throw new ArithmeticException("int overflow: " + s);
                    return Integer.MIN_VALUE;
                }
            }
            else {
                if (res > (Integer.MAX_VALUE - digit)/10) {// res*sign < (Integer.MIN_VALUE - digit)/10 AND res > (Integer.MAX_VALUE - digit + 1)/10 will both OVERFLOW: "-2000" -> when digit=0, (Integer.MAX_VALUE - digit + 1) overflows
                    //throw new ArithmeticException("int overflow: " + s); 
                    return Integer.MIN_VALUE;
                }
            }

            res = res*10 + digit;
        }

        return res * sign;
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
            ListNode cur = this.head;
            while (cur != null){
                System.out.println("cur val: " + cur.val);
                cur = cur.next;
            }
            root = null;
        }

        public TreeNode getRoot() {
            root = listToBST(head);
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


**Method:** DFS  Time O(n) - Space O(h)  https://www.youtube.com/watch?v=3vZV-6qPDmE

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

**242. Valid Anagram**

Given two strings s and t , write a function to determine if t is an anagram of s.

Example 1:

Input: s = "anagram", t = "nagaram"

Output: true

Example 2:

Input: s = "rat", t = "car"

Output: false

Note:

You may assume the string contains only lowercase alphabets.

Follow up:

What if the inputs contain unicode characters? How would you adapt your solution to such case?

**Method2:** Hash   O(n)Time ; O(n)Space

1- similar to 383(Ransom Note)


**Code:**

public boolean isAnagram(String s, String t) {
        
        if (s.length() != t.length()) return false;
        
        int[] letters = new int[26];
        
        for (int i = 0; i < s.length(); i++) {
            
            letters[s.charAt(i) - 'a']++;
            letters[t.charAt(i) - 'a']--;
        }
        
        for (int count : letters) {
            
            if (count != 0) return false;
        }
        
        return true;
    }

**Follow up:**  inputs contain unicode characters 

**Code:**

public boolean isAnagram(String s, String t) {
        
        public boolean isAnagram(String s, String t) {
        
        if (s.length() != t.length()) return false;
        
        HashMap<Character, Integer> mapS = new HashMap<>();
        
        for (int i = 0; i < s.length(); i++) {
            
            int count = mapS.getOrDefault(s.charAt(i), 0) + 1;
            
            mapS.put(s.charAt(i), count);
        }
        
        for (int i = 0; i < t.length(); i++) {
            
            int count = mapS.getOrDefault(t.charAt(i), 0) - 1;
            
            mapS.put(t.charAt(i), count);
        }
        
        for (Character c : mapS.keySet()) {
            
            if (mapS.get(c) != 0) return false;
        }
        
        return true;
    }
}

**49. Group Anagrams**

Given an array of strings, group anagrams together.

Example:

Input: ["eat", "tea", "tan", "ate", "nat", "bat"],

Output:

[
  ["ate","eat","tea"],
  ["nat","tan"],
  ["bat"]
]

Note:

All inputs will be in lowercase.

The order of your output does not matter.

**Method 1:** Categorize by Sorted String   O(NKlogK) Time :  O(NK) Space [K is the length of the longest String

1- sort every string 

2- use a hash map to record sorted strings and their corresponding anagrams

**Code:**

    public List<List<String>> groupAnagrams(String[] strs) {
        
        if (strs.length == 0)  return new ArrayList(); // no type is needed here
        
        HashMap<String, List> map = new HashMap<>(); // no type for List is needed here
        
        for (int i = 0; i < strs.length; i++) {
            
            char[] ch = strs[i].toCharArray();
            Arrays.sort(ch);
            String s = String.valueOf(ch);
            
            if (map.containsKey(s)) {
                
                map.get(s).add(strs[i]);
            }
            
            else {
                
                ArrayList<String> list = new ArrayList<>();
                list.add(strs[i]);
                map.put(s, list);
            }
        }
        
        return new ArrayList(map.values()); //Constructs a list containing the elements 
                                            //of the specified collection, in the order
                                            //they are returned by the collection's iterator.
    }

**Method 2:** Categorize by Count       O(NK) Time :  O(NK) Space


**Code:**

    public List<List<String>> groupAnagrams(String[] strs) {
        if (strs.length == 0) return new ArrayList();
        Map<String, List> ans = new HashMap<String, List>();
        int[] count = new int[26];
        for (String s : strs) {
            Arrays.fill(count, 0);// not necessary
            for (char c : s.toCharArray()) count[c - 'a']++;

            StringBuilder sb = new StringBuilder("");
            for (int i = 0; i < 26; i++) {
                sb.append('#');
                sb.append(count[i]);
            }
            String key = sb.toString();
            if (!ans.containsKey(key)) ans.put(key, new ArrayList());
            ans.get(key).add(s);
        }
        return new ArrayList(ans.values());
    }

**438. Find All Anagrams in a String**

Given a string s and a non-empty string p, find all the start indices of p's anagrams in s.

Strings consists of lowercase English letters only and the length of both strings s and p will not be larger than 20,100.

The order of output does not matter.

Example 1:

Input:
s: "cbaebabacd" p: "abc"

Output:
[0, 6]

Explanation:
The substring with start index = 0 is "cba", which is an anagram of "abc".
The substring with start index = 6 is "bac", which is an anagram of "abc".

**Approach 1:** Time O(|s| - |p|)* P) -> O(n^2)

1- get substrings and compare with p

**Code:**

    public List<Integer> findAnagrams(String s, String p) {
        
        List<Integer> res = new ArrayList<>();
        
        if (s.length() < p.length() || s.length() == 0 || p.length() == 0)    return res;
         
        int[] hash = new int[26];
        
        for (int i = 0; i < p.length(); i++){
            
            hash[p.charAt(i) - 'a']++;
        }
        
        for (int i = 0; i <= s.length() - p.length(); i++) {
            
            String str = s.substring(i, p.length() + i);
            
            int[] arr = new int[26];
            
            for (int j = 0; j < str.length(); j++) {
                
                arr[str.charAt(j) - 'a']++;
            }
            
            if (Arrays.equals(hash, arr)) {
                
                res.add(i);
            }
        }
        
        return res;
    }

**Approach 2:** Sliding Window - Time O(|s| * 26) -> O(n)

1- use one hash to record the counts of characters in p, and another hash for characters in the window

2- after move the window to the right by 1, remove the far left character by decreasing its count by 1

3- compare the two hashes

**Code 1:**

    public List<Integer> findAnagrams(String s, String p) {
        
        List<Integer> res = new ArrayList<>();
        
        if (s.length() < p.length() || s.length() == 0 || p.length() == 0)    return res;
         
        int[] hash = new int[26];
        int[] tempHash = new int[26];
        
        for (int i = 0; i < p.length(); i++){
            
            hash[p.charAt(i) - 'a']++;
        }
        
        for (int i = 0; i < s.length() ; i++) {
            
            if (i >= p.length()) { // beyond the window
                
                tempHash[s.charAt(i-p.length()) - 'a']--; // move the far left of the window to right by 1 by decreasing its count by 1
            }
            
            tempHash[s.charAt(i) - 'a']++; 
            
            
            if (Arrays.equals(hash, tempHash)) {
                
                res.add(i - p.length() + 1);
            }
        }
        
        return res;
    }


**Code 2:**

public List<Integer> findAnagrams(String s, String p) {
        
        if (s.length() < p.length()) {
            return new ArrayList<Integer>();
        }
    
        char[] sArr = s.toCharArray();
        char[] pArr = p.toCharArray();
    
        int[] hash = new int[26];
    
        for (int i = 0; i < pArr.length; ++i) {
            hash[pArr[i] - 'a']++;
        }
    
        List<Integer> results = new ArrayList<>();
    
        int l = 0, count = 0, pLength = p.length();
        
        for (int r = 0; r < sArr.length; ++r) {
            
            hash[sArr[r] - 'a']--;
        
            if (hash[sArr[r] - 'a'] >= 0) {
                count++;
            }
        
            if (r > pLength - 1) { // beyond the window
                
                hash[sArr[l] - 'a']++; // remove the left by increasing its count by 1
            
                // if after adding one to the count of the character at l, there is left to use (>0), then it means it was counted as part of a anagram and the new character !equals it 

                if (hash[sArr[l] - 'a'] > 0) { 
                    count--;
                }
            
                l++;
            }
        
            if (count == pLength) {
                results.add(l);
            }
        }
    
        return results;

    }
