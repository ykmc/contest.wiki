# Search

## 全探索

```py
# N回
for i in range(N):
    # 0,1,2, ... , N-1

# 開始と終了の指定
for i in range(A,B):
    # A,A+1,A+2, ... , B-1

# stepを指定
for i in range(0,N,s):
    # 0, s, 2s, ... , ks < N
```

## 二分探索

- bisect_left
  - 同じ大きさの要素がある場合に一番左のindexを返す
  - 以下の例だと i は 4 になる
    - 添字(4) は基準値以上
    - 一つ小さな添字(4-1=3) は基準値より小さい
- bisect_right
  - 同じ大きさの要素がある場合に一番右のindexを返す
  - 以下の例だと i は 7 になる
- bisect
  - bisect_right のエイリアスなので注意
  
```py
from bisect import bisect_left
A = [0,1,2,2,3,3,3,4,4,4,4]
i = bisect_left(A,3) 
# i : 4

from bisect import bisect_right
A = [0,1,2,2,3,3,3,4,4,4,4]
i = bisect_right(A,3) 
# i : 7
```

自前実装

```py
def solve(x):
    xxx

ok = 0
ng = 10**13+1
while ng > ok + 1:
    mid = (ng + ok) // 2
    if solve(mid):
        ok = mid
    else:
        ng = mid

print(ok)
```

```py
ok = 10**13+1
ng = -1
while ok - ng > 1:
    mid = (ng + ok) // 2
    if solve(mid):
        ok = mid
    else:
        ng = mid

print(ok)
```

## bit全探索

```py
i = 0
while i < 2**N:
    bit = bin(i)[2:].zfill(N)
```

- i=0 としているのは、この行以前にiを用いた処理があった場合に最後のiの値を引き継いでしまうことを防ぐため
- N=3の時、print(bit)は以下のようになる
  ```
  000
  001
  010
  011
  100
  101
  110
  111
  ```
## bitが立っている位のみ処理

- k : 桁
- D : 調べたい値

として、右にbitシフトした上で 1と論理積(and)を取ることで実現する

```py
for k in range(32):
    if D>>k & 1:
        # 実行したい処理を書く
```

## 条件下での全探索

- x,y,z合わせてN個
  - https://atcoder.jp/contests/abc085/tasks/abc085_c

```py
for xi in range(N+1):
    for yi in range(N+1-xi):
        zi = N - (xi+yi)
```

工夫せずに全探索するとTLEする
```py
for xi in range(N+1):
    for yi in range(N+1):
        for zi in range(N+1):
            if xi+yi+zi == N:
                hoge
```

## 幅優先探索 (BFS)

例) グリッド上の距離を求める

```python
dx = [1,0,-1,0]
dy = [0,1,0,-1]

def BFS(dq):
    while dq:
        e = dq.popleft()
        y,x = e
        for i in range(4):
            yi = y+dy[i]
            xi = x+dx[i]
            if 0<=yi<Y and 0<=xi<X:
                if A[yi][xi] != "#" and A[yi][xi] == ".":
                    A[yi][xi] = A[y][x] + 1 
                    dq.append((yi,xi))

A[sy-1][sx-1] = 0
dq = deque([(sy-1,sx-1)])
BFS(dq)
```

- 有効グラフの最短経路
  - S : 始点
  - T : 終点
  - dist[i] : i までの距離
  - E[i] : 頂点i から移動可能な頂点の配列
 
```py
from collections import deque
dq = deque([S])
inf = float("inf")
dist = [inf]*N
dist[S] = 0

while dq:
    v = dq.popleft()
    for e in E[v]:
        if dist[e] != inf:
            continue
        dist[e] = dist[v]+1
        if e==T:
            print(dist[e])
            sys.exit()
        dq.append(e)
```

## しゃくとり法

```py
# 例 : 連続部分列の積 が K の倍数
ans,Li,Ri = 0,0,0
prod = 1
# 右端がN未満なら順次伸ばす
while Ri < N:
    # 何かしら処理を行う
    prod *= S[Ri]
    # 条件を満たすなら答えを更新
    if prod <= K:
        ans = max(ans, Ri-Li+1)
    # 条件を満たさないなら左端を調整
    else:
        # 条件を満たすまで左端を縮める
        while prod > K:
            prod //= S[Li]
            Li += 1
            # 左端が右端を追い越したらループ抜ける
            # 直後に右端を伸ばすので不整合は起きない
            if Li > Ri:
                break
    Ri += 1
```
