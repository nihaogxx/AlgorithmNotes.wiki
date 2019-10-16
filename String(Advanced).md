**157.Read N Characters Given Read4**

Problem:
The API: int read4(char *buf) reads 4 characters at a time from a file.

The return value is the actual number of characters read. For example, it returns 3 if there is only 3 characters left in the file.

By using the read4 API, implement the function int read(char *buf, int n) that reads n characters from the file.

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
      
      for (int i = 0; i < count && total < n; i ++) { //read characters in buf4 and write it in buf

        buf[total] = buf4[i];
        total ++;
      }
      
      if (count < 4) break; // break when hit the end of the file
      
    }
    return total;
  }


**248.Strobogrammatic Number III**

Example 1

Input: "filetestbuffer"

read(6)
read(5)
read(4)
read(3)
read(2)
read(1)
read(10)

Output:

6, buf = "filete"

5, buf = "stbuf"
3, buf = "fer"
0, buf = ""
0, buf = ""
0, buf = ""
0, buf = ""

**Code:**

  //because we can call this function multiple times, we should make the read4() buffer and related variables global
  // so that each call can retrieve info from them.

  private int tempPtr = 0;
  private int tempCt = 0;
  private char[] temp = new char[4];


  public int read(char[] buf, int n) {

    int total = 0;

    while (total < n){

      if(tempPtr == 0) { // case 1: haven't read anything. case 2: all the characters in temp buffer were read

        tempCt = read4(temp);
      }

      while(total < n && tempPtr < tempCt) { // keep copying to buf when haven't read n characters and there are still characters left in the temp buffer

        buf[total++] = temp[tempPtr++];
    }
      if (tempPtr == tempCt) tempPtr = 0; // reset tempPtr to 0 if have read all the characters in the temp buffer

      if (tempCt < 4) break; // break when hit the end of the file
    }

    return total;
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

**Approach 1:** Time O(|s| - |p|)* P) -> O(n^2)

1- get substrings and compare with p

**Code:**

    public List<Integer> findAnagrams(String s, String p) {
        
        List<Integer> res = new ArrayList<>();
        
        if (s.length() < p.length() || s.length() == 0 || p.length() == 0)    return res;
         
        int[] hash = new int[26];
        
        for (int i = 0; i < p.length(); i++){
            
            hash[p.charAt(i) - 'a']++;
        }
        
        for (int i = 0; i <= s.length() - p.length(); i++) {
            
            String str = s.substring(i, p.length() + i);
            
            int[] arr = new int[26];
            
            for (int j = 0; j < str.length(); j++) {
                
                arr[str.charAt(j) - 'a']++;
            }
            
            if (Arrays.equals(hash, arr)) {
                
                res.add(i);
            }
        }
        
        return res;
    }

**Approach 2:** Sliding Window - Time O(|s| * 26) -> O(n)

1- use one hash to record the counts of characters in p, and another hash for characters in the window

2- after move the window to the right by 1, remove the far left character by decreasing its count by 1

3- compare the two hashes

**Code 1:**

    public List<Integer> findAnagrams(String s, String p) {
        
        List<Integer> res = new ArrayList<>();
        
        if (s.length() < p.length() || s.length() == 0 || p.length() == 0)    return res;
         
        int[] hash = new int[26];
        int[] tempHash = new int[26];
        
        for (int i = 0; i < p.length(); i++){
            
            hash[p.charAt(i) - 'a']++;
        }
        
        for (int i = 0; i < s.length() ; i++) {
            
            if (i >= p.length()) { // beyond the window
                
                tempHash[s.charAt(i-p.length()) - 'a']--; // move the far left of the window to right by 1 by decreasing its count by 1
            }
            
            tempHash[s.charAt(i) - 'a']++; 
            
            
            if (Arrays.equals(hash, tempHash)) {
                
                res.add(i - p.length() + 1);
            }
        }
        
        return res;
    }


**Code 2:**

