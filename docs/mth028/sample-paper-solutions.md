# MTH028 Linear Algebra｜期末模拟卷逐题详解与考查分析

对应 SAMPLE Paper.pdf。第 1 页为说明，第 2–5 页为试题，第 6 页给出 A–C 答案，第 6–8 页给出 D 的解法。下文保留原题号，题干用中文简述。前 25 题补写推理，综合题沿用卷末的基与列序，方便逐行比对。默认在实数域上讨论。

**原卷说明**　限时 2 小时，只允许指定型号的计算器（Casio fx82es、fx82es Plus、fx82es Plus A）。样卷展示题型，不代表正式考试难度。原卷未标分值。

**导航**　[判断](#sec-a) · [单选](#sec-b) · [填空](#sec-c) · [综合](#sec-d) · [答案速查](#key) · [考点分布与补练](#analysis)

**复习笔记索引**　下文的 § 编号对应 [期末复习笔记](../final-review/) 的 [§1 消元](../final-review/#systems)、[§2 张成与相关性](../final-review/#vectors)、[§3 线性变换](../final-review/#transformations)、[§4 矩阵](../final-review/#matrices)、[§5 空间与基](../final-review/#spaces)、[§6 行列式](../final-review/#determinants)、[§7 特征值](../final-review/#eigenvalues)、[§8 对角化](../final-review/#diagonalization)。

<a id="sec-a"></a>

## Section A｜判断题 True or False（Q1–12，原卷第 2 页）

全节 A = True，B = False。遇到“总成立”，证明时要覆盖全部允许情形，判错只需给出一个满足前提的反例。

### Q1｜阶梯形是否唯一

**考点与识别**　§1.2，行阶梯形（row echelon form, REF）。看到 unique，先看有没有 reduced。

**Solution (English)**

Both matrices below are in echelon form and are row equivalent:

$$
\begin{bmatrix}1&2\\0&1\end{bmatrix}
\xrightarrow{R_1\gets R_1-2R_2}
\begin{bmatrix}1&0\\0&1\end{bmatrix}.
$$

They are different, so echelon form need not be unique.

**答案　B · False**

**中文详解**　两张表的主元都向右下方排列，下面都是零。右上角的 2 在主元上方，REF 允许保留。简化行阶梯形（reduced row echelon form, RREF）还要求主元为 1、主元列其余元素全为 0，才有唯一性。

### Q2｜乘积求逆能否保持顺序

**考点与识别**　§4.2，乘积的逆（inverse of a product）。判断 $(AB)^{-1}=A^{-1}B^{-1}$。

**Solution (English)**

Since $(AB)(B^{-1}A^{-1})=AIA^{-1}=I$, the inverse is $B^{-1}A^{-1}$. For example, take

$$
A=\begin{bmatrix}1&1\\0&1\end{bmatrix},\quad B=\begin{bmatrix}2&0\\0&1\end{bmatrix}.
$$

Then

$$
B^{-1}A^{-1}=\begin{bmatrix}\frac{1}{2}&-\frac{1}{2}\\0&1\end{bmatrix}
\ne\begin{bmatrix}\frac{1}{2}&-1\\0&1\end{bmatrix}=A^{-1}B^{-1}.
$$


**答案　B · False，$\boxed{(AB)^{-1}=B^{-1}A^{-1}}$**

**中文详解**　$ABx=A(Bx)$ 先做 $B$ 再做 $A$。还原时先用 $A^{-1}$，再用 $B^{-1}$，所以 $A^{-1}$ 写在最右。只有两矩阵可交换时原式才成立。

### Q3｜前三个向量相关，前两个无关，能否解出第三个

**考点与识别**　§2.3，线性相关（linear dependence）与线性组合（linear combination）。关键在于指定了要表示的向量。

**Solution (English)**

By dependence, there are scalars, not all zero, such that

$$
c_1v_1+c_2v_2+c_3v_3=0.
$$

If $c_3=0$, independence of $v_1,v_2$ forces $c_1=c_2=0$, a contradiction. Hence

$$
v_3=-\frac{c_1}{c_3}v_1-\frac{c_2}{c_3}v_2.
$$


**答案　A · True**

**中文详解**　除以 $c_3$ 前必须证明它非零。若去掉前两个无关的条件，取 $v_1=e_1,v_2=2e_1,v_3=e_2$，整体相关，却无法用前两个拼出第三个。

### Q4｜特解加齐次解

**考点与识别**　§1.3，非齐次方程的解集（solution set）。已知 $Ap=b$ 与 $Av=0$，判断 $p+v$ 是否仍是解。

**Solution (English)**

By linearity, $A(p+v)=Ap+Av=b+0=b$. Conversely, if $Ax=b$, then $A(x-p)=b-b=0$.

**答案　A · True，$\boxed{\{x:Ax=b\}=p+\operatorname{Nul}A}$**

**中文详解**　$p$ 负责达到目标 $b$，加上零空间里的向量不会改变输出。反过来，两组解相减一定落进零空间。Q18 会追问如果根本没有 $p$ 会怎样。

### Q5｜行列式是否对矩阵加法可加

**考点与识别**　§6.3，行列式（determinant）与数乘。题设要求 $n\ge3$。

**Solution (English)**

Take $A=B=I_3$. Then

$$
\det(A+B)=\det(2I_3)=2^3=8,\qquad \det A+\det B=1+1=2.
$$


**答案　B · False**

**中文详解**　行列式对固定其余行时的某一行是线性的。把整个矩阵乘 2 会让三行各贡献一个 2。可直接拆开的是 $\det(AB)=\det A\det B$。

### Q6｜无关组的子集是否仍无关

**考点与识别**　§2.3，线性无关（linear independence）。从四个无关向量中删掉若干个。

**Solution (English)**

Suppose a subset has a nontrivial linear relation. Assign coefficient zero to each omitted vector. This gives a nontrivial relation among all four vectors, contradicting independence.

**答案　A · True**

**中文详解**　例如 $av_1+bv_3=0$ 可以补成 $av_1+0v_2+bv_3+0v_4=0$。原组无关迫使 $a=b=0$。同理，相关组再添向量仍相关。

### Q7｜初等行变换是否保持列空间

**考点与识别**　§5.2，列空间（column space）与行等价（row equivalence）。注意区分空间和空间的维数。

**Solution (English)**

Swap the two rows of $A$:

$$
A=\begin{bmatrix}1\\0\end{bmatrix}\sim U=\begin{bmatrix}0\\1\end{bmatrix}.
$$

The column spaces are the two different coordinate axes, although both have dimension one.

**答案　B · False**

**中文详解**　若 $U=EA$，$E$ 可逆，则 $Ux=0\iff Ax=0$，所以列之间的组合关系不变。但每一列 $a_j$ 都被换成了 $Ea_j$。Q26(b) 正是利用这个区别，消元找编号，回原矩阵取列。

### Q8｜秩与零空间维数之和等于行数吗

**考点与识别**　§5.4，秩–零化度定理（rank–nullity theorem）。先标出 $A$ 的尺寸 $m\times n$。

**Solution (English)**

If there are $r$ pivots, there are $n-r$ free variables. Thus

$$
\dim\operatorname{Col}A+\dim\operatorname{Nul}A=r+(n-r)=n.
$$

For $A=[1\ \ 0]$, this sum is $2$, but there is only one row.

**答案　B · False，$\boxed{\operatorname{rank}A+\operatorname{nullity}A=n}$**

**中文详解**　把每一列贴上“主元”或“自由”的标签，数完两类就数完了所有列。方阵行列数相同，不能用来检验这句话。

### Q9｜左逆和右逆同时存在时是否相同

**考点与识别**　§4.2，左逆与右逆（left and right inverses）。$A$ 为 $m\times n$，$CA=I_n$，$AD=I_m$。

**Solution (English)**

By associativity,

$$
C=CI_m=C(AD)=(CA)D=I_nD=D.
$$


**答案　A · True**

**中文详解**　从 $C$ 出发，在右边补一个尺寸匹配的单位矩阵，把它换成 $AD$，再把括号挪到 $CA$。整个过程没有交换乘法顺序，也无须先假设 $A$ 是方阵。

### Q10｜指定一组基的像，矩阵是否唯一

**考点与识别**　§3.1、§5.3，基（basis）与坐标映射（coordinate map）。要求 $Ab_1=e_1,Ab_2=e_2$。

**Solution (English)**

Let $S=[b_1\ b_2]$. Its columns form a basis of $\mathbb R^2$, so $S$ is invertible. Then

$$
AS=[Ab_1\ Ab_2]=[e_1\ e_2]=I_2
\iff A=S^{-1}.
$$

This matrix exists and is unique.

**答案　A · True，$\boxed{A=[b_1\ b_2]^{-1}}$**

**中文详解**　$S$ 把基坐标还原为通常的向量，$A$ 做反向操作。若 $x=3b_1-2b_2$，则 $Ax=3e_1-2e_2$。Q25 求的就是这种系数。

### Q11｜三行五列、秩为 3，是否满射

**考点与识别**　§3.2，满射（onto）看行，单射（one-to-one）看列。$T:\mathbb R^5\to\mathbb R^3$。

**Solution (English)**

Since $\operatorname{rank}A=3$, every row has a pivot. Hence $\operatorname{Col}A=\mathbb R^3$, so $Ax=b$ is consistent for every $b\in\mathbb R^3$.

**答案　A · True**

**中文详解**　每个目标都能达到，但有 $5-3=2$ 个自由变量，每个目标都有无穷多个原像。满射与单射在矩形矩阵上要分开判断。

### Q12｜特征方程的根是否为特征值

**考点与识别**　§7.1–7.2，特征方程（characteristic equation）与特征值（eigenvalue）。

**Solution (English)**

For a square matrix,

$$
\det(A-\lambda I)=0
\iff A-\lambda I\text{ is singular}
\iff \exists x\ne0:\ (A-\lambda I)x=0
\iff \exists x\ne0:\ Ax=\lambda x.
$$


**答案　A · True**

**中文详解**　$A-\lambda I$ 不可逆才会出现非零解。若允许 $x=0$，随便什么 $\lambda$ 都满足等式，便筛不出特征值。Q28 会先找根，再把每个根代回去求解。

<a id="sec-b"></a>

## Section B｜单选题 Multiple Choice（Q13–18 第 3 页，Q19–20 第 4 页）

### Q13｜从四个矩阵中认出 RREF

**考点与识别**　§1.2，主元列（pivot column）。先圈出每行从左往右第一个非零数。

**Solution (English)**

In A, B and C the last row is $[0\ 0\ 2\ 1]$. Its leading entry is 2, so none is reduced. In D,

$$
\begin{bmatrix}1&0&2&0\\0&1&1&0\\0&0&0&1\end{bmatrix},
$$

the leading ones move right and are the only nonzero entries in columns 1, 2 and 4.

**答案　D**

**中文详解**　D 的第 3 列有 2 和 1，但它是非主元列，不受“其余位置清零”限制。最后一行先遇到 2 时也不能跳过它去选右边的 1。

### Q14｜哪组齐次方程有非平凡解

**考点与识别**　§1.3、§2.3，非平凡解（nontrivial solution）。四个选项只有右下角不同，设它为 $k$。

**Solution (English)**

The coefficient matrix is

$$
\begin{bmatrix}3&5&-4\\-3&-2&4\\6&1&k\end{bmatrix}
\xrightarrow{R_2\gets R_2+R_1,\ R_3\gets R_3-2R_1}
\begin{bmatrix}3&5&-4\\0&3&0\\0&-9&k+8\end{bmatrix}
\xrightarrow{R_3\gets R_3+3R_2}
\begin{bmatrix}3&5&-4\\0&3&0\\0&0&k+8\end{bmatrix}.
$$

A free variable exists exactly when $k+8=0$. Then $x_2=0$ and $3x_1=4x_3$. Taking $x_3=3$ gives $x=(4,0,3)^T$.

**答案　A，$\boxed{k=-8}$**

**中文详解**　B、C、D 分别给出 $k=-1,-2,-3$，最后都有主元。只问“有没有”，化到 REF 即可。更快的观察是 A 中第 3 列恒为第 1 列的 $-\frac{4}{3}$ 倍，因此 $4a_1+3a_3=0$。

### Q15｜参数取何值时向量属于张成空间

**考点与识别**　§2.2，张成（span）与相容性（consistency）。$p=(-4,3,\alpha)^T$，问 $p\in\operatorname{Span}\{v_1,v_2,v_3\}$。

**Solution (English)**

Put the given vectors in columns and append $p$:

$$
\left[\begin{array}{ccc|c}1&2&1&-4\\1&3&2&3\\2&4&2&\alpha\end{array}\right]
\xrightarrow{R_2\gets R_2-R_1,\ R_3\gets R_3-2R_1}
\left[\begin{array}{ccc|c}1&2&1&-4\\0&1&1&7\\0&0&0&\alpha+8\end{array}\right].
$$

The last equation is $0=\alpha+8$. When $\alpha=-8$, take $x_3=0$, so $x_2=7$ and $x_1=-18$. Thus $p=-18v_1+7v_2$.

**答案　D，$\boxed{\alpha=-8}$**

**中文详解**　每个给定向量的第 3 个分量都是第 1 个的两倍，拼出来的向量也必须满足这一点。前两行有两个主元，保证前两个分量可以任意配出，所以这个条件也充分。

### Q16｜哪条矩阵运算律不总成立

**考点与识别**　§4.1，转置（transpose）、分配律（distributive law）与乘法顺序。圈出 NOT always true。

**Solution (English)**

A, B and C are the identities $(AB)^T=B^TA^T$, $(A+B)^T=A^T+B^T$ and $A(B+C)=AB+AC$. For D,

$$
(A+B)^2=A(A+B)+B(A+B)=A^2+AB+BA+B^2.
$$

Replacing $AB+BA$ by $2AB$ requires $BA=AB$, which fails for the matrices in Q2.

**答案　D，$\boxed{(A+B)^2=A^2+AB+BA+B^2}$**

**中文详解**　把两个括号画成两行，依次取“左 A 右 B”和“左 B 右 A”，得到的是两种不同顺序。只有题目保证可交换时才能合并。

### Q17｜计算 $\det(2AB^{-1})$

**考点与识别**　§6.3，四阶方阵，$\det A=2,\det B=-1$。先看常数乘了几行。

**Solution (English)**

Scaling all four rows by 2 gives a factor of $2^4$. Since $\det(B)\det(B^{-1})=1$,

$$
\det(2AB^{-1})=2^4\det A\det(B^{-1})
=16\cdot2\cdot\frac{1}{-1}=-32.
$$


**答案　B，$\boxed{-32}$**

**中文详解**　记住 $\det(cM)=c^n\det M$。这里的 $2$ 乘整个矩阵，$\det A=2$ 还要另外乘入。负号来自 $B$ 的行列式。

### Q18｜齐次方程有非平凡解，非齐次方程一定有无穷多解吗

**考点与识别**　§1.3、§4.4，可逆矩阵定理（Invertible Matrix Theorem）。找出不总成立的说法，注意题设为方阵。

**Solution (English)**

- A is true. Invertibility gives a pivot in every column, hence $\operatorname{rref}(A)=I_n$.
- B is true. If $Ap=Aq=b$ and $p\ne q$, then $p-q\ne0$ and $A(t(p-q))=0$ for every real $t$.
- C is true. A set of $n$ independent columns in $\mathbb R^n$ is a basis.
- For D, take $A=\begin{bmatrix}1&0\\0&0\end{bmatrix}$ and $b=(0,1)^T$. Then $Ae_2=0$, but $Ax=b$ requires $0=1$.

**答案　D**

**中文详解**　先看增广列有没有矛盾，再看系数列有没有自由变量。沿用上面的同一个 $A$，只把 $b$ 改成 $(1,0)^T$，解就变为 $(1,t)^T$。区别在于能否找到 Q4 中的特解 $p$。

| 条件 | $\operatorname{Nul}A=\{0\}$ | $\operatorname{Nul}A\ne\{0\}$ |
|---|---|---|
| $b\in\operatorname{Col}A$ | 唯一解 | 无穷多解 |
| $b\notin\operatorname{Col}A$ | 无解（矩形矩阵可出现） | 无解 |

### Q19｜两个参数怎样同时保证唯一解

**考点与识别**　§4.4、§6.2，方阵唯一解（unique solution）。题给右端 $(4,2,6)^T$，先判断系数矩阵是否可逆。

**Solution (English)**

Subtract row 1 from row 3, then expand along row 3:

$$
\begin{aligned}
\det M&=\begin{vmatrix}a&2&3\\0&2&b\\2a&2&3\end{vmatrix}
=\begin{vmatrix}a&2&3\\0&2&b\\a&0&0\end{vmatrix}\\
&=a(-1)^{3+1}\begin{vmatrix}2&3\\2&b\end{vmatrix}
=a(2b-6)=2a(b-3).
\end{aligned}
$$

The square system has a unique solution exactly when both factors are nonzero.

**答案　C，$\boxed{a\ne0\ \text{and}\ b\ne3}$**

**中文详解**　两因子相乘非零，要求同时满足。也可从原方程看，第三式减第一式得 $ax_1=2$，所以 $a=0$ 时无解。若 $a\ne0$，第一式剩 $2x_2+3x_3=2$，与第二式相减得 $(b-3)x_3=0$。$b=3$ 时少了一个约束，出现自由变量。

### Q20｜特征向量的六个判断

**考点与识别**　§7.1、§8.3，已知 $Ax=\lambda x,\ x\ne0$，逐条判断是否恒真。

**Solution (English)**

| No. | Reason | Verdict |
|---|---|---|
| 1 | $A^2x=A(\lambda x)=\lambda^2x$, which need not equal $2\lambda x$. | False |
| 2 | If $A$ is invertible, $x=\lambda A^{-1}x$, so $A^{-1}x=\frac{1}{\lambda} x$. | False in general |
| 3 | Subtract $\lambda x$ to get $(A-\lambda I)x=0$. | True |
| 4 | The kernel contains $x\ne0$, so $\operatorname{rank}(A-\lambda I)<n$. | False |
| 5 | For $k\ne0$, $kx\ne0$ and $A(kx)=kAx=\lambda(kx)$. | True |
| 6 | $Ax=\lambda x$ is the defining equation. | True |

**答案　D，$\boxed{3,\ 5,\ 6}$**

**中文详解**　取 $A=3I$ 即可同时排除 1、2。做两次放大，倍率是 $3^2=9$；做一次逆变换，倍率是 $\frac{1}{3}$。第 4 条和 Q12 是同一件事，既然存在特征向量，$A-\lambda I$ 就缺主元。

<a id="sec-c"></a>

## Section C｜填空题 Fill in the Blanks（Q21–23 第 4 页，Q24–25 第 5 页）

### Q21｜消元解三元方程组

**考点与识别**　§1.1–1.3，增广矩阵（augmented matrix）与回代（back substitution）。

**Solution (English)**

Eliminate $x_1$ from rows 2 and 3:

$$
\left[\begin{array}{ccc|r}1&1&2&9\\2&2&-3&11\\3&6&-6&0\end{array}\right]
\xrightarrow{R_2\gets R_2-2R_1,\ R_3\gets R_3-3R_1}
\left[\begin{array}{ccc|r}1&1&2&9\\0&0&-7&-7\\0&3&-12&-27\end{array}\right].
$$

Read row 2 first, then row 3, then row 1:

$$
-7x_3=-7\Rightarrow x_3=1,\quad
3x_2=-27+12=-15\Rightarrow x_2=-5,\quad
x_1=9-(-5)-2=12.
$$


**答案　$\boxed{x=\begin{bmatrix}12\\-5\\1\end{bmatrix}}$**

**中文详解**　第二行已经只剩一个未知数，可以直接读出。若要求写 REF，需先交换后两行。验算第三式 $3(12)+6(-5)-6(1)=0$。

### Q22｜已知两个非标准输入的像，求标准矩阵

**考点与识别**　§3.1，标准矩阵（standard matrix）与线性性（linearity）。$T:\mathbb R^2\to\mathbb R^3$，已知 $u=(0,2)^T,v=(1,-2)^T$ 的像。

**Solution (English)**

Since $u=2e_2$ and $u+v=e_1$,

$$
T(e_2)=\frac{1}{2} T(u)=\frac{1}{2}\begin{bmatrix}6\\-4\\2\end{bmatrix}
=\begin{bmatrix}3\\-2\\1\end{bmatrix},
$$


$$
T(e_1)=T(u)+T(v)=\begin{bmatrix}6\\-4\\2\end{bmatrix}
+\begin{bmatrix}-1\\3\\5\end{bmatrix}=\begin{bmatrix}5\\-1\\7\end{bmatrix}.
$$

Place the images in the order $[T(e_1)\ T(e_2)]$.

**答案　$\boxed{\begin{bmatrix}5&3\\-1&-2\\7&1\end{bmatrix}}$**

**中文详解**　先在输入端把给定向量拼成标准基，再在输出端照搬相同系数。第二列先算出来，填表时仍要放右边。检验第一列减两倍第二列应还原 $T(v)$。一般地，若 $[u\ v]$ 可逆，标准矩阵为 $[T(u)\ T(v)][u\ v]^{-1}$。

### Q23｜增广求逆

**考点与识别**　§4.3，高斯–若尔当消元（Gauss–Jordan elimination）。目标 $[A\mid I]\to[I\mid A^{-1}]$。

**Solution (English)**

Start with $[A\mid I]$ and clear column 1:

$$
\left[\begin{array}{rrr|rrr}1&2&3&1&0&0\\2&2&1&0&1&0\\3&4&3&0&0&1\end{array}\right]
\xrightarrow{R_2\gets R_2-2R_1,\ R_3\gets R_3-3R_1}
\left[\begin{array}{rrr|rrr}1&2&3&1&0&0\\0&-2&-5&-2&1&0\\0&-2&-6&-3&0&1\end{array}\right].
$$

Apply $R_3\gets R_3-R_2$, then $R_3\gets -R_3$:

$$
\left[\begin{array}{rrr|rrr}1&2&3&1&0&0\\0&-2&-5&-2&1&0\\0&0&1&1&1&-1\end{array}\right]
\xrightarrow{R_1\gets R_1-3R_3,\ R_2\gets R_2+5R_3}
\left[\begin{array}{rrr|rrr}1&2&0&-2&-3&3\\0&-2&0&3&6&-5\\0&0&1&1&1&-1\end{array}\right].
$$

Now add row 2 to row 1 **before** scaling row 2 by $-\frac{1}{2}$. The left block becomes $I_3$.

**答案　$\boxed{A^{-1}=\begin{bmatrix}1&3&-2\\-\frac{3}{2}&-3&\frac{5}{2}\\1&1&-1\end{bmatrix}}$**

**中文详解**　左边第 2 列的 $2$ 和 $-2$ 正好相消，先相加可以把分数留到最后。右边记录同一串行操作，若它们合起来等于左乘 $E$，则 $EA=I$，所以右边的 $EI$ 就是逆。可用原矩阵第一行乘逆矩阵三列，检查是否得到 $[1\ 0\ 0]$。

### Q24｜四阶行列式如何快速造零

**考点与识别**　§6.1–6.2，行替换（row replacement）与代数余子式展开（cofactor expansion）。第 2 行全为 2。

**Solution (English)**

Subtract row 2 from rows 1, 3 and 4. These replacements preserve the determinant:

$$
\begin{vmatrix}1&2&2&2\\2&2&2&2\\2&2&3&2\\2&2&2&4\end{vmatrix}
=\begin{vmatrix}-1&0&0&0\\2&2&2&2\\0&0&1&0\\0&0&0&2\end{vmatrix}.
$$

Expand down column 2. Its only nonzero entry has sign $(-1)^{2+2}=1$:

$$
\det A=2\begin{vmatrix}-1&0&0\\0&1&0\\0&0&2\end{vmatrix}=2(-1)(1)(2)=-4.
$$


**答案　$\boxed{-4}$**

**中文详解**　先找各行共同的部分，整行减掉。变换后的四阶矩阵还不是三角形，沿第 2 列展开后，剩下的三阶矩阵才可以直接乘对角线。

### Q25｜求向量在给定基下的坐标

**考点与识别**　§5.3，坐标向量（coordinate vector）。$\mathcal B=(v_1,v_2)$ 是 $\mathbb R^4$ 中子空间 $H$ 的基，$v_3\in H$。

**Solution (English)**

Solve $cv_1+dv_2=v_3$:

$$
c\begin{bmatrix}-1\\-2\\-3\\4\end{bmatrix}
+d\begin{bmatrix}1\\1\\1\\5\end{bmatrix}
=\begin{bmatrix}2\\3\\4\\1\end{bmatrix}.
$$

The first two equations give $-c+d=2$ and $-2c+d=3$. Subtracting yields $-c=1$, hence $c=-1$ and $d=1$. The remaining entries agree: $3+1=4$ and $-4+5=1$.

**答案　$\boxed{[v_3]_{\mathcal B}=\begin{bmatrix}-1\\1\end{bmatrix}}$**

**中文详解**　原向量有四个分量，基只有两个向量。坐标记录“每个基向量用了几份”，长度为 2。若交换基的顺序，同一向量的坐标就变成 $(1,-1)^T$。

<a id="sec-d"></a>

## Section D｜综合题 Comprehensive Problems（原卷第 5 页）

### Q26｜一次消元，分别求零空间与列空间的基

**考点与识别**　§1.3、§5.2、§5.4。参考解第 6–7 页。矩阵有 5 个输入位置、4 个输出位置，先确定答案的形状。

| 所求 | 从哪里读 | 每个基向量长度 |
|---|---|---|
| $\operatorname{Nul}A$ | 解 $Ax=0$，把每个自由变量的系数竖着取出 | 5 |
| $\operatorname{Col}A$ | 在阶梯形上标主元列号，在原矩阵上取列 | 4 |

#### (a) A basis for the null space and its dimension

**Solution (English)**

**Step 1. Create a leading 1.** Swap rows 1 and 2:

$$
A=\begin{bmatrix}2&4&6&2&4\\1&2&3&1&1\\2&4&8&0&0\\3&6&7&5&9\end{bmatrix}
\sim\begin{bmatrix}1&2&3&1&1\\2&4&6&2&4\\2&4&8&0&0\\3&6&7&5&9\end{bmatrix}.
$$

Subtract $2R_1,2R_1,3R_1$ from rows 2, 3, 4 respectively, then swap rows 2 and 3:

$$
\begin{bmatrix}1&2&3&1&1\\0&0&0&0&2\\0&0&2&-2&-2\\0&0&-2&2&6\end{bmatrix}
\sim\begin{bmatrix}1&2&3&1&1\\0&0&2&-2&-2\\0&0&0&0&2\\0&0&-2&2&6\end{bmatrix}.
$$


**Step 2. Locate the pivots.** Apply $R_4\gets R_4+R_2$, then $R_4\gets R_4-2R_3$. Divide rows 2 and 3 by 2:

$$
\begin{bmatrix}1&2&3&1&1\\0&0&2&-2&-2\\0&0&0&0&2\\0&0&0&0&4\end{bmatrix}
\sim
\begin{bmatrix}1&2&3&1&1\\0&0&1&-1&-1\\0&0&0&0&1\\0&0&0&0&0\end{bmatrix}.
$$

Columns 1, 3 and 5 are pivot columns. Clear column 5 using $R_1\gets R_1-R_3$ and $R_2\gets R_2+R_3$. Then use the updated row 2:

$$
\begin{bmatrix}1&2&3&1&0\\0&0&1&-1&0\\0&0&0&0&1\\0&0&0&0&0\end{bmatrix}
\xrightarrow{R_1\gets R_1-3R_2}
\begin{bmatrix}1&2&0&4&0\\0&0&1&-1&0\\0&0&0&0&1\\0&0&0&0&0\end{bmatrix}.
$$


**Step 3. Parameterize the solutions.** Let $x_2=s$ and $x_4=t$. Then

$$
\begin{cases}
x_1+2x_2+4x_4=0\\x_3-x_4=0\\x_5=0
\end{cases}
\Longrightarrow
x=\begin{bmatrix}-2s-4t\\s\\t\\t\\0\end{bmatrix}
=s\underbrace{\begin{bmatrix}-2\\1\\0\\0\\0\end{bmatrix}}_{u}
+t\underbrace{\begin{bmatrix}-4\\0\\1\\1\\0\end{bmatrix}}_{v}.
$$

These vectors span all solutions. In $su+tv=0$, entries 2 and 4 force $s=t=0$, proving independence.

**答案 (a)　$\boxed{\mathcal B_{\mathrm{Nul}}=\{u,v\},\quad\dim\operatorname{Nul}A=5-3=2}$**

**中文详解**　主元列告诉你哪些变量被决定。自由变量只有 $x_2,x_4$，虽然 $x_3$ 也在变，但它跟着 $x_4$ 同步变化，不能再单独算一次。把 $(s,t)$ 依次调成 $(1,0)$ 和 $(0,1)$，就得到两根基向量。这里第 5 列是系数列，整张表没有附加常数列。

#### (b) A basis for the column space

**Solution (English)**

Let $a_j$ denote column $j$ of the original matrix. The pivot indices are $1,3,5$, so $a_1,a_3,a_5$ are independent. From $Au=Av=0$ we also obtain

$$
-2a_1+a_2=0,\qquad -4a_1+a_3+a_4=0.
$$

Thus $a_2=2a_1$ and $a_4=4a_1-a_3$. All five columns lie in the span of the three selected columns.

**答案 (b)**


$$
\boxed{\mathcal B_{\mathrm{Col}}=
\left\{
\begin{bmatrix}2\\1\\2\\3\end{bmatrix},
\begin{bmatrix}6\\3\\8\\7\end{bmatrix},
\begin{bmatrix}4\\1\\0\\9\end{bmatrix}
\right\}}
$$


**中文详解**　把 (a) 的两个答案横过来看，它们恰好是两条“哪些列可以拼出哪些列”的指令。行变换保留这些指令，但会改动每一列本身。这里 RREF 的所有列末位都是 0，原矩阵第一列末位却是 3，直接拿 RREF 的列一定张不出原列空间。

**顺手自检**　$3+2=5$。只有 3 个主元，少于 4 行，故列向量不能张满 $\mathbb R^4$；也少于 5 列，故五列线性相关。

### Q27｜线性相关、零空间相等与秩

**考点与识别**　§2.3、§4.1、§5.4。参考解第 7 页。注意 (b) 讨论任意实矩阵 $B$，(c) 才代回本题的 $A$。


$$
A=[v_1\ v_2\ v_3\ v_4]=
\begin{bmatrix}1&-2&3&-1\\0&1&-4&8\\2&-3&2&1\end{bmatrix}.
$$


#### (a) Are the columns linearly independent?

**Solution (English)**

There are four vectors in $\mathbb R^3$. Since $\operatorname{rank}A\le3$, we have $\dim\operatorname{Nul}A=4-\operatorname{rank}A\ge1$. Thus $Ax=0$ has a nontrivial solution.

**答案 (a)　$\boxed{\text{No. The columns are linearly dependent.}}$**

**中文详解**　每行最多提供一个主元，四列最多只安排三个主元。还可以直接验算 $5v_1+4v_2+v_3=0$。这说明至少有一列多余，具体秩还要在 (c) 计算。

#### (b) Do $Bx=0$ and $B^TBx=0$ have the same solutions?

**Solution (English)**

Let $B\in\mathbb R^{m\times n}$ and $x\in\mathbb R^n$.

**Forward implication.** If $Bx=0$, then $B^TBx=B^T(Bx)=B^T0=0$.

**Reverse implication.** Suppose $B^TBx=0$. Multiply on the left by $x^T$:

$$
0=x^T(B^TBx)=(x^TB^T)(Bx)=(Bx)^T(Bx).
$$

Write $Bx=(y_1,\ldots,y_m)^T$. Then

$$
y_1^2+\cdots+y_m^2=0.
$$

Every term is nonnegative, so each $y_i=0$. Hence $Bx=0$. The two inclusions prove equality.

**答案 (b)　$\boxed{\operatorname{Nul}(B^TB)=\operatorname{Nul}B}$**

**中文详解**　反向最容易错在直接“约掉 $B^T$”。题目没有保证它可逆，甚至没有保证它是方阵。左乘 $x^T$ 是为了把左半边配成右半边的转置，得到一个实数平方和。例如 $Bx=(p,q)^T$ 时，结果就是 $p^2+q^2$，两项不可能正负抵消。

#### (c) Find the ranks of $A$ and $A^TA$

**Solution (English)**

Reduce $A$ to echelon form:

$$
A\xrightarrow{R_3\gets R_3-2R_1}
\begin{bmatrix}1&-2&3&-1\\0&1&-4&8\\0&1&-4&3\end{bmatrix}
\xrightarrow{R_3\gets R_3-R_2}
\begin{bmatrix}1&-2&3&-1\\0&1&-4&8\\0&0&0&-5\end{bmatrix}.
$$

There are three pivots, so $\operatorname{rank}A=3$. By part (b),

$$
\dim\operatorname{Nul}(A^TA)=\dim\operatorname{Nul}A=4-3=1.
$$

Both matrices have four columns. Hence $\operatorname{rank}(A^TA)=4-1=3$.

**答案 (c)　$\boxed{\operatorname{rank}A=\operatorname{rank}(A^TA)=3}$**

**中文详解**　$A$ 为 $3\times4$，$A^TA$ 为 $4\times4$。两者输入长度相同，又有完全相同的零空间，所以秩相同。列空间却分别位于 $\mathbb R^3$ 和 $\mathbb R^4$。只算秩时，REF 已经足够。

### Q28｜特征值、重根、对角化与十次幂

**考点与识别**　§6.1–6.2、§7.1–7.3、§8.1–8.3。参考解第 7–8 页。


$$
A=\begin{bmatrix}3&-2&4\\-2&6&2\\4&2&3\end{bmatrix}.
$$


#### (a) Show that $-2$ is an eigenvalue

**Solution (English)**

Use $A-(-2)I=A+2I$. Factor 2 out of row 2, then add 5 and 4 times the new row 2 to rows 1 and 3 respectively:

$$
\det(A+2I)=
\begin{vmatrix}5&-2&4\\-2&8&2\\4&2&5\end{vmatrix}
=2\begin{vmatrix}5&-2&4\\-1&4&1\\4&2&5\end{vmatrix}
=2\begin{vmatrix}0&18&9\\-1&4&1\\0&18&9\end{vmatrix}=0.
$$

Two rows coincide. Hence $A+2I$ is singular and has a nonzero null vector.

**答案 (a)　$\boxed{-2\text{ is an eigenvalue of }A}$**

**中文详解**　减去负数变成加，只改对角线。证明给定数是特征值时，找到两行相同就可以停。下面还会用到消元留下的两条方程。

#### (b) Find all eigenvalues and corresponding eigenvectors

**Solution (English)**

**Step 1. Factor the characteristic polynomial.** Add column 3 to column 1, then subtract row 1 from row 3:

$$
\begin{aligned}
\det(A-\lambda I)
&=\begin{vmatrix}3-\lambda&-2&4\\-2&6-\lambda&2\\4&2&3-\lambda\end{vmatrix}\\
&=\begin{vmatrix}7-\lambda&-2&4\\0&6-\lambda&2\\7-\lambda&2&3-\lambda\end{vmatrix}\\
&=\begin{vmatrix}7-\lambda&-2&4\\0&6-\lambda&2\\0&4&-1-\lambda\end{vmatrix}\\
&=(7-\lambda)\big[(6-\lambda)(-1-\lambda)-8\big]\\
&=(7-\lambda)(\lambda^2-5\lambda-14)
=-(\lambda+2)(\lambda-7)^2.
\end{aligned}
$$

The roots are $-2$ (simple) and $7$ (double).

**Step 2. Solve $(A+2I)x=0$.** From the rows in (a),

$$
18x_2+9x_3=0,\qquad -x_1+4x_2+x_3=0.
$$

Thus $x_2=-\frac{1}{2}x_3$ and $x_1=4x_2+x_3=-x_3$. Set $x_3=2t$ to avoid fractions.

**Step 3. Solve $(A-7I)x=0$.**

$$
A-7I=\begin{bmatrix}-4&-2&4\\-2&-1&2\\4&2&-4\end{bmatrix}.
$$

Row 1 is twice row 2 and row 3 is the negative of row 1. The only constraint is

$$
-2x_1-x_2+2x_3=0\iff x_1=x_3-\frac{1}{2}x_2.
$$

Set $x_3=s$ and $x_2=2r$. Then $x=(s-r,2r,s)^T$.

**答案 (b)　全部特征向量**


$$
\boxed{\lambda=-2:\quad x=t\begin{bmatrix}-2\\-1\\2\end{bmatrix},\quad t\ne0}
$$


$$
\boxed{\lambda=7:\quad x=s\begin{bmatrix}1\\0\\1\end{bmatrix}
+r\begin{bmatrix}-1\\2\\0\end{bmatrix},\quad (s,r)\ne(0,0)}
$$


**中文详解**　特征多项式中第一列和第三列相加，中间两个数相消，上下都等于 $7-\lambda$，因此可以再减一次行造出第二个零。这个列操作可用于求行列式，求特征向量时要重新从原来的 $A-\lambda I$ 出发，否则改变了变量对应关系。

特征空间（eigenspace）包含零向量，特征向量（eigenvector）必须非零。对 $7$ 而言，$s,r$ 可以有一个为零，只需排除同时为零。仅写两根基向量会漏掉它们的其他非零线性组合。

#### (c) Is $A$ diagonalizable? Find $P$ and $D$

**Solution (English)**

The eigenspace for $-2$ has dimension 1. The two vectors for $7$ are independent since their second and third entries force both coefficients in a zero combination to vanish. Eigenvectors from these two eigenspaces together give three independent columns. Put them in the same order as their eigenvalues:

$$
P=\begin{bmatrix}-2&1&-1\\-1&0&2\\2&1&0\end{bmatrix},\qquad
D=\begin{bmatrix}-2&0&0\\0&7&0\\0&0&7\end{bmatrix}.
$$

Writing $P=[p_1\ p_2\ p_3]$ gives

$$
AP=[-2p_1\ \ 7p_2\ \ 7p_3]=PD.
$$

Since $P$ is invertible, multiply on the right by $P^{-1}$.

**答案 (c)　$\boxed{A=PDP^{-1}}$，可对角化，$P,D$ 如上。**

**中文详解**　代数重数（algebraic multiplicity, AM）数因式出现几次，几何重数（geometric multiplicity, GM）数对应齐次方程有几个自由变量。

| $\lambda$ | AM | $\operatorname{rank}(A-\lambda I)$ | GM | 放入 $P$ 的列 |
|---|---:|---:|---:|---|
| $-2$ | 1 | 2 | $3-2=1$ | 第 1 列 |
| $7$ | 2 | 1 | $3-1=2$ | 第 2、3 列 |

$7$ 出现两次，必须检查能否贡献两个独立方向。若只找到一个独立方向且其特征空间确实只有一维，总数就只有 $1+1=2$，无法构造可逆的三阶 $P$。交换 $P$ 的列时，$D$ 的对角元要同步调整。

#### (d) Calculate $A^{10}$ using $P$ and $P^{-1}$

**Solution (English)**

**Step 1. Cancel adjacent inverse pairs.**

$$
A^2=PD(P^{-1}P)DP^{-1}=PD^2P^{-1}.
$$

Repeating this cancellation gives the form used in the sample solution:

$$
\boxed{A^{10}=P\begin{bmatrix}2^{10}&0&0\\0&7^{10}&0\\0&0&7^{10}\end{bmatrix}P^{-1}}.
$$


**Step 2. Compute the inverse explicitly.** To solve $P(u,v,w)^T=(a,b,c)^T$, write

$$
-2u+v-w=a,\quad -u+2w=b,\quad 2u+v=c.
$$

Then $w=\frac{b+u}{2}$ and $v=c-2u$. Substitution into the first equation yields

$$
-2u+c-2u-\frac{b+u}{2}=a\Rightarrow 9u=-2a-b+2c.
$$

Consequently $9v=9c-18u=4a+2b+5c$ and $9w=\frac{9b+9u}{2}=-a+4b+c$. Read off the coefficients:

$$
P^{-1}=\frac{1}{9}\begin{bmatrix}-2&-1&2\\4&2&5\\-1&4&1\end{bmatrix}.
$$


**Step 3. Use the repeated diagonal entry.** Put $h=2^{10}=1024$ and $k=7^{10}=282475249$. Since $D^{10}=kI+(h-k)e_1e_1^T$,

$$
\begin{aligned}
A^{10}&=kI+(h-k)(Pe_1)(e_1^TP^{-1})\\
&=kI+\frac{h-k}{9}
\begin{bmatrix}-2\\-1\\2\end{bmatrix}
\begin{bmatrix}-2&-1&2\end{bmatrix}\\
&=kI-31386025\begin{bmatrix}4&2&-4\\2&1&-2\\-4&-2&4\end{bmatrix}.
\end{aligned}
$$


**答案 (d)　完全展开**


$$
\boxed{A^{10}=
\begin{bmatrix}
156931149&-62772050&125544100\\
-62772050&251089224&62772050\\
125544100&62772050&156931149
\end{bmatrix}}
$$


**中文详解**　参考解写到第一步。后两步给出具体数值，便于核算。想象先把对角线三个格子都填成 $k$，再给左上角补 $h-k$。前一部分变成 $P(kI)P^{-1}=kI$，后一部分只用到 $P$ 的第一列和 $P^{-1}$ 的第一行。列乘行得到一整张 $3\times3$ 表，例如第 $(1,2)$ 格为 $-31386025\times(-2)\times(-1)=-62772050$。

**自检**　用 $(1,0,1)^T$ 验算，相当于把答案第 1 列和第 3 列相加，得到 $(282475249,0,282475249)^T=7^{10}(1,0,1)^T$。

<a id="key"></a>

## 快速答案核对（Answer Key）

| 题号 | 依次作答 |
|---|---|
| Q1–6 | **B B A A B A** |
| Q7–12 | **B B A A A A** |
| Q13–16 | **D A D D** |
| Q17–20 | **B D C D** |

| 题号 | 结果 |
|---|---|
| Q21 | $(12,-5,1)^T$ |
| Q22 | $\begin{bmatrix}5&3\\-1&-2\\7&1\end{bmatrix}$ |
| Q23 | $\frac{1}{2}\begin{bmatrix}2&6&-4\\-3&-6&5\\2&2&-2\end{bmatrix}$ |
| Q24 | $-4$ |
| Q25 | $(-1,1)^T$ |
| Q26 | 零空间基 $(-2,1,0,0,0)^T,(-4,0,1,1,0)^T$，维数 2。列空间基取原列 $a_1,a_3,a_5$ |
| Q27 | (a) 相关，(b) 解集相同，(c) 两个秩均为 3 |
| Q28 | $-2,7,7$，可对角化。$P=[(-2,-1,2)^T\ (1,0,1)^T\ (-1,2,0)^T]$，$D=\operatorname{diag}(-2,7,7)$，$A^{10}=P\operatorname{diag}(1024,282475249,282475249)P^{-1}$ |

<a id="analysis"></a>

## 考查分布与出题偏好（Exam Analysis）

### 1. 哪些内容出现得多

按**每道大题一个主考点**归类。Q26–28 各计一次，因此这张表体现题数，不体现分值或耗时。

| 主考点 | 题号 | 题数 |
|---|---|---:|
| 阶梯形、解集与方程组 | 1、4、13、14、18、19、21 | 7 |
| 线性组合、张成、相关性 | 3、6、15 | 3 |
| 线性变换与标准矩阵 | 10、11、22 | 3 |
| 运算律与逆矩阵 | 2、9、16、23 | 4 |
| 列空间、零空间、坐标与秩 | 7、8、25、26、27 | 5 |
| 行列式性质与计算 | 5、17、24 | 3 |
| 特征值与对角化 | 12、20、28 | 3 |
| **合计** | **Q1–28** | **28** |

### 2. 哪些具体知识点反复换问法

以下允许同题多次出现。复习时可先遮住右栏，试着把题干翻译成要做的计算。

| 反复出现的判断 | 题号 | 看到题目后先写什么 |
|---|---|---|
| 是否存在非零输入被送到零 | 3、12、14、18、20、26、27、28 | $Mx=0$，比较秩和列数。特征值题把 $M$ 换成 $A-\lambda I$ |
| 能否达到目标、达到后是否唯一 | 4、11、15、18、19、21、25 | 给定目标看 $[A\mid b]$ 是否矛盾，任意目标看每行是否有主元，已知有解再数自由变量 |
| REF 和 RREF 的区别 | 1、13、21、23、26、27 | 数主元可停在 REF，读参数可继续做 RREF，增广求逆必须把左块变成 $I$ |
| 零空间维数、秩与列数 | 8、11、14、20、26、27、28 | $\dim\operatorname{Nul}M=\text{列数}-\operatorname{rank}M$ |
| 把向量拆成一组列的组合 | 3、10、15、22、25、26 | 把可用向量排成列，区分已知系数求输出和已知输出求系数 |
| 乘法次序与可逆性 | 2、9、10、16、20、23、27、28 | 转置与求逆都要反序，结合律只能移括号，消去因子先检查可逆性 |
| 行列式造零与判奇异 | 5、12、17、19、24、28 | 行替换保持值，换行变号，整行提倍数要记在外面，判零时可提前停 |
| 从定义到特征向量基 | 12、20、28 | 特征方程找根，逐根求零空间，检查独立向量总数，再按列配 $D$ |

### 3. 本卷的出题偏好

1. **判断题爱改一个条件。** Q1 少了 reduced，Q7 把“维数不变”换成“空间不变”，Q8 把列数换成行数。复习定理时给每条配一个最小反例，特别是矩形矩阵。
2. **单选题常能共用一次计算。** Q14 将四个选项压成一个参数，Q15 观察第三行和第一行，Q19 用一个乘积判断 and 或 or。先找选项之间仅有的差别。
3. **填空题要求分清结果的类型。** Q22 要 $3\times2$ 的标准矩阵，Q23 要 $3\times3$ 的逆，Q25 要两维的系数列。先写答案尺寸，能及时发现列序或方向错误。
4. **综合题会复用上一步的结果。** Q26 的主元编号和自由变量来自同一次消元。Q27(b) 证明零空间相同，(c) 就能免算 $A^TA$。Q28 的四问依次完成验证、求解、组装和应用。即使特征值只有三个题号，Q28 一题就要求完整走完四步。

### 4. 哪些没直接考到，如何补练

下表以复习笔记和特别提醒配套练习为对照。“未直接考”只描述这一份卷子。右栏题号指配套练习，不是模拟卷。

| 未独立设问或只覆盖一部分 | 样卷覆盖的边界 | 建议补练 |
|---|---|---|
| 判断给定映射是否线性，验证加法与齐次性 | Q22 已经给定线性 | 笔记 §3.1，试用 $T(0)\ne0$ 排除平移 |
| 旋转、反射与复合变换顺序 | Q22 给输入和像，没有几何操作 | 配套第 2 题，按顺序追踪两个标准基 |
| 同时判断 one-to-one 与 onto | Q11 直接问满射，单射条件在其他题间接出现 | 配套第 3 题，分开检查主元列和主元行 |
| 证明子空间的三项条件，求一般张成空间的维数 | Q25 已知是基，Q26 给出具体矩阵 | 笔记 §5.1，配套第 5 题 |
| 由一次行操作写初等矩阵及其逆 | Q23 用到了操作，未要求写出操作矩阵 | 笔记 §4.3，对 $I$ 做相同行操作 |
| 行列式与面积、体积缩放 | Q24 只算数值 | 笔记 §6.3，区分 $\det A$ 与 $\lvert\det A\rvert$ |
| 一般相似矩阵的性质与证明 | Q28 只处理相似到对角矩阵 | 笔记 §7.4，从 $B=P^{-1}AP$ 推特征多项式相同 |
| 重根导致不可对角化、参数决定几何重数 | Q28 恰好有足够多独立特征向量 | 配套第 8、9 题对照，笔记 §8.2 例 10 |

### 5. 考前如何用这套卷子

- **第一轮做 Q14 → Q15 → Q18 → Q26。** 每题先写“找非零解、找特解、判断唯一性、求全部解”中的具体目标，再选系数矩阵或增广矩阵。
- **第二轮做 Q10 → Q22 → Q25。** 分别练习从基变回标准基、由像构造标准矩阵、由目标求坐标。每次先写清楚输入和输出。
- **第三轮闭卷写 Q27 和 Q28。** Q27 要能写出双向证明和“列数相同”这一步。Q28 要能从重根求出两个独立方向，再做一道不可对角化的对照题。

**英文答题句式**

- *Since there is a free variable, the homogeneous system has a nontrivial solution.*
- *The augmented matrix has a pivot in its last column. Hence the system is inconsistent.*
- *The pivot columns of the original matrix form a basis for its column space.*
- *The matrices have the same null space and the same number of columns. By the rank–nullity theorem, their ranks are equal.*
- *The eigenspace has dimension one, which is less than the algebraic multiplicity two. Therefore the matrix is not diagonalizable.*（用于补练中的反例，Q28 的重根有两个独立方向。）

