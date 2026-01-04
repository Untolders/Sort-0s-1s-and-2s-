Given an array arr[] containing only 0s, 1s, and 2s. Sort the array in ascending order.
Note: You need to solve this problem without utilizing the built-in sort function.

Examples:
```
Input: arr[] = [0, 1, 2, 0, 1, 2]
Output: [0, 0, 1, 1, 2, 2]
Explanation: 0s, 1s and 2s are segregated into ascending order.
```
```
Input: arr[] = [0, 1, 1, 0, 1, 2, 1, 2, 0, 0, 0, 1]
Output: [0, 0, 0, 0, 0, 1, 1, 1, 1, 1, 2, 2]
Explanation: 0s, 1s and 2s are segregated into ascending order.
Follow up: Could you come up with a one-pass algorithm using only constant extra space?
```
Constraints:
1 ≤ arr.size() ≤ 106
0 ≤ arr[i] ≤ 2


```cpp
class Solution {
  public:
    void sort012(vector<int>& arr) {
       int zero=0;
        int one=0;
        int two=0;
        
        for(int i=0;i<arr.size();i++){
            if(arr[i]==0)zero++;
            else if(arr[i]==1)one++;
            else if(arr[i]==2)two++;
        } 
        for(int i=0;i<arr.size();i++){
            if(zero){
                arr[i]=0;
                zero--;
            }
            else if(one){
                arr[i]=1;
                one--;
            }
            else if(two){
                arr[i]=2;
                two--;
            }
        }
    }
};
```
