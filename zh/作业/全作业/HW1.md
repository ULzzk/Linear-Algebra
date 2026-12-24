# HW1 · 高斯消元与矩阵乘法

[Language / 语言选择](../../../README.md) · [English](../../../en/Homework/Complete-Homework/HW1.md)

## 1.3 节

### 第 6 题：奇异方程组及其解

设方程组为

$$
\begin{cases}
2x+by=16,\\
4x+8y=g.
\end{cases}
$$

要使系数矩阵奇异，第二行必须是第一行的 2 倍，因此 $b=4$。

对增广矩阵消元：

$$
\left[\begin{array}{cc|c}2&4&16\\4&8&g\end{array}\right]
\xrightarrow{R_2-2R_1}
\left[\begin{array}{cc|c}2&4&16\\0&0&g-32\end{array}\right].
$$

有解的条件是 $g-32=0$，故 $g=32$。取 $x=0$ 得 $y=4$；取 $y=0$ 得 $x=8$。两组解为 $(0,4)$、$(8,0)$。一般解为 $(x,y)=(8-2t,t)$，$t\in\mathbb R$。

### 第 7 题：消元的永久失效与暂时失效

$$
\begin{cases}
ax+3y=-3,\\
4x+6y=6.
\end{cases}
$$

**(a) 永久失效。** 当 $a\ne0$，用 $aR_2-4R_1$ 消去 $x$：

$$
\left[\begin{array}{cc|c}a&3&-3\\4&6&6\end{array}\right]
\longrightarrow
\left[\begin{array}{cc|c}a&3&-3\\0&6a-12&6a+12\end{array}\right].
$$

当 $a=2$，第二行变成 $0=24$，方程组无解，消元永久失效。

**(b) 暂时失效。** 当 $a=0$，首个主元为 0，但可以交换两行：

$$
\left[\begin{array}{cc|c}4&6&6\\0&3&-3\end{array}\right].
$$

第二行给出 $y=-1$；代回 $4x+6y=6$，得 $x=3$。

### 第 10 题：两次行运算与回代

$$
\begin{cases}
2x+3y+z=8,\\
4x+7y+5z=20,\\
-2y+2z=0.
\end{cases}
$$

$$
\begin{aligned}
\left[\begin{array}{ccc|c}2&3&1&8\\4&7&5&20\\0&-2&2&0\end{array}\right]
&\xrightarrow{R_2-2R_1}
\left[\begin{array}{ccc|c}2&3&1&8\\0&1&3&4\\0&-2&2&0\end{array}\right]\\
&\xrightarrow{R_3+2R_2}
\left[\begin{array}{ccc|c}2&3&1&8\\0&1&3&4\\0&0&8&8\end{array}\right].
\end{aligned}
$$

主元为 $2,1,8$。回代顺序：

$$
8z=8\Rightarrow z=1,\quad y+3z=4\Rightarrow y=1,\quad 2x+3y+z=8\Rightarrow x=2.
$$

所以 $(x,y,z)=(2,1,1)$。

### 第 18 题：线性方程组不会恰好有两个解

(a) 若 $u=(x,y,z)^T$、$v=(X,Y,Z)^T$ 是 $Aw=b$ 的两个不同解，则

$$
w=\frac{u+v}{2}
=\begin{pmatrix}(x+X)/2\\(y+Y)/2\\(z+Z)/2\end{pmatrix}
$$

也是另一组解。更一般地，对任意 $t\in\mathbb R$，

$$
A[(1-t)u+tv]=(1-t)b+tb=b.
$$

因此只要有两个不同解，就有无穷多解。这里是系数和为 1 的仿射组合；非齐次方程组的解不能任意作线性组合。

(b) 如果 25 个平面都通过两个不同点，则经过这两个点的整条直线都在每个平面内，因而也在公共交集中。公共交集可能是该直线，也可能更大（例如 25 个平面重合）。

### 第 20 题：四阶三对角方程组

$$
\begin{cases}
2x+y=0,\\
x+2y+z=0,\\
y+2z+t=0,\\
z+2t=5.
\end{cases}
$$

