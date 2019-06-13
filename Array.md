**27**. Remove Element

Given an array nums and a value val, remove all instances of that value in-place and return the new length.

Do not allocate extra space for another array, you must do this by modifying the input array in-place with O(1) extra memory.

**The order of elements can be changed**. It doesn't matter what you leave beyond the new length.

**Method**:

1- two pointers: from start and from end.

2- if isVal: swap start and end (not actually swap cuz **It doesn't matter what you leave beyond the new length**), then length--.

3- if !isVal: start++.

**Code**:

    public int removeElement(int[] nums, int val) {
        int leng = nums.length;
        int i = 0;


        while (i < leng  && leng > 0){

            if (nums[i] == val) {

                nums[i] = nums[leng-1]; // no need to actually swap
   
                leng--;
    
            } else {

                i++;
            }

        }

        return  leng;
    }


**26**. Remove Duplicates from **Sorted** Array

Given a sorted array nums, remove the duplicates in-place such that each element appear only once and return the new length.

Do not allocate extra space for another array, you must do this by modifying the input array **in-place** (cannot use hashtable) with O(1) extra memory.

**Method**:

0      len-1   i-1 i
2, 4, 8, 9, |xxx|  |

1- assume nums[0~i-1] is already solved

2- pointer len-1 keeps track of sorted array without duplicates

3- now insert i: if nums[i] == nums[len-1], insert i after nums[len-1] & increment len; else keep it at the end

**Code**:

public int removeDuplicates(int[] nums) {
               
            if(nums.length == 1) {
                
                return 1;
            }
            
            int len = 1;
            
            for (int i = 1; i < nums.length; i++) {
                
                if (nums[i] != nums[len-1]) {
                    
                    nums[len] = nums[i];
                    len++;
                }
                     
            }
            
            return len;
    }

**80**.Remove Duplicates from Sorted Array II

Given a sorted array nums, remove the duplicates in-place such that duplicates appeared at most twice and return the new length.

Do not allocate extra space for another array, you must do this by modifying the input array in-place with O(1) extra memory.

**Method**:
similar to above, but compare nums[i] to nums[len-2] instead of nums[len-1]

**Code**:

public int removeDuplicates(int[] nums) {
        
        //base case
        if (nums.length <= 2) {
            return nums.length;
        }
        
        //general case
        int len = 2;
        
        for (int i = 2; i < nums.length; i++) {
            
            if (nums[i] != nums[len-2]) {
                
                nums[len] = nums[i];
                len++;
            }
        }
        
        return len;
    }






