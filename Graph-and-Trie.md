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
        // List<Integer> res = new ArrayList<>();  for 210.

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
            // res.add(cur);  for 210.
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

         // for 210.
    //   if (res.size() < map.size()) return new int[] {};
    //   int[] arr = new int[res.size()];
    //   for (int i = 0; i < res.size(); i++){
    //     arr[i] = res.get(i);
    //   }
    //   return arr;
    }
}

210. Course Schedule II Medium

There are a total of numCourses courses you have to take, labeled from 0 to numCourses - 1. You are given an array prerequisites where prerequisites[i] = [ai, bi] indicates that you must take course bi first if you want to take course ai.

For example, the pair [0, 1], indicates that to take course 0 you have to first take course 1.
Return the ordering of courses you should take to finish all courses. If there are many valid answers, return any of them. If it is impossible to finish all courses, return an empty array.

**Code**

Same as above but with one extra list.


**1192.Critical Routers/Articulation Points**

https://www.youtube.com/watch?v=mKUsbABiwBI

public class ArticulationPoint<T> {

    private int time;

    public Set<Vertex<T>> findarticulationPoints(Graph<T> graph) {
        time = 0;
        Set<Vertex<T>> visited = new HashSet<>();
        Set<Vertex<T>> articulationPoints = new HashSet<>();
        Vertex<T> startVertex = graph.getAllVertex().iterator().next();

        Map<Vertex<T>, Integer> visitedTime = new HashMap<>();
        Map<Vertex<T>, Integer> lowTime = new HashMap<>();
        Map<Vertex<T>, Vertex<T>> parent = new HashMap<>();

        DFS(visited, articulationPoints, startVertex, visitedTime, lowTime, parent, 0);
        return articulationPoints;
    }

    private void DFS(Set<Vertex<T>> visited,
            Set<Vertex<T>> articulationPoints, Vertex<T> vertex,
            Map<Vertex<T>, Integer> visitedTime,
            Map<Vertex<T>, Integer> lowTime, Map<Vertex<T>, Vertex<T>> parent, int time) {
        visited.add(vertex);
        visitedTime.put(vertex, time);
        lowTime.put(vertex, time);
        time++;
        int childCount = 0;
        boolean isArticulationPoint = false;
        for(Vertex<T> adj : vertex.getAdjacentVertexes()){
            //if adj is same as parent then just ignore this vertex.
            if(adj.equals(parent.get(vertex))) {
                continue;
            }
            //if adj has not been visited then visit it.
            if(!visited.contains(adj)) {
                parent.put(adj, vertex);
                childCount++;
                DFS(visited, articulationPoints, adj, visitedTime, lowTime, parent, time);

                if(visitedTime.get(vertex) <= lowTime.get(adj)) {
                    isArticulationPoint = true;
                } else { //lowTime.get(adj) < visitedTime.get(vertex): adj can reach its parent's ancestor, a cycle detected 

                    //below operation basically does lowTime[vertex] = min(lowTime[vertex], lowTime[adj]);
                    // 当前节点见过的最小节点 = 我的adj见过的最小节点
                    lowTime.compute(vertex, (currentVertex, time) ->
                        Math.min(time, lowTime.get(adj))
                    );
                }

            } else { //if adj is already visited see if you can get better low time.
                //below operation basically does lowTime[vertex] = min(lowTime[vertex], visitedTime[adj]);
                lowTime.compute(vertex, (currentVertex, time) ->
                                Math.min(time, visitedTime.get(adj))
                );
            }
        }

        //checks if either condition 1 or condition 2 meets). If yes then it is articulation point.
        if((parent.get(vertex) == null && childCount >= 2) || parent.get(vertex) != null && isArticulationPoint ) {
            articulationPoints.add(vertex);
        }
        
    }

