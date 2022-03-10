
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
        ListNode dummy = new ListNode(0);
        ListNode prev = dummy;
    
        
        while (cur != null && cur.next != null){
            
            ListNode second = cur.next;
            ListNode next = second.next;
            
            prev.next = second;
            second.next = cur;
            cur.next = next; 
            
            prev = cur;
            cur = next;
            
        }
        
        if (cur != null && cur.next == null && prev != null){
            
            prev.next = cur;
        }
        
        return dummy.next;
        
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
        if (num % 2 == 0) {// e.g. 1->2->3->4->5->6->NULL : 1->3->5->[6]->2->4->NULL  when cur = tail, they are at [6]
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

**Code1:** 2 while loops

    public ListNode removeNthFromEnd(ListNode head, int n) {
   
        ListNode fast = head;
        int i = 1;
        
        while (fast.next != null && i < n) {
            
            fast = fast.next;
            i++;
        }
        
        if (fast.next == null) {
            // delete the head
            head = head.next;
            
        }
        
        else {
            
            ListNode slow = head;
            ListNode prev = null;
        
            while (fast.next != null){
                fast = fast.next;
                prev = slow;
                slow = slow.next;
            }
            prev.next = prev.next.next;    
        }
        
        
        return head;
        
    }


**Code2:** 1 while loop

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
                
                if(fast.next == null) { //vi == n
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
        // delete slow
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

We traverse the link list from head to end. For every newly encountered element, we check whether it is in the hash set: if yes, we remove it; otherwise we put it in the hash table.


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
        if (dup) {// if last node is duplicate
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
            
            if (cur.val != 9 && cur.next.val == 9){ // "1", 9, 4, 9  plusOne = 1;   1, 9, "4", 9  plusOne = 4
                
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
            else { // there is at least one node after plusOne cuz the last value is 9. "1949" "4999"
                
                ListNode temp = plusOne.next;
                while (temp != null) {
                    temp.val = 0;
                    temp = temp.next;
                }
                plusOne.val++;
            }
        }
        else cur.val++; // 19992, 2537
        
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

**Approach 1: Recursive** . O(m+n) - O(m+n) if consider the space used for stack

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

**Approach 2:** faster O(m+n) - O(1)

1- traverse l1 and l2 together, compare their values, appending the smaller one to the new list and move its pointer to the next node, while the pointer to the larger node remains.

**Code:**

    public ListNode mergeTwoLists(ListNode l1, ListNode l2) {
        ListNode dummy = new ListNode(0);
        ListNode pre = dummy;
        
        while (l1 != null && l2 !=null){
            if (l1.val <= l2.val){
                pre.next = l1;
                l1 = l1.next;
            }
            else {
                pre.next = l2;
                l2 = l2.next;
            }
            pre = pre.next;
        }
        
        pre.next = (l1 == null) ? l2 : l1;
        return dummy.next;
        
    }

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
    1 2 3 and 4 5 6 7
    rotate the second part 7 6 5 4
    merge them  1 2 3 and 7 6 5 4 -> 1 7 2 6 3 5 4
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
        // 1->2->3[slower]->4 
        // 1->2->3[slower]->4->5

        // rotate 4-5-6-7 to 7-6-5-4
        ListNode pre = null;//must initiate to null so that we can go thru the reversed half later

        while(slower!=null){
            ListNode n = slower.next;
            slower.next = pre;
            pre = slower;
            slower = n;
        }

        // merge 1-2-3 and 7-6-5-4
        ListNode p = head;
        while(pre!=null){
            ListNode cur = pre;
            pre = pre.next;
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
        if (len % 2 == 1) { // 1234|567 (length of second half <= first half to guarantee stack will be empty by end of first half)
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
            n.next = cur.next;
            cur.next = n;
            cur = n.next;
            prev = n;
        }
        if (len % 2 == 1){// 1->7->2->6->3->5(prev)->4(cur)|->5->6->7
            cur.next = null;
        }
        else if (prev != null){ // 1->6->2->5->3->4(prev)|->5(cur)->6
            
            prev.next = null;
        }
    }

**142. Linked List Cycle II**
 
linked list, return the node where the cycle begins. If there is no cycle, return null.

To represent a cycle in the given linked list, we use an integer pos which represents the position (0-indexed) in the linked list where tail connects to. If pos is -1, then there is no cycle in the linked list.

Note: Do not modify the linked list.

Example 1:

Input: head = [3,2,0,-4], pos = 1
Output: tail connects to node index 1
Explanation: There is a cycle in the linked list, where tail connects to the second node.

**Approach1:** Fast/Slow pointers

**Code:**

    public ListNode detectCycle(ListNode head) {
        if (head == null || head.next == null) {
            return null;
        }
        
        ListNode slow = head;
        ListNode fast = head;
        boolean loopFound = false;
        while (fast != null && fast.next != null){
            slow =  slow.next;
            fast = fast.next.next;
            if (fast == slow) {
                loopFound = true;
                break;
            }
        }
        if (!loopFound) return null;
        slow = head;
        while (slow != fast) {
            slow = slow.next;
            fast = fast.next;
        }
        return slow;
    }

**Approach2：** HashSet


**148. Sort List**

Sort a linked list in O(n log n) time using constant space complexity.

Example 1:

Input: 4->2->1->3
Output: 1->2->3->4
Example 2:

Input: -1->5->3->4->0
Output: -1->0->3->4->5

**Approach1:** Recursive/Naive O（n^2)

**Code:**

    public ListNode sortList(ListNode head) {
        if (head == null || head.next == null) return head;
        
        ListNode h = head;
        ListNode n = sortList(head.next);
        ListNode cur = n;
        ListNode prev = null;
        
        while (cur != null){
            if (h.val <= cur.val) {
                if (cur == n){
                    n = h;
                }else {
                    prev.next = h;
                }
                h.next = cur;
                return n;
            }
            else {
                prev = cur;
                cur = cur.next;
            }
        }
        
        prev.next = h;
        h.next = null;
        return n;
    }

**Approach 2:** MergeSort  O(nlgn) - O(1) [advantage of linkedList over Array in terms of space complexity]

**Code:**

    public ListNode sortList(ListNode head) {
        if (head == null || head.next == null) return head;
        
        ListNode slow = head;
        ListNode fast = head;
        ListNode prev = null;
        // find the mid point
        while (fast != null && fast.next != null){
            prev = slow;
            slow = slow.next;
            fast = fast.next.next;
        } 
        // slow is at the mid point
        // break into two halves
        prev.next =  null; 
        // sort the two halves
        ListNode a = sortList(head);
        ListNode b = sortList(slow);
        return mergeSort(a, b);
        
    }
    
    public ListNode mergeSort(ListNode a, ListNode b){
        if (a == null) return b;
        if (b == null) return a;
        ListNode head = a;
        ListNode prev = null;
        while (a != null && b != null) {
            
            if (a.val >= b.val) {
                ListNode temp = b;
                b = b.next;
                if (prev == null) {
                    head = temp;
                }
                else {
                    prev.next = temp;
                }
                temp.next = a;
                prev = temp;
            }
            else {
                prev = a;
                a = a.next;
            }
        }
        if (b != null) { // !!!
            prev.next = b;
        }
        
        return head;
    }

**25. Reverse Nodes in k-Group**

Given a linked list, reverse the nodes of a linked list k at a time and return its modified list.

k is a positive integer and is less than or equal to the length of the linked list. If the number of nodes is not a multiple of k then left-out nodes in the end should remain as it is.

Example:

Given this linked list: 1->2->3->4->5

For k = 2, you should return: 2->1->4->3->5

For k = 3, you should return: 3->2->1->4->5

Note:

Only constant extra memory is allowed.
You may not alter the values in the list's nodes, only nodes itself may be changed.

**Code:**

    public ListNode reverseKGroup(ListNode head, int k) {
        
        if (head == null || head.next == null) return head; 
        
        ListNode cur = head;
        int i = 0;
        while (i < k && cur != null){
            i++;
            cur = cur.next;
            
        }
        if (i < k && cur == null) return head;
        
        ListNode right = reverseKGroup(cur, k);
        cur = head;
        ListNode prev = right; // 1<-2<-3 | rest,  "1" is linked to rest
        for (int j = 0; j < k; j++) {
            ListNode temp = cur.next;
            cur.next = prev;
            prev = cur;
            cur = temp;
        }
        return prev;
    }

61. Rotate List

Given a linked list, rotate the list to the right by k places, where k is non-negative.

Example 1:

Input: 1->2->3->4->5->NULL, k = 2
Output: 4->5->1->2->3->NULL

Explanation:

rotate 1 steps to the right: 5->1->2->3->4->NULL

rotate 2 steps to the right: 4->5->1->2->3->NULL

Example 2:

Input: 0->1->2->NULL, k = 4
Output: 2->0->1->NULL

Explanation:

rotate 1 steps to the right: 2->0->1->NULL

rotate 2 steps to the right: 1->2->0->NULL

rotate 3 steps to the right: 0->1->2->NULL

rotate 4 steps to the right: 2->0->1->NULL

**Code:**

    public ListNode rotateRight(ListNode head, int k) {
        if (head == null || head.next == null) return head;
        
        ListNode cur = head;
        int count = 0;
        while (cur != null){
            cur = cur.next;
            count++;
        }
        int steps = k % count;
        if (steps == 0) return head;
        ListNode slow = head;
        ListNode fast = head;
        ListNode prev = null;
        count = 1;
        while (fast != null && fast.next != null){
            if (count < steps) {
                fast = fast.next;
                count++;
            }
            else{
                prev = slow;
                slow = slow.next;
                fast = fast.next;
            }
            
        }
        fast.next = head; // close the ring
        prev.next = null;// break the ring, prev is the new tail
        head = slow; 
        
        return head;
    }

**86. Partition List**

Given a linked list and a value x, partition it such that all nodes less than x come before nodes greater than or equal to x.

You should preserve the original relative order of the nodes in each of the two partitions.

Example:

Input: head = 1->4->3->2->5->2, x = 3
Output: 1->2->2->4->3->5

**Approach1:**

- traverse the list and put all the numbers >= x to the end of the list.

**Code:**

    public ListNode partition(ListNode head, int x) {
        
        if(head == null || head.next == null) return head;
        
        ListNode cur =  head;
        ListNode prev = null;
        ListNode tail = null;
        ListNode end = null;
        
        while (cur.next != null){
            cur = cur.next;
        }
        end = cur;
        tail = cur;
        cur = head;

        while (cur != end) {
            ListNode temp = cur;
            if (cur.val >= x){
                
                if (prev == null) {
                    head = head.next;
                    cur = head;
                }
                else {
                    prev.next = cur.next;
                    cur = prev.next;
                }
                
                tail.next = temp;
                temp.next = null;
                tail = temp;

            }
            
            else {
                prev = cur;
                cur = cur.next;
            }
            
        }
        // hit the original end
        if (cur.val >= x && tail != end) { // when tail = end only the last number >= x, don't move end next to the tail, or else cut the tail off
            if (prev != null) {
                prev.next = cur.next;
            }
            else {// all numbers >= x: head = end
                head = head.next;
            }
            tail.next = cur;
            cur.next = null;
        }
        
        return head;
        
    }

**Approach 2:** Dummy nodes, two lists

**Code：**

    public ListNode partition(ListNode head, int x) {

        // before and after are the two pointers used to create the two list
        // before_head and after_head are used to save the heads of the two lists.
        // All of these are initialized with the dummy nodes created.
        ListNode before_head = new ListNode(0);
        ListNode before = before_head;
        ListNode after_head = new ListNode(0);
        ListNode after = after_head;

        while (head != null) {

            // If the original list node is lesser than the given x,
            // assign it to the before list.
            if (head.val < x) {
                before.next = head;
                before = before.next;
            } else {
                // If the original list node is greater or equal to the given x,
                // assign it to the after list.
                after.next = head;
                after = after.next;
            }

            // move ahead in the original list
            head = head.next;
        }

        // Last node of "after" list would also be ending node of the reformed list
        after.next = null;

        // Once all the nodes are correctly assigned to the two lists,
        // combine them to form a single list which would be returned.
        before.next = after_head.next;

        return before_head.next;
    }

**23. Merge k Sorted Lists**

Merge k sorted linked lists and return it as one sorted list. Analyze and describe its complexity.

Example:

Input:
[
  1->4->5,
  1->3->4,
  2->6
]
Output: 1->1->2->3->4->4->5->6

**Approach:** Brute Force O(NlogN) - O(1)  where N is the total number of nodes 

Traverse all the linked lists and collect the values of the nodes into an array.

Sort and iterate over this array to get the proper value of nodes.

Create a new sorted linked list and extend it with the new nodes.

**Code:**

    public ListNode mergeKLists(ListNode[] lists) {

        Stack<Integer> s = new Stack<>();
        
        for (int i = 0; i < lists.length; i++) {
            ListNode cur = lists[i];
            while (cur != null){
                int val = cur.val;
                s.push(val);
                cur = cur.next;
            }
        }
        int[] arr = new int[s.size()];
        for (int i = 0; i < arr.length; i++){
            arr[i] = s.pop();
        }
        Arrays.sort(arr);
        ListNode head = null;
        ListNode prev = null;
        for (int i = 0; i < arr.length; i++){
            ListNode node =  new ListNode(arr[i]);
            if (head == null) {
                head = node;
            }
            else {
                prev.next = node;
            }
            prev = node;
        }
        
        return head;
    }


**Approach2** PriorityQueue O(Nlogk) N is the total length of all lists, k is the number of lists.

**Code**

    public ListNode mergeKLists(ListNode[] lists) {

        if (lists == null || lists.length == 0) return null;
        
        ListNode dummy = new ListNode(-1);
        ListNode cur = dummy;
        PriorityQueue<ListNode> pq = new PriorityQueue<>(lists.length, (a,b) -> (a.val-b.val)); // O(logk) -> minHeap
        
        for (ListNode head : lists){
            if (head != null){
                pq.add(head);
            }
        }
        
        while(!pq.isEmpty()){
            ListNode node = pq.poll();
            ListNode next = node.next;
            if (next != null){
                pq.add(next);
            }
            cur.next = node;
            cur = cur.next;
        }
        
        return dummy.next;
    }

**147. Insertion Sort List**

Approach
- create a list 'res' that original only contains a dummy node of MIN value
- insert head node into res list and cut head off input list

**Approach: New list with a dummy node**

    public ListNode insertionSortList(ListNode head) {

        if (head == null || head.next == null) return head;
        
        // Create ListNode of the Minimum Integer Value
        ListNode res = new ListNode(Integer.MIN_VALUE);

        // Loop while head exists
        while(head!=null){
            // Create a dummy node
            ListNode dummy = res;

            // Loop while next exists
            while(dummy.next!=null && dummy.next.val < head.val) {
                // Re-set our dummy
                dummy = dummy.next;
            }

            //insert head into res list and cut head off input list
            ListNode next_node = head.next;
            head.next = dummy.next;
            dummy.next = head;
            head = next_node;
        }

        // Return the next item
        return res.next;
    }

**138. Copy List with Random Pointer**

A linked list is given such that each node contains an additional random pointer which could point to any node in the list or null.

Return a deep copy of the list.

The Linked List is represented in the input/output as a list of n nodes. Each node is represented as a pair of [val, random_index] where:

val: an integer representing Node.val
random_index: the index of the node (range from 0 to n-1) where random pointer points to, or null if it does not point to any node.

**Approach:** 

1- check if current node is copied, if not, make a deep copy and add it to hashmap

2- insert it to the list: copy next pointer of cur node

3- copy random pointer of the cur node

4- repeat 1,2,3 with each node

5- the variable 'random_index' here is very misleading cuz it is not needed when deep copying

**Code:**

    public Node copyRandomList(Node head) {
        if (head == null) return null;
        // head of the new list
        Node dummy = new Node(0);
        Node cur = dummy;
        //mapping between the node in original list and the corresponding node in new list
        Map<Node, Node> map = new HashMap<>();
        while (head != null){
            // deep copy if needed
            if (!map.containsKey(head)){
                map.put(head, new Node(head.val));
            }
            //connect the copied node to the new list
            cur.next = map.get(head);
            // copy the random pointer
            if (head.random != null){
                if (!map.containsKey(head.random)){
                    map.put(head.random, new Node(head.random.val));
                }
                cur.next.random = map.get(head.random);
            }
            head = head.next;
            cur = cur.next;
        }
        return dummy.next;
    }

**146. LRU Cache** Medium

Design and implement a data structure for Least Recently Used (LRU) cache. It should support the following operations: get and put.

get(key) - Get the value (will always be positive) of the key if the key exists in the cache, otherwise return -1.
put(key, value) - Set or insert the value if the key is not already present. When the cache reached its capacity, it should invalidate the least recently used item before inserting a new item.

The cache is initialized with a positive capacity.

Follow up:
Could you do both operations in O(1) time complexity?

Example:

LRUCache cache = new LRUCache( 2 /* capacity */ );

cache.put(1, 1);
cache.put(2, 2);
cache.get(1);       // returns 1
cache.put(3, 3);    // evicts key 2
cache.get(2);       // returns -1 (not found)
cache.put(4, 4);    // evicts key 1
cache.get(1);       // returns -1 (not found)
cache.get(3);       // returns 3
cache.get(4);       // returns 4

**Code1:** Time Limit Exceeded, because LinkedList.remove() takes O(n) time: O(n) to find and O(1) to remove.

class LRUCache {

    private int capacity;
    private HashMap<Integer, Integer> map;
    private LinkedList<Integer> LRUList; // store the keys

    public LRUCache(int capacity) {

        this.capacity = capacity;
        this.map = new HashMap<>();
        this.LRUList = new LinkedList<>();
        
    }
    
    public int get(int key) {

        int res = -1;
        if (map.containsKey(key)){
            res = map.get(key);
            // remove the key and add it to the tail of the list
            LRUList.remove(Integer.valueOf(key));
            LRUList.add(key); // add the most recently used at the end
            System.out.println(LRUList);
        }
        return res;
    }
    
    public void put(int key, int value) {
        
        System.out.println(map.size());
        if (map.size() == capacity && !map.containsKey(key)){ // check if it's a new key!!!
            int first = LRUList.removeFirst(); // removes and returns the LRU element
            map.remove(first);
            System.out.println("removed key: " + first);
        }
        map.put(key, value);
        LRUList.add(key);// add the most recently used at the end
        
    }
}

**Code2:** double linked list

class LRUCache {
    
// Create a Node Data Structure
private class Node {

	int key, value;                 // key, value pair
	Node prev, next;                // point to prev and next node in Double Linked List                
	Node(int k, int v) {            // constructor
		this.key = k;
		this.value = v;
	}
}

//Global variables
private int capacity;
private Map<Integer, Node> map;
private Node head, tail;

public LRUCache(int capacity) {

     // initialize all the global vars here
	this.capacity = capacity;
	map = new HashMap<>();
	head = new Node(0,0);           // head points to most recently used key
	tail = new Node(0,0);           // tail points to least recently used key
	head.next = tail;
	tail.prev = head;
}

public int get(int key) {    O(1)

	Node n = map.get(key);
	if(n == null) return -1;        // no such key exists, so return -1
	remove(n);                      // else we remove the node from tail
	add(n);                         // and add it to the head, because now it is most recently used
	return n.value;     
}

public void put(int key, int value) {  O(1)

	Node n = map.get(key);
	if(n == null) {                 // map does not contain key
		n = new Node(key, value);   // create new node and put it in map
		map.put(key, n);
		add(n);
		--capacity;                 // decrease the capacity by 1 because we have limited space
	} else {                        // map contains the key, so we just update the value and DLL
		n.value = value;
		remove(n);                  // we remove the node from tail
		add(n);                     // and add it add the head, because now it is most recently used
	}
	if(capacity < 0){               // if capacity is negative, we have to delete the least recently used
		Node toDel = tail.prev;     // delete from the tail
		remove(toDel);              
		map.remove(toDel.key);      // removing from the map, improves space complexity
		++capacity;                 // cause we regain 1 unit of capacity
	}
}

public void add(Node n) {  O(1)

         // a simple routine to add a node at the head
	Node after = head.next;
	head.next = n;
	n.prev = head;
	n.next = after;
	after.prev = n;
}

private void remove(Node n){   O(1)

         // a simple routine to remove a node from the tail
	Node before = n.prev, after = n.next;
	before.next = after;
	after.prev = before;
}
}

**460. LFU Cache** Hard

Design and implement a data structure for Least Frequently Used (LFU) cache. It should support the following operations: get and put.

get(key) - Get the value (will always be positive) of the key if the key exists in the cache, otherwise return -1.
put(key, value) - Set or insert the value if the key is not already present. When the cache reaches its capacity, it should invalidate the least frequently used item before inserting a new item. For the purpose of this problem, when there is a tie (i.e., two or more keys that have the same frequency), the least recently used key would be evicted.

Note that the number of times an item is used is the number of calls to the get and put functions for that item since it was inserted. This number is set to zero when the item is removed.

 

Follow up:
Could you do both operations in O(1) time complexity?

 

Example:

LFUCache cache = new LFUCache( 2 /* capacity */ );

cache.put(1, 1);
cache.put(2, 2);
cache.get(1);       // returns 1
cache.put(3, 3);    // evicts key 2
cache.get(2);       // returns -1 (not found)
cache.get(3);       // returns 3.
cache.put(4, 4);    // evicts key 1.
cache.get(1);       // returns -1 (not found)
cache.get(3);       // returns 3
cache.get(4);       // returns 4


**Code:**

class LFUCache {
    
    public class Node{
        
        int key;
        int val;
        int freq;
        Node prev;
        Node next;
        
        public Node(int key, int val){
            this.key = key;
            this.val = val;
            this.freq = 1; // new node appears for the first time
        }
    }
    
    public class DLL{
        Node head;
        Node tail;
        
        public DLL(){
            this.head = new Node(0,0);
            this.tail = new Node(0,0);
            head.next = tail;
            tail.prev = tail;
        }
        
        public boolean isEmpty(){
            return head.next == tail;
        }
    }
    
    int min;
    int capacity;
    Map<Integer, Node> map;
    List<DLL> list; // list of DLL, nodes in each DLL has same frequency
    
    
    public LFUCache(int capacity) {
        this.capacity = capacity;
        this.map = new HashMap<>();
        this.min = 1;  
        this.list = new ArrayList<>();// we do a lot of get(), arraylist.get takes O(1) while linkedlist takes O(n)
        
    }
    
    public int get(int key) { // can only make min increase       O(1)
        
        Node n = map.get(key);
        if ( n == null) return -1;
        
        n.freq++;  
        // get the DLL it should be added to
        DLL dll;
        if (n.freq > list.size()) { 
            dll = new DLL();
            list.add(dll);
        }
        dll = list.get(n.freq-1); // index in the list is freq-1
        remove(n);  //    O(1)
        add(dll, n); //    O(1)
        
        return n.val;
    }
    
    public void put(int key, int value) { // can increase or decrease min      O(1)
        
        if (capacity == 0) return; // do nothing if capacity is 0
        Node n = map.get(key);
        if (n == null){ // new node
            
            if (map.size() == capacity){ 
                DLL dll = list.get(min-1);
                // remove from the end
                Node toDel = dll.tail.prev;
                toDel.prev.next = dll.tail;
                dll.tail.prev = toDel.prev;
                // remove from map
                map.remove(toDel.key);
            }
            Node node = new Node(key, value);
            DLL dll;
            if (list.size() == 0) { // if this is the first node inserted
                dll = new DLL();
                list.add(dll);
            }
            dll = list.get(0);
            add(dll, node);
            map.put(key, node);
            min = 1; // whenever a new node is added, min should be 1
            System.out.println(dll.head.next.val);
        }
        else {
            n.val = value;
            n.freq++;
            DLL dll;
            if (n.freq > list.size()) {
                dll = new DLL();
                list.add(dll);
            }
            dll = list.get(n.freq-1);
            remove(n);
            add(dll, n);
            System.out.println(dll.head.next.val);
        }
        
    }
    

    
    public void remove(Node n){// this method is only for removing a node that is just used. 
        n.prev.next = n.next;
        n.next.prev = n.prev;
        // check if min dll is empty after removing a node
        // n.freq is updated before so must -1 to get its prev freq
        DLL dll = list.get(min-1);
        if ((n.freq - 1) == min && dll.isEmpty()){ // if it is previously the only node of min frequency
            min++;
        }
    }
    
    public void add(DLL dll, Node n){ // add to the head
        Node after = dll.head.next;
        dll.head.next = n;
        n.prev = dll.head;
        n.next = after;
        after.prev = n;
    }

}

/**
 * Your LFUCache object will be instantiated and called as such:
 * LFUCache obj = new LFUCache(capacity);
 * int param_1 = obj.get(key);
 * obj.put(key,value);
 */

**2. Add Two Numbers** Medium

You are given two non-empty linked lists representing two non-negative integers. The digits are stored in reverse order and each of their nodes contain a single digit. Add the two numbers and return it as a linked list.

You may assume the two numbers do not contain any leading zero, except the number 0 itself.

Example:

Input: (2 -> 4 -> 3) + (5 -> 6 -> 4)
Output: 7 -> 0 -> 8
Explanation: 342 + 465 = 807.

**Code:**

/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     int val;
 *     ListNode next;
 *     ListNode(int x) { val = x; }
 * }
 */
class Solution {
    public ListNode addTwoNumbers(ListNode l1, ListNode l2) {
        
        if (l1 == null || l2 == null) return null;
        
        ListNode n1 = l1;
        ListNode n2 = l2;
        int add = 0;
        
        ListNode dummy = new ListNode(0);
        ListNode cur = dummy;
        while (n1 != null && n2 != null){
            int sum = n1.val + n2.val + add;
            int val = sum % 10;
            add = sum /10; // OR (sum - 10)
            cur.next = new ListNode(val);
            cur = cur.next;
            n1 = n1.next;
            n2 = n2.next;
        }
        while (n1 != null){
            int sum = n1.val + add;
            int val = sum % 10;
            add = sum/10;
            cur.next = new ListNode(val);
            cur = cur.next;
            n1 = n1.next;
        }
        while (n2 != null){
            int sum = n2.val + add;
            int val = sum % 10;
            add = sum/10;
            cur.next = new ListNode(val);
            cur = cur.next;
            n2 = n2.next;
        }
        if (add == 1){
            cur.next = new ListNode(1);
        }
        
        
        return dummy.next;
    }
}
***
* * 
***

***

***
> 1. * 