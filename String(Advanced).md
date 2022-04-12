**157.Read N Characters Given Read4**

Problem:

The API: int read4(char *buf) reads 4 characters at a time from a file.

The return value is the actual number of characters read. For example, it returns 3 if there is only 3 characters left in the file.

By using the read4 API, implement the function int read(char[] buf, int n) that reads n characters from the file.

Note:

The read function will only be called once for each test case.

**Thoughts**

This is an easy question but we need to get the meaning of requirements correct.
At the beginning, I thought read4 function is reading characters from buf. So does the function read. But that’s not correct.

The meaning here is that read4() function will read 4 characters at a time from a file and then put the characters that has been read into this buf variable.
So read() function is reading at most n characters from a file ( we don’t know what file and how it’s reading from the file), and put x characters into char[] buf.

**Code**

    /**
     * @param buf Destination buffer
     * @param n   Maximum number of characters to read
     * @return    The number of characters read
     */

  public int read(char[] buf, int n) {
    
    int total = 0;
    char[] buf4 = new char[4]; // parameter for read4() function
    
    while(total < n) { // keep reading when haven't read n characters

      int count = read4(buf4);
      
      for (int i = 0; i < count && total < n; i++) { //read characters in buf4 and write it in buf

        buf[total] = buf4[i];
        total ++;
      }
      
      if (count < 4) break; // break when hit the end of the file
      
    }
    return total;
  }


**158. Read N Characters Given Read4 II - Call multiple times** Hard

Given a file and assume that you can only read the file using a given method read4, implement a method read to read n characters. Your method read may be called multiple times.

Method read4:

The API read4 reads 4 consecutive characters from the file, then writes those characters into the buffer array buf.

The return value is the number of actual characters read.

Note that read4() has its own file pointer, much like FILE *fp in C.

Definition of read4:

    Parameter:  char[] buf
    Returns:    int

Note: buf[] is destination not source, the results from read4 will be copied to buf[]
Below is a high level example of how read4 works:

File file("abcdefghijk"); // File is "abcdefghijk", initially file pointer (fp) points to 'a'

char[] buf = new char[4]; // Create buffer with enough space to store characters

read4(buf); // read4 returns 4. Now buf = "abcd", fp points to 'e'

read4(buf); // read4 returns 4. Now buf = "efgh", fp points to 'i'

read4(buf); // read4 returns 3. Now buf = "ijk", fp points to end of file

**Approach:**

because we can call this function multiple times, we should make the read4() buffer and related variables global, so that each call can retrieve info from them.e.g. previous call hasn't read all characters in temp buffer [ab'c_], so next call reads from 'c'

**Code:**

public class Solution extends Reader4 {

  //anything related to read4 buffer  
  private int tempPtr = 0; // pointer in temp buffer

  private int tempCt = 0;

  private char[] temp = new char[4];


  public int read(char[] buf, int n) { 

    int total = 0;

    while (total < n){

      if(tempPtr == 0) { // case 1: haven't read anything. case 2: all the characters in temp buffer were read

        tempCt = read4(temp);// fill the temp buffer
      }

      while(total < n && tempPtr < tempCt) { // keep copying to buf when haven't read n characters and there are still characters left in the temp buffer

        buf[total++] = temp[tempPtr++];
    }
      if (tempPtr == tempCt) tempPtr = 0; // reset tempPtr to 0 if have read all the characters in the temp buffer

      if (tempCt < 4) break; // break when hit the end of the file
    }

    return total;
  }

}

**438. Find All Anagrams in a String**

Given a string s and a non-empty string p, find all the start indices of p's anagrams in s.

Strings consists of lowercase English letters only and the length of both strings s and p will not be larger than 20,100.

The order of output does not matter.

Example 1:

Input:
s: "cbaebabacd" p: "abc"

Output:
[0, 6]

Explanation:
The substring with start index = 0 is "cba", which is an anagram of "abc".
The substring with start index = 6 is "bac", which is an anagram of "abc".


**Approach:** Sliding Window - Time O(|s| * 26) -> O(n)


**Code 1:**

class Solution {

    public List<Integer> findAnagrams(String s, String p) {
        
        List<Integer> res = new ArrayList<>();
        
        if (s.length() < p.length() || s.length() == 0 || p.length() == 0)    return res;
         
        int[] hash = new int[26];
        int count = 0; // number of desirable characters found in the window
        
        for (int i = 0; i < p.length(); i++){
            
            hash[p.charAt(i) - 'a']++;
        }
        
        for (int i = 0; i < s.length() ; i++) {
            
            hash[s.charAt(i) - 'a']--;
            if (hash[s.charAt(i) - 'a'] >= 0) { // if desirable, its current count in hash must > 0, so its count - 1 must >= 0
                count++;
            }
            
            if (i >= p.length()) { // beyond the window
                
                hash[s.charAt(i-p.length()) - 'a']++; // move the far left of the window to right by 1 by increasing its count by 1
                
                if (hash[s.charAt(i-p.length()) - 'a'] > 0) { 
                //If desirable, its current count in hash must >= 0, so +1 will make it > 0. 
                // if not desirable, its current count in hash must < 0, so +1 will make it <= 0. 
                    count--;
                }
            }
            if (count == p.length()) {
                res.add(i-p.length() + 1);
            }
            
        }
        
        return res;
    }
}

