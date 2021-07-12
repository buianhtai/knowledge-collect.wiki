Let’s consider,  You as a boss and attending meetings is a part of your daily routine, now you want to attend a maximum number of meetings with above-given start and end time. 

How would you approach this problem?
Reasonably, You will choose the meetings so that the completion time of the current meeting does not clash with the starting time of the next meeting scheduled.

The greedy approach is also the same as yours. It suggests choosing the next job such that its completion time is shortest among the remaining jobs and the start time is greater than or equal to the preceding job’s finish time.

To accomplish this:

Sort the jobs by their completion time so that the next job is always the shortest completion time
From the sorted array, pick the first job and print it.
Again, Select a job and print it if the start time of this job is greater than or equal to the finish time of the previously selected job.
Furthermore, Complete the remaining actions in the sorted array by repeating step three until and unless all jobs are processed.
C++ Implementation of the above Approach
```c++
#include <bits/stdc++.h>
using namespace std;
 
// Program to print a maximum set of jobs that can be processed by a single processor, one at a time.
//  Total number of jobs given - n
//  Array containing the start time - s [ ] 
//  Array containing the  finish time - f [ ] 

void printMaxJobs( int s[ ], int f[ ], int n )
{
    int i, j;
 
    // The first activity always gets selected
    i = 0;
    cout <<" "<< i;
 
    // Consider rest of the activities
    for (j = 1; j < n; j++)
    {
      // If this job has start time greater than or
      // equal to the finish time of previously selected
      // job, then select it
      if (s[j] >= f[i])
      {
          cout <<" " << j;
          i = j;
      }
    }
}
 
// driver program 
int main()
{
    int s[] =  { 10, 12, 15, 25 };
    int f[] =  { 15, 25, 25, 35};
    int n = sizeof(s)/sizeof(s[0]);
    printMaxJobs(s, f, n);
    return 0;
}
```
Output
0 2 3 
Now let’s continue to see the second variation of this problem

Standard Version 
In this case, the profit associated with different jobs is different. Therefore, it is possible that a schedule with fewer jobs can have more profit than a schedule with more jobs. 

Approach 1 (Brute Force Approach)

In this, we will use recursion to reduce the big problem into several smaller subproblems.
The idea is to create an array of ‘Jobs’ of size N, where each entry of Jobs will have three elements: start time of the job, end time of the job and profit associated with the job.
After that, we’ll sort the Jobs array in increasing order of finish time.
Now, Call a maxProfitHelper function that returns us the maximum profit obtained by performing the jobs. 
The algorithm for maxProfitHelper will be as follows:
maxProfitHelper(Jobs, current),  (where ‘Jobs’ is the sorted array of jobs, ‘current’ is the index of the current job of the Jobs array): 
If current == 0:  return jobs[0].profit
Now, return the maximum of two profits:
Maximum profit by excluding the current job.
Maximum profit by including the current job.



 6. In calculating profit by including the current job, the idea is to find the latest job before the current job from the sorted Jobs array. It does not conflict with Jobs[ current ] using another helper function, nonConflicingJob(). Suppose the index of that job comes out to be i, then recursively call for maxProfitHelper(Jobs, i). 

This way, the total profit becomes profit from the recursive call + Jobs[ current].profit.

Time Complexity
We are sorting the Jobs array that takes O(NlogN) time in the worst case. For each Job, we have two choices, either to include it or not(Refer fig.1). This leads to time complexity of 2^N plus; at each step, we find the non-conflicting job, which takes O(N) time in the worst case. So, the overall time complexity becomes O(NlogN) + O(N)O( 2^N) or O(N(2^N)).

Space Complexity
We created a Job array of size N, which takes O(N) space in the worst case. Also, we are using recursion. So O(N) space will be taken by a recursion stack. Thus, the final space complexity is O(2*N) or O(N).

