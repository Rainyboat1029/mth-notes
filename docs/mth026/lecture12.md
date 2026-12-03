# MTH026 微积分｜第 12 课笔记

**§5.5 积分中值定理与对称性 · §7.1 基本积分法则 · §7.2 分部积分法**

依据 Lecture 12 课件。配套见 Assignment 12 解析。课件首页也列出其他章节，本课实际展开的是以上三节。

| 题目给出的线索 | 先做什么 |
|---|---|
| 求平均值，或找满足积分中值定理的 $c$ | 先算积分并除以区间长度，再解 $f(c)=f_{\rm avg}$ |
| 区间形如 $[-a,a]$，或跨越多个周期 | 先检查奇偶性或周期性 |
| 内层函数旁有它的导数 | 用换元法（substitution） |
| 分母里有二次式 | 先配方，再识别反三角函数的导数 |
| 一个因子求导后变简单，另一个能直接积分 | 用分部积分法（integration by parts） |

## 1. §5.5 函数平均值与积分中值定理

函数在 $[a,b]$ 上的**平均值（average value）**为

$$f_{\rm avg}=\frac1{b-a}\int_a^b f(x)\,dx,\qquad a<b.$$

当 $f\ge0$ 时，平均值就是把曲线下方的面积摊成宽度为 $b-a$ 的矩形后所得的高度。若 $f$ 有正有负，分子仍用有向面积。

**积分中值定理（Mean Value Theorem for Integrals）**说，若 $f$ 在 $[a,b]$ 上连续，则至少有一个 $c\in[a,b]$ 使

$$\int_a^b f(x)\,dx=f(c)(b-a),\qquad\text{即 }f(c)=f_{\rm avg}.$$

为什么一定找得到？若 $m,M$ 是函数的最小值和最大值，由上一课用过的积分估界可得 $m\le f_{\rm avg}\le M$。连续函数会取到最小值与最大值之间的每个值，所以也会取到这个平均值。题目问 **find all values** 时，要解出所有符合区间要求的根。课件的定理陈述用闭区间 $[a,b]$，证明则对累积函数应用导数中值定理，说明至少还有一个解在开区间 $(a,b)$ 内。

**课件例题。** 对 $f(x)=x^2$、区间 $[-3,3]$，

$$f_{\rm avg}=\frac16\left[\frac{x^3}3\right]_{-3}^3=3,\qquad
c^2=3\ \Longrightarrow\ c=\pm\sqrt3.$$

水平线 $y=3$ 和抛物线有两个交点，两个横坐标都要保留。区间中点 $0$ 在这道题里并不满足条件。

### 奇偶性与周期性

| 性质 | 判别 | 对积分的作用 |
|---|---|---|
| 偶函数（even function） | $f(-x)=f(x)$ | $\int_{-a}^a f(x)\,dx=2\int_0^a f(x)\,dx$ |
| 奇函数（odd function） | $f(-x)=-f(x)$ | $\int_{-a}^a f(x)\,dx=0$ |
| 周期函数（periodic function） | $f(x+T)=f(x)$，$T>0$ | $\int_a^{a+nT}f(x)\,dx=n\int_a^{a+T}f(x)\,dx$，$n$ 为正整数 |

对称区间里，左半边换元 $x=-t$ 后，整个积分可以写成 $\int_0^a[f(t)+f(-t)]\,dt$。偶函数两半相加，奇函数两半抵消。遇到混合式可先拆开，例如 $(\sin x+\cos x)^2=1+2\sin x\cos x$，其中第二项是奇函数。

**课件例题。** $|\sin x|$ 的周期是 $\pi$。在 $[0,\pi]$ 上它等于 $\sin x$，一周期的面积是 $[-\cos x]_0^\pi=2$，所以 $\int_0^{100\pi}|\sin x|\,dx=200$。数周期前先确认函数的周期，尤其留意绝对值会改变图形的重复长度。

## 2. §7.1 基本积分法则（Basic Integration Rules）

先把被积式整理成标准形式。**换元**适合复合函数与内层导数同时出现的题。比如 $\int_0^1 xe^{-x^2}\,dx$ 取 $u=-x^2$，有 $x\,dx=-du/2$，上下限依次是 $0,-1$：

