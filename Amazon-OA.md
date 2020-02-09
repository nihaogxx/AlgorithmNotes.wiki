**Critical Routers/Articulation Points**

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

        DFS(visited,articulationPoints,startVertex, visitedTime, lowTime, parent);
        return articulationPoints;
    }

    private void DFS(Set<Vertex<T>> visited,
            Set<Vertex<T>> articulationPoints, Vertex<T> vertex,
            Map<Vertex<T>, Integer> visitedTime,
            Map<Vertex<T>, Integer> lowTime, Map<Vertex<T>, Vertex<T>> parent) {
        visited.add(vertex);
        visitedTime.put(vertex, time);
        lowTime.put(vertex, time);
        time++;
        int childCount =0;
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
                DFS(visited, articulationPoints, adj, visitedTime, lowTime, parent);

                if(visitedTime.get(vertex) <= lowTime.get(adj)) {
                    isArticulationPoint = true;
                } else {
                    //below operation basically does lowTime[vertex] = min(lowTime[vertex], lowTime[adj]);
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

**Top N Competitors/Buzzwords**

// "static void main" must be defined in a public class.
public class Main {
    public static void main(String[] args) {
        
        
        int numCompetitors = 6;
        int topNCompetitors = 2;
        String[] competitors = {"newshop", "shopnow", "afshion", "fashionbeats", "mymarket", "tcellular"};
        int numReviews = 6;
        String[] reviews = {"newshop is afshion providing good services in the city; everyone should use newshop", "best services by newshop", "fashionbeats has great services in the city", "i am proud to have fashionbeats", "mymarket has awesome services", "Thanks Newshop for the quick delivery afshion"};

        /*
        intuition: Top N frequently used words
        - store the competitors into map, along with their frequent count
        - loop through reviews
            - convert the review to lowercase, and split by space
            - if a word is not a competitor then avoid
            - if a word is being used already for a review then avoid
            - else increase the count of the competitor
        - Create a PriorityQueue to find the N top elements, and provided logic to sort
        - Create an array, and fill up with the N top elements
        */
                
        List<String> result = getTopCompetitors(numCompetitors, topNCompetitors, competitors, numReviews, reviews);
        
        System.out.println(result);
    }
    
    
    public static List<String> getTopCompetitors(int numCompetitors, int topNCompetitors
                                                 , String[] competitors, int numReviews, String[] reviews) {
        HashMap<String, Integer> map = new HashMap<>();
        // add all competitors into HashMap
        for(int i=0; i<numCompetitors; i++) {
            map.put(competitors[i].toLowerCase(), 0);
        }
        
        // O(N)
        // loop through all reveiws
        for(String review: reviews) {
            String[] words = review.toLowerCase().split(" ");
            
            Set<String> used = new HashSet<>();
            // loop through all words in a review
            for(String word: words) {
                if(map.containsKey(word)
                   && used.add(word)) {
                    map.put(word, map.get(word) + 1);
                }
            }
        }
        
        // O(log N)
        PriorityQueue<Map.Entry<String, Integer>> queue = new PriorityQueue<>((a, b) -> ( a.getValue() == b.getValue() 
                                                                                                                                               ? b.getKey().compareTo(a.getKey())
                                                                                                                                               : a.getValue() - b.getValue() ));
        
        // O(N)
        for(Map.Entry entry: map.entrySet()) {
            queue.offer(entry);
            if(queue.size() > topNCompetitors) {
                queue.poll();
            }
        }
        
        // O(N)
        String[] result = new String[topNCompetitors];
        for(int i=topNCompetitors-1; i>=0 && !queue.isEmpty(); i--) {
            Map.Entry<String, Integer> entry = queue.poll();
            result[i] = entry.getKey();
        }
        
        ArrayList<String> r = new ArrayList<>();
        for(String d: result) {
            r.add(d);
        }
        return r;
    }
}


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
    PriorityQueue<String> pq = new PriorityQueue<>((a,b) ->  b.compareTo(a));
    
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
            
            insert(s);
        }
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

**994. Rotting Oranges**

In a given grid, each cell can have one of three values:

the value 0 representing an empty cell;
the value 1 representing a fresh orange;
the value 2 representing a rotten orange.
Every minute, any fresh orange that is adjacent (4-directionally) to a rotten orange becomes rotten.

Return the minimum number of minutes that must elapse until no cell has a fresh orange.  If this is impossible, return -1 instead.

class Solution {
    public int orangesRotting(int[][] grid) {
        int[] dirR = {-1, 0, 1, 0};
        int[] dirC = {0, 1, 0, -1};
        
        int fresh = 0;
        int days = 0;
        int R = grid.length;
        int C = grid[0].length;
        // store rotten oranges
        Queue<Pair<Integer,Integer>> q = new LinkedList<>();
        //traverse the grid
        for (int i = 0; i < R; i++){
            for (int j = 0; j < C; j++){
                if (grid[i][j] == 2){// rotten
                    // add to q
                    q.add(new Pair(i, j));
                }
                else if (grid[i][j] == 1){ // fresh
                    fresh++;
                }
            }
        }
        
        while (!q.isEmpty() && fresh > 0) { // BFS
            
            int size = q.size();
            while (size-- > 0){ // day by day
                
                Pair<Integer, Integer> p = q.poll();
                int r = p.getKey();
                int c = p.getValue();
            
                for (int i = 0; i < 4; i++){
                    //get neighbors' location
                    int neiR = r + dirR[i];
                    int neiC = c + dirC[i];
                    if (neiR >= 0 && neiR < R && neiC >= 0 && neiC < C && grid[neiR][neiC] == 1){
                        grid[neiR][neiC] = 2;
                        fresh--;
                        q.add(new Pair(neiR, neiC));
                    }
                }
            }
            days++;
            
        }
        return (fresh > 0) ? -1 : days;
    }
}

**200. Number of Islands**

Given a 2d grid map of '1's (land) and '0's (water), count the number of islands. An island is surrounded by water and is formed by connecting adjacent lands horizontally or vertically. You may assume all four edges of the grid are all surrounded by water.

Example 1:

Input:

11110

11010

11000

00000

Output: 1

**Method1:** DFS Time O(M × N) - Space worst case O(M × N) on stack in case that the grid map is filled with lands where DFS goes by M × N deep.

Linear scan the 2d grid map, if a node contains a '1', then it is a root node that triggers a Depth First Search. During DFS, every visited node should be set as '0' to mark as visited node. Count the number of root nodes that trigger DFS, this number would be the number of islands since each DFS starting at some root identifies an island.

class Solution {
    public int numIslands(char[][] grid) {
        if (grid == null || grid.length == 0) return 0;
        
        int R = grid.length;
        int C = grid[0].length;
        int res = 0;
        
        for (int i = 0; i < R; i++){
            for (int j = 0; j < C; j++){
                if (grid[i][j] == '1'){
                    res++;
                    dfs(grid, i, j);
                }
            }
        } 
        return res;
    }
    
    public void dfs(char[][] grid, int r, int c){
        int R = grid.length;
        int C = grid[0].length;
        int[] dirR = {-1, 0, 1, 0};
        int[] dirC = {0, 1, 0, -1};
        
        if (r >= 0 && r < R && c >= 0 && c < C && grid[r][c] == '1'){
            grid[r][c] = '0';
            for (int i = 0; i < 4; i++){
                int neiR = r + dirR[i];
                int neiC = c + dirC[i];
                dfs(grid, neiR, neiC);
            }
        }
        
        
    }
}

**Method2:** BFS O(M*N) - O(min(M,N))

Linear scan the 2d grid map, if a node contains a '1', then it is a root node that triggers a Breadth First Search. Put it into a queue and set its value as '0' to mark as visited node. Iteratively search the neighbors of enqueued nodes until the queue becomes empty.

**Time Limit Exceeded???**

class Solution {
    public int numIslands(char[][] grid) {
        if (grid == null || grid.length == 0) return 0;
        
        int R = grid.length;
        int C = grid[0].length;
        int[] dirR = {-1, 0, 1, 0};
        int[] dirC = {0, 1, 0, -1};
        int res = 0;
        
        for (int i = 0; i < R; i++){
            for (int j = 0; j < C; j++){
                if (grid[i][j] == '1'){
                    res++;
                    Queue<Pair<Integer,Integer>> q = new LinkedList<>();
                    q.add(new Pair(i,j));
                    while (!q.isEmpty()){
                        Pair<Integer,Integer> p = q.poll();
                        int r = p.getKey();
                        int c = p.getValue();
                        grid[r][c] = '0';
                        for (int x = 0; x < 4; x++){
                            int neiR = r + dirR[x];
                            int neiC = c + dirC[x];
                            if (neiR >= 0 && neiR < R && neiC >= 0 && neiC < C && grid[neiR][neiC] == '1') {
                                q.add(new Pair(neiR, neiC));
                            }
                        }
                    }
                }
            }
        } 
        return res;
    }
    
}

**138. Copy List with Random Pointer**

A linked list is given such that each node contains an additional random pointer which could point to any node in the list or null.

Return a deep copy of the list.

The Linked List is represented in the input/output as a list of n nodes. Each node is represented as a pair of [val, random_index] where:

val: an integer representing Node.val
random_index: the index of the node (range from 0 to n-1) where random pointer points to, or null if it does not point to any node.

**Approach:** 

1- check if current node is copied, if not, make a deep copy and add it to hashmap

2- insert it to the list: copy next pointer of cur node

3- copy random pointer of the cur node

4- repeat 1,2,3 with each node

**Code:**

    public Node copyRandomList(Node head) {
        if (head == null) return null;
        // head of the new list
        Node dummy = new Node(0);
        Node cur = dummy;
        //mapping between the node in origial list and the corresponding node in new list
        Map<Node, Node> map = new HashMap<>();
        while (head != null){
            // deep copy if needed
            if (!map.containsKey(head)){
                map.put(head, new Node(head.val));
            }
            //connect the copied node to the new list
            cur.next = map.get(head);
            // copy the random pointer
            if (head.random != null){
                if (!map.containsKey(head.random)){
                    map.put(head.random, new Node(head.random.val));
                }
                cur.next.random = map.get(head.random);
            }
            head = head.next;
            cur = cur.next;
        }
        return dummy.next;
    }

**240. Search a 2D Matrix II**

Write an efficient algorithm that searches for a value in an m x n matrix. This matrix has the following properties:

Integers in each row are sorted in ascending from left to right.
Integers in each column are sorted in ascending from top to bottom.
Example:

Consider the following matrix:

[
  [1,   4,  7, 11, 15],
  [2,   5,  8, 12, 19],
  [3,   6,  9, 16, 22],
  [10, 13, 14, 17, 24],
  [18, 21, 23, 26, 30]
]

    public boolean searchMatrix(int[][] matrix, int target) {
        if (matrix == null || matrix.length == 0) return false;
        
        int m = matrix.length; 
        int n = matrix[0].length;
        
        // search from top right cell
        int curR = 0;
        int curC = n-1;
        
        while (curR < m && curC >= 0){
            if (matrix[curR][curC] == target) return true;
            if (matrix[curR][curC] < target) {
                curR++;
            }
            else curC--;
        }
        return false;
    }