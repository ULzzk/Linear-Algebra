# HW2 · Geometry of Linear Systems and Matrix Operations

[Language / 语言选择](../../../README.md) · [中文](../../../zh/%E4%BD%9C%E4%B8%9A/%E5%85%A8%E4%BD%9C%E4%B8%9A/HW2.md)

## Section 1.2

### Problem 5: Line of intersection in four-dimensional space

The three hyperplanes $t=0,z=0,x+y+z+t=1$ intersect to give $x+y=1$. Set $y=0$ or $x=0$ to obtain $(1,0,0,0)$ and $(0,1,0,0)$, respectively. Their line of intersection is

$$
(x,y,z,t)=(1-s,s,0,0),\quad s\in\mathbb R.
$$

### Problem 7: Solvable and unsolvable right-hand sides

Let

$$
u\begin{pmatrix}1\\2\\3\end{pmatrix}
+v\begin{pmatrix}1\\0\\1\end{pmatrix}
+w\begin{pmatrix}1\\3\\4\end{pmatrix}=b.
$$

The third component of each column vector is the sum of its first two components, so the solvability condition is $b_3=b_1+b_2$. For example:

- $b=(1,2,3)^T$, and we may take $(u,v,w)=(1,0,0)$;
- $b=(1,0,1)^T$, and we may take $(u,v,w)=(0,1,0)$;
- Neither $b=(1,2,2)^T$ nor $(1,3,5)^T$ satisfies this condition, so neither system has a solution.

Since the first two columns are linearly independent and both lie in the plane $b_3=b_1+b_2$, they actually span that plane.

### Problem 8: Inconsistent system

$$
\begin{cases}
u+v+w=2,\\
u+2v+3w=1,\\
v+2w=0.
\end{cases}
$$

The left-hand side of row equation $E_1-E_2+E_3$ is zero and the right-hand side is $2-1+0=1$, so there is no solution. Let the last term be $a$ and perform $R_2-R_1$:

$$
\left[\begin{array}{ccc|c}1&1&1&2\\1&2&3&1\\0&1&2&a\end{array}\right]
\longrightarrow
\left[\begin{array}{ccc|c}1&1&1&2\\0&1&2&-1\\0&1&2&a\end{array}\right].
$$

Therefore we must take $a=-1$. Now set $w=0$ to obtain $v=-1,u=3$. One solution is $(3,-1,0)$.

### Problem 17: Common line of intersection of three planes

$$
\begin{cases}x+y+z=2,\\x+2y+z=3,\\2x+3y+2z=5.\end{cases}
$$

The third equation is the sum of the first two, so every point satisfying the first two also satisfies the third. Elimination:

$$
\left[\begin{array}{ccc|c}1&1&1&2\\1&2&1&3\\2&3&2&5\end{array}\right]
\longrightarrow
\left[\begin{array}{ccc|c}1&1&1&2\\0&1&0&1\\0&0&0&0\end{array}\right].
$$

Therefore $y=1,x+z=1$, for example the three solutions $(1,1,0),(0,1,1),(2,1,-1)$.

### Problem 18: Moving the third plane

Change the third row of Problem 17 to $2x+3y+2z=9$. The sum of the first two rows remains $2x+3y+2z=5$, but $5\ne9$, so there is no solution. Geometrically, the third plane does not intersect the line common to the first two.

### Problem 19: Linear dependence of columns

The coefficient matrix in Problem 17 is

$$
A=\begin{pmatrix}1&1&1\\1&2&1\\2&3&2\end{pmatrix}.
$$

The third column equals the first, so the matrix is singular. Two sets of coefficients satisfying $Ax=(2,3,5)^T$ are $(1,1,0)^T,(0,1,1)^T$.

If the right-hand side is changed to $(4,6,c)^T$, subtract the first two rows from the third to obtain the final row $[0,0,0\mid c-10]$. The system is solvable if and only if $c=10$.

## Section 1.4

### Problem 2: Matrix-vector multiplication by columns

$$
\begin{pmatrix}4&1\\5&1\\6&1\end{pmatrix}\begin{pmatrix}1\\3\end{pmatrix}
=\begin{pmatrix}4\\5\\6\end{pmatrix}+3\begin{pmatrix}1\\1\\1\end{pmatrix}
=\begin{pmatrix}7\\8\\9\end{pmatrix}.
$$

