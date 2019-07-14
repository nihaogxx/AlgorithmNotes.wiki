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

**383. Ransom Note**

Given an arbitrary ransom note string and another string containing letters from all the magazines, write a function that will return true if the ransom note can be constructed from the magazines ; otherwise, it will return false.

Each letter in the magazine string can only be used once in your ransom note.

Note:
You may assume that both strings contain **only lowercase** letters.

canConstruct("a", "b") -> false
canConstruct("aa", "ab") -> false
canConstruct("aa", "aab") -> true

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

2- for each char, use its ascii to find its position in the array (position of 'a' = 'a' - 'a' = 0), since both strings contain only lowercase letter

3- traverse the magazine, if a char appears, increment its count by 1 

4- traverse the ransomNote, if a char appears, decrement its count by 1, and check if the updated count == -1, which means it used up all its counts, if yes return false.

**tips:** 

HashMap uses an array underneath so it can never be faster than using an array correctly. Arrays when the indexes are known are faster (HashMap uses an array of linked lists behind the scenes which adds a bit of overhead above the array accesses not to mention the hashing operations that need to be done)

**Code:** 

public boolean canConstruct(String ransomNote, String magazine) {

        if (ransomNote.length() > magazine.length()) return false;
        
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

**344. Reverse String**

Write a function that reverses a string. The input string is given as an array of characters char[].

Do not allocate extra space for another array, you must do this by modifying the input array in-place with O(1) extra memory.

You may assume all the characters consist of printable ascii characters.

**Code:**

public void reverseString(char[] s) {
        
        if (s.length == 0) return;
        
        int l = 0;
        int r = s.length - 1;
        
        while (l < r) {
            
            char temp = s[l];
            s[l] = s[r];
            s[r] = temp;
            
            l++;
            r--;
        }
    }

**151. Reverse Words in a String**

Given an input string, reverse the string word by word.

Example 1:

Input: "the sky is blue"

Output: "blue is sky the"

Example 2:

Input: "  hello world!  "

Output: "world! hello"

Explanation: Your reversed string should not contain leading or trailing spaces.

Example 3:

Input: "a good   example"

Output: "example good a"

Explanation: You need to reduce multiple spaces between two words to a single space in the reversed string. 

Note:

A word is defined as a sequence of non-space characters.

Input string may contain leading or trailing spaces. However, your reversed string should not contain leading or trailing spaces.

You need to reduce multiple spaces between two words to a single space in the reversed string

Follow up:

For C programmers, try to solve it in-place in O(1) extra space.


Method 1: Extra Array 

1- use an extra array to store the split string

2- the array can still contain spaces or words with heading/tailing spaces

3- traverse the array, trim each word to see if it only contains space, if not, add the trimmed word

**Code:**

public String reverseWords(String s) {
        
        if (s.length() == 0)  return "";
        
        s = s.trim();
        
        if (s.length() == 0)  return "";
        
        String[] trimmed = s.split(" "); // the array can contain spaces or words with heading/tailing space
        s = trimmed[trimmed.length - 1];
        
        for (int i = trimmed.length - 2; i >= 0; i--) {
            
            if (trimmed[i].trim().length() > 0) {
                
                s += " " + trimmed[i];
                
            }
            
        }
        
        return s;
        
    }

**Method 2*: In Place [time expensive]

1- trim the string, and swap the last word with the rest substring. 

2- the new current string consists of the the head substring in-place, and the swapped two substrings.

**Code:**

public String reverseWords(String s) {
        
        s = s.trim(); // dont forget the reassignment! or else s.trim() doesn't work!

        int l = 0; // the index of the substring need to be swapped
        int r = s.length() - 1; // the index of the last word

        while (l < r) {

        while (r >= 0 && s.charAt(r) != ' ') {

            r--; 
        }

        // found the the index of the last word: (r+1)
        String head = s.substring(0, l); //the head substring that is already in the right place

        String end = s.substring(r+1); // the last word

        String rest = s.substring(l, r+1); // the rest part

        s = head + end + " " + rest;

        s = s.trim(); // trim again after swap in case there are tailing spaces

        r = s.length() - 1; // update r

        l += end.length() + 1; // update l (+1 cuz of the space between head and rest)
    }

    return s;
        
    }

**186. Reverse Words in a String II**

Given an input string, reverse the string word by word. A word is defined as a sequence of non-space characters.

The input string does not contain leading or trailing spaces and the words are always separated by a single space.

For example,

Given s = "the sky is blue",

return "blue is sky the".

Could you do it in-place without allocating extra space?

**Method:** 

1- reverse it to be “eulb si yks eht“. 

2- reverse each word to get “blue is sky the“

**Code:**

public void reverseWords(char[] s) { // char[] NOT string[]
        // Corner case
        if (s == null || s.length == 0) {
            return;
        }
        
        // Firstly reverse the whole string
        reverse(s, 0, s.length - 1);
        
        // Then reverse each word
        for (int start = 0, i = 0; i <= s.length; i++) {
            if (i == s.length || s[i] == ' ') {
                reverse(s, start, i - 1);
                start = i + 1;
            }
        }
    }
    
    // Reverse each char from start to end
    public static void reverse(char[] s, int start, int end) {
        for (; start < end; start++, end--) {
            char c = s[start];
            s[start] = s[end];
            s[end] = c;
        }
    }

**345. Reverse Vowels of a String**

Write a function that takes a string as input and reverse only the vowels of a string.

Example 1:

Input: "hello"

Output: "holle"

**Method 1:** No Extra Space [Time Expensive]

**Code:**

 public String reverseVowels(String s) {
        
        int i = 0;
        int j =  s.length() - 1;
        
        while ( i < j && i < s.length() && j >= 0) {
            
            while (i < s.length() && !isVowel(s.charAt(i))) {
                
                i++;
            }
            
            if (i == j) break; // when no swap is needed
            
            while (j >= 0 && !isVowel(s.charAt(j))) {
                
                j--;
            }
            
            if (i < j) {
                
                **s = swap(s, i, j);** // reassignment!
                i++;
                j--;
            }
            
            
        }
        
        return s;
        
    }
    
    public boolean isVowel(char c) {
        
        if (c == 'a' || c == 'e' || c == 'i' || c == 'o' || c == 'u' ||
           c == 'A' || c == 'E' || c == 'I' || c == 'O' || c == 'U')  return true;
        return false;
    }
    
    public String swap(String s, int i, int j) {
        
        StringBuilder sb = new StringBuilder(s);
        sb.setCharAt(i, s.charAt(j));
        sb.setCharAt(j, s.charAt(i));
        
        return sb.toString();
        
    }

**Method 2:** Extra Space [Time Expensive]

**Code:**

public String reverseVowels(String s) {
        
        List<Integer> vowels = new ArrayList<>();
        
        for (int i = 0; i < s.length(); i++) {
            
            if (isVowel(s.charAt(i))){
                
                vowels.add(i);
            }
            
        }
        
        int l = 0;
        int r = vowels.size() - 1;
        
        while (l < vowels.size() && r >= 0 && l < r) {
            
            s = swap(s, vowels.get(l), vowels.get(r)); // reassignment!!!
            l++;
            r--;
        }
        
        return s;
                
    }

Method 3: Two Pointers [faster]

1- create a StringBuilder

2- traverse the string, if the current char is not a vowel, append it to the sb.

3- if it is a vowel, move the second pointer (initialized to the end position of the string) forward till it find a vowel, and append the vowel pointed by the second pointer to the sb.

**Code:**

public String reverseVowels(String s) {
        int bPointer = s.length() - 1;
        StringBuilder builder = new StringBuilder();
        for (int i = 0; i < s.length(); i++){
            if (!isVowel(s.charAt(i)))
                builder.append(s.charAt(i));
            else {
                while(bPointer >= 0 && !isVowel(s.charAt(bPointer)))
                    bPointer--;
                if (bPointer >= 0)
                    builder.append(s.charAt(bPointer--));
            }
        }
        return builder.toString();
    }
    // bitwise trick to consider every case to lower case. You can also do c & ~32 and have it as uppercase.
    private boolean isVowel(char c){
        switch (c | 32){
            case 'a':
            case 'e':
            case 'i':
            case 'o':
            case 'u':
                return true;
            default:
                return false;
        }
    }

**205. Isomorphic Strings**

Given two strings s and t, determine if they are isomorphic.

Two strings are isomorphic if the characters in s can be replaced to get t.

All occurrences of a character must be replaced with another character while preserving the order of characters. No two characters may map to the same character but a character may map to itself.

Example 1:

Input: s = "egg", t = "add"

Output: true

Example 2:

Input: s = "foo", t = "bar"

Output: false

Example 3:

Input: s = "paper", t = "title"

Output: true

Note:

You may assume both s and t have the same length.

**Method:**

1- use a HashMap to record the mapping

2- use a List or Set to record the mapped chars


**Code:**

public boolean isIsomorphic(String s, String t) {
        
        HashMap<Character, Character> map = new HashMap<>();
        List<Character> list = new ArrayList<>();
        
        for (int i = 0; i < s.length(); i++) {
            
            if (map.containsKey(s.charAt(i))) { // current char occurred before
                
                if (t.charAt(i) != map.get(s.charAt(i))) return false; //  NOT mapped to the same char
            }
            
            else if (list.contains(t.charAt(i)))  return false; // not occurred before, but the char mapped to 
                                                                is already mapped to another char
            
            else {
                
                map.put(s.charAt(i), t.charAt(i)); 
                list.add(t.charAt(i));
            }
        }
        
        return true;
        
    }

**293. Flip Game**

You are playing the following Flip Game with your friend: Given a string that contains only these two characters: + and -, you and your friend take turns to flip twoconsecutive "++" into "--". The game ends when a person can no longer make a move and therefore the other person will be the winner.

Write a function to compute all possible states of the string after one valid move.

For example, given s = "++++", after one move, it may become one of the following states:

[
  "--++",
  "+--+",
  "++--"
]
 

If there is no valid move, return an empty list [].

**Code:**

public static List<String> flipGame(String s) {

    int n = s.length();

    ArrayList<String> list = new ArrayList<>();

    for (int i = 1; i < s.length(); i++) {

      if (s.charAt(i) == '+' && s.charAt(i-1) == '+') {

        StringBuilder sb = new StringBuilder(s);
        sb.setCharAt(i, '-');
        sb.setCharAt(i-1, '-');

        list.add(sb.toString());
      }

    }

    return list;

  }