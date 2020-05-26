# sys

## 再帰回数の上限を変更(default:1000)

```py
sys.setrecursionlimit(10**6)
```

# Number

## 無限大

```py
inf = float("inf")
```

# String

## 文字列の結合

```py
ans = ["aaa", "bbb", "ccc"]
print("".join(ans)) # aaabbbccc

ans = [1,2,3,4,5]
print(" ".join(map(str,ans))) # 1 2 3 4 5
```

## find(), rfind()

```py
S = "XAXXZXAZAAXXZAXXZXX"

# 一番左の "A" のindex
ai = S.find("A")
# 一番右の "Z" のindex
zi = S.rfind("Z")
```

## 文字列のフォーマット

```py
# 0埋め2桁数字
print("{0:02d}".format(ans))
```

# Sort

```py
A = [5,2,4,3,1]
AA = sorted(A) # AA = [1,2,3,4,5], A = [5,2,4,3,1]
A.sort() # A = [1,2,3,4,5]
```

## ソート列を指定する

```py
# tupleの配列
A = [(1,999), (5,100), (10, 10)]
A.sort(key=lambda x:x[1], reverse=True) # [(1,999), (5,100), (10,10)]

# dict は配列に変換して扱う
d = {"aaa":2 , "bbb"5:, "ccc":1}
a = sorted(d.items(), key=lambda x:x[1], reverse=True) # [("bbb",5), ("aaa",2), ("ccc",1)]
```

## 配列の出力

```py
A = [1,2,3,4,5]

# そのまま
print(A) # [1,2,3,4,5]

# 文字列に変換して半角スペースで結合
print(" ".join(map(str,A))) # 1 2 3 4 5

# 同じことを簡潔に
print(*A) # 1 2 3 4 5
```