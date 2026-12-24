# HW2 Supplementary Exercises · Special Matrices and Block Operations

[Language / 语言选择](../../../README.md) · [中文](../../../zh/%E4%BD%9C%E4%B8%9A/%E8%A1%A5%E5%85%85%E9%A2%98/HW2.md)

Corresponds to the supplementary exercises in [Complete HW2](../Complete-Homework/HW2.md). This page also preserves the original supplementary Jordan-type matrix powers, trace annotations, and two extensions.

## Problem 1 (a): Powers of rotation matrices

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

Thus the conclusion holds.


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

## Problem 2: 2 × 2 involutory matrices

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

## Problem 3: Products of unit lower triangular matrices are unit lower triangular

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

## Problem 4: Cyclic property of the trace of a matrix product

Let $A\in\mathbb R^{m\times n},B\in\mathbb R^{n\times m}$ and set $C=AB,D=BA$. Since the order of a finite double sum can be exchanged,

$$
\begin{aligned}
\operatorname{tr}(AB)&=\sum_{i=1}^m c_{ii}=\sum_{i=1}^m\sum_{k=1}^n a_{ik}b_{ki},\\
\operatorname{tr}(BA)&=\sum_{k=1}^n d_{kk}=\sum_{k=1}^n\sum_{i=1}^m b_{ki}a_{ik}=\operatorname{tr}(AB).
\end{aligned}
$$

The two products may have different orders, but their traces remain equal.


**Original marginal note (important):** The trace permits cyclic permutation of the factors in a product. When dimensions are compatible,

$$
\operatorname{tr}(ABC)=\operatorname{tr}(BCA)=\operatorname{tr}(CAB).
$$

Do not confuse cyclic permutation with arbitrary interchange of factors. In particular, if $x\in\mathbb R^{n\times1},A\in\mathbb R^{n\times n}$, then $x^TAx$ is a scalar, so

$$
\operatorname{tr}(x^TAx)=x^TAx=\operatorname{tr}(Axx^T).
$$

## Problem 5: Matrices commuting with all square matrices

**Key point (starred in the original problem).**

Let $A$ commute with every real matrix of the same order. Take the matrix $E_{ij}=e_ie_j^T$ with only entry $(i,j)$ equal to 1 and all other entries zero. From

$$
AE_{ij}=E_{ij}A,
$$

Only column $j$ on the left can be nonzero; it is column $i$ of $A$. Only row $i$ on the right can be nonzero; it is row $j$ of $A$. Comparing entry $(i,j)$ gives $a_{ii}=a_{jj}$, i.e., all diagonal entries agree. By taking $E_{ii}$ and comparing the other positions, the off-diagonal entries in row $i$ and column $i$ vanish, so $A$ is diagonal.

Therefore $\boxed{A=\lambda I_n}$, where $\lambda\in\mathbb R$. Conversely, every scalar matrix commutes with all matrices of the same order.


## Extension 1: Squaring a matrix by block multiplication

Given

$$
H=\begin{pmatrix}1&1&1&1\\1&1&-1&-1\\1&-1&1&-1\\1&-1&-1&1\end{pmatrix}
=\begin{pmatrix}A&B\\C&D\end{pmatrix},
$$

Partition it into blocks of size $2\times2$. The original marginal note emphasizes block computation:

$$
H^2=\begin{pmatrix}A^2+BC&AB+BD\\CA+DC&CB+D^2\end{pmatrix}.
$$

where $BC=\begin{pmatrix}2&-2\\-2&2\end{pmatrix}$; multiplying the remaining blocks gives

$$
H^2=\begin{pmatrix}4&0&0&0\\0&4&0&0\\0&0&4&0\\0&0&0&4\end{pmatrix}=4I_4.
$$

## Extension 2: Block elimination and the Schur complement

If $A$ is invertible, perform block row elimination first, then block column elimination:

$$
\begin{pmatrix}I&0\\-CA^{-1}&I\end{pmatrix}
\begin{pmatrix}A&B\\C&D\end{pmatrix}
\begin{pmatrix}I&-A^{-1}B\\0&I\end{pmatrix}
=\begin{pmatrix}A&0\\0&D-CA^{-1}B\end{pmatrix}.
$$

Both elimination matrices are invertible and have determinant 1, so they can also be used to derive block determinant formulas.
