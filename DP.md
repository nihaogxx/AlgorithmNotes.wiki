198. House Robber Medium

You are a professional robber planning to rob houses along a street. Each house has a certain amount of money stashed, the only constraint stopping you from robbing each of them is that adjacent houses have security systems connected and it will automatically contact the police if two adjacent houses were broken into on the same night.

Given an integer array nums representing the amount of money of each house, return the maximum amount of money you can rob tonight without alerting the police.

Example 1:

Input: nums = [1,2,3,1]
Output: 4
Explanation: Rob house 1 (money = 1) and then rob house 3 (money = 3).
Total amount you can rob = 1 + 3 = 4.
Example 2:

Input: nums = [2,7,9,3,1]
Output: 12
Explanation: Rob house 1 (money = 2), rob house 3 (money = 9) and rob house 5 (money = 1).
Total amount you can rob = 2 + 9 + 1 = 12.

**Code:**

class Solution {

    public int rob(int[] nums) {

        if (nums.length == 0) return 0;
        if (nums.length == 1) return nums[0];
        if (nums.length == 2) return Math.max(nums[0], nums[1]);
        int[] dp = new int[nums.length]; // dp[i] represents the max profit you can make till current house without necessarily robbing the current house
        dp[0] = nums[0];
        dp[1] = Math.max(nums[0], nums[1]);
    
        for (int i = 2; i < nums.length; i++){
            dp[i] = Math.max(dp[i-2] + nums[i], dp[i-1]); 
        }
        return dp[nums.length-1];
    }
}

213. House Robber II Medium

You are a professional robber planning to rob houses along a street. Each house has a certain amount of money stashed. All houses at this place are arranged in a circle. That means the first house is the neighbor of the last one. Meanwhile, adjacent houses have a security system connected, and it will automatically contact the police if two adjacent houses were broken into on the same night.

Given an integer array nums representing the amount of money of each house, return the maximum amount of money you can rob tonight without alerting the police.

Example 1:

Input: nums = [2,3,2]
Output: 3
Explanation: You cannot rob house 1 (money = 2) and then rob house 3 (money = 2), because they are adjacent houses.

**Approach**
run dp twice:
from 0 ~ length-2
from 1 ~ length-1
return the max of the two.

**Code**

class Solution {

    public int rob(int[] nums) {
        if (nums.length == 0) return 0;
        if (nums.length == 1) return nums[0];
        if (nums.length == 2) return Math.max(nums[0], nums[1]);
        
        int res1 = helper(nums, 0, nums.length - 2);
        int res2 = helper(nums, 1, nums.length - 1);
        return Math.max(res1, res2);
    }

    public int helper(int[] nums, int start, int end){

        if (start == end) return nums[start];
        if (start + 1 == end) return Math.max(nums[start], nums[end]);
        
        int[] dp = new int[end - start + 1];
        dp[0] = nums[start];
        dp[1] = Math.max(nums[start+1], nums[start]);
        
        for(int i = 2; i < dp.length; i++){
            dp[i] = Math.max(dp[i-2] + nums[start+i], dp[i-1]);
        }
        return dp[dp.length-1];
    }
}


174. Dungeon Game Hard

The demons had captured the princess and imprisoned her in the bottom-right corner of a dungeon. The dungeon consists of m x n rooms laid out in a 2D grid. Our valiant knight was initially positioned in the top-left room and must fight his way through dungeon to rescue the princess.

The knight has an initial health point represented by a positive integer. If at any point his health point drops to 0 or below, he dies immediately.

Some of the rooms are guarded by demons (represented by negative integers), so the knight loses health upon entering these rooms; other rooms are either empty (represented as 0) or contain magic orbs that increase the knight's health (represented by positive integers).

To reach the princess as quickly as possible, the knight decides to move only rightward or downward in each step.

Return the knight's minimum initial health so that he can rescue the princess.

Note that any room can contain threats or power-ups, even the first room the knight enters and the bottom-right room where the princess is imprisoned.


**Code:**      https://www.youtube.com/watch?v=h7mrQrpti-k

class Solution {