**3. Longest Substring Without Repeating Characters**

Given a string, find the length of the longest substring without repeating characters.

Example 1:

Input: "abcabcbb"

Output: 3 

Explanation: The answer is "abc", with the length of 3. 

**Approach:** Sliding window 

keep track of the left and right of the window, but how to update the left's value varies in the following three pieces of code

**Code 1:**  O(2n)

1 - when found a repeated character, found the index of its previous occurrence, and make left (l) to its value.

    public int lengthOfLongestSubstring(String s) {
        
        HashSet<Character> set = new HashSet<>();
        
        int l = 0;
        int len = 0;
        
        for (int r = 0; r < s.length() ; r++) {
            
            if (set.contains(s.charAt(r))) {
                
                len = Math.max(len, set.size()); // update len when a repeated char appears
                
                int index = s.indexOf(s.charAt(r), l);
                
                for (int j = l; j <= index; j++){
                    
                    set.remove(s.charAt(j));
                }
                
                l = index + 1;
                
            }
            
            set.add(s.charAt(r));
        }
        
        len = Math.max(len, set.size()); // update len when out of the for loop in case the current window hasn't reached a repeated char

        return len;
    }

**Code 2:** O(n)

1- use a hash map to record the latest index of char, so we can update the left without removing nodes 

    public int lengthOfLongestSubstring(String s) {
        
        int n = s.length(), ans = 0;
        Map<Character, Integer> map = new HashMap<>(); // current index of character
        // try to extend the range [i, j]
        for (int j = 0, i = 0; j < n; j++) {
            if (map.containsKey(s.charAt(j))) {
                int index = map.get(s.charAt(j));
                // if index is within the window, move i. otherwise it's unique in the window
                if (index >= i){
                    // cannot update max here only
                    i = index+1;
                }   
            }
            ans = Math.max(ans, j - i + 1);// update max at each position in case going out of the loop without hitting a repeated char
            map.put(s.charAt(j), j);
        }
        return ans;
    }


**395. Longest Substring with At Least K Repeating Characters **

Find the length of the longest substring T of a given string (consists of lowercase letters only) such that every character in T appears no less than k times.

Example 1:

Input:
s = “aaabb”, k = 3

Output: 3

The longest substring is “aaa”, as ‘a’ is repeated 3 times.

**Approach 1:** Recursion   Time worst case O(n^2), best case O(nlogn) if we always divide it into two halves. Space worst case O(n) best case O(lgn)

1- base case: the full string is desirable

2- traverse the string with a sliding window, when encounter a char of less frequency, make a recursion call on its left part and update the res

3-  then update the l, and r pointer

**Code:**

    public int longestSubstring(String s, int k) {
        
        if (s == null || s.length() == 0) return 0;
        int[] hash = new int[26];
        int len = 0, l = 0, r = 0;
        boolean fullString = true;
        // store the counts of each char
        for (int i = 0; i < s.length(); i++){    // O(n)
            int index = s.charAt(i) - 'a';
            hash[index]++;
        }
        // base case: if the full string is desirable
        for (int i = 0; i < 26; i++){  //O(1)
            if (hash[i] > 0 && hash[i] < k){
                fullString = false;
                break;
            }
        }
        if (fullString == true) return s.length();
        
        while (r < s.length()){  // O(n）
            if (hash[s.charAt(r) - 'a'] < k) {
                len = Math.max(len, longestSubstring(s.substring(l, r), k));
                l = r + 1;
            }
            r++;
        }
        // in case we didn't reach an undesirable char 
        len = Math.max(len, longestSubstring(s.substring(l), k));
        return len;
    }


**125. Valid Palindrome**

Given a string, determine if it is a palindrome, considering only alphanumeric characters and ignoring cases.

Note: For the purpose of this problem, we define empty string as valid palindrome.

Example 1:

Input: "A man, a plan, a canal: Panama"
Output: true

Example 2:

Input: "race a car"
Output: false

**Approach:**

- Two pointers from the start and end

- Originally I used two while loops inside the outer while loop to find valid characters from two ends, then check if they are equal. However, in cases like ",." the start pointer goes out of bounds after its while loop, and same for the end pointer, which leads to outOfBounds error when checking their values.

- To avoid this problem, use else if statements to update pointers one step at a time, so that each time a pointer is updated, we check its validity right away.

