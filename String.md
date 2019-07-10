**28. Implement strStr()**

Return the index of the first occurrence of needle in haystack, or -1 if needle is not part of haystack.

Example 1:

Input: haystack = "hello", needle = "ll"

Output: 2

Example 2:

Input: haystack = "aaaaa", needle = "bba"

Output: -1

Clarification:

What should we return when needle is an empty string? This is a great question to ask during an interview.

For the purpose of this problem, we will return 0 when needle is an empty string. This is consistent to C's strstr() and Java's indexOf().

**Method 1:** Brute Force   O(n)Time; O(1)Space

**Code:**

  public static int strStr(String haystack, String needle) {

    if (haystack.isEmpty()) {
      return -1;
    }

    if (needle.isEmpty()) {
      return 0;
    }

    for (int i = 0; i < haystack.length() - needle.length() + 1 ; i++) { // much faster than i < 
                                                                         haystack.length()
      int x = i;
      int j = 0;

      while (x < haystack.length() && j < needle.length()) {

        if (haystack.charAt(x) != needle.charAt(j)) {
          break;
        } else  x++; j++;
      }

      if (x - i == needle.length()) {
        return i; // we went through needle
      }

    }

    return -1;
  }

**Method 2:** haystack.indexOf(needle)

**Method 3:** Substring

public int strStr2(String haystack, String needle) {

    if (needle.isEmpty()) return 0;

    if (haystack.isEmpty()) return -1;

    for (int i = 0; i < haystack.length() - needle.length() + 1; i++) {

      String subStr = haystack.substring(i, i+needle.length()); // the end index is the index next to the end node of the subStr

      if (subStr.equals(needle))  return i; // wrong answer if use ==
    }

    return -1;
  }

**14. Longest Common Prefix**

Write a function to find the longest common prefix string amongst an array of strings.

If there is no common prefix, return an empty string "".

Example 1:

Input: ["flower","flow","flight"]

Output: "fl"

Example 2:

Input: ["dog","racecar","car"]

Output: ""

Explanation: There is no common prefix among the input strings.


**Method1:** Brute Force

