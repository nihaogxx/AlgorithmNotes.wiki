**54. Spiral Matrix** Medium

Given an m x n matrix, return all elements of the matrix in spiral order.

**Code** DFS will lead to StackOverFlow

    public List<Integer> spiralOrder(int[][] matrix) {

        List<Integer> res = new ArrayList<>();
        int m = matrix.length, n = matrix[0].length;
        int rowBeg = 0, rowEnd = m - 1;
        int colBeg = 0, colEnd = n - 1;
        while (rowBeg <= rowEnd && colBeg <= colEnd) {// has unvisited row and col
            // right
            for (int i=colBeg; i<=colEnd; i++) {
                res.add(matrix[rowBeg][i]);
            }
            rowBeg++;
            // down
            for (int i=rowBeg; i<=rowEnd; i++) {
                res.add(matrix[i][colEnd]);
            }
            colEnd--;
            if (rowBeg <= rowEnd) { // still have unvisited row
                // left
                for (int i=colEnd; i>=colBeg; i--) {
                    res.add(matrix[rowEnd][i]);
                }
                rowEnd--;
            }
            if (colBeg <= colEnd) { // still have unvisited column
                 // up
                for (int i=rowEnd; i>=rowBeg; i--) {
                    res.add(matrix[i][colBeg]);
                }
                colBeg++;
            }
        }
        return res;
    }


**59. Spiral Matrix II** Medium

Given a positive integer n, generate an n x n matrix filled with elements from 1 to n2 in spiral order.

**Code**

    public int[][] generateMatrix(int n) {

        if (n == 0) return new int[][]{};
        int[][] res = new int[n][n];
        int cur = 0;
        int rowBeg = 0;
        int rowEnd = n-1;
        int colBeg = 0;
        int colEnd = n-1;
        // when at row Beg, dir is right. when at rowEnd, dir is left
        while(rowBeg <= rowEnd && colBeg <= colEnd){
            // right
            for (int i = colBeg; i <= colEnd; i++){
                res[rowBeg][i] = ++cur;
                System.out.println("adding " + res[rowBeg][i]);
            }
            rowBeg++;
            // down
            for (int i = rowBeg; i <= rowEnd; i++){
                res[i][colEnd] = ++cur;
                System.out.println("adding " + res[i][colEnd]);
            }
            colEnd--;
            // left
            if(colBeg <= colEnd){
                for (int i = colEnd; i >= colBeg; i--){
                    res[rowEnd][i] = ++cur;
                    System.out.println("adding " + res[rowEnd][i]);
                }
                rowEnd--;
            }
            
            // up
            if(rowBeg <= rowEnd){
                for (int i = rowEnd; i >= rowBeg; i--){
                    res[i][colBeg] = ++cur;    
                    System.out.println("adding " + res[i][colBeg]);
                }
                colBeg++;
            }
        }
        return res;
    }

**36. Valid Sudoku** Medium

Determine if a 9 x 9 Sudoku board is valid. Only the filled cells need to be validated according to the following rules:

Each row must contain the digits 1-9 without repetition.
Each column must contain the digits 1-9 without repetition.
Each of the nine 3 x 3 sub-boxes of the grid must contain the digits 1-9 without repetition.
Note:

A Sudoku board (partially filled) could be valid but is not necessarily solvable.
Only the filled cells need to be validated according to the mentioned rules.


    public boolean isValidSudoku(char[][] board) {
        /*
        00 01 02 03 04 05 06 07 08
        10 11 12 13 14 15 16 17 18
        20 21 22 23 24 25 26 27 28
        30 31 32 33 34 35 36 37 38
        40 41 42 43 44 45 46 47 48
        50 51 52 53 54 55 56 57 58
        60 61 62 63 64 65 66 67 68
        70 71 72 73 74 75 76 77 78
        80 81 82 83 84 85 86 87 88
        */
        int n = board.length;
		// for rows and columns
        for(int i=0; i<n; i++) {
            HashSet<Character> row = new HashSet<>();
            HashSet<Character> col = new HashSet<>();
            for(int j=0; j<n; j++) {
                if(board[i][j]!='.' && !row.add(board[i][j])) {
                    // System.out.println(i+" "+j);
                    return false;
                }
                if(board[j][i]!='.' && !col.add(board[j][i])) {
                    // System.out.println(i+" "+j);
                    return false;
                }
            }
        }
        /*
        00 03 06
        30 33 36
        60 63 66
        */
		// for individual blocks
        for(int r=0; r<n/3; r++) {
            for(int c=0; c<n/3; c++) {
                HashSet<Character> block = new HashSet<>();
                for(int i=r*3; i<(r+1)*3; i++) {
                    for(int j=c*3; j<(c+1)*3; j++) {
                        // System.out.print(board[i][j]+" ");
                        if(board[i][j]!='.' && !block.add(board[i][j])) {
                            return false;
                        }
                    }
                }
            }
        }
        return true;
    }


**4. Median of Two Sorted Arrays** Hard

Given two sorted arrays nums1 and nums2 of size m and n respectively, return the median of the two sorted arrays.

The overall run time complexity should be O(log (m+n)).

Example 1:

Input: nums1 = [1,3], nums2 = [2]
Output: 2.00000
Explanation: merged array = [1,2,3] and median is 2.

