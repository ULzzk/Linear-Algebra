# HW4

[Language / 语言选择](../../../README.md) · [中文](../../../zh/%E4%BD%9C%E4%B8%9A/%E5%85%A8%E4%BD%9C%E4%B8%9A/HW4.md)

## 2.1 Vector Spaces and Subspaces

### Problem 2

Determine whether each of the following subsets of $\mathbb R^3$ is a subspace. A subspace must contain the zero vector and be closed under addition and scalar multiplication.

- (a) The plane $b_1=0$: yes, it satisfies the conditions above.
- (b) The plane $b_1=1$: no, it does not contain the zero vector.
- (c) $b_2b_3=0$: no, it is not closed under addition. For example, $u=(1,0,1),v=(1,1,0)$ both satisfy the condition, but $u+v=(2,1,1)$ does not.
- (d) All linear combinations of $(1,1,0),(2,0,1)$: yes, the span of any collection of vectors is a subspace.
- (e) The plane $b_3-b_2+3b_1=0$: yes, it passes through the origin and is closed under linear combinations.

### Problem 3

Find the column spaces and null spaces of the matrices:
$$A=\begin{pmatrix}1&-1\\0&0\end{pmatrix},\quad B=\begin{pmatrix}0&0&3\\1&2&3\end{pmatrix},\quad C=\begin{pmatrix}0&0&0\\0&0&0\end{pmatrix}.$$
Obtain respectively
$$
\begin{aligned}
C(A)&=\operatorname{span}\{(1,0)^T\},&N(A)&=\operatorname{span}\{(1,1)^T\},\\
C(B)&=\mathbb R^2,&N(B)&=\operatorname{span}\{(-2,1,0)^T\},\\
C(C)&=\{(0,0)^T\},&N(C)&=\mathbb R^3.
\end{aligned}
$$
For $B$, swap the two rows and subtract the second from the first to obtain $\begin{pmatrix}1&2&0\\0&0&3\end{pmatrix}$, from which the null space follows.

### Problem 4

Let $L$ be the space of $3\times3$ lower triangular matrices, and $S$ the space of symmetric matrices of the same order.

(1) The smallest subspace containing both is $L+S$. From
$$\dim(L+S)=\dim L+\dim S-\dim(L\cap S)=6+6-3=9,$$
it follows that this is the space of all $3\times3$ matrices.

(2) The largest subspace contained in both is $L\cap S$, the three-dimensional space of all $3\times3$ diagonal matrices.

### Problem 14

Use $E_{ij}$ to denote the $2\times2$ matrix with only entry $(i,j)$ equal to 1. Find the smallest subspace containing each of the following sets of matrices.

- (a) $E_{11},E_{12}$: $\{c_1E_{11}+c_2E_{12}\}$, with the second row zero.
- (b) $E_{11},I_2$: $\{c_1E_{11}+c_2E_{22}\}$, all diagonal matrices.
- (c) $E_{11}+E_{12}$: $\{c(E_{11}+E_{12})\}$, with equal entries in the first row and a zero second row.
- (d) $E_{11}+E_{12},I_2,E_{12}+E_{22}$: their span is the space of all upper triangular matrices $\{c_1E_{11}+c_2E_{12}+c_3E_{22}\}$.

### Problem 20

Determine the following in the space of $3\times3$ matrices:

(a) Skew-symmetric matrices $A^T=-A$ form a subspace: true. The zero matrix belongs to it, and linear combinations remain skew-symmetric. Original example:
$$A=\begin{pmatrix}0&0&1\\0&0&0\\-1&0&0\end{pmatrix},\quad B=\begin{pmatrix}0&2&0\\-2&0&0\\0&0&0\end{pmatrix},$$
their sum is $\begin{pmatrix}0&2&1\\-2&0&0\\-1&0&0\end{pmatrix}$, still skew-symmetric.

(b) Nonsymmetric matrices $A^T\ne A$ form a subspace: false. For example,
$$A=\begin{pmatrix}1&0&0\\1&1&0\\1&1&1\end{pmatrix},\quad B=\begin{pmatrix}1&1&1\\0&1&1\\0&0&1\end{pmatrix};$$
both are nonsymmetric, but $A+B=\begin{pmatrix}2&1&1\\1&2&1\\1&1&2\end{pmatrix}$ is symmetric, and the set does not contain the zero matrix.

