**Tips**
- use while (start + 1 < end) to avoid overflow or situations when start >= end
- use while (start <= end) for finding target and exclude mid when moving start/end -> start = mid-1; end = mid-1

**278. First Bad Version** Easy

You are a product manager and currently leading a team to develop a new product. Unfortunately, the latest version of your product fails the quality check. Since each version is developed based on the previous version, all the versions after a bad version are also bad.

Suppose you have n versions [1, 2, ..., n] and you want to find out the first bad one, which causes all the following ones to be bad.

You are given an API bool isBadVersion(version) which will return whether version is bad. Implement a function to find the first bad version. You should minimize the number of calls to the API.

Example:

Given n = 5, and version = 4 is the first bad version.

call isBadVersion(3) -> false
call isBadVersion(5) -> true
call isBadVersion(4) -> true

Then 4 is the first bad version. 


**Code1:**

public class Solution extends VersionControl {

    public int firstBadVersion(int n) {
        
        return helper(1, n);
    }
    
    
    public int helper(int start, int end){
        while(start < end){ // cannot = here, may lead to ETL 
            int mid = start + (end - start) / 2; // (start + end)/2 may lead to int overflow, e.g. start = end = 2147483647
            
            if (!isBadVersion(mid)){
                start = mid + 1; // may overflow here, but doesnt matter cuz if start overflows then start = end = max, will break next round.
            }
            else { // isBadVersion(mid)
                end = mid;// if while (start = end), when start = mid and end = start + 1, now end = mid = start. going to the loop again, it is always mid = start = end -> ETL
            }
        }
        // when out of the loop, start = end

        return (isBadVersion(start)) ? start : -1;
    }
}

**Code2:**  Code is cleaner 

public int firstBadVersion(int n) {

    int left = 1;
    int right = n;
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (isBadVersion(mid)) {
            right = mid;
        } else {
            left = mid + 1;
        }
    }
    return left; // this is to assume there must be a bad version.
}

**35. Search Insert Position** Easy

Given a sorted array and a target value, return the index if the target is found. If not, return the index where it would be if it were inserted in order.

You may assume no duplicates in the array.

Example 1:

Input: [1,3,5,6], 5
Output: 2

Example 2:

Input: [1,3,5,6], 2
Output: 1

**Code1:** Best

    public int searchInsert(int[] nums, int target) {
        return helper(nums, 0, nums.length-1, target);
    }
    
    public int helper(int[] nums, int start, int end, int target){
        
        while (start + 1 < end) {// start < end when breaks
            int mid = start + (end - start)/2;
            if (nums[mid] == target) return mid;
            
            if (nums[mid] < target)  start = mid;
            else end = mid;
        }
        if (target <= nums[start]) return start;
        else if (target <= nums[end]) {
            return end;
        } else return end+1; 
    }

**Code2:**

class Solution {

    public int searchInsert(int[] nums, int target) {
        return helper(nums, 0, nums.length-1, target);
    }
    
    public int helper(int[] nums, int start, int end, int target){
        
        while (start <= end) {
            int mid = start + (end - start)/2;
            if (nums[mid] == target) return mid;
            
            if (nums[mid] < target)  start = mid + 1;
            else end = mid - 1;
        }
        // start > end (end could be -1, start could be length)
        return start; // or end+1, cuz when the while breaks, start = end + 1
    }
}

**33. Search in Rotated Sorted Array** Medium

Suppose an array sorted in ascending order is rotated at some pivot unknown to you beforehand.

(i.e., [0,1,2,4,5,6,7] might become [4,5,6,7,0,1,2]).

You are given a target value to search. If found in the array return its index, otherwise return -1.

You may assume no duplicate exists in the array.

Your algorithm's runtime complexity must be in the order of O(log n).

Example 1:

Input: nums = [4,5,6,7,0,1,2], target = 0
Output: 4

Example 2:

Input: nums = [4,5,6,7,0,1,2], target = 3
Output: -1

**Approach 1**  Binary Search O(lg(n) O(1)

1- Find a rotation index rotation_index, i.e. index of the smallest element in the array. Binary search works just perfect here.

2- rotation_index splits array in two parts. Compare nums[0] and target to identify in which part one has to look for target.

3- Perform a binary search in the chosen part of the array.

**Code:**

class Solution {

    public int search(int[] nums, int target) {
        if (nums.length == 0) return -1;
        if (nums.length == 1) {
            return (nums[0] == target) ? 0 : -1;
        }
        
        int pivot = findPivot(0, nums.length-1, nums);
        int start = 0;
        int end = nums.length - 1;
        
        if (nums[pivot] == target) return pivot;
        
        // no rotation
        if (pivot == 0){
            return binarySearch(start, end, target, nums);
        }
        
        // compare the ORIGINAL number at the pivot 
        if (nums[0] > target){
            start = pivot;
        }
        else end = pivot;
        
        return binarySearch(start, end, target, nums);
        
    }
    
    public int findPivot(int start, int end, int[] nums){
        
        if (nums[start] < nums[end]) {// no rotation or rotate at 0
            return 0;
        }
        
        while (start <= end) {
            int pivot = (start + end) / 2;
            // when there are only two elements, the second one must be the pivot cuz we have 
            //ruled out the possibility that there is no rotation (pivot is at position 0) 
            //at the first line of code. so we actually will never hit the case where start = end.
            if (nums[pivot] > nums[pivot + 1])
                return pivot + 1; // not pivot!
            
            else {
                if (nums[pivot] < nums[start]) //pivot is at left part
                end = pivot - 1;
                else start = pivot + 1;    //pivot is at right part
            }
        }
        return 0;
    }


    
    public int binarySearch(int start, int end, int target, int[] nums){
        while (start <= end){
            int mid = (start + end)/2;
            if (nums[mid] == target) {
                return mid;
            }
            if (nums[mid] > target) {
                end = mid - 1;
            }
            else start = mid + 1;
        }
        return -1;
    }
}

**Approach 2**: One pass

Instead of two passes, all this could be done in one pass. 

1- Initiate start to be equal to 0, and end to be equal to n - 1.

2- Perform standard binary search. While start <= end:
 
   Take an index in the middle mid as a pivot.

   If nums[mid] == target, the job is done, return mid.

   Now there could be two situations:

      - Pivot element is larger than the first element in the array, i.e. the part of array from the first element to the pivot one is non-rotated.

        If the target is in that non-rotated part as well: go left: end = mid - 1.

        Otherwise: go right: start = mid + 1.

      - Pivot element is smaller than the first element of the array, i.e. the rotation index is somewhere between 0 and mid. That means that the part of array from the pivot element to the last one is non-rotated.

        If target is in that non-rotated part as well: go right: end = mid + 1.

        Otherwise: go left: start = mid - 1.

We're here because the target is not found. Return -1.

**Code:**

public int search(int[] nums, int target) {

    if (nums == null || nums.length == 0) return -1;
    int start = 0, end = nums.length - 1;
    while (start + 1 < end) {
      int mid = start + (end - start) / 2;
      if (nums[mid] == target) return mid;
      else if (nums[mid] > nums[start]) { // left part is unrotated
        if (target >= nums[start] && target < nums[mid]) end = mid-1;  // excluding mid cuz mid is checked already
        else start = mid + 1; // 4 5 6 7 8 1 2 3 (mid = 7, target = 8) || 4 5 6 7 8 1 2 3 (mid = 7, target = 2) -> 8 1 2 3
      }
      else {// right part is unrotated
        if (target <= nums[end] && target > nums[mid]) start = mid+1;
        else end = mid - 1;
      }
    }
    // only two elements left
    if (nums[start] == target) return start;
    if (nums[end] == target) return end;
    return -1;
}

**81. Search in Rotated Sorted Array II** Medium

Suppose an array sorted in ascending order is rotated at some pivot unknown to you beforehand.

(i.e., [0,0,1,2,2,5,6] might become [2,5,6,0,0,1,2]).

You are given a target value to search. If found in the array return true, otherwise return false.

Example 1:

Input: nums = [2,5,6,0,0,1,2], target = 0
Output: true
Example 2:

Input: nums = [2,5,6,0,0,1,2], target = 3
Output: false
Follow up:

This is a follow up problem to Search in Rotated Sorted Array, where nums may contain duplicates.
Would this affect the run-time complexity? How and why?

Run-time complexity is O(n) because in the worst case all the numbers are the same so we are cutting all elements one by one.

**Code:**

class Solution {

    // {1, 1, 1, 1, 3}, 3
    public boolean search(int[] nums, int target) {
        if (nums == null || nums.length == 0) return false;
        int left = 0, right = nums.length - 1;
        while (left + 1 < right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] == target)  return true;
            if (nums[mid] > nums[left]) {
                if (nums[left] <= target && nums[mid] >= target)  right = mid - 1;
                else left = mid + 1;                   
            } else if (nums[mid] < nums[left]) {
                if (nums[mid] <= target && nums[right] >= target) left = mid + 1;
                else right = mid - 1;
            } else { // 5 6 7 5 5 5 5 || 555555
                // cut left off cuz nums[left] = nums[mid] and nums[mid] was checked not = target 
                // so no need to check nums[left]
                left++;
            }
        }
        return nums[left] == target || nums[right] == target;
    }   
}


