# String

## 文字列の結合

```py
ans = ["aaa", "bbb", "ccc"]
print("".join(ans)) # aaabbbccc

ans = [1,2,3,4,5]
print(" ".join(map(str,ans))) # 1 2 3 4 5
```

## 文字列のフォーマット

```py
# 0埋め2桁数字
print("{0:02d}".format(ans))
```