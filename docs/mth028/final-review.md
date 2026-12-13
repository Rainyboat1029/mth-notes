# MTH028 线性代数 I｜期末复习笔记

覆盖现有 Lecture 1–13（§1.1–1.5、§1.7–1.9、§2.1–2.3、§2.8–2.9、§3.1–3.2、§5.1–5.3）。例题取自已做过的作业、Quiz 和课堂练习，部分题目延伸到后续知识点。约定向量写成列向量，默认在实数域上讨论。$A$ 为 $m\times n$ 时，$m$ 是方程数或输出分量数，$n$ 是未知数或输入分量数。

<a id="checklist"></a>
## 0. 考前记背与动手清单

每项都可以用一小题验证。正式解答先写判断条件或方程，再展示产生结论的关键行变换、等式或反例。

### 0.1 方程组、矩阵与线性变换

#### 1. 同一个方程组的四种写法

**前提**　$A=[\mathbf a_1\ \cdots\ \mathbf a_n]\in\mathbb R^{m\times n}$，$\mathbf x\in\mathbb R^n$，$\mathbf b\in\mathbb R^m$。

$$
\underbrace{\left\{\sum_{j=1}^n a_{ij}x_j=b_i\right\}_{i=1}^m}_{\text{方程组}}
\ \longleftrightarrow\
\underbrace{[A\mid\mathbf b]}_{\text{增广矩阵}}
\ \longleftrightarrow\
\underbrace{\sum_{j=1}^n x_j\mathbf a_j=\mathbf b}_{\text{向量方程}}
\ \longleftrightarrow\
\underbrace{A\mathbf x=\mathbf b}_{\text{矩阵方程}}.
$$

取向量方程的第 $i$ 个分量即得第 $i$ 条方程。**做题**　消元用增广矩阵（augmented matrix），写列之间的组合用向量方程（vector equation）。

#### 2. 同一次矩阵乘法的两种读法

**前提**　$A\in\mathbb R^{m\times n},\ B\in\mathbb R^{n\times p}$，则 $AB\in\mathbb R^{m\times p}$。

$$
\underbrace{(AB)_{ij}=\sum_{k=1}^n a_{ik}b_{kj}}_{\text{行列配对（row-column rule）}},
\qquad
\underbrace{(AB)_{:j}=A\mathbf b_j=\sum_{k=1}^n b_{kj}\mathbf a_k}_{\text{列组合法（column combination rule）}}.
$$

右式取第 $i$ 个分量即得左式。**做题**　求 $(AB)_{21}$ 就用 $A$ 第 2 行配 $B$ 第 1 列。反求 $\mathbf b_1$ 就解 $A\mathbf b_1=(AB)_{:1}$。

#### 3. 行等价、消元与解集

**前提**　$E$ 是若干初等行变换（elementary row operations）对应的可逆矩阵之积。

$$
[A\mid\mathbf b]\longmapsto[EA\mid E\mathbf b],
\qquad
A\mathbf x=\mathbf b
\ \overset{\times E}{\underset{\times E^{-1}}{\rightleftarrows}}\
EA\mathbf x=E\mathbf b.
$$

**做题**　右端同步更新。行阶梯形（REF）可找主元、判相容并回代；行最简形（RREF）可直接读基本变量。$[0\ 0\mid0]\Rightarrow 0=0$；$[0\ 0\mid1]\Rightarrow 0=1\Rightarrow$ 无解。

#### 4. 线性变换、标准矩阵与复合

**前提**　$T:\mathbb R^n\to\mathbb R^m$、$S:\mathbb R^m\to\mathbb R^p$ 都是线性变换（linear transformations）。

$$
\mathbf x=\sum_jx_j\mathbf e_j
\Longrightarrow
T(\mathbf x)=\sum_jx_jT(\mathbf e_j)=A\mathbf x,
\qquad A=[T(\mathbf e_1)\ \cdots\ T(\mathbf e_n)].
$$

若 $S$ 的标准矩阵（standard matrix）为 $B$，则 $(S\circ T)(\mathbf x)=B(A\mathbf x)=(BA)\mathbf x$。**做题**　求标准矩阵时把 $T(\mathbf e_j)$ 放第 $j$ 列。求复合（composition）时最先做的变换写在最右。例：先横向拉伸两倍再逆时针转 $90^\circ$，$\mathbf e_1\mapsto (2,0)^T\mapsto(0,2)^T$；交换顺序，$\mathbf e_1\mapsto(0,1)^T\mapsto(0,1)^T$。

### 0.2 相容、张满与唯一性

第 5–7 条用同一张较小的数字板：

$$
A=\begin{bmatrix}1&2&1\\2&4&2\end{bmatrix},
\qquad
\left[\begin{array}{ccc|c}1&2&1&b_1\\2&4&2&b_2\end{array}\right]
\xrightarrow{R_2\gets R_2-2R_1}
\left[\begin{array}{ccc|c}1&2&1&b_1\\0&0&0&b_2-2b_1\end{array}\right].
$$

#### 5. 指定的目标能不能拼出

**前提**　固定 $\mathbf b\in\mathbb R^m$，取 $T(\mathbf x)=A\mathbf x$。

$$
\exists\,\mathbf x:\ A\mathbf x=\mathbf b
\iff \mathbf b\text{ 是各列的线性组合}
\iff \mathbf b\in\operatorname{Col}A
\iff \mathbf b\in\operatorname{range}T.
$$

第一个等价来自 $A\mathbf x=\sum_j x_j\mathbf a_j$，后两步分别用列空间（column space）和值域（range）的定义。**做题**　化简 $[A\mid\mathbf b]$。本例相容条件是 $b_2=2b_1$，所以 $(1,2)^T$ 可达，$(0,1)^T$ 无原像。

#### 6. 能不能拼出每个目标

**前提**　现在要求对 $\mathbb R^m$ 的**每个**右端都成立。

$$
\begin{aligned}
\forall\,\mathbf b\in\mathbb R^m,\ \exists\,\mathbf x:\ A\mathbf x=\mathbf b
&\iff \operatorname{Col}A=\mathbb R^m
\iff T:\mathbb R^n\to\mathbb R^m\text{ 满射（surjective）}\\
&\iff \text{每行有主元}
\iff \operatorname{rank}A=m .
\end{aligned}
$$

每行有主元时可对任意右端回代。若阶梯形 $EA$ 的第 $i$ 行全零，取 $\mathbf b=E^{-1}\mathbf e_i$，化简后该行就是 $0=1$。**做题**　只化简系数板并数主元行。本例秩为 $1<2$，所以张不满 $\mathbb R^2$。

#### 7. 拼得出来时，配法是否唯一

**前提**　要用「唯一解」描述一个固定右端，先确认它相容。

$$
\begin{aligned}
A\mathbf x=A\mathbf y&\iff A(\mathbf x-\mathbf y)=\mathbf0,\\
\operatorname{Nul}A=\{\mathbf0\}
&\iff \text{各列线性无关（linearly independent）}\\
&\iff \text{每列有主元}
\iff \text{无自由变量}
\iff \operatorname{rank}A=n
\iff T\text{ 单射（injective）}.
\end{aligned}
$$

**做题**　解 $A\mathbf x=0$，找自由列。本例 $x_1=-2x_2-x_3$，所以 $\mathbf h=(-2,1,0)^T$ 是非零齐次解。对可达的 $\mathbf b=(1,2)^T$，$(1,0,0)^T$ 与 $(1,0,0)^T+\mathbf h=(-1,1,0)^T$ 都是解。

| 矩阵 | 主元条件 | 结论 |
|---|---|---|
| $[1\ 1]$ | 每行有主元，第 2 列无主元 | 满射，各列相关 |
| $\begin{bmatrix}1\\0\end{bmatrix}$ | 每列有主元，第 2 行无主元 | 各列无关，张不满 $\mathbb R^2$ |

##### 专项判据：如何判断 $A\mathbf x=\mathbf0$ 有非平凡解？

**前提**　$A\in\mathbb R^{m\times n}$，平凡解（trivial solution）$\mathbf x=\mathbf0$ 永远存在。记 $r=\operatorname{rank}A$。

$$
\boxed{\exists\,\mathbf x\ne\mathbf0:\ A\mathbf x=\mathbf0
\iff r<n
\iff n-r>0
\iff \text{至少一列无主元}.}
$$

**计算算法（非平凡解判定）。**

1. 数原矩阵的列数 $n$。若 $n>m$，则 $r\le m<n$，直接判定有非平凡解。
2. 其余情况把系数矩阵 $A$ 化到 **REF（row echelon form）**，数每个非零行的首个非零格，共 $r$ 个主元。
3. 比较 $r$ 与 $n$：$r<n$ 则有非平凡解及无穷多解（有自由变量）；$r=n$ 则只有平凡解。只判断时 REF 已足够，主元的值可以不是 $1$。
4. 若还要求一个非平凡解，令某个自由变量为 $1$、其余自由变量为 $0$，从 REF 最后一条非零行往上回代。若要求全部解或零空间的基，可继续化到 RREF，再按自由变量拆成参数向量。

例如

$$
A=\begin{bmatrix}1&2&3\\2&4&7\\3&6&10\end{bmatrix}
\xrightarrow{\substack{R_2\leftarrow R_2-2R_1\\R_3\leftarrow R_3-3R_1}}
\begin{bmatrix}1&2&3\\0&0&1\\0&0&1\end{bmatrix}
\xrightarrow{R_3\leftarrow R_3-R_2}
\begin{bmatrix}\boxed{1}&2&3\\0&0&\boxed{1}\\0&0&0\end{bmatrix}.
$$

$r=2<3=n$，故有非平凡解。第 $2$ 列自由，取 $x_2=1$，第二行给 $x_3=0$，第一行给 $x_1=-2$，得到 $\mathbf x=(-2,1,0)^T$。直接乘回 $A\mathbf x=\mathbf0$。

**哪些判断共用 $A\mathbf x=\mathbf0$？**

对任意 $m\times n$ 矩阵 $A$，设 $T:\mathbb R^n\to\mathbb R^m,\ T(\mathbf x)=A\mathbf x$。

| 题目问法 | 只有平凡解 | 有非平凡解 |
|---|---|---|
| 线性无关（Linear Independence） | 各列线性无关 | 各列线性相关 |
| 单射（One-to-One） | 是 | 否 |
| 零空间（Null Space） | $\operatorname{Nul}A=\{\mathbf0\}$ | 包含非零向量 |
| 零空间维数（Nullity） | $0$ | $>0$ |
| $A\mathbf x=\mathbf b$ 的解是否唯一（已知有解） | 唯一解 | 无穷多解 |

**对于 $n\times n$ 方阵 $A$，还可以用同一个计算判断以下事项。**

| 题目问法 | 只有平凡解 | 有非平凡解 |
|---|---|---|
| 是否可逆（Invertible） | 是 | 否 |
| 是否满射（Onto） | 是 | 否 |
| 各列是否构成 $\mathbb R^n$ 的基（Basis） | 是 | 否 |
| 行列式（Determinant） | $\det A\ne0$ | $\det A=0$ |
| $0$ 是否为特征值（Eigenvalue） | 否 | 是 |

对于一般矩形矩阵，满射要检查每行有无主元。判断一组向量是否为目标子空间的基，还需确认向量属于该空间且张成目标空间；若向量个数恰好等于目标空间的维数，线性无关即可推出它们构成基。

判断其他数 $\lambda$ 是否为方阵 $A$ 的特征值时，将系数矩阵换成 $A-\lambda I$，使用同样的齐次方程判定：

$$
\boxed{\lambda\text{ 是特征值}\iff (A-\lambda I)\mathbf x=\mathbf0\text{ 有非平凡解}}.
$$

对角化也利用最后一条对应的齐次计算：对已求出的每个 $\lambda$，数 $A-\lambda I$ 的自由变量，即 $\dim E_\lambda$，再检查能否凑齐 $n$ 个线性无关的特征向量。

##### 专项判据：哪些知识点共用 $A\mathbf x=\mathbf b$ 的有解判断？

**固定一个右端** $\mathbf b\in\mathbb R^m$，设 $T(\mathbf x)=A\mathbf x$。

| 题目问法 | 有解（Consistent） | 无解（Inconsistent） |
|---|---|---|
| $\mathbf b$ 是否为各列的线性组合（Linear Combination） | 是 | 否 |
| $\mathbf b$ 是否属于各列的张成空间（Span） | 是 | 否 |
| $\mathbf b$ 是否属于 $\operatorname{Col}A$（Column Space） | 是 | 否 |
| $\mathbf b$ 是否属于变换 $T$ 的值域（Range） | 是 | 否 |
| $\mathbf b$ 是否存在原像（Preimage） | 是 | 否 |
| $\mathbf b$ 能否用给定向量组表示 | 可以 | 不可以 |
| 给定向量组是否存在拼出 $\mathbf b$ 的表示系数 | 存在 | 不存在 |