**Code:**

    public boolean isPalindrome(String s) {
        
        s = s.toLowerCase();
        
        int i = 0;
        int j = s.length() - 1;
        
        while (i < j && i < s.length() && j >= 0) {
            
            if (!(Character.isDigit(s.charAt(i)) || Character.isLetter(s.charAt(i)))) {
                // if(!((s.charAt(i) >= 'A' && s.charAt(i) <= 'Z') || (s.charAt(i) >= '0' && s.charAt(i) <= '9') || (s.charAt(i) >= 'a' && fst <= 'z')))
                i++;
            } 
            else if (!(Character.isDigit(s.charAt(j)) || Character.isLetter(s.charAt(j)))){
                
                j--;
            }    
            else if (s.charAt(i) == s.charAt(j)){
                i++;
                j--;
            }
            else return false;
        }
        
        return true;
    }

**76. Minimum Window Substring** Hard

Given a string S and a string T, find the minimum window in S which will contain all the characters in T in complexity O(n).

Example:

Input: S = "ADOBECODEBANC", T = "ABC"
Output: "BANC"
Note:

If there is no such window in S that covers all characters in T, return the empty string "".
If there is such window, you are guaranteed that there will always be only one unique minimum window in S.

**Approach:** sliding window - two pointers   

1- we keep track of the start and end of the window l and r = 0

2- use a hashMap to store chars in target and their counts

3- keep expand the window by moving r forward until all the chars in target are included in window

4- now save current window and try contract the window by moving l forward. 

5- we also need an int to keep track of how many unique chars in t are present in the current window in its desired frequency. we need to update it when necessary while expanding and contracting the window


**Code:** two HashMaps  Time O(S + T) - Space O(T) 

class Solution {

    public String minWindow(String s, String t) {

        //The Integer.intValue() is used to get the primitive int value of Integer. 
        //The other test cases pass for you because the int values are low and the 
        //auto-unboxing feature of java does the value comparison for you. 
        //But for this one test case the int values are pretty large and hence it leads 
        //to object comparison instead of the value comparison which is not what we want.
        
        if (s == null || s.length() == 0 || t == null || t.length() == 0) return ""; 
        
        HashMap<Character, Integer> map = new HashMap<>();// Character -> count in t
        HashMap<Character, Integer> window = new HashMap<>(); // Character -> count in window
        
        int l = 0, r = 0, complete = 0;
        // complete is used to keep track of how many unique characters in t
        // are present in the current window in its desired frequency.
       
        int[] res = {Integer.MAX_VALUE, 0, 0}; // length of window, start, end. returning string not the length only
        
        // store the chars in t and their counts
        for (int i = 0; i < t.length(); i++){
            char c = t.charAt(i);
            map.put(c, map.getOrDefault(c, 0) + 1);
        }
        
        while (r < s.length()){
            char c = s.charAt(r);// get cur c
            if (map.containsKey(c)){ // if appears in t
                window.put(c, window.getOrDefault(c, 0) + 1); // add or update count in window
                if (window.get(c).intValue() == map.get(c).intValue()){// found all its occurrences needed 
            
                    complete++;
                }
            }
            
            // while the window is desirable, try contract
            while (l <= r && complete == map.size()){ 
                // save cur state
                int len = r - l + 1;
                if ( len < res[0]){
                    res[0] = len;
                    res[1] = l;
                    res[2] = r;
                }
                
                if (window.containsKey(s.charAt(l))) { // since window only contains desirable chars
                    window.put(s.charAt(l), window.get(s.charAt(l)) - 1);// update l's count in window
                    if (window.get(s.charAt(l)).intValue() < map.get(s.charAt(l)).intValue()){
                        complete--;
                    }
                }
                
                // contract
                l++;
                
            }
            
            // expand 
            r++;
        }
        
        return (res[0] == Integer.MAX_VALUE) ? "" : s.substring(res[1], res[2]+1);
    }
}

**Code2: Optimized**  One HashMap  Time O(S + T) - Space O(T) similar to 438

class Solution {
    public String minWindow(String s, String t) {
        
        if (s == null || s.length() == 0 || t == null || t.length() == 0) return ""; 
        
        HashMap<Character, Integer> map = new HashMap<>();// Character -> count in t. 
        
        int l = 0, r = 0, complete = 0;
        // complete is used to keep track of how many unique characters in t
        // are present in the current window in its desired frequency.
       
        int[] res = {Integer.MAX_VALUE, 0, 0}; // length of window, start, end.
        
        // store the chars in t and their counts
        for (int i = 0; i < t.length(); i++){
            char c = t.charAt(i);
            map.put(c, map.getOrDefault(c, 0) + 1);
        }
        
        while (r < s.length()){
            char c = s.charAt(r);// get cur c
            if (map.containsKey(c)){ // if appears in t
                map.put(c, map.get(c) - 1); // decrease the count by 1 when encounter one
                if (map.get(c) == 0){// found all its occurrences desired 
            
                    complete++;
                }
            }
            
            // while the window is desirable, try contract
            while (l <= r && complete == map.size()){ 
                // save cur state
                int len = r - l + 1;
                if ( len < res[0]){
                    res[0] = len;
                    res[1] = l;
                    res[2] = r;
                }
                char tc = s.charAt(l);
                if (map.containsKey(tc)){// cannot use int[26] because now map[i]=0 can mean doesn't contain the ch or ch is completed
                    map.put(tc, map.get(tc) + 1);
                    if (map.get(tc) > 0){
                        complete--;
                    }
                }
                
                // contract
                l++;
                
            }
            
            // expand when can't contract anymore
            r++;
        }
        
        return (res[0] == Integer.MAX_VALUE) ? "" : s.substring(res[1], res[2]+1);
    }
}



