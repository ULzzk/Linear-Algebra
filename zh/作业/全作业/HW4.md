# HW4

[Language / 语言选择](../../../README.md) · [English](../../../en/Homework/Complete-Homework/HW4.md)

## 2.1 向量空间与子空间

### 第 2 题

判断 $\mathbb R^3$ 的下列子集是否为子空间。子空间必须含零向量，且对加法和数乘封闭。

- （a）$b_1=0$ 的平面：是，满足上述条件。
- （b）$b_1=1$ 的平面：否，不含零向量。
- （c）$b_2b_3=0$：否，对加法不封闭。例如 $u=(1,0,1),v=(1,1,0)$ 均满足条件，而 $u+v=(2,1,1)$ 不满足。
- （d）$(1,1,0),(2,0,1)$ 的所有线性组合：是，任意向量组的张成空间是子空间。
- （e）$b_3-b_2+3b_1=0$ 的平面：是，它经过原点且满足线性组合封闭。

### 第 3 题

求矩阵的列空间与零空间：
$$A=\begin{pmatrix}1&-1\\0&0\end{pmatrix},\quad B=\begin{pmatrix}0&0&3\\1&2&3\end{pmatrix},\quad C=\begin{pmatrix}0&0&0\\0&0&0\end{pmatrix}.$$
分别得到
$$
\begin{aligned}
C(A)&=\operatorname{span}\{(1,0)^T\},&N(A)&=\operatorname{span}\{(1,1)^T\},\\
C(B)&=\mathbb R^2,&N(B)&=\operatorname{span}\{(-2,1,0)^T\},\\
C(C)&=\{(0,0)^T\},&N(C)&=\mathbb R^3.
\end{aligned}
$$
其中 $B$ 交换两行，再将第一行减第二行，可化为 $\begin{pmatrix}1&2&0\\0&0&3\end{pmatrix}$，由此求零空间。

### 第 4 题

设 $L$ 为 $3\times3$ 下三角矩阵空间，$S$ 为同阶对称矩阵空间。

（1）包含两者的最小子空间为 $L+S$。由
$$\dim(L+S)=\dim L+\dim S-\dim(L\cap S)=6+6-3=9,$$
可知它是全体 $3\times3$ 矩阵空间。

（2）同时包含于两者的最大子空间为 $L\cap S$，即全体 $3\times3$ 对角矩阵构成的三维空间。

### 第 14 题

用 $E_{ij}$ 表示仅第 $(i,j)$ 项为 1 的 $2\times2$ 矩阵。求下列矩阵组的最小包含子空间。

- （a）$E_{11},E_{12}$：$\{c_1E_{11}+c_2E_{12}\}$，第二行为零。
- （b）$E_{11},I_2$：$\{c_1E_{11}+c_2E_{22}\}$，全体对角矩阵。
- （c）$E_{11}+E_{12}$：$\{c(E_{11}+E_{12})\}$，首行元素相同，第二行为零。
- （d）$E_{11}+E_{12},I_2,E_{12}+E_{22}$：其张成空间是所有上三角矩阵 $\{c_1E_{11}+c_2E_{12}+c_3E_{22}\}$。

### 第 20 题

在 $3\times3$ 矩阵空间内判断：

（a）反对称矩阵 $A^T=-A$ 形成子空间：正确。它含零矩阵，并且线性组合仍反对称。原例
$$A=\begin{pmatrix}0&0&1\\0&0&0\\-1&0&0\end{pmatrix},\quad B=\begin{pmatrix}0&2&0\\-2&0&0\\0&0&0\end{pmatrix},$$
其和为 $\begin{pmatrix}0&2&1\\-2&0&0\\-1&0&0\end{pmatrix}$，仍反对称。

