# HW1 Supplementary Exercises · Equivalent Systems and Elementary Operations

[Language / 语言选择](../../../README.md) · [中文](../../../zh/%E4%BD%9C%E4%B8%9A/%E8%A1%A5%E5%85%85%E9%A2%98/HW1.md)

Corresponds to the supplementary exercises in [Complete HW1](../Complete-Homework/HW1.md); also preserves this page's transpose-based solution note and starred key points.

## Problem 1: Adding a multiple of another row preserves the solution set

Denote rows $i$ and $j$ of system (I) by

$$
E_i:\sum_{k=1}^n a_{ik}x_k=b_i,\qquad
E_j:\sum_{k=1}^n a_{jk}x_k=b_j,
$$

where $i\ne j$. Obtain system (II) from (I) by replacing row $j$ with $E'_j=E_j+\alpha E_i$:

$$
\sum_{k=1}^n(a_{jk}+\alpha a_{ik})x_k=b_j+\alpha b_i.
$$

If $x$ solves (I), substitution into the left-hand side gives $b_j+\alpha b_i$, and all other rows are unchanged; thus it also solves (II). Conversely, if $x$ solves (II), it satisfies $E_i,E'_j$. By $E_j=E'_j-\alpha E_i$, it also satisfies the original row $j$ and therefore solves (I).

The two inclusions prove that the systems have the same solution set.

## Problem 2: Solving matrix equations

**(1)** According to the original solution notes, find $A$:

$$
\begin{pmatrix}1&2\\3&4\end{pmatrix}A
=\begin{pmatrix}3&5\\5&9\end{pmatrix}.
$$

Left-multiply both sides by elementary matrix $E_1=\begin{pmatrix}1&0\\-3&1\end{pmatrix}$ to obtain

$$
\begin{pmatrix}1&2\\0&-2\end{pmatrix}A
=\begin{pmatrix}3&5\\-4&-6\end{pmatrix}.
$$

Then left-multiply by $E_2=\begin{pmatrix}1&0\\0&-1/2\end{pmatrix}$:

$$
\begin{pmatrix}1&2\\0&1\end{pmatrix}A
=\begin{pmatrix}3&5\\2&3\end{pmatrix}.
$$

Finally, left-multiply by $E_3=\begin{pmatrix}1&-2\\0&1\end{pmatrix}$ to obtain

$$
\boxed{A=\begin{pmatrix}-1&-1\\2&3\end{pmatrix}}.
$$

**(2)** Reconstruct the matrix equation from the three handwritten systems:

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

Let $B=(b_{ij})$. Solve row by row:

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


**Alternative solution (method indicated in the original supplementary margin).** Transpose $BA=C$:

$$
A^TB^T=C^T.
$$

Apply elementary row operations simultaneously to the augmented matrix $[A^T\mid C^T]$. Reduce the left block to the identity; the right block is then $B^T$. Specifically,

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

Use $R_3\leftarrow R_3+\frac54R_2$ to obtain the third pivot $-\frac14$, then eliminate above the pivot and normalize:

$$
\left[\begin{array}{ccc|ccc}
1&0&0&20&-105&-152\\
0&1&0&-15&77&112\\
0&0&1&13&-58&-87
\end{array}\right].
$$

Transposing the right block gives the same $B$ as in the row-by-row solution. This amounts to solving multiple right-hand sides simultaneously by equivalent transformations.

## Problem 3: Matrices commuting with a given matrix

Let $M=\begin{pmatrix}1&0\\1&1\end{pmatrix}$ and $B=(b_{ij})_{2\times2}$, with $MB=BM$.

Since $M^{-1}=\begin{pmatrix}1&0\\-1&1\end{pmatrix}$, left-multiply both sides by $M^{-1}$ to obtain $B=M^{-1}BM$, i.e.,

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

Comparing entries gives $b_{12}=0,b_{11}=b_{22}$, while $b_{21}$ is arbitrary. Thus all matrices satisfying the condition are

$$
\boxed{B=\begin{pmatrix}a&0\\c&a\end{pmatrix},\quad a,c\in\mathbb R}.
$$

## Problem 4: The product of upper triangular matrices is upper triangular

**Key point (starred in original annotation: remember the proof).**

If $A=(a_{ij}),B=(b_{ij})$ are upper triangular matrices of order $n$, then $a_{ij}=b_{ij}=0$ when $i>j$. Let $C=AB$. When $i>j$,

$$
c_{ij}=\sum_{k=1}^n a_{ik}b_{kj}.
$$

- If $k<i$, then $a_{ik}=0$.
- If $k\ge i$, since $i>j$, we must have $k>j$, and hence $b_{kj}=0$.

Thus every product is zero, $c_{ij}=0$, and $C$ is upper triangular.

## Problem 5: Find all real 2 × 2 matrices satisfying $A^2=O$

**Key point (starred in the original problem).**

Denote

$$
A=\begin{pmatrix}a&b\\c&d\end{pmatrix},\qquad
A^2=\begin{pmatrix}
a^2+bc&ab+bd\\
ac+cd&bc+d^2
\end{pmatrix}.
$$

Hence

$$
\begin{cases}
a^2+bc=0, &(1)\\
b(a+d)=0, &(2)\\
c(a+d)=0, &(3)\\
bc+d^2=0. &(4)
\end{cases}
$$

Consider the following cases:

1. $a=d=0$: only $bc=0$ is required; that is, at least one of $b,c$ is zero.
2. $a=0,d\ne0$: (2) and (3) give $b=c=0$, contradicting (4).
3. $a\ne0,d=0$: similarly, no solution exists.
4. Both $a,d$ are nonzero: (1) gives $bc=-a^2\ne0$, and (2) and (3) then give $a=-d$.

Hence all solutions are

$$
\boxed{A=\begin{pmatrix}a&b\\c&-a\end{pmatrix},\quad a^2+bc=0}.
$$

The final handwritten line incorrectly has $a^2=bc$; the original equation (1) and direct squaring confirm that it should be $a^2=-bc$.