**266. Palindrome Permutation**

Given a string, determine if a permutation of the string could form a palindrome.

Example 1:

Input: "code"
Output: false

Example 2:

Input: "aab"
Output: true

**Code:**

    public boolean canPermutePalindrome(String s) {
        
        HashMap <Character, Integer> map = new HashMap<>();
        
        for (int i = 0; i < s.length(); i++){
            
            int count = map.getOrDefault(s.charAt(i), 0) + 1;
            map.put(s.charAt(i),count);
        }
        
        int count = 0;
        for (Character c : map.keySet()) {
            
            if (map.get(c) % 2 == 1){
                count++;
                if ((s.length() % 2 == 1 && count > 1) || (s.length() % 2 == 0 && count > 0)){ //when length is even number, there is at least 1 char that is of odd size.
                    return false;
                }
            }        
        }
        
        
        return true;
    }

**647. Palindromic Substrings** Medium

Given a string, your task is to count how many palindromic substrings in this string.

The substrings with different start indexes or end indexes are counted as different substrings even they consist of same characters.

Example 1:

Input: "abc"
Output: 3
Explanation: Three palindromic strings: "a", "b", "c".
 

Example 2:

Input: "aaa"
Output: 6
Explanation: Six palindromic strings: "a", "a", "a", "aa", "aa", "aaa".
 

Note:

The input string length won't exceed 1000.

**Code:**

class Solution {
    
    int res = 0;
    public int countSubstrings(String s) {
        
        if (s == null || s.length() == 0) return 0;
        
        
        for (int i = 0; i < s.length(); i++){ // start from 0 instead of 1, otherwise will skip the substring having the 1st character as its single member.
            expandFromCenter(s, i, i);
            expandFromCenter(s, i-1, i);
        }
        return res;
    }
    
    public void expandFromCenter(String s, int i, int j){ // O(n)
        
        
        while (i >=0 && j < s.length() && s.charAt(i) == s.charAt(j)){
            res++;
            i--;
            j++;
            
        }
        
    }
}



**5. Longest Palindromic Substring**

Given a string s, find the longest palindromic substring in s. You may assume that the maximum length of s is 1000.

Example 1:

Input: "babad"
Output: "bab"

Note: "aba" is also a valid answer.

Example 2:

Input: "cbbd"
Output: "bb"

**Approach:** Time O(n^2), Space O(1)

Since expanding a palindrome around its center could take O(n) time, the overall complexity is O(n^2)

We observe that a palindrome mirrors around its center. Therefore, a palindrome can be expanded from its center, and there are only 2n−1 such centers.

You might be asking why there are 2n−1 but not 2n centers? The reason is the center of a palindrome can be in between two letters. Such palindromes have even number of letters (such as "abba") and its center are between the two 'b's.

**Code:**

    public String longestPalindrome(String s) {
        
        if (s == null || s.length() == 0) return "";
        
        int start = 0;
        int end = 0;
        int len = 0; // or = 1
        
        // there are 2n-1 centers in a string of size n, cuz the center can at one character or between two characters
        // for each center, we try to expand it, and compare its length to the current maxLen
        for (int i = 0; i < s.length(); i++){ 
            
            int lenOdd = expandFromCenter(s, i, i); // center is at the character on position i
            int lenEven = expandFromCenter(s, i- 1, i); // center is between character(i) and character(i-1)
            
            if (lenOdd > len) {
                
                start = i - lenOdd/2;
                end = i + lenOdd/2;
                len = lenOdd;
            }
            
            if (lenEven > len){
                
                start = i - lenEven/2;
                end = i + lenEven/2 - 1;
                len = lenEven;
            }
        }
        
        return s.substring(start, end + 1);
        
        
    }
    
    public int expandFromCenter(String s, int start, int end){
        
        int i = start;
        int j = end;
        
        int maxLen = 1; 
        
        while (i >=0 && j < s.length() && s.charAt(i) == s.charAt(j)){
            
            maxLen = j - i + 1;
            i--;
            j++;
            
        }
        
        return maxLen;
    }

9. Palindrome Number

Determine whether an integer is a palindrome. An integer is a palindrome when it reads the same backward as forward.

Example 1:

Input: 121
Output: true

Example 2:

Input: -121
Output: false

Explanation: From left to right, it reads -121. From right to left, it becomes 121-. Therefore it is not a palindrome.

Example 3:

Input: 10
Output: false
Explanation: Reads 01 from right to left. Therefore it is not a palindrome.

