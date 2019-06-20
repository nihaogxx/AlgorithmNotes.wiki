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

**299. Bulls and Cows** 

You are playing the following Bulls and Cows game with your friend: You write down a number and ask your friend to guess what the number is. Each time your friend makes a guess, you provide a hint that indicates how many digits in said guess match your secret number exactly in both digit and position (called "bulls") and how many digits match the secret number but locate in the wrong position (called "cows"). Your friend will use successive guesses and hints to eventually derive the secret number.

Write a function to return a hint according to the secret number and friend's guess, use A to indicate the bulls and B to indicate the cows. 

Please note that both secret number and friend's guess may contain duplicate digits. You may assume that the secret number and your friend's guess only contain digits, and their lengths are always equal.

Example 1:

Input: secret = "1807", guess = "7810"

Output: "1A3B"

Explanation: 1 bull and 3 cows. The bull is 8, the cows are 0, 1 and 7.

Example 2:

Input: secret = "1123", guess = "0111"

Output: "1A1B"

Explanation: The 1st 1 in friend's guess is a bull, the 2nd or 3rd 1 is a cow.

**Method:**

1- use an int[10] to track the appearance(count) of integer 0 - 9

2- traverse the two strings together position by position. if we get same values on the same position, bull++

3- If we get different values, then we record its appearance in the array: if an int appear in the secret string, increment its count by one in the tracker array, if in the guess string then decrement by one

4- before editing the array by incrementing/decrementing their counts, we check if the number already appears in the opposite string. if a number in secret string has a negative count in the array, that means it is in the guess string too, so cow++, and vise versa.

*5- At first I marked all the numbers in secret string as 1, and guess string -1, then count the cows at the end. However, that will result duplicate cows (e.g. 1123 & 0111: the last '1' in second string will also have a negative count in the array and result in the increment of cows). By increment/decrement the count, the value will be reset to 0 if the number appears in the secret string as many times as in the second string.


**Code:**

public String getHint(String secret, String guess) {
        
        int a = 0;
        int b = 0; 
        int[] count = new int[10]; // 0 ~ 9
        
        for (int i = 0; i < secret.length(); i++) {
            
            if (secret.charAt(i) == guess.charAt(i)) {
                
                a++; // bulls
            }
            
            else {
                
                if (count[secret.charAt(i) - '0'] < 0) b++; // update cows before editing array
            
                if (count[guess.charAt(i) - '0'] >0) b++;
                
                count[secret.charAt(i) - '0']++; // editing array. value reset to 0 if the number appears same times in two strings.
                
                count[guess.charAt(i) - '0']--;

            }
        }
        
        return a + "A" + b + "B";
        
    }


**134. Gas Station**

There are N gas stations along a circular route, where the amount of gas at station i is gas[i].

You have a car with an unlimited gas tank and it costs cost[i] of gas to travel from station i to its next station (i+1). You begin the journey with an empty tank at one of the gas stations.

Return the starting gas station's index if you can travel around the circuit once in the clockwise direction, otherwise return -1.

Note:

If there exists a solution, it is guaranteed to be unique.

Both input arrays are non-empty and have the same length.

Each element in the input arrays is a non-negative integer.

Example 1:

Input: 

gas  = [1,2,3,4,5]

cost = [3,4,5,1,2]

Output: 3

Explanation:
Start at station 3 (index 3) and fill up with 4 unit of gas. Your tank = 0 + 4 = 4

Travel to station 4. Your tank = 4 - 1 + 5 = 8

Travel to station 0. Your tank = 8 - 2 + 1 = 7

Travel to station 1. Your tank = 7 - 3 + 2 = 6

Travel to station 2. Your tank = 6 - 4 + 3 = 5

Travel to station 3. The cost is 5. Your gas is just enough to travel back to station 3.

Therefore, return 3 as the starting index.

**Method:**

1- int start records the starting index from 0

2- int tank records the current amount of left gas from the starting point

3- int sum records the total amount of left gas after the entire journey. **If final sum >=0, there is a solution**

**4-** to decide the start point, not check if gas[i]-cost[i] ?< 0, but check if tank < 0. If the left gas since current start point(tank) drops below 0 at the current node, then the left gas since (start+1/../current-1) must < 0, so start+1/.../current cannot be starting point, then we move to current+1 and reset tank to 0

5- after traversing the array, if sum < 0, then there's no answer, otherwise return start

**Code:**

public int canCompleteCircuit(int[] gas, int[] cost) {
        
        int start = 0;
        int tank = 0;
        int sum = 0;
        
        
        for (int i = 0; i < gas.length; i++) {
            
            sum += gas[i] - cost[i];
            
            tank += gas[i] - cost[i];
            
            if (tank < 0) { // instead of comparing gas[i] & cost[i] 
                
                start = i + 1;
                tank = 0; 
            }
        }
        
        if (sum < 0){ // if i goes out of bounds, then gas[i] is always < cost[i], sum must be < 0
            
            return -1;
        } 
        
        return start;
    
    }