    public static void main(String args[]){
        Graph<Integer> graph = new Graph<>(false);
        graph.addEdge(1, 2);
        graph.addEdge(2, 3);
        graph.addEdge(1, 3);
        graph.addEdge(1, 4);
        graph.addEdge(4, 5);
        graph.addEdge(5, 6);
        graph.addEdge(6, 7);
        graph.addEdge(7, 5);
        graph.addEdge(6, 8);

        //bigger example
        /*
        graph.addEdge(0, 1);
        graph.addEdge(0, 2);
        graph.addEdge(0, 3);
        graph.addEdge(0, 4);
        graph.addEdge(4, 2);
        graph.addEdge(3, 5);
        graph.addEdge(4, 6);
        graph.addEdge(6, 3);
        graph.addEdge(6, 7);
        graph.addEdge(6, 8);
        graph.addEdge(7, 9);
        graph.addEdge(9, 10);
        graph.addEdge(8, 10);*/

        ArticulationPoint<Integer> ap = new ArticulationPoint<Integer>();
        Set<Vertex<Integer>> aPoints = ap.findarticulationPoints(graph);
        aPoints.forEach(point -> System.out.println(point));
    }
    
}

211. Design Add and Search Words Data Structure Medium

Design a data structure that supports adding new words and finding if a string matches any previously added string.

Implement the WordDictionary class:

WordDictionary() Initializes the object.
void addWord(word) Adds word to the data structure, it can be matched later.
bool search(word) Returns true if there is any string in the data structure that matches word or false otherwise. word may contain dots '.' where dots can be matched with any letter.
 

Example:

Input
["WordDictionary","addWord","addWord","addWord","search","search","search","search"]
[[],["bad"],["dad"],["mad"],["pad"],["bad"],[".ad"],["b.."]]
Output
[null,null,null,null,false,true,true,true]

Explanation
WordDictionary wordDictionary = new WordDictionary();
wordDictionary.addWord("bad");
wordDictionary.addWord("dad");
wordDictionary.addWord("mad");
wordDictionary.search("pad"); // return False
wordDictionary.search("bad"); // return True
wordDictionary.search(".ad"); // return True
wordDictionary.search("b.."); // return True
 

Constraints:

1 <= word.length <= 25
word in addWord consists of lowercase English letters.
word in search consist of '.' or lowercase English letters.
There will be at most 3 dots in word for search queries.
At most 104 calls will be made to addWord and search.

**Code**

class WordDictionary {

    TrieNode root;
    
    public WordDictionary() {

        root = new TrieNode();
    }
    
    public void addWord(String word) {

        TrieNode cur = root;
        for (char c : word.toLowerCase().toCharArray()){
            if(cur.children[c-'a'] == null){
                cur.children[c-'a'] = new TrieNode();
            } 
            cur = cur.children[c-'a'];
        }
        cur.word = word;
    }
    
    public boolean search(String word) {

        return dfs(word, root, 0);
    }
    
    public boolean dfs(String word, TrieNode root, int i){

        if (root == null) return false;
        if(i == word.length()) return root.word != null;
        
        if(word.charAt(i) == '.'){
            for (TrieNode node : root.children){
                if (dfs(word, node, i+1)) return true;
            }
        }
        else {
            TrieNode node = root.children[word.charAt(i) - 'a'];
            if (node == null) return false;
            return dfs(word, node, i+1);
        }
        return false;
    }
}

class TrieNode{

    String word;
    TrieNode[] children = new TrieNode[26];
}

/**
 * Your WordDictionary object will be instantiated and called as such:
 * WordDictionary obj = new WordDictionary();
 * obj.addWord(word);
 * boolean param_2 = obj.search(word);
 */



**1268. Search Suggestions System/Product Suggestions **Medium

Given an array of strings products and a string searchWord. We want to design a system that suggests at most three product names from products after each character of searchWord is typed. Suggested products should have common prefix with the searchWord. If there are more than three products with a common prefix return the three lexicographically minimums products.

Return list of lists of the suggested products after each character of searchWord is typed. 

Example 1:

Input: products = ["mobile","mouse","moneypot","monitor","mousepad"], searchWord = "mouse"
Output: [
["mobile","moneypot","monitor"],
["mobile","moneypot","monitor"],
["mouse","mousepad"],
["mouse","mousepad"],
["mouse","mousepad"]
]