Let’s have a look at the Implementation of the Above Approach:
```java
import java.util.Arrays;
import java.util.Comparator;

class job{
    int startTime;
    int endTime;
    int jobProfit;

    public job(int val){
        this.startTime = val;
        this.endTime = val;
        this.jobProfit = val;
    }

}

public class Solution{
    
    // Function to find the latest non conflicting job.
    public static int nonConflictingJob(job[] jobs, int i)
    {
        for (int j = i - 1; j >= 0; j--)
        {
            if (jobs[j].endTime <= jobs[i].startTime)
            {
                return j;
            }
        }

        return -1;
    }

    public static long maxProfitHelper(job[] jobs, int current)
    {
    
        if (current == 0){
            return jobs[0].jobProfit;
        }
    
        // First finding the profit by excluding the current job.
        long excProfit = maxProfitHelper(jobs, current - 1);
    
        // Then, finding the profit by including the current job.
        long incProfit = jobs[current].jobProfit;
    
        // Finding the index of closest non conflicting job with current job.
        int index = nonConflictingJob(jobs, current);
    
        // If the index is not equal to -1, recursively calling for that job.
        if (index != -1){
            incProfit += maxProfitHelper(jobs, index);
        }
    
        return Math.max(incProfit, excProfit);
    }
    

    public static long findMaxProfit(int[] start, int[] end, int[] profit){
    
        int n = start.length;
    
        // Creating jobs array of size N.
        job[] jobs = new job[n];

        for (int i = 0; i < n; i++){   
            job temp =  new job(0);
            temp.startTime = start[i];
            temp.endTime = end[i]; 
            temp.jobProfit = profit[i];
            jobs[i] = temp;
        }

        Arrays.sort(jobs, new Comparator<job>() {    
            @Override
            public int compare(job a, job b) {
                return a.endTime - b.endTime; 
            }               
        });

    
        long maxProfit = maxProfitHelper(jobs, n - 1);
    
        return maxProfit;
    }
}
```
Approach 2 (Recursive Memoisation):
In this approach, we will apply the memoisation technique, which is a way of dynamic programming implementation. Because if we analyse carefully, we can infer that we are solving the same subproblems multiple times, also known as overlapping sub-problems.

To eliminate overlapping sub-problem calculation, we will use memoisation by storing answers for each recursive state. Memoisation can be eliminated by storing the value obtained from a particular recursive call in a 1d array, called the LookUp array. 

LookUp[i] stores the maximum profit obtained by performing jobs till ith index.

Here we are not going into a detailed description of how memoisation or dynamic programming works to get more insights; refer to Dynamic Programming and Algorithms.

Algorithm: 

An array named lookUp of size N is created.
Recursive Function: maxProfitHelper( Jobs, current, lookUp ), where ‘Jobs’ is the sorted array of jobs, ‘current’ is the index of the current job of the Jobs array. The initial call of this function will have current = N-1 as an argument.
Base condition => current =  0 , return Jobs[0].profit
If the value at lookUp[current] is not -1, use this value, that is, return it.
There will be two cases:
Exclude the current job: In this case, we will not perform the current job and recursively call for maxProfitHelper( Jobs, current-1, lookUp).
Include the current job: In this case, we will find the latest non-conflicting job before the Job[current] using another helper function, nonConflictingJob(). And recursively call for maxProfitHelper(Jobs, inx, lookUp) where inx is the index of non-conflicting job. The total profit, in this case, becomes profit from recursive call + Jobs[current].profit.
The answer for this recursive function will be the maximum of the two profits.
Update the maximum profit value in lookUp[current] for further use.
Time Complexity
O(N*N) per test case, where N is the number of jobs.

Explanation:
In the worst case, we are sorting the Jobs array, which takes O(NlogN) time, then filling the lookup table of size N, which takes O(N) time, and at every step, we are calling nonConflictingJob() which again takes O(N) time to find the latest non-conflicting job. So Overall time complexity becomes O(NN)+ O(NlogN) or O(NN).

Space Complexity
O(N) per test case, where N is the number of jobs.

Explanation:
We are creating a job array and a lookup array of size N, which takes O(N) space in the worst case. In addition, we are using recursion, so O(N) space will be taken by the recursion stack O(N). Thus, the overall complexity becomes O(N) + O(N) + O(N) = O(3*N) or O(N).

