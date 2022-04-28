**207. Course Schedule Medium**

There are a total of numCourses courses you have to take, labeled from 0 to numCourses - 1. You are given an array prerequisites where prerequisites[i] = [ai, bi] indicates that you must take course bi first if you want to take course ai.

For example, the pair [0, 1], indicates that to take course 0 you have to first take course 1.
Return true if you can finish all courses. Otherwise, return false.

Example 1:

Input: numCourses = 2, prerequisites = [[1,0]]
Output: true
Explanation: There are a total of 2 courses to take. 
To take course 1 you should have finished course 0. So it is possible.

**Code** 

class Solution {

    public boolean canFinish(int numCourses, int[][] prerequisites) {

        int[] indegree = new int[numCourses];
        Map<Integer, List<Integer>> map = new HashMap<>();
        int n = prerequisites.length;
        
        for(int i = 0; i < n; i++){ 
            indegree[prerequisites[i][0]]++; // build indegree
            if(!map.containsKey(prerequisites[i][1])){ // build map
                map.put(prerequisites[i][1], new ArrayList<>());
            }
            map.get(prerequisites[i][1]).add(prerequisites[i][0]);
        }
        
        //Topological Sort + BFS
        Queue<Integer> q = new LinkedList<>();
        for (int i = 0; i < indegree.length; i++){
            if (indegree[i] == 0) q.add(i);
        }
        while(!q.isEmpty()){
            int cur = q.poll();
            List<Integer> toTake = map.get(cur);
            for (int i = 0; toTake != null && i < toTake.size(); i++){
                indegree[toTake.get(i)]--;
                if (indegree[toTake.get(i)] == 0) q.add(toTake.get(i));
            }
        }
        for (int i : indegree){
            if (i != 0) return false;
        }
        return true;
    }
}

133. Clone Graph Medium

Given a reference of a node in a connected undirected graph.

Return a deep copy (clone) of the graph.

Each node in the graph contains a value (int) and a list (List[Node]) of its neighbors.

class Node {
    public int val;
    public List<Node> neighbors;
}

**Code**

/*
// Definition for a Node.
class Node {
    public int val;
    public List<Node> neighbors;
    public Node() {
        val = 0;
        neighbors = new ArrayList<Node>();
    }
    public Node(int _val) {
        val = _val;
        neighbors = new ArrayList<Node>();
    }
    public Node(int _val, ArrayList<Node> _neighbors) {
        val = _val;
        neighbors = _neighbors;
    }
}
*/

class Solution {
    
     
    Map<Node, Node> map = new HashMap<>();
    public Node cloneGraph(Node node) {

        if (node == null) return null;
        return dfs(node); // deep copy of node
    }
    
    public Node dfs(Node node){

        if (node == null) return null;
        // if node is deep copied already
        if (map.containsKey(node)){
            return map.get(node); // return its deep copy
        }
        else{
            // deep copy value along the way from top to bottom
            Node newNode = new Node(node.val);
            map.put(node, newNode); // must put new node to map before copy neighbors. 先找到所有的点
            // deep copy neighbors 再完善关系（neighbor list is completed bottom to up while returning)
            List<Node> list = new ArrayList<>();
            for(Node nei : node.neighbors){
                list.add(dfs(nei)); // add deep copy of nei
            }
            newNode.neighbors = list;
            return newNode;
        }
    }
}

130. Surrounded Regions Medium

Given an m x n matrix board containing 'X' and 'O', capture all regions that are 4-directionally surrounded by 'X'.

A region is captured by flipping all 'O's into 'X's in that surrounded region.

**Code**

class Solution {
    
    public void solve(char[][] board) {
        
        if (board == null || board.length == 0) return;
        
        int n = board.length;
        int m = board[0].length;
        
        
        for (int i = 0, j = 0; i < n; i++){
            
            if (board[i][j] == 'O'){
                helper(board, i, j);
            }
        }
        for (int i = 0, j = m-1; i < n; i++){
            if (board[i][j] == 'O'){
                helper(board, i, j);
            }
        }
        for (int i = 0, j = 0; j < m; j++){
            if (board[i][j] == 'O'){
                helper(board, i, j);
            }
        }
        for (int i = n-1, j = 0; j < m; j++){
            if (board[i][j] == 'O'){
                helper(board, i, j);
            }
        }
        
        for (int i = 0; i < n; i++){
            for (int j = 0; j < m; j++){
                if (board[i][j] == 'O'){
                    board[i][j] = 'X'; 
                }
            }
        }
        for (int i = 0; i < n; i++){
            for (int j = 0; j < m; j++){
                if (board[i][j] == 'A'){
                    board[i][j] = 'O'; 
                }
            }
        }
    }
    
    public void helper(char[][] board, int i, int j){

        if(i < 0 || i >= board.length || j < 0 || j >= board[0].length) return;
        if (board[i][j] == 'X' || board[i][j] == 'A') return; 

        board[i][j] = 'A'; // no need to be flipped
        System.out.println(i + ":" + j + "     " + board[i][j]);
        
        helper(board, i, j+1);
        helper(board, i, j-1);
        helper(board, i+1, j);
        helper(board, i-1, j);
        
    }
    
}


**Topological Sorting** https://www.youtube.com/watch?v=z-mB8ZL6mjoc

**51. N-Queens** Hard

The n-queens puzzle is the problem of placing n queens on an n x n chessboard such that no two queens attack each other.

Given an integer n, return all distinct solutions to the n-queens puzzle. You may return the answer in any order.

Each solution contains a distinct board configuration of the n-queens' placement, where 'Q' and '.' both indicate a queen and an empty space, respectively.

**Approach**

https://www.youtube.com/watch?v=Xa-yETqFNEQ&t=6s 

https://www.youtube.com/watch?v=Poh9n6RxNvw

https://www.youtube.com/watch?v=_ey1pyQy7Bg


**Code**

class Solution {

    Set<Integer> col = new HashSet<>();
    Set<Integer> diff = new HashSet<>(); // left diagonal
    Set<Integer> sum = new HashSet<>(); // right diagonal
    
    public List<List<String>> solveNQueens(int n) {

        List<List<String>> res = new ArrayList<>();
        if (n <= 0) return res;
        char[][] board = new char[n][n];
        for (int i = 0; i < n; i++){
            for (int j = 0; j < n; j++){
                board[i][j] = '.';
            }
        }
        helper(n, 0, board, res);
        return res;
    }
    
