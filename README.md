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

