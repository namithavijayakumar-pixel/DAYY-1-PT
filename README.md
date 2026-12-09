# DAYY-1-PT
Question - 1 
Leetcode 283 
Move zeroes 
Brute force 
class Solution {
    public void moveZeroes(int[] nums) {
        int[] temp = new int[nums.length];
        int j = 0;

        for(int i = 0; i < nums.length; i++) {
            if(nums[i] != 0){
                temp[j] = nums[i];
                j++;
            }
        }
        for(int i = 0; i < nums.length; i++){
            nums[i] = temp[i];
        }
    }
}


QUESTION 2 
LEET CODE 21SMTHG
CONTAINS DUPLICATE
class Solution {
    public boolean containsDuplicate(int[] nums) {
        Set<Integer>hashset = new HasSet<>();
        for( int i=0; i<nums.length;i++){
            if(!hashset.add(nums[i])){
                return true;
            }
        }
        return false;
          
    }
}

question 3
Leetcode 189 
Brute fore 
class Solution {
    public void rotate(int[] nums, int k) {
        int n = nums.length;

        k = k % n;
        
        for(int i = 0; i < k; i++) {
            int last = nums[n - 1];

            for(int j = n - 1; j > 0; j--) {
                nums[j] = nums[j-1];
            }
            nums[0] = last;
        }
    }