**Code:**

    public String longestCommonPrefix(String[] strs) {
        
      if (strs.length == 0) return "";
        
      String prefix = strs[0];
        
      for (int i = 1; i < strs.length; i++) {
          
        for (int j = 0; j < Math.min(strs[i].length(), prefix.length()); j++) {
            
            if (strs[i].charAt(j) != prefix.charAt(j)) {
                
                prefix = prefix.substring(0, j); // **use substring instead of adding chars one by one.**
                break;
            }
            
            else if (j == strs[i].length()-1) { // strs[i].length() <= prefix.length()
                
                prefix = strs[i];
            }
            
         }
         
         if (prefix.equals("") || strs[i].equals("")) return ""; // if strs[i] is empty, 
                                                            //it will not go into the for loop above
                                                            // then prefix won't be updated
          
      }
        
      return prefix;


**Method2:** O(S)Time: where S is the sum of all characters in all strings.

1- make the first string the prefix

2- traverse the array starting at position 1, try to find the index of substring prefix in the string at position 1, if not found(-1) or not at position 0 (>0), cut the end of the prefix and try to find its index again. 

3- when prefix is empty, return ""

**Code:**

public String longestCommonPrefix(String[] strs) {
        
      if (strs.length == 0) return "";
        
      String prefix = strs[0];
        
      for (int i = 1; i < strs.length; i++) {
          
        while (strs[i].indexOf(prefix) != 0) { // try to find the substring not individual char
            
            prefix = prefix.substring(0, prefix.length() - 1);// cut the end of the prefix
            
            if (prefix.isEmpty()) return "";
        } 
          
      }
        
      return prefix;
    }

**Method3:** Divide and Conquer     O(S) Time; O(m⋅logn) Space

**Method 4**: Binary Search   O(S⋅logn)Time; O(1) Space

1- prefix = the first string

2- each time divide prefix into 2 equal parts

3- if left part is a common prefix, then we divide right part and check its left part, if it is part of the common prefix, divide its right part again and do the same thing repeated.

4- if left part is not a common prefix, then divide the left part in two halves and do the same thing.


**58. Length of Last Word**

Given a string s consists of upper/lower-case alphabets and empty space characters ' ', return the length of last word in the string.

If the last word does not exist, return 0.

Note: A word is defined as a character sequence consists of non-space characters only.

Example:

Input: "Hello World"

Output: 5

**Code:**

public int lengthOfLastWord(String s) {
        
        if (s.length() == 0) return 0;
        
        String result = s.trim();
        
        if (result.length() == 0) return 0; // s only contains spaces. this line makes it faster
        
        // s contains word
        int i = result.length()-1;
        int count = 0;
        
        while (i >= 0 && result.charAt(i) != ' ') { // **NOT '' or " "**
            
            count++;
            i--;
        }
        
        return count;
    
    }

**387. First Unique Character in a String**

Given a string, find the first non-repeating character in it and return its index. If it doesn't exist, return -1.

Examples:

s = "leetcode"

return 0.

s = "loveleetcode"

return 2.

Note: You may assume the string contain only lowercase letters.

**Method:**  O(n^2)Time; O(n)Space

1- use a map to record each char's count

2- traverse the map, find the chars that only appears once, and get the smaller index.

**Code:**

    public int firstUniqChar(String s) {
        
        HashMap<Character, Integer> map = new HashMap<>();
        
        for (int i = 0; i < s.length(); i++) {
            
            int count = map.getOrDefault(s.charAt(i), 0) + 1;
            map.put(s.charAt(i), count);
        }
        
        int index = s.length();
        
        for (Character key : map.keySet()) {
            
            if (map.get(key) == 1) {
                
                index = Math.min(index, s.indexOf(key)); // indexOf() cost O(n) time
            }
        }
        
        if (index == s.length())  return -1;
        
        return index;
        
    }


**Method 2:**

1- similar to method 1, but the map does not store the count of each char, but store the index of first appearance. When it appears the second time, change the value to -1

**Code:**

public int firstUniqChar(String s) {
        
        HashMap<Character, Integer> map = new HashMap<>();
        
        for (int i = 0; i < s.length(); i++) {
            
            if (!map.containsKey(s.charAt(i))) { // not appeared before. wrong answer if use map.get(key) == null
                
                map.put(s.charAt(i), i); 
            }
            else map.put(s.charAt(i), -1); // appeared before, so not unique
        }
        
        int index = s.length(); 
        
        for (Character key : map.keySet()) { // only contains unique ones
            
            if (map.get(key) != -1) {
                
                index = Math.min(index, map.get(key));
            }
            
        }
        
        if (index == s.length())  return -1;
        
        return index;
        
    }

**Method 1:**  O(3n) Time; O(> 2*26) Space

1- count the appearance of each char in magazine, and in ransomNote

2- check if magazine has enough of each char in ransomNot

**Code:**

public boolean canConstruct(String ransomNote, String magazine) {
        
        HashMap<Character, Integer> mapNote = new HashMap<>();
        HashMap<Character, Integer> mapMag = new HashMap<>();
        
        for (int i = 0; i < ransomNote.length(); i++){
            
            int count = mapNote.getOrDefault(ransomNote.charAt(i), 0) + 1;
            mapNote.put(ransomNote.charAt(i), count);
        }
        
        for (int i = 0; i < magazine.length(); i++){
            
            int count = mapMag.getOrDefault(magazine.charAt(i), 0) + 1;
            mapMag.put(magazine.charAt(i), count);
        }
        
        for (Character c : mapNote.keySet()) {
            
            if (!mapMag.containsKey(c) || mapNote.get(c) > mapMag.get(c)) return false;
        }
        
        return true;
        
    }

**Method 2:**  O(2n) Time; O(26) Space

1- use an int[] of size 26 to record the count.

2- for each char, use its ascii to find its position in the array ( position of 'a' = 'a' - 'a' = 0)

3- traverse the magazine, if a char appears, increment its count by 1 

4- traverse the ransomNote, if a char appears, decrement its count by 1, and check if the updated count == -1, which means it used up all its counts, if yes return false.

**tips:** 

HashMap uses an array underneath so it can never be faster than using an array correctly. Arrays when the indexes are known are faster (HashMap uses an array of linked lists behind the scenes which adds a bit of overhead above the array accesses not to mention the hashing operations that need to be done)

**Code:** 

public boolean canConstruct(String ransomNote, String magazine) {
        
        int[] counts = new int[26];  // space efficient
        
        for (int i = 0; i < magazine.length(); i++){
            
            int index = magazine.charAt(i) - 'a';
            
            counts[index]++;
        }
        
        for (int i = 0; i < ransomNote.length(); i++){
            
            int index = ransomNote.charAt(i) - 'a';
            
            counts[index]--;
            
            if (counts[index] == -1) return false;
        }
        
        return true;
        
    }