**153. Find Minimum in Rotated Sorted Array** Medium

Suppose an array sorted in ascending order is rotated at some pivot unknown to you beforehand.

(i.e.,  [0,1,2,4,5,6,7] might become  [4,5,6,7,0,1,2]).

Find the minimum element.

You may assume no duplicate exists in the array.

Example 1:

Input: [3,4,5,1,2] 
Output: 1
Example 2:

Input: [4,5,6,7,0,1,2]
Output: 0

**Code:**

class Solution {

    public int findMin(int[] nums) {
        
        if (nums.length == 0 || nums == null) return -1;
        if (nums.length == 1) return nums[0];
        int pivot = findPivot(nums, 0, nums.length-1);
        System.out.println(pivot + "");
        return nums[pivot];
    }
    
    public int findPivot(int[] nums, int start, int end) {
        // [4,5,1,2,3]
        // rule out the case where there is no rotation, 
        // otherwise cause indexOutOfBounds exception on (nums[mid] > nums[mid+1])
        if (nums[start] < nums[end]) return 0; 
        
        while (start + 1 < end) {
            int mid = start + (end - start)/2;
            if (nums[mid] > nums[mid+1]){
                return mid+1;
            }
            else {
                if (nums[mid] < nums[start]){ // pivot is in left part
                    end = mid; 
                    
                }
                // pivot is in left part 
                else start = mid; 
            }
        }
            
        if (nums[start] > nums[end]) return end;
        return 0;// no rotation
    }
    
}

**162. Find Peak Element** Medium

A peak element is an element that is greater than its neighbors.

Given an input array nums, where nums[i] ≠ nums[i+1], find a peak element and return its index.

The array may contain multiple peaks, in that case return the index to any one of the peaks is fine.

You may imagine that nums[-1] = nums[n] = -∞.

Example 1:

Input: nums = [1,2,3,1]
Output: 2
Explanation: 3 is a peak element and your function should return the index number 2.

Example 2:

Input: nums = [1,2,1,3,5,6,4]
Output: 1 or 5 
Explanation: Your function can return either index number 1 where the peak element is 2, 
             or index number 5 where the peak element is 6.

Note:

Your solution should be in logarithmic complexity.


**Approach1:**  Binary Search  O(lgn)

