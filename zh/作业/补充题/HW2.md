# HW2 补充题 · 特殊矩阵与分块运算

[Language / 语言选择](../../../README.md) · [English](../../../en/Homework/Supplementary-Exercises/HW2.md)

与[全作业 HW2](../全作业/HW2.md) 中补充题对应，本页保留原补充题独有的 Jordan 型矩阵幂、迹旁注及两道拓展。

## 第 1 题 (a)：旋转矩阵的幂

设 $A=\begin{pmatrix}\cos\theta&-\sin\theta\\\sin\theta&\cos\theta\end{pmatrix}$，证明对正整数 $n$，

$$
A^n=\begin{pmatrix}\cos n\theta&-\sin n\theta\\\sin n\theta&\cos n\theta\end{pmatrix}.
$$

**数学归纳法：** $n=1$ 显然成立。原稿同时计算了平方：

$$
A^2=\begin{pmatrix}
\cos^2\theta-\sin^2\theta&-2\sin\theta\cos\theta\\
2\sin\theta\cos\theta&\cos^2\theta-\sin^2\theta
\end{pmatrix}
=\begin{pmatrix}\cos2\theta&-\sin2\theta\\\sin2\theta&\cos2\theta\end{pmatrix}.
$$

若 $n=k$ 时成立，则

$$
A^{k+1}=A^kA
=\begin{pmatrix}
\cos k\theta\cos\theta-\sin k\theta\sin\theta&-\cos k\theta\sin\theta-\sin k\theta\cos\theta\\
\cos k\theta\sin\theta+\sin k\theta\cos\theta&\cos k\theta\cos\theta-\sin k\theta\sin\theta
\end{pmatrix}
$$

$$
=\begin{pmatrix}\cos((k+1)\theta)&-\sin((k+1)\theta)\\\sin((k+1)\theta)&\cos((k+1)\theta)\end{pmatrix}.
$$

故结论成立。


**(a) 几何旁注：** $A$ 是行列式为 1 的旋转矩阵，旋转 $n$ 次角度 $\theta$ 等价于旋转一次角度 $n\theta$。

**(b) 三阶 Jordan 型矩阵的幂（原补充题旁注）。**

令

$$
J=\begin{pmatrix}\lambda&1&0\\0&\lambda&1\\0&0&\lambda\end{pmatrix}=\lambda I+N,
\qquad
N=\begin{pmatrix}0&1&0\\0&0&1\\0&0&0\end{pmatrix}.
$$

$$
N^2=\begin{pmatrix}0&0&1\\0&0&0\\0&0&0\end{pmatrix},\qquad N^3=0.
$$

$\lambda I$ 与 $N$ 可交换，且 $N^k=0$ 对 $k\ge3$ 成立，所以二项式展开只需保留前三项。对 $n\ge2$，

$$
J^n=\lambda^nI+n\lambda^{n-1}N+\binom n2\lambda^{n-2}N^2
=\begin{pmatrix}
\lambda^n&n\lambda^{n-1}&\frac{n(n-1)}2\lambda^{n-2}\\
0&\lambda^n&n\lambda^{n-1}\\
0&0&\lambda^n
\end{pmatrix}.
$$

若 $n=1$，直接取 $J$；对 $\lambda=0$，按有限二项式或 $N$ 的幂计算，避免将零系数与负指数形式相乘。

## 第 2 题：二阶对合矩阵

对 $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$，条件 $A^2=I$ 等价于

$$
a^2+bc=1,\quad b(a+d)=0,\quad c(a+d)=0,\quad bc+d^2=1.
$$

- 若 $a+d\ne0$，则 $b=c=0$，且 $a^2=d^2=1$。只能 $a=d=1$ 或 $a=d=-1$。
- 若 $a+d=0$，则 $d=-a$，只须 $a^2+bc=1$。

因此所有二阶实对合矩阵为

$$
\boxed{I_2,\quad -I_2,\quad \begin{pmatrix}a&b\\c&-a\end{pmatrix}\ (a^2+bc=1)}.
$$

## 第 3 题：单位下三角矩阵乘积仍为单位下三角

设 $A,B$ 为对角元均为 1 的 $n$ 阶下三角矩阵。当 $i<j$，$a_{ij}=b_{ij}=0$。令 $C=AB$。