(c) Matrices whose null space contains $(1,1,1)^T$ form a subspace: true. Let $x=(1,1,1)^T$. If $Ax=Bx=0$, then $(c_1A+c_2B)x=c_1Ax+c_2Bx=0$.

### Problem 22

Find the conditions on the right-hand sides necessary for the two linear systems to be solvable.

（a）
$$
\left(\begin{array}{rrr|r}1&4&2&b_1\\2&8&4&b_2\\-1&-4&-2&b_3\end{array}\right)
\longrightarrow
\left(\begin{array}{rrr|r}1&4&2&b_1\\0&0&0&b_2-2b_1\\0&0&0&b_3+b_1\end{array}\right).
$$
A solution exists if and only if $b_2=2b_1,b_3=-b_1$.

（b）
$$
\left(\begin{array}{rr|r}1&4&b_1\\2&9&b_2\\-1&-4&b_3\end{array}\right)
\longrightarrow
\left(\begin{array}{rr|r}1&4&b_1\\0&1&b_2-2b_1\\0&0&b_3+b_1\end{array}\right).
$$
A solution exists if and only if $b_1=-b_3$.

## 2.2 Null Spaces and Rank

### Problem 2

Find echelon forms, ranks, free variables, special solutions, and general solutions to homogeneous systems.
$$
A=\begin{pmatrix}1&2&0&1\\0&1&1&0\\1&2&0&1\end{pmatrix}
\longrightarrow\begin{pmatrix}1&2&0&1\\0&1&1&0\\0&0&0&0\end{pmatrix}.
$$
The rank is 2; $z,w$ are free, $y=-z,x=2z-w$, so
$$x_{\rm vec}=z(2,-1,1,0)^T+w(-1,0,0,1)^T.$$
The two columns are special solutions.

$$
B=\begin{pmatrix}1&2&3\\4&5&6\\7&8&9\end{pmatrix}
\longrightarrow\begin{pmatrix}1&2&3\\0&-3&-6\\0&-6&-12\end{pmatrix}
\longrightarrow\begin{pmatrix}1&2&3\\0&-3&-6\\0&0&0\end{pmatrix}.
$$
The rank is 2, $z$ are free, $y=-2z,x=z$, and the general solution is $z(1,-2,1)^T$.

### Problem 9

(a) Reduce and find the special solutions:
$$U=\begin{pmatrix}1&2&3&4\\0&0&1&2\\0&0&0&0\end{pmatrix}
\xrightarrow{R_1-3R_2}
R=\begin{pmatrix}1&2&0&-2\\0&0&1&2\\0&0&0&0\end{pmatrix}.$$
The free variables are $x_2,x_4$, and the two special solutions are $(-2,1,0,0)^T$ and $(2,0,-2,1)^T$, respectively. Thus their arbitrary linear combination is the general solution. Back substitution in $U$ gives the same result.

(b) Change the right-hand side to $(a,b,0)^T$. After reducing the augmented matrix, the right-hand side is $(a-3b,b,0)^T$. Setting all free variables to zero gives the particular solution $(a-3b,0,b,0)^T$. The complete solution is
$$x=(a-3b,0,b,0)^T+c_1(2,0,-2,1)^T+c_2(-2,1,0,0)^T.$$

### Problem 20

A matrix of rank $r$ has an invertible $r\times r$ submatrix. Select using independent rows and pivot columns:

- $A=\begin{pmatrix}1&2&3\\1&2&4\end{pmatrix}$; after $R_2-R_1$, columns 1 and 3 are pivot columns. Take $S=\begin{pmatrix}1&3\\1&4\end{pmatrix}$.
- $A=\begin{pmatrix}1&2&3\\2&4&6\end{pmatrix}$; after $R_2-2R_1$, only column 1 is a pivot column. Take $S=(1)$.
- $A=\begin{pmatrix}0&1&0\\0&0&0\\0&0&1\end{pmatrix}$; select rows 1 and 3 and columns 2 and 3 of the original matrix to obtain $S=I_2$.

### Problem 22