$$-\frac12\int_0^{-1}e^u\,du=\frac{1-e^{-1}}2.$$

新上限比新下限小是正常的。若把两端交换，要同时改积分符号。对定积分，**被积式、微分和上下限**应使用同一个变量。

**配方（completing the square）**的目的，是把二次式变成以下两种形状之一（$a>0$）：

$$
\int\frac{du}{a^2+u^2}=\frac1a\arctan\frac ua+C,
\qquad
\int\frac{du}{\sqrt{a^2-u^2}}=\arcsin\frac ua+C \quad (|u|<a).
$$

为什么一个有 $1/a$，另一个没有？令 $w=u/a$，则 $du=a\,dw$。第一种分母提出 $a^2$，留下 $1/a$。第二种根号提出 $a$，正好和微分里的 $a$ 抵消。

**课件例题。** $x^2-6x+25=(x-3)^2+16$，所以

$$\int\frac{7\,dx}{x^2-6x+25}
=\frac74\arctan\frac{x-3}4+C.$$

看到“平方相加”且分母没有根号，选反正切（arctangent）。看到“常数平方减变量平方”且整个分母开根号，选反正弦（arcsine）。

**自学补充｜部分分式（partial fractions）。** 若分母能因式分解，可先拆成基本分式。例如
$\dfrac1{x^2-4}=\dfrac14\big(\dfrac1{x-2}-\dfrac1{x+2}\big)$，所以原函数是 $\tfrac14\ln\left|\dfrac{x-2}{x+2}\right|+C$，在避开 $x=\pm2$ 的各个区间内使用。

## 3. §7.2 分部积分法（Integration by Parts）

乘积求导为 $(uv)'=u'v+uv'$。积分后移项，就得到

$$\int u\,dv=uv-\int v\,du,\qquad
\int_a^b u\,dv=[uv]_a^b-\int_a^b v\,du.$$

选好 $u,dv$ 后，一边**对 $u$ 求导**得到 $du$，另一边**对 $dv$ 积分**得到 $v$。选择的目标是让 $v$ 容易求、让新积分 $\int v\,du$ 更容易算。

课件给出了 **LIPET** 作为选 $u$ 的提示：对数（logarithmic）、反三角（inverse trigonometric）、幂函数（power）、指数（exponential）、三角（trigonometric）。它是起点，最后仍要检查新积分的形状。比如 $xe^{2x}$ 取 $u=x$，求导变成 $1$，而 $e^{2x}$ 积分后只多常数 $1/2$：

$$\int xe^{2x}\,dx
=x\frac{e^{2x}}2-\int\frac{e^{2x}}2\,dx
=\frac{xe^{2x}}2-\frac{e^{2x}}4+C.$$

### 三种需要多想一步的情形

**隐藏的因子 $1$。** 例如 $\int\ln x\,dx$ 可取 $u=\ln x$、$dv=dx$。于是 $v=x$，$du=dx/x$，新积分的被积式直接化为 $1$，结果是 $x\ln x-x+C$。

**反复分部积分（repeated integration by parts）。** 多项式乘指数或三角函数时，多项式每求导一次就降一阶。课件中的 $\int x^2\sin x\,dx$ 第一次化为 $-x^2\cos x+2\int x\cos x\,dx$，再做一次得到 $-x^2\cos x+2x\sin x+2\cos x+C$。

**原积分重新出现。** 例如对 $I=\int e^x\sin x\,dx$ 连续做两次分部积分，会出现 $I=e^x(\sin x-\cos x)-I$（在最后统一补常数）。把两个 $I$ 合到左边，再除以 $2$。课件的**递推公式（reduction formula）**也是利用分部积分建立同一族积分之间的关系，例如
$$I_n=-\frac{\sin^{n-1}x\cos x}{n}+\frac{n-1}{n}I_{n-2}\quad(n\ge2),\qquad I_n=\int\sin^n x\,dx,$$
其中原函数等式按相差常数理解。

定积分分部积分时，$[uv]_a^b$ 要单独代上限和下限。如果新积分恰好是 $\int_a^b f'(x)\,dx$，再用上一课的牛顿–莱布尼茨公式把它换成 $f(b)-f(a)$。
