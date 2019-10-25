
**206. Reverse Linked List**

Reverse a singly linked list.

Example:

Input: 1->2->3->4->5->NULL
Output: 5->4->3->2->1->NULL
Follow up:

A linked list can be reversed either iteratively or recursively. Could you implement both?

**Code:** O(n) - O(1)

    public ListNode reverseList(ListNode head) {
        
        ListNode cur = head;
        ListNode prev = null;
        
        while (cur != null){
            
            ListNode next = cur.next;
            cur.next = prev;
            prev = cur;
            cur = next; 
        }
        
        return prev;
    }

**Approach2:** Recursive  O(n) - O(n)

**Code:**


        public ListNode reverseList(ListNode head) {
        
        if(head == null || head.next == null) return head;
        
        ListNode cur = head;
        head = head.next;
        ListNode reversed = reverseList(head);
        cur.next.next = cur;
        cur.next = null;
        
        return reversed;
    }



141. Linked List Cycle

Given a linked list, determine if it has a cycle in it.

To represent a cycle in the given linked list, we use an integer pos which represents the position (0-indexed) in the linked list where tail connects to. If pos is -1, then there is no cycle in the linked list.

Example 1:

Input: head = [3,2,0,-4], pos = 1
Output: true
Explanation: There is a cycle in the linked list, where tail connects to the second node.

**Approach:** Slow/Fast Pointers

**Code:**

    public boolean hasCycle(ListNode head) {
        
        if (head == null) return false;
        
        ListNode slow = head;
        ListNode fast = head;
        
        while (fast != null && fast.next != null) {
            
            slow = slow.next;
            fast = fast.next.next;
            
            if (slow == fast) return true;
        }
        
        return false;
        
    }

24. Swap Nodes in Pairs

Given a linked list, swap every two adjacent nodes and return its head.

You may not modify the values in the list's nodes, only nodes itself may be changed.

Example:

Given 1->2->3->4, you should return the list as 2->1->4->3.

**Code:**

    public ListNode swapPairs(ListNode head) {
        
        
        
        ListNode cur = head;
        ListNode prev = null; // can use a dummy node. ListNode dummy = new ListNode(0); dummy.next = head
    
        
        while (cur != null && cur.next != null){
            
            ListNode second = cur.next;
            ListNode next = second.next;
            
            if (cur == head) {
                
                head = second;
            }
            
            else { // prev != null
                prev.next = second;
            }
            
            second.next = cur;
            cur.next = next; // !!! must update cur.next here otherwise memory limit exceeded
            prev = cur;
            cur = next;
            
        }
        
        if (cur != null && cur.next == null && prev != null){
            
            prev.next = cur;
        }
        
        return head; // dummy.next;
        
    }

**Approach2:** Recursive

**Code:**

    public ListNode swapPairs(ListNode head) {
        
        if (head == null || head.next == null) return head;
        
        ListNode prev = head;
        ListNode cur = head.next;
        head = head.next.next;
        ListNode swapped = swapPairs(head);
        prev.next = swapped;
        cur.next = prev;
        head = cur;
        
        return head;
    }

328. Odd Even Linked List

Given a singly linked list, group all odd nodes together followed by the even nodes. Please note here we are talking about the node number and not the value in the nodes.

You should try to do it in place. The program should run in O(1) space complexity and O(nodes) time complexity.

Example 1:

Input: 1->2->3->4->5->NULL
Output: 1->3->5->2->4->NULL

**Code:**
    public ListNode oddEvenList(ListNode head) {
        
        if (head == null || head.next == null) return head;
        
        ListNode tail = head;
        
        while (tail.next != null) {
            
            tail = tail.next;
        }
        
        // tail is the tail now
        ListNode cur = head.next;
        ListNode prev = head;
        ListNode end = tail;
        int num = 1;
        
        while (cur != tail) {
            
            num++;
            if (num % 2 == 0){
                
                end.next = cur;
                end = cur;
                prev.next = cur.next;
                cur.next =  null;
                cur = prev.next;
                
            }
            
            else {
                prev = cur;
                cur = cur.next;
            }
        }
        // cur = tail
        num++; // !!! 
        if (num % 2 == 0) {
            end.next = cur;
            prev.next = cur.next;
            cur.next =  null;
        }
        
        return head;
        
    }


