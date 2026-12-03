# MTH028 线性代数 I｜第 12 周笔记

**§5.1 特征向量与特征值 · §5.2 特征方程与相似矩阵**

依据第 12 课课件。对应作业是 Weekly Assignment 11。

| 题目问什么 | 怎么做 |
|---|---|
| 给向量，问是否为特征向量 | 确认向量非零，算 $A\mathbf v$，检查它是否等于同一个数乘 $\mathbf v$ |
| 给特征值，求特征空间的基 | 对 $A-\lambda I$ 消元，解齐次方程，按自由变量写成向量形式 |
| 求未知的特征值 | 三角矩阵直接读对角元，其余求解 $\det(A-\lambda I)=0$ |
| 给参数，要求特征空间维数 | 固定指定的 $\lambda$，找使 $A-\lambda I$ 留下指定数量自由变量的参数 |
| 证明 $A,B$ 相似 | 构造可逆矩阵 $P$，验证 $P^{-1}AP=B$，也可验证 $AP=PB$ |

## 1. §5.1 特征向量、特征值与特征空间

对于方阵 $A$，若
$$A\mathbf v=\lambda\mathbf v,\qquad \mathbf v\ne\mathbf0,$$
则 $\mathbf v$ 是**特征向量（eigenvector）**，$\lambda$ 是对应的**特征值（eigenvalue）**。矩阵作用在这条方向上，相当于把向量乘一个数。$\lambda<0$ 时反向，$\lambda=0$ 时把非零向量送到零向量。零向量本身被排除，因为它对任意 $\lambda$ 都满足等式。

**课件例题。** 对 $A=\begin{bmatrix}1&6\\5&2\end{bmatrix}$：

- $\mathbf u=(6,-5)^T$。算得 $A\mathbf u=(-24,20)^T=-4\mathbf u$，所以对应特征值 $-4$。
- $\mathbf v=(3,-2)^T$。算得 $A\mathbf v=(-9,11)^T$。第一坐标要求倍数为 $-3$，但该倍数会令第二坐标为 $6$，与 $11$ 不符。

### 给定特征值后，为什么求的是零空间？

因为 $\lambda\mathbf v=\lambda I\mathbf v$，移项得到 $(A-\lambda I)\mathbf v=\mathbf0$。所以**特征空间（eigenspace）**是

$$E_\lambda=\operatorname{Nul}(A-\lambda I).$$

这里的 $I$ 是单位矩阵，所以 $A-\lambda I$ **只改对角元**。特征空间包含零向量，其中的非零向量才是特征向量。若 $\lambda=0$，$E_0=\operatorname{Nul} A$，因此 $0$ 是特征值当且仅当 $A$ 不可逆。

**课件例题。** 对 $A=\begin{bmatrix}4&-1&6\\2&1&6\\2&-1&8\end{bmatrix}$ 求 $E_2$ 的基。$A-2I$ 的三行都是 $(2,-1,6)$，所以只有一个约束 $2x_1-x_2+6x_3=0$。令 $x_2=2s$、$x_3=t$，则 $x_1=s-3t$：

$$
\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}
=s\begin{bmatrix}1\\2\\0\end{bmatrix}+t\begin{bmatrix}-3\\0\\1\end{bmatrix}.
$$

这两个向量张成所有解，且线性无关，因此构成一组基（basis）。用其他自由变量参数化，得到的基可能不同。

### 三角矩阵与线性无关

三角矩阵的特征值就是主对角元。因为 $A-\lambda I$ 仍是三角矩阵，行列式等于 $\prod_i(a_{ii}-\lambda)$，令某个因子为零即可。这个方法给出特征值，特征向量仍由齐次方程求出。

对应**互异特征值（distinct eigenvalues）**的特征向量线性无关。证明思路是：假设某个 $\mathbf v_j$ 首次能由前面的向量线性表示，对该关系施加 $A-\lambda_j I$。左边变成零，右边各系数乘上非零的 $\lambda_i-\lambda_j$，于是得到前面向量的非平凡线性关系，产生矛盾。同一个特征值可以有多个独立的特征向量，也可以只有一条独立方向，要看零空间维数。

