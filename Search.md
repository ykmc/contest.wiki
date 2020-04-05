# Search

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