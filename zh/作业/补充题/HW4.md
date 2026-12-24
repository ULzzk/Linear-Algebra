# HW4 补充题

[Language / 语言选择](../../../README.md) · [English](../../../en/Homework/Supplementary-Exercises/HW4.md)

### ★ 第 1 题：Schur 补

$A$ 可逆时，分块消元得到
$$
\begin{pmatrix}I&0\\-CA^{-1}&I\end{pmatrix}\begin{pmatrix}A&B\\C&D\end{pmatrix}
=\begin{pmatrix}A&B\\0&D-CA^{-1}B\end{pmatrix}
=\begin{pmatrix}A&B\\0&S\end{pmatrix}.
$$
继续右乘分块消元矩阵：
$$\begin{pmatrix}A&B\\0&S\end{pmatrix}\begin{pmatrix}I&-A^{-1}B\\0&I\end{pmatrix}=\begin{pmatrix}A&0\\0&S\end{pmatrix}.$$
求矩阵 $\begin{pmatrix}2&3&3\\4&1&0\\4&0&1\end{pmatrix}$ 里的 Schur 补（$D=I$）。

第一种划分：$A=(2),B=(3\quad3),C=(4,4)^T,D=I_2$，因此
$$S=I_2-CA^{-1}B=\begin{pmatrix}-5&-6\\-6&-5\end{pmatrix}.$$

旁注中的第二种划分：
$$A=\begin{pmatrix}2&3\\4&1\end{pmatrix},\quad B=(3,0)^T,\quad C=(4\quad0),\quad D=1,$$
于是 $S=1-CA^{-1}B=11/5$。

### 第 2 题

假设 $B$ 为 $n\times n$ 可逆矩阵、$C$ 为 $m\times m$ 可逆矩阵，求
$$A=\begin{pmatrix}0&B\\C&0\end{pmatrix}$$
的逆。交换增广矩阵两块行，再将左侧两块分别乘 $C^{-1},B^{-1}$，得到
$$\left(\begin{array}{cc|cc}0&B&I_n&0\\C&0&0&I_m\end{array}\right)
\longrightarrow
\left(\begin{array}{cc|cc}C&0&0&I_m\\0&B&I_n&0\end{array}\right)
\longrightarrow
\left(\begin{array}{cc|cc}I_m&0&0&C^{-1}\\0&I_n&B^{-1}&0\end{array}\right).$$
所以
$$A^{-1}=\begin{pmatrix}0&C^{-1}\\B^{-1}&0\end{pmatrix}.$$
两分块矩阵乘积为单位矩阵，可直接验证。

### 第 3 题

在集合 $V=\mathbb R^2$ 上重新定义加法和数乘：
$$
X\oplus Y=\begin{pmatrix}x_1+y_1\\x_2+y_2+x_1y_1\end{pmatrix},\qquad
\lambda\odot X=\begin{pmatrix}\lambda x_1\\\lambda x_2+\frac{\lambda(\lambda-1)}2x_1^2\end{pmatrix}.
$$
证明 $V$ 是实向量空间。两运算均产生实数坐标，因而封闭。逐一核查八条公理：

1. 加法交换律：$x_1y_1=y_1x_1$，直接得到 $X\oplus Y=Y\oplus X$。
2. 加法结合律：两种结合次序均得到
   $$(x_1+y_1+z_1,\ x_2+y_2+z_2+x_1y_1+x_1z_1+y_1z_1)^T.$$
3. 零向量：取 $(0,0)^T$，显然 $X\oplus0=X$。
4. 加法逆元：取 $X'=(-x_1,x_1^2-x_2)^T$，则 $X\oplus X'=0$。
5. 数乘单位元：将 $\lambda=1$ 代入，得 $1\odot X=X$。
6. 数乘结合律：
   $$c_1\odot(c_2\odot X)=\begin{pmatrix}c_1c_2x_1\\c_1c_2x_2+\frac{c_1c_2(c_1c_2-1)}2x_1^2\end{pmatrix}=(c_1c_2)\odot X.$$
7. 数乘对向量加法的分配律：$c\odot(X\oplus Y)$ 的第一坐标为 $c(x_1+y_1)$，第二坐标为
   $$c(x_2+y_2)+cx_1y_1+\frac{c(c-1)}2(x_1+y_1)^2.$$
   $(c\odot X)\oplus(c\odot Y)$ 的第二坐标为
   $$c(x_2+y_2)+\frac{c(c-1)}2(x_1^2+y_1^2)+c^2x_1y_1,$$
   两式相等。
8. 数乘对标量加法的分配律：$(c_1+c_2)\odot X$ 第一坐标为 $(c_1+c_2)x_1$，第二坐标为
   $$(c_1+c_2)x_2+\frac{(c_1+c_2)(c_1+c_2-1)}2x_1^2.$$
   另一边 $(c_1\odot X)\oplus(c_2\odot X)$ 的第二坐标为
   $$(c_1+c_2)x_2+\left[\frac{c_1(c_1-1)+c_2(c_2-1)}2+c_1c_2\right]x_1^2,$$
   同样相等。

因此全部公理成立。

补充理解：映射 $\phi(x_1,x_2)=(x_1,x_2-x_1^2/2)$ 是双射，可将上述运算变为通常的向量加法和数乘，因此也是一种简洁的证明思路。
