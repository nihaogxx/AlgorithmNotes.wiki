**155. Min Stack** Easy

Design a stack that supports push, pop, top, and retrieving the minimum element in constant time.

push(x) -- Push element x onto stack.
pop() -- Removes the element on top of the stack.
top() -- Get the top element.
getMin() -- Retrieve the minimum element in the stack.
 
Example:

MinStack minStack = new MinStack();
minStack.push(-2);
minStack.push(0);
minStack.push(-3);
minStack.getMin();   --> Returns -3.
minStack.pop();
minStack.top();      --> Returns 0.
minStack.getMin();   --> Returns -2.

**Code:**

class MinStack {

    private Stack<Integer> stack = new Stack<>();
    private Stack<Integer> minStack = new Stack<>();
    
    
    public MinStack() { }
    
    
    public void push(int x) {
        stack.push(x);
        int min = (minStack.isEmpty()) ? 0 : minStack.peek();
        minStack.push(x < min ? x : min);
    }
    
    
    public void pop() {
         maxStack.pop();
         return stack.pop();
    }
    
    
    public int top() {
        return stack.peek();
    }

    
    public int getMin() {
        return minStack.peek();
    }
}

**232. Implement Queue using Stacks** Easy

Implement the following operations of a queue using stacks.

push(x) -- Push element x to the back of queue.
pop() -- Removes the element from in front of queue.
peek() -- Get the front element.
empty() -- Return whether the queue is empty.

**Code:** Push O(1) Pop O(n) Peek O(1) - Space O(n)

class MyQueue {

    /** Initialize your data structure here. */
    Stack<Integer> s1;
    Stack<Integer> s2;
    int front;
    public MyQueue() {
        this.s1 = new Stack<>();
        this.s2 = new Stack<>();
    }
    
    /** Push element x to the back of queue. */
    public void push(int x) {
        if (s1.isEmpty()){
            front = x;
        }
        s1.push(x);
    }
    
    /** Removes the element from in front of queue and returns that element. */
    public int pop() { 
        while (s1.size() > 1) {
            front = s1.pop(); // new front after popping
            s2.push(front);
        }
        int res = s1.pop();
        while (!s2.isEmpty()){
            s1.push(s2.pop());
        }
        return res;
    }
    
    /** Get the front element. */
    public int peek() {
        return front;
        
    }
    
    /** Returns whether the queue is empty. */
    public boolean empty() {
        return s1.isEmpty();
    }
}

/**
 * Your MyQueue object will be instantiated and called as such:
 * MyQueue obj = new MyQueue();
 * obj.push(x);
 * int param_2 = obj.pop();
 * int param_3 = obj.peek();
 * boolean param_4 = obj.empty();
 */


**225. Implement Stack using Queues** Easy

Implement the following operations of a stack using queues.

push(x) -- Push element x onto stack.
pop() -- Removes the element on top of the stack.
top() -- Get the top element.
empty() -- Return whether the stack is empty.

Example:

MyStack stack = new MyStack();

stack.push(1);
stack.push(2);  
stack.top();   // returns 2
stack.pop();   // returns 2
stack.empty(); // returns false

Notes:

You must use only standard operations of a queue -- which means only push to back, peek/pop from front, size, and is empty operations are valid.
Depending on your language, queue may not be supported natively. You may simulate a queue by using a list or deque (double-ended queue), as long as you use only standard operations of a queue.
You may assume that all operations are valid (for example, no pop or top operations will be called on an empty stack).


**Code:** Push O(1) Pop O(n) Peek O（1） - Space O(n)

class MyStack {

    /** Initialize your data structure here. */
    private Queue<Integer> q1;
    private Queue<Integer> q2;
    private int top; // returned for pop()/peek()
    
    public MyStack() {
        this.q1 = new LinkedList<>();
        this.q2 = new LinkedList<>();
    }
    
    /** Push element x onto stack. */
    public void push(int x) { // O(1)
        q1.add(x);
        top = x;
    }
    
    /** Removes the element on top of the stack and returns that element. */
    public int pop() { // O(n)
        while (q1.size() > 1){
            top = q1.poll();
            q2.add(top);
        }
        int res = q1.poll(); 
        Queue<Integer> temp = q1;
        q1 = q2;
        q2 = temp;
        return res;
    }
    
    /** Get the top element. */
    public int top() { // O(1)
        return top;
    }
    
    /** Returns whether the stack is empty. */
    public boolean empty() { // O(1)
        return q1.isEmpty();
    }
}

/**
 * Your MyStack object will be instantiated and called as such:
 * MyStack obj = new MyStack();
 * obj.push(x);
 * int param_2 = obj.pop();
 * int param_3 = obj.top();
 * boolean param_4 = obj.empty();
 */

**150. Evaluate Reverse Polish Notation** Medium

Evaluate the value of an arithmetic expression in Reverse Polish Notation.

Valid operators are +, -, *, /. Each operand may be an integer or another expression.

Note:

Division between two integers should truncate toward zero.
The given RPN expression is always valid. That means the expression would always evaluate to a result and there won't be any divide by zero operation.

Example 1:

Input: ["2", "1", "+", "3", "*"]
Output: 9
Explanation: ((2 + 1) * 3) = 9

Example 2:

Input: ["4", "13", "5", "/", "+"]
Output: 6
Explanation: (4 + (13 / 5)) = 6

**Code:**  O(n) - O(n)

    public int evalRPN(String[] tokens) {
        
        Stack<String> s = new Stack<>();
        for (int x = 0; x < tokens.length; x++){
            String str = tokens[x];
            
            if (!isOperator(str)){// push numbers into a stack
                s.push(str);
            }
            else {// pop the top two elements
                String b = s.pop();
                String a = s.pop();
                
                int i = Integer.valueOf(a);
                int j = Integer.valueOf(b);
                int res = 0;
                switch(str){
                    case "+": 
                        res = i + j;
                        break;
                    case "-":
                        res = i - j;
                        break;
                    case "*":
                        res = i * j;
                        break;
                    case "/":
                        res = i / j;
                        break;
                }
                s.push(res + "");// push the res to numbers stack
                
            }
        }
        
        // through the array
        return Integer.valueOf(s.pop());
    }
    
    public boolean isOperator(String s){
        if (s.equals("+") || s.equals("-") || s.equals("*") || s.equals("/")){
            return true;
        }
        return false;
    }

