# Squares-of-sorted-arrays-
Given an integer array nums sorted in non-decreasing order, return an array of the squares of each number sorted in non-decreasing order.

 

Example 1:

Input: nums = [-4,-1,0,3,10]
Output: [0,1,9,16,100]
Explanation: After squaring, the array becomes [16,1,0,9,100].
After sorting, it becomes [0,1,9,16,100].

Example 2:

Input: nums = [-7,-3,2,3,11]
Output: [4,9,9,49,121]


    public int[] sortedSquares(int[] nums) {
    
        int n = nums.length;
        int[] result = new int[n];
        
        int left = 0;
        int right = n - 1;
        int end = n - 1; // fill from the end

        while (left <= right) {
            int leftSquare = nums[left] * nums[left];
            int rightSquare = nums[right] * nums[right];

            if (leftSquare > rightSquare) {
                result[end--] = leftSquare;
                left++;
                // Move left pointer right to increase result 
            } else {
                result[end--] = rightSquare;
                right--;
                //Move right pointer left to decrease result 
            }
        }

        return result;
    
    }
