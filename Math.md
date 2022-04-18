Size of an int: 4 bytes / 32 bits
Size of an long: 8 bytes / 64 bits
Range of an int/signed int: -pow(2,31) ~ pow(2,31)-1
Range of an unsigned int: 0 ~ pow(2,32)-1


191. Number of 1 Bits Easy

Write a function that takes an unsigned integer and returns the number of '1' bits it has (also known as the Hamming weight).

Note:

Note that in some languages, such as Java, there is no unsigned integer type. In this case, the input will be given as a signed integer type. It should not affect your implementation, as the integer's internal binary representation is the same, whether it is signed or unsigned.
In Java, the compiler represents the signed integers using 2's complement notation. Therefore, in Example 3, the input represents the signed integer. -3.
 

Example 1:

Input: n = 00000000000000000000000000001011
Output: 3
Explanation: The input binary string 00000000000000000000000000001011 has a total of three '1' bits.
Example 2:

Input: n = 00000000000000000000000010000000
Output: 1
Explanation: The input binary string 00000000000000000000000010000000 has a total of one '1' bit.
Example 3:

Input: n = 11111111111111111111111111111101
Output: 31
Explanation: The input binary string 11111111111111111111111111111101 has a total of thirty one '1' bits.
 

Constraints:

The input must be a binary string of length 32.
 

Follow up: If this function is called many times, how would you optimize it?

**Code:**     https://www.youtube.com/watch?v=5Km3utixwZs

public class Solution {

    // you need to treat n as an unsigned value
    public int hammingWeight(int n) {

        int count = 0;
        while (n != 0) {
            count++;
            n = n & (n-1);
        }
        return count;
    }
}

201. Bitwise AND of Numbers Range Medium

Given two integers left and right that represent the range [left, right], return the bitwise AND of all numbers in this range, inclusive.

Example 1:

Input: left = 5, right = 7
Output: 4

**Code**

https://leetcode.com/problems/bitwise-and-of-numbers-range/discuss/1825564/JAVA-oror-O(32)-oror-Detailed-Solution

class Solution {

    public int rangeBitwiseAnd(int left, int right) {

        int count = 0;
        while (left != right){
            left = left >> 1;
            right = right >> 1;
            count++;
        }
        
        return left << count;
    }
}


149. Max Points on a Line Hard

Given an array of points where points[i] = [xi, yi] represents a point on the X-Y plane, return the maximum number of points that lie on the same straight line.

**Code:**

class Solution {
    public int maxPoints(int[][] points) {

        if(points.length < 2) return points.length;
        
        Set<String> visited = new HashSet();
        int max = 1; // at least 1 node on a line
        int n = points.length;

        //traverse points from left to right
        for(int i = 0; i < n && !visited.contains(points[i][0] + "-" + points[i][1]); i++){

            // try to create lines between points[i] and all the following points.
            // use a hashMap to store their slopes and respetive counts.
            // the slope with the max count -> the line has the most points

            Map<Double, Integer> map = new HashMap<>();
            int dup = 0; // count duplicate points of points[i]
            int localMax = 1;
            int[] curPoint = points[i];
            for (int j = i+1; j < n; j++){
                if (isSame(curPoint, points[j])){ // if same point, skip
                    dup++;
                    continue;
                }
                
                Double slope = getSlope(curPoint, points[j]); 
                map.put(slope, map.getOrDefault(slope, 1) + 1);
                localMax = Math.max(localMax, map.get(slope));
            }
            visited.add(points[i][0] + "-" + points[i][1]);
            max = Math.max(max, localMax + dup);
        }
        
        return max;
    }
    
    public double getSlope(int[] a, int[] b){ // NOT Double!!!

        if (a[0] == b[0]) return Double.MAX_VALUE; // parallel to Y
        if (a[1] == b[1]) return 0; // parallel to X
        return ((double)a[0] - b[0])/((double)a[1] - b[1]);
    }
    
    public Boolean isSame(int[] a, int[] b){

        return a[0] == b[0] && a[1] == b[1];
    }
}


**7. Reverse Integer**

Given a 32-bit signed integer, reverse digits of an integer.