92. Reverse Linked List II

Reverse a linked list from position m to n. Do it in one-pass.

Note: 1 ≤ m ≤ n ≤ length of list.

Example:

Input: 1->2->3->4->5->NULL, m = 2, n = 4
Output: 1->4->3->2->5->NULL

**Code:**

    public ListNode reverseBetween(ListNode head, int m, int n) {
        
        if (head == null || head.next == null) return head;
        
        ListNode prev = null;
        ListNode start = null;
        ListNode cur = head;
        ListNode left = null;
        
        int num = 0;
        
        while (cur != null){
            num++;
            
            if (num == m-1) {
                
                left = cur;
            }
            
            if (num >= m && num <= n) {
                
                ListNode next = cur.next;
                
                if (num == m) {
                    start = cur;
                }
                else {
                    cur.next = prev;
                }
                
                prev = cur;
                cur = next;
                
                if (num == n) break;

            }
            
            else cur = cur.next;   
        }
        
        if(left != null) { appending the reversed part to the left part
            left.next = prev; // prev is the start of the reversed part now
            
        } else { there is no node before the reversed part
            
            head = prev; // m = 1
        }
        
        start.next = cur; // appending the right part to the reversed part. start is the end of the reversed part, cur is the start of the right part.
        
        return head;
        
    }


19. Remove Nth Node From End of List

Given a linked list, remove the n-th node from the end of list and return its head.

Example:

Given linked list: 1->2->3->4->5, and n = 2.

After removing the second node from the end, the linked list becomes 1->2->3->5.
Note:

Given n will always be valid.

Follow up:

Could you do this in one pass?

**Code:**

    public ListNode removeNthFromEnd(ListNode head, int n) {
        
        if (head == null || (head.next == null && n == 1)) return null;
   
        ListNode fast = head;
        ListNode slow = head;
        ListNode prev = null;
        int i = 1;
        
        while (fast.next != null) {
            
            if (i < n) {
                fast = fast.next;
                i++;    
                
                if(fast.next == null) {
                     // delete the head
                    return head.next;
                }
            }
            else {
                fast = fast.next;
                prev = slow;
                slow = slow.next;
            }

        }
        
        prev.next = prev.next.next;  
        
        return head;
        
    }

**83. Remove Duplicates from Sorted List**

Given a sorted linked list, delete all duplicates such that each element appear only once.

Example 1:

Input: 1->1->2
Output: 1->2

Example 2:

Input: 1->1->2->3->3
Output: 1->2->3

**Code:**

    public ListNode deleteDuplicates(ListNode head) {
        
        if (head == null || head.next == null) return head;
        
        ListNode cur = head;
        ListNode prev = head;
        
        while (cur.next != null) {
            
            cur = cur.next;
 
            if (cur.val != prev.val) {//look for different ones not same ones, which is faster
                
                prev.next = cur;
                prev = cur;
            }
        }
        
        prev.next = null; // !!! 1->1->2->3->3
        
        return head;
        
    }

**Remove duplicates from an unsorted linked list**

METHOD 2 (Use Sorting)

In general, Merge Sort is the best-suited sorting algorithm for sorting linked lists efficiently.

1) Sort the elements using Merge Sort. 

2) Remove duplicates in linear time using the algorithm for removing duplicates in sorted Linked List. O(n)

Please note that this method doesn’t preserve the original order of elements.

Time Complexity: O(nLogn)

METHOD 3 (Use Hashing)

We traverse the link list from head to end. For every newly encountered element, we check whether it is in the hash table: if yes, we remove it; otherwise we put it in the hash table.


