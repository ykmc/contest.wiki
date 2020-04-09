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