（b）非对称矩阵 $A^T\ne A$ 形成子空间：错误。例如
$$A=\begin{pmatrix}1&0&0\\1&1&0\\1&1&1\end{pmatrix},\quad B=\begin{pmatrix}1&1&1\\0&1&1\\0&0&1\end{pmatrix};$$
两者均非对称，但 $A+B=\begin{pmatrix}2&1&1\\1&2&1\\1&1&2\end{pmatrix}$ 对称，且集合不含零矩阵。

（c）以 $(1,1,1)^T$ 为零空间中向量的矩阵形成子空间：正确。令 $x=(1,1,1)^T$。若 $Ax=Bx=0$，则 $(c_1A+c_2B)x=c_1Ax+c_2Bx=0$。

### 第 22 题

求两个线性系统有解所需的右端条件。

（a）
$$
\left(\begin{array}{rrr|r}1&4&2&b_1\\2&8&4&b_2\\-1&-4&-2&b_3\end{array}\right)
\longrightarrow
\left(\begin{array}{rrr|r}1&4&2&b_1\\0&0&0&b_2-2b_1\\0&0&0&b_3+b_1\end{array}\right).
$$
有解当且仅当 $b_2=2b_1,b_3=-b_1$。

（b）
$$
\left(\begin{array}{rr|r}1&4&b_1\\2&9&b_2\\-1&-4&b_3\end{array}\right)
\longrightarrow
\left(\begin{array}{rr|r}1&4&b_1\\0&1&b_2-2b_1\\0&0&b_3+b_1\end{array}\right).
$$
有解当且仅当 $b_1=-b_3$。

## 2.2 零空间与秩

### 第 2 题

求阶梯形、秩、自由变量和齐次方程的特殊解与通解。
$$
A=\begin{pmatrix}1&2&0&1\\0&1&1&0\\1&2&0&1\end{pmatrix}
\longrightarrow\begin{pmatrix}1&2&0&1\\0&1&1&0\\0&0&0&0\end{pmatrix}.
$$
秩为 2；$z,w$ 自由，$y=-z,x=2z-w$，故
$$x_{\rm vec}=z(2,-1,1,0)^T+w(-1,0,0,1)^T.$$
两列向量为特殊解。

$$
B=\begin{pmatrix}1&2&3\\4&5&6\\7&8&9\end{pmatrix}
\longrightarrow\begin{pmatrix}1&2&3\\0&-3&-6\\0&-6&-12\end{pmatrix}
\longrightarrow\begin{pmatrix}1&2&3\\0&-3&-6\\0&0&0\end{pmatrix}.
$$
秩为 2，$z$ 自由，$y=-2z,x=z$，通解为 $z(1,-2,1)^T$。

### 第 9 题

（a）化简并求特殊解：
$$U=\begin{pmatrix}1&2&3&4\\0&0&1&2\\0&0&0&0\end{pmatrix}
\xrightarrow{R_1-3R_2}
R=\begin{pmatrix}1&2&0&-2\\0&0&1&2\\0&0&0&0\end{pmatrix}.$$
自由变量为 $x_2,x_4$，两组特殊解分别为 $(-2,1,0,0)^T$ 与 $(2,0,-2,1)^T$，故通解为它们的任意线性组合。对 $U$ 回代亦得同样结果。

（b）右端改为 $(a,b,0)^T$，化简增广矩阵后右端是 $(a-3b,b,0)^T$。令自由变量均为零，得特解 $(a-3b,0,b,0)^T$。总解为
$$x=(a-3b,0,b,0)^T+c_1(2,0,-2,1)^T+c_2(-2,1,0,0)^T.$$

### 第 20 题

秩为 $r$ 的矩阵有一个可逆的 $r\times r$ 子矩阵。由独立行、主元列选取：

- $A=\begin{pmatrix}1&2&3\\1&2&4\end{pmatrix}$，$R_2-R_1$ 后第 1、3 列为主元列，取 $S=\begin{pmatrix}1&3\\1&4\end{pmatrix}$。
- $A=\begin{pmatrix}1&2&3\\2&4&6\end{pmatrix}$，$R_2-2R_1$ 后只有第 1 列为主元列，取 $S=(1)$。
- $A=\begin{pmatrix}0&1&0\\0&0&0\\0&0&1\end{pmatrix}$，取原矩阵第 1、3 行和第 2、3 列，得 $S=I_2$。