逐次进行 $R_2\leftarrow R_2-\frac12R_1$、$R_3\leftarrow R_3-\frac23R_2$、$R_4\leftarrow R_4-\frac34R_3$：

$$
\left[\begin{array}{cccc|c}
2&1&0&0&0\\
1&2&1&0&0\\
0&1&2&1&0\\
0&0&1&2&5
\end{array}\right]
\longrightarrow
\left[\begin{array}{cccc|c}
2&1&0&0&0\\
0&3/2&1&0&0\\
0&1&2&1&0\\
0&0&1&2&5
\end{array}\right]
$$

$$
\longrightarrow
\left[\begin{array}{cccc|c}
2&1&0&0&0\\
0&3/2&1&0&0\\
0&0&4/3&1&0\\
0&0&1&2&5
\end{array}\right]
\longrightarrow
\left[\begin{array}{cccc|c}
2&1&0&0&0\\
0&3/2&1&0&0\\
0&0&4/3&1&0\\
0&0&0&5/4&5
\end{array}\right].
$$

主元为 $2,\frac32,\frac43,\frac54$。回代：

$$
\frac54t=5\Rightarrow t=4,\quad
\frac43z+t=0\Rightarrow z=-3,\quad
\frac32y+z=0\Rightarrow y=2,\quad
2x+y=0\Rightarrow x=-1.
$$

$$
\begin{pmatrix}x\\y\\z\\t\end{pmatrix}=
\begin{pmatrix}-1\\2\\-3\\4\end{pmatrix}.
$$

## 补充题

### 第 1 题：某行加上另一行的倍数不改变解集

记方程组 (I) 的第 $i$、$j$ 行分别为

$$
E_i:\sum_{k=1}^n a_{ik}x_k=b_i,\qquad
E_j:\sum_{k=1}^n a_{jk}x_k=b_j,
$$

其中 $i\ne j$。令方程组 (II) 由 (I) 用 $E'_j=E_j+\alpha E_i$ 替换第 $j$ 行得到：

$$
\sum_{k=1}^n(a_{jk}+\alpha a_{ik})x_k=b_j+\alpha b_i.
$$

若 $x$ 是 (I) 的解，则将其代入左端得到 $b_j+\alpha b_i$，且其他各行不改变，因此也是 (II) 的解。反之，若 $x$ 是 (II) 的解，则它满足 $E_i,E'_j$。由 $E_j=E'_j-\alpha E_i$，它也满足原第 $j$ 行，所以是 (I) 的解。

双向包含证明了两方程组同解。

### 第 2 题：求解矩阵方程

**(1)** 根据原解答记录，求 $A$：

$$
\begin{pmatrix}1&2\\3&4\end{pmatrix}A
=\begin{pmatrix}3&5\\5&9\end{pmatrix}.
$$

两边同时左乘初等矩阵 $E_1=\begin{pmatrix}1&0\\-3&1\end{pmatrix}$，可得

$$
\begin{pmatrix}1&2\\0&-2\end{pmatrix}A
=\begin{pmatrix}3&5\\-4&-6\end{pmatrix}.
$$

再左乘 $E_2=\begin{pmatrix}1&0\\0&-1/2\end{pmatrix}$：

$$
\begin{pmatrix}1&2\\0&1\end{pmatrix}A
=\begin{pmatrix}3&5\\2&3\end{pmatrix}.
$$

最后左乘 $E_3=\begin{pmatrix}1&-2\\0&1\end{pmatrix}$，得到

$$
\boxed{A=\begin{pmatrix}-1&-1\\2&3\end{pmatrix}}.
$$

**(2)** 根据手写的三个方程组还原矩阵方程：

$$
B\begin{pmatrix}
1&2&-3\\
3&2&-4\\
2&-1&0
\end{pmatrix}
=\begin{pmatrix}
1&-3&0\\
10&2&7\\
10&7&8
\end{pmatrix}.
$$

设 $B=(b_{ij})$。逐行求解：

