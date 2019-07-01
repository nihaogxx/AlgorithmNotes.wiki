**289. Game of Life**

According to the Wikipedia's article: "The Game of Life, also known simply as Life, is a cellular automaton devised by the British mathematician John Horton Conway in 1970."

Given a board with m by n cells, each cell has an initial state live (1) or dead (0). Each cell interacts with its eight neighbors (horizontal, vertical, diagonal) using the following four rules (taken from the above Wikipedia article):

Any live cell with fewer than two live neighbors dies, as if caused by under-population.

Any live cell with two or three live neighbors lives on to the next generation.

Any live cell with more than three live neighbors dies, as if by over-population..

Any dead cell with exactly three live neighbors becomes a live cell, as if by reproduction.

Write a function to compute the next state (after one update) of the board given its current state. The next state is created by applying the above rules **simultaneously** to every cell in the current state, where births and deaths occur simultaneously.


**Method 1:** O(nm)Time, O(nm)Space

1- copy the original board

2- traverse the board and update it based on the copy.

**Method2:** O(nm)Time, O(1)Space

1- If the value of the cell was 1 originally but it has now become 0 after applying the rule, then we can change the value to -1

2-  if the value of the cell was 0 originally but it has now become 1 after applying the rule, then we can change the value to 2

3- traverse the board again and make all -1 to 0 and 2 to 1

**Code:**

    public void gameOfLife(int[][] board) {
        
        int rows = board.length;
        int columns = board[0].length;
        
        // Neighbors array to find 8 neighboring cells for a given cell
        int[] neighbors = {0, 1, -1};
        
        
        // Iterate through board cell by cell.
        for (int m  = 0; m < rows; m++) {
            
            for (int n = 0; n < columns; n++) {
                
                int lives = 0;
                
                // For each cell count the number of live neighbors.
                for (int i = 0; i < 3; i++) {
                    
                    for (int j = 0; j < 3; j++) {
                        
                        if(!(neighbors[i] == 0 && neighbors[j] == 0)) {
                            
                            int r = m + neighbors[i];
                            int c = n + neighbors[j];
                            
                            // Check the validity of the neighboring cell.
                            // and whether it was originally a live cell.
                            if ((r >= 0 && r < rows) && (c >= 0 && c < columns) && Math.abs(board[r][c]) == 1) {
                    
                                lives++;
                            }
                        }
                    }
                }
                
                //Another way check neighbors(Slower):
                //for (int i = Math.max(0, m - 1); i <= Math.min(m + 1, rows - 1); i++) {
                    
                   // for (int j = Math.max(0, n - 1); j <= Math.min(n + 1, columns - 1); j++) {
                        
                        //if (!(i == m && j == n) && Math.abs(board[i][j]) == 1)   lives++;
                 //   }                    
                    
                //}
                
                
                // Rule 1 or Rule 3
                if (board[m][n] == 1 && (lives < 2 || lives > 3)) {
                    
                    // -1 signifies the cell is now dead but originally was live.
                    board[m][n] = -1;
                }
                // Rule 4
                if (board[m][n] == 0 && lives == 3) {
                    
                    // 2 signifies the cell is now live but was originally dead.
                    board[m][n] = 2;
                }
                
            }
        }
        
        // Get the final representation for the newly updated board.
        for (int m  = 0; m < rows; m++) {
            for (int n = 0; n < columns; n++) {
                
                if (board[m][n] > 0) board[m][n] = 1;
                else board[m][n] = 0;
                
            }
        }
        
    }


**56. Merge Intervals**

Given a collection of intervals, merge all overlapping intervals.

Example 1:

Input: [[1,3],[2,6],[8,10],[15,18]]

Output: [[1,6],[8,10],[15,18]]

Explanation: Since intervals [1,3] and [2,6] overlaps, merge them into [1,6].

Example 2:

Input: [[1,4],[4,5]]

Output: [[1,5]]

Explanation: Intervals [1,4] and [4,5] are considered overlapping.

**Method:** Sorting

1- create an Interval class implementing Comparable<> and override compareTo method. It has only one field of int[] type, thus we can compare int[]s the way we want(compare the first int of each array)

2- make an new Interval array of the same length of input array. copy the data of input array to Interval array.

3- sort the Interval array.