当 $i<j$：

$$
c_{ij}=\sum_{k=1}^n a_{ik}b_{kj}=0,
$$

因为若 $k>i$ 则 $a_{ik}=0$；若 $k\le i$，则 $k<j$，有 $b_{kj}=0$。所以 $C$ 下三角。

对角线上：

$$
c_{ii}=\sum_{k=1}^n a_{ik}b_{ki}.
$$

若 $k<i$ 则 $b_{ki}=0$；若 $k>i$ 则 $a_{ik}=0$；只有 $k=i$ 时 $a_{ii}b_{ii}=1$。因此 $c_{ii}=1$，$C$ 为单位下三角矩阵。

## 第 4 题：矩阵乘积的迹的交换性

设 $A\in\mathbb R^{m\times n},B\in\mathbb R^{n\times m}$，令 $C=AB,D=BA$。由于二重有限求和可交换次序，

$$
\begin{aligned}
\operatorname{tr}(AB)&=\sum_{i=1}^m c_{ii}=\sum_{i=1}^m\sum_{k=1}^n a_{ik}b_{ki},\\
\operatorname{tr}(BA)&=\sum_{k=1}^n d_{kk}=\sum_{k=1}^n\sum_{i=1}^m b_{ki}a_{ik}=\operatorname{tr}(AB).
\end{aligned}
$$

两乘积的阶数可以不同，迹仍相等。


**原笔记旁注（重点）：** 迹允许循环移动乘积中的因子；当尺寸匹配时，

$$
\operatorname{tr}(ABC)=\operatorname{tr}(BCA)=\operatorname{tr}(CAB).
$$

不要把循环移动误认为可以任意交换因子。特别地，若 $x\in\mathbb R^{n\times1},A\in\mathbb R^{n\times n}$，那么 $x^TAx$ 是一个标量，故

$$
\operatorname{tr}(x^TAx)=x^TAx=\operatorname{tr}(Axx^T).
$$

## 第 5 题：与所有方阵可交换的矩阵

**重点（原题标星）。**

设 $A$ 与任意同阶实矩阵可交换。取仅第 $(i,j)$ 个元素为 1、其余均为 0 的矩阵 $E_{ij}=e_ie_j^T$。由

$$
AE_{ij}=E_{ij}A,
$$

左边只有第 $j$ 列可能非零，它是 $A$ 的第 $i$ 列；右边只有第 $i$ 行可能非零，它是 $A$ 的第 $j$ 行。比较 $(i,j)$ 元素，得到 $a_{ii}=a_{jj}$，即全部对角元相同。而取 $E_{ii}$ 并比较其余位置可得第 $i$ 行、第 $i$ 列的非对角元为零，因此 $A$ 是对角矩阵。

所以 $\boxed{A=\lambda I_n}$，其中 $\lambda\in\mathbb R$。反之，任意数量矩阵都与所有同阶矩阵可交换。


## 拓展 1：分块计算矩阵的平方

给定

$$
H=\begin{pmatrix}1&1&1&1\\1&1&-1&-1\\1&-1&1&-1\\1&-1&-1&1\end{pmatrix}
=\begin{pmatrix}A&B\\C&D\end{pmatrix},
$$

将其按 $2\times2$ 的块划分。原旁注强调分块计算：

$$
H^2=\begin{pmatrix}A^2+BC&AB+BD\\CA+DC&CB+D^2\end{pmatrix}.
$$

其中 $BC=\begin{pmatrix}2&-2\\-2&2\end{pmatrix}$；其余分块相乘得到

$$
H^2=\begin{pmatrix}4&0&0&0\\0&4&0&0\\0&0&4&0\\0&0&0&4\end{pmatrix}=4I_4.
$$

## 拓展 2：分块消元及 Schur 补

若 $A$ 可逆，则先按分块行消元、再按分块列消元：

$$
\begin{pmatrix}I&0\\-CA^{-1}&I\end{pmatrix}
\begin{pmatrix}A&B\\C&D\end{pmatrix}
\begin{pmatrix}I&-A^{-1}B\\0&I\end{pmatrix}
=\begin{pmatrix}A&0\\0&D-CA^{-1}B\end{pmatrix}.
$$

两个消元矩阵均可逆，其行列式为 1，因此也可用于推导分块行列式公式。
