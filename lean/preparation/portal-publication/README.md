# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Ma–Zhang–Du conjecture on the minimum distance of binary double circulant cubic residue codes

## Original statement

    Let $p$ be an odd prime with $p\equiv 1\pmod 3$, and let $s,t$ be odd integers with $s\equiv 1\pmod 3$ and $4p=s^2+27t^2$, using the cyclotomic class convention below.
    
    Let $\lambda$ generate $\mathbb F_p^\times$. Set $H_1=\langle\lambda^3\rangle$, the set of nonzero cubes in $\mathbb F_p$, and use the representatives $0,\ldots,p-1$ for exponents. In the ring $R=\mathbb F_2[x]/(x^p-1)$ put $q(x)=\sum_{i\in H_1}x^i$. The binary systematic double circulant code is
    $$C_P=\{(a(x),a(x)q(x))\mid a(x)\in R\}.$$
    Read both blocks in the degree-less-than-$p$ coefficient representation. The Hamming weight of a word is the total number of nonzero coefficients in the two blocks. Since $C_P$ is linear, its minimum Hamming distance $d(C_P)$ is the least weight of a nonzero word.
    
    Does $d(C_P)=(p+2)/3$ hold for every such choice of $p,s,t$?

## Source or original work

    Wanchu Ma, Cuiping Zhang, and Xiaoni Du, The minimum distance of double circulant cubic residue codes, arXiv:2612.19877v1 (2026). Definition 1 and Lemma 1 on page 3 and Conjecture 1 on page 12.

## Definitions and assumptions

    The parameters $s$ and $t$ are signed integers. For the ordering $H_k=\lambda^{k-1}H_1$ with $1\le k\le 3$ and $H_0=\{0\}$, Lemma 1 uses $M_{ij}=|(H_{i+1}+1)\cap H_{j+1}|$ for $i,j\in\{0,1,2\}$. Its first row $(A,B,C)$ satisfies $9A=p-8+s$, $18B=2p-4-s-9t$, and $18C=2p-4-s+9t$. Replacing $\lambda$ by $\lambda^{-1}$ exchanges $H_2$ and $H_3$, which exchanges $B$ and $C$ and reverses the sign of $t$. The generator $q(x)$ uses only $H_1$.

## Source attribution

Authors: Wanchu Ma, Cuiping Zhang, Xiaoni Du

Location: arXiv:2612.19877v1, page 12, Conjecture 1. See page 3, Definition 1 and Lemma 1, and page 7, equation (6).

Trureturing’s fixed Lean refutation constructs a nonzero word of weight twelve at the prime thirty-seven, where the conjectured distance is thirteen. The word certifies an upper bound of twelve on the minimum distance at that prime.

Previous manuscript commit: `69fb0e8173cce629cc10ab3693e3d850dcb45757`

## 中文题名

Ma、Zhang 和 Du 关于二元双循环三次剩余码最小距离的猜想

## 中文题面

设 $p$ 是满足 $p\equiv 1\pmod 3$ 的奇素数，并设 $s,t$ 是满足 $s\equiv 1\pmod 3$ 和 $4p=s^2+27t^2$ 的奇整数。圆分剩余类采用下列编号约定。

取 $\mathbb F_p^\times$ 的生成元 $\lambda$，令 $H_1=\langle\lambda^3\rangle$，即 $\mathbb F_p$ 中非零立方的集合。指数取代表元 $0,\ldots,p-1$。在环 $R=\mathbb F_2[x]/(x^p-1)$ 中令 $q(x)=\sum_{i\in H_1}x^i$。这个二元系统形式的双循环码为
$$C_P=\{(a(x),a(x)q(x))\mid a(x)\in R\}.$$
两个分量均按次数小于 $p$ 的代表多项式读取系数。码字的汉明重量等于两块中非零系数的总数。由于 $C_P$ 是线性码，其最小汉明距离 $d(C_P)$ 等于非零码字的最小重量。

是否对满足上述条件的每一组 $p,s,t$ 都有 $d(C_P)=(p+2)/3$？

## 中文假设

参数 $s$ 和 $t$ 均为带符号整数。按 $H_k=\lambda^{k-1}H_1$（$1\le k\le 3$）及 $H_0=\{0\}$ 编号，引理 1 对 $i,j\in\{0,1,2\}$ 取 $M_{ij}=|(H_{i+1}+1)\cap H_{j+1}|$。矩阵的第一行 $(A,B,C)$ 满足 $9A=p-8+s$、$18B=2p-4-s-9t$ 和 $18C=2p-4-s+9t$。把 $\lambda$ 换成 $\lambda^{-1}$ 会互换 $H_2$ 和 $H_3$，相应地互换 $B$ 和 $C$ 并反转 $t$ 的符号。生成多项式 $q(x)$ 只使用 $H_1$。

## 中文来源说明

Wanchu Ma、Cuiping Zhang、Xiaoni Du，《二元双循环三次剩余码的最小距离》，arXiv:2612.19877v1（2026）。第 3 页定义 1 和引理 1，第 12 页猜想 1。