$$
\begin{pmatrix}1&2&3\\4&5&6\\7&8&9\end{pmatrix}\begin{pmatrix}0\\1\\0\end{pmatrix}
=0\begin{pmatrix}1\\4\\7\end{pmatrix}+1\begin{pmatrix}2\\5\\8\end{pmatrix}+0\begin{pmatrix}3\\6\\9\end{pmatrix}
=\begin{pmatrix}2\\5\\8\end{pmatrix}.
$$

$$
\begin{pmatrix}4&3\\6&6\\8&9\end{pmatrix}\begin{pmatrix}1/2\\1/3\end{pmatrix}
=\tfrac12\begin{pmatrix}4\\6\\8\end{pmatrix}+\tfrac13\begin{pmatrix}3\\6\\9\end{pmatrix}
=\begin{pmatrix}3\\5\\7\end{pmatrix}.
$$

### Problem 11: Row interpretation of matrix multiplication

$$
A=\begin{pmatrix}2&1&4\\0&-1&1\end{pmatrix},\quad
B=\begin{pmatrix}1&1\\0&1\\1&0\end{pmatrix}.
$$

The first row of $AB$ is a linear combination of the rows of $B$ with coefficients $2,1,4$ from the first row of $A$:

$$
2(1,1)+(0,1)+4(1,0)=(6,3).
$$

### Problem 13: Special examples of matrix multiplication

(a) Find a real 2 × 2 matrix such that $A^2=-I$. Let $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$, then

$$
A^2=\begin{pmatrix}a^2+bc&b(a+d)\\c(a+d)&bc+d^2\end{pmatrix}.
$$

Take $a=d=0,b=1,c=-1$ to obtain $A=\begin{pmatrix}0&1\\-1&0\end{pmatrix}$, whose square is $-I$.

(b) Take $B=\begin{pmatrix}0&1\\0&0\end{pmatrix}$; then $B\ne0$ and $B^2=0$.

(c) Take

$$
C=\begin{pmatrix}0&1\\1&0\end{pmatrix},\quad D=\begin{pmatrix}0&-1\\1&0\end{pmatrix}.
$$

$$
CD=\begin{pmatrix}1&0\\0&-1\end{pmatrix},\qquad
DC=\begin{pmatrix}-1&0\\0&1\end{pmatrix}.
$$

Hence $CD=-DC\ne0$.

(d) Two matrices may have all nonzero entries and still have a zero product, for example

$$
E=\begin{pmatrix}1&1\\1&1\end{pmatrix},\quad F=\begin{pmatrix}1&1\\-1&-1\end{pmatrix},\qquad
EF=\begin{pmatrix}0&0\\0&0\end{pmatrix}.
$$

### Problem 19: Outer-product representation of matrix multiplication

$$
AB=\sum_{k=1}^n A_{:,k}B_{k,:}.
$$

Using $A=\begin{pmatrix}1&2\\3&4\end{pmatrix}$ and $B=\begin{pmatrix}5&6\\7&8\end{pmatrix}$ as an example:

$$
AB=\begin{pmatrix}1\\3\end{pmatrix}(5,6)+\begin{pmatrix}2\\4\end{pmatrix}(7,8)
=\begin{pmatrix}5&6\\15&18\end{pmatrix}
+\begin{pmatrix}14&16\\28&32\end{pmatrix}
=\begin{pmatrix}19&22\\43&50\end{pmatrix}.
$$

### Problem 31: Elimination matrices for a tridiagonal matrix

$$
A=\begin{pmatrix}2&-1&0&0\\-1&2&-1&0\\0&-1&2&-1\\0&0&-1&2\end{pmatrix}.
$$

Elimination successively uses

$$
E_{21}=\begin{pmatrix}1&0&0&0\\1/2&1&0&0\\0&0&1&0\\0&0&0&1\end{pmatrix},\quad
E_{32}=\begin{pmatrix}1&0&0&0\\0&1&0&0\\0&2/3&1&0\\0&0&0&1\end{pmatrix},\quad
E_{43}=\begin{pmatrix}1&0&0&0\\0&1&0&0\\0&0&1&0\\0&0&3/4&1\end{pmatrix}.
$$