**118. Pascal's Triangle**

Given a non-negative integer numRows, generate the first numRows of Pascal's triangle.

Example:

Input: 5
Output:
[
     [1],
    [1,1],
   [1,2,1],
  [1,3,3,1],
 [1,4,6,4,1]
]

**Method 1 Recursion [StackOverFlowError]**

**Method 2** Iteration

1- for each row, the first and last number is 1. for the rest numbers: currentRow(i) = previousRow(i-1) + previousRow(i)

**Code:**

public List<List<Integer>> generate(int numRows) {
        
        List<List<Integer>> list = new ArrayList<List<Integer>>();
        
        List<Integer> firstRow = new ArrayList<Integer>();
        
        if (numRows == 0) {
            
            return list; 
                
        }
        
        firstRow.add(1);
        
        list.add(firstRow);
    
        for (int i = 1; i < numRows; i++) {
            
            List<Integer> currentRow = new ArrayList<Integer>(i+1);
            
            for (int j = 0; j <= i; j++) {
                
                if (j == 0 || j == i) {
                    
                    currentRow.add(1);
                }
                
                else {
                    
                    int x = list.get(i-1).get(j) + list.get(i-1).get(j-1);
                    
                    currentRow.add(x);
                }
            }
            
            list.add(currentRow);
            
        }
        
        return list;
        
    }

**274. H-Index**

Given an array of citations (each citation is a non-negative integer) of a researcher, write a function to compute the researcher's h-index.

According to the definition of h-index on Wikipedia: "A scientist has index h if h of his/her N papers have at least h citations each, and the other **N − h papers have no more than h** citations each."

Example:

Input: citations = [3,0,6,1,5]

Output: 3 

Explanation: [3,0,6,1,5] means the researcher has 5 papers in total and each of them had 
             received 3, 0, 6, 1, 5 citations respectively. 
             Since the researcher has 3 papers with at least 3 citations each and the remaining 
             two with no more than 3 citations each, her h-index is 3.

Note: If there are several possible values for h, the maximum one is taken as the h-index.

**Method 1:** O(nlg n) time, O(1) space

1- sort the array so that nodes are in ascending order. Thus all the nodes that are <= h are on the left, and those >= h are on the right.

2- assume we are inserting node i, and we already know the previous h (h for the first i-1 nodes). 

3- when inserting i, compare node i with the smallest number of those >= h (the one on the far left since it's sorted). and since there must be h numbers >= h, so the index of the smallest number is i-h.

4- if the smallest number > h, then we can safely increment h by 1 with the smallest number remaining >= h. Otherwise if the smallest number = h, the smallest number will fall short of h if we increment h by 1, thus, we should not change h.

**Code:**

public int hIndex(int[] citations) {
        
        // sort citations
        Arrays.sort(citations);
    
        int h = 0;
        
        for (int i = 0; i < citations.length; i++) {
            
            if (citations[i-h] > h ) h++;
            
        }
    
        return h;
        
    }

**Method 2 Bucket Sort, Hashing. Time: O(n), Space: O(n)**

1- since h cannot be greater than the length of the array (n), so we define a bucket of size (n+1).

2- traverse the array, if citation <= n, we throw it in bucket[citation]; otherwise we throw it in bucket[n]. Thus, in bucket[n], we store the number of papers having at least n citations. in each other bucket i, we store the number of papers having exactly i citations.

3- count from bucket[n] backward, add up the numbers in the buckets, and the count indicates how many papers having at least i citations. if count >= i, that means there are _count_ papers having at least i citation. then i is the h index. （since N-h papers will have NO MORE than h citations, so if count>i, we can just see the (count-i) papers are among those N-h papers)

**Code:**

public int hIndex(int[] citations) {
        int len = citations.length;
        int[] bucket = new int[len + 1];
        for (int i : citations) {
            if (i > len) bucket[len]++;
            else bucket[i]++;
        }
        int count = 0;
        for (int i = l; i >= 0; i--) {
            count += bucket[i];
            if (count >= i) return i;
        }
        return 0;
    }

**275. H-Index II Sorted Array. O(lgn) Time**

1- binary search. find the middle index mid, if n/2 > arr[mid], divide the right half again; if n/2 < arr[mid], divide the left half; if n/2 = arr[mid], return mid.

**Code:**

public int hIndex(int[] citations) {    
    
        int len = citations.length;
        
        if (len == 0) return 0;
        
        int start = 0;
        int end = len -1;
        
        while (start <= end) {
            
            int mid = (end + start)/2;
        
            if ((len - mid) > citations[mid]) {
            
                start = mid + 1;
                
            } else if ((len - mid) < citations[mid]){
                
                end = mid - 1;
    
            } else return len - mid;   
        }
        
        return len - start; // not understanding this line
    }




