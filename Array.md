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

**243. Shortest Word Distance**

Given a list of words and two words word1 and word2, return the shortest distance between these two words in the list.

For example, Assume that words = ["practice", "makes", "perfect", "coding", "makes"].

Given word1 = "coding", word2 = "practice", return 3. Given word1 = "makes", word2 = "coding", return 1.

Note

You may assume that word1 does not equal to word2, and word1 and word2 are both in the list.

**Code:**

public static int shortestWordDistance(String[] words, String word1, String word2) {

    int i = -1, j = -1;
    int min = Integer.MAX_VALUE;

    for (int x = 0; x < words.length; x++) {

      if (words[x].equals(word1)) {

        i = x;
      }

      if (words[x].equals(word2)) {

        j = x;
      }

      if ((i != -1) && (j != -1)) {

        min = Math.min(min, Math.abs(i-j));

      }

      return min;

    }

  }

**244. Shortest Word Distance II**

This is a follow up of Shortest Word Distance. The only difference is now you are given the list of words and your method will be called repeatedly many times with different parameters. How would you optimize it?

Design a class which receives a list of words in the constructor, and implements a method that takes two words word1 and word2 and return the shortest distance between these two words in the list.

**Method:**

1- use HashMap<String, List<Integer>> to store the indexes of each number. 

2- use merge sort to compare 2 List<Integer> and find the min distance.

**Code:**

