# Priority Queue

```py
import heapq

# heapを構成
A = [2,4,1,3,5]
heapq.heapify(A) # A=[1,3,2,4,5]

# 最小要素を取り出し
b = heapq.heappop(A) # b=1, A=[2,3,5,4]

# 要素の追加
heapq.heappop(A,10) # A=[2,3,5,4,10]

# 同時に
c = heapq.heappushpop(A,8) # c=2, A=[3,4,5,8,10]

# 最大値を取り出す工夫 (要素の絶対値を反転して扱う)
B = list(map(lambda x: -x,A))
heapq.heapify(B) # [-5,-4,-1,-3,-2]
d = -heapq.heappushpop(B, 3.14) # d=5, B=[-4,-3.14, -1,-3,-2]
```