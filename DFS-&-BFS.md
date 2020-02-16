**127. Word Ladder Medium**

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

**Approach:**  BFS  Time O(numberOfWords * lenOfWord * 26) - Space O(numberOfWords + lenOfWord):  Queue for BFS in worst case would need space for all words, for each word we have a **temporary** array of the size of word 

1- create a set to store all the words in dict so we can easy access to word and avoid duplicates

2- use a queue to store visited word, and an int to keep track of the level - (number of characters that have been replaced + 1)

3- pop the queue, if the word is the end word, return level + 1, otherwise traverse each word and replace each char with 'a' to 'z', if the modified string is contained in set, then add it to queue. 

4- increment level by one for the next level.

**Code:** 

class Solution {
    public int ladderLength(String beginWord, String endWord, List<String> wordList) {
        
        Set<String> set = new HashSet<>(wordList);  // create a set from wordList
        Queue<String> q = new LinkedList<>();
        q.add(beginWord);
        int level = 0;
        
        while (!q.isEmpty()) {
            int size = q.size(); // size of each level
            
            while (size-- > 0){
                String word = q.poll();
                if (word.equals(endWord)) {
                    return level + 1;
                }
                char[] wordUnit = word.toCharArray(); // string cannot be modified
                // traverse the array and replace each char with a - z, if the modified string is contained in set, then add it to q
                for (int i = 0; i < wordUnit.length; i++){
                    char cur = wordUnit[i];
                    for (char c = 'a'; c <= 'z'; c++){
                        wordUnit[i] = c;
                        String modifiedS = String.valueOf(wordUnit); // = new String(wordUnit)
                        if (set.contains(modifiedS)) {
                            q.add(modifiedS);
                            set.remove(modifiedS);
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