1- since the num[0] and nums[n] can be a peak too, so the peak of a descending array is its head and the peak of an ascending array is its end.

2- we find the mid point and see whether it's on a descending or ascending array by comparing nums[mid] to nums[mid+1]. 

3- if ascending (nums[mid+1] > nums[mid]), then peak must be on the right, else on the left.

**Code1:**

    public int findPeakElement(int[] nums) {
        
        if(nums == null || nums.length == 0) return -1;
        if (nums.length == 1) return 0;
        if (nums.length == 2) return (nums[1] > nums[0]) ? 1 : 0;
        
        int start = 0, end = nums.length-1;
        while (start + 1 < end){
            int mid =  start + (end-start)/2;
            if (nums[mid] > nums[mid+1]){ // on a descending array
                end = mid;
            }else start = mid;
        }
        // keep start and end
        return (nums[end] > nums[start]) ? end : start;
        
    }

**Code2:**

    public int findPeakElement(int[] nums) {
        
        return helper(nums, 0, nums.length-1);
        
    }
    
    public int helper(int[] nums, int start, int end){
        if (start == end) return start;
        
        int mid = (start + end)/2;
        if (nums[mid] > nums[mid+1]){
            return helper(nums, start, mid);
        }
        return helper(nums, mid+1, end);
    }

**Approach 2:** Linear Scan   O(n)

    public int findPeakElement(int[] nums) {

        for (int i = 0; i < nums.length - 1; i++) {
            if (nums[i] > nums[i + 1]) // only moves i when nums[i] < nums[i+1]
                return i;
        }
        return nums.length - 1;
    }

**374. Guess Number Higher or Lower** Easy

the Guess Game. The game is as follows:

I pick a number from 1 to n. You have to guess which number I picked.

Every time you guess wrong, I'll tell you whether the number is higher or lower.

You call a pre-defined API guess(int num) which returns 3 possible results (-1, 1, or 0):

-1 : My number is lower
 1 : My number is higher
 0 : Congrats! You got it!

Example :

Input: n = 10, pick = 6
Output: 6

**Code:**

    public int guessNumber(int n) {
        
        int l = 1;
        int r = n;
        while (l <= r) {
            int mid = l + (r - l)/2;
            if (guess(mid) == 0) return mid;
            if (guess(mid) < 0) {
                r = mid - 1;
            }
            else l = mid + 1;
        }
        return -1;
        
    }

**34. Find First and Last Position of Element in Sorted Array** Medium

Given an array of integers nums sorted in ascending order, find the starting and ending position of a given target value.

Your algorithm's runtime complexity must be in the order of O(log n).

If the target is not found in the array, return [-1, -1].

Example 1:

Input: nums = [5,7,7,8,8,10], target = 8
Output: [3,4]

Example 2:

Input: nums = [5,7,7,8,8,10], target = 6
Output: [-1,-1]

**Approach:** Binary Search

1- we run binary search twice, first time to find the start point, second time to find the right point

2- the start and end pointers move the same way as in normal binary search when nums[mid] > target or < target

3- when nums[mid] = target and we are to find the start point, we move the end pointer to mid because the start point cannot be on the right side of mid

4- when nums[mid] = target, and we r to find the end point, we move the start pointer to mid because the end point cannot be on the left side of mid.

**Code:**

    public int[] searchRange(int[] nums, int target) {

        int[] res = {-1, -1};
        if (nums == null || nums.length == 0) return res;
        int st_point = -1, end_point = -1;
        int start = 0, end = nums.length-1;
        
        // find the start point
        while (start + 1 < end) {
            int mid = start + (end - start)/2;
            if (nums[mid] >= target){
                end = mid;
            }
            else start = mid;
        }
        if (nums[start] == target) st_point = start;
        else if (nums[end] == target) st_point = end;
        if (st_point == -1) return res;
        
        start = 0;
        end = nums.length-1;
        // find the end point
        while (start+1 < end){
            int mid = start + (end - start)/2;
            if (nums[mid] <= target) {
                start = mid;
            }
            else end =  mid;
        }
        if (nums[end] == target) end_point = end;
        else if (nums[start] == target) end_point =  start;
        res[0] = st_point;
        res[1] = end_point;
        
        return res;
        
    }


