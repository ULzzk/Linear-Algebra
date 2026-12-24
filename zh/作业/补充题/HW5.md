# HW5 补充题

[Language / 语言选择](../../../README.md) · [English](../../../en/Homework/Supplementary-Exercises/HW5.md)

### 第 1 题

设
$$
W_1=\{(x,y,z)^T:x+2y+3z=0\},\qquad W_2=\{(x,y,z)^T:3x+2y+z=0\}.
$$

（a）$W_1\cap W_2$ 是 $\mathbb R^3$ 的子空间。首先零向量满足两个方程。其次若 $x_1,x_2\in W_1\cap W_2$，则二者分别属于 $W_1,W_2$，所以 $x_1+x_2$ 同时属于两者。最后，对 $x\in W_1\cap W_2,k\in\mathbb R$，$kx$ 也同时属于两者。故交集对加法、数乘封闭。

（b）$W_3$ 为任意 $\mathbb R^3$ 子空间。$W_1+W_2=\{w_1+w_2:w_1\in W_1,w_2\in W_2\}$ 包含零向量，并且线性组合仍能写成 $W_1$ 中向量与 $W_2$ 中向量的和，故是子空间。由（a）的证明可知任意两个子空间的交仍为子空间，所以 $(W_1+W_2)\cap W_3$ 亦为子空间。

### ★ 第 2 题

讨论 $\lambda$ 改变时方程组的解：
$$
\begin{cases}
(2-\lambda)x_1+2x_2-2x_3=1,\\
2x_1+(5-\lambda)x_2-4x_3=2,\\
-2x_1-4x_2+(5-\lambda)x_3=-\lambda-1.
\end{cases}
$$
先做 $R_3+R_2$，交换首两行，再做 $2R_2-(2-\lambda)R_1$：
$$
\left(\begin{array}{rrr|r}2-\lambda&2&-2&1\\2&5-\lambda&-4&2\\-2&-4&5-\lambda&-\lambda-1\end{array}\right)
\longrightarrow
\left(\begin{array}{rrr|r}2&5-\lambda&-4&2\\0&(1-\lambda)(\lambda-6)&4(1-\lambda)&-2(1-\lambda)\\0&1-\lambda&1-\lambda&1-\lambda\end{array}\right).
$$

- $\lambda=1$：仅有方程 $x_1+2x_2-2x_3=1$，秩为 1，无穷多解。令自由变量 $x_2=x_3=0$ 得特解 $(1,0,0)^T$。齐次特殊解为 $(-2,1,0)^T,(2,0,1)^T$，通解
  $$x=(1,0,0)^T+c_1(-2,1,0)^T+c_2(2,0,1)^T.$$
  原稿的两个齐次特殊解存在抄算错误，此处已核正。
- $\lambda\ne1$：先将后两行除以 $1-\lambda$，交换，最后做 $R_3-(\lambda-6)R_2$，得
  $$\left(\begin{array}{rrr|r}2&5-\lambda&-4&2\\0&1&1&1\\0&0&10-\lambda&4-\lambda\end{array}\right).$$
  若 $\lambda=10$，最后一行为 $0=-6$，无解；若 $\lambda\ne10$，秩为 3，唯一解。

### ★ 第 3 题

证明 Sylvester 秩不等式（$A\in\mathbb R^{m\times n}, B\in\mathbb R^{n\times p}$），并讨论等号：
$$\operatorname{rank}A+\operatorname{rank}B-n\le\operatorname{rank}(AB).$$

原解的分块消元法：取 $P=\begin{pmatrix}I_n&0\\0&AB\end{pmatrix}$，秩为 $n+\operatorname{rank}(AB)$。依次作分块行变换、列变换、第二块列变号及交换块列：
$$
P\longrightarrow\begin{pmatrix}I_n&0\\A&AB\end{pmatrix}
\longrightarrow\begin{pmatrix}I_n&-B\\A&0\end{pmatrix}
\longrightarrow\begin{pmatrix}I_n&B\\A&0\end{pmatrix}
\longrightarrow\begin{pmatrix}B&I_n\\0&A\end{pmatrix}.
$$
这些变换不改变秩，而最后一个分块矩阵的秩至少为 $\operatorname{rank}B+\operatorname{rank}A$（分别在两个对角块选取独立行列的可逆子矩阵）。因此得到所需不等式。

**等号条件（纠正原稿的过强限制）：** 把 $A$ 限制在 $C(B)$ 上，像空间为 $C(AB)$，核为 $C(B)\cap N(A)$。由秩-零度定理，
$$\operatorname{rank}(AB)=\operatorname{rank}B-\dim(C(B)\cap N(A)).$$
故等号成立当且仅当 $N(A)\subseteq C(B)$。$A$ 列满秩或 $B$ 行满秩均是充分条件，但不是必要条件。

### 第 4 题

$$A=\begin{pmatrix}1&2&3&5\\2&4&8&12\\3&6&7&13\end{pmatrix}.$$

（a）$P$ 为任意 $3\times3$ 可逆矩阵、$Q$ 为任意 $4\times4$ 可逆矩阵，证明 $\operatorname{rank}(PAQ)=2$。
先行消元：
$$
A\longrightarrow\begin{pmatrix}1&2&3&5\\0&0&2&2\\0&0&-2&-2\end{pmatrix}
\longrightarrow\begin{pmatrix}1&2&3&5\\0&0&2&2\\0&0&0&0\end{pmatrix}.
$$
所以 $\operatorname{rank}A=2$，可逆矩阵乘法不改变秩，即得结论。