4- use a map to store arrays cannot be merged any further.

5- traverse the Interval array, compare the second int of the current array with the first and second int of next array. 

6- if needs to merge, make the next array the new array after merging. if no need to merge, add current array to the map

7- add the last array in Interval array to the map

8- traverse the map and copy the data to a new array, then return that array.

**Code:**

class Solution {
    public int[][] merge(int[][] intervals) {
        
        int length = intervals.length;
        
        if(length < 2) return intervals;

        Interval[] ins = new Interval[length]; // make a new array of the type of Interval

        for (int i  = 0; i < length; i++) { // populate the Interval array

            int[] row = intervals[i];
            Interval interval = new Interval(row); // pass the individual array data to create an Interval
            ins[i] = interval;
        }

        Arrays.sort(ins); // sort the Interval array
        
        HashMap<Integer, int[]> map = new HashMap<>();
        
        int count = 0; // the key of the map and the index of each array in the result int[][].

        for (int i = 0; i < length - 1; i++) { // traverse the Interval array

            int[] arr = ins[i].arr; 
            int[] arrNext = ins[i+1].arr; 

            if(arr[1] >= arrNext[0]) { // needs to merge

                if(arr[1] <= arrNext[1]) { // merge arr[1] & arrNext[0]

                    int[] newArr = {arr[0], arrNext[1]};

                    Interval interval = new Interval(newArr);

                    ins[i+1] = interval; // set the next array the new array after merging.
                }

                else { // merge arrNext[0] & arrNext[1]

                    int[] newArr = {arr[0], arr[1]};

                    Interval interval = new Interval(newArr);

                    ins[i+1] = interval; // set the next array the new array after merging.
                }
            }

            else {// no need to merge

                map.put(count, ins[i].arr); // add to map
                count++;
            }
        }

        map.put(count, ins[length-1].arr); // it breaks out of the loop when i = length - 2. add the last array 
                                           // no matter it is merged with the previous array or not
        
        int size = map.size();
        
        int[][] res = new int[size][2]; // the result array
        
        for (Integer key : map.keySet()) {
            
            res[key] = map.get(key);;
            
        }
        
        return res;
        
    }
    
    public class Interval implements Comparable<Interval>{
        
        int[] arr;

        public Interval(int[] arr) {

            this.arr = arr;
        }

        @Override
        public String toString() {

            int i = this.arr[0];
            int j = this.arr[1];

            return "[" + i + "," + j + "]";
        }

        @Override
        public int compareTo(Interval interval) {

            int i = this.arr[0];
            int j = interval.arr[0];

            return i - j;
        }
        
    }
}

**252. Meeting Rooms**

Given an array of meeting time intervals consisting of start and end times [[s1,e1],[s2,e2],...] (si < ei), determine if a person could attend all meetings.

**Method:**

1- I listed out all the possibilities:

   s1 < e1 < s2 < e2  True

   s1 < s2 < e1 < e2  False

   s1 < s2 < e2 < e1  False

   s2 < s1 < e1 < e2  False

   s2 < e2 < s1 < e1  True

   s2 < s1 < e2 < e1  False

2- try to find the common condition for overlapping: s1 < e2 && s2 < e1. When s1 < s2, s2 must < e1 for overlapping (s2 always < e2, and since s1 < s2, so s1 of course < e2). When s2 < s1, s1 must < e2 for overlapping (s1 always < e1, and since s2 < s1, so s2 of course < e1).


Example 1:

Input: [[0,30],[5,10],[15,20]]

Output: false

Example 2:

Input: [[7,10],[2,4]]

Output: true

**Code:**

public boolean canAttendMeetings(int[][] intervals) {

    if (intervals.length < 2) return true;

    for (int i = 0; i < intervals.length-1; i++) {

      int s1 = intervals[i][0];
      int e1 = intervals[i][1];

      int s2 = intervals[i+1][0];
      int e2 = intervals[i+1][1];

      if (s1 < e2 && s2 < e1) {

        return false;
      }
    }

    return true;

  }

253. Meeting Rooms II

Given an array of meeting time intervals consisting of start and end times [[s1,e1],[s2,e2],...] (si < ei), find the minimum number of conference rooms required.

For example:

Given [[0, 30],[5, 10],[15, 20]]

return 2.