The corresponding results at each step are

$$
E_{21}A=\begin{pmatrix}2&-1&0&0\\0&3/2&-1&0\\0&-1&2&-1\\0&0&-1&2\end{pmatrix},
$$

$$
E_{32}E_{21}A=\begin{pmatrix}2&-1&0&0\\0&3/2&-1&0\\0&0&4/3&-1\\0&0&-1&2\end{pmatrix},
$$

$$
E_{43}E_{32}E_{21}A=\begin{pmatrix}2&-1&0&0\\0&3/2&-1&0\\0&0&4/3&-1\\0&0&0&5/4\end{pmatrix}.
$$

Note: The last two operations must left-multiply the result of the preceding step, rather than only the original matrix $A$.

### Problem 44: Associativity of matrix multiplication

Let $B=(b_1,\ldots,b_n)$. For any column $c=(c_1,\ldots,c_n)^T$,

$$
(AB)c=\sum_k c_kAb_k=A\Big(\sum_k c_kb_k\Big)=A(Bc).
$$

Apply this identity to every column of $C$, so $(AB)C=A(BC)$. The original answer to the blank is **columns**.

### Problem 46: Verifying block matrix multiplication

(1) Take $A=(1,2),B=(3,4),C=(5,6)^T,D=(7,8)^T$,

$$
(A\ B)\binom CD=(1,2,3,4)\begin{pmatrix}5\\6\\7\\8\end{pmatrix}=70,
\qquad
AC+BD=17+53=70.
$$

(2) Let both 3 × 3 matrices have all entries equal to 1. Partition according to $2+1$ and take

$$
A=\begin{pmatrix}1&1\\1&1\end{pmatrix},\quad
B=\begin{pmatrix}1\\1\end{pmatrix},\quad C=(1,1),\quad D=(1).
$$

$$
\begin{pmatrix}A&B\\C&D\end{pmatrix}^2=
\begin{pmatrix}A^2+BC&AB+BD\\CA+DC&CB+D^2\end{pmatrix}
=\begin{pmatrix}3&3&3\\3&3&3\\3&3&3\end{pmatrix}.
$$

This agrees with ordinary entrywise computation of the matrix product. The handwritten lower-left and lower-right block products were in the wrong order; use $CA+DC$ and $CB+D^2$ with compatible dimensions.

### Problem 49: Schur complement

Assume $A$ is invertible. Left-multiply the first block row by $CA^{-1}$ and subtract it from the second block row to obtain

$$
\begin{pmatrix}I&0\\-CA^{-1}&I\end{pmatrix}
\begin{pmatrix}A&B\\C&D\end{pmatrix}
=\begin{pmatrix}A&B\\0&D-CA^{-1}B\end{pmatrix}.
$$

Hence the Schur complement is $\boxed{S=D-CA^{-1}B}$.

## Supplementary Exercises

### Problem 1 (a): Powers of a rotation matrix

Let $A=\begin{pmatrix}\cos\theta&-\sin\theta\\\sin\theta&\cos\theta\end{pmatrix}$. Prove that for every positive integer $n$,

$$
A^n=\begin{pmatrix}\cos n\theta&-\sin n\theta\\\sin n\theta&\cos n\theta\end{pmatrix}.
$$

**Mathematical induction:** $n=1$ clearly holds. The original notes also compute the square:

$$
A^2=\begin{pmatrix}
\cos^2\theta-\sin^2\theta&-2\sin\theta\cos\theta\\
2\sin\theta\cos\theta&\cos^2\theta-\sin^2\theta
\end{pmatrix}
=\begin{pmatrix}\cos2\theta&-\sin2\theta\\\sin2\theta&\cos2\theta\end{pmatrix}.
$$

If it holds when $n=k$, then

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

Thus the result holds. The original complete homework contains only part (a); the solution to (b) is in [Supplementary HW2](../Supplementary-Exercises/HW2.md), and the related marginal note is included here.

**(a) Geometric note:** $A$ is a rotation matrix with determinant 1. Performing $n$ rotations by angle $\theta$ is equivalent to one rotation by angle $n\theta$.

**(b) Powers of a third-order Jordan-type matrix (original supplementary marginal note).**

Let