**203. Remove Linked List Elements**

Remove all elements from a linked list of integers that have value val.

Example:

Input:  1->2->6->3->4->5->6, val = 6
Output: 1->2->3->4->5

**Code:**

    public ListNode removeElements(ListNode head, int val) {
        
        ListNode cur = head;
        
        ListNode prev = null;
        
        while (cur != null) {
            
            if (cur.val != val) {
                
                prev = cur;
                cur = cur.next;
            }
            // found it
            else if (prev != null) { // cur is not the head
                
                prev.next = cur.next;
                cur = prev.next; // keep moving to the next node cuz there can be duplicate val
                
            } else { // cur is the head
                
                head = head.next;
                cur = head;
            } 
            
        }
        
        return head;
    }

**82. Remove Duplicates from Sorted List II**

Given a sorted linked list, delete all nodes that have duplicate numbers, leaving only distinct numbers from the original list.

Example 1:

Input: 1->2->3->3->4->4->5
Output: 1->2->5

**Code:**

    public ListNode deleteDuplicates(ListNode head) {
        
        if (head == null || head.next == null) return head;
        
        boolean dup = false;
        ListNode cur = head;
        ListNode prev = null;
        
        while (cur.next != null){
            
            if (cur.next.val != cur.val && !dup) { // distinct number
                prev = cur;
                cur = cur.next;
            }
            else {
                if (cur.next.val == cur.val) { 
                    dup = true;
                }
                else if (dup) { 
                    dup = false;                 
                }     
                if (cur == head) {
                    head = head.next;
                    cur = head;
                } else {
                    prev.next = cur.next;
                    cur = cur.next;
                }
            }
        }
        if (dup) {
            if(prev != null) { 
                prev.next = null;
            }
            else head = null; // {1,1,2,2} -> {}
        }
        
        return head;
    }


**369. Plus One Linked List**

Given a non-negative integer represented as non-empty a singly linked list of digits, plus one to the integer.

You may assume the integer do not contain any leading zero, except the number 0 itself.

The digits are stored such that the most significant digit is at the head of the list.

Example :

Input: [1,2,3]
Output: [1,2,4]

**Code:**

    public ListNode plusOne(ListNode head) {
        
        if (head == null) return head;
        
        ListNode plusOne = null;
        ListNode cur = head;
        
        while (cur.next != null){
            
            if (cur.val != 9 && cur.next.val == 9){ // "1", 9, 4, 9  plusOne = 1; 1, 9, "4", 9  plusOne = 4
                
                plusOne = cur;
            }
            else if (cur.val == 9 && cur.next.val != 9){  //1, "9", 4, 9  plusOne = null
                plusOne = null;
            }
            
            cur = cur.next;
        }
        // hit the end
        if (cur.val == 9){
            
            if (plusOne == null){ // 999
                
                ListNode temp = head;
                while (temp != null) {
                    temp.val = 0;
                    temp = temp.next;
                }
                
                ListNode n = new ListNode(1);
                n.next = head;
                head = n;
            }
            else { // there is at least one node after plusOne cuz the last value is 9. "1949"
                
                ListNode temp = plusOne.next;
                while (temp != null) {
                    temp.val = 0;
                    temp = temp.next;
                }
                plusOne.val++;
            }
        }
        else cur.val++; // 19992
        
        return head;
    }

**2. Add Two Numbers**

You are given two non-empty linked lists representing two non-negative integers. The digits are stored in reverse order and each of their nodes contain a single digit. Add the two numbers and return it as a linked list.

You may assume the two numbers do not contain any leading zero, except the number 0 itself.

Example:

Input: (2 -> 4 -> 3) + (5 -> 6 -> 4)
Output: 7 -> 0 -> 8
Explanation: 342 + 465 = 807.

