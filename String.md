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

**Method 1:** Brute Force

**Code:**

  public static int strStr(String haystack, String needle) {

    if (haystack.isEmpty()) {
      return -1;
    }

    if (needle.isEmpty()) {
      return 0;
    }

    for (int i = 0; i < haystack.length(); i++) {

      int x = i;
      int j = 0;

      while (x < haystack.length() && j < needle.length()) {

        if (haystack.charAt(x) != needle.charAt(j)) {
          break;
        } else {
          x++;
        }
        j++;
      }

      if (x - i == needle.length()) {
        return i; // we went through needle
      }

    }

    return -1;
  }