    public void helper(int n, int level, char[][] board, List<List<String>> res){

        if (level == n){
            List<String> temp = new ArrayList<>();
            for (int i = 0; i < n; i++){
                temp.add(String.valueOf(board[i])); // char array to String
            }
            res.add(temp);
        }
        
        for (int i = 0; i < n; i++){
            if (!col.contains(i) && !diff.contains(level-i) && !sum.contains(level+i)){
                col.add(i);
                diff.add(level-i);
                sum.add(level+i);
                board[level][i] = 'Q';
                helper(n, level+1, board, res);
                board[level][i] = '.';
                col.remove(i);
                diff.remove(level-i);
                sum.remove(level+i);
            }
        }
    }
}


**52. N-Queens II** Hard

The n-queens puzzle is the problem of placing n queens on an n x n chessboard such that no two queens attack each other.

Given an integer n, return the number of distinct solutions to the n-queens puzzle.

**Code**

class Solution {

    int res = 0;
    Set<Integer> col = new HashSet<>();
    Set<Integer> diff = new HashSet<>(); // left diagonal
    Set<Integer> sum = new HashSet<>(); // right diagonal
    public int totalNQueens(int n) {

        
        if (n <= 0) return res;
        helper(0, n);
        return res;
    }
    
    public void helper(int level, int n){ // level represents row
        
        if (level == n) {
            res++;
            return;
        }
        // run one level by one level, so row will never be the same
        for (int i = 0; i < n; i++){ // i represents col
            if (!col.contains(i) && !diff.contains(level-i) && !sum.contains(level+i)){
                col.add(i);
                diff.add(level-i);
                sum.add(level+i);
                helper(level+1, n);
                col.remove(i);
                diff.remove(level-i);
                sum.remove(level+i);
            }
            
        }
    }
}


**127. Word Ladder Medium** https://www.youtube.com/watch?v=vWPCm69MSfs

Given two words (beginWord and endWord), and a dictionary's word list, find the length of shortest transformation sequence from beginWord to endWord, such that:

Only one letter can be changed at a time.
Each transformed word must exist in the word list. Note that beginWord is not a transformed word.

Note:

Return 0 if there is no such transformation sequence.
All words have the same length.
All words contain only lowercase alphabetic characters.
You may assume no duplicates in the word list.
You may assume beginWord and endWord are non-empty and are not the same.

Example 1:

Input:
beginWord = "hit",
endWord = "cog",
wordList = ["hot","dot","dog","lot","log","cog"]

Output: 5

Explanation: As one shortest transformation is "hit" -> "hot" -> "dot" -> "dog" -> "cog",
return its length 5.

**Approach:**  BFS  Time O(lenOfWordList * lenOfBeginWord * 26) - Space O(lenOfWordList * lenOfBeginWord):  Queue for BFS in worst case would need space for all words in the WordList, for each word we have a **temporary** array of the size of word 

1- create a set to store all the words in dict so we can easy access to word and avoid duplicates

2- use a queue to store visited word, and an int to keep track of the level - (number of characters that have been replaced + 1)

3- pop the queue, if the word is the end word, return level + 1, otherwise traverse each word and replace each char with 'a' to 'z', if the modified string is contained in set, then add it to queue. 

4- increment level by one for the next level.

**Code:**  BFS (need the shortest path so use BFS)

class Solution {

    public int ladderLength(String beginWord, String endWord, List<String> wordList) {

        if (!dict.contains(endWord)) return 0;
        Set<String> set = new HashSet<>(wordList);  // create a set from wordList
        Queue<String> q = new LinkedList<>();
        q.add(beginWord);
        int level = 0;
        
        while (!q.isEmpty()) { // worst case for complexity is lenOfWordList
            int size = q.size(); // size of each level
            
            while (size-- > 0){ // = while(size>0) { size--; ...}
                String word = q.poll();
                if (word.equals(endWord)) {
                    return level + 1;
                }
                char[] wordUnit = word.toCharArray(); // string cannot be modified
                // traverse the array and replace each char with a - z, if the modified string is contained in set, then add it to q
                for (int i = 0; i < wordUnit.length; i++){ // lenOfWord
                    char cur = wordUnit[i];
                    for (char c = 'a'; c <= 'z'; c++){// 26
                        wordUnit[i] = c;
                        String modifiedS = String.valueOf(wordUnit); // = new String(wordUnit)
                        if (set.contains(modifiedS)) {
                            q.add(modifiedS);
                            set.remove(modifiedS); // remember to remove to avoid visited word being processed again!
                        }
                    }
                    wordUnit[i] = cur; // change it back to original char
                }
            }
            level++;   
        }
        return 0;
    }
}

126. Word Ladder II Hard https://www.youtube.com/watch?v=vZNFOBEfib4&t=1064s

Given two words (beginWord and endWord), and a dictionary's word list, find all shortest transformation sequence(s) from beginWord to endWord, such that:

Only one letter can be changed at a time
Each transformed word must exist in the word list. Note that beginWord is not a transformed word.
Note:

Return an empty list if there is no such transformation sequence.
All words have the same length.
All words contain only lowercase alphabetic characters.
You may assume no duplicates in the word list.
You may assume beginWord and endWord are non-empty and are not the same.
Example 1:

Input:
beginWord = "hit",
endWord = "cog",
wordList = ["hot","dot","dog","lot","log","cog"]

Output:
[
  ["hit","hot","dot","dog","cog"],
  ["hit","hot","lot","log","cog"]
]

**Code:**

