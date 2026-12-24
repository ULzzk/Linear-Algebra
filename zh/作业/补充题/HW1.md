# HW1 补充题 · 同解与初等变换

[Language / 语言选择](../../../README.md) · [English](../../../en/Homework/Supplementary-Exercises/HW1.md)

与[全作业 HW1](../全作业/HW1.md) 中补充题对应；另保留本页的转置求解旁注及标星重点。

## 第 1 题：某行加上另一行的倍数不改变解集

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

## 第 2 题：求解矩阵方程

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


**另一种解法（原补充题旁注标明的方法）。** 将 $BA=C$ 转置：

$$
A^TB^T=C^T.
$$

对增广矩阵 $[A^T\mid C^T]$ 同时进行行初等变换，左端化为单位矩阵，右端即 $B^T$。具体地，

$$
\left[\begin{array}{ccc|ccc}
1&3&2&1&10&10\\
2&2&-1&-3&2&7\\
-3&-4&0&0&7&8
\end{array}\right]
\xrightarrow{R_2-2R_1,\;R_3+3R_1}
\left[\begin{array}{ccc|ccc}
1&3&2&1&10&10\\
0&-4&-5&-5&-18&-13\\
0&5&6&3&37&38
\end{array}\right].
$$

用 $R_3\leftarrow R_3+\frac54R_2$ 取得第三个主元 $-\frac14$，接着消去主元上方及归一化：

$$
\left[\begin{array}{ccc|ccc}
1&0&0&20&-105&-152\\
0&1&0&-15&77&112\\
0&0&1&13&-58&-87
\end{array}\right].
$$

再转置右端便是与逐行解法相同的 $B$。这相当于利用同解变换同时求解多个右端项。

## 第 3 题：与给定矩阵可交换的矩阵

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

## 第 4 题：上三角矩阵乘积仍为上三角矩阵

**重点（原批注标星，记住证明）。**

若 $A=(a_{ij}),B=(b_{ij})$ 是 $n$ 阶上三角矩阵，则 $i>j$ 时 $a_{ij}=b_{ij}=0$。令 $C=AB$，则当 $i>j$，

$$
c_{ij}=\sum_{k=1}^n a_{ik}b_{kj}.
$$

- 若 $k<i$，则 $a_{ik}=0$。
- 若 $k\ge i$，由于 $i>j$，必有 $k>j$，因此 $b_{kj}=0$。

所以每个乘积都等于 0，$c_{ij}=0$，$C$ 是上三角矩阵。

## 第 5 题：求所有满足 $A^2=O$ 的二阶实矩阵

**重点（原题标星）。**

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
