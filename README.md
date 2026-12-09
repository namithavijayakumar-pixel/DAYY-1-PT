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




QUESTION NO 3
class Solution {
    public void rotate(int[] nums, int k) {

        int n = nums.length;
        k = k % n;

        reverse(nums, 0, n - 1);
        reverse(nums, 0, k - 1);
        reverse(nums, k, n - 1);
        
    }

    private void reverse(int[] nums, int i, int j) {
        while(i < j) {
            int temp = nums[i];
            nums[i] = nums[j];
            nums[j] = temp;
            i++;
            j--;
        }
    }
}


Question no 4
leet code 238
Class Solution {
    public int[] productExceptSelf(int[] nums) {
        int n = nums.length;
        int[] ans = new int[n];
        for(int i = 0; i < n; i++) {
            int product = 1;
            for(int j = 0; j < n; j++) {
                if( i != j) {
                    product = product * nums[j];
                }
            }
            ans[i] = product;
        }
    return ans;

    }
}

QUESTION NO 5
LEET CODE 238
    class Solution {
    public int[] productExceptSelf(int[] nums) {
        int n = nums.length;
        int[] ans = new int[n];
        int[]prefix = new int[n];
        int[]suffix=new int[n];

        prefix[0]=1;
        for(int i=1;i<n;i++){
            prefix[i]= prefix[i-1]*nums[i-1];
        }
        suffix[n-1] =1;
        for(int i = n-2;i>=0;i--){
            suffix[i]=suffix[i+1]*nums[i+1];
        }
        for(int i = 0; i < n; i++) {
            ans[i] = prefix[i] * suffix[i];
        }
        return ans;
    }
}



    Question no 6
    leet code 75
    class Solution {
    public void sortColors(int[] nums) {
        int count0 = 0;
        int count1 = 0;
        int count2 = 0;

        for(int i = 0; i < nums.length; i++) {
            if(nums[i] == 0){
                count0++;
            } else if(nums[i] == 1) {
                count1++;
            } else {
                count2++;
            }
        } 
        for(int i = 0; i < nums.length; i++) {
            if(i < count0) {
                nums[i] = 0;
            } else if(i < count0 + count1 ){
                nums[i] = 1;
            }
            else {
                nums[i] = 2;
            }
        }
    }
}
