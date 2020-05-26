# String

## ランレングス圧縮

```py
def run_length_encoding(String):
    s = String
    cnt = 1
    Res = []
    try:
        for i in range(len(s)):
            if s[i] == s[i+1]:
                cnt += 1
            else:
                Res.append((s[i],cnt))
                cnt = 1
    except:
        Res.append((s[i],cnt))
    return Res
```