    public int calculateMinimumHP(int[][] dungeon) {

        int m = dungeon.length, n = dungeon[0].length;
        int[][] dp = new int[m+1][n+1]; // so that we don't need to check for outOfBounds
        
        // initiate all elements to Max cuz we are looking for the min value
        for (int i = 0; i <= m; i++){
            Arrays.fill(dp[i], Integer.MAX_VALUE);
        }
        
        dp[m-1][n] = 1; //only need 1 to survive
        dp[m][n-1] = 1; 
        
        // starting from bottom right, at each point, we check the min hp needed to survivingly get thru the bottom right room.
        for (int i = m-1; i>=0; i--){
            for (int j = n-1; j >=0; j--){
                int minHP = Math.min(dp[i+1][j], dp[i][j+1]) - dungeon[i][j]; // min HP needed 
                if(minHP < 1) dp[i][j] = 1; //  <= 0. no extra needed. but to stay alive we need at least 1.
                else dp[i][j] = minHP;
            }
        }
        
        return dp[0][0];
    }
}


91. Decode Ways

A message containing letters from A-Z can be encoded into numbers using the following mapping:

'A' -> "1"
'B' -> "2"
...
'Z' -> "26"
To decode an encoded message, all the digits must be grouped then mapped back into letters using the reverse of the mapping above (there may be multiple ways). For example, "11106" can be mapped into:

"AAJF" with the grouping (1 1 10 6)
"KJF" with the grouping (11 10 6)
Note that the grouping (1 11 06) is invalid because "06" cannot be mapped into 'F' since "6" is different from "06".

Given a string s containing only digits, return the number of ways to decode it.

The test cases are generated so that the answer fits in a 32-bit integer.

**Approach**

        // if itself is '0': cannot stand alone
            // 1. if previous is '0' -> return 0;
            // 2. if previous is not '0' but sum > 26 -> return 0
            // 3. if previous is not '0' and sum <= 26 -> can group with previous char
        // if itself is not '0': 
            // 1. if previous is '0' -> stand alone
            // 2. if previous is not '0' but sum > 26 -> stand alone
            // 3. if previous is not '0' and sum <= 26 -> can stand alone or group with previous char
        // The result of adding Java chars, shorts, or bytes is an int: '1' + '2' = 99

**Code**

    public int numDecodings(String s) {
        
        if (s == null || s.length() == 0 || s.charAt(0) == '0') return 0;
        if (s.length() == 1) return 1;
        int n = s.length();
        int[] dp = new int[n]; 
        dp[0] = 1; // dp[0] cannot be 0
        
        for (int i = 1; i < n; i++){
           int twoDigit = Integer.valueOf(String.valueOf(s.charAt(i-1)) + String.valueOf(s.charAt(i))); 
           if (s.charAt(i) == '0') {
               if (s.charAt(i-1) == '0' || twoDigit > 26) return 0; //"1001"
               else dp[i] = (i > 1)? dp[i-2] : 1; //  must group with nums[i-1]
           }
           else if (s.charAt(i-1) == '0' || twoDigit > 26){ 
               // "110 5"  "113 7"
               dp[i] = dp[i-1]; //  stand alone
           } 
           else  {
               dp[i] = (i > 1)? dp[i-1] + dp[i-2] : 2;
           }
        }
        
        return dp[n-1];
    }


70. Climbing Stairs Easy 

You are climbing a staircase. It takes n steps to reach the top.

Each time you can either climb 1 or 2 steps. In how many distinct ways can you climb to the top?


Example 1:

Input: n = 2
Output: 2
Explanation: There are two ways to climb to the top.
1. 1 step + 1 step
2. 2 steps

**Code**

    public int climbStairs(int n) {
        
        int[] dp = new int[n+1];
        dp[0] = 1;
        dp[1] = 1; // 1 step or 2 step
        
        for (int i = 2; i <= n; i++){
            dp[i] = dp[i-1] + dp[i-2]; // 1. take one step from i-1. 2. take 2 steps from i-2;
        }
        return dp[n];
    }

**64. Minimum Path Sum** Medium

Given a m x n grid filled with non-negative numbers, find a path from top left to bottom right, which minimizes the sum of all numbers along its path.

Note: You can only move either down or right at any point in time.

**Code** NOT backtracking

class Solution {
    public int minPathSum(int[][] grid) {
        
        int m = grid.length;
        int n = grid[0].length;
        
            if(m == 0 || n == 0) {
            return 0;
        }
        int[][] dp = new int[m][n]; 
        
        dp[0][0] = grid[0][0];
        
        for(int i = 1; i < m; i++){
            dp[i][0] = dp[i-1][0] + grid[i][0];
        }
        for(int i = 1; i < n; i++){
            dp[0][i] = dp[0][i-1] + grid[0][i];
        }
        
        for(int i = 1; i< m ; i++) {
            for(int j = 1; j< n ; j++) {
                dp[i][j] = Math.min(dp[i-1][j], dp[i][j-1]) + grid[i][j]; 
            }
        }
        return dp[m-1][n-1];
        
    }
}