Explanation: products sorted lexicographically = ["mobile","moneypot","monitor","mouse","mousepad"]
After typing m and mo all products match and we show user ["mobile","moneypot","monitor"]
After typing mou, mous and mouse the system suggests ["mouse","mousepad"]


**Code:**

class TrieNode {
    
    TrieNode[] children = new TrieNode[26];
    PriorityQueue<String> pq = new PriorityQueue<>((a,b) ->  b.compareTo(a)); // ascending
    
    TrieNode() {       
        for(int i=0;i<26;i++) {
            
            children[i] = null;   
        }
    }
}

class Solution {
    
    TrieNode root = new TrieNode();
    
    public List<List<String>> suggestedProducts(String[] products, String searchWord) {
        
        List<List<String>> result = new ArrayList<>();
        
        TrieNode crawl = root;
        
        for(String s: products) {
            
            insert(s); // build graph
        }
        crawl = root;
        for(int i=0;i<searchWord.length();i++) {
            
            int index = searchWord.charAt(i) - 'a';
            
            if(crawl.children[index] !=null) {
                
                crawl = crawl.children[index];
                List<String> inres = new ArrayList<>(crawl.pq);
                Collections.sort(inres);
                result.add(inres);
                
            } else {
                
                result.add(new ArrayList<String>());
                break;
            }   
        }
        while(result.size() < searchWord.length())
             result.add(new ArrayList<String>());
        
        return result;
    }
    
    public void insert(String word) {
        
        TrieNode crawl = root;
        
        for(int i=0;i<word.length();i++) {
            
            int index = word.charAt(i) - 'a';
            
            if(crawl.children[index] == null) {
                
                crawl.children[index] = new TrieNode();
                
            }
            crawl = crawl.children[index];
            crawl.pq.add(word);
            if(crawl.pq.size() > 3)
                crawl.pq.poll();
        }

    }
}

**Boggle (Find all possible words in a board of characters)**

Given a dictionary, a method to do lookup in dictionary and a M x N board where every cell has one character. Find all possible words that can be formed by a sequence of adjacent characters. Note that we can move to any of 8 adjacent characters, but a word should not have multiple instances of same cell.

Example:

Input: dictionary[] = {"GEEKS", "FOR", "QUIZ", "GO"};
       boggle[][]   = {{'G', 'I', 'Z'},
                       {'U', 'E', 'K'},
                       {'Q', 'S', 'E'}};
      isWord(str): returns true if str is present in dictionary
                   else false.

Output:  Following words of dictionary are present
         GEEKS
         QUIZ

**Approach1:** DFS on the matrix  Time: O((M*N)^2) - Space: O(M*N) for boolean[] + O(M*N) on stack for each staring node = O(M*N)

1- for each cell in the matrix, treat them as starting point and perform DFS

**Code:**

static List<String> findWords(char boggle[][]) {
        List<String> res = new LinkedList<>();
        // Consider every character and look for all words 
        // starting with this character  O(M*N)
        int M = boggle.length;
        int N = boggle.length[0];
        for (int i = 0; i < M; i++) 
            for (int j = 0; j < N; j++) 
                // Mark all characters as not visited, or use a set
                boolean visited[][] = new boolean[M][N];
                // Initialize current string 
                String str = ""; 
                findWordsUtil(boggle, visited, i, j, str, res);  // O(M*N)recursive calls
    } 
  
    // A recursive function to print all words present on boggle 
    static void findWordsUtil(char boggle[][], boolean visited[][], int i, 
                              int j, String str, List<String> res) {
 
        // Mark current cell as visited and append current character 
        // to str 
        visited[i][j] = true; 
        str = str + boggle[i][j]; 
  
        // If str is present in dictionary, then print it 
        if (isWord(str)) 
            res.add(str); 
        int[] Rdir = {-1, 0, 1, 0};
        int[] Cdir = {0, 1, 0, -1};
        // Traverse 8 adjacent cells of boggle[i][j] 
        for (int x = 0; x < 4; x++) 
            int newR = i + Rdir[x];
            int newC = j + Cdir[x]; 
                if (newR >= 0 && newR < M && newC >= 0 && newC < N && !visited[newR][newC]) 
                    findWordsUtil(boggle, visited, newR, newC, str); 
   
    } 