**Code:**

    public ListNode addTwoNumbers(ListNode l1, ListNode l2) {
        
        ListNode a = l1;
        ListNode b = l2;
        ListNode head = null;
        ListNode prev = null;
        int plus = 0;
        
        
        while(a != null && b != null){
            
            int sum = a.val + b.val + plus;
            int val = 0;
            if (sum >= 10) {
                
                plus = 1;
                val = sum - 10;
            }
            else {
                plus = 0;
                val = sum;
            }
            ListNode newNode = new ListNode(val);
            if (head == null) {
                head = newNode;
                prev = head;
            }
            else {
                prev.next = newNode;
                prev = prev.next;
            }
            a = a.next;
            b = b.next;
        }
        
        while (a != null){
            int sum = a.val + plus;
            int val = 0;
            if (sum == 10) {
                plus = 1;
                val = 0;
            }
            else {
                plus = 0;
                val = sum;
            }
            
            prev.next = new ListNode(val);
            prev = prev.next;
            a = a.next;
        }
        
        while (b != null){
            int sum = b.val + plus;
            int val = 0;
            if (sum == 10) {
                plus = 1;
                val = 0;
            }
            else {
                plus = 0;
                val = sum;
            }
            
            prev.next = new ListNode(val);
            prev = prev.next;
            b = b.next;
        }
        
        if (plus == 1) {
            
            prev.next = new ListNode(1);
        }
        
        return head;
        
    }

160. Intersection of Two Linked Lists

Write a program to find the node at which the intersection of two singly linked lists begins.

For example, the following two linked lists:

Notes:

If the two linked lists have no intersection at all, return null.

The linked lists must retain their original structure after the function returns.

You may assume there are no cycles anywhere in the entire linked structure.

Your code should preferably run in O(n) time and use only O(1) memory. [can use a visited set if extra space is allowed]


**Code:**

    public ListNode getIntersectionNode(ListNode headA, ListNode headB) {
        
        if (headA == null || headB == null) return null;
        
        ListNode a = headA;
        ListNode b = headB;
        int lenA = 0;
        int lenB = 0;
        
        while (a != null) {
            
            a = a.next;
            lenA++;
        }
        while(b != null){
            
            b = b.next;
            lenB++;
        }
        int diff = Math.abs(lenA-lenB);
        a = headA;
        b = headB;
        
        if (lenA > lenB) {
            int count = 0;
            
            while (count < diff && a != null){
                a = a.next;
                count++;
            }
        }
        else if (lenA < lenB){
            int count = 0;
            
            while (count < diff && b != null){
                
                b = b.next;
                count++;
            }
        }
        if (a == b) return a; // one of them has only one node, and it is part of the other list too
        
        while (a.next != null){
            
            if (a.next == b.next) {
                return a.next;
            }
            a = a.next;
            b = b.next;
        }
        
        return null;
    }


21. Merge Two Sorted Lists

Merge two sorted linked lists and return it as a new list. The new list should be made by splicing together the nodes of the first two lists.

Example:

Input: 1->2->4, 1->3->4
Output: 1->1->2->3->4->4

**Approach 1: Recursive**

**Code:**

    public ListNode mergeTwoLists(ListNode l1, ListNode l2) {
         // if (l1 == null && l2 == null) {
         //     return null;
         // }
        
        if (l1 == null) { return l2; }
        if (l2 == null) { return l1; }
        
        if (l1.val > l2.val) {
            l2.next = mergeTwoLists (l2.next, l1);
            return l2;
    
        }
        else {
            l1.next = mergeTwoLists (l1.next, l2);
            return l1;
    
        }
        
    }

**Approach 2:**

1- traverse l1 and l2 together, compare their values, appending the smaller one to the new list and move its pointer to the next node, while the pointer to the larger node remains.

**234. Palindrome Linked List**

Given a singly linked list, determine if it is a palindrome.

Example 1:

Input: 1->2
Output: false
Example 2:

Input: 1->2->2->1
Output: true
Follow up:
Could you do it in O(n) time and O(1) space?