class Solution {
    public List<List<String>> findLadders(String beginWord, String endWord, List<String> wordList) {
        
        List<List<String>> res = new LinkedList<>();
        Set<String> dict = new HashSet<>(wordList); 
        if (!dict.contains(endWord)) return res;
        
        // beginWord is not a transformed word, so cannot simply return
        // if it's in dict, infinte loop
        if (dict.contains(beginWord)) dict.remove(beginWord);
        
        // can be a queue or set
        Set<String> set = new HashSet<>();
        set.add(beginWord);
        boolean stop = false;
        Map<String, List<String>> relation = new HashMap<>();
        
        while (!set.isEmpty()) {            
            if (stop) break;

            dict.removeAll(set);// instead of removing one by one

            // must use Set to avoid duplicates
            // with Queue: if two words land on one word, then we will insert that new word twice in the queue, 
            // then all its children will be added to the relation twice.
            Set<String> wordsForNextLevel = new HashSet<>();
            
            for (String word : set){
                
                char[] wordUnit = word.toCharArray(); // string cannot be modified
                // traverse the array and replace each char with a - z, if the modified string is contained in dict, add it to wordsForNextLevel, except that it is the endword
                for (int i = 0; i < wordUnit.length; i++){
                    char cur = wordUnit[i];
                    for (char c = 'a'; c <= 'z'; c++){
                        wordUnit[i] = c;
                        String modifiedS = String.valueOf(wordUnit); // = new String(wordUnit)
                        if (dict.contains(modifiedS)) {
                            if (modifiedS.equals(endWord)){
                                stop = true; // do not add to wordsForNextLevel
                                // cannot break in case other strings also land on the endword, so we need to record their relation too.
                            }
                            else {
                                // cannot add modifiedS directly to set here -> concurrent modification exception
                                wordsForNextLevel.add(modifiedS);
                            }
                            // record the relation
                            if (!relation.containsKey(word)){
                                relation.put(word, new LinkedList<>());
                            }
                            relation.get(word).add(modifiedS);
                        }
                    }
                    wordUnit[i] = cur; // change it back to original char
                }
            }
            set.clear();
            set.addAll(wordsForNextLevel);
            wordsForNextLevel.clear();
        }
        System.out.println(relation);
        List<String> list = new LinkedList<>();
        list.add(beginWord);
        dfs(relation, res, endWord, beginWord, list);
        return res;
    }
    
    public void dfs(Map<String, List<String>> relation, List<List<String>> res, String endWord, String curWord, List<String> list) {
        
        if (curWord.equals(endWord)){
            res.add(new LinkedList<>(list));
            return;
        }
        if (!relation.containsKey(curWord)) return;
        
        
        for (String child : relation.get(curWord)){
            
            list.add(child);
            //System.out.println(list);
            dfs(relation, res, endWord, child, list);
            list.remove(list.size()-1);
        }
        
    }
}

**773. Sliding Puzzle** Hard

On a 2x3 board, there are 5 tiles represented by the integers 1 through 5, and an empty square represented by 0.

A move consists of choosing 0 and a 4-directionally adjacent number and swapping it.

The state of the board is solved if and only if the board is [[1,2,3],[4,5,0]].

Given a puzzle board, return the least number of moves required so that the state of the board is solved. If it is impossible for the state of the board to be solved, return -1.

Examples:

Input: board = [[1,2,3],[4,0,5]]

Output: 1

Explanation: Swap the 0 and the 5 in one move.

Input: board = [[1,2,3],[5,4,0]]

Output: -1

Explanation: No number of moves will make the board solved.

**Code:** . BFS

class Solution {
    public int slidingPuzzle(int[][] board) {
        // m * n version
        int m = board.length;
        int n = board[0].length;
        //build target string
        StringBuilder sb = new StringBuilder();
        for (int i = 1; i < m * n; i++){
            sb.append((char)(i+'0'));
        }
        sb.append("0");
        String target = sb.toString();
        
        //build start string
        String start = "";
        for (int i = 0; i < board.length; i++) {
            for (int j = 0; j < board[0].length; j++) {
                
                start += (char)(board[i][j] + '0');
                
            }
        }
        
        HashSet<String> visited = new HashSet<>();
        Queue<String> queue = new LinkedList<>();
        queue.offer(start);
        visited.add(start);
        
        //int[][] dirs = new int[][] { { 0, 1 }, { 1, 0 }, { 0, -1 }, { -1, 0 }};
        int[] dirR = {0, 1, 0, -1};
        int[] dirC = {1, 0, -1, 0};
        int res = 0;
        
        //BFS
        while (!queue.isEmpty()) {
            int size = queue.size();
            for (int i = 0; i < size; i++) {// while(size-- > 0)
                String cur = queue.poll();
                if (cur.equals(target)) {
                    return res;
                }
                int index = cur.indexOf('0');
                int x = index / n;
                int y = index % n;
                for (int j = 0; j < 4; j++){
                    int newX = x + dirR[j];
                    int newY = y + dirC[j];
                    if (newX >= 0 && newX <m && newY >= 0 && newY < n){
                        int indexToSwap = newX * n + newY; 
                        String next = swap(cur, index, indexToSwap);
                        if (visited.contains(next)){
                            continue;
                        }
                        visited.add(next);
                        queue.offer(next);
                    }
                }
            }
            res++;
        }
        return -1;
    }
    
    public String swap(String s, int i, int j){
        
        StringBuilder sb = new StringBuilder(s);
        sb.setCharAt(i, s.charAt(j));
        sb.setCharAt(j, s.charAt(i));
        
        return sb.toString();
        
    }
}

**269. Alien Dictionary** Hard 

There is a new alien language which uses the latin alphabet. However, the order among letters are unknown to you. You receive a list of non-empty words from the dictionary, where words are sorted lexicographically by the rules of this new language. Derive the order of letters in this language.

Example 1:

Input:
[
  "wrt",
  "wrf",
  "er",
  "ett",
  "rftt"
]

Output: "wertf"

**Approach1:**  topological sorting + BFS  O(n*lenOfLongestWord)  https://www.youtube.com/watch?v=LA0X_N-dEsg

    1- build the dependency between chars using Map<Character, Set<Character>> 
    2- record the indegree of each char using int[26]
    3- use a queue to store all chars that have 0 indegree as the entry point
    4- while the queue is not empty, get the head of it, add it to the res, and decrease the indegree of all its adjacent chars by 1


**Code:**

class Solution {
    
    public String alienOrder(String[] words) {
    
        Queue<Character> q = new LinkedList<>(); // chars of 0 indegree
        int[] degrees = new int[26]; // indgrees of each node, can use an array
        Map<Character, Set<Character>> map = new HashMap<>(); // dependency, can use an array instead
        
        for (int i = 0; i < words.length; i++){  // O(lenOfWords)
            // build graph
            for (int j = 0; j < words[i].length(); j++){ //O(lenOfLongestWord)
                char c = words[i].charAt(j);
                map.putIfAbsent(c, new HashSet<>());
            }
            
            if (i > 0){
                String s1 = words[i];
                String s2 = words[i-1];
                
                for (int j = 0; j < Math.min(s1.length(), s2.length()); j++){ // O(lenOfLongestWord)
                    // build dependency
                    char c1 = s1.charAt(j);
                    char c2 = s2.charAt(j);
                    if (c1 != c2){ 
                        // add dependency: c2 -> c1
                        map.get(c2).add(c1);
                        // increase the indegree of c1
                        degrees[c1-'a']++;
                        break; // !!!!!
                    }
                }
            }
        }
        
        String res = "";
        for (Character c : map.keySet()){ // O(numberOfUniqueCharacters) = O(26) = O(1)
            if (degrees[c-'a'] == 0){ // 0 indegrees
                q.add(c);
            }
        }
        
        while (!q.isEmpty()){ // O(26*25) = O(1)
            char c = q.poll();
            res += c;
            for (Character next : map.get(c)){
                // decrease the indegree of all c's adjacent nodes
                degrees[next-'a']--;
                if (degrees[next-'a'] == 0){
                    q.add(next);
                }
            }
            
        }
        // if there is a cycle, res size will be less than map size 
        return res.length() == map.size() ? "" : res;
        
    }

}