### 第 22 题

$$A=\begin{pmatrix}1&2\\2&4\end{pmatrix},\ B=\begin{pmatrix}2&1&4\\3&1.5&6\end{pmatrix},\ M=\begin{pmatrix}1&b\\c&bc\end{pmatrix}.$$
$$AB=\begin{pmatrix}8&4&16\\16&8&32\end{pmatrix}
\longrightarrow\begin{pmatrix}8&4&16\\0&0&0\end{pmatrix},$$
故 $\operatorname{rank}(AB)=1$。
$$AM=\begin{pmatrix}1+2c&b+2bc\\2+4c&2b+4bc\end{pmatrix}
\longrightarrow\begin{pmatrix}1+2c&b(1+2c)\\0&0\end{pmatrix}.$$
当 $c\ne-1/2$ 时 $\operatorname{rank}(AM)=1$；当 $c=-1/2$ 时 $AM=0$，秩为 0。

### ★ 第 24 题

$AB$ 每列是 $A$ 的列向量的线性组合，因此 $\operatorname{rank}(AB)\le\operatorname{rank}(A)$。同理，$AB$ 的每行是 $B$ 的行向量的线性组合，故其行空间包含于 $B$ 的行空间。由行秩等于列秩，得到
$$\operatorname{rank}(AB)\le\operatorname{rank}(B).$$
总计 $\operatorname{rank}(AB)\le\min(\operatorname{rank}A,\operatorname{rank}B)$。

### ★ 第 45 题

设 $A$ 为 $m\times n$ 矩阵，秩为 $r$。由列空间和自由变量判断 $Ax=b$：

- （a）存在某些 $b$ 无解：$r<m$（并总有 $r\le n$）。
- （b）任意 $b$ 都有无穷多解：$r=m<n$。
- （c）部分 $b$ 有唯一解，其余无解：$r=n<m$。
- （d）任意 $b$ 都恰有一解：$r=m=n$。

### 第 50 题

设 $Ax=(1,3)^T$ 的通解为 $(1,0)^T+c(0,1)^T$。第一项为非齐次方程特解，所以 $A$ 的第 1 列是 $(1,3)^T$；第二项中的方向向量在零空间内，所以第 2 列为零。故
$$A=\begin{pmatrix}1&0\\3&0\end{pmatrix}.$$

### 第 68 题

用反例说明下列三个说法一般不成立。

（a）$A$ 与 $A^T$ 的零空间相同。取
$$A=\begin{pmatrix}1&2\\3&6\end{pmatrix},\quad A^T=\begin{pmatrix}1&3\\2&6\end{pmatrix}.$$
$N(A)=\operatorname{span}\{(-2,1)^T\}$，$N(A^T)=\operatorname{span}\{(-3,1)^T\}$，不同。

（b）$A$ 与 $A^T$ 的自由变量相同。取
$$A=\begin{pmatrix}1&2&1\\2&3&2\end{pmatrix},\quad A^T=\begin{pmatrix}1&2\\2&3\\1&2\end{pmatrix}.$$
$A$ 有一个自由变量 $x_3$，$A^T$ 无自由变量。

（c）若 $R=\operatorname{rref}(A)$，则 $R^T=\operatorname{rref}(A^T)$。取
$$A=\begin{pmatrix}1&2\\2&4\end{pmatrix},\quad R=\begin{pmatrix}1&2\\0&0\end{pmatrix},\quad R^T=\begin{pmatrix}1&0\\2&0\end{pmatrix}.$$
由于 $A^T=A$，$\operatorname{rref}(A^T)=R\ne R^T$。

## 补充题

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
