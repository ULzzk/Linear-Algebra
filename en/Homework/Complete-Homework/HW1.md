# HW1 · Gaussian Elimination and Matrix Multiplication

[Language / 语言选择](../../../README.md) · [中文](../../../zh/%E4%BD%9C%E4%B8%9A/%E5%85%A8%E4%BD%9C%E4%B8%9A/HW1.md)

## Section 1.3

### Problem 6: Singular systems and their solutions

Let the system of equations be

$$
\begin{cases}
2x+by=16,\\
4x+8y=g.
\end{cases}
$$

For the coefficient matrix to be singular, the second row must be twice the first row, so $b=4$.

Eliminate using the augmented matrix:

$$
\left[\begin{array}{cc|c}2&4&16\\4&8&g\end{array}\right]
\xrightarrow{R_2-2R_1}
\left[\begin{array}{cc|c}2&4&16\\0&0&g-32\end{array}\right].
$$

For a solution to exist, $g-32=0$, hence $g=32$. Setting $x=0$ gives $y=4$; setting $y=0$ gives $x=8$. Two solutions are $(0,4)$ and $(8,0)$. The general solution is $(x,y)=(8-2t,t)$, where $t\in\mathbb R$.

### Problem 7: Permanent and temporary breakdown in elimination

$$
\begin{cases}
ax+3y=-3,\\
4x+6y=6.
\end{cases}
$$

**(a) Permanent breakdown.** When $a\ne0$, use $aR_2-4R_1$ to eliminate $x$:

$$
\left[\begin{array}{cc|c}a&3&-3\\4&6&6\end{array}\right]
\longrightarrow
\left[\begin{array}{cc|c}a&3&-3\\0&6a-12&6a+12\end{array}\right].
$$

When $a=2$, the second row becomes $0=24$. The system is inconsistent, so elimination breaks down permanently.

**(b) Temporary breakdown.** When $a=0$, the first pivot is zero, but the two rows can be interchanged:

$$
\left[\begin{array}{cc|c}4&6&6\\0&3&-3\end{array}\right].
$$

The second row gives $y=-1$; substituting back into $4x+6y=6$ gives $x=3$.

### Problem 10: Two row operations and back substitution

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

The pivots are $2,1,8$. Back substitution proceeds as follows:

$$
8z=8\Rightarrow z=1,\quad y+3z=4\Rightarrow y=1,\quad 2x+3y+z=8\Rightarrow x=2.
$$

Therefore $(x,y,z)=(2,1,1)$.

### Problem 18: A linear system cannot have exactly two solutions

(a) If $u=(x,y,z)^T$ and $v=(X,Y,Z)^T$ are two distinct solutions of $Aw=b$, then

$$
w=\frac{u+v}{2}
=\begin{pmatrix}(x+X)/2\\(y+Y)/2\\(z+Z)/2\end{pmatrix}
$$

is another solution. More generally, for any $t\in\mathbb R$,

$$
A[(1-t)u+tv]=(1-t)b+tb=b.
$$

Thus two distinct solutions imply infinitely many solutions. These are affine combinations with coefficients summing to 1; arbitrary linear combinations of solutions of a nonhomogeneous system need not be solutions.

(b) If 25 planes all pass through two distinct points, the entire line through those points lies in each plane and hence in their common intersection. The intersection may be that line or something larger (e.g., all 25 planes coincide).

### Problem 20: A fourth-order tridiagonal system

$$
\begin{cases}
2x+y=0,\\
x+2y+z=0,\\
y+2z+t=0,\\
z+2t=5.
\end{cases}
$$

Perform $R_2\leftarrow R_2-\frac12R_1$, $R_3\leftarrow R_3-\frac23R_2$, and $R_4\leftarrow R_4-\frac34R_3$ successively:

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

The pivots are $2,\frac32,\frac43,\frac54$. Back substitution:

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

## Supplementary Exercises

### Problem 1: Adding a multiple of another row preserves the solution set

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

### Problem 2: Solving matrix equations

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

### Problem 3: Matrices commuting with a given matrix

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

### Problem 4: The product of upper triangular matrices is upper triangular

If $A=(a_{ij}),B=(b_{ij})$ are upper triangular matrices of order $n$, then $a_{ij}=b_{ij}=0$ when $i>j$. Let $C=AB$. When $i>j$,

$$
c_{ij}=\sum_{k=1}^n a_{ik}b_{kj}.
$$

- If $k<i$, then $a_{ik}=0$.
- If $k\ge i$, since $i>j$, we must have $k>j$, and hence $b_{kj}=0$.

Thus every product is zero, $c_{ij}=0$, and $C$ is upper triangular.

### Problem 5: Find all real 2 × 2 matrices satisfying $A^2=O$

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