**Approach2:** Topological Sort + DFS   Time O(N * LenOfLongestWord)  Space O(26*26) : map

**Code:**   

class Solution {
    
    public String alienOrder(String[] words) {
    
        Set<Character> visited = new HashSet<>();
        Stack<Character> stack = new Stack<>(); // char with no unvisited child
        Map<Character, List<Character>> map = new HashMap<>(); // dependency
        
        for (int i = 0; i < words.length; i++){
            // build lists
            for (int j = 0; j < words[i].length(); j++){
                char c = words[i].charAt(j);
                if (!map.containsKey(c)){
                    map.put(c, new LinkedList<>());
                }
            }
            
            if (i > 0){
                String s1 = words[i];
                String s2 = words[i-1];
                
                for (int j = 0; j < Math.min(s1.length(), s2.length()); j++){
                    // build dependency
                    char c1 = s1.charAt(j);
                    char c2 = s2.charAt(j);
                    if (c1 != c2){ // c2 < c1
                        map.get(c2).add(c1);
                        break; // !!!!!
                    }
                }
            }
        }
        
        // topological sort
        for (char c : map.keySet()) {
            Set<Character> seen = new HashSet<>(); // to detect cycle
            if (!topSort(c, visited, stack, map, seen)) { // conflicting: there is a cycle 
                return "";
            }
        }
        StringBuilder sb = new StringBuilder();
        while (!stack.isEmpty()){
            sb.append(stack.pop());
        }
        return sb.toString();
    }
    
    public boolean topSort(char c, Set<Character> visited, Stack<Character> stack, Map<Character, List<Character>> map, Set<Character> seen){
        
        if (seen.contains(c)) return false; // cycle detected
        seen.add(c);
        if (!visited.contains(c)) {
            
            visited.add(c);
            
            for (Character child : map.get(c)) {
                
                if (!topSort(child, visited, stack, map, seen)){
                    return false;
                }
                
            }
            
            // has no more child to explore
            seen.remove(c);
            stack.push(c);
            
        }
        
        return true;
    }

}

**46. Permutations** Medium  雨露均沾 DFS 

https://www.youtube.com/watch?v=0e_MkZ6iFJw
https://www.youtube.com/watch?v=T909rebQJ70

Given a collection of distinct integers, return all possible permutations.

Example:

Input: [1,2,3]
Output:
[
  [1,2,3],
  [1,3,2],
  [2,1,3],
  [2,3,1],
  [3,1,2],
  [3,2,1]
]

**Approach**
- permutation: each index expand to all the other indexes
1->2, 1->3, 2->1, 2->3, 3->1, 3->2 : [1,2] [1,3] [2,1] [2,3] [3,1] [3,2]
- so we need a boolean[] to visit and un-visit each number so that they can be reused when forming each chain


           (1)T 1 (12)F              2              3

    (2)T 2 (6)F   (7)T 3 (11)F

   (3)T 3 (5)F     (8)T 2 (10)F

  (4)return            (9)return

**Code:**  

class Solution {
    public List<List<Integer>> permute(int[] nums) {
        
        List<List<Integer>> res = new LinkedList<>();
        if (nums == null || nums.length == 0) return res;
        
        boolean[] visited = new boolean[nums.length]; // or use a hashset
        
        List<Integer> list = new LinkedList<>();
        helper(nums, res, visited, list);
        return res;
    }
    
    public void helper(int[] nums, List<List<Integer>> res, boolean[] visited, List<Integer> list){
        
        
        if (list.size() == nums.length){
            res.add(new LinkedList(list));
            return;
        }
        // consider all the numbers in nums every time
        for (int i = 0; i < nums.length; i++){
            if (visited[i])  continue;  
            // if nums has duplicates [1,1,2]:
            // if (i > 0 && nums[i] == nums[i-1] && !visited[i-1])  continue;
            // if visited[i-1], it means nums[i-1] and nums[i] are on the same chain, so can have duplicates
            // otherwise they are on the same level, need to skip
            visited[i] = true;  // 1
            list.add(nums[i]);
            helper(nums, res, visited, list); // nums = {1,2,3}, but now only 2, 3 are unvisited
            // when nums are all visited, return 
            visited[i] = false; // 3 is back to unvisited after return. and since **there is no other unvisited number after 3 in nums so this loop is finished**, return to 2. In this loop there is one more unvisited number after 2, and that is 3
            list.remove(list.size()-1);
        }
    }   
}

**47. Permutations II** Medium

Given a collection of numbers, nums, that might contain duplicates, return all possible unique permutations in any order.

Example 1:

Input: nums = [1,1,2]
Output:
[[1,1,2],
 [1,2,1],
 [2,1,1]]

**Code**

    public List<List<Integer>> permuteUnique(int[] nums) {
        List<List<Integer>> res = new ArrayList<>();
        if (nums == null || nums.length == 0) return res;
        Arrays.sort(nums);
        boolean[] visited = new boolean[nums.length];
        List<Integer> list = new ArrayList<>();
        helper(nums,res,visited,list);
        return res;
        
    }    
    
    public void helper(int[] nums, List<List<Integer>> res, boolean[] visited, List<Integer> list){
        
        if (list.size() == nums.length){
            res.add(new ArrayList<>(list)); // or check here if (res.contains(this list))
            return;
        }
        
        for (int i = 0; i < nums.length; i++){
            // case 1: current number is visited
            // case 2: current number = previous number && previous number is not visited. 
            // In this case current number is the start of list. since it is a duplicate, we ignore
            if (visited[i] || (i != 0 && nums[i] == nums[i-1] && !visited[i-1])) continue;
            
            list.add(nums[i]);
            visited[i] = true;
            helper(nums, res, visited, list);
            list.remove(list.size()-1);
            System.out.println(list);
            visited[i] = false;
        }
    }


**77. Combinations** Medium https://www.youtube.com/watch?v=mlmpQB_yJfc