**Approach2:** Trie + DFS 

1- create a trie node class

2- insert each word in dictionary into the trie

3- perform dfs on each node in the board as a starting point: check if the current char appears in the trie as a child of the current root and has not been visited, if yes then mark it visited and make it the new root, and call the function again on all its within-bounds adjacent nodes. then mark it back to unvisited.

4- if the new root has a valid word, then it's a leaf in the trie, we add the word to the res

**Code:**

    public List<String> boggle(char[][] board, String[] words) {

        List<String> res = new LinkedList<>();
        TrieNode root = new TrieNode();
        for (String word : words){ // len of words
            insertWordInTrie(word, root); // len of the longest word
        }
        // treat each element in the board as a starting point, can try to find the word
        for (int i = 0; i < board.length; i++){ // M
            for (int j = 0; j < board[0].length; j++){ // N
                findWords(board, i, j, res, root); // M*N
            }
        }
        return res;
    }

    public void findWords(char[][] board, int i, int j,  List<String> res, TrieNode root){

        char c = board[i][j];
        int index = c - 'A';
        if (c != '.' && root.children[index] != null){ // the current char is desirable
            board[i][j] = '.'; // mark it as visited
            root = root.children[index];
            if (root.word != null) { // a valid word
                res.add(root.word);
            }
            // check if any of its adjacent char appear as a child of it in the trie
            for (int x = i-1; x <= i +1; x++){
                for (int y = j-1; y <= j+1; y++){
                    if (x >= 0 && x < board.length && y >= 0 && y < board[0].length){
                        findWords(board, x, y, res, root);
                    }
                }
            }
            //mark it unvisited as all adjacent nodes returned
            board[i][j] = c;

        }

    }

    public void insertWordInTrie(String word, TrieNode root){
        for (char c : word.toCharArray()){
            if (root.children[c-'A'] == null){
                root.children[c - 'A'] = new TrieNode();
                
            }
            root = root.children[c - 'A'];
        }
        // mark at the leaf
        root.word = word;
    }

    public class TrieNode{

        String word;
        TrieNode[] children = new TrieNode[26];
    }

**Contacts:**

We're going to make our own Contacts application! The application must perform two types of operations:

add name, where  is a string denoting a contact name. This must store  as a new contact in the application.
find partial, where  is a string denoting a partial name to search the application for. It must count the number of contacts starting with  and print the count on a new line.
Given  sequential add and find operations, perform each operation in order.

Input Format

The first line contains a single integer, , denoting the number of operations to perform.
Each line  of the  subsequent lines contains an operation in one of the two forms defined above.

Constraints

It is guaranteed that  and  contain lowercase English letters only.
The input doesn't have any duplicate  for the  operation.

Output Format

For each find partial operation, print the number of contact names starting with  on a new line.

Sample Input

4
add hack
add hackerrank
find hac
find hak

Sample Output

2
0

**Code:**

public class Solution {

    /*
     * Complete the contacts function below.
     */
    static int[] contacts(String[][] queries) {
        /*
         * Write your code here.
         */
         List<Integer> list = new LinkedList<>();
         TrieNode root = new TrieNode();
         for (int i = 0; i < queries.length; i++){
             if (queries[i][0].equals("add")){
                 insert(queries[i][1], root);
             }
             if (queries[i][0].equals("find")){
                 String prefix = queries[i][1];
                 TrieNode node = findWord(root, prefix);
                 if (node != null){ // found the prefix
                    list.add(node.count);
                 }
                 else list.add(0);
             }
         }
         int[] res = new int[list.size()];
         for (int i = 0; i < list.size(); i++){
             res[i] = list.get(i);
         }
         return res;
    }

    public static TrieNode findWord(TrieNode root, String prefix){

        for (char c : prefix.toCharArray()){
            if (root.children[c-'a'] == null) {
                return null;
            }
            root = root.children[c-'a'];
        }
        return root;
    }