public List<Integer> findAnagrams(String s, String p) {
        
        if (s.length() < p.length()) {
            return new ArrayList<Integer>();
        }
    
        char[] sArr = s.toCharArray();
        char[] pArr = p.toCharArray();
    
        int[] hash = new int[26];
    
        for (int i = 0; i < pArr.length; ++i) {
            hash[pArr[i] - 'a']++;
        }
    
        List<Integer> results = new ArrayList<>();
    
        int l = 0, count = 0, pLength = p.length();
        
        for (int r = 0; r < sArr.length; ++r) {
            
            hash[sArr[r] - 'a']--;
        
            if (hash[sArr[r] - 'a'] >= 0) {
                count++;
            }
        
            if (r > pLength - 1) { // beyond the window
                
                hash[sArr[l] - 'a']++; // remove the left by increasing its count by 1
            
                // if after adding one to the count of the character at l, there is left to use (>0), then it means it was counted as part of a anagram and the new character !equals it 

                if (hash[sArr[l] - 'a'] > 0) { 
                    count--;
                }
            
                l++;
            }
        
            if (count == pLength) {
                results.add(l);
            }
        }
    
        return results;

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

**Code 2:** O（2n）

1 - when found a repeated char, remove the head of the window one by one till the char is not contained

public int lengthOfLongestSubstring(String s) {
        
        int n = s.length();
        Set<Character> set = new HashSet<>();
        int ans = 0, i = 0, j = 0;
        while (i < n && j < n) {
            // try to extend the range [i, j]
            if (!set.contains(s.charAt(j))){// case 1：i moved to right by 1, and the current char at i is unique. case 2: the head of the window is removed, and now the repeated char is not contained

                set.add(s.charAt(j++));
                ans = Math.max(ans, j - i);
            }
            else {// when hit a repeated char, remove the head of the window and see if it still contains the char. the right (j) remain the same. keep removing till the char is not contained.

                set.remove(s.charAt(i++));
            }
        }
        return ans;
    }

**Code 3:** O(n)

1- use a hash map to record the latest index of char, so we can update the left without removing nodes 

    public int lengthOfLongestSubstring(String s) {
        int n = s.length(), ans = 0;
        Map<Character, Integer> map = new HashMap<>(); // current index of character
        // try to extend the range [i, j]
        for (int j = 0, i = 0; j < n; j++) {
            if (map.containsKey(s.charAt(j))) {

                // when hit a repeated char, get its index in the map, if the left < this index, then set left to the value of the index, if left > this index, it means the previous occurrence is beyond the window, so the left remains
                i = Math.max(map.get(s.charAt(j)) + 1, i); 
            }
            ans = Math.max(ans, j - i + 1);
            map.put(s.charAt(j), j); // track the most recent occurrence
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

**Approach 1:** Recursion

首先先遍历统计字符的数量，然后寻找第一个出现不超过k次的字符，从这个字符分成左右两个子串，递归判断，直至找到最大值

可能是test case 更新了，所以递归做法会超时

**Code:**

public int longestSubstring(String s, int k) {
	    return longestSubstringSub(s, k, 0, s.length() - 1);
	}
 
	private int longestSubstringSub(String s, int k, int start, int end){
	    if(start > end) return 0;
	    int[] count = new int[26];
	    for(int i = start; i <= end; i++){
	        count[s.charAt(i) - 'a']++;
	    }
	    for(int i = 0; i < 26; i++){
	        if(count[i] > 0 && count[i] < k){
	            int pos = s.indexOf((char)(i + 'a'), start);
	            return Math.max(longestSubstringSub(s, k, start, pos - 1), longestSubstringSub(s, k, pos + 1, end));
	        }
	    }
	    return end - start + 1;
	}

**Approach 2: Sliding Window**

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

266. Palindrome Permutation

Given a string, determine if a permutation of the string could form a palindrome.

Example 1:

Input: "code"
Output: false

Example 2:

Input: "aab"
Output: true

**Code:**

public boolean canPermutePalindrome(String s) {
        
        // if we know the type of characters, we can use an array of size 26(letters), 128(ascii), or 256(extended ascii), instead of a hashMap
        HashMap <Character, Integer> map = new HashMap<>();
        
        for (int i = 0; i < s.length(); i++){
            
            int count = map.getOrDefault(s.charAt(i), 0) + 1;
            map.put(s.charAt(i),count);
        }
        
        int count = 0;
        for (Character c : map.keySet()) {
            
            if (map.get(c) % 2 == 1){  // count += map.get(key) % 2;
                count++;
            }        
        }
        
        if (s.length() % 2 == 1) {
            
            if (count == 1) return true;
        }
        
        else if (count == 0) return true;
        
        return false;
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

**Approach:** Time O(n), Space O(1)

We observe that a palindrome mirrors around its center. Therefore, a palindrome can be expanded from its center, and there are only 2n - 12n−1 such centers.

You might be asking why there are 2n - 12n−1 but not nn centers? The reason is the center of a palindrome can be in between two letters. Such palindromes have even number of letters (such as "abba") and its center are between the two 'b's.

**Code:**

    public String longestPalindrome(String s) {
        
        if (s == null || s.length() == 0) return "";
        
        int start = 0;
        int end = 0;
        int len = 0; // or = 1
        
        // there are 2n-1 centers in a string of size n, cuz the center can at one character or between two characters
        // for each center, we try to expand it, and compare its length to the current maxLen
        for (int i = 1; i < s.length(); i++){ // cannot expand from position 0
            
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


**131. 131. Palindrome Partitioning**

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

  public static List<List<String>> partition(String s) {

    List<List<String>> result = new ArrayList<>();
    List<String> aux = new ArrayList();  // to store the current partitioning
    helper(s, 0, aux, result);

    return result;
  }

  public static void helper(String s, int l, List<String> aux, List<List<String>> result ) {
    if (l == s.length()) { when hit the end of the s
      result.add(new ArrayList<>(aux)); //add the entire aux list to res
      return;
    }

    for (int i = l; i < s.length(); i++) {

      if (isPalin(s, l, i)) {
        aux.add(s.substring(l, i + 1));
        helper(s, i + 1, aux, result);
        aux.remove(aux.size() - 1); //after adding the aux list, remove all the elements in it one by one 

      }

    }
  }

  public static boolean isPalin(String s, int l, int r) {

    while(l < r && s.charAt(l) == s.charAt(r)) {
      l++;
      r--;
    }
    return r <= l;
  }