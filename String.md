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

      //while (x < haystack.length() && j < needle.length() && haystack.charAt(x) == needle.charAt(j)) {

      //  x++; j++;
      //}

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
    while(start < end && start < s.length && end >= 0) {
        char c = s[start];
        s[start] = s[end];
        s[end] = c;
	start++;
	end--;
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

You are playing the following Flip Game with your friend: Given a string that contains only these two characters: + and -, you and your friend take turns to flip two consecutive "++" into "--". The game ends when a person can no longer make a move and therefore the other person will be the winner.

Write a function to determine if the starting player can guarantee a win.

For example, given s = "++++", return true. The starting player can guarantee a win by flipping the middle "++" to become "+--+".

Follow up:
Derive your algorithm's runtime complexity.


**294. Flip Game**

You are playing the following Flip Game with your friend: Given a string that contains only these two characters: + and -, you and your friend take turns to flip twoconsecutive "++" into "--". The game ends when a person can no longer make a move and therefore the other person will be the winner.

Write a function to determine if the starting player can guarantee a win.

For example, given s = "++++", return true. The starting player can guarantee a win by flipping the middle "++" to become "+--+".

Follow up:

Derive your algorithm's runtime complexity.


**Method 1:  Recursion**  Time - (n-1)!! 

1- when encounter two consecutive '+', flip them and make a recursive call on the new string.

2- if (the other player) cannot win on the new string, return true

3- if can win on the new string, flip the two back to '+' and move to the next char and repeat the above.

**Code:**

public boolean canWin(String s) {
        char[] arr = s.toCharArray();
        for(int i = 1; i < s.length(); i++) {
            if(arr[i] == '+' && arr[i - 1] == '+') {
                arr[i] = '-';
                arr[i - 1] = '-';
                String next = String.valueOf(arr);
                if(!canWin(next)) {
                    return true;
                }
                arr[i] = '+';  // remember to flip back to '+'
                arr[i - 1] = '+';
            }
        }
        
        return false;
    }


**Method 2:  Recursion + Memoization** [Best]

1- same as Method 1 but with a hash table to remember the result of previous recursive call to avoid calling on same string.


**Code:**

  public static boolean helper(String s, HashMap<String, Boolean> map){

    if (map.containsKey(s)) {

      return map.get(s);
    }

    for (int i = 0; i < s.length() - 1; i++) {

      if (s.charAt(i) == '+' && s.charAt(i+1) == '+') {

        StringBuilder sb = new StringBuilder(s);
        sb.setCharAt(i, '-');
        sb.setCharAt(i+1, '-');

        boolean oppoWin = helper(sb.toString(), map);

        if (!oppoWin)  {

          map.put(s, true);

          return true;
        }
      }
    }

    map.put(s, false);
    return false;

  }


**Method 3:**  Time - O(n)， Space - O(1) [NOT FULLY TESTED]


**Code:**

public static boolean canWin(String s) {

    int i = 1;
    int count = 0;

    while (i < s.length()) {

      if (s.charAt(i) == '+' && s.charAt(i-1) == '+') {

        if (count == 0) {

          count = 2;

          int j = i+1;

          while (j < s.length() && s.charAt(j) == '+') {

            j++;
            count++;
          }

          if (count > 4) return false;

          else i = j;

        }

        else return false;
      }

      else i++;
    }


    return true;

  }


**290. Word Pattern**  [similar to 205]

Given a pattern and a string str, find if str follows the same pattern.

Here follow means a full match, such that there is a bijection between a **letter** in pattern and a non-empty **word** in str.

Example 1:

Input: pattern = "abba", str = "dog cat cat dog"

Output: true

Example 2:

Input:pattern = "abba", str = "dog cat cat fish"

Output: false


**Code:**

public boolean wordPattern(String pattern, String str) {
        
        HashMap<Character, String> map = new HashMap<>();
        HashSet<String> strs = new HashSet<>(); // words having occurred
        
        String[] arr = str.split(" ");
        
        if (arr.length != pattern.length()) return false;
        
        for (int i = 0; i < pattern.length(); i++) {
            
            if (map.containsKey(pattern.charAt(i))) {// this letter occurred before 
                
                if (!arr[i].equals(map.get(pattern.charAt(i))))  return false; // mapped to the wrong word
            }
            
            else if (strs.contains(arr[i]))  return false; // the word it's trying to map to was already mapped
            
            else {
                
                map.put(pattern.charAt(i), arr[i]);
                strs.add(arr[i]);
            }
        }
        
        return true;
        
    }


**242. Valid Anagram**

Given two strings s and t , write a function to determine if t is an anagram of s.

Example 1:

Input: s = "anagram", t = "nagaram"

Output: true

Example 2:

Input: s = "rat", t = "car"

Output: false

Note:

You may assume the string contains only lowercase alphabets.

Follow up:

What if the inputs contain unicode characters? How would you adapt your solution to such case?


**Method1:**  Sorting    O(nlgn)Time ; O(1)Space

Note that in Java, toCharArray() makes a copy of the string so it costs O(n)O(n) extra space, but we ignore this for complexity analysis because:

It is a language dependent detail.

It depends on how the function is designed. For example, the function parameter types can be changed to char[].

**Code:**

public boolean isAnagram(String s, String t) {
    if (s.length() != t.length()) {
        return false;
    }
    char[] str1 = s.toCharArray();
    char[] str2 = t.toCharArray();
    Arrays.sort(str1);
    Arrays.sort(str2);
    return Arrays.equals(str1, str2);
}

**Method2:** Hash   O(n)Time ; O(1)Space

1- similar to 383(Ransom Note)


**Code:**

public boolean isAnagram(String s, String t) {
        
        if (s.length() != t.length()) return false;
        
        int[] letters = new int[26];
        
        for (int i = 0; i < s.length(); i++) {
            
            letters[s.charAt(i) - 'a']++;
            letters[t.charAt(i) - 'a']--;
        }
        
        for (int count : letters) {
            
            if (count != 0) return false;
        }
        
        return true;
    }

**Follow up:**  inputs contain unicode characters 

**Code:**

public boolean isAnagram(String s, String t) {
        
        public boolean isAnagram(String s, String t) {
        
        if (s.length() != t.length()) return false;
        
        HashMap<Character, Integer> mapS = new HashMap<>();
        
        for (int i = 0; i < s.length(); i++) {
            
            int count = mapS.getOrDefault(s.charAt(i), 0) + 1;
            
            mapS.put(s.charAt(i), count);
        }
        
        for (int i = 0; i < t.length(); i++) {
            
            int count = mapS.getOrDefault(t.charAt(i), 0) - 1;
            
            mapS.put(t.charAt(i), count);
        }
        
        for (Character c : mapS.keySet()) {
            
            if (mapS.get(c) != 0) return false;
        }
        
        return true;
    }
    }


**49. Group Anagrams**

Given an array of strings, group anagrams together.

Example:

Input: ["eat", "tea", "tan", "ate", "nat", "bat"],

Output:

[
  ["ate","eat","tea"],
  ["nat","tan"],
  ["bat"]
]

Note:

All inputs will be in lowercase.

The order of your output does not matter.

**Method 1:** Categorize by Sorted String   O(NKlogK) Time :  O(NK) Space [K is the length of the longest String

1- sort every string 

2- use a hash map to record sorted strings and their corresponding anagrams

**Code:**

    public List<List<String>> groupAnagrams(String[] strs) {
        
        if (strs.length == 0)  return new ArrayList(); // no type is needed here
        
        HashMap<String, List> map = new HashMap<>(); // no type for List is needed here
        
        for (int i = 0; i < strs.length; i++) {
            
            char[] ch = strs[i].toCharArray();
            Arrays.sort(ch);
            String s = String.valueOf(ch);
            
            if (map.containsKey(s)) {
                
                map.get(s).add(strs[i]);
            }
            
            else {
                
                ArrayList<String> list = new ArrayList<>();
                list.add(strs[i]);
                map.put(s, list);
            }
        }
        
        return new ArrayList(map.values()); //Constructs a list containing the elements 
                                            //of the specified collection, in the order
                                            //they are returned by the collection's iterator.
    }

**Method 2:** Categorize by Count       O(NK) Time :  O(NK) Space


**Code:**

    public List<List<String>> groupAnagrams(String[] strs) {
        if (strs.length == 0) return new ArrayList();
        Map<String, List> ans = new HashMap<String, List>();
        int[] count = new int[26];
        for (String s : strs) {
            Arrays.fill(count, 0);// not necessary
            for (char c : s.toCharArray()) count[c - 'a']++;

            StringBuilder sb = new StringBuilder("");
            for (int i = 0; i < 26; i++) {
                sb.append('#');
                sb.append(count[i]);
            }
            String key = sb.toString();
            if (!ans.containsKey(key)) ans.put(key, new ArrayList());
            ans.get(key).add(s);
        }
        return new ArrayList(ans.values());
    }


**249. Group Shifted Strings**

Given a string, we can "shift" each of its letter to its successive letter, for example: "abc" -> "bcd". We can keep "shifting" which forms the sequence:

"abc" -> "bcd" -> ... -> "xyz"
Given a list of strings which contains only lowercase alphabets, group all strings that belong to the same shifting sequence.

For example, given: ["abc", "bcd", "acef", "xyz", "az", "ba", "a", "z"], 
Return:

[
  ["abc","bcd","xyz"],
  ["az","ba"],
  ["acef"],
  ["a","z"]
]

Note: For the return value, each inner list's elements must follow the lexicographic order.


**Method:**   O(NK)Time (N is the length of the String[], K is the length of the longest String); O(N)Space

Compare to 49.Group Anagrams

将每个字符串都转换成减去字符串首字符之后的字符串，这样可以相互转换的字符串就转化成了一个key，然后用map将以这个key保存所有可以相互转换字符串的集合．

**Code:**

public static List<List<String>> groupStrings(String[] strings) {

    Map<String, ArrayList<String>> map = new HashMap<>();

    for (String str : strings) {

      // for each string, deduct the first char from each char in the string to get a key

      String key = "#";

      for (int i = 0; i < str.length(); i++) {

        key += (str.charAt(i) - str.charAt(0) + 26) % 26 + "#";  // e.g. "ba" -> 25
      }

      if (map.containsKey(key)) {

        map.get(key).add(str);
      }

      else {

        map.put(key, new ArrayList<>());

        map.get(key).add(str);
      }
    }

    // each inner list's elements must follow the lexicographic order.
    for (ArrayList<String> value : map.values()) {

      Collections.sort(value); // in place
    }

    return new ArrayList<>(map.values());

  }

**179. Largest Number**

Given a list of non negative integers, arrange them such that they form the largest number.

Example 1:

Input: [10,2]

Output: "210"

Example 2:

Input: [3,30,34,5,9]

Output: "9534330"

Note: The result may be very large, so you need to return a string instead of an integer.

**Code:**

    public String largestNumber(int[] nums) {
        
        String[] strs = new String[nums.length];
        // convert each integer to string
        for (int i = 0; i < nums.length; i++){
            
            strs[i] = String.valueOf(nums[i]);
            
        }
        // sort the string array in descending order
        Arrays.sort(strs, new Comparator<String>() {
            
            @Override
            public int compare(String s1, String s2) {
                
                String a = s1 + s2;
                String b = s2 + s1;
                return b.compareTo(a); // in descending order, so not a.compareTo(b）
            }
        } );
        //  If, after being sorted, the largest number is `0`, the entire number is zero.
        if (strs[0].equals("0"))  return "0"; // == leads to wrong answer
    
        String res = "";
        for (String s : strs) {
            
            res += s;
        }
        
        return res;
        
    }

**161. One Edit Distance**

Given two strings s and t, determine if they are both one edit distance apart.

Note: 

There are 3 possibilities to satisfy one edit distance apart:

Insert a character into s to get t
Delete a character from s to get t
Replace a character of s to get t

Example 1:

Input: s = "ab", t = "acb"

Output: true

Example 2:

Input: s = "cab", t = "ad"

Output: false

Example 3:

Input: s = "1203", t = "1213"

Output: true

**Approach:**

只需要对比两个字符串对应位置上的字符，如果遇到不同的时候，这时看两个字符串的长度关系，如果相等，则比较当前位置后的字串是否相同，如果s的长度大，那么比较s的下一个位置开始的子串，和t的当前位置开始的子串是否相同，反之如果t的长度大，则比较t的下一个位置开始的子串，和s的当前位置开始的子串是否相同。

**Code:**

  public static boolean oneEditDistance(String s, String t){

    if (Math.abs(s.length() - t.length()) > 1 || s.equals(t)) return false;

    int i = 0, j =0;

    while (i < s.length() && j < t.length()) {

      if (s.charAt(i) != t.charAt(j)) {

        if (s.length() > t.length()){

          i++;
        }

        else if (s.length() < t.length()) {

          j++;
        }

        else i++; j++;

        break;

      }

      i++; j++;
    }
    // no need to check if no different element is found, cuz if length is the same, return false in the first line
    // if not the same, then length difference must be 1, and it returns true in the last line

    while (i < s.length() && j < t.length()) {

      if (s.charAt(i) != t.charAt(j)) return false;

      i++; j++;

    }

    return true;
  }


**38. Count and Say**

The count-and-say sequence is the sequence of integers with the first five terms as following:

1.     1

2.     11

3.     21

4.     1211

5.     111221

1 is read off as "one 1" or 11.

11 is read off as "two 1s" or 21.

21 is read off as "one 2, then one 1" or 1211.

Given an integer n where 1 ≤ n ≤ 30, generate the nth term of the count-and-say sequence.

Note: Each term of the sequence of integers will be represented as a string.

Example 1:

Input: 1

Output: "1"

**Approach：**

1- use a stringbuidler to keep the previous string

2- traverse the prev string from position 1, keep track of the prev char as say, and the count of the prev char as count.

3-  if the current char equals previous char, keep counting till it does not, then append the count-say pair to the string builder.

**Code:**

    public String countAndSay(int n) {
       StringBuilder curr=new StringBuilder("1");
	    	StringBuilder prev;
	    	int count;
	    	char say;
	        for (int i=1;i<n;i++){
	        	prev=curr;
	 	        curr=new StringBuilder();       
	 	        count=1;
	 	        say=prev.charAt(0);
	 	        
	 	        for (int j=1,len=prev.length();j<len;j++){
	 	        	if (prev.charAt(j)!=say){
	 	        		curr.append(count).append(say);
	 	        		count=1;
	 	        		say=prev.charAt(j);
	 	        	}
	 	        	else count++;
	 	        }
	 	        curr.append(count).append(say);
	        }	       	        
	        return curr.toString();
    }

**271.Encode and Decode Strings**

Design an algorithm to encode a list of strings to a string. The encoded string is then sent over the network and is decoded back to the original list of strings.

Machine 1 (sender) has the function:

string encode(vector<string> strs) {
  // ... your code
  return encoded_string;
}
Machine 2 (receiver) has the function:

vector<string> decode(string s) {
  //... your code
  return strs;
}
 

So Machine 1 does:

string encoded_string = encode(strs);
 

and Machine 2 does:

vector<string> strs2 = decode(encoded_string);
 

strs2 in Machine 2 should be the same as strs in Machine 1.

Implement the encode and decode methods.

Note:

The string may contain any possible characters out of 256 valid ascii characters. Your algorithm should be generalized enough to work on any possible characters.
Do not use class member/global/static variables to store states. Your encode and decode algorithms should be stateless.
Do not rely on any library method such as eval or serialize methods. You should implement your own encode/decode algorithm.

**Approach:**

这道题让我们给字符加码再解码，先有码再无码，然后题目中并没有限制我们加码的方法，那么我们的方法只要能成功的把有码变成无码就行了，具体变换方法我们自己设计。由于我们需要把一个字符串集变成一个字符串，然后把这个字符串再还原成原来的字符串集，最开始我想能不能在每一个字符串中间加个空格把它们连起来，然后再按空格来隔开，但是这种方法的问题是原来的一个字符串中如果含有空格，那么还原的时候就会被分隔成两个字符串，所以我们必须还要加上长度的信息，我们的加码方法是长度+"/"+字符串，比如对于"a","ab","abc"，我们就变成"1/a2/ab3/abc"，那么我们解码的时候就有规律可寻，先寻找"/"，然后之前的就是要取出的字符个数，从“/"后取出相应个数即可，以此类推直至没有"/"了

**Code:**


  public static String encodeString (List<String> strs) {

    String res = "";

    for (String s : strs) {

      int len = s.length();
      res += len + "/" + s;

    }

    return res;
  }

  public static List<String> decodeString (String str){

    List<String> list = new ArrayList<>();

    while (!str.isEmpty()) {

      int partition = str.indexOf('/');
      int count = Integer.valueOf(str.substring(0,partition));
      String s = str.substring(partition + 1, partition + count + 1);
      list.add(s);
      str = str.substring(partition + count + 1);

    }

    return list;
  }

**168. Excel Sheet Column Title**

Given a positive integer, return its corresponding column title as appear in an Excel sheet.

For example:

    1 -> A
    2 -> B
    3 -> C
    ...
    26 -> Z
    27 -> AA
    28 -> AB 
    ...

Example 1:

Input: 28

Output: "AB"

Example 2:

Input: 701
Output: "ZY"

Example 3:

Input: 676 - multiple of 26
Output: "YZ"

**Approach：**

1- while the number n is > 26, we get the remainder and append it to the string. Then divide the number by 26. But, if the remainder = 0, which means the number is a multiple of 26, then we append Z to it by borrowing 1 from the new n

2- the remainder we get each time, is the number on the current digit, so we append it to the head of the string. 

3- we check the new n we get after division each time before entering the loop, if it's <=26, then the loop breaks, and we append it to the string as the most significant number.

**Code:**

    public String convertToTitle(int n) {
        
        String[] map = {"A", "B", "C", "D", "E","F","G","H","I","J","K","L","M","N","O","P","Q","R","S","T","U","V","W","X","Y","Z"};
    
        String s = "";
    
        while (n > 26) {
            
            int remainder = n % 26;
            
            if (remainder > 0) {
                
                s = map[remainder - 1] + s;
                
                n = n / 26;
            }
            
            else if (remainder == 0) { // n is a multiple of 26
                
                s = "Z" + s;
                n = n / 26 - 1;
            }
        }
    
        s = map[n-1] + s;
    
        return s;
    }

**171. Excel Sheet Column Number**

Given a column title as appear in an Excel sheet, return its corresponding column number.

For example:

    A -> 1
    B -> 2
    C -> 3
    ...
    Z -> 26
    AA -> 27
    AB -> 28 
    ...



**Code:**
    public int titleToNumber(String s) {
        
        int len = s.length();
        int res = 0;
        
        for (int i = 0;  i < len; i++){
            
            char c = s.charAt(i);
            int number = c - 'A' + 1;
            res += number * Math.pow(26, len-1-i);
        }
        
        return res;
    }

**13. Roman to Integer**

Roman numerals are represented by seven different symbols: I, V, X, L, C, D and M.

Symbol       Value
I             1
V             5
X             10
L             50
C             100
D             500
M             1000

For example, two is written as II in Roman numeral, just two one's added together. Twelve is written as, XII, which is simply X + II. The number twenty seven is written as XXVII, which is XX + V + II.

Roman numerals are usually written largest to smallest from left to right. However, the numeral for four is not IIII. Instead, the number four is written as IV. Because the one is before the five we subtract it making four. The same principle applies to the number nine, which is written as IX. There are six instances where subtraction is used:

I can be placed before V (5) and X (10) to make 4 and 9. 

X can be placed before L (50) and C (100) to make 40 and 90. 

C can be placed before D (500) and M (1000) to make 400 and 900.

Given a roman numeral, convert it to an integer. Input is guaranteed to be within the range from 1 to 3999.

**Approach**

1- Traverse the string from the end, if the previous number < current number, then we deduct the previous number from sum (initiated to the value of the last number), otherwise we add it to sum

2- creating a me method getValue() is way faster than using a Hashmap.

**Code:**

class Solution {
    public int romanToInt(String s) {
        // HashMap<Character, Integer> map = new HashMap<Character, Integer>();

        s = s.toUpperCase();
        
        // map.put('I', 1);
        // map.put('V', 5);
        // map.put('X', 10);
        // map.put('L', 50);
        // map.put('C', 100);
        // map.put('D', 500);
        // map.put('M', 1000);
        
        // add the value of the last digit
        int result = getValue(s.charAt(s.length() - 1));
        
        // traverse the string from the end
        for (int i = (s.length()-1); i > 0 ; i--) {
            
            if (getValue(s.charAt(i)) > getValue(s.charAt(i-1))) {
                result -= getValue(s.charAt(i-1));
            }
            else {
                result += getValue(s.charAt(i-1));
            }
            
        }
        
        return result;
        
    }
    
    public int getValue(char ch){
        if(ch=='I')
            return 1;
        if(ch=='V')
            return 5;
        if(ch=='X')
            return 10;
        if(ch=='L')
            return 50;
        if(ch=='C')
            return 100;
        if(ch=='D')
            return 500;
        if(ch=='M')
            return 1000;
        return 0;
    }
}

**12. Integer to Roman**

Given an integer, convert it to a roman numeral. Input is guaranteed to be within the range from 1 to 3999.

**Approach:**

1- divide the number by 1000, then 500, then 100,..., then 1, to get the count of each roman numeral. and reset the number to the remainder of each division.

2- however, we deal with numbers 4, 9, 40, 90, 400, and 900 differently by simply deducting these values from the number.


Example 3:

Input: 9
Output: "IX"

Example 4:

Input: 58
Output: "LVIII"
Explanation: L = 50, V = 5, III = 3.

Example 5:

Input: 1994
Output: "MCMXCIV"
Explanation: M = 1000, CM = 900, XC = 90 and IV = 4.

**Code:**

class Solution {
    public String intToRoman(int num) {
        
        int[] numbers = {1000, 500, 100, 50, 10, 5, 1};
        
        String s = "";
        
        for (int i = 0; i < numbers.length; i++) {
            
            if (num == 4)  {
                
                s += "IV";
                num = 0;
            }
            else if (num == 9) {
                
                s += "IX";
                num = 0;
            } 
            else if (num >= 40 && num < 50)  {
                
                s += "XL";
                num -= 40;
            }
            else if (num >= 90 && num < 100) {
                s += "XC";
                num -= 90;
            } 
            else if (num >= 400 && num < 500) {
                s += "CD";
                num -= 400;
            } 
            else if (num >= 900 && num < 1000) {
                s += "CM";
                num -= 900;
            } 
            
            else {
                int count = num / numbers[i];
                String roman = getRoman(numbers[i]);
            
                for (int j = 0; j < count; j++) {
                
                    s += roman;
                }
            
                num = num % numbers[i];
                
            }
            
            
            if (num == 0) break;
            
        }
        
        return s;
        
    }
    
    public String getRoman(int i) {
        
        if (i == 1) return "I";
        if (i == 5) return "V";
        if (i == 10) return "X";
        if (i == 50) return "L";
        if (i == 100) return "C";
        if (i == 500) return "D";
        if (i == 1000) return "M";
        
        return null;
        
    }

}

**246. Strobogrammatic number**

A strobogrammatic number is a number that looks the same when rotated 180 degrees (looked at upside down).

Write a function to determine if a number is strobogrammatic. The number is represented as a string.

For example, the numbers "69", "88", and "818" are all strobogrammatic.

**Code：**

  public static boolean isStrobogrammatic(String num) {

    HashMap<Character, Character> map = new HashMap<>();
    map.put('0', '0');
    map.put('1', '1');
    map.put('6', '9');
    map.put('9', '6');
    map.put('8', '8');

    int i = 0;
    int j = num.length()-1;

    while (i <= j && i < num.length() && j >=0) {

      char c = num.charAt(i);
      if ( c == '0' || c == '1' || c =='8' || c == '6' || c == '9') {

        if (!map.get(c).equals(num.charAt(j)))  return false;

        else i++; j--;
      }
      else return false;

    }

    return true;
  }


**247. Strobogrammatic Number II**

A strobogrammatic number is a number that looks the same when rotated 180 degrees (looked at upside down).
Find all strobogrammatic numbers that are of length = n. 

For example, Given n = 2, return ["11","69","88","96"].


**Approach:**

1- We first check if n is odd or even. If it is even, we start with an empty string "". If it is odd, we start with string "1", "0", and "8".

2- Use a loop to decrease n by 2 each time and add a pair of numbers to all the elements in the result list.

3- If the leftover numbers we can add are more than 3, we can add "0" to the left and right. (0 can not be the head of a number.

**Code**

  public static List<String> findStrobogrammatic(int n) {

    List<String> res = new ArrayList<>();

    if (n % 2 == 0) {

      res.add("");
    }
    else {

      res.add("1");
      res.add("8");
      res.add("0");
    } // the number of the rest must be even number

    while (n >= 2) {

      List<String> temp =  res;
      res = new ArrayList<>();

      for (String s : temp){

        if (n > 3) { // 0 cannot be at the head of a number.

          res.add(0 + s + 0);
        }

        res.add(1 + s + 1);
        res.add(9 + s + 6);
        res.add(8 + s + 8);
        res.add(6 + s + 9);

        n -= 2;
      }
    }

    return res;

  }


