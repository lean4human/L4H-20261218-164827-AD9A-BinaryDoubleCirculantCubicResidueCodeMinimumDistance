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