**Code:**

    public boolean isPalindrome(int x) {
        
        
        //if the last digit of the number is 0, in order to be a palindrome,
        // the first digit of the number also needs to be 0.
        // Only 0 satisfy this property.
        if(x < 0 || (x % 10 == 0 && x != 0)) return false;
        
        int res = 0; // the reverted number
        
        // faster than reversing the entire number with [while(x != 0)]. Only need to run half of the number 

        while(x > res) { // break when x = res (even length: 1221) OR when x < res (12|321; 5|522; 22|55) 
            
            res = res * 10 + x % 10;
            x /= 10;
        }
        
        // When the length is an odd number, we can get rid of the middle digit by revertedNumber/10
        // For example when the input is 12321, at the end of the while loop we get x = 12, revertedNumber = 123,
        // since the middle digit doesn't matter in palindrome(it will always equal to itself), we can simply get rid of it.
        
        return x == res || x == res/10;
    }


**131. Palindrome Partitioning**

Given a string s, partition s such that every substring of the partition is a palindrome.

Return all possible palindrome partitioning of s.

Example:

Input: "aab"

Output:
[
  ["aa","b"],
  ["a","a","b"]
]

**Approach:** Backtracking + DFS

1- starting from the head(l=0) of the string, check if the subString(l, i) (i = l ~ s.length-1) is palindrome. If yes, add this substring to auxiliary list, and call the function itself on the rest of the string

**Code:**

class Solution {
    
    List<List<String>> result = new ArrayList<>();
    
    public List<List<String>> partition(String s) {
        helper(s, 0, new ArrayList<>());
        return result;
    }
    
    public void helper(String s, int index, List<String> combination){
        
        if (index == s.length()) { //when hit the end of s
            //add the entire aux list to res
            result.add(new ArrayList<>(combination));//cannot add combination directly cuz we are emptying combination at the end of each loop
            return;
        }

        for (int i = index; i < s.length(); i++) {

            if (isValid(s.substring(index, i + 1))) {
                combination.add(s.substring(index, i + 1));
                // keep partitioning the rest
                helper(s, i + 1, combination);
                combination.remove(combination.size() - 1);//remove each element from end in order to empty the list
            }

        }
    }
    
    public boolean isValid(String s){
        if(s.length() == 1){
            return true;
        }
        int left  = 0;
        int right = s.length() - 1;
        
        while(left < right){
            if(s.charAt(left) != s.charAt(right)){
                return false;
            }
            left++;
            right--;
        }
        
        return true;
    }
}

**20. Valid Parentheses**

Given a string containing just the characters '(', ')', '{', '}', '[' and ']', determine if the input string is valid.

An input string is valid if:

Open brackets must be closed by the same type of brackets.
Open brackets must be closed in the correct order.
Note that an empty string is also considered valid.

Example 1:

Input: "()"
Output: true
Example 2:

Input: "()[]{}"
Output: true


**Code:**

public boolean isValid(String s) {
       Stack<Character> stack = new Stack<>();
    for (int i = 0; i < s.length(); i++) {
        switch (s.charAt(i)) {
            case '(':
                stack.push('(');
                break;
            case '{':
                stack.push('{');
                break;
            case '[':
                stack.push('[');
                break;
            case ')':
                if (stack.size() == 0 || stack.pop() != '(')
                    return false;
                break;
            case '}':
                if (stack.size() == 0 || stack.pop() != '{')
                    return false;
                break;
            case ']':
                if (stack.size() == 0 || stack.pop() != '[')
                    return false;
                break;                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     
        }
    }
    return stack.isEmpty();
    }
}

**22. Generate Parentheses**

Given n pairs of parentheses, write a function to generate all combinations of well-formed parentheses.
                       
For example, given n = 3, a solution set is:

[

  "((()))",

  "(()())",

  "(())()",

  "()(())",

  "()()()"

]


**Approach:** Time (no need to know) Space O(n)

1- keeping track of the number of opening and closing brackets we have placed so far.

2- We can start an opening bracket if we still have one (of n) left to place. And we can start a closing bracket if number of closing brackets is less than number of opening brackets

**Code:**

public List<String> generateParenthesis(int n) {
        
        List<String> ans = new ArrayList();
        backtrack(ans, "", 0, 0, n);
        return ans;
    }
    
    public void backtrack(List<String> ans, String cur, int open, int close, int max){
        if (cur.length() == max * 2) { 
            ans.add(cur);
            return;
        }

        if (open < max)
            backtrack(ans, cur+"(", open+1, close, max);
        if (close < open)
            backtrack(ans, cur+")", open, close+1, max);
    }

32. Longest Valid Parentheses

Given a string containing just the characters '(' and ')', find the length of the longest valid (well-formed) parentheses substring.

Example 1:

Input: "(()"
Output: 2
Explanation: The longest valid parentheses substring is "()"

**Approach**

This problem can be solved by using Dynamic Programming. We make use of a dp array where ith element of dp represents the length of the longest valid substring ending at ith index. We initialize the complete dp array with 0's. Now, it's obvious that the valid substrings must end with ‘)’. This further leads to the conclusion that the substrings ending with ‘(’ will always contain '0' at their corresponding dp indices. Thus, we update the dp array only when ‘)’ is encountered.