$$
\boxed{
\begin{aligned}
A\mathbf x=\mathbf b\text{ 有解}
&\iff\mathbf b\in\operatorname{Col}A\\
&\iff\mathbf b\in\operatorname{Span}\{\mathbf a_1,\ldots,\mathbf a_n\}\\
&\iff\mathbf b\in\operatorname{Range}T
\end{aligned}}
$$

**对所有右端的存在性**　以下四项互相等价。

| 题目问法 | 等价条件 |
|---|---|
| 各列是否张成 $\mathbb R^m$（Span） | 对任意 $\mathbf b\in\mathbb R^m$，方程都有解 |
| 是否满射（Onto） | 每个输出都至少存在一个原像 |
| $\operatorname{Col}A$ 是否等于 $\mathbb R^m$ | 列空间覆盖整个输出空间 |
| 是否满行秩（Full Row Rank） | $\operatorname{rank}A=m$ |

$$
\boxed{\forall\mathbf b\in\mathbb R^m,\ \exists\mathbf x:\ A\mathbf x=\mathbf b
\iff A\text{ 每行有主元}}
$$

**计算算法（相容性判定）**　给定一个右端时，将增广矩阵（Augmented Matrix）$[A\mid\mathbf b]$ 化到 REF，检查有没有 $[0\ \cdots\ 0\mid c]$（$c\ne0$）。

$$
\begin{aligned}
\text{有矛盾行}&\iff\operatorname{rank}[A\mid\mathbf b]>\operatorname{rank}A\iff\text{无解},\\
\text{无矛盾行}&\iff\operatorname{rank}[A\mid\mathbf b]=\operatorname{rank}A\iff\text{有解}.
\end{aligned}
$$

例如

$$
\left[\begin{array}{ccc|c}1&2&1&b_1\\2&4&2&b_2\end{array}\right]
\xrightarrow{R_2\leftarrow R_2-2R_1}
\left[\begin{array}{ccc|c}1&2&1&b_1\\0&0&0&b_2-2b_1\end{array}\right].
$$

$$
\boxed{A\mathbf x=\mathbf b\text{ 有解}\iff b_2=2b_1}.
$$

故 $(1,2)^T\in\operatorname{Col}A$，而 $(1,3)^T\notin\operatorname{Col}A$。

##### $A\mathbf x=\mathbf b$ 与 $A\mathbf x=\mathbf0$ 总对照

| 比较项 | $A\mathbf x=\mathbf b$ | $A\mathbf x=\mathbf0$ |
|---|---|---|
| 核心问题 | 能否拼出目标（存在性，Existence） | 已有解时，配法是否唯一（Uniqueness） |
| 对应空间 | $\operatorname{Col}A$ | $\operatorname{Nul}A$ |
| 核心判据 | 增广矩阵有无矛盾行 | 系数矩阵有无自由变量 |
| 对应线性变换 | 满射（Onto）：对所有 $\mathbf b$ 有解 | 单射（One-to-One）：齐次方程只有零解 |
| 主元口诀 | 每 **行**有主元 $\iff$ 每个右端都能拼出 | 每 **列**有主元 $\iff$ 每个可达右端的配法唯一 |

基（Basis）的两个条件由此对应：张成保证存在性，线性无关保证唯一性。

### 0.3 零空间、基与秩

#### 8. 齐次解、零空间与非齐次通解

$$
\operatorname{Nul}A=\ker T=\{\mathbf h:A\mathbf h=\mathbf0\},
\qquad
A\mathbf h_1=A\mathbf h_2=0\ \Longrightarrow\ A(s\mathbf h_1+t\mathbf h_2)=0.
$$

第一式定义零空间／核（null space / kernel），第二式说明它对线性组合封闭，且 $\mathbf0\in\operatorname{Nul}A$。**前提与用法**　先找到相容方程的特解（particular solution）$\mathbf x_p$，再求齐次方向：

$$
A\mathbf x=A\mathbf x_p=\mathbf b
\iff A(\mathbf x-\mathbf x_p)=\mathbf0
\iff \mathbf x\in\mathbf x_p+\operatorname{Nul}A.
$$

#### 9. 基与坐标是唯一表示的两面

**前提**　$\mathcal B=(\mathbf v_1,\ldots,\mathbf v_d)$ 是 $H$ 中有固定顺序的向量组，记 $P_{\mathcal B}=[\mathbf v_1\ \cdots\ \mathbf v_d]$。

$$
\mathcal B\text{ 是 }H\text{ 的基（basis）}
\iff
\underbrace{\operatorname{Col}P_{\mathcal B}=H}_{\text{存在}}
\quad\text{且}\quad
\underbrace{\operatorname{Nul}P_{\mathcal B}=\{\mathbf0\}}_{\text{唯一}}
\iff
\forall\,\mathbf x\in H,\ \exists!\,\mathbf c:\ P_{\mathcal B}\mathbf c=\mathbf x .
$$

**做题**　解 $P_{\mathcal B}\mathbf c=\mathbf x$ 得坐标向量（coordinate vector）$[\mathbf x]_{\mathcal B}=\mathbf c$。对 $H$ 中恰好 $\dim H$ 个向量，基定理（basis theorem）允许只证张成或无关。例：$\mathbf x=2\mathbf v_1-\mathbf v_2$ 时，换基顺序 $(\mathbf v_1,\mathbf v_2)\to(\mathbf v_2,\mathbf v_1)$，坐标从 $(2,-1)^T$ 换成 $(-1,2)^T$。

#### 10. 同一次消元怎样读出两组基

**前提**　$U=EA$ 是阶梯形，$E$ 可逆。$U\mathbf c=0\iff A\mathbf c=0$，所以同一组列权重在两张板上具有相同的依赖关系。

| 对象 | 操作 | 得到的数量 |
|---|---|---|
| $\operatorname{Col}A$ 的基 | 在 $U$ 圈主元列号，回 **$A$** 取对应原列 | 主元数 $r=\operatorname{rank}A$ |
| $\operatorname{Nul}A$ 的基 | 解 $U\mathbf x=0$，每次将一个自由变量设为 $1$、其余设为 $0$ | 自由变量数 $n-r=\operatorname{nullity}A$ |

主元列在阶梯形中无关且张成列空间。齐次方向在自由变量分量上组成单位阵，故无关且能生成全部解。**核对**　秩–零化度定理（rank–nullity theorem）给出 $r+(n-r)=n$。本例 $\operatorname{Col}A=\operatorname{Span}\{(1,2)^T\}$，化简后的列空间是 $\operatorname{Span}\{(1,0)^T\}$；两个空间用的是同一个主元**列号**。

### 0.4 方阵、行列式、特征值与换基

#### 11. 方阵可逆的等价判据

**前提**　$A\in\mathbb R^{n\times n}$。可逆矩阵定理（Invertible Matrix Theorem）可沿两条链记：

$$
\begin{aligned}
A\text{ 可逆}
&\iff \operatorname{RREF}(A)=I_n
\iff \operatorname{rank}A=n
\iff \det A\ne0
\iff 0\text{ 不是特征值},\\
\operatorname{rank}A=n
&\iff \text{每列有主元／单射}
\iff \text{每行有主元／满射}\\
&\iff \text{原列构成 }\mathbb R^n\text{ 的基}
\iff \forall\,\mathbf b\in\mathbb R^n,\ \exists!\,\mathbf x:\ A\mathbf x=\mathbf b .
\end{aligned}
$$

方阵行列数同为 $n$，所以两个满主元条件等价。消元后对角积非零等价于满主元。$\lambda=0$ 是特征值当且仅当 $A\mathbf v=0$ 有非零解。**做题**　三角阵先看对角格。已知同阶 $BA=I$ 时，$A\mathbf x=0\Rightarrow \mathbf x=BA\mathbf x=0\Rightarrow A$ 可逆，故 $B=A^{-1}$。

#### 12. 求逆的三种看法

**前提**　$A$ 为可逆方阵。令 $E=E_k\cdots E_1$，其中 $E_i$ 是按执行顺序编号的初等矩阵（elementary matrices）。

$$
AX=I\iff A\mathbf x_j=\mathbf e_j\quad(\forall j),
\qquad
[A\mid I]\longmapsto[EA\mid E]=[I\mid A^{-1}].
$$

**做题**　求整张逆矩阵用增广法，只求第 $j$ 列就解单位右端 $\mathbf e_j$。先做的 $E_1$ 最靠近 $A$。$AX=B\Rightarrow X=A^{-1}B$，$XA=B\Rightarrow X=BA^{-1}$。

#### 13. 行列式的计算与几何含义

**前提**　$A$ 为方阵。若用消元求值，设换行 $s$ 次，非零行倍乘因子的积为 $C$，最后得到三角阵 $U$。

$$
\det A=\sum_j a_{ij}(-1)^{i+j}\det A_{ij}
=\frac{(-1)^s}{C}\prod_i u_{ii}.
$$

第一式是沿第 $i$ 行的代数余子式展开（cofactor expansion）。第二式来自 $\det U=(-1)^sC\det A$；三角阵沿只有一个可能非零项的边逐阶展开，得到 $\det U=\prod_i u_{ii}$。二维中，$|\det A|$ 是面积缩放倍率，符号记录取向（orientation）。

**做题**　零多就展开，三角阵就乘对角格，一般矩阵可造零再还原符号和倍数。例：$\det\begin{bmatrix}0&1\\1&0\end{bmatrix}=-1$，面积倍率为 $1$，取向翻转。

#### 14. 特征向量、齐次方程与特征方程

**前提**　$A$ 为方阵，固定 $\lambda$，候选特征向量（eigenvector）须非零。

$$
\begin{aligned}
\exists\,\mathbf v\ne0:\ A\mathbf v=\lambda\mathbf v
&\iff \exists\,\mathbf v\ne0:\ (A-\lambda I)\mathbf v=0
\iff \det(A-\lambda I)=0,\\
E_\lambda&=\operatorname{Nul}(A-\lambda I),\qquad
\operatorname{GM}(\lambda)=\dim E_\lambda=n-\operatorname{rank}(A-\lambda I).
\end{aligned}
$$

**做题**　先用特征方程（characteristic equation）求根及代数重数（algebraic multiplicity），再只从对角格减该根，解齐次方程求特征空间（eigenspace）及几何重数（geometric multiplicity）。例：$\begin{bmatrix}2&1\\0&2\end{bmatrix}$ 与 $2I_2$ 的根 $2$ 都有 AM $2$，对应的 GM 分别是 $1$ 和 $2$。

#### 15. 相似、换基与对角化

**前提**　$P$ 是由新基向量作列的可逆方阵。实对角化（diagonalization）要求能选出一组实特征向量基。

$$
\underbrace{\mathbf c\xrightarrow{P}P\mathbf c\xrightarrow{A}AP\mathbf c\xrightarrow{P^{-1}}P^{-1}AP\mathbf c}_{\text{输入、输出都用新基的坐标记录}}
\quad\Longrightarrow\quad B=P^{-1}AP .
$$

$$
A\mathbf v_j=\lambda_j\mathbf v_j\quad(\forall j)
\iff AP=PD
\iff A=PDP^{-1},
\qquad A^k=PD^kP^{-1}\quad(k\ge0).
$$

幂公式来自相邻的 $P^{-1}P=I$。**做题**　各特征空间取基，凑齐 $n$ 个独立特征向量，按列顺序排 $P,D$，用 $AP=PD$ 验证。特征多项式在所用数域完全分解时，能凑齐等价于每个根都满足 GM＝AM。

| 易混关系 | 一眼可查的例子 |
|---|---|
| 行等价（row equivalence）与相似（similarity） | $[2]\sim[1]$ 可用行倍乘得到，两者特征值不同，所以不相似。 |
| 可逆与可对角化 | $\operatorname{diag}(0,1)$ 已经对角化但不可逆；$\begin{bmatrix}2&1\\0&2\end{bmatrix}$ 行列式为 $4$，但 GM 为 $1$，不可对角化。 |

### 定义、条件与写法

