# Math

## 三角形の面積

O(0,0), A(ax,ay), B(bx,by) の時、三角形OABの面積
```py
S = abs(ax*by - ay*bx)/2
```

## 小数点以下の切り捨て・切り上げ

```py
from math import ceil,floor

# 切り上げ
N=10, d=3
ceil(N/d) # 10/3 = 3.33... -> 4
(N-1)/d + 1) # ceilを使わない書き方

# 切り捨て
floor(N/d) # 10/3 = 3.333... -> 3
(N//d) # floorを使わない書き方
```