Class WordDistanceII {
     
     HashMap<String, List<Integer>> map = new HashMap<Integer, List<Integer>>();

     public WordDistanceII(String[] arr) {

          for (int i = 0; i < arr.length; i++){

               String string = arr[i];

               if (map.containsKey(string) {

                    List<Integer> list = map.get(string);

                    list.add(i);

               } else {

                    List<Integer> list = new List<Integer>();

                    list.add(i);

                    map.put(string, list);

               }

          }         
          
     }

     public int minDistance(String w1, String w2) {

          List<String, List<Integer>> list1 = map.get(w1);

          List<String, List<Integer>> list2 = map.get(w2);

          int min = Math.MIN_VALUE;

          int i = 0, j = 0;

          while (i < list1.size() && j < list2.size()) {

               int index1 = list1.get(i);

               int index2 = list2.get(j);

               min = Math.min(min, Math.abs(index1, index2));

               if (index1 < index2) i++;

               else j++;

          }

          return min;

     }

}


**245. Shortest Word Distance III**

This is a follow up of Shortest Word Distance. The only difference is now **word1 could be the same as word2**.

Given a list of words and two words word1 and word2, return the shortest distance between these two words in the list.

word1 and word2 may be the same and they represent two individual words in the list.

For example, Assume that words = ["practice", "makes", "perfect", "coding", "makes"].

Given word1 = “makes”, word2 = “coding”, return 1. Given word1 = “makes”, word2 = “makes”, return 3.

Note: You may assume word1 and word2 are both in the list.

**Code:**

public static int shortestWordDistanceIII(String[] words, String word1, String word2) {


    int i = -1, j = -1;
    int min = Integer.MAX_VALUE;

    for (int x = 0; x < words.length; x++) {


      if (word1.equals(word2)){

        if (i < j)  i = x;

        else j = x;

      }

      else { // same as 243.

        if (words[x].equals(word1))   i = x;

        if (words[x].equals(word2))   j = x;

      }

        if ((i != -1) && (j != -1))   min = Math.min(min, Math.abs(i - j));



    }

    return min;

  }


**217. Contains Duplicate**

Method1: sort  O(nlgn) Time; O(1) Space

Method2: HashSet  O(n) Time; O(n) Space

**Code:**

public boolean containsDuplicate(int[] nums) {
        
        HashSet<Integer> set = new HashSet<Integer>();
        
        for (int i  = 0; i < nums.length; i++) {
            
            if (!set.contains(nums[i])) {
                
                set.add(nums[i]);
                
            } else return true;
            
        }
        
        return false;
        
    }

****219.Contains Duplicate II****

Given an array of integers and an integer k, find out whether there are two distinct indices i and j in the array such that nums[i] = nums[j] and the absolute difference between i and j is at most k.

Example 1:

Input: nums = [1,2,3,1], k = 3
Output: true

**Code:**

**Method**: O(n) Time; O(n) Space

1- traverse the array, use hash map to store the index of the latest appearance of each number. 

2- if map contains the current number, then check the current index with this number's latest appearance, if <=k, then return. Otherwise, update its latest appearance with the current index.

public boolean containsNearbyDuplicate(int[] nums, int k) {
        
        HashMap<Integer, Integer> map = new HashMap<Integer, Integer>();
        
        for (int i  = 0; i < nums.length; i++) {
            
            if (map.containsKey(nums[i])) {
                
                int preIndex = map.get(nums[i]);
                
                if ((i-preIndex) <= k) return true;
                
                map.put(nums[i], i);
                
            }
            
            else map.put(nums[i], i);
        }
        
        return false;
        
    }

**220.Contains Duplicate III**

Given an array of integers, find out whether there are two distinct indices i and j in the array such that the absolute difference between nums[i] and nums[j] is at most t and the absolute difference between i and j is at most k.

**Method1: O(n*k) Time** [NOT FAVORABLE]

**Code: **

public boolean containsNearbyAlmostDuplicate(int[] nums, int k, int t) {
        
        if (t == 0) {//If t == 0, it's like "Contains Duplicate II" O(n) time.
        
            HashSet<Integer> window = new HashSet<Integer>();
        
            for (int i = 0; i < nums.length; i++) {
            
                if (i > k)  window.remove(nums[i-k-1]);

                int currNum = nums[i];
                if (window.contains(currNum)) //Collision
                    return true; 

                //If we're here, there was no collision
                window.add(currNum);
            }

            return false;
        }
        else { //Otherwise, we iterate over our window each time - checking if it maches. O(n * k) time.
        
            HashSet<Integer> window = new HashSet<Integer>();

            for (int i = 0; i < nums.length; i++)
            {
                if (i > k) window.**remove**(nums[i-k-1]);

                **long** currNum = nums[i];

                for (long windowNum : window)
                {
                    boolean wasCollision = Math.abs(windowNum - currNum) <= t;
                    if (wasCollision)
                        return true;
                }

                //If we're here, there was no collision
                window.add((int)currNum);
            }

            return false;
        }
        
    }

**Method2: TreeSet**  O(n)Time, O(n)Space

1- traverse the array, if i > k, remove the element whose position is (k+1) away from i, so that there are only k+1 numbers in the set, and each number's index is between i-k and i.

2- get the largest number <= current number and smallest number <= current number, check the abs diff btw greatest/smallest and the current number. if diff <= t, return true

3- if both the diffs > t, add the current number to tree set. continue with the loop.

**Code:**

public boolean containsNearbyAlmostDuplicate(int[] nums, int k, int t) {
        int n=nums.length;

        TreeSet<Integer> orderedMap=new TreeSet(); // self-balancing sorted set 

        for(int i=0;i<n;i++){

            if(i>k) orderedMap.remove(nums[i-k-1]); // there r always k+1 numbers in the set, and each number's 
                                                       index is between i-k and i.

            Integer floor=orderedMap.floor(nums[i]); // the greatest number <= nums[i]

            Integer ceil=orderedMap.ceiling(nums[i]); // the smallest number >= nums[i]

            if(floor!=null && (long)nums[i]-(long)floor <= t) return true;

            if(ceil!=null && (long)ceil-(long)nums[i] <= t) return true;

            orderedMap.add(nums[i]); // add at the end, before comparisons. 
        }
        return false;
    }


**55. Jump Game**

Given an array of non-negative integers, you are initially positioned at the first index of the array.

Each element in the array represents your maximum jump length at that position.

Determine if you are able to reach the last index.

Example 1:

Input: [2,3,1,1,4]
Output: true
Explanation: Jump 1 step from index 0 to 1, then 3 steps to the last index.

**Method: O(n) Time O(1) Space**

1- traverse the array. use int index to record the furthest position currently reached.

2- if index < the furthest position the current index can reach (i + nums[i]), then update index to (i + nums[i])

3- when index hit the last position or go beyond it, return true

4- if index == the current position i, which means the furthest position reached is the current position, then we need more steps to move on, but if nums[i] == 0, then we have no more steps to move, so return false. Here no need to consider the case where we are at the last position already, because 3- will return in that case.

**Code:**

public boolean canJump(int[] nums) {
        
        if(nums.length == 1) return true;
        
        int index = 0;
        
        for (int i = 0; i < nums.length; i++) {
            
            if (index < i + nums[i]) {
                
                index = i + nums[i];
            }
            
            if (index >= nums.length - 1) return true;
            
            if (index == i && nums[index] == 0) return false;
            
        }
        
        return false;
    }   


**45. Jump Game II**

Given an array of non-negative integers, you are initially positioned at the first index of the array.

Each element in the array represents your maximum jump length at that position.

Your goal is to reach the last index in the minimum number of jumps.

Example:

Input: [2,3,1,1,4]

Output: 2

Explanation: The minimum number of jumps to reach the last index is 2.
    Jump 1 step from index 0 to 1, then 3 steps to the last index.

Note:

You can assume that you can always reach the last index.

**Method 1**: find the shortest path in a DAG (BFS) 【Time Limit Exceeded】

1- use BFS to traverse the array with a queue.

2- use an int[] to record the minJumps from 0 to each node

3- use a boolean[] to record if an index is visited already.

4- add the first node to the queue and start traversing

5- pop the first node in the queue as the currently visited node, find the indexes within its reach, if an index is not visited yet(know by checking the boolean[]), add it to queue, set its boolean value false, and make its mimJump 1 greater than the current node's minJump.

6- when the popped out node is the last node, return its minJump.

**Code:**

public int jump(int[] nums) {
        
        int n = nums.length;
        
        int[] minJumps = new int[n]; // record the minJumps from 0 to each node
        boolean[] indexVisited = new boolean[n]; // record if an index is visited already. 
                                                 //default false
        
        Queue<Integer> q = new LinkedList<>(); // store the currently visited index
        q.add(0); // visiting index 0
        
        while (!q.isEmpty()) {
            
            int index = q.remove();
            
            if (index == n-1) return minJumps[index]; // visiting the last index
            
            for (int nextIndex = index + 1; nextIndex <= Math.min((index + nums[index]), n-1);                        
            nextIndex++) {
                
                if (!indexVisited[nextIndex]) {
                    
                    q.add(nextIndex);
                    indexVisited[nextIndex] = true;
                    minJumps[nextIndex] = minJumps[index] + 1;
                }
            }
            
        }
        
        return minJumps[n-1];
    }

**Method 2** O(n)Time**??**

1- use an int[] to record the minJumps from 0 to each node

2- use an int to track the number of visited nodes

3- traverse the array, for each position, increase numberOfVisitedNodes by the jump length at that position, and make the distance to each position reachable from current position (previous distance + 1)


**Code:**

public int jump(int[] nums) {
        
        int n = nums.length;
        
        int[] minJumps = new int[n]; // record the minJumps from 0 to each node
        
        minJumps[0] = 0;
        
        **int numberOfVisitedNodes = 1;** // track the number of visited nodes
        
        for (int index = 0; index < n; index++){
            
            for (int nextIndex = numberOfVisitedNodes; nextIndex <= Math.min((index + nums[index]), n-1);                        
                 nextIndex++) {
                
                minJumps[nextIndex] = minJumps[index] + 1;
                numberOfVisitedNodes++;
            }

            if (numberOfVisitedNodes >= n) break;
            
        }
        
        return minJumps[n-1];
    }


**121. Best Time to Buy and Sell Stock**

Say you have an array for which the ith element is the price of a given stock on day i.

If you were only permitted to complete at most one transaction (i.e., buy one and sell one share of the stock), design an algorithm to find the maximum profit.

Note that you cannot sell a stock before you buy one.

Example 1:

Input: [7,1,5,3,6,4]

Output: 5

Explanation: Buy on day 2 (price = 1) and sell on day 5 (price = 6), profit = 6-1 = 5.
             Not 7-1 = 6, as selling price needs to be larger than buying price.

**Method 1: Divide & Conquer** O(nlogn)Time  O(n)Space

1- make a new array of the same length of the original array, and store the daily change in price. now the problem is to find the **maximum subarray**

2- divide & conquer: find the left max subarray, the right max subarray, the the max subarray crossing the mid point, then return the max of the three.

3- to find the max crossing subarray, we find the max subarray ending at mid point, the max subarray starting at mid+1, and the sum of the two max subarrays, finally we return the max of the three.

**Code:**

public int maxProfit(int[] prices) {
        
        if (prices.length == 0) return 0;
        
        int[] arr = new int[prices.length];
        
        arr[0] = 0;
        
        for (int i = 1; i < arr.length; i++) {
            
            arr[i] = prices[i] - prices[i-1];
            
        }
        
        return maxSubArray(arr, 0, arr.length - 1);
        
    }
    
    public int maxSubArray(int[] arr, int start, int end) {
        
        if (start == end) return arr[start];
        
        int mid = (start + end)/2;
        
        int L = maxSubArray(arr, start, mid);
        int R = maxSubArray(arr, mid+1, end);
        int C = maxCrossingArray(arr, start, mid, end);
        
        return Math.max(Math.max(L, R), C);
        
    }
    
    public int maxCrossingArray(int[] arr, int start, int mid, int end) {
        
        int leftMax = Integer.MIN_VALUE;
        int currentSum = 0;
        
        for (int i = mid; i >= start; i--) {
            
            currentSum += arr[i];
            
            if(currentSum > leftMax) {
                
                leftMax = currentSum;
            }
        }
        
        int rightMax = Integer.MIN_VALUE;
        currentSum = 0;
        
        for (int j = mid + 1; j <= end; j++) {
            
            currentSum += arr[j];
            
            if(currentSum > rightMax) {
                
                rightMax = currentSum ;
                
            }
        }
        
        return Math.max(Math.max(leftMax, rightMax), leftMax+rightMax);
        
    }

**Method 2:** One Pass  O(n)Time O(1)Space

1- We need to find the largest peak following the smallest valley. 

2- maintain two variables - **minPrice and maxProfit** corresponding to the smallest valley and maximum profit (maximum difference between selling price and minprice) 

3- traverse the array, if the current price < minPrice, then current price becomes minPrice. keep moving.

4- if the current price > minPrice, then compare their diff with maxProfit and update maxProfit.

**Code:**

 public int maxProfit(int prices[]) {

        int minPrice = Integer.MAX_VALUE;
        int maxProfit = 0;
        for (int i = 0; i < prices.length; i++) {
            if (prices[i] < minPrice)
                minPrice = prices[i];
            else if (prices[i] - minPrice > maxProfit)
                maxProfit = prices[i] - minPrice;
        }
        return maxProfit;
    }


**122. Best Time to Buy and Sell Stock II**

Say you have an array for which the ith element is the price of a given stock on day i.

Design an algorithm to find the maximum profit. You may complete as many transactions as you like (i.e., buy one and sell one share of the stock multiple times).

Note: You may not engage in multiple transactions at the same time (i.e., you must sell the stock before you buy again).

**Method 1:** O(n)Time O(n)Space

1- make a new array of the same length of the original array, and store the daily change in price

2- traverse the new array, add up all the positive numbers, which means we only look at the days when we make money.

**Code:**

public int maxProfit(int[] prices) {
        
        if (prices.length == 0) return 0;
        
        int[] arr = new int[prices.length];

        arr[0] = 0;
        
        int res = 0;

        for (int i = 1; i < arr.length; i++) {

            arr[i] = prices[i] - prices[i-1];

        }
        
        for (int j = 1; j < arr.length; j++) {

            if (arr[j] > 0) {
                
                res += arr[j];
            }

        }
        
        return res;
        
    }

**Method 2: One Pass**

**Code:**

public int maxProfit(int[] prices) {
        int maxprofit = 0;
        for (int i = 1; i < prices.length; i++) {
            if (prices[i] > prices[i - 1])
                maxprofit += prices[i] - prices[i - 1];
        }
        return maxprofit;
    }

**123. Best Time to Buy and Sell Stock III**

Say you have an array for which the ith element is the price of a given stock on day i.

Design an algorithm to find the maximum profit. You may complete at most two transactions.

Note: You may not engage in multiple transactions at the same time (i.e., you must sell the stock before you buy again).

Example 1:

Input: [3,3,5,0,0,3,1,4]
Output: 6
Explanation: Buy on day 4 (price = 0) and sell on day 6 (price = 3), profit = 3-0 = 3.
             Then buy on day 7 (price = 1) and sell on day 8 (price = 4), profit = 4-1 = 3.

**Method: DP**

1- First transaction: traverse the array from left to right (or right to left). maintain a new array to store the max profit at each point.

2- Second transaction: traverse the array again from right to left, maintain the max price and second max profit, so at ith position, its left side on dp[] maintains the max profit from 0 position to (i-1)th position, its right side maintain the max profit from the end to ith position(second max profit). 

3- at each position i on second transaction, add the sum of the left max profit and the right max profit, then compare the sum with the current total max profit(starting from the max profit from first transaction), make the total max profit = the greater number.

**Code**

public int maxProfit(int[] prices) {
        if (prices == null || prices.length == 0) {
            return 0;
        }
        int max = 0;
        int[] dp = new int[prices.length];
        int min = prices[0];
        for (int i = 1; i < prices.length; i++) {
            dp[i] = max;
            if (prices[i] - min >= max) {
                max = prices[i] - min;
                dp[i] = max;
            }
            if (prices[i] < lowest) {
                min = prices[i];
            }
        }
        // if there are two transaction process
        int newMax = max;
        int secondMax = 0;
        int highest = prices[prices.length - 1];
        // cursor i is the starting point of the second transaction
        for (int i = prices.length - 2; i >= 2; i--) {
            if (highest - prices[i] > secondMax) {
                secondMax = highest - prices[i];
                newMax = Math.max(newMax, secondMax + dp[i-1]);
            }
            if (prices[i] > highest) {
                highest = prices[i];
            }
        }
        return newMax;
    }

**309. Best Time to Buy and Sell Stock with Cooldown**

Say you have an array for which the ith element is the price of a given stock on day i.

Design an algorithm to find the maximum profit. You may complete as many transactions as you like (ie, buy one and sell one share of the stock multiple times) with the following restrictions:

You may not engage in multiple transactions at the same time (ie, you must sell the stock before you buy again).
After you sell your stock, you cannot buy stock on next day. (ie, cooldown 1 day)
Example:

Input: [1,2,3,0,2]
Output: 3 
Explanation: transactions = [buy, sell, cooldown, buy, sell]

**Method: DP** O(n)Time O(n)Space

At each position, we have three choices: **buy, sell, or rest**(cooldown). 

So at each position, we have three status: **hold, sold, rest**

"rest, r, ..., hold, h, ..., sold, rest, r, ..., hold, ..."

hold can only be transitioned from hold or rest (after buy);

sold can only be transitioned form hold;

rest can only be transitioned from rest or sold

1- create three arrays to maintain the profit at each position after buy, sell, or rest. the max profit at i should be the max of the three values at i on each of the three array. 

2- at the last point, we either sell or rest(sell earlier). so return the max between sold and rest

**Code;**

public int maxProfit(int[] prices) {      
        
        int n = prices.length;
        
        if (n == 0) return 0;
        
        int[] hold = new int[n];
        
        int[] rest = new int[n];
        
        int[] sold = new int[n];
        
        rest[0] = 0;
        sold[0] = 0;
        hold[0] = -prices[0];
        
        for (int i = 1; i < n; i++) {
            
            hold[i] = Math.max(hold[i-1], rest[i-1] - prices[i]);
            
            rest[i] = Math.max(rest[i-1], sold[i-1]);
            
            sold[i] = hold[i-1] + prices[i];
            
        }
        
        return Math.max(sold[n-1], rest[n-1]);
        
    }

**11. Container With Most Water**

Given n non-negative integers a1, a2, ..., an , where each represents a point at coordinate (i, ai). n vertical lines are drawn such that the two endpoints of line i is at (i, ai) and (i, 0). Find two lines, which together with x-axis forms a container, such that the container contains the most water.

Note: You may not slant the container and n is at least 2.

**Method:** Two Pointers

1- two pointers one from 0, one from the end

2- maintain the max area

3- compare the height of the two lines, move the pointer pointing to the shorter one to the center by one. Since the **height of area is limited only by the shorter line**, so we can possible have a greater area only by moving the shorter line (when next line is longer than it). If we move the longer line, we always get a smaller area: if the next line is still longer than the shorter one, then we will have the same height but smaller width; if next line is even shorter than the shorter line, then we will have both a smaller height and a smaller width.

4- return the max area when two pointers meet.

**Code:**

public int maxArea(int[] height) {
        
        int i = 0, j = height.length - 1, area = 0;
        
        while (i < j) {
            
            area = Math.max(area, (j-i) * Math.min(height[j], height[i]));
            
            if (height[i] < height[j]) i++;
            
            else j--;
        }
        
        return area;
        
    }

**334. Increasing Triplet Subsequence**

Given an unsorted array return whether an increasing subsequence of length 3 exists or not in the array.

Formally the function should:

Return true if there exists i, j, k 
such that arr[i] < arr[j] < arr[k] given 0 ≤ i < j < k ≤ n-1 else return false.
Note: Your algorithm should run in O(n) time complexity and O(1) space complexity.

Example 1:

Input: [1,2,3,4,5]

Output: true

Example 2:

Input: [5,1,5,5,2,5,4]

Output: true

Example 2:

Input: [5,4,3,2,1]

Output: false

**Method:** Two Pointers

1- use two pointers to maintain the first and second number with initial value of +∞ 

2- traverse the array, compare the current node to first and second number and update them with smaller values.

3- as soon as we found a number greater than the second number, return true.

4- during the process, if we find a new min number after the current second number, we still make it the first, even though we don't know what is the following, because we only compare a number to the second number(not the first) to find the third number, so it will not affect the result.

    1st 2nd 1st' 3rd             1st 2nd 1st' 2nd' 3rd
[5,  2,  5,  1,  6,  7]      [5,  2,  5,  1,  3,   4]      

**Code:**

public boolean increasingTriplet(int[] nums) {
        
        if (nums.length < 3) return false;
        
        int first = Integer.MAX_VALUE;
        
        int second = Integer.MAX_VALUE; 
        
        for (int i = 0; i < nums.length; i++) {
            
            if (nums[i] <= first) {
                
                first = nums[i];
                
            }
            
            else if (nums[i] <= second) {
                
                second = nums[i];
                
            }
            
            else return true;
            
        }
        
        return false;
    }

**128. Longest Consecutive Sequence** [Only Read]

Given an unsorted array of integers, find the length of the longest consecutive elements sequence.

Your algorithm should run in O(n) complexity.

Example:

Input: [100, 4, 200, 1, 3, 2]
Output: 4
Explanation: The longest consecutive elements sequence is [1, 2, 3, 4]. Therefore its length is 4.

**Method1: Sort**  O(nlgn) Time, O(n)/O(1) Space [Array.sort() sorts in place. If we are not allowed to modify the original array we will need O(n) space to store the sorted array]

1- sort the array

2- traverse the array, maintain the global max length and current max length.

3- count from the first number, when hit a number that is not consecutive, stop counting and compare the count (current max length) with the global max length and update global max if necessary. 

4- reset count to 1 and move to the next node.

**Method2:** Hash Set

1- use hash set to store all numbers

2- maintain the global max length

3- traverse the set, if the number that would immediately precede the current number in a sequence is not present, then we count from the current number. if it is present in the set, then the current number must already be part of a longer sequence. For example, with the set {0, 5, 4, 9, 2, 3}, when the current number is 5, we check if 4 is present, if yes then 5 must be in a sequence containing 4 and 5, so we do not count from 5.

4- compare the global max length with the current max length counting from the current node.

**Code:**

public int longestConsecutive(int[] nums) {
        Set<Integer> num_set = new HashSet<Integer>();
        for (int num : nums) {
            num_set.add(num);
        }

        int longestStreak = 0;

        for (int num : num_set) {
            if (!num_set.contains(num-1)) { //the number that would immediately precede the current number in a 
                                            sequence is not present

                int currentNum = num;  // count from current num
                int currentStreak = 1;

                while (num_set.contains(currentNum+1)) {
                    currentNum += 1;
                    currentStreak += 1;
                }

                longestStreak = Math.max(longestStreak, currentStreak);
            }
        }

        return longestStreak;
    }

**287. Find the Duplicate Number**

Given an array nums containing n + 1 integers where each integer is between 1 and n (inclusive), prove that at least one duplicate number must exist. Assume that there is only one duplicate number, find the duplicate one.

Example 1:

Input: [1,3,4,2,2]

Output: 2

You must not modify the array (assume the array is read only): can not sort in place
You must use only constant, O(1) extra space: can not sort using extra array or use hashSet
Your runtime complexity should be less than O(n2).
There is only one duplicate number in the array, but it could be repeated more than once.

**Method:** Floyd's Tortoise and Hare (Cycle Detection)   O(n)Time, O(1)Space

First off, we can easily show that the constraints of the problem imply that a cycle must exist. Because each number in nums is between 11 and nn, it will necessarily point to an index that exists. Therefore, the list can be traversed infinitely, which implies that there is a cycle. Additionally, because 00 cannot appear as a value in nums, nums[0] cannot be part of the cycle. Therefore, traversing the array in this manner from nums[0] is equivalent to traversing a cyclic linked list. Given this, the problem can be solved just like Linked List Cycle II.

**Code:**

public int findDuplicate(int[] nums) {
        // Find the intersection point of the two runners.
        int tortoise = nums[0];
        int hare = nums[0];
        do {
            tortoise = nums[tortoise];
            hare = nums[nums[hare]];
        } while (tortoise != hare);

        // Find the "entrance" to the cycle.
        int ptr1 = nums[0];
        int ptr2 = tortoise;
        while (ptr1 != ptr2) {
            ptr1 = nums[ptr1];
            ptr2 = nums[ptr2];
        }

        return ptr1;
    }


**289. Game of Life**

According to the Wikipedia's article: "The Game of Life, also known simply as Life, is a cellular automaton devised by the British mathematician John Horton Conway in 1970."

Given a board with m by n cells, each cell has an initial state live (1) or dead (0). Each cell interacts with its eight neighbors (horizontal, vertical, diagonal) using the following four rules (taken from the above Wikipedia article):

Any live cell with fewer than two live neighbors dies, as if caused by under-population.

Any live cell with two or three live neighbors lives on to the next generation.

Any live cell with more than three live neighbors dies, as if by over-population..

Any dead cell with exactly three live neighbors becomes a live cell, as if by reproduction.

Write a function to compute the next state (after one update) of the board given its current state. The next state is created by applying the above rules **simultaneously** to every cell in the current state, where births and deaths occur simultaneously.


**Method 1:** O(nm)Time, O(nm)Space

1- copy the original board

2- traverse the board and update it based on the copy.

**Method2:** O(nm)Time, O(1)Space

1- If the value of the cell was 1 originally but it has now become 0 after applying the rule, then we can change the value to -1

2-  if the value of the cell was 0 originally but it has now become 1 after applying the rule, then we can change the value to 2

3- traverse the board again and make all -1 to 0 and 2 to 1

**Code:**

    public void gameOfLife(int[][] board) {
        
        int rows = board.length;
        int columns = board[0].length;
        
        // Neighbors array to find 8 neighboring cells for a given cell
        int[] neighbors = {0, 1, -1};
        
        
        // Iterate through board cell by cell.
        for (int m  = 0; m < rows; m++) {
            
            for (int n = 0; n < columns; n++) {
                
                int lives = 0;
                
                // For each cell count the number of live neighbors.
                for (int i = 0; i < 3; i++) {
                    
                    for (int j = 0; j < 3; j++) {
                        
                        if(!(neighbors[i] == 0 && neighbors[j] == 0)) {
                            
                            int r = m + neighbors[i];
                            int c = n + neighbors[j];
                            
                            // Check the validity of the neighboring cell.
                            // and whether it was originally a live cell.
                            if ((r >= 0 && r < rows) && (c >= 0 && c < columns) && Math.abs(board[r][c]) == 1) {
                    
                                lives++;
                            }
                        }
                    }
                }
                
                //Another way check neighbors(Slower):
                //for (int i = Math.max(0, m - 1); i <= Math.min(m + 1, rows - 1); i++) {
                    
                   // for (int j = Math.max(0, n - 1); j <= Math.min(n + 1, columns - 1); j++) {
                        
                        //if (!(i == m && j == n) && Math.abs(board[i][j]) == 1)   lives++;
                 //   }                    
                    
                //}
                
                
                // Rule 1 or Rule 3
                if (board[m][n] == 1 && (lives < 2 || lives > 3)) {
                    
                    // -1 signifies the cell is now dead but originally was live.
                    board[m][n] = -1;
                }
                // Rule 4
                if (board[m][n] == 0 && lives == 3) {
                    
                    // 2 signifies the cell is now live but was originally dead.
                    board[m][n] = 2;
                }
                
            }
        }
        
        // Get the final representation for the newly updated board.
        for (int m  = 0; m < rows; m++) {
            for (int n = 0; n < columns; n++) {
                
                if (board[m][n] > 0) board[m][n] = 1;
                else board[m][n] = 0;
                
            }
        }
        
    }








