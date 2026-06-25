#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>


    /* Enter your code here. Read input from STDIN. Print output to STDOUT */ 
#define MAXN 105
#define MAXW 100005
 
long dp[MAXN][MAXW];
int weights[MAXN], values[MAXN];
 
int main() {
    int N, W;
    scanf("%d %d", &N, &W);
 
    for (int i = 0; i < N; i++) {
        scanf("%d %d", &weights[i], &values[i]);
    }
 
    for (int i = 1; i <= N; i++) {
        for (int w = 0; w <= W; w++) {
            if (weights[i - 1] <= w) {
                long take = dp[i - 1][w - weights[i - 1]] + values[i - 1];
                long skip = dp[i - 1][w];
                dp[i][w] = (take > skip) ? take : skip;
            } else {
                dp[i][w] = dp[i - 1][w];
            }
        }
    }
 
    printf("%ld\n", dp[N][W]);
    return 0;
}