**Code:**

public int longestValidParentheses(String s) {
        
        int max = 0;
        int dp[] = new int[s.length()];
        
        for (int i = 1; i < s.length(); i++) {
            
            if (s.charAt(i) == ')') {
                //string looks like ".......()"
                //dp[i]=dp[i-2]+2  (dp[i-1] must be 0)
                
                if (s.charAt(i - 1) == '(') {
                    // check if i-2 < 0
                    dp[i] = (i >= 2 ? dp[i - 2] : 0) + 2;
                    
                } else if (i - dp[i - 1] > 0 && s.charAt(i - dp[i - 1] - 1) == '(') {
                // string looks like ".......))" 

                //if s[i - dp[i - 1] - 1] = ‘(’： if the 2nd last ‘)’ was a part of a valid substring (Sub)，
                
                // for the last ‘)’ to be a part of a larger substring(Sub'), there must be a corresponding starting '(' which lies before the valid substring(Sub) of which the 2nd last ‘)’ is a part: (s.charAt(i - dp[i - 1] - 1) == '(')

                //dp[i]= dp[i−1]+2+dp[i−dp[i−1]−2]: length of Sub + 2 + length of the valid substring ending at the index before Sub'.   "...((...lenOfSub....))"
                    
                    dp[i] = dp[i - 1] + 2 + ((i - dp[i - 1]) >= 2 ? dp[i - dp[i - 1] - 2] : 0);
                }
                max = Math.max(max, dp[i]);
            }
        }
        return max;
    }

**Code2**

    public int longestValidParentheses(String s) {
        // )()())        (()())
        // 002040        002046
        if (s == null || s.length() == 0) return 0;
        int[] dp = new int[s.length()]; // longest valid parentheses till cur position
        dp[0] = 0;
        int max = 0;
        
        for (int i = 1; i < s.length(); i++){
            if (s.charAt(i) == ')'){
                if (s.charAt(i-1) == '('){ //....(
                    dp[i] = (i>=2) ? dp[i-2] + 2 : 2; // ....()
                }
                else { // ....)
                    int j = i - dp[i-1] - 1; //  ()() ')' -> j = -1
                    if (j >= 0 && s.charAt(j) == '('){ // () '(' ()() ')'
                        dp[i] = (j-1>=0) ? dp[i-1]+2+dp[j-1] : dp[i-1]+2;
                    }
                }
            }
            // else '(' -> default 0
            
            max = Math.max(max, dp[i]);
        
        }
        return max;
    }


**392. Is Subsequence**

Given a string s and a string t, check if s is subsequence of t.

You may assume that there is only lower case English letters in both s and t. t is potentially a very long (length ~= 500,000) string, and s is a short string (<=100).

A subsequence of a string is a new string which is formed from the original string by deleting some (can be none) of the characters without disturbing the relative positions of the remaining characters. (ie, "ace" is a subsequence of "abcde" while "aec" is not).

Follow up:

If there are lots of incoming S, say S1, S2, ... , Sk where k >= 1B, and you want to check one by one to see if T has its subsequence. In this scenario, how would you change your code?

**Code:**

public boolean isSubsequence(String s, String t) {
        
        for (int i  = 0; i < s.length(); i++){
            
            int index = t.indexOf(s.charAt(i));
            
            if (index < 0 ) return false;
            
            t = t.substring(index+1);
        }
        
        return true;
    }

**Follow up** 说如果有大量的字符串s，问我们如何进行优化。那么既然字符串t始终保持不变，我们就可以在t上做一些文章。子序列虽然不需要是连着的子串，但是字符之间的顺序是需要的，那么我们可以建立字符串t中的每个字符跟其位置直接的映射，由于t中可能会出现重复字符，所以把相同的字符出现的所有位置按顺序加到一个数组中，所以就是用 HashMap 来建立每个字符和其位置数组之间的映射。然后遍历字符串s中的每个字符，对于每个遍历到的字符c，我们到 HashMap 中的对应的字符数组中去搜索，由于位置数组是有序的，我们使用二分搜索来加快搜索速度，这里需要注意的是，由于子序列是有顺序要求的，所以需要一个变量 pre 来记录当前匹配到t字符串中的位置，对于当前s串中的字符c，即便在t串中存在，但是若其在位置 pre 之前，也是不能匹配的。所以我们可以使用 uppper_bound() 来二分查找第一个大于 pre 的位置，若不存在，直接返回 false，否则将 pre 更新为二分查找的结果并继续循环即可：


    public boolean isSubsequence(String s, String t) {
        
        HashMap<Character, List<Integer>> map = new HashMap<>();
        
        for (int i = 0; i < t.length(); i++) {
            
            if (!map.containsKey(t.charAt(i))) {
                
                map.put(t.charAt(i), new ArrayList());
            }
            
            List<Integer> list = map.get(t.charAt(i));
            list.add(i);
            map.put(t.charAt(i), list);
        }
    
        int latest = -1;
        
        for (int i  = 0; i < s.length(); i++){
            
            List<Integer> list = map.get(s.charAt(i));
            
            if (list == null) return false; // does not contain such character
            
            for (int j = 0; j < list.size(); j++) { // better use binary search cuz it's ordered
                
                if (list.get(j) > latest) {
                    
                    latest = list.get(j);
                    break;
                }
                
                 if (j == list.size() -1) return false;
            }
            
            
        }
        
        return true;
    }

