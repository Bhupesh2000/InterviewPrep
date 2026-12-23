/*
Given an array arr and a number k. One can apply a swap operation on the array any number of times, i.e choose any two index i and j (i < j) and swap arr[i] , arr[j] . Find the minimum number of swaps required to bring all the numbers less than or equal to k together, i.e. make them a contiguous subarray.

Examples :
Input: arr[] = [2, 1, 5, 6, 3], k = 3
Output: 1
Explanation: To bring elements 2, 1, 3 together, swap index 2 with 4 (0-based indexing), i.e. element arr[2] = 5 with arr[4] = 3 such that final array will be- arr[] = [2, 1, 3, 6, 5]

Input: arr[] = [2, 7, 9, 5, 8, 7, 4], k = 6 
Output: 2 
Explanation: To bring elements 2, 5, 4 together, swap index 0 with 2 (0-based indexing) and index 4 with 6 (0-based indexing) such that final array will be- arr[] = [9, 7, 2, 5, 4, 7, 8]

Input: arr[] = [2, 4, 5, 3, 6, 1, 8], k = 6 
Output: 0

Constraints:
1 ≤ arr.size() ≤ 106
1 ≤ arr[i] ≤ 106
1 ≤ k ≤ 106
*/

Approach 1
Brute force: O(n²) time, O(1) space

For every start, count the 0s in the window. % n handles the wrap-around.
int minSwaps(vector<int>& nums) {
    int n = nums.size(), ones = 0;
    for (int x : nums) ones += x;

    int ans = n;
    for (int start = 0; start < n; start++) {
        int bad = 0;
        for (int j = 0; j < ones; j++)
            if (nums[(start + j) % n] == 0) bad++;
        ans = min(ans, bad);
    }
    return ans;
}

---------------------------------------------------------------------------------------------------------------------------------------

Approach 2
Doubled array + prefix sum: O(n) time, O(n) space
The brute force recounts the 0s in every window. Two changes avoid that:
Double the array, so a wrapped window becomes a normal contiguous one: [1,1,0,0,1] becomes [1,1,0,0,1,1,1,0,0,1].
Store prefix counts of 0s, so each window's count takes O(1).

int minSwaps(vector<int>& nums) {
    int n = nums.size(), ones = 0;
    for (int x : nums) ones += x;

    vector<int> a(nums);
    a.insert(a.end(), nums.begin(), nums.end());

    vector<int> pre(2 * n + 1, 0);      // pre[i] = zeros in the first i elements
    for (int i = 0; i < 2 * n; i++)
        pre[i + 1] = pre[i] + (a[i] == 0);

    int ans = n;
    for (int start = 0; start < n; start++)
        ans = min(ans, pre[start + ones] - pre[start]);
    return ans;
}

---------------------------------------------------------------------------------------------------------------------------------------

Approach 3
class Solution {
  public:
    int minSwap(vector<int>& arr, int k) {
        // code here
        int n = arr.size();
        int good = 0;
        for(int i = 0; i < n; i++){
            if(arr[i] <= k) good ++;
        }
        
        if(good == 0 || good == n) return 0;
        
        int bad = 0;
        for (int i = 0; i < good; i++)
            if (arr[i] > k) bad++;
    
        int ans = bad;
    
        // slide the window
        for (int i = good; i < n; i++) {
            if (arr[i] > k) bad++;           // enters
            if (arr[i - good] > k) bad--;    // leaves
            ans = min(ans, bad);
        }
        return ans;
    }
};