- [ ] 能写出同一系统的方程组、增广矩阵、向量方程、矩阵方程四种形式。能写三种行变换及其逆操作。
- [ ] 能用 REF、RREF 的条件逐条识别主元，区分零行与矛盾行。含参数分母为零时能另开一支求解。
- [ ] 能由主元或秩判断解的数目，解释为什么任意右端相容看行、无关看列。能写出 $\mathbf x_p+\mathbf x_h$ 并证明解集公式的两个方向。
- [ ] 能写 $\operatorname{Span}$ 与线性无关的定义。会给一个非平凡依赖关系，也会辨别“$\mathbf b$ 在 span 里”与“这些列张满空间”两种问法。
- [ ] 能用叠加原理证明线性，或用具体输入反驳线性。从 $T(\mathbf e_j)$ 求标准矩阵，能解释复合顺序与列的意义。
- [ ] 能用 $A\mathbf x=\mathbf0$ 判单射、用 $A\mathbf x=\mathbf b$ 对任意右端的相容性判满射。能各举一个只单射或只满射的矩形例子。
- [ ] 能判断矩阵乘积是否有定义，按行列计算、分列求解、区分内积与外积。记得转置和乘积逆要反序。
- [ ] 能从正确的一侧乘逆矩阵解 $AX=B$、$XA=B$、$AXB=C$。会求二阶逆与 $[A\mid I]$；能写出初等矩阵乘积及其逆序关系。
- [ ] 能从可逆矩阵定理任取一条推出另一条，尤其是“单边逆”“非零行列式”“零不是特征值”。应用时先确认 $A$ 为方阵。
- [ ] 能逐条检验子空间条件。给定参数式或齐次约束式，能选择相应方法求基。
- [ ] 能同时写出 $\operatorname{Col}A$ 和 $\operatorname{Nul}A$ 的基，分别核对向量分量数。列空间取原矩阵的列，零空间从齐次解读。
- [ ] 能求 $[\mathbf x]_{\mathcal B}$、由坐标还原 $\mathbf x$、解释基的存在性和唯一性。应用基定理时先确认向量属于 $H$，且数量恰为 $\dim H$。
- [ ] 能用 $\operatorname{rank}A+\operatorname{nullity}A=n$ 与 $\operatorname{rank}A\le\min(m,n)$ 算维数和判可行性。能给出秩不满足可加性的反例。
- [ ] 能写 $M_{ij}$、$C_{ij}$、$a_{ij}C_{ij}$，按最省的一行或列降阶。消元时能解释每个符号与倍乘因子的来源。
- [ ] 能区分一行乘 $c$ 与整阵乘 $c$，会使用 $\det(AB)$、$\det(A^T)$、$\det(A^{-1})$。会把有向面积转为实际面积。
- [ ] 能用 $A\mathbf v=\lambda\mathbf v$ 验证对应关系，用 $\det(A-\lambda I)=0$ 求根，用 $E_\lambda$ 的基表达全部方向，且知道零向量在空间里。
- [ ] 能分开算 AM 和 GM。能用 $B=P^{-1}AP$ 证明相似，也能用 GM、秩或行列式不同来否定相似。
- [ ] 能按所用数域判断对角化，把 $P$ 的每列和 $D$ 的对角元一一对齐，用 $AP=PD$ 验算，说明 $PD^kP^{-1}$ 对 $k=0$、正整数、负整数分别需要什么条件。

### 做过的题怎么复盘

| 容易卡住的地方 | 复做时写出的中间量 | 原记录 |
|---|---|---|
| 右端参数一变，相容性也变 | 同一行的系数和右端一起变；系数零行对右端给出条件 | Quiz 1 Q9 |
| 把外积看成点积 | 先写大小 $(n\times1)(1\times n)$，再按 $u_iv_j$ 计算 | 期中错题 Q3 |
| 解矩阵方程时移因子产生符号、顺序错误 | 写出从哪侧乘逆，保留括号，再一步步消去 | 期中错题 Q9、Q18 |
| 用同一个主元判据回答 span 和无关 | 在矩阵上分别圈出哪些**行**、哪些**列**有主元 | 期中错题 Q19–Q22 |
| 同一个重根只有一条独立方向 | 用参数式写出 $E_\lambda$ 的基，并把基的个数与 AM 对比 | Assignment 11、课堂对照例题 |

### 对照课程资料

| 知识板块 | 课程笔记 | 作业与记录 |
|---|---|---|
| 方程组、向量与线性无关 | [§1.1](../lecture01/) · [§1.2](../lecture02/) · [§1.3–1.4](../lecture03/) · [§1.5、1.7](../lecture04/) | Assignment 1 · 2 · 3 · 4 |
| 线性变换与矩阵 | [§1.8–1.9](../lecture05/) · [§2.1–2.2](../lecture06/) · [§2.2–2.3](../lecture07/) | Assignment 5 · 6 · 7 |
| 子空间、维数与秩 | [§2.8](../lecture08/) · [§2.9](../lecture09/) | Assignment 8 |
| 行列式 | [§3.1](../lecture10/) · [§3.2](../lecture11/) | Assignment 9 v2 · Assignment 10 |
| 特征值、相似与对角化 | [§5.1–5.2](../lecture12/) · §5.3 | Assignment 11 |
| 已做测验与期中复盘 | Practice Quizzes 1–3 · 期中答题记录 | 期中错题分析 |

## 按题目找方法

| 题目在问什么 | 第一行写什么 | 最后交什么 |
|---|---|---|
| 方程是否有解、解几个 | 化简 $[A\mid\mathbf b]$ | 相容条件、解的数目或完整参数解 |
| $\mathbf b$ 能否由若干向量组合 | 向量作列，解 $A\mathbf x=\mathbf b$ | 系数或矛盾行 |
| 一组向量能否张满、是否无关 | 向量作列，化简 $A$ | 张满看主元**行**，无关看主元**列** |
| 求列空间、零空间的基 | 化简 $A$，标出主元列与自由变量 | 列空间取原列，零空间取齐次参数方向 |
| 给定变换求矩阵 | 先求各 $T(\mathbf e_j)$ | 把像依次拼成列 |
| 求逆或解矩阵方程 | 写乘法方向，或化简 $[A\mid I]$ | 逆矩阵或未知矩阵，回乘核验 |
| 求行列式 | 先查三角结构，再找零多的行列 | 一个数，注明换行与倍乘因子 |
| 求特征值、特征空间 | 求 $\det(A-\lambda I)$，再解 $(A-\lambda I)\mathbf v=\mathbf0$ | 特征值、重数、各空间的基 |
| 求对角化或高次幂 | 比较各特征空间维数与根的重数 | $P,D$，验 $AP=PD$，再用 $PD^kP^{-1}$ |