$$A=\begin{pmatrix}1&2\\2&4\end{pmatrix},\ B=\begin{pmatrix}2&1&4\\3&1.5&6\end{pmatrix},\ M=\begin{pmatrix}1&b\\c&bc\end{pmatrix}.$$
$$AB=\begin{pmatrix}8&4&16\\16&8&32\end{pmatrix}
\longrightarrow\begin{pmatrix}8&4&16\\0&0&0\end{pmatrix},$$
Hence $\operatorname{rank}(AB)=1$.
$$AM=\begin{pmatrix}1+2c&b+2bc\\2+4c&2b+4bc\end{pmatrix}
\longrightarrow\begin{pmatrix}1+2c&b(1+2c)\\0&0\end{pmatrix}.$$
When $c\ne-1/2$, $\operatorname{rank}(AM)=1$; when $c=-1/2$, $AM=0$ and the rank is zero.

### ★ Problem 24

Every column of $AB$ is a linear combination of the columns of $A$, so $\operatorname{rank}(AB)\le\operatorname{rank}(A)$. Similarly, each row of $AB$ is a linear combination of the rows of $B$, so its row space is contained in the row space of $B$. Since row rank equals column rank, we obtain
$$\operatorname{rank}(AB)\le\operatorname{rank}(B).$$
Altogether $\operatorname{rank}(AB)\le\min(\operatorname{rank}A,\operatorname{rank}B)$.

### ★ Problem 45

Let $A$ be a matrix of size $m\times n$ and rank $r$. Use the column space and free variables to determine $Ax=b$:

- (a) There exist some $b$ for which no solution exists: $r<m$ (and always $r\le n$).
- (b) There are infinitely many solutions for every $b$: $r=m<n$.
- (c) Some $b$ have a unique solution and the rest have none: $r=n<m$.
- (d) There is exactly one solution for every $b$: $r=m=n$.

### Problem 50

Let the general solution to $Ax=(1,3)^T$ be $(1,0)^T+c(0,1)^T$. The first term is a particular solution of the nonhomogeneous equation, so column 1 of $A$ is $(1,3)^T$. The direction vector in the second term belongs to the null space, so column 2 is zero. Hence
$$A=\begin{pmatrix}1&0\\3&0\end{pmatrix}.$$

### Problem 68

Use counterexamples to show that the following three claims do not hold in general.

(a) $A$ and $A^T$ have the same null space. Take
$$A=\begin{pmatrix}1&2\\3&6\end{pmatrix},\quad A^T=\begin{pmatrix}1&3\\2&6\end{pmatrix}.$$
$N(A)=\operatorname{span}\{(-2,1)^T\}$, $N(A^T)=\operatorname{span}\{(-3,1)^T\}$, which are different.

(b) $A$ and $A^T$ have the same free variables. Take
$$A=\begin{pmatrix}1&2&1\\2&3&2\end{pmatrix},\quad A^T=\begin{pmatrix}1&2\\2&3\\1&2\end{pmatrix}.$$
$A$ has one free variable $x_3$, whereas $A^T$ has none.

(c) If $R=\operatorname{rref}(A)$, then $R^T=\operatorname{rref}(A^T)$. Take
$$A=\begin{pmatrix}1&2\\2&4\end{pmatrix},\quad R=\begin{pmatrix}1&2\\0&0\end{pmatrix},\quad R^T=\begin{pmatrix}1&0\\2&0\end{pmatrix}.$$
Since $A^T=A$, $\operatorname{rref}(A^T)=R\ne R^T$.

## Supplementary Exercises

### ★ Problem 1: Schur complement

When $A$ is invertible, block elimination gives
$$
\begin{pmatrix}I&0\\-CA^{-1}&I\end{pmatrix}\begin{pmatrix}A&B\\C&D\end{pmatrix}
=\begin{pmatrix}A&B\\0&D-CA^{-1}B\end{pmatrix}
=\begin{pmatrix}A&B\\0&S\end{pmatrix}.
$$
Continue by right-multiplying by the block elimination matrix:
$$\begin{pmatrix}A&B\\0&S\end{pmatrix}\begin{pmatrix}I&-A^{-1}B\\0&I\end{pmatrix}=\begin{pmatrix}A&0\\0&S\end{pmatrix}.$$
Find the Schur complement in matrix $\begin{pmatrix}2&3&3\\4&1&0\\4&0&1\end{pmatrix}$ ($D=I$).