**Approach:**
The idea is simple, calculate the median of both the arrays and discard one half of each array.
https://www.geeksforgeeks.org/median-of-two-sorted-arrays-of-different-sizes/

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
                
                // For each cell find its 8 neighbors.
                for (int i = 0; i < 3; i++) { 
                    
                    for (int j = 0; j < 3; j++) {
                        
                        if(!(neighbors[i] == 0 && neighbors[j] == 0)) { //not the current cell
                            
                            int r = m + neighbors[i];
                            int c = n + neighbors[j];
                            
                            // Check the validity of the neighboring cell.
                            // and whether it was originally a live cell.
                            if ((r >= 0 && r < rows) && (c >= 0 && c < columns) && Math.abs(board[r][c]) == 1) {
                                // count the number of live neighbors.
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

**74. Search a 2D Matrix** Medium

Write an efficient algorithm that searches for a value in an m x n matrix. This matrix has the following properties:

Integers in each row are sorted from left to right.
The first integer of each row is greater than the last integer of the previous row.
Example 1:

Input:
matrix = [
  [1,   3,  5,  7],
  [10, 11, 16, 20],
  [23, 30, 34, 50]
]
target = 3
Output: true

**Code:**

class Solution {

    public boolean searchMatrix(int[][] matrix, int target) {
        if (matrix == null) return false;
        int n = matrix.length;
        if (n ==  0) return false;
        int m = matrix[0].length;
        
        int left = 0, right = m*n -1;
        int mid, cur;
        
        while (left <= right){
            mid = left + (right - left)/2; // index in the array
            int r = mid / m;
            int c = mid % m;
            cur = matrix[r][c];
            if (cur == target){
                return true;
            }
            if (cur > target){
                right = mid -1;
            }
            else left = mid + 1;
            
        }
        return false;
    }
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
            while (size-- > 0){ // all rotten ones start affecting neighbors at the same time, so need an inner loop to visit all rotten ones added at the same outer loop. size-- to remove the just visited rotten orange
                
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

class Solution {

    public int[][] merge(int[][] intervals) {
        
        int length = intervals.length;
        
        if(length < 2) return intervals;
        
        // Arrays.sort(intervals, (a,b) -> a[0] - b[0]);
        Arrays.sort(intervals, new Comparator<int[]>(){
            @Override
            public int compare(int[] o1, int[] o2){
                return o1[0] - o2[0];
            }
        });
        
        List<int[]> res = new ArrayList<>();
        res.add(intervals[0]);
        
        for (int i = 1; i < length; i++){
            int[] prev = res.get(res.size() -1);
            if (intervals[i][0] > prev[1]) { // not merge
                res.add(intervals[i]);
            }
            else if (intervals[i][1] > prev[1]){ // merge
                res.set(res.size()-1, new int[] {prev[0], intervals[i][1]});
            }
            
        }
        
        int[][] arr = new int[res.size()][2];
        for (int i = 0; i < res.size(); i++){
            arr[i] = res.get(i);
        }
        return arr;// cannot return list.toArray() directly cuz Object[] cannot be converted to int[][]
    
        
    }
    
//     public class Interval implements Comparable<Interval>{
        
//         int[] arr;

//         public Interval(int[] arr) {

//             this.arr = arr;
//         }

//         @Override
//         public String toString() {

//             int i = this.arr[0];
//             int j = this.arr[1];

//             return "[" + i + "," + j + "]";
//         }

//         @Override
//         public int compareTo(Interval interval) {

//             int i = this.arr[0];
//             int j = interval.arr[0];

//             return i - j;
//         }
        
//     }
}

**57. Insert Interval** Medium

You are given an array of non-overlapping intervals intervals where intervals[i] = [starti, endi] represent the start and the end of the ith interval and intervals is sorted in ascending order by starti. You are also given an interval newInterval = [start, end] that represents the start and end of another interval.

Insert newInterval into intervals such that intervals is still sorted in ascending order by starti and intervals still does not have any overlapping intervals (merge overlapping intervals if necessary).

Return intervals after the insertion.

Example 1:

Input: intervals = [[1,3],[6,9]], newInterval = [2,5]
Output: [[1,5],[6,9]]

**Code**

class Solution {

public int[][] insert(int[][] intervals, int[] newInterval) { 

        //use a list to store the output, since the length of answer could be more than intervals.length
        LinkedList<int[]> output = new LinkedList<int[]>();
		//corner case
        if(intervals.length==0){
            output.add(newInterval);
        } 
        for(int i=0;i<intervals.length;i++){
		// compare the new insert interval's range with every interval;
            int start = newInterval[0];
            int end = newInterval[1];
			/**
			if cur interval end is smaller than new interval's start, 
			it means we need to compare this new interval with the next invertal.
			So just add the current interval to output.
			*/
            if(intervals[i][1]<start){
                output.add(intervals[i]);            
            }else if(end<intervals[i][0]){
			/**
			if cur interval start is larger than new interval's end, 
			it means we need to add new interval to output and treat the cur interval as new interval, which need to be processed in the next round
			*/
                output.add(newInterval);
                newInterval=intervals[i];
            }else{
			// need to merge, merge the intervals.
                newInterval = new int[]{Math.min(start,intervals[i][0]), Math.max(end,intervals[i][1])};
            }
            if(i==intervals.length-1)
			//if this is the last element of arr, need to insert the new interval to the tail.
                output.add(newInterval);
        }
        
        return output.toArray(new int[output.size()][2]);
                        
    }
}

**252. Meeting Rooms**

Given an array of meeting time intervals consisting of start and end times [[s1,e1],[s2,e2],...] (si < ei), determine if a person could attend all meetings.

Example 1:

Input: [[0,30],[5,10],[15,20]]

Output: false

Example 2:

Input: [[7,10],[2,4]]

Output: true

**Method1:** Sort O(nlgn)Time, O(1)Space

    public boolean canAttendMeetings(int[][] intervals) {
        
        Arrays.sort(intervals, new Comparator<int[]>(){
            
            @Override
            public int compare(int[] a, int[] b){
                return a[0] - b[0];
            }
        });
        
        for (int i = 0; i < intervals.length-1; i++){
            if (intervals[i][1] > intervals[i+1][0]) {
                return false;
            }
            
        }
        return true;
        
    }

**Method2:** O(n)Time, O(1)Space

1- I listed out all the possibilities:

   s1 < e1 < s2 < e2  True

   s1 < s2 < e1 < e2  False

   s1 < s2 < e2 < e1  False

   s2 < s1 < e1 < e2  False

   s2 < e2 < s1 < e1  True

   s2 < s1 < e2 < e1  False

2- try to find the common condition for overlapping: s1 < e2 && s2 < e1. When s1 < s2, s2 must < e1 for overlapping (s2 always < e2, and since s1 < s2, so s1 of course < e2). When s2 < s1, s1 must < e2 for overlapping (s1 always < e1, and since s2 < s1, so s2 of course < e1).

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

**Method:**

1- sort the intervals by their starting time

2- before inserting a meeting, we only look at the earliest end time among the previous meetings (找最早结束的会议）if the current meeting starts before the earliest end time, then we open a new room; if after the earliest end time, then we use that room by simply extend its end time to the current meeting's end time. 

3- Since the start time is sorted, so we don't have to compare the starting time. and we always look at the  smallest end time because if it's smaller than the smallest, it must be smaller than the others, thus we use a min heap to store the end time data.

4- we use priority queue to implement min heap.

Few important points on Priority Queue are as follows:

1. PriorityQueue doesn’t permit NULL pointers.

2. We can’t create PriorityQueue of Objects that are non-comparable

3. The head of this queue is the least element with respect to the specified ordering. If multiple elements are tied for least value, the head is one of those elements — ties are broken arbitrarily.

4. The queue retrieval operations poll, remove, peek, and element access the element at the head of the queue.
It inherits methods from AbstractQueue, AbstractCollection, Collection and Object class.

**Code:**

/**
 * Definition for an interval.
 * public class Interval {
 *     int start;
 *     int end;
 *     Interval() { start = 0; end = 0; }
 *     Interval(int s, int e) { start = s; end = e; }
 * }
 */ 

public int minMeetingRooms(Interval[] intervals) {

    if(intervals == null || intervals.length == 0) return 0;

    Arrays.sort(intervals, new Comparator<Interval>(){ // sort the array

      @Override
      public int compare(Interval o1, Interval o2) {
        return o1.start - o2.start;
      }
    });

    PriorityQueue<Integer> pq = new PriorityQueue<>(); //The elements of the priority queue are ordered according to the natural ordering, or by a Comparator provided at queue construction time

    pq.add(intervals[0].end);// insert the first meeting

    for (int i = 1; i < intervals.length; i++){

      if (intervals[i].start >= pq.peek()) { // if later than the earliest end time

        pq.poll(); // remove the current earliest end time

      }

      pq.add(intervals[i].end);// add the new meeting

    }

    return pq.size();

  }

**759. Employee Free Time**

We are given a list schedule of employees, which represents the working time for each employee.

Each employee has a list of non-overlapping Intervals, and these intervals are in sorted order.

Return the list of finite intervals representing common, positive-length free time for all employees, also in sorted order.

(Even though we are representing Intervals in the form [x, y], the objects inside are Intervals, not lists or arrays. For example, schedule[0][0].start = 1, schedule[0][0].end = 2, and schedule[0][0][0] is not defined).  Also, we wouldn't include intervals like [5, 5] in our answer, as they have zero length.

Example 1:

Input: schedule = [[[1,2],[5,6]],[[1,3]],[[4,10]]]
Output: [[3,4]]
Explanation: There are a total of three employees, and all common
free time intervals would be [-inf, 1], [3, 4], [10, inf].
We discard any intervals that contain inf as they aren't finite.

**Code:**

    public List<Interval> employeeFreeTime(List<List<Interval>> schedule) {
        
        List<Interval> list = new ArrayList<>();
		
	//put all interval in the list and sort them
        for(List<Interval> inters : schedule){
            for(Interval iv : inters){
                list.add(iv);
            }
        }
        Collections.sort(list, new Comparator<Interval>(){
            @Override
            public int compare(Interval a, Interval b){
                return a.start - b.start;
            }
        });
        
        List<Interval> res = new ArrayList<>();
        int prev = list.get(0).end;
        
		//check those free intervals and put them in a list
        for(int i = 1 ; i < list.size() ; i++){
            Interval cur = list.get(i);
            if(cur.start > prev){
                res.add(new Interval(prev,cur.start));
            }
            if(cur.end > prev){
                prev = cur.end;
            }
        }   
        
        return res;
        
    }



**239. Sliding Window Maximum**

Given an array nums, there is a sliding window of size k which is moving from the very left of the array to the very right. You can only see the k numbers in the window. Each time the sliding window moves right by one position. Return the max sliding window.

Example:

Input: nums = [1,3,-1,-3,5,3,6,7], and k = 3
Output: [3,3,5,5,6,7] 
Explanation: 

Window position                Max
---------------               -----
[1  3  -1] -3  5  3  6  7       3
 1 [3  -1  -3] 5  3  6  7       3
 1  3 [-1  -3  5] 3  6  7       5
 1  3  -1 [-3  5  3] 6  7       5
 1  3  -1  -3 [5  3  6] 7       6
 1  3  -1  -3  5 [3  6  7]      7

Note: 

You may assume k is always valid, 1 ≤ k ≤ input array's size for non-empty array.

**Method:** O(n)Time, O(n)Space

1- use a queue with a length of k to track the current window. (store their index in the input array)

2- when push an element to the queue (the window ending at this element), check if the head is out of the window. if so pop it out.

3- if the current element is greater than the end of queue, then the end element can never be the max number in the following windows, thus we do not need to keep it in the queue. So we remove the end element repeatedly till the current end is greater than the current element. In this way, we maintain the current max number at the head of the queue

4- if the current element is less than the end of the queue, push it to the end of the queue, because it is possible to become the max within the next window. in this way we keep the queue descending. 

**Code:**

    public int[] maxSlidingWindow(int[] nums, int k) {
        
        int n = nums.length;
        
        if (n == 0 || k == 0)  return new int[0];
        
        int[] res = new int[n-k+1];
        
        int index = 0;
        
        LinkedList<Integer> q = new LinkedList<>(); // or ArrayDeque
        
        for (int i  = 0;  i < nums.length; i++) {            
            
            // pop elements out of window
            if (q.size() > 0 && q.element() == (i - k)) { // q.peek(); q.peekFirst(); q.getFirst();
                
                q.remove(); // remove the head   q.poll(); q.removeFirst(); q.pollFirst();
            }
            
            // remove elements smaller than the current element
            // why not check if q.size() == k? 
            // e.g. [6,1,3,7] when inserting 7, the queue is {6,3}, q.size < 3 but 6 is out of window
            while (q.size() > 0 && nums[q.getLast()] < nums[i]) { // q is descending
                
                q.removeLast(); // q.pollLast
            }
            
            // push current element to the queue
            q.add(i);  // q.push(i); q.addLast();
                
           // get the head as the max number within the window     
            if (q.size() > 0 && i >= k-1) {
                
                res[index] = nums[q.peek()];
                index++;
            }
            
        }
        
        return res;
         
    }

**697. Degree of an Array**

Given a non-empty array of non-negative integers nums, the degree of this array is defined as the maximum frequency of any one of its elements.

Your task is to find the smallest possible length of a (contiguous) subarray of nums, that has the same degree as nums.

Example 1:

Input: [1, 2, 2, 3, 1]

Output: 2

**Code:**

public int findShortestSubArray(int[] nums) {
        
    Map<Integer, Integer> counts = new HashMap<>(), start = new HashMap<>(), end = new HashMap<>();

    int degree = Integer.MIN_VALUE;

    for (int i = 0; i < nums.length; i++) {

      int num = nums[i];

      if (!start.containsKey(nums[i])) { // start.get(num) == null

        start.put(num, i);

      }

      end.put(num, i);
      int count = counts.getOrDefault(num, 0) + 1;
      counts.put(num, count);

      if (degree < count) {

        degree = count;
      }

    }

    // degree = Collections.max(counts.values());

    int length = nums.length;
    for (int num : counts.keySet()) {

      if (counts.get(num) == degree) {

        length = Math.min(length, end.get(num) - start.get(num) + 1);

      }

    }

    return length;

  }

325. Maximum Size Subarray Sum Equals k

Given an array nums and a target value k, find the maximum length of a subarray that sums to k. If there isn't one, return 0 instead.

Example 1:

Given nums = [1, -1, 5, -2, 3], k = 3,

return 4. (because the subarray [1, -1, 5, -2] sums to 3 and is the longest)

Example 2:

Given nums = [-2, -1, 2, 1], k = 1,

return 2. (because the subarray [-1, 2] sums to 1 and is the longest)

**Method:**

1- use hash map to keep track of the sum of the first (i-1) elements and their index(e.g. the first element is 
   1, so <1, 0> )

2- get the current sum at node i, if sum == k, update the max. if not, get the diff between sum and k, (e.g. sum 
   - k = -2, which means sum is (-2) more than k), if we can cut (-2) off the subarray, then the rest sum = k. 

3- look up in the map to see if it contains any sum that equals the diff, if yes, get its index and calculate the length, update the max.

4- check if the map contains the cur sum till i, if not, add it to map. if it already exists, no need to update its value, cuz we only need the max length, so when we cut a previous sum off, we only cut the shortest one. 

**Code:**

public static int maxSubArrayLen(int[] nums, int k) {

    HashMap<Integer, Integer> map = new HashMap<>(); // <sum, index>

    int sum = 0, max = 0;

    for (int i = 0; i < nums.length; i++) {

      sum += nums[i];

      if(sum == k) {

        max = Math.max(max, i+1); // subarray starts from position 0
      }

      else {

        int diff = sum - k; // sum if greater than k by diff

        if (map.containsKey(diff)) { // there is a previous sum = diff, so we can cut diff off the subarray.

          max = Math.max(max, i-map.get(diff));
        }
      }

      if (!map.containsKey(sum)) { // only add the first appearance to map
        map.put(sum, i);
      }

    }

    return max;

  }

**560. Subarray Sum Equals K** Medium

Given an array of integers and an integer k, you need to find the total number of continuous subarrays whose sum equals to k.

Example 1:
Input:nums = [1,1,1], k = 2
Output: 2
Note:
The length of the array is in range [1, 20,000].
The range of numbers in the array is [-1000, 1000] and the range of the integer k is [-1e7, 1e7].

**Code:**

class Solution {
    public int subarraySum(int[] nums, int k) {
        Map<Integer, Integer> map = new HashMap<>(); // <sum, count>
        int sum = 0;
        int res = 0;
        map.put(0, 1); // if diff = 0, we should count the substring starting from position 0 as one valid substring, so we should add it to map beforehand
        
        for (int i  = 0; i < nums.length; i++){
            sum += nums[i];
            int diff = sum - k;
            // if (sum == k) res++; (if not add (0,1) to the map beforehand
            if (map.containsKey(diff)){
                res += map.get(diff);
            }
            map.put(sum, map.getOrDefault(sum, 0) +1);
            
        }
        return res;
    }
}

**209. Minimum Size Subarray Sum**

Given an array of n positive integers and a positive integer s, find the minimal length of a contiguous subarray of which the sum ≥ s. If there isn't one, return 0 instead.

Example: 

Input: s = 7, nums = [2,3,1,2,4,3]

Output: 2

Explanation: the subarray [4,3] has the minimal length under the problem constraint.

Follow up:

If you have figured out the O(n) solution, try coding another solution of which the time complexity is O(n log n). 

**Method1:** Two pointers O(n)Time, O(1) Space

1- a sum pointer to track the current sum, a left pointer to track the start position of current min subarray.

2- if cur sum goes beyond s, we update the min, and check if we can cut some nodes off to get a shorter array while maintaining the cur sum >= s. keep cutting till cur sum < s

3- move to the next node. if there exists an even shorter subarray ending at this node, it must starts from the cur left or rightward, so no need to check from the beginning of the input array.

tips: I tried to use a hash map like in problem 325, but this time it's >=s, not = s, so traverse the map to find preSum <= curSum - s is time expensive [Time Limit Exceeds]

**Code:**

public int minSubArrayLen(int s, int[] nums) {
        
        if (nums.length == 0) return 0;
        
        int sum = 0, left = 0; // the start position of the cur subarray
        
        int min = Integer.MAX_VALUE;
        
        for (int i  = 0; i < nums.length; i++) {
            
            sum += nums[i];
            
            while(sum >= s) {
                
                min = Math.min(min, i-left+1); // update min length
                sum -= nums[left]; // cut the head of cur subarray and check the sum in next loop
                left++; // if there exists a shorter subarray ending at the next node, look from here
            }
            
        }
        
        // return (min != Integer.MAX_VALUE) ? min : 0;
        if (min == Integer.MAX_VALUE) return 0;
        
        return min; 
    }

**238. Product of Array Except Self**

Given an array nums of n integers where n > 1,  return an array output such that output[i] is equal to the product of all the elements of nums except nums[i].

Example:

Input:  [1,2,3,4]

Output: [24,12,8,6]

Note: Please solve it **without division** and in O(n).

Follow up:

Could you solve it with constant space complexity? (The output array does not count as extra space for the purpose of space complexity analysis.)

Method1: O(n)Time, O(n)Space

1- for each node, the answer should be the product of all the nodes on its left and that of those on its right.

2- traverse the array twice, from left to right and then reverse. in each time, use an extra array to store the product of the first i nodes. (use extra array instead of hashMap! much faster and much less space)

3- traverse the array again, get the answer by multiply the left and right product.

tips: division is not effective if the product is 0, there could be at least one 0 in the array. 

**Code:**

     public int[] productExceptSelf(int[] nums) {
        
        if (nums.length < 2) return new int[0];
        
        int[] map = new int[nums.length];
        int[] mapRev = new int[nums.length];
        
        int[] res = new int[nums.length];
        
        int product = 1;
        
        int productRev = 1;
        
        for (int i = 0; i < nums.length; i++) {
            
            product *= nums[i];
            map[i] = product;
            
        }
        
        for (int i = nums.length-1; i >= 0; i--) {
            
            productRev *= nums[i];
            mapRev[i] = productRev;
        }
        
        for (int i = 0; i < nums.length; i++) {
            
            int left = 1;
            int right = 1;
            
            if (i != 0)  left = map[i-1];
            if (i != nums.length-1)  right = mapRev[i+1];
            
            res[i] = left * right;
            
        }
        
        return res;
    }

Method2: O(n)Time, O(1)Space

1- similar to method 1, but just update res[i] in each loop instead of using extra arrays.

**Code:**

public int[] productExceptSelf(int[] nums) {
        
        int n = nums.length;
        
        if (n < 2) return new int[0];
        
        int[] res = new int[n];
        
        res[0] = 1;
        
        for (int i = 1; i < nums.length; i++) { // only need the products till index (length - 2)

            
            res[i] = res[i-1] * nums[i-1]; // res[i] represents the product of the first (i-1) numbers, NOT first i numbers.

        }
        
        int right = 1;
        
        for (int i = n-1; i >= 0; i--) {
            
            res[i] *= right;
            
            right *= nums[i];
        }
        
        return res;
    }

**53. Maximum Subarray**

Given an integer array nums, find the contiguous subarray (containing at least one number) which has the largest sum and return its sum.

Example:

Input: [-2,1,-3,4,-1,2,1,-5,4],

Output: 6

Explanation: [4,-1,2,1] has the largest sum = 6.

Follow up:

If you have figured out the O(n) solution, try coding another solution using the divide and conquer approach, which is more subtle. [see Best Time to Buy and Sell Stock]

**Method:** O(n)Time, O(n)Space

1- use an int to record the max sum subarray ending at the current node.

2- at node i, we check if the max sum subarray ending at (i-1) >= 0, if yes we can simply add the current number to it, and that will be the max subarray ending at i. if it is < 0, node i itself + a negative number must < itself, so we make node i itself the max subarray ending at node i.

3- during the traverse, we keep track of the current max sum.

**Code:**

public int maxSubArray(int[] nums) {
        
        int n = nums.length;
        
        int curSum = nums[0];// no need to have another array to record the max sum ending at current node, only need an int to track that of the previous node.
        
        int max = curSum;
        
        for (int i = 1; i < n; i++) {
            
            curSum = (curSum > 0) ? (curSum + nums[i]) : nums[i];
            
            max = Math.max(max, curSum);
        }
        
        return max;
        
    }

**152. Maximum Product Subarray** [similar to Maximum Sum Subarray]

1- since a negative * a negative is positive, so we need to maintain the minProduct as well as max product ending at the current node i, since the min * node (i+1) could be positive and thus be the max product at (i+1)

2- at each node i, we compare max(i-1)*self, min(i-1)*self, and self, and record the current max and min in extra array at position i.

**Code:**

public int maxProduct(int[] nums) {
        
        int n = nums.length;
        
        int max = nums[0];//previous node
        int min = nums[0];//previous node
        int p = nums[0];//global max
        
        for (int i = 1; i < nums.length; i++) {
            
            int curMax = Math.max(Math.max(nums[i], nums[i]*max), nums[i]*min);
            int curMin = Math.min(Math.min(nums[i], nums[i]*max), nums[i]*min);
            max = curMax;
            min = curMin;****
            p = Math.max(p, max);
        }
        
        return p;
    }

**228. Summary Ranges**

Given a sorted integer array without duplicates, return the summary of its ranges.

Example 1:

Input:  [0,1,2,4,5,7]

Output: ["0->2","4->5","7"]

Explanation: 0,1,2 form a continuous range; 4,5 form a continuous range.

**Method:** Two pointers: O(n)Time, O(1)Space

1- two pointers: the start of a range and the current node i (can get the end of a range from i)

2- keep the count of the current range

3- if not contiguous, add the current range.

4- go beyond the array by one position when traversing, so that we can get the last range.

**Code:**

public List<String> summaryRanges(int[] nums) {
        
        List<String> list = new ArrayList<String>();
        
        if (nums.length == 0) return list;
        
        int start = 0;
        
        for(int i = 1; i <= nums.length; i++) { // <= length: go beyond the array by one to get the last range.
            
            if (i == nums.length) {// when beyond the array, add the last range
                
                if (i-1 == start) list.add("" + nums[start]);
                else list.add(nums[start] + "->" + nums[i-1]);
            }
            
            else if (nums[i] != nums[i-1]+1) {
                
                if (i-1 == start) list.add("" + nums[start]);
                else list.add(nums[start] + "->" + nums[i-1]);
                
                start = i;
            }
        }
        return list;
    }

**163. Missing Ranges**

Given a sorted integer array nums, where the range of elements are in the inclusive range [lower, upper], return its missing ranges.

Example:

Input: nums = [0, 1, 3, 50, 75], lower = 0 and upper = 99

Output: ["2", "4->49", "51->74", "76->99"]

**Method:** Two pointers: O(n)Time, O(1)Space [similar to 228]

1- two pointers l and r to track the far left and far right number of a missing array. 

2- l is the number where a contiguous array is supposed to start with, so we initialize it to lower

3- traverse the array, if current node i equals l, then the next number should be l++ to be contiguous.

4- if node i is greater than l, then there is an array missing. add the missing array to the list. 

5- now the next array should start from the current number, and its next number should be (current number + 1), so we make l = current number + 1

6- like in 228, we go beyond the array by one so that we can get the last missing array in the case that we reach the end of the array before we reach the upper. now the missing array should be l -> upper, NOT l -> current number cuz we r already beyond the array. 

7- if we go beyond the upper before/when we reach the end of array, if there is a missing array, it should also be l -> upper, NOT l -> current number cuz the current number is beyond the upper bound.

8- deal with integer overflow!!! [2147483647] (0, 2147483647)

**Code:**

      public List<String> findMissingRanges(int[] nums, int lower, int upper) {
        
        long left = (long)lower;
        List<String> res = new ArrayList<>();
        
        for (int i = 0; i <= nums.length; i++) {
            
            if (i == nums.length){// beyond the end
                if (left == upper) {
                    res.add("" + upper);
                }
                else if (left < upper) {
                    res.add(left + "->" + upper);
                }
            }
            
            else{
                
                if (left == nums[i]) {
                    left++;
                }
                else if (left < nums[i]){
                    if (left == nums[i]-1){
                        res.add("" + left);
                    } else {
                        res.add(left + "->" + (nums[i]-1));
                    }
                    long right = (long)nums[i];
                    left = right + 1;  // nums[i] = [2147483647]
                }   
            }
        }
        
        return res;
        
    }

**88. Merge Sorted Array**

Given two sorted integer arrays nums1 and nums2, merge nums2 into nums1 as one sorted array.

Note:

The number of elements initialized in nums1 and nums2 are m and n respectively.

You may assume that nums1 has enough space (size that is greater or equal to m + n) to hold additional elements from nums2.

Example:

Input:

nums1 = [1,2,3,0,0,0], m = 3

nums2 = [2,5,6],       n = 3

Output: [1,2,2,3,5,6]


**Method:** O(n)Time, O(1)Space

1- to solve in place, we need to make use of the available space in nums1. at first I was thinking to put the smallest at the end of nums1 and then reverse, but it is possible to collide with bigger elements in nums1 cuz we sort from the smallest and the bigger numbers in nums1 can stay when sorted smaller numbers reach them.

2- if we sort from the biggest number and put them from position (m+n-1) backwards, the sorted part will never collide with elements in nums1. Even if we only move elements in nums2 to nums1 without moving any elements in nums1, since the extra space in nums1 >= n, so the space from (m+n-1) -> m is exactly n, which is just enough to hold all elements in nums2, so it will never collide with the left elements in nums1;

3- if there are elements left in nums1 when all the elements in nums2 are sorted, the entire array is sorted.

4- if if there are elements left in nums2 when all the elements in nums1 are sorted, copy the left elements to nums1.


**Code:**

public void merge(int[] nums1, int m, int[] nums2, int n) {
        
        int i = m-1;
        int j = n-1;
        int k = m+n-1;
        
        while(i >= 0 && j >= 0) {
            
            if(nums1[i] > nums2[j]) {
                
                nums1[k] = nums1[i];
                i--;
            }else {
                
                nums1[k] = nums2[j];
                j--;
            }
            
            k--;
        }
        
        while (j >= 0) {
            
            nums1[k--] = nums2[j--];
        }
           
    }

**75. Sort Colors**

Given an array with n objects colored red, white or blue, sort them in-place so that objects of the same color are adjacent, with the colors in the order red, white and blue.

Here, we will use the integers 0, 1, and 2 to represent the color red, white, and blue respectively.

Note: You are not suppose to use the library's sort function for this problem.

Example:

Input: [2,0,2,1,1,0]

Output: [0,0,1,1,2,2]

Follow up:

A rather straight forward solution is a two-pass algorithm using counting sort.
First, iterate the array counting number of 0's, 1's, and 2's, then overwrite array with total number of 0's, then 1's and followed by 2's.

Could you come up with a one-pass algorithm using only constant space?

**Method1:** Two pass 

1- record the counts of 0, 1, 2 in one pass, and overwrite the array in second pass.

**Method2:** Bubble sort [time expensive]

**Method3:** One pass

1- put all 0 at the front, all 2 at the end

2- break when i > r, NOT i = r

**Code:**

public void sortColors(int[] nums) {
        
        int l = 0;
        int r = nums.length-1;
        
        
        for(int i=0; i<=r; i++){
            if(nums[i] == 0){
                swap(nums, i, l++); // no need to i-- cuz the part before i is sorted already, so nums[i] must be 1 after swapping
            }
            else if(nums[i] == 2){
                swap(nums, i--, r--); // the part after i is not sorted yet, so after swapping need to check current nums[i] again.
            }
        }
    } 
    
    
    public void swap(int[] arr, int p1, int p2) {
        
        if (p1 != p2 && p1 >= 0 && p1 < arr.length && p2 >= 0 && p2 < arr.length) {
            
            int temp = arr[p1];
            arr[p1] = arr[p2];
            arr[p2] = temp;
            
        }
        
    }

**283. Move Zeroes**

Given an array nums, write a function to move all 0's to the end of it while maintaining the relative order of the non-zero elements.

Example:

Input: [0,1,0,3,12]

Output: [1,3,12,0,0]

Note:

You must do this in-place without making a copy of the array.

Minimize the total number of operations.

**Method1: ** 

1- count 0s and overwrite the array

**Method2:**

1- traverse the array, if current node is non-zero, swap with the start(initialized to 0: the position next to the nodes that r in the right position ), then start++. the numbers between start and current non-zero number(if there r any), must be all 0s, cuz all the non-zero numbers before the current number have been placed to the start

**Code:**

public void moveZeroes(int[] nums) {
        
        int start = 0;
        
        for (int i = 0; i < nums.length; i++) {
            
            if(nums[i] != 0) {
                
                int temp = nums[i];
                nums[i] = nums[start];
                nums[start] = temp;
                start++;
            }
        }
        
    }

**376. Wiggle Subsequence**

A sequence of numbers is called a wiggle sequence if the differences between successive numbers strictly alternate between positive and negative. The first difference (if one exists) may be either positive or negative. A sequence with fewer than two elements is trivially a wiggle sequence.

For example, [1,7,4,9,2,5] is a wiggle sequence because the differences (6,-3,5,-7,3) are alternately positive and negative.

Given a sequence of integers, return the length of the longest subsequence that is a wiggle sequence. A subsequence is obtained by deleting some number of elements (eventually, also zero) from the original sequence, leaving the remaining elements in their original order.

Example 1:

Input: [1,7,4,9,2,5]

Output: 6

Explanation: The entire sequence is a wiggle sequence.

Example 2:

Input: [1,17,5,10,13,15,10,5,16,8]

Output: 7

Explanation: There are several subsequences that achieve this length. One is [1,17,10,13,10,16,8].

Example 3:

Input: [1,2,3,4,5,6,7,8,9]

Output: 2

**Method1:** Dynamic Programming O(n^2)Time, O(n)Space

1- two arrays up and down

2- up[i] refers to the length of the longest wiggle subsequence obtained so far considering ith element as the last element of the wiggle subsequence and ending with a rising wiggle.

3- down[i] refers to the length of the longest wiggle subsequence obtained so far considering ith element as the last element of the wiggle subsequence and ending with a falling wiggle

4- up[i] will be updated every time we find a rising wiggle ending with the ith element. Now, to find up[i], we need to consider the maximum out of all the previous wiggle subsequences ending with a falling wiggle i.e. down[j], for every j<i and nums[i]>nums[j]. Similarly, down[i] will be updated.

**Code:**

public class Solution {
    public int wiggleMaxLength(int[] nums) {

        if (nums.length < 2)
            return nums.length;
        int[] up = new int[nums.length];
        int[] down = new int[nums.length];
        for (int i = 1; i < nums.length; i++) {
            for(int j = 0; j < i; j++) {
                if (nums[i] > nums[j]) {
                    up[i] = Math.max(up[i],down[j] + 1);
                } else if (nums[i] < nums[j]) {
                    down[i] = Math.max(down[i],up[j] + 1);
                }
            }
        }
        return 1 + Math.max(down[nums.length - 1], up[nums.length - 1]);
    }
}

**Method2:** Linear Dynamic Programming     O(n)Time, O(n)Space

1- similar to method 1, we have 2 arrays up and down

2- the difference is: in method 1 we go through all the previous nodes at each position, and for each comparison, we only update either up[i] or down[i]; In method 2, we only need to check the data at node i-1, because at each comparison we update both up[i] and down[i]

3- up[i] refers to the length of the longest wiggle subsequence obtained so far ending with a rising wiggle, NOT necessarily ending with i

4- down[i] refers to the length of the longest wiggle subsequence obtained so far ending with a falling wiggle, NOT necessarily ending with i

5- why only compare nums[i] & nums[i-1]? This is equivalent to "the last element of a sequence would also be the last element of **one of its** longest wiggle sequence". for example, {1, 17, 5, 10, 13, 15}, the longest sequences are {1,17,5,10}, {1,17,5,13} {1,17,5,15}. It is intuitive that the statement is valid.

from nums[2] there is only up wiggle, so for each node after nums[2], their up values are all the same -- 1 + "the length of the longest wiggle subsequence obtained so far ending with a falling wiggle", which is (1 + down[2]). but since we maintain the "the length of the longest wiggle subsequence obtained so far ending with a falling/rising wiggle" at each node, so we only need to get this info from node i-1.


**Code**

public int wiggleMaxLength(int[] nums) {
        
        if(nums.length < 2)  return nums.length;
        
        int[] up = new int[nums.length];
        int[] down = new int[nums.length];
        up[0] = 1;
        down[0] = 1;
        
        for (int i = 1; i < nums.length; i++) {
            
            if (nums[i] - nums[i-1] > 0) {
                
                up[i] = down[i-1] + 1;
                down[i] = down[i-1];
            }
            
            else if (nums[i] - nums[i-1] < 0) {
                
                down[i] = up[i-1] + 1;
                up[i] = up[i-1];
            }
            
            else if (nums[i] == nums[i-1]) {
                
                down[i] = down[i-1];
                up[i] = up[i-1];
            }
                
        }
        
        return Math.max(down[nums.length-1], up[nums.length-1]);
        
    }

**Method3:** Space-Optimized Dynamic Programming   O(n)Time, O(1)Space

1- in method 2, for updating elements up[i]up[i] and down[i]down[i], we need only the elements up[i-1]up[i−1] and down[i-1]down[i−1]. Thus, we can save space by not using the whole array, but only the last elements.

**Code:**

public int wiggleMaxLength(int[] nums) {
        if (nums.length < 2)
            return nums.length;
        int down = 1, up = 1;
        for (int i = 1; i < nums.length; i++) {
            if (nums[i] > nums[i - 1])
                up = down + 1;
            else if (nums[i] < nums[i - 1])
                down = up + 1;
        }
        return Math.max(down, up);
    }

** 280. Wiggle Sort **

Given an unsorted array nums, reorder it in-place such that nums[0] <= nums[1] >= nums[2] <= nums[3]....

For example, given nums = [3, 5, 2, 1, 6, 4], one possible answer is [1, 6, 2, 5, 3, 4].

**Method:**  O(n)Time, O(1)Space

1- since nums[0] <= nums[1] >= nums[2] <= nums[3]...., so number at odd position should <= next number, and number at even position should >= next number. if this condition is not valid, swap the two numbers to make it valid.

2- the swapping won't affect the order of nodes in place already, for example {3,4,5}, when we swap 4 and 5, the in-place 3 won't be affected cuz if 3 < next number(4), and current number(5) > next number, then 3 < current number(5).

**Code:**

public static void wiggleSort(int[] nums) {

    for (int i = 0; i < nums.length-1; i++) {

      if (i%2 == 0) { // at odd position

        if (nums[i] > nums[i+1]) swap(nums, i, i+1);
      }

      else if (i%2 == 1) { // at even position

        if (nums[i] < nums[i+1]) swap(nums, i, i+1);
      }
    }

  }

**324. Wiggle Sort II**

Given an unsorted array nums, reorder it such that nums[0] < nums[1] > nums[2] < nums[3]....

Example 1:

Input: nums = [1, 5, 1, 1, 6, 4]

Output: One possible answer is [1, 4, 1, 5, 1, 6].

Example 2:

Input: nums = [1, 3, 2, 2, 3, 1]

Output: One possible answer is [2, 3, 1, 3, 1, 2].

Note:

You may assume all input has valid answer.

Follow Up:

Can you do it in O(n) time and/or in-place with O(1) extra space?

**Method1:** O(n)Time, O(n)Space

1- sort the array and store in an extra array

2- divide the sorted array in half, since all input has valid answer, so we can insert numbers in the smaller side and those in the bigger side one by one alternately to get the answer.

3- to avoid duplicates be next to each other, we can not traverse the sorted array from left to right. for example {4,5,5,6}, left side is {4,5} right side {5,6}, if we start from left, then we get {4,5,5,6} which is not correct (5 is the bigger number of the first pair and the smaller number of the second pair). If we start from right, we get {5,6,4,5} (5 is the smaller number of the first pair and the bigger number of the second pair, so far apart from each other).

**Code:**

public void wiggleSort(int[] nums) {
        
        int[] sorted = nums.clone();
        Arrays.sort(sorted);
        
        int l = (nums.length % 2 == 0) ? nums.length/2-1 : nums.length/2;
        int r = nums.length-1;
        
        for (int i = 0; i < nums.length; i++) {
            
            if(i % 2 == 0) {
                
                nums[i] = sorted[l];
                l--;
            }
            
            else if (i % 2 == 1) {
                
                nums[i] = sorted[r];
                r--;
            }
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
        // loop through all reviews
        for(String review: reviews) {
            String[] words = review.toLowerCase().split(" ");
            
            Set<String> used = new HashSet<>();
            // loop through all words in a review
            for(String word: words) {
                if(map.containsKey(word)
                   && used.add(word)) {// If this set already contains the element, the call leaves the set unchanged and returns false.
                    map.put(word, map.get(word) + 1);
                }
            }
        }
        
        // O(log N)
        PriorityQueue<Map.Entry<String, Integer>> queue = new PriorityQueue<>((a, b) -> a.getValue() - b.getValue()); 
        //     PriorityQueue<Map.Entry<String, Integer>> queue = new PriorityQueue<>(new Comparator<Map.Entry<String, Integer>>() {
        @Override
        public int compare(Map.Entry<String, Integer> a, Map.Entry<String, Integer> b) {
            return a.getValue() - b.getValue();
        }
    });

        // O(N)
        for(Map.Entry entry: map.entrySet()) {
            queue.offer(entry);
            if(queue.size() > topNCompetitors) {
                queue.poll();
            }
        }
        
        // O(N)
        ArrayList<String> r = new ArrayList<>(topNCompetitors);
        for(int i=topNCompetitors-1; i>=0 && !queue.isEmpty(); i--) {
            Map.Entry<String, Integer> entry = queue.poll();
            r.set(i, entry.getKey());
        }
        
        return r;
    }
}

**867. Transpose Matrix** Easy

Given a matrix A, return the transpose of A.

The transpose of a matrix is the matrix flipped over it's main diagonal, switching the row and column indices of the matrix.

Example 1:

Input: [[1,2,3],[4,5,6],[7,8,9]]
Output: [[1,4,7],[2,5,8],[3,6,9]]
Example 2:

Input: [[1,2,3],[4,5,6]]
Output: [[1,4],[2,5],[3,6]]

**Code:**

    public int[][] transpose(int[][] A) {

        int R = A.length;
        int C = A[0].length;
        int[][] res = new int[C][R];
        
        for (int i = 0; i < R; i++){// within the bounds of A but not necessarily res
            for (int j = 0; j < C; j++){
                res[j][i] = A[i][j]; // not res[i][j]!!! in case it's not a square
                
            }
        }
        return res;
    }

**48. Rotate Image** Medium

You are given an n x n 2D matrix representing an image.

Rotate the image by 90 degrees (clockwise).

Note:

You have to rotate the image in-place, which means you have to modify the input 2D matrix directly. DO NOT allocate another 2D matrix and do the rotation.

Example 1:

Given input matrix = 
[
  [1,2,3],
  [4,5,6],
  [7,8,9]
],

rotate the input matrix in-place such that it becomes:
[
  [7,4,1],
  [8,5,2],
  [9,6,3]
]

**Approach:** O(n) - O(1)

1- transpose the matrix in 
2- reverse each row


**Code: **

class Solution {

    public void rotate(int[][] matrix) {
        
       int len = matrix.length;
        // transpose
        for (int i = 0; i < len; i++){
            for (int j = i; j < len; j++){
                
                int temp = matrix[i][j];
                matrix[i][j]= matrix[j][i];
                matrix[j][i] = temp;
            }
        }
        
        // reverse each row
        for (int i = 0; i < len; i++){
            reverse(matrix[i]);
        }
        
    }
    
    public void reverse(int[] arr){
        
        int i = 0;
        int j = arr.length-1;
        
        while (i < j){
            int temp = arr[i];
            arr[i] = arr[j];
            arr[j] = temp;
            i++;
            j--;
        }
    }
}

**31. Next Permutation** Medium

Implement next permutation, which rearranges numbers into the lexicographically next greater permutation of numbers.

If such arrangement is not possible, it must rearrange it as the lowest possible order (ie, sorted in ascending order).

The replacement must be in-place and use only constant extra memory.

Here are some examples. Inputs are in the left-hand column and its corresponding outputs are in the right-hand column.

1,2,3 → 1,3,2
3,2,1 → 1,2,3
1,1,5 → 1,5,1

**Code:**

class Solution {
    
    // [1,2,5,8,7,6,4]
    // find the first ascending pair from the end of array: 5,8
    // find the smallest number that is larger than 5 from the end of array
    // since the part on the right of 8 is descending, so that number is 
    // the first number that is larger than 5 from the end of array: 6
    // swap 5 and 6 : [1,2,6,8,7,5,4]
    // reverse the part on the right of 8 to make it descending: [1,2,5,4,6,7,8]
    public void nextPermutation(int[] nums) {
        int n = nums.length;
        int i = n -2;
        
        while (i >= 0 && nums[i] >= nums[i+1]) {// descending
            i--;
        }
        // found ascending pair
        if (i >= 0) { // for [3,2,1] -> i = -1 cuz no ascending pair
            
            int j = n-1;
            while (j > i && nums[i] >= nums[j]){
                j--;
            }
            int temp = nums[i];
            nums[i]= nums[j];
            nums[j] = temp; // [1,2,6,8,7,5,4]
            
        }
        int l = i+1;
        int r = n-1;
        
        while (l < r) { // reversed: [1,2,5,4,6,7,8]
            int temp = nums[l];
            nums[l]= nums[r];
            nums[r] = temp;
            l++;
            r--;
        }
        
    }
}

**621. Task Scheduler** Medium

Given a char array representing tasks CPU need to do. It contains capital letters A to Z where different letters represent different tasks. Tasks could be done without original order. Each task could be done in one interval. For each interval, CPU could finish one task or just be idle.

However, there is a non-negative cooling interval n that means between two same tasks, there must be at least n intervals that CPU are doing different tasks or just be idle.

You need to return the least number of intervals the CPU will take to finish all the given tasks.

Example1:

Input: tasks = ["A","A","A","B","B","B"], n = 2
Output: 8
Explanation: A -> B -> idle -> A -> B -> idle -> A -> B.
There is at least 2 units of time between any two same tasks.

Example2:
Input: tasks = ["A","A","A","A","A","A","B","C","D","E","F","G"], n = 2
Output: 16
Explanation: 
One possible solution is
A -> B -> C -> A -> D -> E -> A -> F -> G -> A -> idle -> idle -> A -> idle -> idle -> A
 

Constraints:

The number of tasks is in the range [1, 10000].
The integer n is in the range [0, 100].

**Approach1:**  O(n + maxFreq*26) - O(1)

- traverse the int[26] for each group to find the number of idles needed

**Code:**

class Solution {
    // [A,A,A,A,B,B,C,C,D] n=2
    // A,B,C
    // A,B,C
    // A,D,0
    // A
    // max freq is k=4, so we have k-1 group that may contain 0(idle), because the last group contain no idle
    // in each group, there are n+1 slots, and we try to fill the slots with unique tasks, if fail, fill with idle
    
    public int leastInterval(char[] tasks, int n) {
        int[] map = new int[26];
        
        for (char ch : tasks){
            map[ch-'A']++;
        }
        Arrays.sort(map); // [0,0,...1,2,2,3];
        int max = map[25];  
        int sum = Arrays.stream(map).sum(); // total number of tasks
        int idles = 0; // number of idles
        int count = 0; // number of groups we have finished building (total should be max-1)
        
        while (count < max - 1){ // only max-1 groups may contain idle
            int i = 25;
            int slots = 0;
            // traverse from the end
            while(i >= 0 && slots < n+1) { // each group has n+1 slots
                if (map[i] > 0){
                    map[i]--;
                    slots++;
                }
                i--;
            }
            if (slots < n+1){ // there r more slots to fill
                idles += n+1-slots;
            }
            count++; // done with one group
        }
        return sum + idles;
    }
}

**Approach2:** 

- traverse the int[26] only once to get the total number of idle needed

**Code:**

class Solution {
    // [A,A,A,A,B,B,C,C] n=2
    // A,|B,C|
    // A,|B,C|
    // A,|B,0|
    // A, B
    // max freq is k=4, so we have k-1 group that may contain 0(idle), because the last group contain no idle
    // in each group, there are n slots(excluding A), and we try to fill the slots with unique tasks, if fail, fill with idle
    
    public int leastInterval(char[] tasks, int n) {
        int[] map = new int[26];
        
        for (char c : tasks){
            map[c-'A']++;
        }
        Arrays.sort(map); // [0,0,...1,2,2,3];
        int max = map[25]-1;  
        int sum = Arrays.stream(map).sum(); // total number of tasks
        int space = max * n;
        
        for (int i = 24; i >= 0 && map[i] > 0; i--){
            space -= Math.min(max, map[i]); // if more than one char is of maxFreq, the part beyond space doesn't count
        }
        
        return space > 0 ? space + sum : sum; 
        // space could < 0: AAAABBBCCDDFFG
        // A,|B,C
        // A,|B,C
        // A,|B,D
        // A,|D,F
        // F,G
    }
}

**349. Intersection of Two Arrays** Easy

Given two arrays, write a function to compute their intersection.

Example 1:

Input: nums1 = [1,2,2,1], nums2 = [2,2]
Output: [2]

Example 2:

Input: nums1 = [4,9,5], nums2 = [9,4,9,8,4]
Output: [9,4]
Note:

Each element in the result must be unique.
The result can be in any order.

**Approach1:** Sorting  O(nlogn + mlgm) - O(1)  Time Complexity O(n) if the array are already sorted

**Code:**

    public int[] intersection(int[] nums1, int[] nums2) {

            public int[] intersection(int[] nums1, int[] nums2) {
        if (nums1.length == 0 || nums2.length == 0) return new int[0];
        
        Arrays.sort(nums1);
        Arrays.sort(nums2);
        
        List<Integer> list = new ArrayList<>();
        int i = 0, j = 0;
        
        while (i < nums1.length && j < nums2.length){
            if (nums1[i] == nums2[j]){
                if (!list.contains(nums1[i])){
                    list.add(nums1[i]);
                }
                i++;
                j++;
            }
            else if(nums1[i] < nums2[j]){
                i++;
            }
            else j++;
        }

        int[] res = new int[list.size()]; // can use nums1 to store result. see next problem
        for (int x = 0; x < res.length; x++) {
            res[x] = list.get(x);           
        }
        return res;
    }


**Approach2:** One Set O(m+n) - O(Math.Min(m,n)) 
- have a set for one array to store digits it has
- traverse the other array, if digit is contained in the set, add to the res list
- remember to remove the digit from the set when we find it in the second array to avoid duplicates in res list

**350. Intersection of Two Arrays II**

Given two arrays, write a function to compute their intersection.

Example 1:

Input: nums1 = [1,2,2,1], nums2 = [2,2]
Output: [2,2]

Example 2:

Input: nums1 = [4,9,5], nums2 = [9,4,9,8,4]
Output: [4,9]
Note:

Each element in the result should appear as many times as it shows in both arrays.
The result can be in any order.

Follow up:

What if the given array is already sorted? How would you optimize your algorithm? (approach2: O(m+n) if sorted - O(1))

What if nums1's size is small compared to nums2's size? Which algorithm is better? (approach1 cuz we save memory by use a hashmap for only the smaller array)

What if elements of nums2 are stored on disk, and the memory is limited such that you cannot load all elements into the memory at once:

- If nums1 fits into the memory, we can use Approach 1 to collect counts for nums1 into a hash map. Then, we can sequentially load and process nums2.

- If neither of the arrays fit into the memory, we can apply some partial processing strategies:

     - Split the numeric range into subranges that fits into the memory. Modify Approach 1 to collect counts 
       only within a given subrange, and call the method multiple times (for each subrange).

     - Use an external sort for both arrays. Modify Approach 2 to load and process arrays sequentially.


**Approach1:** HashMap  O(m+n) - O(min(m+n))

For the previous problem, we used a hash set to achieve a linear time complexity. Here, we need to use a hash map to track the count for each number.

We collect numbers and their counts from one of the arrays into a hash map. Then, we iterate along the second array, and check if the number exists in the hash map and its count is positive. If so - add the number to the result and decrease its count in the hash map.

It's a good idea to check array sizes and use a hash map for the smaller array. It will reduce memory usage when one of the arrays is very large.

Algorithm

If nums1 is larger than nums2, swap the arrays.

For each element in nums1:

Add it to the hash map m.

Increment the count if the element is already there.
Initialize the insertion pointer (k) with zero.

Iterate along nums2:

If the current number is in the hash map and count is positive:

Copy the number into nums1[k], and increment k.

Decrement the count in the hash map.

Return first k elements of nums1.

For our solutions here, we use one of the arrays to store the result. As we find common numbers, we copy them to the first array starting from the beginning. 

**Code:**

public int[] intersect(int[] nums1, int[] nums2) {

    if (nums1.length > nums2.length) {
        return intersect(nums2, nums1);
    }
    HashMap<Integer, Integer> m = new HashMap<>();
    for (int n : nums1) {
        m.put(n, m.getOrDefault(n, 0) + 1);
    }
    int k = 0;
    for (int n : nums2) {
        int cnt = m.getOrDefault(n, 0);
        if (cnt > 0) {
            nums1[k++] = n;
            m.put(n, cnt - 1);
        }
    }
    return Arrays.copyOfRange(nums1, 0, k);
}

**Approach2:** Sorting (faster)   O(nlogn+mlogm) - O(1)

same as the previous problem. one way to optimize memory complexity is to use nums1 to store result.

**Code:**

public int[] intersect(int[] nums1, int[] nums2) {

    Arrays.sort(nums1);
    Arrays.sort(nums2);
    int i = 0, j = 0, k = 0;
    while (i < nums1.length && j < nums2.length) {
        if (nums1[i] < nums2[j]) {
            ++i;
        } else if (nums1[i] > nums2[j]) {
            ++j;
        } else {
            nums1[k++] = nums1[i++];
            ++j;
        }
    }
    return Arrays.copyOfRange(nums1, 0, k);
}


**300. Longest Increasing Subsequence** Medium

Given an unsorted array of integers, find the length of longest increasing subsequence.

Example:

Input: [10,9,2,5,3,7,101,18]
Output: 4 
Explanation: The longest increasing subsequence is [2,3,7,101], therefore the length is 4. 

Note:

There may be more than one LIS combination, it is only necessary for you to return the length.
Your algorithm should run in O(n2) complexity.

Follow up: Could you improve it to O(n log n) time complexity?

**Approach1:** DP . O(n^2)

1- use an array to store the length of the longest subsequence ending at each position

2- return the max number of the array

3- cannot use linear DP like we do with 376. Wiggle Subsequence, cuz one if the longest wiggles must start with the first element, but a LIS can not include the first element

**Code:**

public int lengthOfLIS(int[] nums) {
        
        if (nums == null || nums.length == 0) return 0;
        // the length of the longest subsequence ending at each position
        int[] dp = new int[nums.length];
        dp[0] = 1;
        int max = 1;
        // subsequence ending at i 
        // [4,10,4,3,8,9]
        for (int i = 1; i < nums.length; i++) {
            int maxVal = 0;
            // subsequence ending at each position prior to i
            for (int j = 0; j < i; j++) {
                
                // if nums[i] < nums[j], then nums[i] can't be the end of an ascending sequence
                if (nums[i] > nums[j]){
                        maxVal = Math.max(maxVal, dp[j]);
                }
            }
            // find the longest previous subsequence and plus 1
            dp[i] = maxVal + 1; 
            max = Math.max(max, dp[i]);
        }
        
        return max;
    }