$$
J=\begin{pmatrix}\lambda&1&0\\0&\lambda&1\\0&0&\lambda\end{pmatrix}=\lambda I+N,
\qquad
N=\begin{pmatrix}0&1&0\\0&0&1\\0&0&0\end{pmatrix}.
$$

$$
N^2=\begin{pmatrix}0&0&1\\0&0&0\\0&0&0\end{pmatrix},\qquad N^3=0.
$$

$\lambda I$ and $N$ commute, and $N^k=0$ holds for $k\ge3$, so only the first three terms of the binomial expansion are needed. For $n\ge2$,

$$
J^n=\lambda^nI+n\lambda^{n-1}N+\binom n2\lambda^{n-2}N^2
=\begin{pmatrix}
\lambda^n&n\lambda^{n-1}&\frac{n(n-1)}2\lambda^{n-2}\\
0&\lambda^n&n\lambda^{n-1}\\
0&0&\lambda^n
\end{pmatrix}.
$$

If $n=1$, directly take $J$. For $\lambda=0$, use the finite binomial expansion or powers of $N$, avoiding the multiplication of zero coefficients by expressions with negative exponents.


### Problem 2: 2 × 2 involutory matrices

For $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$, the condition $A^2=I$ is equivalent to

$$
a^2+bc=1,\quad b(a+d)=0,\quad c(a+d)=0,\quad bc+d^2=1.
$$

- If $a+d\ne0$, then $b=c=0$ and $a^2=d^2=1$. Only $a=d=1$ or $a=d=-1$ is possible.
- If $a+d=0$, then $d=-a$, and only $a^2+bc=1$ is required.

Thus all real 2 × 2 involutory matrices are

$$
\boxed{I_2,\quad -I_2,\quad \begin{pmatrix}a&b\\c&-a\end{pmatrix}\ (a^2+bc=1)}.
$$

### Problem 3: Products of unit lower triangular matrices are unit lower triangular

Let $A,B$ be lower triangular matrices of order $n$ with all diagonal entries equal to 1. When $i<j$, $a_{ij}=b_{ij}=0$. Let $C=AB$.

When $i<j$:

$$
c_{ij}=\sum_{k=1}^n a_{ik}b_{kj}=0,
$$

If $k>i$, then $a_{ik}=0$; if $k\le i$, then $k<j$, giving $b_{kj}=0$. Hence $C$ is lower triangular.

On the diagonal:

$$
c_{ii}=\sum_{k=1}^n a_{ik}b_{ki}.
$$

If $k<i$, then $b_{ki}=0$; if $k>i$, then $a_{ik}=0$; only when $k=i$ do we have $a_{ii}b_{ii}=1$. Therefore $c_{ii}=1$, and $C$ is unit lower triangular.

### Problem 4: Cyclic property of the trace of a product

Let $A\in\mathbb R^{m\times n},B\in\mathbb R^{n\times m}$ and set $C=AB,D=BA$. Since the order of a finite double sum can be exchanged,

$$
\begin{aligned}
\operatorname{tr}(AB)&=\sum_{i=1}^m c_{ii}=\sum_{i=1}^m\sum_{k=1}^n a_{ik}b_{ki},\\
\operatorname{tr}(BA)&=\sum_{k=1}^n d_{kk}=\sum_{k=1}^n\sum_{i=1}^m b_{ki}a_{ik}=\operatorname{tr}(AB).
\end{aligned}
$$

The two products may have different orders, but their traces remain equal.

### Problem 5: Matrices commuting with all square matrices

Let $A$ commute with every real matrix of the same order. Take the matrix $E_{ij}=e_ie_j^T$ with only entry $(i,j)$ equal to 1 and all other entries zero. From

$$
AE_{ij}=E_{ij}A,
$$

Only column $j$ on the left can be nonzero; it is column $i$ of $A$. Only row $i$ on the right can be nonzero; it is row $j$ of $A$. Comparing entry $(i,j)$ gives $a_{ii}=a_{jj}$, i.e., all diagonal entries agree. By taking $E_{ii}$ and comparing the other positions, the off-diagonal entries in row $i$ and column $i$ vanish, so $A$ is diagonal.

Therefore $\boxed{A=\lambda I_n}$, where $\lambda\in\mathbb R$. Conversely, every scalar matrix commutes with all matrices of the same order.