**71. Simplify Path **Medium

Given an absolute path for a file (Unix-style), simplify it. Or in other words, convert it to the canonical path.

In a UNIX-style file system, a period . refers to the current directory. Furthermore, a double period .. moves the directory up a level. For more information, see: Absolute path vs relative path in Linux/Unix

Note that the returned canonical path must always begin with a slash /, and there must be only a single slash / between two directory names. The last directory name (if it exists) must not end with a trailing /. Also, the canonical path must be the shortest string representing the absolute path.

Example 1:

Input: "/home/"
Output: "/home"
Explanation: Note that there is no trailing slash after the last directory name.

Example 2:

Input: "/../"
Output: "/"
Explanation: Going one level up from the root directory is a no-op, as the root level is the highest level you can go.

Example 3:

Input: "/home//foo/"
Output: "/home/foo"
Explanation: In the canonical path, multiple consecutive slashes are replaced by a single one.

Example 4:

Input: "/a/./b/../../c/"
Output: "/c"

**Code:**

    public String simplifyPath(String path) {
        Stack<String> s = new Stack<>();
        String[] arr = path.split("/");
        
        for (int i = 0; i < arr.length; i++){
            String str = arr[i];
            switch(str){
                case ".":// current directory, do nothing
                    break;
                case "": // if there are two "/" in a row, will be spplited as "", do nothing
                    break;
                case "..": // go up by one level if possible
                    if (!s.isEmpty()){
                        s.pop(); 
                    }
                    break;
                default:
                    s.push(str);
                    break;
            }
        }
        if (s.isEmpty()){
            return "/";
        }
        String res = "";
        while (!s.isEmpty()){
            res = "/" + s.pop() + res;
        }
        
        return res;
    }

**388. Longest Absolute File Path** Medium

Suppose we abstract our file system by a string in the following manner:

The string "dir\n\tsubdir1\n\t\tfile1.ext\n\t\tsubsubdir1\n\tsubdir2\n\t\tsubsubdir2\n\t\t\tfile2.ext" represents:

dir
    subdir1
        file1.ext
        subsubdir1        
    subdir2
        subsubdir2
            file2.ext
The directory dir contains two sub-directories subdir1 and subdir2. subdir1 contains a file file1.ext and an empty second-level sub-directory subsubdir1. subdir2 contains a second-level sub-directory subsubdir2 containing a file file2.ext.

We are interested in finding the longest (number of characters) absolute path to a file within our file system. For example, in the second example above, the longest absolute path is "dir/subdir2/subsubdir2/file2.ext", and its length is 32 (not including the double quotes).

Given a string representing the file system in the above format, return the length of the longest absolute path to file in the abstracted file system. If there is no file in the system, return 0.

Note:
The name of a file contains at least a . and an extension.
The name of a directory or sub-directory will not contain a ..
Time complexity required: O(n) where n is the size of the input string.

Notice that a/aa/aaa/file1.txt is not the longest file path, if there is another path aaaaaaaaaaaaaaaaaaaaa/sth.png.

**Code:**

    public int lengthLongestPath(String input) {
        int maxlen=0;
        Stack<Integer> stack=new Stack<>();
        stack.push(0); // parent's length

        for(String s: input.split("\n")){
            //Find the number of \t
            int lev = s.lastIndexOf("\t")+1; // number of "\t". e.g."\t\t\tfile2.ext", last index is 2, "\t" takes one position, it has three "\t".

            //lev = the number of "\t" the current level has, since the first level has 0 "\t", so we actually have reached the (lev+1)th level, thus it has lev parents. since we pushed a "0" into the stack in the beginning, so there should be (lev + 1) elements in the stack if the top is the immediate parent level of current level. But in stack, it may have paths which are at the same level as the current. This step is aimed to find the immediate parent directory of current level in stack

            while(lev+1 < stack.size()) {
                stack.pop();
            }

            //remove /t: s.length()-lev  (length - number of "\t")
            //add '/' at the end: +1
            //add previous parents' length: +stack.peek().
            int len = stack.peek() + s.length() - lev + 1;
            //push the length to the stack as the parent of next level.
            stack.push(len);
            //if current level is a file, update the max length.
            //len-1 since we don't need to add / at the end of the file.
            if(s.contains(".")) maxlen=Math.max(maxlen, len-1);
        }
        return maxlen;
    }

**394. Decode String** Medium

Given an encoded string, return its decoded string.

The encoding rule is: k[encoded_string], where the encoded_string inside the square brackets is being repeated exactly k times. Note that k is guaranteed to be a positive integer.

You may assume that the input string is always valid; No extra white spaces, square brackets are well-formed, etc.

Furthermore, you may assume that the original data does not contain any digits and that digits are only for those repeat numbers, k. For example, there won't be input like 3a or 2[4].

Examples:

s = "3[a]2[bc]", return "aaabcbc".
s = "3[a2[c]]", return "accaccacc".
s = "2[abc]3[cd]ef", return "abcabccdcdcdef".

**Approach:**

1- create a stack of string builder(or string), and a stack of counts. every time we encounter a '[', we do two things: a) A '[' means there is a substring at an inner level, so we push a new empty sb to the stack for this level; b) we push the number before '[' to the counts stack. 

2- when encounter a letter, we append it to the sb for its level

3- when encounter a digit, we update the current number

4- when encounter a ']', it means the substring string within [] is completed, so we get its count, and add it to its outer level sb.

**Code:**

    public String decodeString(String s) {
        char[] chs = s.toCharArray();
        
        Stack<StringBuffer> strs = new Stack<>(); 
        strs.push(new StringBuffer()); //an empty sb for the outermost level, which is where final res to be stored
		
        Stack<Integer> cnts = new Stack<>();
        int num = 0;// current number
        
        for(int i=0;i<chs.length;i++) {
            char c = chs[i];
            if(c>=48 && c<=57) { // c is 0..9
                num = num*10 + (c-48); // Or (c-'0')
                continue;
            }
            if(c=='[') {
                cnts.push(num);
                num = 0; // reset current number
                strs.push(new StringBuffer()); // start a new substring
            }

            if(c==']') { // c is ']', make copies of top string and add to the next top one
                int cnt = cnts.pop();
                String str = strs.pop().toString();
                StringBuffer nexttop = strs.peek();  // no need to pop and push back
                for(int j=0;j<cnt;j++) nexttop.append(str);
                
                continue;
            }
            
            else { // c is a..z
                StringBuffer top = strs.peek();
                top.append(c);
            }
        }
        
        // finally there must be exactly one string left at bottom of stack (which is the final res)
        StringBuffer res = strs.pop();
        
        return res.toString();
    }