**658. Find K Closest Elements** Medium https://www.youtube.com/watch?v=3ifFNvdfjyg
 sorted array, two integers k and x, find the k closest elements to x in the array. The result should also be sorted in ascending order. If there is a tie, the smaller elements are always preferred.

Example 1:
Input: [1,2,3,4,5], k=4, x=3 
Output: [1,2,3,4]  (1 < 5 so 1 is preferred)
Example 2:
Input: [1,2,3,4,5], k=4, x=-1
Output: [1,2,3,4]
Note:
The value k is positive and will always be smaller than the length of the sorted array.
Length of the given array is positive and will not exceed 104
Absolute value of elements in the array and x will not exceed 104

**Approach1** sorting
- sort in the order of (Math.abs(arr[i]-x)) - O(nlogn)

**Approach2** Binary Search

0......M......len-1
Max of leftbound = (len-1) - k + 1 = len - k: when the far-right k elements are the closet ones
0......M......len-k

**Code:**

class Solution {
    public List<Integer> findClosestElements(int[] arr, int k, int x) {
        
        List<Integer> res = new LinkedList<>();
        // find the left bound between this range
        int begin = 0, end = arr.length-k; 
        while (begin < end){
            int mid = begin + (end-begin)/2;
            if (x > arr[mid]) {
                // 0.....M...|...M+k...len-k  create a range of [M, M+k]
                if (x - arr[mid] > arr[mid+k] - x){ // left bound must be on the right of mid
                    begin = mid +1;
                }
                else { // left bound must be on the left of mid
                    end = mid; // when x - arr[mid] = arr[mid+k] - x, smaller is preferred so end = mid
                }
            }
            else {// left bound must be on the left of mid
                end = mid;
            }
        }
        // index is the left bound
        int index = begin;
        
        while (k !=0) {
            res.add(arr[index++]);
            k--;
        }
        return res;
    }
}

**410. Split Array Largest Sum** Hard  https://www.youtube.com/watch?v=_k-Jb4b7b_0&t=911s

Given an array which consists of non-negative integers and an integer m, you can split the array into m non-empty continuous subarrays. Write an algorithm to minimize the largest sum among these m subarrays.

Note:
If n is the length of array, assume the following constraints are satisfied:

1 ≤ n ≤ 1000
1 ≤ m ≤ min(50, n)

Examples:

Input:
nums = [7,2,5,10,8]
m = 2

Output:
18

Explanation:
There are four ways to split nums into two subarrays.
The best way is to split it into [7,2,5] and [10,8],
where the largest sum among the two subarrays is only 18.

**Code:**

class Solution {
    
    // since we need the largest portion to be as small as possible, so we try to split the array evenly
    // the lower bound of max portion is the max number in the array(if m = size of array), the upper bound is sum of array(if m = 1)
    // given a candidate C, if each portion cannot exceed C, how many groups(k) we can get? 
    // why it cannot exceed C (<=C) but not just exceeds C? cuz we are looking for the minimum, so we give it an upper bound and try to minimize the upperbound
    // case1: if k > m, it means C is too small, we move the lower bound -> return false
    // case2: if k < m, it means C is too large, we move the upper bound -> return true
    // case3: if k = m, we try to find a smaller valid C, we move the upper bound  -> return true
    // e.g. [10,12,10|12,12,9|10,12,10] -> a valid C = 25, but it can be even smaller which is 23, 24