    public static void insert(String word, TrieNode root){
        for (char c : word.toCharArray()){
            if (root.children[c-'a'] == null){
                root.children[c-'a'] = new TrieNode();
            }
            root = root.children[c-'a'];
            root.count++; 
        }
    }

    public static class TrieNode{

        int count = 0; // number of words having this prefix
        TrieNode[] children = new TrieNode[26];
    }

    private static final Scanner scanner = new Scanner(System.in);// read

    public static void main(String[] args) throws IOException {

        BufferedWriter bufferedWriter = new BufferedWriter(new FileWriter(System.getenv("OUTPUT_PATH")));

        int queriesRows = Integer.parseInt(scanner.nextLine().trim());

        String[][] queries = new String[queriesRows][2];

        for (int queriesRowItr = 0; queriesRowItr < queriesRows; queriesRowItr++) {
            String[] queriesRowItems = scanner.nextLine().split(" ");

            for (int queriesColumnItr = 0; queriesColumnItr < 2; queriesColumnItr++) {
                String queriesItem = queriesRowItems[queriesColumnItr];
                queries[queriesRowItr][queriesColumnItr] = queriesItem;
            }
        }

        int[] result = contacts(queries);

        for (int resultItr = 0; resultItr < result.length; resultItr++) {
            bufferedWriter.write(String.valueOf(result[resultItr]));

            if (resultItr != result.length - 1) {
                bufferedWriter.write("\n");
            }
        }

        bufferedWriter.newLine();

        bufferedWriter.close();
    }
}

208. Implement Trie (Prefix Tree)

A trie (pronounced as "try") or prefix tree is a tree data structure used to efficiently store and retrieve keys in a dataset of strings. There are various applications of this data structure, such as autocomplete and spellchecker.

Implement the Trie class:

Trie() Initializes the trie object.
void insert(String word) Inserts the string word into the trie.
boolean search(String word) Returns true if the string word is in the trie (i.e., was inserted before), and false otherwise.
boolean startsWith(String prefix) Returns true if there is a previously inserted string word that has the prefix prefix, and false otherwise.
 

Example 1:

Input
["Trie", "insert", "search", "search", "startsWith", "insert", "search"]
[[], ["apple"], ["apple"], ["app"], ["app"], ["app"], ["app"]]
Output
[null, null, true, false, true, null, true]

Explanation
Trie trie = new Trie();
trie.insert("apple");
trie.search("apple");   // return True
trie.search("app");     // return False
trie.startsWith("app"); // return True
trie.insert("app");
trie.search("app");     // return True

**Code:**

class Trie {
    
    TrieNode root;
    
    public Trie() {

        root = new TrieNode() ;
    }
    
    public void insert(String word) {

        TrieNode cur = root;
        for (char c : word.toLowerCase().toCharArray()){
            if(cur.children[c-'a'] == null){
                cur.children[c-'a'] = new TrieNode();
            } 
            cur = cur.children[c-'a'];
        }
        cur.word = word;
        System.out.println("insert " + cur.word); 
    }
    
    public boolean search(String word) {

        TrieNode cur = root;
        for (char c : word.toLowerCase().toCharArray()){
            
            if(cur.children[c-'a'] == null){
                return false; // not all chars in word exist in the trie
            } 
            cur = cur.children[c-'a']; 
        } 
        if (cur.word != null) return true; 
        return false; // all chars in word exist in the trie but it is not a word inserted before.
    }
    
    public boolean startsWith(String prefix) {

        TrieNode cur = root;
        for (char c : prefix.toLowerCase().toCharArray()){
            if(cur.children[c-'a'] == null){
                return false; // not all chars in word exist in the trie
            } 
            cur = cur.children[c-'a']; 
        } 
        return true;
    }
    
    public class TrieNode{

        String word;
        TrieNode[] children = new TrieNode[26];
        
    }
}

/**
 * Your Trie object will be instantiated and called as such:
 * Trie obj = new Trie();
 * obj.insert(word);
 * boolean param_2 = obj.search(word);
 * boolean param_3 = obj.startsWith(prefix);
 */