**224. Basic Calculator** Hard

Implement a basic calculator to evaluate a simple expression string.

The expression string may contain open ( and closing parentheses ), the plus + or minus sign -, non-negative integers and empty spaces .

Example 1:

Input: "1 + 1"
Output: 2

Example 2:

Input: " 2-1 + 2 "
Output: 3

Example 3:

Input: "(1+(4+5+2)-3)+(6+8)"
Output: 23

Note:
You may assume that the given expression is always valid.
Do not use the eval built-in library function.

Algorithm  O(2n）every char is pushed and popped   O(n)

Iterate the expression string in reverse order one character at a time because we are processing the expression from left to right. The existence of "()" only means we should process those within an () first but the general left-to-right processing order is not changed.

Since we are reading the expression character by character, we need to be careful when we are reading digits and non-digits. The operands could be formed by multiple characters. A string "123" would mean a numeric 123, which could be formed as: 123 >> 120 + 3 >> 100 + 20 + 3. Thus, if the character read is a digit we need to form the operand by multiplying a power of 10 to the current digit and adding it to the overall operand. We do this since we are processing the string in the reverse order.

The operands could be formed by multiple characters. We need to keep track of an on-going operand. This part is a bit tricky since in this case the string is reversed. Once we encounter a character which is not a digit, we push the operand onto the stack.

When we encounter an opening parenthesis (, this means an expression just ended. Recall we have reversed the expression. So an opening bracket would signify the end of the an expression. This calls for evaluation of the expression by popping operands and operators off the stack till we pop corresponding closing parenthesis. The final result of the expression is pushed back onto the stack.

Note: We are evaluating all the sub-expressions within the main expression. The sub-expressions on the right get pushed first but the main expression itself is evaluated from left to right when all its components are resolved, which is very important for correct results.

For eg. For expression A - (B+C) + (D+E-F), D+E-F is evaluated before B+C. While evaluating D+E-F the order is from left to right. Similarly for the parent expression, all the child components are evaluated and stored on the stack so that final evaluation is left to right.

Push the other non-digits onto to the stack.

Do this until we get the final result. It's possible that we don't have any more characters left to process but the stack is still non-empty. This would happen when the main expression is not enclosed by parenthesis. So, once we are done evaluating the entire expression, we check if the stack is non-empty. If it is, we treat the elements in it as one final expression and evaluate it the same way we would if we had encountered an opening bracket.

We can also cover the original expression with a set of parenthesis to avoid this extra call.

**Code:**

class Solution {

    public int evaluateExpr(Stack<Object> stack) {

        int res = 0;

        if (!stack.empty()) {
            res = (int) stack.pop();
        }

        // Evaluate the expression till we get corresponding ')'
        while (!stack.empty()) {
    
            char sign = (char) stack.pop();
            if (sign == ')')  break;
            if (sign == '+') {
                res += (int) stack.pop();
            } else {
                res -= (int) stack.pop();
            }
        }
        return res;
    }

    public int calculate(String s) {

        int operand = 0;
        int n = 0; // 10 to the power of n
        Stack<Object> stack = new Stack<Object>();

        for (int i = s.length() - 1; i >= 0; i--) {

            char ch = s.charAt(i);

            if (Character.isDigit(ch)) {

                // Forming the operand in reverse order.
                operand = (int) Math.pow(10, n) * (int) (ch - '0') + operand;
                n++;

            } else if (ch != ' ') { // an operator or ( )
                if (n != 0) { // has a suspended number
                    // Save the operand on the stack
                    // As we encounter some non-digit.
                    stack.push(operand);
                    n = 0;
                    operand = 0;

                }
                if (ch == '(') {

                    int res = evaluateExpr(stack); // evaluating the expression within the ()

                    // Append the evaluated result to the stack.
                    // This result is a sub-expression within the parenthesis.
                    stack.push(res);

                } else {
                    // For other non-digits just push onto the stack.
                    stack.push(ch);
                }
            }
        }

        //Push the last operand to stack cuz the expression doesn't start with an operator but we push a number only when encountering an operator.
        if (n != 0) {
            stack.push(operand);
        }

        // Evaluate any left overs in the stack.
        return evaluateExpr(stack);
    }
}

**227. Basic Calculator II** Medium

Implement a basic calculator to evaluate a simple expression string.

The expression string contains only non-negative integers, +, -, *, / operators and empty spaces . The integer division should truncate toward zero.

Example 1:

Input: "3+2*2"
Output: 7

Example 2:

Input: " 3/2 "
Output: 1

Example 3:

Input: " 3+5 / 2 "
Output: 5

e.g.4: 14/2*7 (must be processed from left to right)

**Approach1:** similar to appr 2

1- remember a number can be multiple digit! so get the entire number before an operator

2- by the moment we encounter an operator, we have collected the entire current number, and we check the **previous** operator (_sign_) and deal with the current number accordingly, then reset _sign_ to current operator. We initialize _sign_ to '+', so that when we get the first number, there is a valid previous operator '+' indicating we should push the first number to stack.

3- when we finish traversing the string, the last number has not been pushed/processed to the stack yet cuz it only gets processed when encountering an operator, so we add an operator at the end of the string to get it processed within the loop.

**Code:**

public int calculate(String s) {

    Stack<Integer> st = new Stack<>();// only push operands not operators
    s = s.trim();
    s = "+" + s;
    char sign = '+'; // previous operator
    int res = 0;
    for (int i = 0; i < s.length(); i++) {
      char c = s.charAt(i);

      if (Character.isDigit(c)) { // update the current number
        res = res * 10 + (c - '0');
      } else if (c != ' ') { // an operator

        switch (sign) {
          case '+':
            st.push(res);
            break;
          case '-':
            st.push(-res);
            break;
          case '*':
            res = res * st.pop();
            st.push(res);
            break;
          case '/':
            res = st.pop() / res;
            st.push(res);
            break;
     
        }
        res = 0;
        sign = c;
      }
    }
    // since the string doesn't end with an operator, the last number are not pushed in the stack yet
    // we can add an operator and the end of the string to avoid this repeated piece of code
    switch (sign) {
      case '+':
        st.push(res);
        break;
      case '-':
        st.push(-res);
        break;
      case '*':
        res = res * st.pop();
        st.push(res);
        break;
      case '/':
        res = st.pop() / res;
        st.push(res);
        break;
      case 'x':
        break;
    }
    int ans = 0;
    while (!st.isEmpty()) {
      ans += st.pop();
    }
    return ans;
  }

**Approach2:**

In Java, you have this built-in StringTokenizer API that can help you to split the operators and digits while keeping them all in the result. So in the solution, we only need to deal with Strings.

We're trying to make each operator followed by a digit, so we need to prefix a "+" in front of the input string.
1 + 2 -> + 1 + 2.

**Code:**

 import java.util.StringTokenizer;

 public int calculate(String s) {

        Stack<Integer> stack = new Stack<>();
        StringTokenizer st = new StringTokenizer("+" + s, "+-*/", true);
        int res = 0;
        while (st.hasMoreTokens()) {
            String cur = st.nextToken();
			//the input is guaranteed to be valid, so it must followed by a digit
            Integer nextInt = Integer.parseInt(st.nextToken().trim());
            switch (cur) {
                case "+":
                    stack.push(nextInt);
                    break;
                case "-":
                    stack.push(-nextInt);
                    break;
                case "*":
                    stack.push(stack.pop() * nextInt);
                    break;
                case "/":
                    stack.push(stack.pop() / nextInt);
                    break;
            }
        }

        while (!stack.isEmpty()) {
            res += stack.pop();
        }
        return res;
    }

**Approach3:**

1- the expression should be processed from left to right, but the + and - operations should hold till * and / operations are completed.

**Code:** O(n) - O(n)

    public int calculate(String s) {
        
        Stack<String> st = new Stack<> ();
        int res = 0; // current number
        char op = 'x'; // to store previous * or /Z¸¸¸
        
        for (int i = 0; i < s.length(); i++){
            char c = s.charAt(i);
            
            if (Character.isDigit(c)){ // update the current number
                res = res * 10 +  (c - '0');
            }
            else if (c == '+' || c == '-' || c == '*' || c == '/'){
                // check if previous operator is * or /    
                if (op != 'x') {
                    if (op == '/'){
                        res = Integer.valueOf(st.pop()) / res;
                    }
                    else res = res * Integer.valueOf(st.pop());
                    // reset op
                    op = 'x';
                }
                // push the number to stack
                st.push(String.valueOf(res));
                // reset current number to 0
                res = 0; 
                
                if (c == '+' || c == '-') {
                    st.push(String.valueOf(c));
                }
                else op = c; //  * or /
            }
        }
        // the last number in the expression hasn't been pushed 
        if (op != 'x') {
            if (op == '/'){
                res = Integer.valueOf(st.pop()) / res;
            }
            else res = res * Integer.valueOf(st.pop());
        }
        st.push(String.valueOf(res));

        // should be processed from left to right
        Stack<String> rev = new Stack<>();
        while (!st.isEmpty()) {
            rev.push(st.pop());
        }
        // get the first number in the expression
        if (!rev.isEmpty()){
            res = Integer.valueOf(rev.pop()); 
        }
        //processing + and - operations from left to right
        while (!rev.isEmpty()){
            String oper = rev.pop();
            if (oper.equals("+")){
                res += Integer.valueOf(rev.pop());
            }
            else res -= Integer.valueOf(rev.pop());
        }
        return res;
    }

**385. Mini Parser** Medium

Given a nested list of integers represented as a string, implement a parser to deserialize it.

Each element is either an integer, or a list -- whose elements may also be integers or other lists.

Note: You may assume that the string is well-formed:

String is non-empty.
String does not contain white spaces.
String contains only digits 0-9, [, - ,, ].

Example 1:

Given s = "324",

You should return a NestedInteger object which contains a single integer 324.

Example 2:

Given s = "[123,[456,[789]]]",

Return a NestedInteger object containing a nested list with 2 elements:

1. An integer containing value 123.
2. A nested list containing two elements:
    i.  An integer containing value 456.
    ii. A nested list with one element:
         a. An integer containing value 789.


/**
 * // This is the interface that allows for creating nested lists.
 * // You should not implement it, or speculate about its implementation
 * public interface NestedInteger {
 *     // Constructor initializes an empty nested list.
 *     public NestedInteger();
 *
 *     // Constructor initializes a single integer.
 *     public NestedInteger(int value);
 *
 *     // @return true if this NestedInteger holds a single integer, rather than a nested list.
 *     public boolean isInteger();
 *
 *     // @return the single integer that this NestedInteger holds, if it holds a single integer
 *     // Return null if this NestedInteger holds a nested list
 *     public Integer getInteger();
 *
 *     // Set this NestedInteger to hold a single integer.
 *     public void setInteger(int value);
 *
 *     // Set this NestedInteger to hold a nested list and adds a nested integer to it.
 *     public void add(NestedInteger ni);
 *
 *     // @return the nested list that this NestedInteger holds, if it holds a nested list
 *     // Return null if this NestedInteger holds a single integer
 *     public List<NestedInteger> getList();
 * }
 */

**Approach1:**  Recursive 

1- try to return new NestedInteger(Integer.valueOf(s)), if it's a single integer ("123"), then returns successfully, otherwise continue.

2- traverse the string from position 1 to position (len - 2), cuz if it's not a single integer, then the list must be within a [].  

3- if cur char is a digit, then start to record the digits to get the final number

4- if char = '-', then recored the sign and make the final number negative later.

5- if char = ',' or when cur i = (len - 2) (before ']'), then we add the number to result.

4- if char = '[', then we start to count how many pairs of [] are there till we get a legal sequences of [ and ]. then we call recursively on this sequence(substring) and add its result to the current result.

**Code:**

    public NestedInteger deserialize(String s) {
        //"[123,456,[788,799,833],[[]],10,[]]"
        try {
            return new NestedInteger(Integer.valueOf(s)); // e.g. "123": no ',' or '[]'
        } catch (Exception e) {
            // **will continue **
        }
        NestedInteger result = new NestedInteger();
        
        int carry = 0;
        boolean neg = false, carried = false;
        for (int i = 1; i < s.length() - 1; i++) { // starting from position 1 ending at s.length() - 2
            char c = s.charAt(i);
            if (Character.isDigit(c)) {
                carry = carry * 10 + (c - '0');
                carried = true;
            } else if (c == '-') {
                neg = true;
            } else if (c == '[') {
                int pair = 1, prev = i;
                while (++i < s.length() - 1 && pair != 0) {// if pair = 0, then we get a legal sequence of []
                    if (s.charAt(i) == ']') {
                        pair--;
                    } else if (s.charAt(i) == '[') {
                        pair++;
                    }
                }
                result.add(deserialize(s.substring(prev, i + 1)));// a legal sequence of [ and ]
            } 
            if (c == ',' || i == s.length() - 2) { 
                if (carried) { // if (carry != 0) is the same, so no need for the variable carried
                    result.add(new NestedInteger(neg?-carry:carry));
                    neg = false;
                    carry = 0;
                    carried = false;
                }
            }
        }
        return result;// f("[]") returns an empty result.
    }

**Approach2:** Stack

1- 

**Code:**

    public NestedInteger deserialize(String s) {

        //"[123,456,[788,799,833],[[]],10,[]]"
        // [123,[456]] VS [123,456]
        // [123,[456]] -> 
        // new NI.add(new NI(123))
        //       .add(new NI.add(new NI(456))
        // [123,456] ->
        // new NI.add(new NI(123))
        //       .add(new NI(456))
        
        if (s.charAt(0) != '[') return new NestedInteger(Integer.valueOf(s));
        
        int len = s.length();
        Stack<NestedInteger> stack = new Stack<>();
        
        int i = 0;
        
        while ( i < len ) {
            
            if (Character.isDigit(s.charAt(i))) {
                int start = i;
                
                while (i < len && Character.isDigit(s.charAt(i))) {
                    i++;
                }
                
                int number = Integer.valueOf(s.substring(start, i));
                
                if (start > 0 && s.charAt(start - 1) == '-') {
                    number *= -1;
                }
                
                stack.peek().add(new NestedInteger(number));
                
                continue; // i has already been incremented
                
            } else if (s.charAt(i) == '[') {
                stack.push(new NestedInteger());
            } else if (s.charAt(i) == ']') {
                NestedInteger removed = stack.pop();
                if (!stack.isEmpty()){
                    stack.peek().add(removed);
                }  
                else stack.push(removed); // the outmost []
            } 
            i++;
        }
        return stack.pop();
        // we can also push a NestedInteger({}) into the stack before traversing s
        // then return stack.pop().getList().get(0); cuz final result is added to it as the the first element
        e.g.[123,[456,[789]]] -> {[123,[456,[789]]]};  "123" -> {"123"}
    }


**215. Kth Largest Element in an Array** Medium

Find the kth largest element in an unsorted array. Note that it is the kth largest element in the sorted order, not the kth distinct element.

Example 1:

Input: [3,2,1,5,6,4] and k = 2
Output: 5

Example 2:

Input: [3,2,3,1,2,4,5,5,6] and k = 4
Output: 4

Note:
You may assume k is always valid, 1 ≤ k ≤ array's length.

**Approach:**

The idea is to init a heap "the smallest element first", and add all elements from the array into this heap one by one keeping the size of the heap always less or equal to k. That would results in a heap containing k largest elements of the array.

The head of this heap is the answer, i.e. the kth largest element of the array.

The time complexity of adding an element in a heap of size k is O(logk), and we do it N times that means O(Nlogk) time complexity for the algorithm.

This algorithm improves time complexity, but one pays with O(k) space complexity.

**Code:**  

    public int findKthLargest(int[] nums, int k) {
        PriorityQueue<Integer> pq = new PriorityQueue();
        for (int i : nums){
            pq.add(i);
            if (pq.size() > k){ // keep the heap size <= k
                pq.poll();
            }
        }
        return pq.peek();
    }


**Approach2:** QuickSort(pick a pivot) O(n)-O(1)

**Code:**

class Solution {
  public int quickselect(int[] arr, int k) {

    int n = arr.length;
    int left = 0;
    int right = n - 1;

    Random rand = new Random(0);

    while (left <= right) {
      int choosenPivotIndex = rand.nextInt(right - left + 1) + left; // Pick a random pivot. Bounds are [left, right].

      int finalIndexOfChoosenPivot = partition(arr, left, right, choosenPivotIndex);

      if (finalIndexOfChoosenPivot == n - k) {

        return arr[finalIndexOfChoosenPivot];

      } else if (finalIndexOfChoosenPivot > n - k) {

        right = finalIndexOfChoosenPivot - 1;

      } else {

        left = finalIndexOfChoosenPivot + 1;
      }
    }

    throw new Exception("item not found");
  }

  private int partition(int[] arr, int left, int right, int pivotIndex) {
    // Grab the value at the pivot index we passed in
    int pivotValue = arr[pivotIndex];

    int lesserItemsTailIndex = left; // position of the first number which is greater than pivot

    swap(arr, pivotIndex, right);

    for (int i = left; i < right; i++) {

      if (arr[i] < pivotValue) {
        swap(arr, i, lesserItemsTailIndex);
        lesserItemsTailIndex++;
      }
    }

    // partitioning is done. Swap the pivot item BACK into the space
    swap(arr, right, lesserItemsTailIndex);

    return lesserItemsTailIndex;
  }

  private void swap(int[] arr, int first, int second) {
    int temp = arr[first];
    arr[first] = arr[second];
    arr[second] = temp;
  }
}

**347. Top K Frequent Elements **Medium

Given a non-empty array of integers, return the k most frequent elements.

Example 1:

Input: nums = [1,1,1,2,2,3], k = 2
Output: [1,2]

Example 2:

Input: nums = [1], k = 1
Output: [1]

Note:

You may assume k is always valid, 1 ≤ k ≤ number of unique elements.
Your algorithm's time complexity must be better than O(n log n), where n is the array's size.

**Code:**  O(nlogk) - O(n)

    public List<Integer> topKFrequent(int[] nums, int k) {
        HashMap<Integer, Integer> map = new HashMap<>();
        PriorityQueue heap = new PriorityQueue((n1, n2) -> map.get(n1) - map.get(n2));
        for (int i = 0; i < nums.length; i++){ // O(n)
            int count = map.getOrDefault(nums[i], 0) + 1;
            map.put(nums[i], count);
        }
        for (Integer n : map.keySet()){ // O(nlogk)
            heap.add(n);
            if (heap.size() > k){
                heap.poll();
            }
        }

        return new ArrayList(Arrays.asList(heap.toArray()));// O(k) Collections.

       // build output list  O(klogk)
    //List<Integer> top_k = new LinkedList();
    //while (!heap.isEmpty())
      //top_k.add(heap.poll()); -> O(logk)
    //Collections.reverse(top_k);
        
    }

**332. Reconstruct Itinerary** Medium

Given a list of airline tickets represented by pairs of departure and arrival airports [from, to], reconstruct the itinerary in order. All of the tickets belong to a man who departs from JFK. Thus, the itinerary must begin with JFK.

Note:

If there are multiple valid itineraries, you should return the itinerary that has the smallest lexical order when read as a single string. For example, the itinerary ["JFK", "LGA"] has a smaller lexical order than ["JFK", "LGB"].
All airports are represented by three capital letters (IATA code).
You may assume all tickets form at least one valid itinerary.

Example 1:

Input: [["MUC", "LHR"], ["JFK", "MUC"], ["SFO", "SJC"], ["LHR", "SFO"]]
Output: ["JFK", "MUC", "LHR", "SFO", "SJC"]

Example 2:

Input: [["JFK","SFO"],["JFK","ATL"],["SFO","ATL"],["ATL","JFK"],["ATL","SFO"]]
Output: ["JFK","ATL","JFK","SFO","ATL","SFO"]
Explanation: Another possible reconstruction is ["JFK","SFO","ATL","JFK","ATL","SFO"].
             But it is larger in lexical order.


**Approach:** HashMap + PriorityQueue + DFS

1- use a hash map to store departure airports and their corresponding arrival airports.

2- use a pq for the arrival airports of each departure airport since it must be in ascending lexical order

3- use dfs to construct the itinerary. starting from "JFK", call recursively on each of its destinations. if the cur departure airport has no next destination (pq = null or pq.isEmpty), then it is the last stop in the itinerary, add it to res and return (previous stops will be added to the front of res one by one upon return). 

4- in cases like [["JFK","KUL"],["JFK","NRT"],["NRT","JFK"]], the first destination of JFK -- KUL, has no pq(not in the map), so it is the end of the itinerary. after it is added to res and return, if there is more dest for JFK, we call recursively on the original second dest NRT, from there we call recursively on the next destination -- JFK, now since JFK has no more dest left, we add it to the front of res and return. That is because, if we found the last destination (a) from stop S before we are through the itinerary, then there must be another dest (b) from the same departure airport S. and setting off from (b) we will definitely go back to S, which is followed by (a)

5- the reason we have a while loop here is for the case that we found the last destination before we are through the itinerary. if this is not allowed, then we do not need the while loop cuz we hit every node just by recursive calls.

 **Code:**

    public List<String> findItinerary(List<List<String>> tickets) {
        HashMap<String, PriorityQueue<String>> map = new HashMap<>();
        
        for (List<String> list : tickets) {
            String s = list.get(0);
            if (!map.containsKey(s)){
                map.put(s, new PriorityQueue<>());
            }
            map.get(s).offer(list.get(1));
        }
        List<String> res = new LinkedList<>();
        dfs(map, res, "JFK");
        return res;
    }
    
    public void dfs(Map<String, PriorityQueue<String>> map, List<String> res, String curr){
        
        PriorityQueue<String> nexts = map.get(curr);
        while(nexts != null && !nexts.isEmpty()){ // [["JFK","KUL"],["JFK","NRT"],["NRT","JFK"]]
            String next = nexts.poll();//visited
            dfs(map, res, next);
        }
        res.add(0, curr);
    }

**341. Flatten Nested List Iterator** Medium

Given a nested list of integers, implement an iterator to flatten it.

Each element is either an integer, or a list -- whose elements may also be integers or other lists.

Example 1:

Input: [[1,1],2,[1,1]]
Output: [1,1,2,1,1]
Explanation: By calling next repeatedly until hasNext returns false, 
             the order of elements returned by next should be: [1,1,2,1,1].
Example 2:

Input: [1,[4,[6]]]
Output: [1,4,6]
Explanation: By calling next repeatedly until hasNext returns false, 
             the order of elements returned by next should be: [1,4,6].

**Approach1:**

1- use an inner NestedIterator to track any inner nested list (nestItr)

2- use a list iterator for the entire outer nested list (itr)

3- For hasNext(): case 1.if we are within an inner list(nestItr != null) return true if nestItr.hasNext() [recursive call].

4- case 2. if we are not in an inner list or the inner list has no next integer, then while the outer list has next, we get the next nestedInteger, if it's an integer, return true. if it's a list, we enter this inner list and repeat case 1.

5- For next(): we call it only when it has a next. if itg is an integer, return the integer, if it's a list, then we must be on an inner nestedIterator and there is a next, so we call next() on the inner nestedIterator.

/**
 * // This is the interface that allows for creating nested lists.
 * // You should not implement it, or speculate about its implementation
 * public interface NestedInteger {
 *y
 *     // @return true if this NestedInteger holds a single integer, rather than a nested list.
 *     public boolean isInteger();
 *
 *     // @return the single integer that this NestedInteger holds, if it holds a single integer
 *     // Return null if this NestedInteger holds a nested list
 *     public Integer getInteger();
 *
 *     // @return the nested list that this NestedInteger holds, if it holds a nested list
 *     // Return null if this NestedInteger holds a single integer
 *     public List<NestedInteger> getList();
 * }
 */

public class NestedIterator implements Iterator<Integer> {
    
    private NestedIterator nestItr = null;// for inner nestedList
    private Iterator<NestedInteger> itr; // for the outter nestedList
    private NestedInteger itg; // cur element in list

    public NestedIterator(List<NestedInteger> nestedList) {
        itr = nestedList.iterator();
    }

    @Override
    public Integer next() { // we always call hasNext() first in main method so no need to justify here again.
        // check outer iterator to see if the current element is an integer or list, if we are within a list, return inner iterator
        return (itg.isInteger()) ? itg.getInteger() : nestItr.next();
    }

    @Override
    public boolean hasNext() { // "[[[]]]" -> false  "[[], 2]" -> true
        
        if (nestItr != null && nestItr.hasNext()){ // the inner nested list has a next integer
            return true;
        }
        // current inner list has no more next, going out of the list and continuing with the outer list
        while(itr.hasNext()){ // "[[], 2]" 
            itg = itr.next();
            if (itg.isInteger()) { // return true when see an integer (it's like a base case)
                return true;
            }
            // encounter another nested list
            // reinitialize the inner iterator(move the inner iterator to the new nested list
            nestItr = new NestedIterator(itg.getList()); 
            // call hasNext() recursively on nestItr till we find an integer
            if (nestItr.hasNext()){
                return true;
            }
            
        }
        
        return false;
        
    }
}

/**
 * Your NestedIterator object will be instantiated and called as such:
 * NestedIterator i = new NestedIterator(nestedList);
 * while (i.hasNext()) v[f()] = i.next();
 */

**Approach2：**

1- flatten the entire list in the beginning and store elements in a queue.

2- this approach is not so efficient if the list is very long but we only need the first few elements.

**Code:**

public class NestedIterator implements Iterator<Integer> {

    private Queue<Integer> queue = new LinkedList<>();

    public NestedIterator(List<NestedInteger> nestedList) {
        build(nestedList);
    }

    public void build(List<NestedInteger> nestedList){
        if(nestedList==null || nestedList.size()==0) return ;
        for(NestedInteger nestedInteger : nestedList){
            if(nestedInteger.isInteger()){
                queue.add(nestedInteger.getInteger());
            }else{
                build(nestedInteger.getList());
            }
        }
    }

    @Override
    public Integer next() {
        return queue.poll();
    }

    @Override
    public boolean hasNext() {
        return !queue.isEmpty();
    }
}

**Approach3:**

1- use a queue to store flattened integer 

2- use a Stack<Iterator<NestedInteger>> to mark where the iterator are before we enter an inner list and reset the iterator, so when we exit the inner list without finding an integer, we continue from there and keep searching.

3- when we exit an inner list without finding an integer, we pop out the iterator for it from the stack

**Code:**

public class NestedIterator implements Iterator<Integer> {
    
    private Iterator<NestedInteger> iter;

    private Stack<Iterator<NestedInteger>> stack = new Stack<>();
    private Queue<Integer> queue = new LinkedList<>();

    public NestedIterator(List<NestedInteger> nestedList) {
        iter = nestedList.iterator();
    }

    @Override
    public Integer next() {
        return queue.poll();
    }

    @Override
    public boolean hasNext() {
        if(iter.hasNext()) {
            NestedInteger ni = iter.next();
            if(ni.isInteger()) {
                queue.add(ni.getInteger());
                return true;
            } else { // inner list
                stack.push(iter);//mark where the current iterator are up to
                iter = ni.getList().iterator();// iter is entering the inner list
            }
        } else {
            if(!stack.isEmpty()){
                // iter is getting out of the inner list and back to the outer list, 
                //at where it entered the inner list.
                iter = stack.pop();
            } else {// "[[]]"
                return false;
            }
        }
        // call recursively on the new inner list or on the outer list after exiting an inner list
        return hasNext();
    }
}

**895. Maximum Frequency Stack**

Implement FreqStack, a class which simulates the operation of a stack-like data structure.

FreqStack has two functions:

push(int x), which pushes an integer x onto the stack.
pop(), which removes and returns the most frequent element in the stack.
If there is a tie for most frequent element, the element closest to the top of the stack is removed and returned.
 

Example 1:

Input: 

["FreqStack","push","push","push","push","push","push","pop","pop","pop","pop"],
[[],[5],[7],[5],[7],[4],[5],[],[],[],[]]

Output: [null,null,null,null,null,null,null,5,7,5,4]

Explanation:
After making six .push operations, the stack is [5,7,5,7,4,5] from bottom to top.  Then:

pop() -> returns 5, as 5 is the most frequent.
The stack becomes [5,7,5,7,4].

pop() -> returns 7, as 5 and 7 is the most frequent, but 7 is closest to the top.
The stack becomes [5,7,5,4].

pop() -> returns 5.
The stack becomes [5,7,4].

pop() -> returns 4.
The stack becomes [5,7].
 

Note:

Calls to FreqStack.push(int x) will be such that 0 <= x <= 10^9.
It is guaranteed that FreqStack.pop() won't be called if the stack has zero elements.
The total number of FreqStack.push calls will not exceed 10000 in a single test case.
The total number of FreqStack.pop calls will not exceed 10000 in a single test case.
The total number of FreqStack.push and FreqStack.pop calls will not exceed 150000 across all test cases.


**Code:**

class FreqStack {
    
    HashMap<Integer, Integer> freq; // mapping between numbers and their frequencies
    HashMap<Integer, Stack<Integer>> group; // mapping between frequencies and a stack of numbers of particular frequency
    int max;

    public FreqStack() {
        this.freq = new HashMap<>();
        this.group = new HashMap<>();
        this.max = 0;
    }
    
    public void push(int x) {
        int count = freq.getOrDefault(x, 0) + 1;

        // increase frequency
        freq.put(x, count);

        // update group map
        group.computeIfAbsent(count, k -> new Stack<Integer>()).push(x);
        // group.computeIfAbsent(count, k -> new Stack<Integer>())
        // group.get(count).push(x)

        // update max
        if (count > max){
            max = count;
        }
        
    }
    
    public int pop() {
        Stack<Integer> s = group.get(max);
        // s could not be empty at this point
        int top = s.pop();
        if (s.isEmpty()) {
            max--;
        }
        freq.put(top, freq.get(top)-1);
        //no need to update the group map cuz when we push 5 three times, 5 is pushed into the stacks for freq1, freq2, and freq3
        // 1 - <5,7,4>
        // 2 - <5,7>
        // 3 - <5>
        return top;
    }
}

/**
 * Your FreqStack object will be instantiated and called as such:
 * FreqStack obj = new FreqStack();
 * obj.push(x);
 * int param_2 = obj.pop();
 */


**716. Max Stack** Easy

Design a max stack that supports push, pop, top, peekMax and popMax.

push(x) -- Push element x onto stack.
pop() -- Remove the element on top of the stack and return it.
top() -- Get the element on the top.
peekMax() -- Retrieve the maximum element in the stack.
popMax() -- Retrieve the maximum element in the stack, and remove it. If you find more than one maximum elements, only remove the top-most one.

Example 1:

MaxStack stack = new MaxStack();

stack.push(5); 

stack.push(1);

stack.push(5);

stack.top(); -> 5

stack.popMax(); -> 5

stack.top(); -> 1

stack.peekMax(); -> 5

stack.pop(); -> 1

stack.top(); -> 5

Note:

-1e7 <= x <= 1e7

Number of operations won't exceed 10000.

The last four operations won't be called when stack is empty.

**Code:** O(n)

    class MaxStack {

        /**
         * initialize your data structure here.
         */

        Stack<Integer> stack;
        Stack<Integer> maxStack; // store the current max at each point a new integer is added. e.g. [2,1,5,3,9] -> [2,2,5,5,9]


        public MaxStack() {
            stack = new Stack();
            maxStack = new Stack();
        }

        public void push(int x) {
            int max = maxStack.isEmpty() ? x : maxStack.peek();
            maxStack.push(max > x ? max : x);
            stack.push(x);
        }

        public int pop() {
            maxStack.pop();
            return stack.pop();
        }

        public int top() {
            return stack.peek();
        }

        public int peekMax() {
            return maxStack.peek();
        }

        public int popMax() {
            int max = peekMax();
            Stack<Integer> buffer = new Stack();
            while (top() != max) buffer.push(pop()); // not buffer.push(stack.pop())!!! 
            pop();
            while (!buffer.isEmpty()){
                  push(buffer.pop()); // not stack.push(buffer.pop())!!!
            }
            return max;
        }
    }

**Code2:** . O(lg(n)) TreeMap + DoubleLinkedList

    TreeMap<Integer, List<Node>> map; // store elements in natural ascending order
    DoubleLinkedList dll;

    public MaxStack() {
        map = new TreeMap();
        dll = new DoubleLinkedList();
    }

    public void push(int x) {
        Node node = dll.add(x);
        if(!map.containsKey(x))
            map.put(x, new ArrayList<Node>());
        map.get(x).add(node);
    }

    public int pop() {
        int val = dll.pop();
        List<Node> L = map.get(val);
        L.remove(L.size() - 1);
        if (L.isEmpty()) map.remove(val);
        return val;
    }

    public int top() {
        return dll.peek();
    }

    public int peekMax() {
        return map.lastKey();// Returns the last (highest) key currently in this map.
    }

    public int popMax() {
        int max = peekMax();
        List<Node> L = map.get(max);
        Node node = L.remove(L.size() - 1);
        dll.unlink(node);
        if (L.isEmpty()) map.remove(max);
        return max;
    }
}

class DoubleLinkedList {
    Node head, tail;

    public DoubleLinkedList() {
        head = new Node(0);
        tail = new Node(0);
        head.next = tail;
        tail.prev = head;
    }

    public Node add(int val) {
        Node x = new Node(val);
        x.next = tail;
        x.prev = tail.prev;
        tail.prev = x;
        x.prev.next = x;
        return x;
    }

    public int pop() {
        return unlink(tail.prev).val;
    }

    public int peek() {
        return tail.prev.val;
    }

    public Node unlink(Node node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
        return node;
    }
}

class Node {
    int val;
    Node prev, next;
    public Node(int v) {val = v;}
}

**295. Find Median from Data Stream** Hard

Median is the middle value in an ordered integer list. If the size of the list is even, there is no middle value. So the median is the mean of the two middle value.

For example,
[2,3,4], the median is 3

[2,3], the median is (2 + 3) / 2 = 2.5

Design a data structure that supports the following two operations:

void addNum(int num) - Add a integer number from the data stream to the data structure.
double findMedian() - Return the median of all elements so far.
 

Example:

addNum(1)
addNum(2)
findMedian() -> 1.5
addNum(3) 
findMedian() -> 2
 

Follow up:

If all integer numbers from the stream are between 0 and 100, how would you optimize it?

If 99% of all integer numbers from the stream are between 0 and 100, how would you optimize it?


**Approach:**

1- use one priority queue for the smaller half, use another pq for the greater half. 

2- insertion: when smaller half is empty or number is smaller than the top of it, then insert in smaller half; else add in greater half

3- maintain balance: 0 <= smaller.size - greater.size <= 1. otherwise move the top of smaller or greater to the other half

4- findMedian: if smaller.size - greater.size = 1, then has odd number of elements, then median is smaller.top; otherwise even number -> (smaller.top + greater.top)/2

5- should cast the sum to (double)(smaller.top + greater.top), before do sum/2

**Code:**

class MedianFinder {
    
    private PriorityQueue<Integer> smallers; // max heap
    private PriorityQueue<Integer> greaters; // min heap

    /** initialize your data structure here. */
    public MedianFinder() {
        greaters = new PriorityQueue<>(); // min heap by default
        smallers = new PriorityQueue<>((a, b) -> b - a);

//        smallers = new PriorityQueue<>(new Comparator<Integer>(){
//            @Override
//            public int compare(Integer a, Integer b){
//                return b-a;
//            }
//        });
    }
    
    public void addNum(int num) {
        if (smallers.isEmpty() || num <= smallers.element()){
            smallers.add(num);
        }
        else {
            greaters.add(num);
        }
        // balancing
        if (smallers.size() < greaters.size()){
            // move the smallest in greaters to smallers
            smallers.add(greaters.poll());
        }
        else if (smallers.size() - greaters.size() > 1) {
            // move the greatest in smallers to greaters
            greaters.add(smallers.poll());
        }
    }
    
    public double findMedian() {
        if (smallers.size() - greaters.size() == 1){ // odd
            return (double)smallers.element();
        }
        // even
        return ((double)(smallers.element() + greaters.element()))/2;
    }
}

/**
 * Your MedianFinder object will be instantiated and called as such:
 * MedianFinder obj = new MedianFinder();
 * obj.addNum(num);
 * double param_2 = obj.findMedian();
 */