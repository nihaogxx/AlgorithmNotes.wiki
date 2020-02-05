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