**62. Unique Paths** Medium

There is a robot on an m x n grid. The robot is initially located at the top-left corner (i.e., grid[0][0]). The robot tries to move to the bottom-right corner (i.e., grid[m - 1][n - 1]). The robot can only move either down or right at any point in time.

Given the two integers m and n, return the number of possible unique paths that the robot can take to reach the bottom-right corner.

The test cases are generated so that the answer will be less than or equal to 2 * 109.

**Approach**:

- when return the **number** of solutions only, usually it is a dp question
- Backtracking causes TLE 

**Code**

    public int uniquePaths(int m, int n) {

        if(m == 0 || n == 0) {
            return 0;
        }
        int[][] dp = new int[m+1][n+1]; // adding one column on the left and one row on the top with each value in them being 0 to avoid out of bounds
        for(int i = 1; i<= m ; i++) {
            for(int j = 1; j<= n ; j++) {
                dp[i][j] = (i == 1 && j ==1) ? 1 : dp[i-1][j] + dp[i][j-1]; // (i == 1 && j ==1): has 1 unique way instead of 0+0.
            }
        }
        return dp[m][n];
    }

44. Wildcard Matching Hard

Given an input string (s) and a pattern (p), implement wildcard pattern matching with support for '?' and '*' where:

'?' Matches any single character.
'*' Matches any sequence of characters (including the empty sequence).
The matching should cover the entire input string (not partial).

Example 1:

Input: s = "aa", p = "a"
Output: false
Explanation: "a" does not match the entire string "aa".
Example 2:

Input: s = "aa", p = "*"
Output: true
Explanation: '*' matches any sequence.


**Code**  https://www.youtube.com/watch?v=9OnS06RYQiw

    public boolean isMatch(String s, String p) {
        if (s == null || p == null) return false;
        int n = s.length();
        int m = p.length();
        // boolean[si][pi] represents if the first si elements in s matches the first pi elements in p
        boolean[][] match = new boolean[n+1][m+1]; // i = 0...n, j = 0...m
        
        //initialize match[0][j]. no need to initialize for match[i][0] -> by default false
        match[0][0] = true; 
        for (int pi = 1; pi <= m; pi++){ // s0: ""
            if (p.charAt(pi-1) == '*'){ // index in p is pi-1
                // * represents empty sequence
                match[0][pi] = match[0][pi-1]; // "***" -> T ;  "a*" -> F
            }
        }
        
        for (int si = 1; si <= n; si++){
            for (int pi = 1; pi <= m; pi++){
                // "ab" "ab"  || "ab" "a?"
                if (s.charAt(si-1) == p.charAt(pi-1) || p.charAt(pi-1) == '?'){
                    match[si][pi] = match[si-1][pi-1];
                }
                else if (p.charAt(pi-1) == '*'){
                    // * is empty sequence || * is any sequence
                    // "ab" "ab*"          || "abcd" "ab*"
                    match[si][pi] = match[si][pi-1] || match[si-1][pi];
                }
            }
        }
        return match[n][m];
    }


**901. Online Stock Span** Medium

Write a class StockSpanner which collects daily price quotes for some stock, and returns the span of that stock's price for the current day.

The span of the stock's price today is defined as the maximum number of consecutive days (starting from today and going backwards) for which the price of the stock was less than or equal to today's price.

For example, if the price of a stock over the next 7 days were [100, 80, 60, 70, 60, 75, 85], then the stock spans would be [1, 1, 1, 2, 1, 4, 6].

 

Example 1:

Input: ["StockSpanner","next","next","next","next","next","next","next"], [[],[100],[80],[60],[70],[60],[75],[85]]
Output: [null,1,1,1,2,1,4,6]
Explanation: 
First, S = StockSpanner() is initialized.  Then:
S.next(100) is called and returns 1,
S.next(80) is called and returns 1,
S.next(60) is called and returns 1,
S.next(70) is called and returns 2,
S.next(60) is called and returns 1,
S.next(75) is called and returns 4,
S.next(85) is called and returns 6.