First partition: $A=(2),B=(3\quad3),C=(4,4)^T,D=I_2$, hence
$$S=I_2-CA^{-1}B=\begin{pmatrix}-5&-6\\-6&-5\end{pmatrix}.$$

Second partition in the marginal note:
$$A=\begin{pmatrix}2&3\\4&1\end{pmatrix},\quad B=(3,0)^T,\quad C=(4\quad0),\quad D=1,$$
Thus $S=1-CA^{-1}B=11/5$.

### Problem 2

Suppose $B$ is an invertible matrix of size $n\times n$ and $C$ is an invertible matrix of size $m\times m$. Find
$$A=\begin{pmatrix}0&B\\C&0\end{pmatrix}$$
its inverse. Swap the two block rows of the augmented matrix, then multiply the two left blocks by $C^{-1},B^{-1}$ respectively, obtaining
$$\left(\begin{array}{cc|cc}0&B&I_n&0\\C&0&0&I_m\end{array}\right)
\longrightarrow
\left(\begin{array}{cc|cc}C&0&0&I_m\\0&B&I_n&0\end{array}\right)
\longrightarrow
\left(\begin{array}{cc|cc}I_m&0&0&C^{-1}\\0&I_n&B^{-1}&0\end{array}\right).$$
Therefore
$$A^{-1}=\begin{pmatrix}0&C^{-1}\\B^{-1}&0\end{pmatrix}.$$
The product of the two block matrices is the identity, as can be verified directly.

### Problem 3

Redefine addition and scalar multiplication on the set $V=\mathbb R^2$:
$$
X\oplus Y=\begin{pmatrix}x_1+y_1\\x_2+y_2+x_1y_1\end{pmatrix},\qquad
\lambda\odot X=\begin{pmatrix}\lambda x_1\\\lambda x_2+\frac{\lambda(\lambda-1)}2x_1^2\end{pmatrix}.
$$
Prove that $V$ is a real vector space. Both operations produce real coordinates and are therefore closed. Verify the eight axioms individually:

1. Commutativity of addition: $x_1y_1=y_1x_1$ directly gives $X\oplus Y=Y\oplus X$.
2. Associativity of addition: both groupings give
   $$(x_1+y_1+z_1,\ x_2+y_2+z_2+x_1y_1+x_1z_1+y_1z_1)^T.$$
3. Zero vector: take $(0,0)^T$; clearly $X\oplus0=X$.
4. Additive inverse: take $X'=(-x_1,x_1^2-x_2)^T$, then $X\oplus X'=0$.
5. Identity scalar: substitute $\lambda=1$ to obtain $1\odot X=X$.
6. Associativity of scalar multiplication:
   $$c_1\odot(c_2\odot X)=\begin{pmatrix}c_1c_2x_1\\c_1c_2x_2+\frac{c_1c_2(c_1c_2-1)}2x_1^2\end{pmatrix}=(c_1c_2)\odot X.$$
7. Distributivity over vector addition: the first coordinate of $c\odot(X\oplus Y)$ is $c(x_1+y_1)$ and the second is
   $$c(x_2+y_2)+cx_1y_1+\frac{c(c-1)}2(x_1+y_1)^2.$$
   The second coordinate of $(c\odot X)\oplus(c\odot Y)$ is
   $$c(x_2+y_2)+\frac{c(c-1)}2(x_1^2+y_1^2)+c^2x_1y_1,$$
   The two expressions agree.
8. Distributivity over scalar addition: the first coordinate of $(c_1+c_2)\odot X$ is $(c_1+c_2)x_1$ and the second is
   $$(c_1+c_2)x_2+\frac{(c_1+c_2)(c_1+c_2-1)}2x_1^2.$$
   On the other side, the second coordinate of $(c_1\odot X)\oplus(c_2\odot X)$ is
   $$(c_1+c_2)x_2+\left[\frac{c_1(c_1-1)+c_2(c_2-1)}2+c_1c_2\right]x_1^2,$$
   These also agree.

Thus all the axioms hold.

Additional insight: The bijection $\phi(x_1,x_2)=(x_1,x_2-x_1^2/2)$ converts the defined operations into ordinary vector addition and scalar multiplication, offering another concise proof.
