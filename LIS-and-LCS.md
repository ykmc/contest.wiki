# LIS(最長増加部分列)

## 実装例

classにしたけど、defでよかったんじゃないか説

```python
class LIS():
    def __init__(self, a):
        self.lis = [a[0]]
        for i in range(len(a)):
            if a[i] > self.lis[-1]:
                self.lis.append(a[i])
            else:
                self.lis[bisect.bisect_left(self.lis, a[i])] = a[i]
    
    def get(self):
        return self.lis
```

```python
L = LIS([2,5,1,3,6,4,7])
lis = L.get() # lis = [1,3,4,7]
```

# LCS(最長共通部分列)

数え上げ

```py
# dp[i][j] : Sの左からi文字目までと Tの左からj文字目まででの 共通部分文字列の数
dp = [[0 for _ in range(M+1)] for _ in range(N+1)]
dp[0][0] = 1

for i in range(N+1):
    for j in range(M+1):
        if 0<=i-1 and 0<=j-1 and S[i-1]==T[j-1]:
            dp[i][j] += dp[i-1][j-1]
        if 0<=i-1:
            dp[i][j] += dp[i-1][j]
        if 0<=j-1:
            dp[i][j] += dp[i][j-1]
        # 重複カウント部分を減算する
        if 0<=i-1 and 0<=j-1:
            dp[i][j] -= dp[i-1][j-1]
        dp[i][j] %= mod

print(dp[N][M])
```