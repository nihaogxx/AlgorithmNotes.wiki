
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