# learnsquarePracticeQ
Day1:
Question1- Move Zeroes (283)
class Solution {
    public void moveZeroes(int[] nums) {
        int n = nums.length;
        int i=0;
        for(int j=1;j<n;j++){
            if(nums[i]==0 && nums[j]!=0){
                nums[i]=nums[j];
                nums[j]=0;
                i++;
                
            }
            else if(nums[i]!=0){i++;}
        }
    }
}

Question2-Leetcode(217) Contains Duplicate?
optimal approach using hashSet
class Solution {
    public boolean containsDuplicate(int[] nums) {
        HashSet<Integer> set= new HashSet<>();
        int n= nums.length;
        for(int i=0;i<n;i++){
            if(set.contains(nums[i])){
                return true;
            }
            set.add(nums[i]);
        }
        return false;
    }
}

Question3- 485. Max Consecutive Ones
sol
class Solution {
    public int findMaxConsecutiveOnes(int[] nums) {
        int n=nums.length;
        int count =0;
        int max=0;
        for(int i=0;i<n;i++){
            if(nums[i]==0)
            {
                max = Math.max(max,count);
                count= 0;
            }
            else count++;
           
        }
        max = Math.max(max,count);
        return max;
    }
}

Question4- 238. Product of Array Except Self
sol:
class Solution {
    public int[] productExceptSelf(int[] nums) {
        int n= nums.length;
        int ans[]= new int[n];
        int suffix[]= new int[n];
        int prefix[]= new int[n];
        prefix[0]=1;
        for(int i=1;i<n;i++){
            prefix[i]= prefix[i-1]*nums[i-1];
        }
        suffix[n-1]=1;
        for(int i=n-2;i>=0;i--){
            suffix[i]= suffix[i+1]*nums[i+1];
        }
        for(int i=0;i<n;i++){
            ans[i]=prefix[i]*suffix[i];
        }
        return ans;
    }
}
Question5 75. Sort Colors

class Solution {
    public void sortColors(int[] nums) {
        int count0=0;
        int count1= 0;

        int n = nums.length;
        for(int i=0;i<n;i++){
            if(nums[i]==0){
                count0++;
            }
            else if(nums[i]==1){
                count1++;
            }
            
        }
        for(int i=0;i<count0;i++){
            nums[i]=0;
        }
        for(int i=count0;i<count0+count1;i++){
            nums[i]=1;
        }
        for(int i=count0+count1;i<n;i++){
            nums[i]=2;
        }
    }
}


Using Optimal approach

class Solution {
    public void sortColors(int[] nums) {
        int start = 0;
        int middle = 0;
        int end= nums.length-1;

        while(middle<=end){
            if(nums[middle]==0){
                int temp= nums[middle];
                nums[middle] =nums[start];
                nums[start]=temp;
                start++;
                middle++;
            }
            else if(nums[middle]==1){
                middle++;
            }
            else{
                int temp= nums[middle];
                nums[middle]=nums[end];
                nums[end]=temp;
                end--;
            }
        }
    }
}