**833. Find And Replace in String** Medium

given string S, we will perform some replacement operations that replace groups of letters with new ones (not necessarily the same size).

Each replacement operation has 3 parameters: a starting index i, a source word x and a target word y.  The rule is that if x starts at position i in the original string S, then we will replace that occurrence of x with y.  If not, we do nothing.

For example, if we have S = "abcd" and we have some replacement operation i = 2, x = "cd", y = "ffff", then because "cd" starts at position 2 in the original string S, we will replace it with "ffff".

Using another example on S = "abcd", if we have both the replacement operation i = 0, x = "ab", y = "eee", as well as another replacement operation i = 2, x = "ec", y = "ffff", this second operation does nothing because in the original string S[2] = 'c', which doesn't match x[0] = 'e'.

All these operations occur simultaneously.  It's guaranteed that there won't be any overlap in replacement: for example, S = "abc", indexes = [0, 1], sources = ["ab","bc"] is not a valid test case.

Example 1:

Input: S = "abcd", indexes = [0,2], sources = ["a","cd"], targets = ["eee","ffff"]

Output: "eeebffff"

Explanation: "a" starts at index 0 in S, so it's replaced by "eee".

"cd" starts at index 2 in S, so it's replaced by "ffff".

**Approach:**

- we cannot use a stringBuilder and call replace() on it because it will mess up the indices in S.

- so we have to first traversal indices to see from which indexes we need to perform a replacement operation

**Code:**

    public String findReplaceString(String S, int[] indexes, String[] sources, String[] targets) {
        int N = S.length();
        int[] match = new int[N];
        Arrays.fill(match, -1); // we need to know the index of starting point, so cannot make it boolean

        for (int i = 0; i < indexes.length; ++i) {
            int ix = indexes[i];
            if (S.substring(ix, ix + sources[i].length()).equals(sources[i])) // check if the substring matches corresponding word in sources
                match[ix] = i;
        }

        StringBuilder ans = new StringBuilder();
        int ix = 0;
        while (ix < N) {
            if (match[ix] >= 0) { // check if a replacement needs to be performed
                ans.append(targets[match[ix]]); // append the word in targets
                ix += sources[match[ix]].length(); // jump by the length of the corresponding word in sources since all operations happen simultaneously
            } else {
                ans.append(S.charAt(ix++)); // append the word in original S
            }
        }
        return ans.toString();
    }

**418. Sentence Screen Fitting** Medium

Given a rows x cols screen and a sentence represented by a list of non-empty words, find how many times the given sentence can be fitted on the screen.

Note:

A word cannot be split into two lines.
The order of words in the sentence must remain unchanged.
Two consecutive words in a line must be separated by a single space.
Total words in the sentence won't exceed 100.
Length of each word is greater than 0 and won't exceed 10.
1 ≤ rows, cols ≤ 20,000.

Example 1:

Input:
rows = 2, cols = 8, sentence = ["hello", "world"]

Output: 
1

Explanation:
hello---
world---

The character '-' signifies an empty space on the screen.

**Approach:**

1- the answer should be the total number of words fitted on screen/length of the sentence

2- to get the total number of words we can first get: for each row how many words can be fitted

3- to get that, we can first figure out: how many words can fit in one row starting at each word, since the starting word for each row varies.

**Code:**

class Solution {
    public int wordsTyping(String[] sentence, int rows, int cols) {
        
        int n = sentence.length;
        int[] wordLens = new int[n];// the length of each word
        int[] dp = new int[n]; //how many words can fit in one row starting at each word
        
        for (int i = 0; i < n; i++){
            wordLens[i] = sentence[i].length();
        }
        
        for (int i = 0; i < n; i++){
            dp[i] = wordCountForRow(wordLens, i, cols);
        }
        int count = 0;
        int startIndex = 0;
        for (int i = 0; i < rows; i++){ // for each row how many words can be fitted
            count += dp[startIndex];
            startIndex += dp[startIndex];
            startIndex %= n; // starting point for the next row
        }
        
        return count/n; // total number of words/length of the String[]
        
    }
    
    public int wordCountForRow(int[] wordLens, int start, int cols){
        
        int curLen = 0;
        int i = start; // index of the current word
        int res = 0; // number of words
        while (curLen < cols){
            curLen += wordLens[i];
            if (curLen > cols){
                return res;
            }
            curLen++; // space
            i++;
            res++;
            
            if (i == wordLens.length) { // when we have processed the last word in the sentence
                i = 0;
            }
        }
        return res;
    }
    
}


**68. Text Justification** Hard

