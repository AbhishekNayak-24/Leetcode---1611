# Leetcode---1611
Minimum One Bit Operations to Solved Make Integers Zero
//code in C++
#include <iostream>

class Solution {
public:
    int minimumOneBitOperations(int n) {
        int res = 0;
        while (n > 0) {
            // XOR assignment with n and n shifted right by 1
            res ^= n;
            n >>= 1;
        }
        return res;
    }
};
