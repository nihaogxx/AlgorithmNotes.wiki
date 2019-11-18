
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
        while(start < end){ // cannot = here, may lead to ETL when start overflows, start always = end 
            int mid = start + (end - start) / 2; // (start + end)/2 may lead to int overflow, e.g. start = end = 2147483647
            
            if (!isBadVersion(mid)){
                start = mid + 1; // may overflow here, but doesnt matter cuz if start overflows then start = end = max, will break next round.
            }
            else { // isBadVersion(mid)
                end = mid;
            }
        }
        // start = end. return -1 when there is no bad version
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

**Code:**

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
            //ruled out the possibility that there is no rotation (pivot is at the first position) 
            //at the first line of code. so we actually will never hit the case where start = end.
            if (nums[pivot] > nums[pivot + 1])
                return pivot + 1;
            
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

    int start = 0, end = nums.length - 1;
    while (start <= end) {
      int mid = start + (end - start) / 2;
      if (nums[mid] == target) return mid;
      else if (nums[mid] >= nums[start]) { // left part is unrotated
        if (target >= nums[start] && target < nums[mid]) end = mid - 1; 
        else start = mid + 1;
      }
      else {// right part is unrotated
        if (target <= nums[end] && target > nums[mid]) start = mid + 1;
        else end = mid - 1;
      }
    }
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
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] == target)  return true;
            if (nums[mid] > nums[left]) {
                if (nums[left] <= target && nums[mid] > target)  right = mid - 1;
                else left = mid + 1;                   
            } else if (nums[mid] < nums[left]) {
                if (nums[mid] < target && nums[right] >= target) left = mid + 1;
                else right = mid - 1;
            } else { 
                // cut left off cuz nums[left] = nums[mid] and nums[mid] was checked not = taget 
                // so no need to check nums[left]
                left++;
            }
        }
        return false;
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
        
        while (start <= end) {
            int mid = start + (end - start)/2;
            if (nums[mid] > nums[mid+1]){
                return mid+1;
            }
            else {
                if (nums[mid] < nums[start]){ // pivot is in left part
                    end = mid - 1; 
                    
                }
                //when end - start = 1, then mid = start, and nums[mid] = nums[start], we handle it same way we handle (nums[mid] > nums[start])
                // pivot is in left part 
                else start = mid + 1; 
            }
        }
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

2- we find the mid point and see weather it's on a descending or ascending array by comparing nums[mid] to nums[mid+1]. 

3- if ascending (nums[mid+1] > nums[mid]), then peak must be on the right, else on the left.

**Code:**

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
            if (nums[i] > nums[i + 1])
                return i;
        }
        return nums.length - 1;
    }