Note that (for example) S.next(75) returned 4, because the last 4 prices
(including today's price of 75) were less than or equal to today's price.
 

Note:

Calls to StockSpanner.next(int price) will have 1 <= price <= 10^5.
There will be at most 10000 calls to StockSpanner.next per test case.
There will be at most 150000 calls to StockSpanner.next across all test cases.
The total time limit for this problem has been reduced by 75% for C++, and 50% for all other languages.

**Code:**

class StockSpanner {

    List<Integer> prices;
    List<Integer> spans;
    
    public StockSpanner() {
        prices = new ArrayList<>();
        spans = new ArrayList<>();
        
    }
    
    public int next(int price) {
        
        int size = spans.size();
        int span = 1; 
        if (size == 0) {
            spans.add(span);
        }
        else{
            int index = spans.size()-1;
            while(index >= 0 && prices.get(index) <= price){
                int prevSpan = spans.get(index);
                span += prevSpan;
                index -= prevSpan;
            }
            spans.add(span);
   
        }
        
        prices.add(price);
        return span;
    }
}

/**
 * Your StockSpanner object will be instantiated and called as such:
 * StockSpanner obj = new StockSpanner();
 * int param_1 = obj.next(price);
 */


**496. Next Greater Element I**

The next greater element of some element x in an array is the first greater element that is to the right of x in the same array.

You are given two distinct 0-indexed integer arrays nums1 and nums2, where nums1 is a subset of nums2.

For each 0 <= i < nums1.length, find the index j such that nums1[i] == nums2[j] and determine the next greater element of nums2[j] in nums2. If there is no next greater element, then the answer for this query is -1.

Return an array ans of length nums1.length such that ans[i] is the next greater element as described above.

 

Example 1:

Input: nums1 = [4,1,2], nums2 = [1,3,4,2]
Output: [-1,3,-1]
Explanation: The next greater element for each value of nums1 is as follows:
- 4 is underlined in nums2 = [1,3,4,2]. There is no next greater element, so the answer is -1.
- 1 is underlined in nums2 = [1,3,4,2]. The next greater element is 3.
- 2 is underlined in nums2 = [1,3,4,2]. There is no next greater element, so the answer is -1.

**Code**

    public int[] nextGreaterElement(int[] nums1, int[] nums2) {
        
        HashMap<Integer, Integer> nextGreater = new HashMap<>();
        Stack<Integer> stack = new Stack<>();
        
        for (int num : nums2){
            while (!stack.isEmpty() && stack.peek() < num) { // num is the next greater element of top
                nextGreater.put(stack.pop(), num);
            }
            stack.push(num);
        }
        //reconstruct nums1
        for (int i = 0; i < nums1.length; i++){
            nums1[i] = nextGreater.getOrDefault(nums1[i], -1);
        }
        return nums1;
    }


**503. Next Greater Element II** Medium

Given a circular array (the next element of the last element is the first element of the array), print the Next Greater Number for every element. The Next Greater Number of a number x is the first greater number to its traversing-order next in the array, which means you could search circularly to find its next greater number. If it doesn't exist, output -1 for this number.

Example 1:
Input: [1,2,1]
Output: [2,-1,2]
Explanation: The first 1's next greater number is 2; 
The number 2 can't find next greater number; 
The second 1's next greater number needs to search circularly, which is also 2.
Note: The length of given array won't exceed 10000.

**Approach**

- how to find if a string is a rotation of another string
- "aeiou" -> "eioua"
- duplicate "aeiou" -> "aeiouaeiou"
- since "eioua" is a substring of "aeiouaeiou", then it is a rotation 

**Code1:** O(n)-O(n) Stack https://www.youtube.com/watch?v=ARkl69eBzhY

    public int[] nextGreaterElements(int[] nums) {

        int n = nums.length;
        int[] res = new int[n]; 
        Arrays.fill(res, -1); 
        Stack<Integer> stack = new Stack<>(); // push index of the current number instead of value cuz we are not using a map(compared to Next Greater Element I)
        
        // [1,2,1,1,2,1]
        for (int i = 0; i < 2*n; i++){
            while (!stack.isEmpty() && nums[stack.peek()] < nums[i % n]){ // i = 3,4,5
                res[stack.pop()] = nums[i % n];
            }
            if(i < n) stack.push(i); // only process first n numbers.
        }
        
        return res;
    }


**Code2:**  O(n) - O(1) 

class Solution {

    public int[] nextGreaterElements(int[] nums) {

        int n = nums.length;
        int[] res = new int[n]; // for the index of next greater number
        
        for (int i = n*2 -2; i >= 0; i--){ // -2 NOT -1!!! [1,2,3,4,1,2,3,4] -> the farthest it can go is from 4 -> [4,1,2,3]
            // set each to -1
            res[i % n] = -1; //[-1,-1,-1,-1]
            int j = i+1;
            while (j < n*2-1) {
                if (nums[i%n] < nums[j%n]){
                    res[i%n] = j % n;
                    break;
                }
                else if (res[j%n] == -1) break; // (nums[i%n] > nums[j%n]) && nums[j%n] has no next greater number, then nums[i%n] has no next greater number 
                
                else {
                    j = res[j%n]; // (nums[i%n] > nums[j%n]) && nums[j%n] has a next greater number, so we move j to the next greater number and compare nums[i%n] and nums[j%n] again
                }
            }

        }
        
        for (int i = 0; i < n; i++) {
            if (res[i] != -1){
                res[i] = nums[res[i]];
            }
        }
        return res;
    }
}

**Maximum sum such that no two elements are adjacent**

 int FindMaxSum(int arr[], int n) 
    { 
        int incl = arr[0]; 
        int excl = 0; 
        int excl_new; 
        int i; 
  
        for (i = 1; i < n; i++) 
        { 
            /* current max excluding i */
            excl_new = (incl > excl) ? incl : excl; 
  
            /* current max including i */
            incl = excl + arr[i]; 
            excl = excl_new; 
        } 
  
        /* return max of incl and excl */
        return ((incl > excl) ? incl : excl); 
    } 

**72. Edit Distance** Hard

Given two words word1 and word2, find the minimum number of operations required to convert word1 to word2.

You have the following 3 operations permitted on a word:

Insert a character
Delete a character
Replace a character
Example 1:

Input: word1 = "horse", word2 = "ros"
Output: 3
Explanation: 
horse -> rorse (replace 'h' with 'r')
rorse -> rose (remove 'r')
rose -> ros (remove 'e')

**Approach:** DP https://www.youtube.com/watch?v=Q4i_rqON2-E

1- dis[i][j] means distance from word1[0..i-1] to word2[0..j-1] i,j represents length not index

2- at each point, we have three options: 1. replace a char, if same char then no need. 2. add a char to l1. 3. remove a char from l1


**Code:**  O(l1*l2) - O(l1*l2)

class Solution {
    public int minDistance(String word1, String word2) {
        
        int l1 = word1.length();
        int l2 = word2.length();
        // dis[i][j] means distance from word1[0..i-1] to word2[0..j-1] i,j represents length not index
        //since we are referring to 0-l in length, so l+1 in total to include empty string
        int[][] dis = new int[l1+1][l2+1];
        
        //initialize dis[i][0] and dis[0][j]
        // word1 to an empty word
        for (int i = 0; i <= l1; i++){
            dis[i][0] = i;
        }
        // an empty word to word2
        for (int j = 0; j <= l2; j++){
            dis[0][j] = j;
        }
        
        for (int i = 1; i <= l1; i++){
            for (int j = 1; j <= l2; j++){
                // if last elements are the same, then no step needed
                int c = (word1.charAt(i-1) == word2.charAt(j-1)) ? 0: 1; // replace or no action
                
                //deletion: word1->word2[0..j-1]+word2[j]  insertion: word1[0..i-1]->word2 - word1[i]
                dis[i][j] = Math.min(dis[i][j-1], dis[i-1][j]) + 1;
                dis[i][j] = Math.min(dis[i][j], dis[i-1][j-1] + c);// replace
            }
        }
        return dis[l1][l2];
    }
}

**42. Trapping Rain Water** Hard

Given n non-negative integers representing an elevation map where the width of each bar is 1, compute how much water it is able to trap after raining.


The above elevation map is represented by array [0,1,0,2,1,0,1,3,2,1,2,1]. In this case, 6 units of rain water (blue section) are being trapped. Thanks Marcos for contributing this image!

Example:

Input: [0,1,0,2,1,0,1,3,2,1,2,1]
Output: 6

**Approach:** https://www.youtube.com/watch?v=StH5vntauyQ&t=763s

1- a building can trap water only when there is a higher building to its right and to its left.

2- at each building, we get the highest building on the left and that on the right, and get the min height between them, the rain trapped is (minHeight-selfHeight)

3- use two arrays to store highest building on the left of each building and highest building on the right of each building

**Code 1:**

class Solution {
    public int trap(int[] height) {
        if (height == null || height.length < 2) return 0;
        
        int res = 0;
        int n = height.length;

        int[] l = new int[n]; // biggest height on the left and including current building
        l[0] = height[0];
        int[] r = new int[n]; // biggest height on the right and including current building
        r[n-1] = height[n-1];
        
        for (int i = 1; i < n; i++){
            l[i] = Math.max(l[i-1], height[i]);
        }
        
        for (int j = n - 2; j >= 0; j--){
            r[j] = Math.max(r[j+1], height[j]);
        }
        
        for (int i = 0; i < n; i++){
            res += Math.min(r[i], l[i]) - height[i];
        }
        
        return res;
    }
}

**Code2:** 

Optimalization: one pass with two pointers

1. two pointer: left & right

2. if maxLeft < maxRight, we can decide the value at left, because it is decided by min(maxLeft, maxRight), so it won't matter if we find a larger maxRight

3. if maxLeft > maxRight, we can decide the value at right for the same reason

class Solution {
    
    public int trap(int[] height) {

        if (height == null || height.length == 0) return 0;
        
        int res = 0;
        int n = height.length;
        
        int right = n-1;
        int left = 0;
        int leftMax = 0;
        int rightMax = 0;
        
        while(left < right){
            
            leftMax = Math.max(leftMax, height[left]);
            rightMax = Math.max(rightMax, height[right]);
            
            if (leftMax < rightMax){ // 
                res += leftMax - height[left];
                left++;
            }
            else {
                res += rightMax - height[right];
                right--;
            }
        }
        
        return res;
    }
}

**139. Word Break** Medium

Given a non-empty string s and a dictionary wordDict containing a list of non-empty words, determine if s can be segmented into a space-separated sequence of one or more dictionary words.

Note:

The same word in the dictionary may be reused multiple times in the segmentation.
You may assume the dictionary does not contain duplicate words.
Example 1:

Input: s = "leetcode", wordDict = ["leet", "code"]
Output: true
Explanation: Return true because "leetcode" can be segmented as "leet code".

**Code:** https://www.youtube.com/watch?v=ptlwluzeC1I&t=550s

compare to 472. Concatenated Words (No dp)

class Solution {
    public boolean wordBreak(String s, List<String> wordDict) {
        
        Set<String> set = new HashSet<>(wordDict);
        
        boolean[] breakable = new boolean[s.length()+1]; // breakable[i] represents if substring(0,i) is breakable
        breakable[0] = true; // "" is breakable
        // break s at i
        for (int i = 1; i <= s.length(); i++){
            // break substring s.(0, i) at j
            for (int j = 0; j < i; j++){
                // if substring before j is breakable
                if (breakable[j] && wordDict.contains(s.substring(j, i))) {
                    breakable[i] = true;// substring(0,i) is breakable
                    break;
                }
            }
        }
        return breakable[s.length()];
    }
}

140. Word Break II  https://www.youtube.com/watch?v=-lIPQo1jFpg

Given a string s and a dictionary of strings wordDict, add spaces in s to construct a sentence where each word is a valid dictionary word. Return all such possible sentences in any order.

Note that the same word in the dictionary may be reused multiple times in the segmentation.

Example 1:

Input: s = "catsanddog", wordDict = ["cat","cats","and","sand","dog"]
Output: ["cats and dog","cat sand dog"]

**Code**   DFS

class Solution {

    public List<String> wordBreak(String s, List<String> wordDict) {

        List<String> res = new ArrayList<>();
        HashSet<String> dict = new HashSet<>(wordDict);
        dfs(s, 0, dict, res, "");
        return res;
    }
    
    public void dfs(String s, int start, HashSet<String> dict, List<String> res, String str){

        int n = s.length();
        if (start == n){
            res.add(str);
            return;
        }
        for(int i = start; i < n; i++){ // break after pos i
            if(dict.contains(s.substring(start, i+1))){
                int lenBeforeAdding = str.length();
                if(lenBeforeAdding == 0){
                    dfs(s, i+1, dict, res, str + s.substring(start, i+1));
                }
                else {
                    dfs(s, i+1, dict, res, str + " " + s.substring(start, i+1));
                }
            }
        }
    }
}