$$
\begin{cases}
b_{11}+3b_{12}+2b_{13}=1,\\
2b_{11}+2b_{12}-b_{13}=-3,\\
-3b_{11}-4b_{12}=0
\end{cases}
\quad\Rightarrow\quad
(b_{11},b_{12},b_{13})=(20,-15,13).
$$

$$
\begin{cases}
b_{21}+3b_{22}+2b_{23}=10,\\
2b_{21}+2b_{22}-b_{23}=2,\\
-3b_{21}-4b_{22}=7
\end{cases}
\quad\Rightarrow\quad
(b_{21},b_{22},b_{23})=(-105,77,-58).
$$

$$
\begin{cases}
b_{31}+3b_{32}+2b_{33}=10,\\
2b_{31}+2b_{32}-b_{33}=7,\\
-3b_{31}-4b_{32}=8
\end{cases}
\quad\Rightarrow\quad
(b_{31},b_{32},b_{33})=(-152,112,-87).
$$

$$
\boxed{B=\begin{pmatrix}
20&-15&13\\
-105&77&-58\\
-152&112&-87
\end{pmatrix}}.
$$

### 第 3 题：与给定矩阵可交换的矩阵

设 $M=\begin{pmatrix}1&0\\1&1\end{pmatrix}$、$B=(b_{ij})_{2\times2}$，且 $MB=BM$。

由于 $M^{-1}=\begin{pmatrix}1&0\\-1&1\end{pmatrix}$，两边左乘 $M^{-1}$，得到 $B=M^{-1}BM$，即

$$
\begin{pmatrix}
b_{11}&b_{12}\\b_{21}&b_{22}
\end{pmatrix}
=
\begin{pmatrix}
b_{11}+b_{12}&b_{12}\\
b_{21}-b_{11}+b_{22}-b_{12}&b_{22}-b_{12}
\end{pmatrix}.
$$

比较元素可知 $b_{12}=0,b_{11}=b_{22}$，而 $b_{21}$ 可任取，所以所有满足条件的矩阵为

$$
\boxed{B=\begin{pmatrix}a&0\\c&a\end{pmatrix},\quad a,c\in\mathbb R}.
$$

### 第 4 题：上三角矩阵乘积仍为上三角矩阵

若 $A=(a_{ij}),B=(b_{ij})$ 是 $n$ 阶上三角矩阵，则 $i>j$ 时 $a_{ij}=b_{ij}=0$。令 $C=AB$，则当 $i>j$，

$$
c_{ij}=\sum_{k=1}^n a_{ik}b_{kj}.
$$

- 若 $k<i$，则 $a_{ik}=0$。
- 若 $k\ge i$，由于 $i>j$，必有 $k>j$，因此 $b_{kj}=0$。

所以每个乘积都等于 0，$c_{ij}=0$，$C$ 是上三角矩阵。

### 第 5 题：求所有满足 $A^2=O$ 的二阶实矩阵

记

$$
A=\begin{pmatrix}a&b\\c&d\end{pmatrix},\qquad
A^2=\begin{pmatrix}
a^2+bc&ab+bd\\
ac+cd&bc+d^2
\end{pmatrix}.
$$

故

$$
\begin{cases}
a^2+bc=0, &(1)\\
b(a+d)=0, &(2)\\
c(a+d)=0, &(3)\\
bc+d^2=0. &(4)
\end{cases}
$$

分情况：

1. $a=d=0$：只需 $bc=0$，即 $b,c$ 至少有一个为零。
2. $a=0,d\ne0$：由 (2)、(3) 得 $b=c=0$，与 (4) 矛盾。
3. $a\ne0,d=0$：同理，无解。
4. $a,d$ 均非零：由 (1) 得 $bc=-a^2\ne0$，再由 (2)、(3) 得 $a=-d$。

所以所有解为

$$
\boxed{A=\begin{pmatrix}a&b\\c&-a\end{pmatrix},\quad a^2+bc=0}.
$$

原手写最后一行误写为 $a^2=bc$；由原 (1) 式及直接平方验证应为 $a^2=-bc$。