Given two integers n and k, return all possible combinations of k numbers out of 1 ... n.

Example:

Input: n = 4, k = 2
Output:
[
  [2,4],
  [3,4],
  [2,3],
  [1,2],
  [1,3],
  [1,4],
]

**Code:**

class Solution {
    
    //[1, 2, 3]
    //combination: each index can only expand to indexes after it
    //1->2, 1->3, 2->3, 3->nothing : [1,2] [1,3] [2,3]
    //permutation: each index expand to all the other indexes
    //1->2, 1->3, 2->1, 2->3, 3->1, 3->2 : [1,2] [1,3] [2,1] [2,3] [3,1] [3,2]
    
    
    public List<List<Integer>> combine(int n, int k) {
        
        List<List<Integer>> res = new LinkedList<>();
        if (k > n) return res;
        
        helper(n, k, 1, res, new LinkedList<Integer>); // 1...n
        return res;
    }
    
    public void helper(int n, int k, int index, List<List<Integer>> res, LinkedList<Integer> list){
        
        if (list.size() == k){
            res.add(new LinkedList<>(list));
            return;
        }

        for (int i = index; i <= n; i++){
            list.add(i);
            helper(n, k, index+1, res, list); // since we pass index+1 so will never visit a number twice when forming one chain
            list.remove(list.size()-1);
        }
    }
}

**78. Subsets** Medium

Given a set of distinct integers, nums, return all possible subsets (the power set).

Note: The solution set must not contain duplicate subsets.

Example:

Input: nums = [1,2,3]

Output:

[
  [3],
  [1],
  [2],
  [1,2,3],
  [1,3],
  [2,3],
  [1,2],
  []
]

**Code:**

class Solution {
    public List<List<Integer>> subsets(int[] nums) {
        List<List<Integer>> res = new LinkedList<>();
        if (nums.length == 0) return res;
        
        for (int size = 0; size <= nums.length; size++){ // may contain no element
            helper(size, 0, res, nums, new LinkedList<>());
        }
        
        return res;
    }
    
    public void helper(int size, int start, List<List<Integer>> res, int[] nums, List<Integer> list){
        
        if (list.size() == size){
            res.add(new LinkedList<>(list));
            System.out.println("add list" + list);
            return;
        }
        
        for (int i = start; i < nums.length; i++){
            list.add(nums[i]);
            helper(size, i+1, res, nums, list);
            list.remove(list.size()-1);
        }
    }
}

90. Subsets II Medium

Given an integer array nums that may contain duplicates, return all possible subsets (the power set).

The solution set must not contain duplicate subsets. Return the solution in any order.
 

Example 1:

Input: nums = [1,2,2]
Output: [[],[1],[1,2],[1,2,2],[2],[2,2]]

**Code**

    public List<List<Integer>> subsetsWithDup(int[] nums) {

        List<List<Integer>> res = new ArrayList<>();
        Arrays.sort(nums); // for checking duplicates
        for (int size = 0; size <= nums.length; size++){
            helper(nums, res, new ArrayList<Integer>(), size, 0);
        }
        return res;
    }
    
    public void helper(int[] nums, List<List<Integer>> res, ArrayList<Integer> list, int size, int pos){
        if (list.size() == size){
            res.add(new ArrayList<>(list));
            return;
        }
        for (int i = pos; i < nums.length; i++){ 
            // skip duplicates on the same level, but keep them when forming a combination
            // when on the same level, pos remains the same: pos = 0, i = 0,1,2  
            // when forming a combination, pos increases on the way cutting off any previous duplicate
            if (i > pos && nums[i] == nums[i-1]) { 
                continue;
            }
            list.add(nums[i]);
            System.out.println(list);
            helper(nums, res, list, size, i+1);// not pos+1!!! 
            list.remove(list.size()-1);
        }
    }

**39. Combination Sum** Medium

Given an array of distinct integers candidates and a target integer target, return a list of all unique combinations of candidates where the chosen numbers sum to target. You may return the combinations in any order.

The same number may be chosen from candidates an unlimited number of times. Two combinations are unique if the frequency of at least one of the chosen numbers is different.

It is guaranteed that the number of unique combinations that sum up to target is less than 150 combinations for the given input.


Example 1:

Input: candidates = [2,3,6,7], target = 7
Output: [[2,2,3],[7]]
Explanation:
2 and 3 are candidates, and 2 + 2 + 3 = 7. Note that 2 can be used multiple times.
7 is a candidate, and 7 = 7.
These are the only two combinations.

**Code**

    public List<List<Integer>> combinationSum(int[] candidates, int target) {

        List<List<Integer>> res = new ArrayList<>();
        List<Integer> cur = new ArrayList<>();
        Arrays.sort(candidates);
        helper(res, candidates, target, 0, cur);
        return res;
    }
    
    public void helper(List<List<Integer>> res, int[] candidates, int target, int pos, List<Integer> cur) {
        
        if (target == 0) {
            res.add(new ArrayList<Integer>(cur));
            return;
        }
            
        for (int i = pos; i < candidates.length; i++){  
            if (candidates[i] > target) break; // the following must be greater than target too cuz array is sorted
            cur.add(candidates[i]);
            helper(res, candidates, target-candidates[i], i, cur); // pass i not i+1, cuz we can use the same int multiple times
            cur.remove(cur.size()-1);     
            
        }
    }


40. Combination Sum II Medium

Given a collection of candidate numbers (candidates) and a target number (target), find all unique combinations in candidates where the candidate numbers sum to target.

Each number in candidates may only be used once in the combination.

Note: The solution set must not contain duplicate combinations.

Example 1:

Input: candidates = [10,1,2,7,6,1,5], target = 8
Output: 
[
[1,1,6],
[1,2,5],
[1,7],
[2,6]
]

**Code**

    public List<List<Integer>> combinationSum2(int[] candidates, int target) {

        List<List<Integer>> res = new ArrayList<>();
        List<Integer> cur = new ArrayList<>();
        Arrays.sort(candidates);
        helper(res, candidates, target, 0, cur);
        return res;
    }
    
    public void helper(List<List<Integer>> res, int[] candidates, int target, int pos, List<Integer> cur) {
        
        if (target == 0) {
            res.add(new ArrayList<Integer>(cur));
            return;
        }
            
        for (int i = pos; i < candidates.length; i++){
            if (i > pos && candidates[i] == candidates[i-1]) continue;
            if (candidates[i] > target) break; // the following must be greater than target too cuz array is sorted
            cur.add(candidates[i]);
            helper(res, candidates, target-candidates[i], i+1, cur); 
            cur.remove(cur.size()-1);     
            
        }
    }