    public int splitArray(int[] nums, int m) {
        
        int sum = 0, max = Integer.MIN_VALUE;
        for (int i : nums){
            sum += i;
            max = Math.max(max, i);
        }
        
        int lo = max, hi = sum;
        while (lo < hi){
            int mid = lo + (hi-lo)/2;
            if (canDivide(nums, mid, m)){ // case2 or case3
                hi = mid; // it's mid not mid-1 cuz canDevide include case3(C is valid), so mid can be the final result
            }
            else lo = mid + 1; // case1
        }
        
        return lo;
    }
    
    private boolean canDivide(int[] nums, int val, int m){//divide into as fewer groups as possible

        int sum = 0, count = 1; // count starts as 1 cuz we increase count only when encounter a new portion. if start as 0, the last portion will not be counted because no new portion follows it. Another way to think is that when we increment count, we are counting the current portion not the previous portion, and originally the first number is the first portion by itself 
        
        for (int i : nums){
            if (sum + i > val){
                count++; // i is the start of a new portion
                sum = 0;
                if (count > m) {
                    return false; 
                }
            }
            sum += i;
        }
        return true; //no need to check if count < m or count = m, cause in both cases we need to lower the upperbound
    }
}

**1231. Divide Chocolate** Hard https://www.youtube.com/watch?v=AtewfTorv0g

You have one chocolate bar that consists of some chunks. Each chunk has its own sweetness given by the array sweetness.

You want to share the chocolate with your K friends so you start cutting the chocolate bar into K+1 pieces using K cuts, each piece consists of some consecutive chunks.

Being generous, you will eat the piece with the minimum total sweetness and give the other pieces to your friends.

Find the maximum total sweetness of the piece you can get by cutting the chocolate bar optimally.


Example 1:

Input: sweetness = [1,2,3,4,5,6,7,8,9], K = 5
Output: 6
Explanation: You can divide the chocolate to [1,2,3], [4,5], [6], [7], [8], [9]
Example 2:

Input: sweetness = [5,6,7,8,9,1,2,3,4], K = 8
Output: 1
Explanation: There is only one way to cut the bar into 9 pieces.
Example 3:

Input: sweetness = [1,2,2,1,2,2,1,2,2], K = 2
Output: 5
Explanation: You can divide the chocolate to [1,2,2], [1,2,2], [1,2,2]

**Code:**

class Solution {
    public int maximizeSweetness(int[] sweetness, int K) {

    // since we need the smallest portion to be as large as possible, so we try to split the array evenly
    // the lower bound of min portion is the min number in the array(if k = size of array), the upper bound is sum of array(if k = 1)
    // given a candidate C, if each portion can just exceed C, how many groups(n) we can get? 
    // why it equals or just exceeds C (>=C) instead of cannot exceed C? cuz we are looking for the max, so we give it a lower bound and try to maximize the lower bound
    // case1: if n > m, it means C is too small, we move the lower bound -> return true
    // case2: if n = m, we try to find a larger valid C, we move the lower bound -> return true
    // case3: if n < m, it means C is too large, we move the upper bound -> return false
        
        int sum = 0, min = Integer.MAX_VALUE;
        
        for (int i : sweetness){
            sum += i;
            min = Math.min(min, i);
        }
        
        int lo = min;
        int hi = sum;
        while (lo < hi){
            // +1 for the case like: lo = 3, hi = 4, since we need the maximum so we make the mid = hi instead of =lo 
            int mid = lo + (hi - lo + 1)/2; 
            
            if (canDivide(sweetness, mid, K)){ 
                lo = mid;
            }
            else hi = mid - 1;
        }
        
        return lo;
    
    }
    private boolean canDivide(int[] nums, int val, int m){// divide into as more groups as possible
        int sum = 0, count = 0;
        for (int i : nums){
            sum += i; 
            if (sum >= val){ // equal or just exceeds C
                count++; // i is the end of current portion
                sum = 0;
            }
        }
        
        return count >= m+1; // there are m+1 pieces
    }

}

