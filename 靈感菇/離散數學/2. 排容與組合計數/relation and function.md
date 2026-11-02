#### Cartesian (笛卡兒) product 定義

$$A \times B = \{ (a, b) \mid a \in A \text{ 且 } b \in B \}$$

A = {1,2,4}  B = {4,5}
A * B = {(1,4), (2,4), (4,4), (1,5), (2,5), (4,5)}
A * B != B * A
任何集合與空集合 $\emptyset$ 做笛卡兒積，結果都是空集合
**關係（Relation） $\mathscr{R}$：** $A \times B$ 的**任意子集合**（$\mathscr{R} \subseteq A \times B$） = 一坨有序對
關係總數: $2^{mn}$

![[../../images/Pasted image 20260724000425.png|697]]
![](../../images/Pasted%20image%2020260807153417.png)
![](../../images/Pasted%20image%2020260807154137.png)
![](../../images/Pasted%20image%2020260807154628.png)


#### function
A -> B 是一種特殊二元關係
定義
1.A 中每一元素 a 必須有對應輸出
2.每個 a 只能對應一個 b (不能一對多，有多對一)

f: A -> B
定義域 domain 集合A
對應域 codomain 集合B
值域 range 輸出集合 = f(A)

函數分類
1.單射 injective / one to one
不同的輸入必對應到不同的輸出

2.滿射 surjective / onto
每個 b 都有被對應到，值域=對應域

3.雙射 bijective /one to one correspondense
同時滿足單射和滿射

函數總數: $n^m$ （$A$ 中的每一個元素都有 $n$ 種選擇）
單射函數總數 (m $\le$ n): $P(n, m) = \frac{n!}{(n-m)!}$
滿射函數總數 (m $\ge$ n): 排
$$\sum_{k=0}^{n} (-1)^k \binom{n}{k} (n-k)^m$$