Note:
Assume we are dealing with an environment which could only store integers within the 32-bit signed integer range: [−231,  231 − 1]. For the purpose of this problem, assume that your function returns 0 when the reversed integer overflows.

    public int reverse(int x) { 
       
        long result=0;// make it long
        
        while(x!=0){
            int mod = x%10;
            result = result * 10 + mod;
            if(result > 0x7fffffff || result < -0x7fffffff) // handle overflow: (result > Math.pow(2,31)-1 || result < -Math.pow(2,31))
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
If version1 > version2 return 1; if version1 < version2 return -1; otherwise return 0.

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

    public int compareVersion(String version1, String version2) {
        
        String s1 = "";
        String s2 = "";

        int i = version1.indexOf('.');
        int j = version2.indexOf('.');

        while (i != -1 && j != -1) {// both have more '.'

            s1 = version1.substring(0, i);
            s2 = version2.substring(0, j);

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
        } else { //equal on this level

            if (!version1.isEmpty()) { // more chars on version1 (version2 must be empty now)

                for (int x = 0; x < version1.length(); x++) {

                    if (version1.charAt(x) != '.' && version1.charAt(x) != '0') {
                        return 1;
                    }
                }
                return 0;
            }

            if (!version2.isEmpty()) { // or else more chars on version2 (version1 must be empty now)
            
                for (int x = 0; x < version2.length(); x++) {

                    if (version2.charAt(x) != '.' && version2.charAt(x) != '0') {
                        return -1;
                    }
                }
                return 0;
            }
            
            if (version1.isEmpty() && version2.isEmpty()) {
                return 0;
            } 

        }
        return Integer.valueOf(version1) - Integer.valueOf(version2);
    }

**Approach 2** Slower
1- split two input strings into arrays
2- compare arrays at each position till at least one of the arrays is finished
3- check if the unfinished array contains any non-zero element 

**Code**

    public int compareVersion(String version1, String version2) {
        
        String[] a1 = version1.split("[.]"); // not '.' or "." !!! a dot is not a common delimiter, must use [.] or \\. 
        String[] a2 = version2.split("[.]");
        
        int i;
        
        for (i = 0; i < Math.min(a1.length, a2.length); i++){
            if (Integer.valueOf(a1[i]) < Integer.valueOf(a2[i])) return -1;
            if (Integer.valueOf(a1[i]) > Integer.valueOf(a2[i])) return 1;
        }
        if (i < a1.length) {
            for (int j = i; j < a1.length; j++){
                if (Integer.valueOf(a1[j]) > 0) return 1;
            }
            return 0;
        }
        
        if (i < a2.length) {
            for (int j = i; j < a2.length; j++){
                if (Integer.valueOf(a2[j]) > 0) return -1;
            }
            return 0;
        }
        
        return 0;
    }

66. Plus One

Given a non-empty array of digits representing a non-negative integer, plus one to the integer.

The digits are stored such that the most significant digit is at the head of the list, and each element in the array contain a single digit.

You may assume the integer does not contain any leading zero, except the number 0 itself.

Example 1:

Input: [1,2,3]
Output: [1,2,4]
Explanation: The array represents the integer 123.


**Code:**

public int[] plusOne(int[] digits) {
        
    for (int i = digits.length - 1; i >= 0; i--) {

      if (digits[i] != 9) { return when current digit is < 9

        digits[i]++;
        return digits;

      } else {

        digits[i] = 0;

        if (i == 0) {
          int[] result = new int[digits.length+1];

          result[0] = 1;

          for (int j = 1; j < result.length; j++) {

            result[j] = 0;
          }
          return result;
        }
      }    
    }

    return digits;
}

**8. String to Integer (atoi)**

Implement atoi which converts a string to an integer.

The function first discards as many whitespace characters as necessary until the first non-whitespace character is found. Then, starting from this character, takes an optional initial plus or minus sign followed by as many numerical digits as possible, and interprets them as a numerical value.

The string can contain additional characters after those that form the integral number, which are ignored and have no effect on the behavior of this function.

If the first sequence of non-whitespace characters in str is not a valid integral number, or if no such sequence exists because either str is empty or it contains only whitespace characters, no conversion is performed.

If no valid conversion could be performed, a zero value is returned.

Note:

Only the space character ' ' is considered as whitespace character.

Assume we are dealing with an environment which could only store integers within the 32-bit signed integer range: [−231,  231 − 1]. If the numerical value is out of the range of representable values, INT_MAX (231 − 1) or INT_MIN (−231) is returned.
Example 1:

Input: "42"
Output: 42

Example 2:

Input: "   -42"
Output: -42
Explanation: The first non-whitespace character is '-', which is the minus sign.
             Then take as many numerical digits as possible, which gets 42.
Example 3:

Input: "4193 with words"
Output: 4193
Explanation: Conversion stops at digit '3' as the next character is not a numerical digit.

Example 4:

Input: "words and 987"
Output: 0
Explanation: The first non-whitespace character is 'w', which is not a numerical 
             digit or a +/- sign. Therefore no valid conversion could be performed.

Example 5:

Input: "-91283472332"
Output: -2147483648
Explanation: The number "-91283472332" is out of the range of a 32-bit signed integer.
             Therefore INT_MIN (−231) is returned.


**Approach:**

- a valid number would be a '+' or '-' at the head of a trimmed string with digits immediately following it, or a digit at the head. e.g. "+12..", "-12..", "12..", "   -12..", "    +12.." "   12..) 


**Code:**

  public static int myAtoi(String str) {
        
        int res = 0;
        str = str.trim();
        if (str.isEmpty()) return res;
        
        int i = 0;
        boolean isNegative = false;
        // not operator or digit
        if (!(str.charAt(0) == '+' || str.charAt(0) == '-' || Character.isDigit(str.charAt(0)))){
            
            return res;
        } 
        else if (str.charAt(0) == '-') {
            
            isNegative = true;
            i++;
        }
        
        else if (str.charAt(0) == '+'){
            
            i++;
        }
            
        if(i < str.length() && Character.isDigit(str.charAt(i))) {
                
            int j  = i;
                
            while (j < str.length() && Character.isDigit(str.charAt(j))) {
                    
                int digit = str.charAt(j) - '0';

                if (!isNegative){
                    // check for overflows before resetting value of res
                    //cannot simply put (long) ahead to handle overflow
                    if (res > (Integer.MAX_VALUE - digit)/10) { 

                        return Integer.MAX_VALUE;
                    }
                }
                else {
                    // when res * 10 + digit >= Integer.MAX_VALUE + 1, return Integer.MIN_VALUE, thus
                    // when res * 10 + digit > Integer.MAX_VALUE return Integer.MIN_VALUE
                    if (res > ((Integer.MAX_VALUE - digit)/10)){ // overflows || == MIN

                        return Integer.MIN_VALUE;
                    }
                }

                res = res * 10 + digit; 
                j++;
            }
        }
        
        if (isNegative) {
                        
            res = -res;
        }    
            
        return res;
  }

**258. Add Digits**

Given a non-negative integer num, repeatedly add all its digits until the result has only one digit.

Example:

Input: 38
Output: 2 
Explanation: The process is like: 3 + 8 = 11, 1 + 1 = 2. 
             Since 2 has only one digit, return it.
Follow up:
Could you do it without any loop/recursion in O(1) runtime?


**Code:**

    public int addDigits(int num) {
        
        while (num > 9) { // while has more than one digits
            
            int cur = 0; // set/reset current digit sum to 0
            
            while (num > 0) { // getting every digit and adding them up
                
                int digit = num % 10;
                cur += digit;
                num = num/10;
            }
            
            num = cur; // set num to current digit sum
        }
        
        return num;
        
    }

**67. Add Binary**

Given two binary strings, return their sum (also a binary string).

The input strings are both non-empty and contains only characters 1 or 0.

Example 1:

Input: a = "11", b = "1"
Output: "100"

Example 2:

Input: a = "1010", b = "1011"
Output: "10101"

e.g. "1111", "1111"; "00", "0"

**Code:**

    public String addBinary(String a, String b) {
        
        int i = a.length()-1;
        int j = b.length()-1;
        int add = 0;
        String res = "";
        
        while (i >=0 && j >= 0) {
            
            int x = a.charAt(i) - '0'; // (int)a.charAt(i) = 48
            int y = b.charAt(j) - '0'; 
            int sum = x + y + add;
            
            if (sum == 2) { 
                
                add = 1;
                res = "0" + res;
            }
            
            else if (sum == 3) {
                
                add = 1;
                res = "1" + res;
            }
            else {
                
                res = sum + res;
                add = 0;
            }
            
            i--;
            j--;
        }
        
        while (i >= 0) {
            
            int x = a.charAt(i) - '0';
            int sum = x + add;
            
            if (sum > 1) {
                
                add = 1;
                res = "0" + res;
            }
            else {
                
                res = sum + res;
                add = 0;
            }
            
            i--;
            
        }
        
        while (j >= 0) {
            
            int x = b.charAt(j) - '0';
            int sum = x + add;
            
            if (sum > 1) {
                
                add = 1;
                res = "0" + res;
            }
            else {
                
                res = sum + res;
                add = 0;
            }
            j--;
        }
        
        if (add == 1) {
            
            res = "1" + res;
        }
        
        while (res.charAt(0) == '0' && res.length() > 1) { // "000" -> "0"
            
            res = res.substring(1);
        }
        
        return res;
        
    }

**43. Multiply Strings**

Given two non-negative integers num1 and num2 represented as strings, return the product of num1 and num2, also represented as a string.

Example 1:

Input: num1 = "2", num2 = "3"
Output: "6"

Example 2:

Input: num1 = "123", num2 = "456"
Output: "56088"

Note:

[No need to handle integer overflow cuz it's a string
The length of both num1 and num2 is < 110.
Both num1 and num2 contain only digits 0-9.
Both num1 and num2 do not contain any leading zero, except the number 0 itself.
You must not use any built-in BigInteger library or convert the inputs to integer directly.

**Approach**

https://www.youtube.com/watch?v=hDueaAjITi4&ab_channel=happygirlzt

           1  2  3  num1  j
           4  5  6  num2  i
------------------------------
           7  3  8
        6  1  5
     4  9  2  
length of res array:  (length1 + length2 - 1) ~ (length1 + length2)
When num2 has only one digit, the length of res of either length1(e.g. 12*5) or (length1+1)(e.g.12*9)
For every extra digit of num2, the length of res increment by 1
Therefor the possible longest length of res array is (length1+1) + (length2-1) = (length1 + length2)


**Code:**

    public String multiply(String num1, String num2) {
        
        int length1 = num1.length();
        int length2 = num2.length();
        
        StringBuilder sb = new StringBuilder();
        int[] resArr = new int[length1 + length2]; // !!!
        
        for(int i= length2-1; i>=0; i-- ){
            for(int j= length1-1; j>=0; j-- ){
                int temp = (num1.charAt(i)-'0')*(num2.charAt(j)-'0');
                temp += resArr[i+j+1];
                resArr[i+j+1] = temp%10; // current digit
                resArr[i+j] += temp/10; // carry
            }
        }
        boolean nonZeroFound = false;
        for(int i : resArr){
            if(i != 0) nonZeroFound = true; // remain true after found the 1st non-zero digit
            if(nonZeroFound) sb.append(i);
        }
        if(!nonZeroFound) sb.append("0"); // all zero
        return sb.toString();
        
    }

**29. Divide Two Integers**

Given two integers dividend and divisor, divide two integers without using multiplication, division and mod operator.

Return the quotient after dividing dividend by divisor.

The integer division should truncate toward zero.

Example 1:

Input: dividend = 10, divisor = 3
Output: 3

Example 2:

Input: dividend = 7, divisor = -3
Output: -2

Note:

Both dividend and divisor will be 32-bit signed integers.


The divisor will never be 0.

Assume we are dealing with an environment which could only store integers within the 32-bit signed integer range: [−231,  231 − 1]. For the purpose of this problem, assume that your function returns 231 − 1 when the division result overflows.


Approach: Bit-Manipulation https://www.youtube.com/watch?v=uD1Cw1JbD8E&ab_channel=basketwangCoding

1- shift the divisor by 1 repeatedly till it's smaller than dividend. num << 1 = num * 2

2- record the multiple, which is 1 << shift-1

3- set the dividend to (dividend - multiple * divisor), and repeat the the above code till d < v

4- simply deducting by divisor causes Time Limit Exceeded 

**Code:**

    public int divide(int dividend, int divisor) {

        if (divisor == dividend) return 1;
        if (dividend == 0) return 0;
        if (divisor == 1) return dividend; 
        if (divisor == -1 && dividend == Integer.MIN_VALUE) return Integer.MAX_VALUE; //overflow
        
        int sign = 1;
        if (dividend < 0) {
            sign = -sign;
        }
        if (divisor < 0) {
            sign = -sign;
        }
         
        
        int d = Math.abs(dividend);
        int v = Math.abs(divisor);
        int res = 0;
        
        while (d >= v) {
            
            int shift = 0;
            while (d >= v << shift) { // v is not modified
                
                shift++;
            }
            
            res += 1 << (shift -1);// 1 << (shift -1) to get multiple
            d -= v << (shift-1);
            
        }
        return sign * res;
    }

**69. Sqrt(x)**

Implement int sqrt(int x).

Compute and return the square root of x, where x is guaranteed to be a non-negative integer.

Since the return type is an integer, the decimal digits are truncated and only the integer part of the result is returned.

Example 1:

Input: 4
Output: 2

Example 2:

Input: 8
Output: 2
Explanation: The square root of 8 is 2.82842..., and since 
             the decimal part is truncated, 2 is returned.

**Approach1:** Binary Search

1- For x≥2 the square root is always <= x/2 and larger than 0 : 0 < a <= x/2.

**Code1：**

  public int mySqrt(int x) {
    if (x < 2) return x;

    long num;
    int pivot, left = 1, right = x / 2;
    while (left + 1 < right) {
      pivot = left + (right - left) / 2;
      num = (long)pivot * pivot;
      if (num > x) right = pivot - 1; // if mid = 5, sqrt of x = 4.3 then 5*5 > 4.3 so 5 can not be the right answer
      else if (num < x) left = pivot; // if mid = 4, sqrt of x = 4.3 then 4*4 < 4.3 but 4 can still be the right answer
      else return pivot;
    }
    // l + 1 = r
    num = (long)r * r;
    if (num <= x) return r;
    return l;

**Approach/Code2:** Slower

    public int mySqrt(int x) {
        if (x < 2) return x;
        
        long half = x/2;  // if half is a big int, the sq of half could overflow 
        
        while (half * half > x) {
            half = half/2;
        }
        
        while (half * half <= x) {
            half++;
        }
        
        return (int)half-1;
    }

**50. Pow(x, n)** Medium

Implement pow(x, n), which calculates x raised to the power n (x^n).

Example 1:

Input: 2.00000, 10

Output: 1024.00000

Example 2:

Input: 2.10000, 3
Output: 9.26100

Example 3:

Input: 2.00000, -2
Output: 0.25000
Explanation: 2-2 = 1/22 = 1/4 = 0.25

Note:

-100.0 < x < 100.0
n is a 32-bit signed integer, within the range [−2^31, 2^31 − 1]

**Approach1:** Straightforward - Time Limit Exceeded

**Code：**
    public double myPow(double x, int n) {
        
        long N = n; // if n = -2^31, -n = 2^31 -> overflow
        if (N < 0) {
            x = 1 / x;
            N = -N;
        }
        double ans = 1;
        for (long i = 0; i < N; i++)
            ans = ans * x;
        return ans;
    }

**Approach 2**: Fast Power Algorithm Recursive  O(lgn) Binary search


Assuming we have got the result of x ^ n, how can we get x ^ {2 * n}? Obviously we do not need to multiply x for another n times. Using the formula (x ^ n) ^ 2 = x ^ {2 * n}, we can get x ^ {2 * n}at the cost of only one computation. Using this optimization, we can reduce the time complexity of our algorithm.


**Code:**

    public double myPow(double x, int n) {
        
        long N = n;
        if (N < 0){
            
            x = 1/x;
            N = -N;
        }
        
        return fastPow(x, N); // N must be non negative
         
    }
    
    public double fastPow(double x, long n){ // change type of n to long
        
        if (n == 0) {
            
            return 1;
        }
        
        if (n == 1) {
            
            return x;
        }
        
        double half = fastPow(x, n/2);
        
        if (n % 2 == 0) {
            
            return half * half;
        }
        
        else return half * half * x;
    }

**367. Valid Perfect Square**

Given a positive integer num, write a function which returns True if num is a perfect square else False.

Note: Do not use any built-in library function such as sqrt.

Example 1:

Input: 16
Output: true

Example 2:

Input: 14
Output: false

**Approach:** Binary Search (similar to 69. Sqrt(x))

**Code:**
    public boolean isPerfectSquare(int num) {
        
        if (num < 2) return true;
        
        int left = 1, right = num / 2, x;
        long guessSquared;
        while (left <= right) {
            x = left + (right - left) / 2;
            guessSquared = (long)x * (long)x;  // cast each x to long, long(x*x) overflows
            if (guessSquared == num) {
                return true;
            }
            if (guessSquared > num) {
                right = x - 1;
            } else {
                left = x + 1;
            }
        }
    
        return false;
        
    }
}

**204. Count Primes** Medium

Count the number of prime numbers less than a non-negative number, n.

Example:

Input: 10
Output: 4
Explanation: There are 4 prime numbers less than 10, they are 2, 3, 5, 7.

**Approach:**

1- As we all know, when we find a prime number the twice or triple of the number is a non-prime number, so we can get all the prime numbers by taking out all the non-prime numbers.

2- First, create a boolean array, and initialize all the element except 0 and 1 as true. And we start our for loop with index2, as we know 2 is the first prime number. 

3- Then, we have j start with current number, and we make index 2 * 2, 2 * 3...as false. 

4- the for loop runs till the sqrt of n, because if n is a non-prime number, it can be broken down to n = a * b, a <= b. so a <= sqrt(n). so we only need to check 2...sqrt(n) to see if n is a prime number, since n is the max number, then sqrt(n) is the max number we need to check. Thus, in order to pick out all the non-prime number, we need to pick all the multiples of 2...sqrt(n) within n.

5- At last, we write another for loop to count the number of prime numbers.


**Code:**

    public int countPrimes(int n) {
        if(n <= 1){
            return 0;
        }
        boolean[] ps = new boolean[n];  // 0 ~ n-1 (less than n)
        //ps[0] = false;
        //ps[1] = false;
        for(int i = 2; i < ps.length; i++){
            ps[i] = true;
        }
        
        for(int i = 2; i <= (int) Math.sqrt(n); i++){ // e.g. n = 16: when i = 4, i * j = 4 * 4 = n, so will not go into the inner for loop, so does any i > 4
            if (!ps[i]){// already set to false, that means its multiples are included in the multiplies of a smaller number. e.g. 4's are included in 2's
                continue;
            }
            // no need to check those for j < i cuz there are included by a smaller number. e.g. when processing 3, 3 * 2 = 6, 6 has been set to false when processing 2 since 2 * 3 = 6.
            for(int j = i; j*i < n; j++){ 
                ps[j*i] = false;
                
            }
        }
        int total = 0;
        for(int i = 0; i < n ;i ++){
            if(ps[i]){
                
                total++;
            }
        }
        return total;
    }

**1. Two Sum**

Given an array of integers, return indices of the two numbers such that they add up to a specific target.

You may assume that each input would have exactly one solution, and you may not use the same element twice.

Example:

Given nums = [2, 7, 11, 15], target = 9,

Because nums[0] + nums[1] = 2 + 7 = 9,
return [0, 1]

**Approach1:** Tow-Pass Hash  O(2n) - O(n)

1- use a hashmap to record each number's index, if duplicates, always update with the latest occurrence

2- Iterate the array, if found the complement number we need in the map, check up its index, if not the same as the current position in the iteration (in case it's the same number, check if there is one more of it), then we found it.

3- no need for another hash map to store each number's counts for duplicates.

**Code:**

public int[] twoSum(int[] nums, int target) {
        
        int[] res = new int[2];
      
        HashMap<Integer, Integer> mapIndex = new HashMap<>();
        
        for (int i = 0; i< nums.length; i++) {
        
            mapIndex.put(nums[i], i);// for duplicates, always store the latest occurrence
        }
        
        for (int i = 0; i< nums.length; i++){
            
            int num = target - nums[i];
            // since there is a unique solution, so if target is 4, and the solution is 2 + 2, then there can be only two 2s, otherwise there exists more than one solution
            if (mapIndex.containsKey(num) && mapIndex.get(num) != i) { 
                
                res[0] = i;
                res[1] = mapIndex.get(num);
                return res;
            }
       
        }
        
        return res;
    }

**Approach2:** One-Pass Hash  O(n) - O(n)

It turns out we can do it in one-pass. While we iterate and inserting elements into the table, we also look back to check if current element's complement already exists in the table. If it exists, we have found a solution and return immediately.

**Code:**

public int[] twoSum(int[] nums, int target) {

    Map<Integer, Integer> map = new HashMap<>();
    for (int i = 0; i < nums.length; i++) {
        int complement = target - nums[i];
        if (map.containsKey(complement)) {
            return new int[] { map.get(complement), i }; 
        }
        map.put(nums[i], i);
    }
    throw new IllegalArgumentException("No two sum solution");
}

**167. Two Sum II - Input array is sorted**

Given an array of integers that is already sorted in ascending order, find two numbers such that they add up to a specific target number.

The function twoSum should return indices of the two numbers such that they add up to the target, where index1 must be less than index2.

Note:

Your returned answers (both index1 and index2) are **not zero-based.**
You may assume that each input would have exactly one solution and you may not use the same element twice.
Example:

Input: numbers = [2,7,11,15], target = 9
Output: [1,2]
Explanation: The sum of 2 and 7 is 9. Therefore index1 = 1, index2 = 2.

**Code:**

    public int[] twoSum(int[] numbers, int target) {
        
        int l = 0;
        int r = numbers.length - 1;
        
        while (l <= r && l < numbers.length && r >=0) {
            
            int sum = numbers[l] + numbers[r];
            
            if (sum == target) {
                
                return new int[] {l+1, r+1}; // index starts from 1 not 0
            }
            
            else if (sum > target) {
                
                r--;
            }
            else l++;
        }
        
        throw new IllegalArgumentException("No two sum solution");
        
    }

15. 3Sum

Given an array nums of n integers, are there elements a, b, c in nums such that a + b + c = 0? Find all unique triplets in the array which gives the sum of zero.

Note:

The solution set must not contain duplicate triplets.

Example:

Given array nums = [-1, 0, 1, 2, -1, -4],

A solution set is:
[
  [-1, 0, 1],
  [-1, -1, 2]
]

**Approach:** Iteration + Two Sum  O(n^2)

1- sort the array

2- at each position in the array, assume the triplet starts with the current number, and try find the twoSum target among the following elements using two pointers. For example [-4, -2, -1, 0, 1], when at index 0, we have checked combinations including [-4,-2],[-4,-1],[-4,0],[-4,1], so when we at index 1, we don't need to check the combination including [-2,-4]

3- when traversing the array, as well as when moving the two pointers, skip duplicates because "The solution set must not contain duplicate triplets."

Code: 

    public List<List<Integer>> threeSum(int[] nums) {

        List<List<Integer>> res = new ArrayList<>();
        if (nums.length < 3 || nums == null) return res;
        Arrays.sort(nums);
        
        for (int i = 0; i<nums.length-2; i++) {
            
            if (i > 0 && nums[i] == nums[i-1]) { // skip if duplicate when traversing from left to right
                continue;
            }
            // i is the start of the triplet, try find the twoSum target among the elements after i
            twoSum(nums, i+1, -nums[i], res);
        }
        return res;
    }
    
 public void twoSum(int[] arr, int left, int targetSum, List<List<Integer>> res) {

    int right = arr.length -1;
    
    while (left<right) {
        
        int sum = arr[right] + arr[left];
        
        if (sum == targetSum) { // found the triplet
            res.add(Arrays.asList(-targetSum, arr[left], arr[right]));
            left++;
            right--;
            while (left < right && arr[left] == arr[left - 1])
              left++; // skip same element to avoid duplicate triplets
            while (left < right && arr[right] == arr[right + 1])
              right--; // skip same element to avoid duplicate triplets
            
        } else if (sum < targetSum)
            left++; // we need a pair with a bigger sum
        else
            right--; // we need a pair with a smaller sum
    }    
}

**Code2:**

    public List<List<Integer>> threeSum(int[] nums) {
        
        Arrays.sort(nums);
        List<List<Integer>> res = new ArrayList<>();
        
        int i = 0;
        int n = nums.length;
        while (i < n-2) {
            
            int start = nums[i];
            int left = i + 1;
            int right = n - 1;
            
            while (left < right){
                int twoSum = nums[left] + nums[right];
                if (twoSum == - start) {
                    res.add(Arrays.asList(start, nums[left], nums[right]));
                    left = moveRight(nums, left+1);// not left
                    right = moveLeft(nums, right-1);// not right
                }
                else if (twoSum > -start){
                    right = moveLeft(nums, right-1);
                }
                else left = moveRight(nums, left+1);
            }
            i = moveRight(nums, i+1);
        }
        return res;
    }
    public int moveLeft(int[] nums, int right){
        while (right == nums.length-1 || (right >= 0 && nums[right] == nums[right+1])){
            right--;
        }
        return right;
    }
    public int moveRight(int[] nums, int left){
        while (left == 0 || (left < nums.length && nums[left] == nums[left-1])){
            left++;
        }
        return left;
    }


18. 4Sum

Given an array nums of n integers and an integer target, are there elements a, b, c, and d in nums such that a + b + c + d = target? Find all unique quadruplets in the array which gives the sum of target.

Note:

The solution set must not contain duplicate quadruplets.

Example:

Given array nums = [1, 0, -1, 0, -2, 2], and target = 0.

A solution set is:
[
  [-1,  0, 0, 1],
  [-2, -1, 1, 2],
  [-2,  0, 0, 2]
]

**Approach:** double iteration +  2 sum

    public List<List<Integer>> fourSum(int[] nums, int target) {
        
        List<List<Integer>> list = new ArrayList<>();
        if (nums.length < 4 || nums == null) return list;
        
        Arrays.sort(nums);
        
        for (int i = 0; i < nums.length - 3; i++){ // 4 sum
            
            if (i == 0 || nums[i] != nums[i-1]){ // skip duplicates
                for (int j = i + 1; j < nums.length - 2; j++){ // 3 sum
                    
                    if (j == i+1 || nums[j] != nums[j-1] ){// 2 sum
                        
                        int l = j + 1;
                        int r = nums.length - 1;
                        
                        while (l < r && l < nums.length && r >= 0){
                            
                            int newTarget = target - nums[i] - nums[j];
                            int sum = nums[l] + nums[r];
                            if (sum == newTarget) {
                                
                                list.add(Arrays.asList(nums[i], nums[j], nums[l], nums[r]));
                                
                                while (l < r && nums[l+1] == nums[l]) {
                                    
                                    l++;
                                }
                                
                                while (l < r && nums[r-1] == nums[r]) {
                                    
                                    r--;
                                }
                                l++;
                                r--;
                            }
                            
                            else if (sum > newTarget) {
                                
                                r--;
                            }
                            else l++;
                        }
                    }
                }
                
            }
        }
        
        return list;
    }

**Implement Integer.parseInt(String)**

    public static int parseInt(String s){
        int sign = 1;
        int res = 0;
        if (s.charAt(0) == '-'){
            sign = -1;
        }
        int i = 0;
        if(!Character.isDigit(s.charAt(0))){
            i = 1;
        }
        for (; i < s.length(); i++){
            int digit = s.charAt(i)-'0';
            if (sign == 1){
                if (res > (Integer.MAX_VALUE - digit)/10){
                    //throw new ArithmeticException("int overflow: " + s);
                    return Integer.MAX_VALUE;
                }
            }
            else {
                if (res > (Integer.MAX_VALUE - digit)/10) {// res*sign < (Integer.MIN_VALUE - digit)/10 AND res > (Integer.MAX_VALUE - digit + 1)/10 will both OVERFLOW: "-2000" -> when digit=0, (Integer.MAX_VALUE - digit + 1) overflows
                    //throw new ArithmeticException("int overflow: " + s); 
                    return Integer.MIN_VALUE;
                }
            }

            res = res*10 + digit;
        }

        return res * sign;
    }

**202. Happy Number** Easy

Write an algorithm to determine if a number is "happy".

A happy number is a number defined by the following process: Starting with any positive integer, replace the number by the sum of the squares of its digits, and repeat the process until the number equals 1 (where it will stay), or it loops endlessly in a cycle which does not include 1. Those numbers for which this process ends in 1 are happy numbers.

Example: 

Input: 19
Output: true
Explanation: 
12 + 92 = 82
82 + 22 = 68
62 + 82 = 100
12 + 02 + 02 = 1

**Code:** use a set to record appeared number, once see it again then it's a loop

class Solution {
    public boolean isHappy(int n) {
        
        Set<Integer> seen = new HashSet<>();
        
        while (n > 1){
            int sum = 0;
            while (n > 0){
                int digit = n % 10;
                sum += Math.pow(digit, 2);
                n = n / 10;
            }
            
            if (seen.contains(sum)) return false;
            seen.add(sum);
            n = sum;
        }
        return true;
    }
}

**Find all happy numbers between 1 - 1000**

class Solution {
    public List<Integers> isHappy(int n) {// input not needed
        
        Set<Integer> set = new HashSet<>();
        
        for (int i = 1; i <= 1000; i++){
            n = i;
            Set<Integer> seen = new HashSet<>();
            // for each number != 1    
            while (n > 1){
                int sum = 0;
                while (n > 0){
                    int digit = n % 10;
                    sum += Math.pow(digit, 2);
                    n = n / 10;
                }
                if (sum == 1) {
                    set.add(n);
                    break;
                }
                if (sum < n){
                    if(set.contains(sum)){// sum is a happy number
                        set.add(n);
                    }
                    break;
                }
            
                // not a happy number if a loop detected
                if (seen.contains(sum)) break;
                seen.add(sum);
                n = sum;
            }
        
        }
        return new ArrayList(set);
    }
}

**461. Hamming Distance** Easy

The Hamming distance between two integers is the number of positions at which the corresponding bits are different.

Given two integers x and y, calculate the Hamming distance.

Note:
0 ≤ x, y < 231.

Example:

Input: x = 1, y = 4

Output: 2

Explanation:
1   (0 0 0 1)
4   (0 1 0 0)
       ↑   ↑

The above arrows point to positions where the corresponding bits are different.

**Code:**

class Solution {

    public int hammingDistance(int x, int y) {
        int res = 0;
        
        while (x > 0 || y > 0){
            res += x%2 ^ y%2; // x%2 to get the last binary digit. ^ if same returns 0 or else return 1
            x /= 2; // x >>= 1; same thing
            y /= 2;
        }
        
        return res;
    }

**477. Total Hamming Distance** Medium

The Hamming distance between two integers is the number of positions at which the corresponding bits are different.

Now your job is to find the total Hamming distance between all pairs of the given numbers.

Example:
Input: 4, 14, 2

Output: 6

Explanation: In binary representation, the 4 is 0100, 14 is 1110, and 2 is 0010 (just
showing the four bits relevant in this case). So the answer will be:
HammingDistance(4, 14) + HammingDistance(4, 2) + HammingDistance(14, 2) = 2 + 2 + 2 = 6.
Note:
Elements of the given array are in the range of 0 to 10^9
Length of the array will not exceed 10^4.
}

**Code:**

class Solution {
    // instead of getting the hamming distance between each pair, 
    // we can get the total distance between all pairs at one bit
    // and repeat the above step for 32 times cuz there are 32 bits in an int
    
    public int totalHammingDistance(int[] nums) {
        int n = nums.length;
        int res = 0;

        // 32 bits in an int
        for (int i = 0; i < 32; i++){ //O(1)
            int ones = 0;
            for (int j = 0; j < n; j++){ // O(n)
                if (nums[j] % 2 == 1){ // get the digit at the current position
                    ones++;
                }
                nums[j] /= 2;
            }
            int zeros = n - ones;
            res += zeros * ones;// e.g.[0,0,...1,1,...] say we have X 0s and Y 1s, the distance between the first 0 and each of the 1s is 1, so total distance is Y*1, and we have X 0s, so total is X*Y
        }
        return res;
    }
}

825. Friends Of Appropriate Ages

Some people will make friend requests. The list of their ages is given and ages[i] is the age of the ith person. 

Person A will NOT friend request person B (B != A) if any of the following conditions are true:

age[B] <= 0.5 * age[A] + 7
age[B] > age[A]
age[B] > 100 && age[A] < 100
Otherwise, A will friend request B.

Note that if A requests B, B does not necessarily request A.  Also, people will not friend request themselves.

How many total friend requests are made?

Example 1:

Input: [16,16]
Output: 2
Explanation: 2 people friend request each other.
Example 2:

Input: [16,17,18]
Output: 2
Explanation: Friend requests are made 17 -> 16, 18 -> 17.
Example 3:

Input: [20,30,100,110,120]
Output: 
Explanation: Friend requests are made 110 -> 100, 120 -> 110, 120 -> 100.
 

Notes:

1 <= ages.length <= 20000.
1 <= ages[i] <= 120.

**Approach:**  O(n+ 121^2) - O(121)

Instead of processing all 20000 people, we can process pairs of (age, count) representing how many people are that age. Since there are only 120 possible ages, this is a much faster loop.

**Code:**

class Solution {

    //Since the condition age[B] > 100 && age[A] < 100 is covered by age[B] > age[A], 
    //so A can friend request B if and only if 0.5 * age[A] + 7 < age[B] <= age[A]
    public int numFriendRequests(int[] ages) {

        int[] count = new int[121];// 0 ~ 120 years old
        for (int age: ages) count[age]++; // O(n)

        int ans = 0;
        for (int ageA = 0; ageA <= 120; ageA++) {
            int countA = count[ageA];
            for (int ageB = 0; ageB <= 120; ageB++) {
                int countB = count[ageB];
                if (ageA * 0.5 + 7 >= ageB) continue;
                if (ageA < ageB) continue;
                ans += countA * countB;
                // since one cannot friend request himself
                if (ageA == ageB) ans -= countA;
            }
        }

        return ans;
    }
}