216. Combination Sum III Medium

Find all valid combinations of k numbers that sum up to n such that the following conditions are true:

Only numbers 1 through 9 are used.
Each number is used at most once.
Return a list of all possible valid combinations. The list must not contain the same combination twice, and the combinations may be returned in any order.

Example 1:

Input: k = 3, n = 7
Output: [[1,2,4]]
Explanation:
1 + 2 + 4 = 7
There are no other valid combinations.

**Code**

class Solution {

    public List<List<Integer>> combinationSum3(int k, int n) {
        List<List<Integer>> res = new ArrayList<>();
        if(n < 1 || k <= 0) return res;
        helper(k, n, 1, res, new ArrayList<>());
        return res;
    }
    
    public void helper(int k, int n, int cur, List<List<Integer>> res, List<Integer> list){

        if (k == 0 && n == 0) {
            res.add(new ArrayList<>(list));
            return;
        }
        
        
        for(int i = cur; i <= 9; i++){
            list.add(cur);
            helper(k-1, n-i, i+1, res, list);
            System.out.println("removing: " + list.get(list.size()-1));
            list.remove(list.size()-1);     
         }
        
    }
}

**567. Permutation in String** Medium

Given two strings s1 and s2, write a function to return true if s2 contains the permutation of s1. In other words, one of the first string's permutations is the substring of the second string.


Example 1:

Input: s1 = "ab" s2 = "eidbaooo"
Output: True
Explanation: s2 contains one permutation of s1 ("ba").
Example 2:

Input:s1= "ab" s2 = "eidboaoo"
Output: False
 

Note:

The input strings only contain lower case letters.
The length of both given strings is in range [1, 10,000].

**Code:** 

no need to get all permutations, only need the counts of each char in s1 cuz we can rearrange s1 as needed.

time: O(l1 + (l2-l1)*26 + l2) = O(l1 + l2)

Space: O(26)

class Solution {
    public boolean checkInclusion(String s1, String s2) {
        
        if (s1 == null || s2 == null || s1.length() > s2.length()) return false;
        int[] counts = new int[26];
        
        for (char c : s1.toCharArray()){     // O(l1)
            counts[c-'a']++;
        }
        
        for (int i = 0; i < s2.length(); i++){    // O(l2)
            // pop the head of the window out
            if (i >= s1.length()) {
                counts[s2.charAt(i-s1.length()) - 'a']++;
            }
            
            counts[s2.charAt(i) - 'a']--;
            for (int j = 0; j < 26; j++){
                if (counts[j] != 0) break;
                if (j == 25) return true;
            }
        }
        return false;
    }
}

93. Restore IP Addresses Medium
string containing only digits, restore it by returning all possible valid IP address combinations.

Example:

Input: "25525511135"
Output: ["255.255.11.135", "255.255.111.35"]


**Code:**

class Solution {
    // valid IP address: 
    // 1- must have 4 sections [4,12]: 1.1.1.1   111.111.111.111
    
    // 2- each section can have 1, 2, or 3 digits
    
    // 3- each section must  =< 255
    
    // 4- 0 can only stand alone as the first digit: .0. is ok    .012 not ok
    
    public List<String> restoreIpAddresses(String s) {
        List<String> res = new LinkedList<>();
        // rule 1
        if (s.length() < 4 || s.length() > 12) return res;
        
        helper(s, res, 0, 4, "");
        return res;
        
    }
    
    public void helper(String s, List<String> res, int index, int remain, String cur){
        
        if (remain == 0){ // 4 sections completed
            if (index == s.length()){ // have exhausted s
                res.add(cur);
            }
            return;
        }
        // for each section, there can be 1 ~ 3 digits, try to extract this section of length 1,2,or3
        for (int i = 1; i <= 3; i++){  
            if (index + i > s.length()) break;
            // rule 4
            if (s.charAt(index) == '0' && i != 1) break;// ".0." is already passed when i=1, so no need to continue the loop
            // extract this section
            String temp = s.substring(index, index + i); // index + i is the excluded boundary
            int val = Integer.valueOf(temp);
            
            if (val <= 255) { // this section is valid, continue building
                helper(s, res, index+i, remain-1, cur + temp + ((remain == 1) ? "" : "."));// if last section, no adding "."
            }
        }
    }
}

**472. Concatenated Words** Hard

Given a list of words (without duplicates), please write a program that returns all concatenated words in the given list of words.
A concatenated word is defined as a string that is comprised entirely of at least two shorter words in the given array.

Example:
Input: ["cat","cats","catsdogcats","dog","dogcatsdog","hippopotamuses","rat","ratcatdogcat"]

Output: ["catsdogcats","dogcatsdog","ratcatdogcat"]

Explanation: "catsdogcats" can be concatenated by "cats", "dog" and "cats"; 
 "dogcatsdog" can be concatenated by "dog", "cats" and "dog"; 
"ratcatdogcat" can be concatenated by "rat", "cat", "dog" and "cat".

Constraints:

1 <= words.length <= 10^4
0 <= words[i].length <= 30
words[i] consists of only lowercase English letters.
0 <= sum(words[i].length) <= 10^5
The returned elements order does not matter.

**Code:**

class Solution {
    
    public List<String> findAllConcatenatedWordsInADict(String[] words) {
        if (words.length < 2)
            return new ArrayList<>();
        
        Set<String> set = new HashSet<>(Arrays.asList(words));
        List<String> ans = new ArrayList<>();
        for (String w : words) // care for concurrent modification exception
        {
            set.remove(w);
            if (dfs(w, set))
                ans.add(w);
            set.add(w);
        }
        
        return ans;
    }
    
    private boolean dfs(String word, Set<String> set) {
        if (set.contains(word)) // that's why we need to remove word from set earlier
            return true;
        // for each word, try to divide it into two parts at each point
        // check if the left part exists in the set
        // and right part is a valid concatenated word
        for (int i = 1; i < word.length(); i++) // Not i <= word.length(). we want to exclude the case of dfs("") which returns false. also it is covered in base case 
            if (set.contains(word.substring(0, i)) && dfs(word.substring(i), set))
                return true;
        
        return false;
    }
}

**139. Word Break** Medium https://www.youtube.com/watch?v=ptlwluzeC1I&t=413s

Given a non-empty string s and a dictionary wordDict containing a list of non-empty words, determine if s can be segmented into a space-separated sequence of one or more dictionary words.

Note:

