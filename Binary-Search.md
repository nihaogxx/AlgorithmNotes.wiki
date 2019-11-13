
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