## 2. §5.2 特征方程与重数

从第 11 课的可逆判据出发：

$$
\lambda\text{ 是特征值}
\iff (A-\lambda I)\mathbf x=\mathbf0\text{ 有非零解}
\iff A-\lambda I\text{ 不可逆}
\iff\det(A-\lambda I)=0.
$$

其中 $p_A(\lambda)=\det(A-\lambda I)$ 是**特征多项式（characteristic polynomial）**，$p_A(\lambda)=0$ 是**特征方程（characteristic equation）**。计算时先把 $\lambda$ 当未知数求根，再把每个根代回 $A-\lambda I$ 求相应的空间。

| 概念 | 从哪里读 |
|---|---|
| 代数重数（algebraic multiplicity） | 特征根在多项式里重复几次 |
| 几何重数（geometric multiplicity） | $\dim E_\lambda=n-\operatorname{rank}(A-\lambda I)$，即自由变量数 |

例如课件的 $(5-\lambda)^2(3-\lambda)(1-\lambda)$ 给出特征值 $5,3,1$，代数重数分别为 $2,1,1$。若只给这个多项式，可以断定 $E_5$ 的维数为 $1$ 或 $2$，还需矩阵本身才能确定是哪一个。

$n$ 阶矩阵在复数域上恰有 $n$ 个根（按代数重数计）。实特征值可能更少。例如 $\begin{bmatrix}0&1\\-1&0\end{bmatrix}$ 的特征多项式为 $\lambda^2+1$，无实根，复根为 $\pm i$。

## 3. 相似矩阵（Similar Matrices）

若有可逆矩阵 $P$ 使 $B=P^{-1}AP$，则 $A$ 与 $B$ **相似（similar）**。可以把它理解为同一个线性变换用两套坐标表示：$P$ 把新坐标换回原坐标，$A$ 做变换，$P^{-1}$ 把结果换回新坐标。相似关系有自反性、对称性和传递性。

**为什么相似矩阵有相同的特征多项式？**

$$B-\lambda I=P^{-1}(A-\lambda I)P.$$

取行列式时 $\det(P^{-1})\det P=1$，所以 $\det(B-\lambda I)=\det(A-\lambda I)$。由此知特征值和代数重数相同。特征空间也一一对应：若 $A\mathbf v=\lambda\mathbf v$，则 $B(P^{-1}\mathbf v)=\lambda(P^{-1}\mathbf v)$，因此对应特征空间维数相同。

**课件反例。** $2I_2$ 和 $\begin{bmatrix}2&1\\0&2\end{bmatrix}$ 都只有特征值 $2$，代数重数都是 $2$，但 $P^{-1}(2I_2)P=2I_2$ 对任意可逆 $P$ 都成立，所以它们不相似。也可以比较 $E_2$ 的维数，前者为 $2$，后者为 $1$。

**消元用在哪里？** 可以对已指定 $\lambda$ 的 $A-\lambda I$ 行化简求零空间。若先对 $A$ 行化简，再读新矩阵的特征值，通常会改变答案。例如 $[2]$ 行倍乘后可变成 $[1]$，特征值也从 $2$ 变成 $1$。

## 4. 课件最后三条推导

1. **转置保留特征多项式。** $A^T-\lambda I=(A-\lambda I)^T$，而转置保留行列式。
2. **相似保留秩和行列式。** 左乘可逆矩阵会把列空间一一映到同维空间，右乘可逆矩阵会重新组合列而保持其张成空间。行列式则由乘法公式直接抵消 $\det P$ 和 $\det P^{-1}$。
3. **常数项是 $\det A$。** 在课件采用的 $p_A(\lambda)=\det(A-\lambda I)$ 约定下，令 $\lambda=0$ 就得到 $p_A(0)=\det A$。