Java implementation of above Algorithm
```java
import java.util.Arrays;
import java.util.Comparator;

class job{
    int startTime;
    int endTime;
    int jobProfit;

    public job(int val){
        this.startTime = val;
        this.endTime = val;
        this.jobProfit = val;
    }

}

public class Solution{

    // Function to find the latest non conflicting job.
    public static int nonConflictingJob(job[] jobs, int i){
        for (int j = i - 1; j >= 0; j--){
            if (jobs[j].endTime <= jobs[i].startTime)
            {
                return j;
            }
        }

        return -1;
    }

    public static long maxProfitHelper(job[] jobs, long[] lookUp, int current){

        if (current == 0){
            return jobs[0].jobProfit;
        }

        // If the answer already exists.
        if (lookUp[current] != -1)
        {
            return lookUp[current];
        }

        // First finding the profit by excluding the current job.
        long excProfit = maxProfitHelper(jobs, lookUp, current - 1);

        // Then, finding the profit by including the current job.
        long incProfit = jobs[current].jobProfit;

        // Finding the index of closest non conflicting job to current job.
        int index = nonConflictingJob(jobs, current);

        // If the index is not equal to -1, recursively calling for that job.
        if (index != -1){
            incProfit += maxProfitHelper(jobs, lookUp, index);
        }

        // Storing the answer for further use.
        lookUp[current] = Math.max(incProfit, excProfit);

        return lookUp[current];
    }

    public static long findMaxProfit(int[] start, int[] end, int[] profit){

        int n = start.length;

        // Creating jobs array of size N.
        job[] jobs = new job[n];

        for (int i = 0; i < n; i++){   
            job temp =  new job(0);
            temp.startTime = start[i];
            temp.endTime = end[i]; 
            temp.jobProfit = profit[i];
            jobs[i] = temp;
        }

        Arrays.sort(jobs, new Comparator<job>() {    
            @Override
            public int compare(job a, job b) {
                return a.endTime - b.endTime; 
            }               
        });

        // Creating a lookUp array of size N.
        long[] lookUp = new long[n];
        for(int i = 0; i < n; i++){
            lookUp[i] = -1;
        }

        long maxProfit = maxProfitHelper(jobs, lookUp, n - 1);

        return maxProfit;
    }

}```
Approach 3 (Bottom-Up DP)
This strategy is built on the assumption that the maximum profit attainable up to the ith index is unchanged by the jobs that follow it. As a result, we’ll store the maximum profit from tasks up to that index in an array called DP array for each index. Thus, for each index, there will be two situations:

Include the current job: In this case, we will iterate over all jobs from i-1 to 0 and find the first non-conflicting job with our current job, i. The total profit, in this case, becomes profit from that conflicting job + profit from the ith job.
Exclude the current job: In this case, our maximum profit is the answer of (i-1)th job.
The maximum profit of ith job becomes the maximum of the two cases.
Algorithm: 

Take a DP array of size ‘N’ and initialize all its values with 0.
DP[0] = 1
For every index ‘i’ of the Jobs array
Iterate over the indices for all ‘j’ such that i-1 >= j >= 0,  and if the job at index j is non conflicting with job at index i, DP[i] = max(DP[i], Job[i].profit +DP[j]). And then break the loop.
At the end of the above iteration, DP[i] = max(DP[i], DP[i-1]). DP[i-1] is the maximum profit by excluding the current job.
Return the value of DP[N-1], that is, the maximum profit till the last job.
Time Complexity
In the worst case, we are sorting the jobs array of size N, which takes O(NlogN) time, then filling the DP array of size N, which takes O(N) time. And for filling each DP[i], we are taking O(N) time to find the non-conflicting job. So, the overall time complexity becomes O(NN) + O(NlogN) = O(NN).

Space Complexity
We create a job array of size N and a DP array of size N in the worst case. So, the overall space complexity becomes O(N)

Let’s look at the implementation of the above approach
```java
import java.util.Arrays;
import java.util.Comparator;

class job{
    int startTime;
    int endTime;
    int jobProfit;

    public job(int val){
        this.startTime = val;
        this.endTime = val;
        this.jobProfit = val;
    }

}

public class Solution{

    // Function to find the latest non conflicting job.
    public static int nonConflictingJob(job[] jobs, int i){
        for (int j = i - 1; j >= 0; j--){
            if (jobs[j].endTime <= jobs[i].startTime){
                return j;
            }
        }

        return -1;
    }

    public static long findMaxProfit(int[] start, int[] end, int[] profit){

        int n = start.length;

        // Creating jobs array of size N.
        job[] jobs = new job[n];

        for (int i = 0; i < n; i++){   
            job temp =  new job(0);
            temp.startTime = start[i];
            temp.endTime = end[i]; 
            temp.jobProfit = profit[i];
            jobs[i] = temp;
        }

        Arrays.sort(jobs, new Comparator<job>() {    
            @Override
            public int compare(job a, job b) {
                return a.endTime - b.endTime; 
            }               
        });

        // Creating a dp array of size N.
        long[] dp = new long[n];

        dp[0] = jobs[0].jobProfit;

        for (int i = 1; i < n; i++)
        {
            // First calculating the profit by excluding the current job.
            long excProfit = dp[i - 1];

            // Then, calculating the profit by including the current job.
            long incProfit = jobs[i].jobProfit;

            // Finding the index of non conflicting job.
            int index = nonConflictingJob(jobs, i);

            // If the index is not equal to -1, adding the profit of that job.
            if (index != -1){
                incProfit += dp[index];
            }

            // Updating the dp array.
            dp[i] = Math.max(incProfit, excProfit);
        }

        return dp[n - 1];
    }

}```
Approach 4 (Using Binary Search)
This method is the optimisation of the previous approach. Using binary search as the jobs are sorted in increasing order of finish time will make it more optimal. We are using binary search to find the latest non-conflicting job before the current job.