The same word in the dictionary may be reused multiple times in the segmentation.
You may assume the dictionary does not contain duplicate words.
Example 1:

Input: s = "leetcode", wordDict = ["leet", "code"]
Output: true
Explanation: Return true because "leetcode" can be segmented as "leet code".

Constraints:

1 <= s.length <= 300
1 <= wordDict.length <= 1000
1 <= wordDict[i].length <= 20
s and wordDict[i] consist of only lowercase English letters.
All the strings of wordDict are unique.


**Approach1** similar to 472. Concatenated Words
- difference: in 472 the length of any word <=30 but in this problem s.length <= 300
  so in case of "aaa..." which has 300 'a', it will ETL if we do not record visited substring

**Code:**

    public boolean wordBreak(String s, List<String> wordDict) {
        if (s.length() == 0) return false;
        Set<String> set = new HashSet<>(wordDict);
        Set<String> visited = new HashSet<>();
        return dfs(s, set, visited);
    }
    
    public boolean dfs(String s, Set<String> set, Set<String> visited){
        if (set.contains(s)) return true;
        
        // i = 1
        // "aaaa" -> visited
        // "a aaa" -> "aaa" visited
        // "a aa" -> "aa" visited
        // "a a"  -> "a" visited
        // i = 2
        // "aa aa" -> "aa" is already visited. if "aa" is breakable it will return true when i = 1 and we will not come to i = 2. 
        // so if "aa" is visited and we still come here, then "aa" is not breakable

        if (visited.contains(s)) return false; 
        
        visited.add(s);
        
        for (int i = 1; i < s.length(); i++) {
            if (set.contains(s.substring(0, i)) && dfs(s.substring(i), set, visited)) {
                return true;
            }
        }
        return false;
    }


**Approach2**  DP
- use a boolean[] to record if a visited substring is breakable or not

**Code:**

class Solution {
    public boolean wordBreak(String s, List<String> wordDict) {
        
        Set<String> set = new HashSet<>(wordDict);
        
        boolean[] breakable = new boolean[s.length()+1];
        breakable[0] = true; // ""
        // break s at i
        for (int i = 1; i <= s.length(); i++){
            // break substring s.(0, i) at j
            for (int j = 0; j < i; j++){
                // if substring before j is breakable
                if (breakable[j] && wordDict.contains(s.substring(j, i))) {
                    breakable[i] = true;
                    break;
                }
            }
        }
        return breakable[s.length()];
    }
}

**339. Nested List Weight Sum** Easy

Given a nested list of integers, return the sum of all integers in the list weighted by their depth.

Each element is either an integer, or a list -- whose elements may also be integers or other lists.

Example 1:

Input: [[1,1],2,[1,1]]
Output: 10 
Explanation: Four 1's at depth 2, one 2 at depth 1.
Example 2:

Input: [1,[4,[6]]]
Output: 27 
Explanation: One 1 at depth 1, one 4 at depth 2, and one 6 at depth 3; 1 + 4*2 + 6*3 = 27.

**Code:**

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
class Solution {
    public int depthSum(List<NestedInteger> nestedList) {
        
        return helper(nestedList, 1);
        
    }
    
    public int helper(List<NestedInteger> list, int dpt) {
        
        int sum = 0;
        
        for (NestedInteger nin : list){
            if (nin.isInteger()){
                sum += nin.getInteger() * dpt;
            }
            else{
                sum += helper(nin.getList(), dpt+1);
            }
        }
        
        return sum;
    }
}

**79. Word Search** Medium

Given a 2D board and a word, find if the word exists in the grid.

The word can be constructed from letters of sequentially adjacent cell, where "adjacent" cells are those horizontally or vertically neighboring. The same letter cell may not be used more than once.

Example:

board =
[
  ['A','B','C','E'],
  ['S','F','C','S'],
  ['A','D','E','E']
]

Given word = "ABCCED", return true.
Given word = "SEE", return true.
Given word = "ABCB", return false.

**Code:** . DFS - O(r*c*lenOfWord)

class Solution {

    public boolean exist(char[][] board, String word) {
        
        int r = board.length;
        int c = board[0].length;
        
        for (int i = 0; i < r; i++){
            for (int j = 0; j < c; j++){
                if (board[i][j] == word.charAt(0) ){ // will work without this line
                    if (dfs(i, j, 0, word, board)) return true;
                }
            }
        }
        
        return false;
        
    }
    
    public boolean dfs(int i, int j, int count, String word, char[][] board){
        
        if (count == word.length()) return true; // when count(index) out of bounds
        
        int r = board.length;
        int c = board[0].length;
        
         if (i >= 0 && i < r && j >= 0 && j < c && board[i][j] == word.charAt(count)){
                
                char temp = board[i][j];
                board[i][j] = ' '; // visited
                boolean found = dfs(i, j+1, count+1, word, board)
                    || dfs(i+1, j, count+1, word, board)
                    || dfs(i, j-1, count+1, word, board)
                    || dfs (i-1, j, count+1, word, board);
                   
                board[i][j] = temp;
                return found;
         }     
                
        else return false;
        
    }
}

**Google Onsite:** you have a keyboard and a given interface to get all neighboring keys of each key. given a string and dictionary, find all the possible strings that the user might be trying to enter

Time O(7^ length of String)

**Code:**

    public List<String> findPossibleStrings(Set<String> dic, String s){

        List<String> res = new ArrayList<>();
        helper(dic, s, res, 0, "");
        return res;

    }

    private void helper(Set<String> dic, String s, List<String> res, int i, String cur) {
        if (cur.length() == s.length()){
            if (dic.contains(cur)){
                res.add(cur);
            }
        }

        char ch = s.charAt(i);
        for (Character typo : getTypos(ch)){
            cur += typo;
            helper(dic, s, res, i+1, cur);
        }

    }
    // given interface
    public Set<Character> getTypos(char c){
        return new HashSet<>();
    }

**282. Expression Add Operators** Hard

Given a string that contains only digits 0-9 and a target value, return all possibilities to add binary operators (not unary) +, -, or * between the digits so they evaluate to the target value.

Example 1:

Input: num = "123", target = 6
Output: ["1+2+3", "1*2*3"] 
Example 2:

Input: num = "232", target = 8
Output: ["2*3+2", "2+3*2"]
Example 3:

Input: num = "105", target = 5
Output: ["1*0+5","10-5"]
Example 4:

Input: num = "00", target = 0
Output: ["0+0", "0-0", "0*0"]
Example 5:

Input: num = "3456237490", target = 9191
Output: []

