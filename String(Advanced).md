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