[方程组](#systems) · [向量与线性无关](#vectors) · [线性变换](#transformations) · [矩阵与逆](#matrices) · [子空间、基与秩](#spaces) · [行列式](#determinants) · [特征值与相似](#eigenvalues) · [对角化](#diagonalization) · [考前清单与资料索引](#checklist)

<a id="systems"></a>
## 1. 线性方程组、消元与解集

### 1.1 方程、矩阵与等价变换

**线性方程（linear equation）**形如 $a_1x_1+\cdots+a_nx_n=b$。在一个**线性方程组（system of linear equations）**里，所有方程共用同一组未知数，解是同时满足所有方程的向量。用同一个未知数顺序把系数写成**系数矩阵（coefficient matrix）** $A=[a_{ij}]$，右端写成 $\mathbf b$，两者合成**增广矩阵（augmented matrix）** $[A\mid\mathbf b]$。缺项填零。解集相同的两个方程组是**等价方程组（equivalent systems）**。

| 初等行变换（elementary row operation） | 写法 | 为什么保留解集 |
|---|---|---|
| 换行（row interchange） | $R_i\leftrightarrow R_j$ | 交换方程顺序，再交换即可恢复 |
| 倍乘（row scaling） | $R_i\leftarrow cR_i$，$c\ne0$ | 两边同乘非零数，逆操作乘 $\frac{1}{c}$ |
| 行替换（row replacement） | $R_i\leftarrow R_i+cR_j$，$i\ne j$ | 用另一条仍然保留的方程作加法，逆操作减去 $cR_j$ |

两个矩阵能通过一串初等行变换互相得到，称为**行等价（row equivalent）**。解方程组时对增广矩阵的整行做运算，右端 $\mathbf b$ 同步改变。先自上而下消去主元下方得到阶梯形并回代，叫**高斯消元（Gaussian elimination）**。再向上消去主元上方并把主元归一，可得到行最简形，这是 **Gauss–Jordan elimination**。

### 1.2 REF、RREF 与主元

**行阶梯形（row echelon form, REF）**满足三条：零行在底部，每个更低非零行的首个非零元都在上一行的首个非零元右边，每个首非零元下方全为零。**行最简形（reduced row echelon form, RREF）**还要求每个首元是 $1$，并且是所在列唯一的非零元。同一个矩阵的 REF 可以有多个，RREF 唯一。

**主元位置（pivot position）**由 RREF 的首个 $1$ 的位置确定，所在列叫**主元列（pivot column）**。REF 中的首元也能定位同一组主元位置。系数矩阵主元列对应**基本变量（basic variable）**，其余变量是**自由变量（free variable）**。增广列的主元对应矛盾行。

| $[A\mid\mathbf b]$ 消元结果 | 结论与最后写法 |
|---|---|
| 有 $[0\ \cdots\ 0\mid d]$，$d\ne0$ | $0=d$，不相容（inconsistent），无解 |
| 无矛盾且系数列都有主元 | 相容（consistent），唯一解 |
| 无矛盾且有自由变量 | 相容，无穷多解。给每个自由变量独立参数，回代基本变量 |

秩版本是 $A\mathbf x=\mathbf b$ 相容 $\Longleftrightarrow\operatorname{rank}A=\operatorname{rank}[A\mid\mathbf b]$。固定右端时，系数矩阵里出现零行只说明少了一条独立约束，仍需读同一行的增广项。右端任意都相容，才需要系数矩阵**每一行**都有主元。

**含参数题通式。** 消到形如 $p(h)x_j=q(h)$ 时，分 $p(h)\ne0$ 与 $p(h)=0$。前者用 $x_j=\frac{q(h)}{p(h)}$ 消元，后者代回检查 $q(h)$：非零则矛盾，为零则靠其余主元确定解集。若消元时已经除过含参数的式子，记下它的零点并单独重算。

**Quiz 1 Q9。** 第三行系数正好是第一行的相反数。做 $R_3\leftarrow R_3+R_1$ 后，最后一条方程成为 $0=k+10$。因此 $\boxed{k=-10}$。此时前两行仍独立，所以第三行是唯一需要检查的相容条件。

### 1.3 齐次解、特解与参数向量式

**齐次方程组（homogeneous system）** $A\mathbf x=\mathbf0$ 总有**平凡解（trivial solution）** $\mathbf x=\mathbf0$。有自由变量 $\Longleftrightarrow$ 存在**非平凡解（nontrivial solution）**。若 $A\mathbf x=\mathbf b$ 相容，任选一个**特解（particular solution）** $\mathbf x_p$，所有解为

$$
\mathbf x=\mathbf x_p+\mathbf x_h,\qquad \mathbf x_h\in\operatorname{Nul}A.
$$

这是**参数向量形式（parametric vector form）**的来源。任意解 $\mathbf x$ 与 $\mathbf x_p$ 满足 $A(\mathbf x-\mathbf x_p)=\mathbf b-\mathbf b=\mathbf0$。反过来，对任何齐次解都有 $A(\mathbf x_p+\mathbf x_h)=\mathbf b+\mathbf0$。因此齐次解集给出可移动的方向，特解决定从哪里开始。几何上，有解的非齐次系统把同一个齐次解集平移到 $\mathbf x_p$，可以是一点、一条直线或更高维的仿射集合（affine set）。$\mathbf b\ne\mathbf0$ 时平移后的解集不经过原点。

**写法。** 先找自由变量 $s_1,\ldots,s_k$，按分量写出所有未知数。把常数项组成 $\mathbf x_p$，把每个参数的系数组成一个向量 $\mathbf v_i$，得到 $\mathbf x=\mathbf x_p+s_1\mathbf v_1+\cdots+s_k\mathbf v_k$，并注明 $s_i\in\mathbb R$。

### 例 1｜判断哪些右端有解，再写出全部解（Assignment 4，§1.5 Q2）

$$
A=\begin{bmatrix}2&-6&-6&18\\3&-9&-9&27\end{bmatrix},\qquad
\mathbf b=(b_1,b_2)^T.
$$

1. **Eliminate the second row.** Apply $R_2\leftarrow R_2-\frac{3}{2}R_1$. The second equation becomes $0=b_2-\frac{3}{2}b_1$.
2. **Read the first equation.** When $b_2=\frac{3}{2}b_1$, divide the first row by $2$ to obtain $x_1-3x_2-3x_3+9x_4=\frac{b_1}{2}$.
3. **Choose the free variables.** Let $x_2=s,\ x_3=t,\ x_4=u$ and solve for $x_1$.

**答案**

$$
\boxed{b_2=\frac{3}{2}b_1}
\qquad
\boxed{\mathbf x=
\begin{bmatrix}\frac{b_1}{2}\\0\\0\\0\end{bmatrix}
+s\begin{bmatrix}3\\1\\0\\0\end{bmatrix}
+t\begin{bmatrix}3\\0\\1\\0\end{bmatrix}
+u\begin{bmatrix}-9\\0\\0\\1\end{bmatrix}},\qquad s,t,u\in\mathbb R.
$$

**中文解析。** 系数的第二行是第一行的 $\frac{3}{2}$ 倍，所以两个方程要同时成立，右端也得有同样的倍数关系。满足条件后只剩一个独立方程，四个未知数中有三个可以自由选。取 $\mathbf b=\mathbf0$ 并令 $(s,t,u)=(1,0,0)$，就得到题目要求的一个非平凡解 $(3,1,0,0)^T$。

<a id="vectors"></a>
## 2. 向量方程、张成与线性无关

### 2.1 同一道题的四种写法

$\mathbb R^n$ 的向量（vector）用 $n$ 个实分量表示。向量相等要求对应分量相等。加法、标量乘法（scalar multiplication）逐分量进行，遵守交换律、结合律和分配律。实平面中可用从原点出发的箭头表示向量，$\mathbf u+\mathbf v$ 是以 $\mathbf u,\mathbf v$ 为邻边的平行四边形的对角线（parallelogram rule）。

设 $A=[\mathbf a_1\ \cdots\ \mathbf a_n]$。下面四种写法描述同一组未知系数 $x_j$：

$$
\begin{array}{rl}
\text{方程组} & \displaystyle\sum_{j=1}^n a_{ij}x_j=b_i,\quad i=1,\ldots,m\\
\text{增广矩阵} & [A\mid\mathbf b]\\
\text{向量方程} & x_1\mathbf a_1+\cdots+x_n\mathbf a_n=\mathbf b\\
\text{矩阵方程} & A\mathbf x=\mathbf b
\end{array}
$$

计算 $A\mathbf x$ 时，可以用**列组合法（column combination rule）**算 $x_1\mathbf a_1+\cdots+x_n\mathbf a_n$，也可以用**行向量法（row-vector rule）**算分量 $(A\mathbf x)_i=\sum_j a_{ij}x_j$。前者便于解释结果落在哪里，后者便于按行计算；$\mathbf x$ 有 $n$ 个分量，结果有 $m$ 个分量。

### 2.2 线性组合、成员判定与张满

**线性组合（linear combination）**是 $\sum_{i=1}^p c_i\mathbf v_i$。让所有 $c_i$ 在实数中任取，得到**张成空间（span）**：

$$
\operatorname{Span}\{\mathbf v_1,\ldots,\mathbf v_p\}
=\left\{\sum_{i=1}^p c_i\mathbf v_i:c_1,\ldots,c_p\in\mathbb R\right\}.
$$

所有生成向量为零时，张成空间是 $\{\mathbf0\}$。一个非零向量张成过原点的直线，两个不成比例的向量张成过原点的平面。这个集合总包含原点，因为可以把所有系数取零。

- **某个 $\mathbf b$ 在不在？** 检查 $[A\mid\mathbf b]$ 是否相容。相容时，一组解就是一组表示系数。同一个 $\mathbf b$ 可能有不同系数。
- **是否张满 $\mathbb R^m$？** $A\mathbf x=\mathbf b$ 对**每个** $\mathbf b\in\mathbb R^m$ 都相容 $\Longleftrightarrow$ 每个 $\mathbf b$ 都可由原列组合 $\Longleftrightarrow\operatorname{Col}A=\mathbb R^m\Longleftrightarrow A$ 每行有主元。理由是每行有主元就不会出现左侧全零的方程；若有零行，则行变换可逆，可以选一个右端让该行化简后的右端非零。
- **刻画哪些 $\mathbf b$ 可达？** 在 $[A\mid\mathbf b]$ 中保留 $b_i$ 为符号，写出系数零行对右端的条件。也可直接写 $\mathbf b$ 在原列的张成空间里。

### 2.3 线性无关与线性相关

$\{\mathbf v_1,\ldots,\mathbf v_p\}$ **线性无关（linearly independent）**，是指

$$
c_1\mathbf v_1+\cdots+c_p\mathbf v_p=\mathbf0\quad\Longrightarrow\quad c_1=\cdots=c_p=0.
$$

若存在一组**不全为零**的系数使等式成立，就**线性相关（linearly dependent）**。这些系数给出依赖关系（dependence relation）。任选一个非零系数 $c_j$ 并移项，即可把对应向量写成其余向量的组合；反过来，此种表示移到同一边就得到非平凡关系。若集合有序且首向量非零，可选非零系数中下标最大的一个，把该向量写成在它之前的向量的组合。

**常考速判。** 含零向量、重复向量或成比例的两个向量，都会相关。两个非零向量无关当且仅当不成比例。$\mathbb R^m$ 中超过 $m$ 个向量必相关，因为系数矩阵的列数大于行数，必有自由变量。少于 $m$ 个向量也可能相关，要按定义或主元判断。

**解题通式。** 按题目顺序把向量作列组成 $A$，解 $A\mathbf c=\mathbf0$。每列有主元，只有零系数，故无关。若题目还要写一条关系，就取一个自由变量为 $1$、其余自由变量为 $0$，算出完整系数再写成向量等式。所有表示的唯一性来自这个判据：若 $A\mathbf c=A\mathbf d$，差向量 $\mathbf c-\mathbf d$ 落在零空间中。

### 例 2｜用矩阵乘法读出线性组合（Quiz 1 Q13）

**Compute by rows.** For $A=\begin{bmatrix}6&6&5\\-9&-7&0\end{bmatrix}$ and $\mathbf x=(-2,3,-2)^T$,

$$
A\mathbf x=\begin{bmatrix}
6(-2)+6(3)+5(-2)\\
(-9)(-2)+(-7)(3)+0(-2)
\end{bmatrix}=\boxed{\begin{bmatrix}-4\\-3\end{bmatrix}}.
$$

**中文解析。** 同一计算也读作 $-2\mathbf a_1+3\mathbf a_2-2\mathbf a_3=(-4,-3)^T$。所以该右端在列空间里，而且 $(-2,3,-2)^T$ 是一组表示系数。这里有三个输入分量、两个输出分量，符号与维数都能逐项核对。

<a id="transformations"></a>
## 3. 线性变换、标准矩阵与几何操作

### 3.1 线性、像、原像与标准矩阵

变换（transformation）$T:\mathbb R^n\to\mathbb R^m$ 把**定义域（domain）**中的每个输入送到**陪域（codomain）**中的一个输出。$T(\mathbf x)$ 是 $\mathbf x$ 的**像（image）**，满足 $T(\mathbf x)=\mathbf b$ 的所有 $\mathbf x$ 是 $\mathbf b$ 的**原像（preimages）**。所有实际输出构成**值域（range）**，值域可以小于陪域。

$T$ **线性（linear）**指同时满足

$$
T(\mathbf u+\mathbf v)=T(\mathbf u)+T(\mathbf v),\qquad T(c\mathbf u)=cT(\mathbf u).
$$

也可一次证明 $T(c\mathbf u+d\mathbf v)=cT(\mathbf u)+dT(\mathbf v)$，称为**叠加原理（superposition）**。线性必有 $T(\mathbf0)=\mathbf0$，因此 $T(\mathbf0)\ne\mathbf0$ 可直接否定线性。若 $T(\mathbf0)=\mathbf0$，仍需检查加法和数乘，例如 $T(x)=x^2$ 过原点但 $T(2)\ne2T(1)$。

标准基（standard basis）$\mathbf e_1,\ldots,\mathbf e_n$ 是 $I_n$ 的列，每个 $\mathbf x=\sum_jx_j\mathbf e_j$。由线性可知

$$
T(\mathbf x)=\sum_{j=1}^n x_j T(\mathbf e_j)=A\mathbf x,\qquad
A=[T(\mathbf e_1)\ \cdots\ T(\mathbf e_n)].
$$

$A$ 是唯一的**标准矩阵（standard matrix）**。第 $j$ 列是第 $j$ 个输入基向量的像。若题目给了一组非标准输入 $\mathbf u_1,\ldots,\mathbf u_n$ 的像，且输入确实构成基，设 $U=[\mathbf u_1\ \cdots\ \mathbf u_n]$、$Y=[T(\mathbf u_1)\ \cdots\ T(\mathbf u_n)]$，则 $AU=Y$，从右乘 $U^{-1}$ 得 $A=YU^{-1}$。

#### 线性变换与矩阵方程 $A\mathbf x=\mathbf b$

对于任意线性变换 $T:\mathbb R^n\to\mathbb R^m$，存在唯一的标准矩阵 $A\in\mathbb R^{m\times n}$，使得

$$
\boxed{T(\mathbf x)=A\mathbf x=\mathbf b},
\qquad
\underbrace{\mathbf x\in\mathbb R^n}_{\text{输入（input）}}
\xrightarrow{\quad A\quad}
\underbrace{\mathbf b\in\mathbb R^m}_{\text{输出（output）}}.
$$

例如

$$
T\left(\begin{bmatrix}x_1\\x_2\end{bmatrix}\right)
=\begin{bmatrix}2x_1+x_2\\3x_2\end{bmatrix}
=\underbrace{\begin{bmatrix}2&1\\0&3\end{bmatrix}}_A
\begin{bmatrix}x_1\\x_2\end{bmatrix}.
$$

给定输入 $\mathbf x=(1,2)^T$，输出为 $\mathbf b=(4,6)^T$。

**题型对应表**　线性变换的常见计算都可以写成 $A\mathbf x=\mathbf b$。

| 题目 | 已知什么 | 求什么或判断什么 |
|---|---|---|
| 求像（Image） | $A,\mathbf x$ | 求 $\mathbf b=A\mathbf x$ |
| 求原像（Preimage） | $A,\mathbf b$ | 解 $A\mathbf x=\mathbf b$，求所有满足条件的 $\mathbf x$ |
| 求标准矩阵（Standard Matrix） | $T$ 的变换规则 | 求 $A=[T(\mathbf e_1)\ \cdots\ T(\mathbf e_n)]$ |
| 求值域（Range） | $A$ | 所有可能的输出 $\mathbf b$，即 $\operatorname{Col}A$ |
| 求核（Kernel） | $A,\mathbf b=\mathbf0$ | 所有满足 $A\mathbf x=\mathbf0$ 的输入，即 $\operatorname{Nul}A$ |
| 判断单射（One-to-One） | $A$ | $A\mathbf x=\mathbf0$ 是否只有平凡解；同一可达输出是否只有一个输入 |
| 判断满射（Onto） | $A$ | 对每个 $\mathbf b\in\mathbb R^m$，$A\mathbf x=\mathbf b$ 是否有解 |
| 求逆变换（Inverse Transformation） | $T$ 的可逆标准矩阵 $A$ | $\mathbf x=T^{-1}(\mathbf b)=A^{-1}\mathbf b$ |

从数字格子的角度理解，$A$ 的列是拼接时使用的数字列，$\mathbf x$ 是各列的权重表，$T(\mathbf x)=\sum_jx_j\mathbf a_j$ 就是拼接完成后的数字列 $\mathbf b$。

### 3.2 单射、满射与复合

| 性质 | 定义 | 用标准矩阵判定 | 理由 |
|---|---|---|---|
| 单射（one-to-one, injective） | $T(\mathbf u)=T(\mathbf v)\Rightarrow\mathbf u=\mathbf v$ | 每**列**有主元，$\operatorname{Nul}A=\{\mathbf0\}$ | $T(\mathbf u)=T(\mathbf v)$ 等价于 $A(\mathbf u-\mathbf v)=0$ |
| 满射（onto, surjective） | $\forall\mathbf b\in\mathbb R^m,\ \exists\mathbf x:\ T(\mathbf x)=\mathbf b$ | 每**行**有主元，$\operatorname{Col}A=\mathbb R^m$ | 每个右端的方程都要相容 |
| 双射（bijective） | 每个输出恰有一个原像 | 主元数等于 $m$ 也等于 $n$ | 满射给存在，单射给唯一 |

从 $\mathbb R^3$ 到 $\mathbb R^2$ 的坐标投影 $(x,y,z)\mapsto(x,y)$ 满射，但有自由变量 $z$，所以非单射。从 $\mathbb R^2$ 到 $\mathbb R^3$ 的嵌入 $(x,y)\mapsto(x,y,0)$ 单射，但无法得到第三分量非零的输出。线性变换**先**做 $T$（矩阵 $A$），**再**做 $S$（矩阵 $B$）时，$S(T(\mathbf x))=B(A\mathbf x)=(BA)\mathbf x$。

### 3.3 常用几何变换

| 变换 | 向量的像 | 标准矩阵或求法 |
|---|---|---|
| 关于 $x_1$ 轴反射（reflection） | $(x,y)\mapsto(x,-y)$ | $\operatorname{diag}(1,-1)$ |
| 关于 $x_2$ 轴反射 | $(x,y)\mapsto(-x,y)$ | $\operatorname{diag}(-1,1)$ |
| 关于 $y=x$ 反射 | $(x,y)\mapsto(y,x)$ | $\begin{bmatrix}0&1\\1&0\end{bmatrix}$ |
| 关于 $y=-x$ 反射 | $(x,y)\mapsto(-y,-x)$ | $\begin{bmatrix}0&-1\\-1&0\end{bmatrix}$ |
| 中心反射 | $(x,y)\mapsto(-x,-y)$ | $-I_2$ |
| 投影（projection）到 $x_1x_2$ 平面 | $(x,y,z)\mapsto(x,y,0)$ | $\operatorname{diag}(1,1,0)$，输出仍在 $\mathbb R^3$ |
| 绕原点逆时针旋转（counterclockwise rotation）$\theta$ | $\mathbf e_1\mapsto(\cos\theta,\sin\theta)^T$，$\mathbf e_2\mapsto(-\sin\theta,\cos\theta)^T$ | $\begin{bmatrix}\cos\theta&-\sin\theta\\\sin\theta&\cos\theta\end{bmatrix}$ |
| 水平剪切（horizontal shear） | $(x,y)\mapsto(x+ky,y)$ | $\begin{bmatrix}1&k\\0&1\end{bmatrix}$ |
| 沿坐标轴缩放（scaling） | $(x,y)\mapsto(ax,by)$ | $\operatorname{diag}(a,b)$ |

### 例 3｜逐列追踪两次反射（Assignment 5，§1.9 Q3）

1. **Track $\mathbf e_1$.** Reflect across $y=x$: $(1,0)^T\mapsto(0,1)^T$. Reflect this output across the vertical axis: $(0,1)^T\mapsto(0,1)^T$.
2. **Track $\mathbf e_2$.** The same two reflections send $(0,1)^T\mapsto(1,0)^T\mapsto(-1,0)^T$.
3. **Use those images as columns.** The first column gives $\cos\theta=0$, $\sin\theta=1$.

**答案**　$\boxed{A=\begin{bmatrix}0&-1\\1&0\end{bmatrix}}$，即逆时针旋转 $\boxed{\theta=\frac{\pi}{2}\ (90^\circ)}$。

**中文解析。** 第一次反射交换坐标，第二次反射只把当时的横坐标变号，所以整体是 $(x,y)\mapsto(-y,x)$。整列追踪能把几何顺序和矩阵乘法顺序对应起来。先关于纵轴反射再交换坐标，则会得到相反方向的旋转。

<a id="matrices"></a>
## 4. 矩阵运算、逆矩阵与可逆矩阵定理

### 4.1 矩阵大小、乘法、转置与幂

$a_{ij}$ 是第 $i$ 行第 $j$ 列的元素。$A=B$ 要求同尺寸且对应元素相等。加减法要求同尺寸，数乘 $cA=[ca_{ij}]$ 作用于所有元素。**主对角线（main diagonal）**是 $a_{11},a_{22},\ldots$。主对角线外全零的方阵叫**对角矩阵（diagonal matrix）**。$I_n=\operatorname{diag}(1,\ldots,1)$ 是**单位矩阵（identity matrix）**。对 $A$ 为 $m\times n$，有 $I_mA=AI_n=A$。

设 $A$ 为 $m\times n$，$B$ 为 $n\times p$。$AB$ 的大小是 $m\times p$，且有三个等价视角：

$$
(AB)_{ij}=\sum_{k=1}^n a_{ik}b_{kj},\qquad
AB=[A\mathbf b_1\ \cdots\ A\mathbf b_p],\qquad
AB=\sum_{k=1}^n\mathbf a_k B_{k,:}.
$$

第一式取左阵第 $i$ 行与右阵第 $j$ 列做内积（dot product）。第二式把右阵每一列看成单独的输入向量。第三式每一项是左阵一列乘右阵一行的**外积（outer product）**，每项都是 $m\times p$。对列向量 $\mathbf u,\mathbf v\in\mathbb R^n$，$\mathbf u^T\mathbf v$ 是标量，$\mathbf u\mathbf v^T$ 是 $n\times n$，元素为 $u_iv_j$。

- **乘法法则。** 在表达式有定义时，$(AB)C=A(BC)$、$A(B+C)=AB+AC$、$(A+B)C=AC+BC$、$c(AB)=(cA)B=A(cB)$。乘法一般不交换。$A=\operatorname{diag}(1,0)$、$B=\operatorname{diag}(0,1)$ 都非零，但 $AB=0$。矩阵约掉某个因子前，先写出足够条件，如该因子可逆。
- **转置（transpose）。** 若 $A$ 为 $m\times n$，则 $A^T$ 为 $n\times m$，且 $(A^T)_{ij}=a_{ji}$。$(A^T)^T=A$，$(A+B)^T=A^T+B^T$，$(cA)^T=cA^T$，$(AB)^T=B^TA^T$。最后一条可由 $(AB)_{ji}=\sum_k a_{jk}b_{ki}$ 检查。满足 $A^T=A$ 的方阵叫**对称矩阵（symmetric matrix）**，例如 $A^TA$ 与 $AA^T$ 都是对称矩阵。
- **幂（matrix powers）。** 方阵 $A^0=I$，$A^k$ 表示 $k$ 个 $A$ 相乘。正整数指数有 $A^pA^q=A^{p+q}$ 和 $(A^p)^q=A^{pq}$。$A$ 可逆时 $(A^{-1})^k=A^{-k}$。展开 $(A+B)^2=A^2+AB+BA+B^2$，只有 $AB=BA$ 时才能合并两个中间项。$(AB)^2=ABAB$，交换中间两因子需要 $BA=AB$。

**期中 Q3 快练。** 对 $\mathbf u=(-5,7,8)^T$、$\mathbf v=(7,1,-6)^T$，第 $i$ 行是 $u_i\mathbf v^T$。依次用 $-5,7,8$ 乘行向量 $(7,1,-6)$，得
$$
\boxed{\mathbf u\mathbf v^T=\begin{bmatrix}-35&-5&30\\49&7&-42\\56&8&-48\end{bmatrix}}.
$$
单查 $(1,2)$ 项就是 $u_1v_2=-5$。若把左右两个向量调换，则同位置变成 $v_1u_2=49$，所得矩阵是原外积的转置。

### 4.2 逆矩阵的定义、公式与方程

方阵 $A$ **可逆（invertible, nonsingular）**指存在同阶矩阵 $A^{-1}$ 满足 $A^{-1}A=AA^{-1}=I$。若 $B,C$ 都是逆，则 $B=B(AC)=(BA)C=C$，所以逆矩阵唯一。没有逆的方阵称为**奇异矩阵（singular matrix）**。

$$
A=\begin{bmatrix}a&b\\c&d\end{bmatrix},\quad ad-bc\ne0
\quad\Longrightarrow\quad
A^{-1}=\frac{1}{ad-bc}\begin{bmatrix}d&-b\\-c&a\end{bmatrix}.
$$

两个主对角元交换，两个副对角元变号，再乘 $\frac{1}{ad-bc}$。把候选矩阵乘回 $A$ 时，两个非对角元相消，两个对角元都变成 $ad-bc$，得到公式。若 $ad-bc=0$，这个二阶矩阵奇异。

| 形式 | 在相应因子可逆时的解法 |
|---|---|
| $A\mathbf x=\mathbf b$ | 左乘 $A^{-1}$ 得 $\mathbf x=A^{-1}\mathbf b$，解唯一 |
| $AX=B$ 或 $XA=B$ | 分别左乘、右乘，得到 $X=A^{-1}B$ 或 $X=BA^{-1}$ |
| $AXB=C$ | 先左乘 $A^{-1}$，再右乘 $B^{-1}$，得 $X=A^{-1}CB^{-1}$ |
| $AB=AC$ 或 $BA=CA$ | 分别从含 $A$ 的那一侧乘 $A^{-1}$，得 $B=C$ |

**逆的运算律。** $(A^{-1})^{-1}=A$，$(A^T)^{-1}=(A^{-1})^T$，$(cA)^{-1}=\frac{1}{c} A^{-1}$（$c\ne0$），$(AB)^{-1}=B^{-1}A^{-1}$。最后一个式子通过 $(AB)(B^{-1}A^{-1})=A(BB^{-1})A^{-1}=I$ 检验。乘积有多个因子时全部逆序，如 $(ABC)^{-1}=C^{-1}B^{-1}A^{-1}$。

### 4.3 初等矩阵与增广求逆

**初等矩阵（elementary matrix）** $E$ 是对 $I_m$ 做一次初等行变换得到的矩阵。左乘 $EA$ 对 $A$ 实施对应行变换。每种变换都可逆，$E^{-1}$ 对应逆操作：再换一次、乘 $\frac{1}{c}$ 或加回相反倍数。右乘同阶初等矩阵作用于列，若用这种写法应按乘积列检查哪一列实际变化。

先做 $E_1$ 再做 $E_2$，依次做到 $E_k$，得到的是 $E_k\cdots E_2E_1 A$。若结果是 $I_n$，那么

$$
A^{-1}=E_k\cdots E_2E_1,\qquad A=E_1^{-1}E_2^{-1}\cdots E_k^{-1}.
$$

于是从 $[A\mid I_n]$ 开始，对左右两块同时做行变换。左边化成 $I_n$ 时，右边就经历了乘上 $A^{-1}$ 的全过程，得到 $[I_n\mid A^{-1}]$。若左块缺主元，$A$ 没有逆。也可以把右块的第 $j$ 列理解为方程 $A\mathbf x=\mathbf e_j$ 的解。

### 4.4 可逆矩阵定理（Invertible Matrix Theorem, IMT）

对 **$n\times n$ 方阵** $A$，以下各组条件全部等价。给出任意一条，可以用它推出任意另一条。

| 观察角度 | 等价条件 |
|---|---|
| 消元与行等价 | $A$ 行等价于 $I_n$，有 $n$ 个主元，$\operatorname{rank}A=n$，可写成初等矩阵的乘积 |
| 解的唯一性 | $A\mathbf x=\mathbf0$ 只有平凡解，$\operatorname{Nul}A=\{\mathbf0\}$，$\dim\operatorname{Nul}A=0$ |
| 解的存在性 | 对任意 $\mathbf b\in\mathbb R^n$，$A\mathbf x=\mathbf b$ 有解，因而有唯一解 |
| 列向量与空间 | 各列线性无关，各列张成 $\mathbb R^n$，各列构成 $\mathbb R^n$ 的基，$\dim\operatorname{Col}A=n$ |
| 线性变换 | $\mathbf x\mapsto A\mathbf x$ 单射、满射或双射 |
| 矩阵等式 | 存在左逆 $C$ 使 $CA=I_n$，或存在右逆 $D$ 使 $AD=I_n$，或 $A^T$ 可逆 |
| 行列式与特征值 | $\det A\ne0$，$0$ 不是 $A$ 的特征值 |

方阵的行数等于列数，因而满行主元和满列主元在这里指同一件事。若 $CA=I$，则 $A\mathbf x=0$ 蕴含 $CA\mathbf x=\mathbf x=0$，所以 $A$ 可逆。若 $AD=I$，则每个 $\mathbf b$ 都可取 $\mathbf x=D\mathbf b$，也推出方阵 $A$ 可逆。对于矩形矩阵，左逆保证单射，右逆保证满射，两条可单独成立。

同阶方阵的乘积 $AB$ 可逆当且仅当 $A,B$ 都可逆。若 $AB$ 可逆，从 $A[B(AB)^{-1}]=I$ 得 $A$ 有右逆，从 $[(AB)^{-1}A]B=I$ 得 $B$ 有左逆。线性变换 $T:\mathbb R^n\to\mathbb R^n$ 可逆当且仅当标准矩阵 $A$ 可逆，其**逆变换（inverse transformation）**为 $T^{-1}(\mathbf y)=A^{-1}\mathbf y$。

### 例 4｜用一次增广消元同时解出三列逆矩阵（Assignment 7，§2.2 Q3）

取 $B=\begin{bmatrix}1&-1&2\\0&1&3\\0&0&1\end{bmatrix}$。

1. **Clear column 3 above its pivot.** Apply $R_2\leftarrow R_2-3R_3$ and $R_1\leftarrow R_1-2R_3$ to both blocks.
2. **Clear the $-1$ above the second pivot.** Apply $R_1\leftarrow R_1+R_2$, using the updated second row.

$$
[B\mid I_3]\longrightarrow
\left[\begin{array}{ccc|ccc}
1&-1&0&1&0&-2\\
0&1&0&0&1&-3\\
0&0&1&0&0&1
\end{array}\right]
\longrightarrow
\left[\begin{array}{ccc|ccc}
1&0&0&1&1&-5\\
0&1&0&0&1&-3\\
0&0&1&0&0&1
\end{array}\right].
$$

**答案**　$\boxed{B^{-1}=\begin{bmatrix}1&1&-5\\0&1&-3\\0&0&1\end{bmatrix}}$。

**中文解析。** 左块已经是上三角而且对角元都是 $1$，只要从最后一列往回清主元上方。最后得到的 $-5$ 来自原第一行右块第三项 $-2$ 加上**更新后的**第二行右块第三项 $-3$。用第一行乘候选逆矩阵的第三列，$-5+3+2=0$，可核对这个容易错的元素。

<a id="spaces"></a>
## 5. 子空间、基、坐标、维数与秩

### 5.1 判子空间的三条与两种表示

集合 $H\subseteq\mathbb R^n$ 是**子空间（subspace）**，须满足 $\mathbf0\in H$，对加法封闭（closed under addition），对数乘封闭（closed under scalar multiplication）。后两条可合写为 $\mathbf u,\mathbf v\in H,\ a,b\in\mathbb R\Rightarrow a\mathbf u+b\mathbf v\in H$。若已知集合非空，线性组合封闭也能用 $a=b=0$ 给出零向量。

- **齐次约束形式。** 若 $H=\{\mathbf x:M\mathbf x=\mathbf0\}$，对任意 $\mathbf u,\mathbf v\in H$，$M(a\mathbf u+b\mathbf v)=aM\mathbf u+bM\mathbf v=\mathbf0$，因此是子空间。若改成 $M\mathbf x=\mathbf d$ 且 $\mathbf d\ne\mathbf0$，零向量不满足条件。
- **参数形式。** 把自由参数逐个提出来，如 $(s+t,2t,s)^T=s(1,0,1)^T+t(1,2,0)^T$，得到张成空间。对向量做和或数乘，只会改变组合系数，所以任意张成空间都是子空间。若参数有限制，比如只允许 $t\ge0$，检验乘 $-1$ 是否仍在集合中。
- **证伪。** 找一条失败即可。例如 $\{(x,y):y=x^2\}$ 包含 $(0,0)$ 和 $(1,1)$，但 $2(1,1)=(2,2)$ 不在集合中，数乘封闭失败。两个子空间的交集仍是子空间；并集一般不封闭，如两条不同的坐标轴的并集不含 $(1,1)^T$。

### 5.2 零空间、列空间与求基通式

| 对象 | 正式表达 | 环境空间 | 检验成员 |
|---|---|---|---|
| 零空间（null space, kernel） | $\operatorname{Nul}A=\{\mathbf x:A\mathbf x=\mathbf0\}$ | $\mathbb R^n$ | 直接算 $A\mathbf x$ |
| 列空间（column space, range） | $\operatorname{Col}A=\{A\mathbf x:\mathbf x\in\mathbb R^n\}=\operatorname{Span}\{\mathbf a_1,\ldots,\mathbf a_n\}$ | $\mathbb R^m$ | 解 $A\mathbf x=\mathbf b$ |

**基（basis）**是一组线性无关、且张成整个 $H$ 的向量。标准基 $\{\mathbf e_1,\ldots,\mathbf e_n\}$ 是 $\mathbb R^n$ 的基。**生成集定理（Spanning Set Theorem）**允许删去任何可由其余向量组合出的向量，直到剩下的向量线性无关。它们仍能生成原空间，因此是基。零子空间的基是空集。

1. **求列空间的基。** 对 $A$ 消元，记下主元列下标 $j_1,\ldots,j_r$，回到**原矩阵**取 $\{\mathbf a_{j_1},\ldots,\mathbf a_{j_r}\}$。原因是行变换可写成 $EA$，其中 $E$ 可逆，所以 $A\mathbf c=0\Longleftrightarrow EA\mathbf c=0$。列间依赖保留，但每一列被 $E$ 送到新位置，整个列空间一般会改变。
2. **求零空间的基。** 化简并解 $A\mathbf x=0$。每个自由变量依次取 $1$，其余取 $0$，读出一个方向向量。这些向量生成全部解，而且它们在自由变量对应分量处组成单位阵，因此线性无关。行变换保持同一个齐次解集，可以从化简后的方程直接读解。
3. **求给定子空间的基。** 参数式先拆出每个参数的系数，向量作列后按列空间求基。齐次约束式写成 $A\mathbf x=0$ 后按零空间求基。若题目给一组候选基，先确认所有向量属于该空间，再检验无关和张成。

### 5.3 唯一表示与坐标向量

设 $\mathcal B=(\mathbf b_1,\ldots,\mathbf b_p)$ 是 $H\subseteq\mathbb R^m$ 的有序基（ordered basis）。**唯一表示定理（Unique Representation Theorem）**说对每个 $\mathbf x\in H$，存在唯一系数使 $\mathbf x=\sum_i c_i\mathbf b_i$。存在性来自张成，唯一性来自两套表示相减后得到的齐次关系。顺序决定系数排列：

$$
[\mathbf x]_{\mathcal B}=(c_1,\ldots,c_p)^T\in\mathbb R^p,\qquad
\mathbf x=P_{\mathcal B}[\mathbf x]_{\mathcal B},\qquad
P_{\mathcal B}=[\mathbf b_1\ \cdots\ \mathbf b_p].
$$

- 已知 $\mathbf x$ 求**坐标向量（coordinate vector）**，解 $P_{\mathcal B}\mathbf c=\mathbf x$。若 $H=\mathbb R^m$，$P_{\mathcal B}$ 为方阵且可逆，也可用 $[\mathbf x]_{\mathcal B}=P_{\mathcal B}^{-1}\mathbf x$。若 $p<m$，继续用方程求系数。
- 已知坐标求 $\mathbf x$，按 $P_{\mathcal B}\mathbf c$ 写成基向量的线性组合。换基时同一个几何向量仍是 $\mathbf x$。若两组基都是 $\mathbb R^m$ 的基，则 $[\mathbf x]_{\mathcal C}=P_{\mathcal C}^{-1}P_{\mathcal B}[\mathbf x]_{\mathcal B}$。
- **坐标映射（coordinate map）** $H\to\mathbb R^p$，$\mathbf x\mapsto[\mathbf x]_{\mathcal B}$，是线性双射。系数按线性组合相加或数乘，故线性；相同坐标展开出相同向量，故单射；任意 $p$ 个坐标都能生成 $H$ 内一个向量，故满射。这给出同构（isomorphism）$H\cong\mathbb R^p$。

### 5.4 维数、基定理与秩–零化度

**维数（dimension）**是任一组基的向量个数。同一空间的所有基等长。若 $\dim H=p$，超过 $p$ 个向量必相关，少于 $p$ 个向量不能张成 $H$。可以取 $H$ 的一组基，把这两条转成 $\mathbb R^p$ 里关于主元数的判断。**基定理（Basis Theorem）**说 $H$ 中恰有 $p$ 个向量时，证无关或者证张成，任意一条就足以证明它们构成 $H$ 的基。$\dim\{\mathbf0\}=0$，$\dim\mathbb R^n=n$。$\mathbb R^n$ 中一条过原点的直线是一维，过原点的平面是二维。

$$
\underbrace{\operatorname{rank}A}_{\dim\operatorname{Col}A\;=\;\text{主元数}}
+
\underbrace{\operatorname{nullity}A}_{\dim\operatorname{Nul}A\;=\;\text{自由变量数}}
=n,\qquad
0\le\operatorname{rank}A\le\min(m,n).
$$

**秩–零化度定理（Rank–Nullity Theorem）**把 $n$ 个变量分成基本和自由两类。秩（rank）也等于像的维数，零化度（nullity）等于核的维数。给定大小和其中一个量，先用列数算另一个，再用秩上界检查可行性。满行秩（full row rank）即 $r=m$，对应满射；满列秩（full column rank）即 $r=n$，对应单射。

- $\operatorname{rank}(cA)=\operatorname{rank}A$（$c\ne0$），$\operatorname{rank}(A^T)=\operatorname{rank}A$，可逆 $A$ 与 $A^{-1}$ 同为满秩。左乘可逆矩阵对列空间作双射，右乘可逆矩阵保持原列的张成空间，因此两种乘法都保秩。
- $\operatorname{rank}(AB)\le\min\{\operatorname{rank}A,\operatorname{rank}B\}$。$AB$ 的列来自 $A$ 的列空间，且 $AB$ 的像是把 $\operatorname{Col}B$ 经 $A$ 映出的空间，其维数最多为 $\dim\operatorname{Col}B$。
- 同尺寸时 $\operatorname{rank}(A+B)\le\operatorname{rank}A+\operatorname{rank}B$，等号要另证。取 $A=\operatorname{diag}(1,0)$，秩为 $1$。它与 $-A$ 相加的秩为 $0$，与 $\operatorname{diag}(0,1)$ 相加的秩为 $2$，两个加数的秩在两种情况下都为 $1$。

### 例 5｜同一矩阵的两组基（Assignment 8，§2.8 Q4）

$$
A=\begin{bmatrix}1&2&3&2\\2&5&7&4\\1&3&4&2\end{bmatrix}
\sim
\begin{bmatrix}1&2&3&2\\0&1&1&0\\0&0&0&0\end{bmatrix}
\xrightarrow{R_1\gets R_1-2R_2}
\begin{bmatrix}1&0&1&2\\0&1&1&0\\0&0&0&0\end{bmatrix}.
$$

1. **Find a basis for the column space.** The pivots are in columns 1 and 2. Select those columns from the original $A$.
2. **Find a basis for the null space.** From the last matrix, $x_1=-x_3-2x_4$ and $x_2=-x_3$. Substitute $(x_3,x_4)=(1,0)$ and $(0,1)$ to obtain the two basis vectors.

**答案**

$$
\boxed{\mathcal B_{\operatorname{Col}A}=\{(1,2,1)^T,(2,5,3)^T\}},\qquad
\boxed{\mathcal B_{\operatorname{Nul}A}=\{(-1,-1,1,0)^T,(-2,0,0,1)^T\}}.
$$

**中文解析。** 原矩阵确实有 $\mathbf a_3=\mathbf a_1+\mathbf a_2$、$\mathbf a_4=2\mathbf a_1$，前两列已足以张成全部列。零空间基的后两个分量分别为 $(1,0)$ 和 $(0,1)$，所以可以独立调节两个自由变量。列空间基的向量有三个分量，零空间基的向量有四个分量。$\operatorname{rank}A+\operatorname{nullity}A=2+2=4$。

### 例 6｜从向量求坐标，再还原（课堂 §2.9 练习）

设 $\mathcal B=((2,1)^T,(-1,1)^T)$，$\mathbf x=(4,5)^T$。

**Solve for the coefficients.** $2c_1-c_2=4$ and $c_1+c_2=5$. Adding the equations gives $3c_1=9$, so $c_1=3$ and $c_2=2$.

**答案**　$\boxed{[\mathbf x]_{\mathcal B}=(3,2)^T}$。

**中文解析。** $3$ 和 $2$ 分别指第一、第二个基向量的权重。把系数放回去得 $3(2,1)^T+2(-1,1)^T=(6-2,3+2)^T=(4,5)^T$。若把基向量的顺序对调，坐标向量就写成 $(2,3)^T$。

<a id="determinants"></a>
## 6. 行列式、行变换与面积

### 6.1 余子式、代数余子式与展开

**行列式（determinant）**给每个方阵一个标量。$1\times1$ 时 $\det[a]=a$，$2\times2$ 时 $\det\begin{bmatrix}a&b\\c&d\end{bmatrix}=ad-bc$。对一般 $n$ 阶矩阵，删去第 $i$ 行和第 $j$ 列得到子矩阵 $A_{ij}$，其行列式 $M_{ij}=\det A_{ij}$ 是**余子式（minor）**。再乘位置符号，得到**代数余子式（cofactor）** $C_{ij}=(-1)^{i+j}M_{ij}$。

$$
\det A=\sum_{j=1}^n a_{ij}C_{ij}\quad\text{（沿第 }i\text{ 行）},\qquad
\det A=\sum_{i=1}^n a_{ij}C_{ij}\quad\text{（沿第 }j\text{ 列）}.
$$

第一行的式子可用于递归定义，高阶通过一次次**代数余子式展开（cofactor expansion）**降到低阶。三阶沿第一行就是

$$
\begin{vmatrix}a&b&c\\d&e&f\\g&h&i\end{vmatrix}
=a(ei-fh)-b(di-fg)+c(dh-eg).
$$

位置符号从左上角 $+$ 开始，同行同列交替。每一项分开看原元素、位置符号与低阶行列式的值。选定零最多的那一行或列，零元对应整项为零。降阶后用**当前子矩阵**重新编号。上三角矩阵（upper triangular）沿第一列展开，下三角矩阵（lower triangular）沿第一行展开，都只剩一个可能非零的项；重复后得 $\det A=\prod_i a_{ii}$。对角矩阵也适用，所以 $\det I_n=1$。

### 6.2 从消元跟踪行列式

| 对当前矩阵的操作 | 变换后行列式 |
|---|---|
| $R_i\leftarrow R_i+cR_j$，$i\ne j$ | 保持原值 |
| $R_i\leftrightarrow R_j$ | 原值乘 $-1$ |
| $R_i\leftarrow cR_i$ | 原值乘 $c$ |

求值时可以先消成三角，再把每次变换的影响写成一行。若经过 $s$ 次换行和若干非零行倍乘，倍乘因子的乘积为 $C$，最后的三角矩阵为 $U$，则

$$
\det U=(-1)^sC\det A,\qquad
\det A=\frac{(-1)^s}{C}\prod_i u_{ii}.
$$

便于还原的写法是只用换行和行替换，尽量保留主元的数值。若用 $R_i\leftarrow cR_i+dR_j$，它合并了一次倍乘和一次替换，行列式带出 $c$。三条规则对列也成立，因为转置（transpose）满足 $\det(A^T)=\det A$。

**为什么行加法保值？** 固定其余行时，行列式对这一行线性（linear in a single row），把替换式拆开。一项是原行列式，另一项有两行相同，所以为零。两行相同的行列式为零，因为交换这两行后矩阵一样，行列式却变号。零行、成比例的行或线性相关的行列均给出行列式零。以消元看，三角形的对角积非零当且仅当方阵有满主元。因此

$$
\det A\ne0\iff A\text{ 可逆}\iff\operatorname{rank}A=n.
$$

### 6.3 乘积、逆、数乘与几何意义

| 公式 | 使用条件或推导 |
|---|---|
| $\det(AB)=\det A\det B$ | $A,B$ 为同阶方阵。$\det(BA)$ 相同，即使 $AB$、$BA$ 本身不同 |
| $\det(A^k)=(\det A)^k$ | 由乘积公式反复使用，负整数幂要求可逆 |
| $\det(A^{-1})=\frac{1}{\det A}$ | $A$ 可逆。因为 $\det(AA^{-1})=\det I=1$ |
| $\det(cA)=c^n\det A$ | 整个 $n\times n$ 矩阵乘 $c$，每一行各带出一个 $c$ |
| $\det(A^TA)=(\det A)^2\ge0$ | $A$ 为方阵，先拆乘积再用转置公式 |
| $\det(P^{-1}AP)=\det A$ | $P$ 可逆，中间 $\det A$ 两侧的因子相乘为 $1$ |

对单独一行的线性性质可以写为 $\det(\ldots,a\mathbf u+b\mathbf v,\ldots)=a\det(\ldots,\mathbf u,\ldots)+b\det(\ldots,\mathbf v,\ldots)$，其他行都固定。整个矩阵相加通常改变多行，例如 $A=B=I_2$ 时 $\det(A+B)=4$，$\det A+\det B=2$。判断可逆性只比较行列式与零，负的行列式也给满秩。

**有向面积（signed area）。** 对两条二维边向量 $\mathbf u=(u_1,u_2)^T,\mathbf v=(v_1,v_2)^T$，平行四边形面积是 $\left|\det[\mathbf u\ \mathbf v]\right|=|u_1v_2-u_2v_1|$。若题目给四个顶点，先从同一顶点减出两条相邻边，再作列。交换邻边会变号，但面积不变。令 $\mathbf v$ 加上 $c\mathbf u$，相当于沿底边方向平移对边，垂直高度不变，行列式的列加法也得到同样的结果。三角形面积是同底同高的平行四边形面积的一半。

**Assignment 10 面积题。** 取 $\mathbf u=(3,0)^T,\ \mathbf v=(1,2)^T$，水平底边长 $3$，竖直高度为 $2$，面积 $\boxed{6}$，也等于 $\left|\begin{vmatrix}3&1\\0&2\end{vmatrix}\right|$。将 $\mathbf v$ 换成 $(x,2)^T$，上边两个顶点一起水平移动，底和高都保持原值。计算时 $\left|\begin{vmatrix}3&x\\0&2\end{vmatrix}\right|=6$，这个 $x$ 在乘积里与零相乘。

    纵坐标 2         (1,2) ●──────────● (4,2)
                           ╱    ↑     ╱
                          ╱     │ 2  ╱
    纵坐标 0     (0,0) ●──────────● (3,0)

### 例 7｜换一次行，造出零，再展开（Assignment 10 Q1）

$$
A=\begin{bmatrix}2&1&3&4\\3&2&1&4\\1&3&4&2\\4&1&2&3\end{bmatrix}.
$$

1. **Bring the $1$ to the first pivot.** Interchange $R_1$ and $R_3$. This changes the sign of the determinant.
2. **Clear the first column below the pivot.** Apply $R_2\gets R_2-3R_1$, $R_3\gets R_3-2R_1$, and $R_4\gets R_4-4R_1$. These operations preserve the determinant.
3. **Expand along column 1, then along row 2 of the resulting minor.**

$$
\begin{aligned}
\det A
&=-\begin{vmatrix}
1&3&4&2\\0&-7&-11&-2\\0&-5&-5&0\\0&-11&-14&-5
\end{vmatrix}
=-\begin{vmatrix}-7&-11&-2\\-5&-5&0\\-11&-14&-5\end{vmatrix}\\
&=-\left(
5\begin{vmatrix}-11&-2\\-14&-5\end{vmatrix}
-5\begin{vmatrix}-7&-2\\-11&-5\end{vmatrix}
\right)
=-\big(5(55-28)-5(35-22)\big)=\boxed{-70}.
\end{aligned}
$$

**中文解析。** 最外面的负号由四阶矩阵的那次换行产生，第二步的三个行替换都没有引入新系数。三阶展开里的 $+5$ 来自第二行第一列，元素 $-5$ 与位置符号 $(-1)^{2+1}=-1$ 相乘。紧接着的 $-5$ 位于第二行第二列，位置符号是正，保留原元素的负号。

### 例 8｜已知原行列式，计算重排与混合行（Assignment 10 Q3）

已知以 $R_1,R_2,R_3$ 为行的矩阵的行列式为 $5$。目标行顺序为 $R_1,R_3,3R_2+R_1$。

**Undo the replacement, then factor out the scale.** Subtract the first row from the third. Factor $3$ out of the third row. The remaining row order is $R_1,R_3,R_2$, which contributes one sign change.

**答案**　$\boxed{-3\cdot5=-15}$。

**中文解析。** 目标的第一行恰好就是最后一行多出来的那一项，可以先用一次不改变行列式的替换把它减掉。再看行号，原顺序要交换一次才变成现在的顺序，故 $3$ 前面还要带负号。

<a id="eigenvalues"></a>
## 7. 特征值、特征空间、重数与相似

### 7.1 从方向不变到齐次方程

对 $n\times n$ 方阵，若 $A\mathbf v=\lambda\mathbf v$ 且 $\mathbf v\ne\mathbf0$，$\mathbf v$ 是**特征向量（eigenvector）**，$\lambda$ 是对应的**特征值（eigenvalue）**。沿这条方向，$A$ 的作用等于乘 $\lambda$。$\lambda<0$ 时反向，$\lambda=0$ 时非零向量被送到零。验证候选向量时，先排除 $\mathbf0$，再计算 $A\mathbf v$，检查每个分量是否符合**同一个**倍数。若 $\mathbf v$ 某分量为零，$A\mathbf v$ 对应分量也必须为零。

$$
A\mathbf v=\lambda\mathbf v
\iff (A-\lambda I)\mathbf v=\mathbf0,\qquad
E_\lambda=\operatorname{Nul}(A-\lambda I).
$$

$\lambda I$ 只从对角元减去 $\lambda$。**特征空间（eigenspace）** $E_\lambda$ 是子空间，包含 $\mathbf0$，其中非零向量才是对应的特征向量。$A$ 把 $E_\lambda$ 映入自身，因为对其每个 $\mathbf v$，$A\mathbf v=\lambda\mathbf v$ 仍在同一个子空间。若 $\lambda\ne0$，任取 $\mathbf w\in E_\lambda$，它是 $A(\frac{1}{\lambda}\mathbf w)$，故 $A$ 把 $E_\lambda$ 映到整个 $E_\lambda$。$E_0=\operatorname{Nul}A$，故 $0$ 是特征值当且仅当 $A$ 奇异。

### 7.2 特征多项式与两种重数

$$
\lambda\text{ 是特征值}
\iff A-\lambda I\text{ 有非零零空间}
\iff A-\lambda I\text{ 奇异}
\iff \det(A-\lambda I)=0.
$$

$p_A(\lambda)=\det(A-\lambda I)$ 是**特征多项式（characteristic polynomial）**，其常数项 $p_A(0)=\det A$，最高项为 $(-1)^n\lambda^n$。$p_A(\lambda)=0$ 是**特征方程（characteristic equation）**。若使用 $q_A(\lambda)=\det(\lambda I-A)$，会整体差一个 $(-1)^n$，根和重数相同。写同一道题时保持一个约定。上、下三角的特征值是对角元，因为 $\det(A-\lambda I)=\prod_i(a_{ii}-\lambda)$。有重复对角元就有重根，特征空间仍要单独求。$A^T$ 的特征多项式与 $A$ 一样，因为 $A^T-\lambda I=(A-\lambda I)^T$。

| 概念 | 怎么求 | 数的是什么 |
|---|---|---|
| 代数重数（algebraic multiplicity, AM） | 因式中 $(\lambda-\lambda_0)$ 的次数 | 同一特征根出现几次 |
| 几何重数（geometric multiplicity, GM） | $\dim E_{\lambda_0}=n-\operatorname{rank}(A-\lambda_0 I)$ | 对应有几条线性无关的特征方向 |

每个特征值的重数满足 $1\le \mathrm{GM}\le \mathrm{AM}$。下界来自非零解。上界可以这样理解：取 $E_\lambda$ 的 $g$ 个基向量，再扩充到整个空间的一组基。在这组基下，矩阵前 $g$ 列都是 $\lambda\mathbf e_j$，所以展开特征多项式时，这些列每列带出一个 $(\lambda-t)$。因子至少出现 $g$ 次。这个换基后的矩阵与原矩阵相似，特征多项式相同。

$n$ 阶矩阵的特征多项式在复数域上有 $n$ 个根（按 AM 计），有实系数也可能出现非实根。如 $\begin{bmatrix}0&1\\-1&0\end{bmatrix}$ 的多项式是 $\lambda^2+1$，复根为 $\pm i$，在实数域上没有特征值。题目默认按实数域讨论时只用实根。

### 7.3 互异特征值与求解模板

**对应互异特征值的特征向量线性无关（Eigenvectors for distinct eigenvalues are linearly independent）。** 若有一条非零项数最少的线性关系 $\sum_{i=1}^k c_i\mathbf v_i=0$，对它施加 $A-\lambda_k I$，最后一项被消去，前面每个系数乘上非零的 $\lambda_i-\lambda_k$。这样得到非零项数更少的关系，产生矛盾。更一般地，分别取若干个不同特征空间的基，合并后仍线性无关：先把关系按特征值分组，每组的和若非零就是该特征值的特征向量，互异特征值的结论迫使各组的和都为零；组内再用基向量的无关性。

**常考题型与写法。**

1. **给一个特征值求其空间。** 写 $A-\lambda I$，行化简，按自由变量写参数解，交一组基和维数。
2. **求全部特征值和特征向量。** 先因式分解 $p_A(\lambda)$ 并记录各根 AM，然后对每个根做上一步。若问每个根对应的**一个**特征向量，任选该空间的一个非零向量。若问全部，可用空间的基表示且注明排除零。
3. **参数使 $\dim E_\lambda=d$。** 先认出 $\lambda$ 是否为根，再把要求改写为 $\operatorname{rank}(A-\lambda I)=n-d$，追踪哪一行能消成零或哪个主元必须保留。解完参数后代回重算自由变量数。
4. **找矩阵的特征值。** 从原矩阵 $A$ 计算 $p_A$，用三角结构或沿零多的行列展开。消元若用于行列式，必须跟踪换行、倍乘和含 $\lambda$ 的除法。直接把 $A$ 行化简后再读特征值会改变题目，例如 $[2]$ 倍乘可变为 $[1]$，两者的特征值分别是 $2$、$1$。

### 例 9｜特征方程有三个因子，逐个解回向量（Assignment 11，§5.2 Q1）

取 $A=\begin{bmatrix}6&-2&0\\0&5&0\\3&1&4\end{bmatrix}$。

1. **Expand along column 3.** Only the entry $4-\lambda$ contributes, so
   $$
   p_A(\lambda)=(4-\lambda)\begin{vmatrix}6-\lambda&-2\\0&5-\lambda\end{vmatrix}
   =(4-\lambda)(6-\lambda)(5-\lambda).
   $$
2. **Solve a homogeneous system for each root.** Write the vector as $(x,y,z)^T$.

| $\lambda$ | English working from $(A-\lambda I)\mathbf v=0$ | 一组特征空间基 |
|---|---|---|
| $4$ | Row 2 gives $y=0$. Row 1 then gives $x=0$, so $z$ is free. | $\{(0,0,1)^T\}$ |
| $5$ | Row 1 gives $x=2y$. Row 3 gives $z=3x+y=7y$. | $\{(2,1,7)^T\}$ |
| $6$ | Row 1 gives $y=0$. Row 3 gives $2z=3x$. Choose $x=2$. | $\{(2,0,3)^T\}$ |

**答案**　$\boxed{\lambda=4,5,6}$，上表各列出的向量分别是对应特征空间的一组基。三根均为单根。

**中文解析。** 这个矩阵上下两侧都有非零元，所以先用第三列有两个零来展开，剩下的二阶才是上三角。三个特征方程共用同一个 $A$，但减去的对角项不同，自由变量的位置也可能不同。对 $\lambda=6$，取 $x=2$ 是为了让 $z=\frac{3}{2}x$ 变成整数；选任意其他非零倍数同样正确。

### 7.4 相似矩阵（similar matrices）

若 $A,B$ 为同阶方阵，存在可逆 $P$ 使

$$
B=P^{-1}AP\quad\Longleftrightarrow\quad AP=PB,
$$

则称 $A$ 与 $B$ 相似（similar）。$P$ 将新坐标变回原坐标，$A$ 执行原来的变换，$P^{-1}$ 把输出改写为新坐标。取 $P=I$ 得自反性（reflexivity），把等式换写为 $A=PBP^{-1}$ 得对称性（symmetry），连续代入并合并换基矩阵得传递性（transitivity）。

| 量 | 为什么相似矩阵有相同结果 |
|---|---|
| 行列式、可逆性、秩 | $\det(P^{-1})\det P=1$。左、右乘可逆矩阵保秩 |
| 特征多项式、特征值及 AM | $B-\lambda I=P^{-1}(A-\lambda I)P$，取行列式 |
| 对应特征空间的维数及 GM | $A\mathbf v=\lambda\mathbf v\Rightarrow B(P^{-1}\mathbf v)=\lambda(P^{-1}\mathbf v)$，$P^{-1}$ 给出空间间的双射 |
| 幂的相似形式 | $(P^{-1}AP)^k=P^{-1}A^kP$，中间的 $PP^{-1}$ 逐一消去 |

**证明或否定相似。** 证明时给出一个可逆 $P$ 再检查等式。否定时，任意一个必保留的量不同就足够。特征多项式相同仍可能不相似，例如 $2I_2$ 与 $J=\begin{bmatrix}2&1\\0&2\end{bmatrix}$ 都有 $(2-\lambda)^2$，但 $E_2$ 在前者是整个平面，在后者由 $x_2=0$ 得到一条直线。两者的 GM 不同。

**Assignment 11，§5.2 Q3。** 对同阶方阵 $Q,R$ 且 $Q$ 可逆，
$Q^{-1}(QR)Q=(Q^{-1}Q)RQ=RQ$，所以 $\boxed{QR\text{ 与 }RQ\text{ 相似}}$。构造时选 $P=Q$，左边的 $Q^{-1}$ 把原来最左的 $Q$ 消去，右边补上的 $Q$ 就留下来。仅凭 $\det(QR)=\det(RQ)$ 不足以证明相似。

<a id="diagonalization"></a>
## 8. 对角化、构造特征向量基与矩阵幂

### 8.1 对角化的三个等价视角

若存在可逆 $P$ 与对角矩阵 $D$ 使 $A=PDP^{-1}$，则 $A$ **可对角化（diagonalizable）**。写 $P=[\mathbf v_1\ \cdots\ \mathbf v_n]$、$D=\operatorname{diag}(\lambda_1,\ldots,\lambda_n)$。从下式可以直接看出为什么 $P$ 的列和 $D$ 的对角元必须按同一顺序：

$$
AP=PD\quad\Longleftrightarrow\quad
[A\mathbf v_1\ \cdots\ A\mathbf v_n]
=[\lambda_1\mathbf v_1\ \cdots\ \lambda_n\mathbf v_n].
$$

**对角化定理（Diagonalization Theorem）**：$n$ 阶矩阵可对角化，当且仅当它有 $n$ 个线性无关的特征向量，也就是 $\mathbb R^n$ 有一组由 $A$ 的特征向量组成的基（eigenbasis）。这组基使 $P$ 可逆，上面等式右乘 $P^{-1}$ 就给出分解。反过来，若有分解，$P$ 已经可逆，每列都是非零特征向量，而且合起来无关。

从坐标角度，设 $\mathbf x=P\mathbf c$，则 $A\mathbf x=AP\mathbf c=PD\mathbf c$。因此在特征向量基下，输入系数 $(c_1,\ldots,c_n)^T$ 的第 $i$ 项独立变为 $\lambda_i c_i$。这也解释了为什么求幂时只对 $D$ 的对角元做乘方。

### 8.2 何时可对角化？什么时候必须算 GM？

- 有 $n$ 个互异的实特征值 $\Longrightarrow$ 可在 $\mathbb R$ 上对角化，因为每个根取一个特征向量，就得到恰好 $n$ 个无关向量。
- 有重根仍可能可对角化。若 $p_A$ 在所讨论的数域分解为一次因子，$\sum_\lambda\mathrm{AM}_\lambda=n$。不同特征空间的基合起来无关，能选出的特征向量总数最多是 $\sum_\lambda\mathrm{GM}_\lambda$。因此
  $$
  A\text{ 可对角化}
  \iff \sum_{\lambda}\dim E_\lambda=n
  \iff \text{每个 }\lambda\text{ 有 }\mathrm{GM}_\lambda=\mathrm{AM}_\lambda .
  $$
  最后一条等价性使用了特征多项式完全分解的前提。
- 若特征多项式没有分解成所用数域上的一次因子，就没有足够的特征向量组成该数域上的基。例如上节的旋转矩阵在 $\mathbb R$ 上不可对角化，在 $\mathbb C$ 上有两个互异根，可以对角化。
- 可逆性由有没有特征值 $0$ 决定。对角化由特征向量的独立方向数决定。$\operatorname{diag}(0,1)$ 奇异但已是对角矩阵；例 $J=\begin{bmatrix}2&1\\0&2\end{bmatrix}$ 可逆，但 $\mathrm{GM}_2=1<2$，不可对角化。

**构造通式。** 因式分解 $p_A$ 并登记 AM → 对每个根解齐次方程、登记 GM → 选出特征向量基组成 $P$ → 按每列对应特征值填 $D$ → 用 $AP=PD$ 逐列验算。只问能否对角化时，找到一个 GM 小于 AM 的根便可结束。只问给出的 $P,D$ 是否有效时，检查 $D$ 对角、$P$ 可逆和 $AP=PD$。重根在 $D$ 中可连续出现也可分开，只需与 $P$ 的列对应。

### 例 10｜先用秩解参数，再构造完整对角化（Assignment 11，§5.2 Q2 延伸）

$$
A=\begin{bmatrix}5&-3&8&-2\\0&2&h&0\\0&0&5&4\\0&0&0&1\end{bmatrix}.
$$

1. **Read the eigenvalues.** Since $A$ is upper triangular, the distinct eigenvalues are $5,2,1$ and their AMs are $2,1,1$.
2. **Find when $E_5$ has dimension two.** For $\mathbf v=(x,y,z,w)^T$, row 4 of $(A-5I)\mathbf v=0$ gives $-4w=0$. Set $w=0$. Rows 1 and 2 become $-3y+8z=0$ and $-3y+hz=0$. Subtract the first equation from the second to get $(h-8)z=0$.
3. **Compare the two cases.** If $h\ne8$, then $z=0$ and $y=0$, leaving only $x$ free. If $h=8$, then $y=\frac{8}{3} z$ and both $x,z$ are free. Choose $(x,z)=(1,0)$ and $(0,3)$ in the second case.

**参数答案**　$\boxed{h=8}$ 时 $\dim E_5=2$，其基可取 $\{(1,0,0,0)^T,(0,8,3,0)^T\}$。另外两个特征值是实单根，故 $\boxed{A\text{ 可对角化}\iff h=8}$。

4. **Find an eigenvector for $\lambda=2$ at $h=8$.** Rows 4 and 3 of $(A-2I)\mathbf v=0$ give $w=0$ and $z=0$. Row 1 then gives $3x-3y=0$. Choose $y=1$.
5. **Find an eigenvector for $\lambda=1$.** Row 3 of $(A-I)\mathbf v=0$ gives $4z+4w=0$, so $z=-w$. Row 2 gives $y=-8z=8w$. Row 1 reduces to $4x-34w=0$, giving $x=\frac{17}{2}w$. Choose $w=2$.
6. **Match the columns of $P$ to the entries of $D$.** Use the two vectors from $E_5$, then the vector for $2$, then the vector for $1$.

**对角化答案**

$$
\boxed{
P=\begin{bmatrix}1&0&1&17\\0&8&1&16\\0&3&0&-2\\0&0&0&2\end{bmatrix},\qquad
D=\operatorname{diag}(5,5,2,1),\qquad A=PDP^{-1}.
}
$$

**中文解析。** 要让 $E_5$ 二维，行 4 固定 $w=0$ 后，剩下对 $(y,z)$ 的两条方程必须提供同一条约束。两式的 $y$ 系数已经相同，相减只剩 $(h-8)z$，所以唯有 $h=8$ 时 $z$ 能保留为自由变量，连同一直自由的 $x$ 给两个独立方向。构造 $P$ 后可以看它的四列分别满足倍数 $5,5,2,1$。例如最后一列 $\mathbf v=(17,16,-2,2)^T$，乘 $A$ 的第一分量为 $85-48-16-4=17$，与 $\lambda=1$ 预期一致。$P$ 的列来自各空间的基，合并后无关，所以验证 $AP=PD$ 后可以右乘 $P^{-1}$。

### 8.3 高次幂与相似变换中的乘法顺序

$$
A^2=PD(P^{-1}P)DP^{-1}=PD^2P^{-1},\qquad
A^k=P\operatorname{diag}(\lambda_1^k,\ldots,\lambda_n^k)P^{-1}\quad(k\ge1).
$$

$k=0$ 时 $A^0=D^0=I$。负整数幂要求 $A$ 可逆，也就是 $D$ 的所有对角元非零；此时 $D^{-1}=\operatorname{diag}(\frac{1}{\lambda_1},\ldots,\frac{1}{\lambda_n})$。若题目只问 $A^k\mathbf x$，可以先求 $\mathbf c=P^{-1}\mathbf x$，把 $c_i$ 各乘 $\lambda_i^k$，再乘 $P$ 回到原坐标。

### 例 11｜把幂运算留在对角矩阵上（课堂 §5.3 练习）

$$
A=\begin{bmatrix}7&2\\-4&1\end{bmatrix},\quad
P=\begin{bmatrix}1&1\\-1&-2\end{bmatrix},\quad D=\operatorname{diag}(5,3),\quad A=PDP^{-1}.
$$

1. **Raise the diagonal entries.** Put $a=5^k$, $b=3^k$, so $D^k=\operatorname{diag}(a,b)$.
2. **Scale the columns of $P$.** $PD^k=\begin{bmatrix}a&b\\-a&-2b\end{bmatrix}$.
3. **Convert back to the original coordinates.** Since $\det P=-1$, $P^{-1}=\begin{bmatrix}2&1\\-1&-1\end{bmatrix}$. Multiply $PD^k$ by this matrix on the right.

**答案**

$$
\boxed{A^k=\begin{bmatrix}2a-b&a-b\\-2a+2b&-a+2b\end{bmatrix}},\qquad a=5^k,\ b=3^k.
$$

**中文解析。** 乘 $D^k$ 只会缩放 $P$ 的对应列。最后一乘把结果转换回原坐标，因此 $P^{-1}$ 在最右边。把 $k=1$ 代回得 $A$，把 $k=0$ 代回得 $I_2$，可用来核验符号和排列。
