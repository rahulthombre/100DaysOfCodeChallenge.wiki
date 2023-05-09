Welcome to the 100DaysOfCodeChallenge.

#Day-1

Problem : Binary Search (Leetcode problem number - 704)

Answer :

class Solution {
    public int search(int[] nums, int target) {
        int n=nums.length;
        int start=0,end=n-1;
        while(start<=end){
            int mid=(start+end)/2;
            if(nums[mid]<target){
                start=mid+1;
            }else if(nums[mid]>target){
                end=mid-1;
            }else{
                return mid;
            }
        }
        return -1;
    }
}
