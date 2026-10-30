[[list用]]
```
列表 digits = [1,2,3,4,5,6,6,7,8,9,10]
if {1, 2, 3, 4, 5, 6, 7, 8}.issubset(digits):8個數字是否「全部都存在」於 digits 當中
if {1, 2, 3, 4, 5, 6, 7, 8} <= set(digits):
if all(d in digits for d in (1, 2, 3, 4, 5, 6, 7, 8)):

if any(d in digits for d in (1, 2, 3, 4, 5, 6, 7, 8)): 檢查「任一數字」存在
if {1, 2, 3, 4, 5, 6, 7, 8} & set(digits):
```