Given an array of words and a width maxWidth, format the text such that each line has exactly maxWidth characters and is fully (left and right) justified.

You should pack your words in a greedy approach; that is, pack as many words as you can in each line. Pad extra spaces ' ' when necessary so that each line has exactly maxWidth characters.

Extra spaces between words should be distributed as evenly as possible. If the number of spaces on a line do not divide evenly between words, the empty slots on the left will be assigned more spaces than the slots on the right.

For the last line of text, it should be left justified and no extra space is inserted between words.

Note:

A word is defined as a character sequence consisting of non-space characters only.

Each word's length is guaranteed to be greater than 0 and not exceed maxWidth.

The input array words contains at least one word.

Example 1:

Input:
words = ["This", "is", "an", "example", "of", "text", "justification."]
maxWidth = 16

Output:
[
   "This    is    an",
   "example  of text",
   "justification.  "
]

Example 2:

Input:

words = ["What","must","be","acknowledgment","shall","be"]
maxWidth = 16

Output:
[
  "What   must   be",
  "acknowledgment  ",
  "shall be        "
]
        
**Code:**

class Solution {
    public List<String> fullJustify(String[] words, int maxWidth) {
        //Rules:
        // 1. greedy, put as many words as possible in each line
        // 2. if last line or only one word, no space between words. extra spaces are all on the right
        // 3. if not last line, gaps evenly split remaining spaces. no tailing spaces after last word
        // 4. if can't evenly split, left gaps have more space than right ones

        List<String> res = new ArrayList<>();
        int n = words.length;
        int begin = 0; // beginning index of current row
        
        while (begin < n){
            // each line has at least one word
            int totalChar = words[begin].length();
            int next = begin + 1; 

            // try to fit as many words as possible within maxWidth
            while (next < n){
                if (totalChar + 1 + words[next].length() > maxWidth)  break;
                totalChar += 1 + words[next].length(); // fit in the current word
                next++;
            }
            
            StringBuilder sb = new StringBuilder();
            
            // if this is the last line or only one word is fitted in this row
            if (next == n || begin == next - 1) {
                // no space in between
                for (int i = begin; i < next -1; i++){
                    sb.append(words[i]);
                    sb.append(' ');
                }
                // append last word without tailing spaces
                sb.append(words[next-1]);
                // add extra space on the right
                while (sb.length() < maxWidth){
                    sb.append(' ');
                }
            }
            else {// not last line
                // how many gaps we need to fill
                int gaps = next - 1 - begin;
                // totalChar includes one ' ' between words already
                int space = (maxWidth - totalChar) / gaps;  // space for each gap
                int rest = (maxWidth - totalChar) % gaps;  // if cannot assign spaces evenly
                
                for (int i = begin; i < next-1; i++){
                    sb.append(words[i]);
                    sb.append(' ');
                    // offset: (i-begin) < rest for the left ones
                    for (int j = 0; j < space + (i - begin < rest ? 1 : 0); j++){
                        sb.append(' ');
                    }
                }
                // append the last word without tailing spaces
                sb.append(words[next-1]);
                
            }
            res.add(sb.toString());
            begin = next;
        }
        return res;
    }
}

**767. Reorganize String** Medium

Given a string S, check if the letters can be rearranged so that two characters that are adjacent to each other are not the same.

If possible, output any possible result.  If not possible, return the empty string.

Example 1:

Input: S = "aab"
Output: "aba"
Example 2:

Input: S = "aaab"
Output: ""
Note:

S will consist of lowercase letters and have length in range [1, 500].

**Code:**

class Solution {

    //1. get the count of each unique char
    //2. if any count is more than half of the length of S, S cannot be rearranged.
    //3. use priority queue to store chars descendingly in the order of frequency
    //4. fill the odd positions and then even positions of res array
    //5. fill with all occurrances of one char and then the next 
        // aaabbc: 
        // pop a: a_a_a_
        // pop b: ababa_
        // pop c: ababac

    public String reorganizeString(String S) {
        
        if (S.length() <= 1) return S;
        
        int[] counts = new int[26];
        PriorityQueue<Character> pq = new PriorityQueue<>((x,y) -> counts[y-'a'] - counts[x-'a']);
        
        for (char c : S.toCharArray()){
            counts[c-'a']++;
        }
        int limit = S.length()/2 + S.length()%2; // if odd number, get the ceiling e.g."aa b" -> limit = 2
        
        for (int i = 0; i < 26; i++){
            if (counts[i] > limit){
                return "";
            }
            if (counts[i] > 0){
                pq.add((char)('a' + i));
            }
            
        }
        
        char[] res = new char[S.length()];
        // first fill odd positions then even positions
        int index = 0;
        while(!pq.isEmpty()){
            char ch = pq.poll();
            for (int i = 0; i < counts[ch-'a']; i++){ // fill with all occurrences of current char
                if (index >= S.length()){
                    index = 1; // start filling even positions
                }
                res[index] = ch;
                System.out.println("filling " + res[index]);
                index += 2;
            }
        }
        
    
        return String.valueOf(res);
    }
}