**Code:**

class Solution {

    // divide the string at each position to get the first number,
    // which could be 1-digit, 2-digit,.., n-digit
    // for each possibility of 1st number, add it to expression and continue with the rest of string to get the next number,
    // which also has different possibilities
    // with the cur number we perform +-* operations and pass the result to recursive calls
    //e.g. "123"
    // first number could be 1, 12, 123 
    // when 1st number is 1: 2nd number could be 2, 23
        //when 2nd number is 2: 3rd number is 3
        // when 2nd number is 23: no 3rd number
    // when 1st number is 12: 2nd number is 3
        // when 2nd number is 3: no 3rd number
    // when 1st number is 123: no 2nd number
    
    
    public List<String> addOperators(String num, int target) {
        
        List<String> res = new LinkedList<>();
        if (num.length() == 0) return res;
        
        dfs(res, num, "", target, 0, 0, 0);
        
        return res;
    }

    // pos: the starting point of the next number
    // path: current expression
    // cal: evaluation of current expression
    // prev: used for * operation e.g. path: 1+2*3=cal -> prev = 2*3 = 6 -> when *2, cal = cal-prev+prev*2

    private void dfs(List<String> res, String num, String path, int target, int pos, long cal, long prev) {
        b 
        // if have processed the entire string num
        if (pos == num.length()){
            if (cal == target){
                res.add(path);
            }
            return;
        }
        
        for (int i = pos; i < num.length(); i++){
            // if cur number is more than one digit and has leading 0. e.g. "05"
            if (i != pos && num.charAt(pos) == '0') {
                break; // if "05" is not valid, then "056.." is not valid neither
            }
            
            String s = num.substring(pos, i+1); // this is a heavy operation so better check validity first
            long cur = Long.parseLong(s);
            // no operator if pos = 0
            if (pos == 0){
                dfs(res, num, path + cur, target, i+1, cur, cur);
            }
            
            else{
                dfs(res, num, path + '+' + cur, target, i+1, cal + cur, cur);
                dfs(res, num, path + '-' + cur, target, i+1, cal - cur, -cur);
                dfs(res, num, path + '*' + cur, target, i+1, cal - prev + prev * cur, prev * cur);
            }
            
        }
    }
    
} 

**301. Remove Invalid Parentheses** Hard

https://www.youtube.com/watch?v=k4LX7OSl2bY
https://www.youtube.com/watch?v=2k_rS_u6EBk

Remove the minimum number of invalid parentheses in order to make the input string valid. Return all possible results.

Note: The input string may contain letters other than the parentheses ( and ).

Example 1:

Input: "()())()"
Output: ["()()()", "(())()"]
Example 2:

Input: "(a)())()"
Output: ["(a)()()", "(a())()"]
Example 3:

Input: ")("
Output: [""]

**Code:**


class Solution {

    // dfs(): traverse the string, once find an unbalanced ')'
    // do the following on EACH '(' between last removed index and cur index, then return after finished:
    // delete the '(' from the string, and pass the modified string to another dfs(). 
    // when current string has no more unbalanced ')'  
    // reverse the string to check for unbalanced '(' 
    // reverse it back when it's done and add cur string to res

    char[][] patterns = { {'(', ')'}, {')', '('}};
    public List<String> removeInvalidParentheses(String s) {
        
        List<String> res = new LinkedList<>();
        // delete unbalanced ')' first
        dfs(patterns[0], res, s, 0, 0);
        return res;
    }
    // "()())()("
    private void dfs(char[] pattern, List<String> res, String s, int start, int lastRemoved){
        
        int count = 0, n = s.length();
        
        for (int i = start; i < n; i++){ 
            if (s.charAt(i) == pattern[0]){ // '(' when deleting unbalanced ')';    ')' when deleting '('
                count++;
            }
            if(s.charAt(i) == pattern[1]){
                count--;
            }
            // "()())..."
            if (count < 0){// i is the entry point for multiple dfs
                
                // delete one ')' starting from last removed
                for(int j = lastRemoved; j <= i; j++){ // multiple dfs are called
                    
                    if (s.charAt(j) == pattern[1] && (j == lastRemoved || s.charAt(j) != s.charAt(j-1))) {// avoid duplicate
                        // "(())()(",   "()()()(" 
                        dfs(pattern, res, s.substring(0, j) + s.substring(j+1), i, j); // delete char at j. Substring before i is well balanced now
                    }
                }
                // since each dfs triggered at j will process the entire s eventually (we pass the entire s as parameter)
                // so we don't wanna continue with the part of s after i at the current level
                // thus we must return here instead of continue with the outer for loop
                return;
            }
            
        }
        // "(())()(",   "()()()("   
        // current string is balanced already or has unbalanced '('
        
        s = new StringBuilder(s).reverse().toString();
        // "()())((",   "()()()(" 
        
        if (pattern == patterns[0]){ // has only checked for ')'
            
            dfs(patterns[1], res, s, 0, 0); // check for unbalanced '(' on the modified s
            // ")())(("   ")()()(" -> reversed: "(())()"   "(()())"
            
        }
        else {
            res.add(s);
        }
    }
}

17. Letter Combinations of a Phone Number Medium

Given a string containing digits from 2-9 inclusive, return all possible letter combinations that the number could represent. Return the answer in any order.

A mapping of digit to letters (just like on the telephone buttons) is given below. Note that 1 does not map to any letters.

**Code**

class Solution {

    public List<String> letterCombinations(String digits) {
        List<String> res = new ArrayList<>();
        if (digits == null || digits.length() == 0) return res;
        
        helper(digits, 0, "", res);
        return res;
    }
    
    public void helper(String digits, int pos, String cur, List<String> res){
        
        if (pos == digits.length()){
            res.add(cur);
        }
        else {
            
            String letters = getLetters(digits.charAt(pos));
            for (int i = 0; i < letters.length(); i++){
                System.out.println("cur: " + cur);
                char ch = letters.charAt(i);
                //cur = cur + ch; cannot reset cur cuz it should remain the same for this level! just pass cur+ch 
                helper(digits, pos+1, cur+ch, res);
            }
        }
    }
    
    public String getLetters(char ch){// can use a map too

        switch(ch){
            case '2':
                return "abc";
            case '3':
                return "def";
            case '4':
                return "ghi";
            case '5':
                return "jkl";
            case '6':
                return "mno";
            case '7':
                return "pqrs";
            case '8':
                return "tuv";
            case '9':
                return "wxyz";
        }
        return "";
    }
}