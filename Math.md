
**7. Reverse Integer**

Given a 32-bit signed integer, reverse digits of an integer.

Note:
Assume we are dealing with an environment which could only store integers within the 32-bit signed integer range: [−231,  231 − 1]. For the purpose of this problem, assume that your function returns 0 when the reversed integer overflows.

    public int reverse(int x) { 
       
        long result=0;// make it long
        
        while(x!=0){
            int mod = x%10;
            result = result * 10 + mod;
            if(result > 0x7fffffff || result < -0x7fffffff) // handle overflow
            {
                return 0;
            }
            x= x/10;
        }
        
        return (int)result;
        }
    }

**165. Compare Version Numbers**

Compare two version numbers version1 and version2.
If version1 > version2 return 1; if version1 < version2 return -1;otherwise return 0.

You may assume that the version strings are non-empty and contain only digits and the . character.

The . character does not represent a decimal point and is used to separate number sequences.

For instance, 2.5 is not "two and a half" or "half way to version three", it is the fifth second-level revision of the second first-level revision.

You may assume the default revision number for each level of a version number to be 0. For example, version number 3.4 has a revision number of 3 and 4 for its first and second level revision number. Its third and fourth level revision number are both 0.

Example 1:

Input: version1 = "0.1", version2 = "1.1"
Output: -1

Example 2:

Input: version1 = "1.0.1", version2 = "1"
Output: 1

Example 3:

Input: version1 = "7.5.2.4", version2 = "7.5.3"
Output: -1

Example 4:

Input: version1 = "1.01", version2 = "1.001"
Output: 0
Explanation: Ignoring leading zeroes, both “01” and “001" represent the same number “1”

Example 5:

Input: version1 = "1.0", version2 = "1.0.0"
Output: 0
Explanation: The first version number does not have a third level revision number, which means its third level revision number is default to "0"


**Code:**

  public static int compareVersion(String version1, String version2) {

    // to store the value on current level/section
    String s1 = "";
    String s2 = "";
    
    // first index of '.'
    int i = version1.indexOf('.');
    int j = version2.indexOf('.');

    while (i != -1 && j != -1) {// both have more '.'

      s1 = version1.substring(0, i);
      s2 = version2.substring(0, j);

      // compare the value on current level
      if (Integer.valueOf(s1) > Integer.valueOf(s2)) {
        return 1;
      }
      if (Integer.valueOf(s1) < Integer.valueOf(s2)) {
        return -1;
      } else {// equal on this level

        version1 = version1.substring(i + 1);
        version2 = version2.substring(j + 1);

        i = version1.indexOf('.');
        j = version2.indexOf('.');
      }

    }

    if (i != -1) { // v1 has more '.'

      s1 = version1.substring(0, i);
      version1 = version1.substring(i + 1);

    } else {

      s1 = version1;
      version1 = "";
    }

    if (j != -1) { //or else v2 has more '.'

      s2 = version2.substring(0, j);
      version2 = version2.substring(j + 1);
    } else {
      
      s2 = version2;
      version2 = "";
    }

    if (Integer.valueOf(s1) > Integer.valueOf(s2)) {
      return 1;
    }
    if (Integer.valueOf(s1) < Integer.valueOf(s2)) {
      return -1;
    } 
    
    else { //equal on this level

      StringBuilder s = new StringBuilder();

      if (!version1.isEmpty()) { // more chars on version1

        for (int x = 0; x < version1.length(); x++) {

          if (version1.charAt(x) != '.') { // copy the digit chars left

            s.append(version1.charAt(x));
          }
        }
        if (Integer.valueOf(s.toString()) > 0) {
          return 1;
        }
        return 0;


      }

      if (!version2.isEmpty()) { // or else more chars on version2

        if (!version2.isEmpty()) { // more chars on version1

          for (int x = 0; x < version2.length(); x++) {

            if (version2.charAt(x) != '.') { // copy the digit chars left

              s.append(version2.charAt(x));
            }
          }
          if (Integer.valueOf(s.toString()) > 0) {
            return -1;
          }
          return 0;


        }

      }
      if (version1.isEmpty() && version2.isEmpty()) {
        return 0;
      } else if (version1.isEmpty()) {
        return -1;
      } else if (version2.isEmpty()) {
        return 1;
      }
      return Integer.valueOf(version1) - Integer.valueOf(version2);

    }
  }