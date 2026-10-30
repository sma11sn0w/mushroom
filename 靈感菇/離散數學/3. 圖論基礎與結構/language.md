字母集 $\Sigma$ = {a, b, c}

字串是由字母集 $\Sigma$ 中挑選出的字元所組成的**有限長度序列**
空字串($\lambda$ 或 $\epsilon$) 長度 $\vert{}\lambda\vert{} = 0$
w = abcb 是 $\Sigma$ 的一個字串

接合（Concatenation）
$x = ab$, $y = cd$，則 $xy = abcd$  （$x\lambda = \lambda x = x$）

冪次 (Power, $x^n$)
字串自我接合 $n$ 次
$x^0 = \lambda$
$x^{n+1} = x^n x$ （例如 $a^3 = aaa$）

克萊尼星號與正閉包（Kleene Star & Positive Closure）
$\Sigma^*$ = 由 $\Sigma$ 中字元所能組成的**所有有限長度字串**的集合（**包含空字串 $\lambda$**）
$\Sigma^+$ = 不包含空字串的所有字串集合