# Search

## 全探索

```py
# N回
for i in range(N):
    hoge

# 開始と終了の指定
for i in range(A,B):
    # A,A+1,A+2, ... , B-1

# stepを指定
for i in range(0,N,s):
    # 0, s, 2s, ... , ks < N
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