（b）求可逆 $P,Q$ 使 $PAQ=\begin{pmatrix}I_2&0\\0&0\end{pmatrix}$。
先把 $A$ 化为行最简形，
$$
P=\begin{pmatrix}1&-3&0\\0&1&0\\0&0&1\end{pmatrix}
\begin{pmatrix}1&0&0\\0&1/2&0\\0&0&1\end{pmatrix}
\begin{pmatrix}1&0&0\\0&1&0\\0&1&1\end{pmatrix}
\begin{pmatrix}1&0&0\\-2&1&0\\-3&0&1\end{pmatrix}
=\begin{pmatrix}4&-3/2&0\\-1&1/2&0\\-5&1&1\end{pmatrix}.
$$
$$PA=\begin{pmatrix}1&2&0&2\\0&0&1&1\\0&0&0&0\end{pmatrix}.$$
再进行列变换：
$$
Q=\begin{pmatrix}1&-2&0&-2\\0&1&0&0\\0&0&1&-1\\0&0&0&1\end{pmatrix}
\begin{pmatrix}1&0&0&0\\0&0&1&0\\0&1&0&0\\0&0&0&1\end{pmatrix}
=\begin{pmatrix}1&0&-2&-2\\0&0&1&0\\0&1&0&-1\\0&0&0&1\end{pmatrix}.
$$
得到 $PAQ=\begin{pmatrix}1&0&0&0\\0&1&0&0\\0&0&0&0\end{pmatrix}$。

### 第 5 题

给定列向量组
$$
A=(v_1,v_2,v_3,v_4,v_5,v_6)=
\begin{pmatrix}1&2&1&1&2&0\\-1&-2&0&3&-3&-1\\1&2&2&5&2&2\\5&10&5&5&13&9\end{pmatrix}.
$$
求一组极大线性无关组，并将其余向量表示为该组的线性组合。

（a）依次 $R_2+R_1,R_3-R_1,R_4-5R_1$，再做 $R_3-R_2,R_4-3R_3$：
$$
A\longrightarrow\begin{pmatrix}1&2&1&1&2&0\\0&0&1&4&-1&-1\\0&0&1&4&0&2\\0&0&0&0&3&9\end{pmatrix}
\longrightarrow\begin{pmatrix}1&2&1&1&2&0\\0&0&1&4&-1&-1\\0&0&0&0&1&3\\0&0&0&0&0&0\end{pmatrix}.
$$
$$\operatorname{rref}(A)=\begin{pmatrix}1&2&0&-3&0&-8\\0&0&1&4&0&2\\0&0&0&0&1&3\\0&0&0&0&0&0\end{pmatrix}.$$
秩为 3，主元列为第 1、3、5 列，故原矩阵的 $\{v_1,v_3,v_5\}$ 为一组极大线性无关组。

（b）从行最简形中直接读取相应系数：
$$v_2=2v_1,\qquad v_4=-3v_1+4v_3,\qquad v_6=-8v_1+2v_3+3v_5.$$


## 4.3 笔记：逆与矩阵秩不等式

### 一、单侧逆

对于实矩阵 $A\in\mathbb R^{m\times n}$，若 $\operatorname{rank}(A)=n$（列满秩），则存在左逆。此时 $\operatorname{rank}(A^TA)=n$，一个左逆为 $(A^TA)^{-1}A^T$。

### 二、矩阵秩不等式

令 $r(A)=\operatorname{rank}(A)$。

1. $r(AB)\le\min\{r(A),r(B)\}$。旁注涉及上界取等条件，原截图中的满秩充要条件不正确。准确地，若 $r(B)\le r(A)$，取等当且仅当 $C(B)\cap N(A)=\{0\}$；若 $r(A)\le r(B)$，取等当且仅当 $C(B)+N(A)=\mathbb R^n$，即 $C(AB)=C(A)$。这来自上题中秩与交空间的关系。
2. $r(A+B)\le r(A)+r(B)$。原旁注仅给出列空间交为零，实际取等要求**行、列两种空间的交均为零**。必要性来自 $C(A+B)\subseteq C(A)+C(B)$ 及其转置；充分性可取满秩分解 $A=U_AV_A,B=U_BV_B$，则 $[U_A\ U_B]$ 列满秩，$\begin{pmatrix}V_A\\V_B\end{pmatrix}$ 行满秩，它们的乘积 $A+B$ 的秩等于 $r(A)+r(B)$。
3. $r(kA)=r(A)$，其中 $k\ne0$。
4. 对实矩阵，$r(A^TA)=r(AA^T)=r(A)=r(A^T)=r((A^TA)^2)=r((AA^T)^2)$。原因是 $N(A^TA)=N(A)$（$x^TA^TAx=\|Ax\|^2$），对 $A^T$ 同理；实对称矩阵的平方也不改变秩。
5. 若 $AB=0$（中间维度为 $n$），则 $r(A)+r(B)\le n$。
6. $r(A)+r(B)\le n+r(AB)$，且当且仅当 $N(A)\subseteq C(B)$ 时取等（Sylvester 不等式）。
7. $r(ABC)\ge r(AB)+r(BC)-r(B)$（Frobenius 秩不等式）。
