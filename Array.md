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

**277**. Find Celebrity

In a party of N people, only one person is known to everyone. Such a person may be present in the party, if yes, (s)he doesn’t know anyone in the party. We can only ask questions like “does A know B? “. Find the stranger (celebrity) in minimum number of questions. 

We measure the complexity in terms of calls made to knows(a, b).

**Method**:

In-Place (2n):

1- initialize int res to store result

2- traverse i = 0 ~ n, if res knows i, then res cannot be celebrity, res = i. otherwise do nothing (if a knows b then a cannot be celebrity)

3- check if the final res is celebrity by traversing from 0 ~ n again

Extra Space (3n: push all elements use n time):

push everyone into a stack and pop the top two and compare, keep the remainder. repeat till there is only one in the stack, and do 3- 

Divide & Conquer O(nlg(n)):

use array

**Code**:

static int MATRIX[][] = { { 0, 0, 1, 0 },
                            { 0, 0, 1, 0 },
                            { 0, 0, 0, 0 },
                            { 0, 0, 1, 0 } };

  // Returns true if a knows b, false otherwise

  static boolean knows(int a, int b)
  {

      boolean res = (MATRIX[a][b] == 1);
      return res;

  }

public int findCelebrity(int n) {

    if (n == 1) {

      return 0;
    }

    int res = -1;

    for (int i = 0; i < n; i++) {

      if (res == -1) {

        res = i;

      }

      else {

        if (knows(res, i)) {

        res = i;

      }

    }

    for (int j = 0; j < n; j++){

      if (j != res && (!knows(j, res) || knows(res, j))) {

        return -1;
      }
    }

    return res;

  }



Given an array, rotate the array to the right by k steps, where k is non-negative.

Example 1:

Input: [1,2,3,4,5,6,7] and k = 3

Output: [5,6,7,1,2,3,4]

**Method 1** Brute Force [Time Limit Exceeded] O(nk); O(1)

rotate all the elements of the array in k steps by rotating the elements by 1 unit in each step.

**Code**:

    public void rotate(int[] nums, int k) {

        int temp, previous;

        for (int i = 0; i < k; i++) {

            previous = nums[nums.length - 1];

            for (int j = 0; j < nums.length; j++) {

                temp = nums[j];

                nums[j] = previous;

                previous = temp;
            }
        }
    }

**Method 2** Extra Array or Stack O(n); O(n)

**Code**:

public void rotate(int[] nums, int k) {

        int[] a = new int[nums.length];

        for (int i = 0; i < nums.length; i++) {

            a[**(i + k) % nums.length**] = nums[i];

        }

        for (int i = 0; i < nums.length; i++) {

            nums[i] = a[i];
        }
    }

**Method 3**

1- reverse all elements of the array
2- reverse first k elements
3- reverse the rest n-k elements

**Code**:

public void rotate(int[] nums, int k) {
    
        **k = k % nums.length;**  // in case k > length
        
        reverse(nums, 0, nums.length - 1);
        
        reverse(nums, 0, k-1);
        
        reverse(nums, k, nums.length - 1);    
        
    }
    
    public void reverse(int[] nums, int start, int end) {
        
        while (start < nums.length && end >= 0 && start < end) {
            
            int temp = nums[start];

            nums[start] = nums[end];

            nums[end] = temp;

            start++;

            end--;
        }
        
    }


**41. First Missing Positive**

Given an unsorted integer array, find the smallest missing positive integer.

Example 1:

Input: [1,2,0]

Output: 3

Example 2:

Input: [3,4,-1,1]

Output: 2

Example 3:

Input: [7,8,9,11,12]

Output: 1

Note:

Your algorithm should run in O(n) time and uses constant extra space. **[haven't found a good solution for O(1) space]**

**Method**:

1- initialize int res to 1, cuz the smallest value of a positive integer is 1. (not 0; cf. non-negative integer)

2- use a hash set to store existing positive integers.

3- traverse the array, if the current node is positive, and has not appeared before (not in the hash set), then add it to the hash set. if the current node **is equal to res, then increment res by 1**

4- after traversing the array, check if the value of res has already appeared in the array (in the hash set), if so increment res by 1 and repeat this step till it's not contained in the set.

5- return res

I first assumed the array is sorted and containing no non-positive integers, and came up with the algorithm.

Then I try to apply that algorithm to the original array with some adjustment and more if conditions. 

At first I forgot about the case such as "5, 9, 3, 2, 1" where I did nothing on the first 4 elements and increment res by 1 at the end, thus I got 2. However, 2 is already in the array, so I should check the hash set.


**Code**:

public int firstMissingPositive(int[] nums) {
        
        int res = 1;   // set to smallest positive value
        HashSet<Integer> table = new HashSet<>();
        
        for (int i = 0; i < nums.length; i++) {
            
             if (nums[i] > 0 && !table.contains(nums[i])) {

                table.add(nums[i]);   // add positive numbers only

                if (res == nums[i]) {  

                    res++;
          
                }
             }
            
        }
        
        while (table.contains(res)) {
            
            res++;
        }
        
        return res;
        
    }









