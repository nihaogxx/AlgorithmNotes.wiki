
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
      else if (nums[mid] >= nums[start]) {
        if (target >= nums[start] && target < nums[mid]) end = mid - 1;
        else start = mid + 1;
      }
      else {
        if (target <= nums[end] && target > nums[mid]) start = mid + 1;
        else end = mid - 1;
      }
    }
    return -1;
  }