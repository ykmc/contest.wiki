# Math

## 最大公約数と最小公倍数

```py
def gcd(a,b):
    return a if b == 0 else gcd(b,a%b)
def lcm(a,b):
    return a*b // gcd(a,b)
```

## 素因数分解

```py
def prime_factorize(n):
    pf={}
    for i in range(2, int(n**0.5)+1):
        while n % i == 0:
            pf[i] = pf.get(i, 0) + 1
            n //= i
    if n > 1: pf[n] = 1
    return pf

# 使用例
prime_factorize(2520)
#=> {2: 3, 3: 2, 5: 1, 7: 1}
```

## 三角形の面積

O(0,0), A(ax,ay), B(bx,by) の時、三角形OABの面積
```py
S = abs(ax*by - ay*bx)/2
```

- 3点のなす符号付き面積
  - 2点が線分の反対側にあるかどうかを判定する場合に, 符号が使える
    - 2点A,Bが線分XYの反対側にある場合、SignedArea(X,Y,A) * SignedArea(X,Y,B) < 0 となる

```py
def SignedArea(x0,y0,x1,y1,x2,y2):
    xa,ya = x1-x0,y1-y0
    xb,yb = x2-x0,y2-y0
    return (xa*yb - xb*ya) / 2
```

## 小数点以下の切り捨て・切り上げ

```py
from math import ceil,floor
N=10, d=3

# 切り上げ
ceil(N/d) # 10/3 = 3.33... -> 4

# 切り捨て
floor(N/d) # 10/3 = 3.333... -> 3
```

mathモジュールを使わずに実装することもできる

```py
N=10, d=3

# 切り上げ
(N-1)//d + 1) # 3+1

# 切り捨て
(N//d) # 3.333 -> 3
```

# 行列の累乗

ダブリングで高速に行う。とはいえPython3は配列の要素アクセスが遅いのでPyPy3じゃないと厳しいかも。

```py
def matrix_prod(m1,m2):
    h = len(m1)
    w = len(m2[0])
    m2trans = list(zip(*m2))
    ret = [[None]*w for _ in range(h)]
    for y in range(h):
        for x in range(w):
            v = 0
            for a,b in zip(m1[y],m2trans[x]):
                v ^= (a&b)
            ret[y][x] = v
    return ret
 
def matrix_pow(X,n):
    ret = None
    mag = X
    while n > 0:
        if n & 1:
            ret = mag if ret is None else matrix_prod(mag, ret)
        mag = matrix_prod(mag, mag)
        n >>= 1
    return ret
```

## mod逆元を利用した割り算

```py
# x = B/A 
mod = 10**9+7
x = ((B)*pow(A, mod-2, mod)) % mod
```