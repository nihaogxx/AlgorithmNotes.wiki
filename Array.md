27. Remove Element
Given an array nums and a value val, remove all instances of that value in-place and return the new length.
Do not allocate extra space for another array, you must do this by modifying the input array in-place with O(1) extra memory.
**The order of elements can be changed**. It doesn't matter what you leave beyond the new length.

1. two pointers: from start and from end
2. if isVal: swap start and end (not actually swap cuz **It doesn't matter what you leave beyond the new length**), then length--
3. if !isVal: start++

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


26. Remove Duplicates from **Sorted** Array
Given a sorted array nums, remove the duplicates in-place such that each element appear only once and return the new length.
Do not allocate extra space for another array, you must do this by modifying the input array **in-place** (cannot use hashtable) with O(1) extra memory.



public int removeDuplicates(int[] nums) {
               
            if(nums.length == 1) {
                
                return 1;
            }
            
            int len = 1;
            
            for (int i = 1; i < nums.length; i++) {
                
                if (nums[i] != nums[i-1]) {
                    
                    nums[len] = nums[i];
                    len++;
                }
                     
            }
            
            return len;
    }