Time Complexity
In the worst case, we are sorting the Jobs array of size N, which takes O(NlogN) time, then filling the DP table of size N, which takes O(N) time. But now, for filling each DP[i], we are taking O(logN) time to find a non-conflicting job. So, the overall complexity becomes O(NlogN).

Space Complexity
We create a job array of size N and a DP array of size N in the worst case. So, the space complexity is O(N).
```java
import java.util.Arrays;
import java.util.Comparator;

class job{
    int startTime;
    int endTime;
    int jobProfit;

    public job(int val){
        this.startTime = val;
        this.endTime = val;
        this.jobProfit = val;
    }

}

public class Solution{

    // Function to find the latest non conflicting job.
    public static int nonConflictingJob(job[] jobs, int i)
    {
        int s = 0;
        int e = i - 1;
        int ans = -1;

        while (s <= e)
        {
            int mid = (s + e) / 2;

            if (jobs[mid].endTime <= jobs[i].startTime)
            {
                ans = mid;
                s = mid + 1;
            }
            else
            {
                e = mid - 1;
            }
        }

        return ans;
    }

    public static long findMaxProfit(int[] start, int[] end, int[] profit){

        int n = start.length;

        // Creating jobs array of size N.
        job[] jobs = new job[n];

        for (int i = 0; i < n; i++){   
            job temp =  new job(0);
            temp.startTime = start[i];
            temp.endTime = end[i]; 
            temp.jobProfit = profit[i];
            jobs[i] = temp;
        }

        Arrays.sort(jobs, new Comparator<job>() {    
            @Override
            public int compare(job a, job b) {
                return a.endTime - b.endTime; 
            }               
        });

        // Creating a dp array of size N.
        long[] dp = new long[n];

        dp[0] = jobs[0].jobProfit;

        for (int i = 1; i < n; i++)
        {
            // First calculating the profit by excluding the current job.
            long excProfit = dp[i - 1];

            // Then, calculating the profit by including the current job.
            long incProfit = jobs[i].jobProfit;

            // Finding the index of non conflicting job.
            int index = nonConflictingJob(jobs, i);

            // If the index is not equal to -1, adding the profit of that job.
            if (index != -1){
                incProfit += dp[index];
            }

            // Updating the dp array.
            dp[i] = Math.max(incProfit, excProfit);
        }

        return dp[n - 1];
    }
}```

If you have crammed all the approaches, then you must attempt a real problem Weighted Job Scheduling available on CodeStudio designed for students to provide loads of practice problems, interview experiences, blogs, and everything they need to crack technical interviews of their dream company.

Frequently Asked Questions
What is the weighted interval scheduling problem?
Weighted Job Scheduling is a problem in which you have to estimate the maximum profit you can make given specific jobs, their start and end times, and the profit you make when you accomplish the job, given that no two jobs can be completed concurrently.

Which algorithm is most suitable for weighted task scheduling?
Dynamic Programming is the best algorithm to solve task scheduling problems.

Is task scheduling dynamic programming?
Dynamic programming algorithm is a procedure used for solving a problem. Dynamic programming is a reliable approach for real-time task scheduling in a heterogeneous multiprocessor platform with task duplication.

What is the time complexity of the job scheduling algorithm using memoisation?
O(N*N) is the time complexity of the job scheduling algorithm using memoisation.

Where is the task scheduling algorithm used?
CPU uses task scheduling to improve its efficiency. CPU scheduling determines which process will own a CPU for execution while another process is on hold.

Key Takeaways
In this article, we addressed the problem of job scheduling when profits are involved. We have observed that the greedy strategy fits the simple version, which holds the same profit for all jobs. It is also known as the activity selection problem.

But, in the case of varying profit, four approaches were discussed along with their respective time and space complexity.

Finally, dynamic programming methodology was used to determine the optimal solution. 

If you’re a beginner and having trouble grasping the dynamic programming concept, don’t worry; you can refer to  Roadmap For Beginners To Master Dynamic Programming to understand concepts thoroughly.

By Vaishnavi Pandey

