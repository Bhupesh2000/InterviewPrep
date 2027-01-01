/*
https://leetcode.com/problems/minimum-cost-to-hire-k-workers/description/
Assignment 8 Q14

There are n workers. You are given two integer arrays quality and wage where quality[i] is the quality of the ith worker and wage[i] is the minimum wage expectation for the ith worker.
We want to hire exactly k workers to form a paid group. To hire a group of k workers, we must pay them according to the following rules:
Every worker in the paid group must be paid at least their minimum wage expectation.
In the group, each worker's pay must be directly proportional to their quality. This means if a worker’s quality is double that of another worker in the group, then they must be paid twice as much as the other worker.
Given the integer k, return the least amount of money needed to form a paid group satisfying the above conditions. Answers within 10-5 of the actual answer will be accepted.

Example 1:
Input: quality = [10,20,5], wage = [70,50,30], k = 2
Output: 105.00000
Explanation: We pay 70 to 0th worker and 35 to 2nd worker.
Example 2:
Input: quality = [3,1,10,10,1], wage = [4,8,2,2,7], k = 3
Output: 30.66667
Explanation: We pay 4 to 0th worker, 13.33333 to 2nd and 3rd workers separately.

Constraints:
n == quality.length == wage.length
1 <= k <= n <= 10^4
1 <= quality[i], wage[i] <= 10^4
*/

Approach 1 - Brute force
Try every group of k workers with hire/skip recursion, work out its cost, and keep the minimum.

double solve(vector<int>& quality, vector<int>& wage, int i, int k,
             int sumQ, double maxRatio) {
    if (k == 0) return sumQ * maxRatio;
    if (i == quality.size()) return DBL_MAX;               // not enough workers

    double skip = solve(quality, wage, i + 1, k, sumQ, maxRatio);
    double hire = solve(quality, wage, i + 1, k - 1, sumQ + quality[i],
                        max(maxRatio, (double)wage[i] / quality[i]));
    return min(skip, hire);
}

double mincostToHireWorkers(vector<int>& quality, vector<int>& wage, int k) {
    return solve(quality, wage, 0, k, 0, 0.0);
}

Time: O(2ⁿ), since each worker is hired or skipped
Space: O(n) for the recursion

--------------------------------------------------------------------------------------------------------------------------------------------

Approach 2

The cost is rate × (sum of qualities). The brute force picks the group first and then finds its rate. Here we do the reverse: pick the rate first, then find the cheapest group for it.

Which rates should you try?

The best rate is always the largest ratio in the group, so it must be some worker's ratio. That leaves only n rates to try.

For one fixed rate
Who accepts it? Worker j gets rate × quality[j], which must be at least wage[j]. That means ratio[j] <= rate.
Who should you hire? The rate is now fixed, so the only way to lower the cost is to lower the sum of qualities. Pick the k workers with the smallest quality among those who accept.
If fewer than k accept, skip this rate.

double mincostToHireWorkers(vector<int>& quality, vector<int>& wage, int k) {
    int n = quality.size();
    double ans = DBL_MAX;

    for (int i = 0; i < n; i++) {
        double rate = (double)wage[i] / quality[i];      // fix the rate

        vector<int> accepted;
        for (int j = 0; j < n; j++)
            if ((double)wage[j] / quality[j] <= rate)
                accepted.push_back(quality[j]);

        if (accepted.size() < k) continue;
        sort(accepted.begin(), accepted.end());

        int sumQ = 0;
        for (int j = 0; j < k; j++) sumQ += accepted[j]; // k smallest
        ans = min(ans, sumQ * rate);
    }
    return ans;
}

Time: n rates × O(n log n) for sorting = O(n² log n)
Space: O(n)

--------------------------------------------------------------------------------------------------------------------------------------------

Approach 3
class Solution {
public:
    double mincostToHireWorkers(vector<int>& quality, vector<int>& wage, int k) {
        int n = quality.size();
        vector<pair<double, int>> workers;
        for(int i = 0; i < n; i++){
            double ratio = (double)wage[i] / quality[i];
            workers.push_back({ratio, quality[i]});
        }

        sort(workers.begin(), workers.end());

        double minCost = 1e20;
        int qualitySum = 0;
        priority_queue<int> pq;
        for(auto& [ratio, q] : workers){
            pq.push(q);
            qualitySum += q;
            if(pq.size() > k){
                qualitySum -= pq.top();
                pq.pop();
            }
            if(pq.size() == k){
                double cost = qualitySum * ratio;
                minCost = min(minCost, cost);
            }
        }
        return minCost;
    }

};