```
dict = {}
s = "sdfgw"
for i, k in enumerate(s, start=0): 預設0
	print(i, k)
0, s               # 值, 鍵
1, d
2, f
3, g
4, w
```

![](../../images/Pasted%20image%2020260720163104.png)
```
count[c] = 1 + count.get(c, 0) # count[key]對應值 = 1 + count.get(key, default)
如果沒有鍵 就取預設值 
```