**Approach1:** Half Reverse O(n) - O(1)

**Code:**

    public boolean isPalindrome(ListNode head) {
        
        if (head == null || head.next == null) return true;
        
        int count = 0;
        ListNode temp = head;
        while(temp != null) {
            count++;
            temp = temp.next;
        }

        ListNode prev = null;
        ListNode cur = head;
        for (int i = 0; i < count/2; i++) {
            ListNode next = cur.next;
            cur.next = prev;
            prev = cur;
            cur = next;
        }
        if (count%2 == 1) {
            cur = cur.next;
        }
        
        while(cur != null && prev != null) {
            if (cur.val != prev.val) return false;
            cur = cur.next;
            prev = prev.next;
        }
        return true;
        
    }

**Approach2:** Stack O(n) - O(n)

**Code:**

    public boolean isPalindrome(ListNode head) {
        
        if (head == null || head.next == null) return true;
        Stack<ListNode> s = new Stack<>();
        int count = 0;
        ListNode temp = head;
        while(temp != null) {
            count++;
            temp = temp.next;
        }

        for (int i = 0; i < count/2; i++) { // slower/faster pointers！
            s.push(head);
            head = head.next;
        }
        if (count%2 == 1) {
            head = head.next;
        }
        
        while(!s.isEmpty()) {
            
            if (s.pop().val != head.val) return false;
            head = head.next;
        }
        return true;
        
    }

**143. Reorder List**

Given a singly linked list L: L0→L1→…→Ln-1→Ln,
reorder it to: L0→Ln→L1→Ln-1→L2→Ln-2→…

You may not modify the values in the list's nodes, only nodes itself may be changed.

Example 1:

Given 1->2->3->4, reorder it to 1->4->2->3.

Example 2:

Given 1->2->3->4->5, reorder it to 1->5->2->4->3.


**Approach1：**

 /*
    1 2 3 4 5 6 7
    cut two parts:
    1 2 3 4 and 5 6 7
    rotate the second part 7 6 5
    merge them  1 2 3 4 and 7 6 5 -> 1 7 2 6 3 5 4
     */
    public void reorderList(ListNode head) {
        if (head==null || head.next==null)
            return;

        ListNode faster = head;
        ListNode slower = head;
        while(faster!=null && faster.next!=null){
            faster = faster.next.next;
            slower = slower.next;
        }


        // rotate 5-6-7 to 7-6-5
        ListNode p2 = slower;
        ListNode pre = p2;

        while(pre.next!=null){
            ListNode n = pre.next;
            pre.next = n.next;
            n.next = p2;
            p2 = n;
        }

        // merge 1-2-3-4 and 7-6-5
        ListNode p = head;
        while(p2!=null){
            ListNode cur = p2;
            p2 = p2.next;
            cur.next = p.next;
            p.next = cur;
            p = cur.next;
        }
        p.next = null; // cut original remaining from p(head)

    }

**Approach2:**

1- push the second half into a stack

2- insert the top of the stack into the first half

3- get rid of the second half in the original list.

**Code:**

    public void reorderList(ListNode head) {
        
        if (head == null || head.next == null) return;
        
        int len = 0;
        ListNode cur = head;
        Stack<ListNode> s = new Stack<>();
        
        while (cur != null) {
            cur = cur.next;
            len++;
        }
        cur = head;
        for (int i = 1; i <= len/2; i++){
            cur = cur.next;
        }
        if (len % 2 == 1) {
            cur = cur.next;
        }
        
        while(cur != null) { // push second half to stack
            s.push(cur);
            cur = cur.next;
        }
        cur = head;
        ListNode prev = null;
        while (!s.isEmpty()) {
            
            ListNode n = s.pop();
            ListNode next = cur.next;
            cur.next = n;
            n.next = next;
            cur = n.next;
            prev = n;
        }
        if (len % 2 == 1){
            cur.next = null;
        }
        else if (prev != null){
            
            prev.next = null;
        }
    }