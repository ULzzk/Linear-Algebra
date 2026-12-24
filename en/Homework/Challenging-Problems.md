# Challenging Problems and Common Pitfalls

[Language / 语言选择](../../README.md) · [中文](../../zh/%E4%BD%9C%E4%B8%9A/%E9%9A%BE%E9%A2%98.md)

## HW2 · Matrix multiplication counterexamples (Problem 13)

The original notes emphasize that constructing counterexamples is also a proof technique, especially the nonzero anticommuting example in (c).

### (a) Real matrices whose square is the negative identity

Take $A=\begin{pmatrix}0&-1\\1&0\end{pmatrix}$; then $A^2=-I$.

The general real 2 × 2 solution is $A=\begin{pmatrix}a&b\\c&-a\end{pmatrix}$, where $bc=-a^2-1$. This can be shown using the Cayley–Hamilton theorem or direct squaring.

### (b) Nonzero matrices whose square is zero

$B=\begin{pmatrix}0&1\\0&0\end{pmatrix}\ne0$, but $B^2=0$.

The general form is $B=\begin{pmatrix}a&b\\c&-a\end{pmatrix}$, satisfying $bc=-a^2$, with $a,b,c$ not all zero. Note that the sign in the manuscript should be $bc=-a^2$.

### (c) Nonzero anticommuting matrices ★

$$
C=\begin{pmatrix}0&1\\1&0\end{pmatrix},\quad D=\begin{pmatrix}0&-1\\1&0\end{pmatrix}.
$$
$$
CD=\begin{pmatrix}1&0\\0&-1\end{pmatrix},\quad DC=\begin{pmatrix}-1&0\\0&1\end{pmatrix}.
$$
Hence $CD=-DC\ne0$.

For real 2 × 2 matrices, take trace-zero matrices
$$
C=\begin{pmatrix}a&b\\c&-a\end{pmatrix},\quad D=\begin{pmatrix}d&e\\f&-d\end{pmatrix}.
$$
Direct computation gives $CD+DC=(2ad+bf+ce)I$, so the condition is $2ad+bf+ce=0$, and $CD\ne0$ must be checked separately. The original screenshot misplaces the coefficients, which are corrected according to the expansion.

### (d) Nonzero entries but zero product

Take $E=\begin{pmatrix}1&1\\1&1\end{pmatrix},F=\begin{pmatrix}1&1\\-1&-1\end{pmatrix}$; then $EF=0$.

General construction: choose nonzero real numbers $a,b,c,d,e,f$,
$$
E=\begin{pmatrix}ca&cb\\da&db\end{pmatrix},\quad F=\begin{pmatrix}be&bf\\-ae&-af\end{pmatrix}.
$$
Both matrices have only nonzero entries. From $(a,b)(b,-a)^T=0$ we obtain $EF=0$.

## Problem 21: Invertibility of I−AB implies invertibility of I−BA

Given invertible $I-AB$, prove $I-BA$ is invertible. Original marginal note: compare with the Schur determinant identity; one cannot assume $B$ invertible, so a solution directly writing $B(I-AB)^{-1}B^{-1}$ is invalid.

### Method 1: Contradiction and the null space

Suppose some $x\ne0$ satisfies $(I-BA)x=0$, i.e., $BAx=x$. Left-multiply by $A$ to obtain
$$
(I-AB)Ax=0.
$$
However $Ax\ne0$, since otherwise $BAx=0=x$ would be a contradiction. This contradicts the invertibility of $I-AB$.

### Method 2: Construct the inverse

From $B(I-AB)=(I-BA)B$, right-multiply by $(I-AB)^{-1}A$ to obtain
$$
BA=(I-BA)B(I-AB)^{-1}A.
$$
Therefore
$$
(I-BA)\left[I+B(I-AB)^{-1}A\right]=I,
$$
A square matrix with a right inverse is invertible, hence
$$
(I-BA)^{-1}=I+B(I-AB)^{-1}A.
$$
Similarly, $(I+BA)^{-1}=I-B(I+AB)^{-1}A$.

**Original construction idea:** by analogy with a geometric series (as motivation only in general; a convergent series can be used directly only when the spectral radius is less than 1),
$$
(I+BA)^{-1}=I-BA+(BA)^2-\cdots
=I-B[I-AB+(AB)^2-\cdots]A.
$$
The direct product verification above does not depend on series convergence.

### Method 3: Construct a block matrix

$$
M=\begin{pmatrix}I&A\\B&I\end{pmatrix}.
$$
Perform two different block elimination operations:
$$
\begin{pmatrix}I&0\\-B&I\end{pmatrix}M=\begin{pmatrix}I&A\\0&I-BA\end{pmatrix},
\quad
\begin{pmatrix}I&-A\\0&I\end{pmatrix}M=\begin{pmatrix}I-AB&0\\B&I\end{pmatrix}.
$$
Both elimination matrices are invertible. Hence $I-AB$ is invertible if and only if $M$ is invertible, if and only if $I-BA$ is invertible. Replacing $B$ with $-B$ gives the version with plus signs.

### Note: Woodbury matrix identity

The original notes point out that the inverse construction can be understood from the Woodbury identity:
$$
(K+UCV)^{-1}=K^{-1}-K^{-1}U(C^{-1}+VK^{-1}U)^{-1}VK^{-1}.
$$
When the relevant inverses exist, adding a low-rank matrix does not require recomputing the entire large inverse. Instead, use the original inverse and the inverse of a smaller intermediate matrix. Taking $K=C=I,U=-B,V=A$ gives the minus-sign version in this problem.

## Full-rank factorization (Problem 4)

Let $A$ be a real matrix of size $m\times n$.

(a) If $\operatorname{rank}A=n$, then $A^TA$ is invertible. If $A^TAx=0$, then $x^TA^TAx=\|Ax\|^2=0$, hence $Ax=0$. Full column rank implies $x=0$, so its null space contains only zero.

(b) If $\operatorname{rank}A=m$, then $AA^T$ is invertible. Apply (a) to $A^T$.

(c) If $\operatorname{rank}A=r$, there exist a full-column-rank matrix $P$ of size $m\times r$ and a full-row-rank matrix $Q$ of size $r\times n$ such that $A=PQ$. Select $r$ independent columns from $A$ to form $P$, express the remaining columns in this basis, and arrange the coefficients in $Q$. Since the selected columns correspond to unit coordinate vectors, $Q$ has full row rank.

The end of part (b) of the original notes is incomplete, and no complete solution to (c) was found. The above completes them using the conditions of the original problems.

## Matrix transposition as a linear transformation (originally starred)

Problem: Find a fixed second-order matrix $A$ such that every second-order matrix $M$ satisfies $AM=M^T$.

Suppose $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$. Take $M=E_{11}$ to obtain $a=1,c=0$. Then take $M=E_{12}$:
$$
AM=\begin{pmatrix}0&a\\0&c\end{pmatrix},\qquad
M^T=\begin{pmatrix}0&0\\1&0\end{pmatrix},
$$
The first column already yields a contradiction. Thus no such $A$ exists.

**Original notes:** The matrix space $M_2(\mathbb R)$ is a four-dimensional real vector space. Any linear transformation can be implemented via four-dimensional coordinates and a representation matrix of size $4\times4$; only certain special transformations can be implemented directly by left, right, or two-sided multiplication by fixed $2\times2$ matrices.

With basis $(E_{11},E_{12},E_{21},E_{22})$, transposition changes coordinates $(a,b,c,d)^T$ into $(a,c,b,d)^T$, with representation matrix
$$
[T]=\begin{pmatrix}1&0&0&0\\0&0&1&0\\0&1&0&0\\0&0&0&1\end{pmatrix}.
$$
Thus transposition is linear but cannot be expressed as left multiplication by a fixed second-order matrix. For fixed two-sided multiplication $PMQ=M^T$, setting $M=I$ gives $PQ=I$, making it a similarity transformation. Similarity preserves the order of products, whereas transposition reverses it, contradicting the claim for general noncommuting matrices.

| Special transformation | Direct matrix multiplication |
|---|---|
| Elementary row operations | $M\mapsto PM$ |
| Elementary column operations | $M\mapsto MQ$ |
| Scalar multiplication | $M\mapsto(kI)M$ |
| Similarity transformation | $M\mapsto P^{-1}MP$ |
| Congruence transformation | $M\mapsto P^TMP$ |

Other examples of linear transformations: $M\mapsto M+M^T$ (symmetrization), $M\mapsto M-M^T$ (skew-symmetrization), and extracting diagonal entries. The original screenshot also cites $M\mapsto\begin{pmatrix}a+b&0\\c+d&0\end{pmatrix}$ as an example not expressible by direct second-order matrix multiplication; in fact this equals $M\begin{pmatrix}1&0\\1&0\end{pmatrix}$ and can be implemented by right multiplication. This has been corrected.

**Another original note:** After writing down a basis, confirm its linear independence.

## Vandermonde determinant with a missing row

The original notes say to refer to Bilibili; the problem is a determinant of order $n$ with exponents $0,1,\ldots,n-2,n$.
$$
D=\left(\sum_{i=1}^nx_i\right)\prod_{1\le i<j\le n}(x_j-x_i).
$$
Construct a Vandermonde determinant of order $(n+1)$, and compare the coefficient of the $t^{n-1}$ term in the last-column parameter $t$ to prove the result. See [HW10 Supplementary Problem 4](Supplementary-Exercises/HW10.md) for the complete steps.

## Strict diagonal dominance and positivity of the determinant (Problem 10)

Let $A=(a_{ij})$ be a real matrix.

(1) If $|a_{ii}|>\sum_{j\ne i}|a_{ij}|$, then $\det A\ne0$.

Suppose $Ax=0$ has a nonzero solution and choose $|x_k|=\max_i|x_i|>0$. From the equation for row $k$,
$$
|a_{kk}||x_k|=\left|\sum_{i\ne k}a_{ki}x_i\right|\le\sum_{i\ne k}|a_{ki}||x_i|
\le |x_k|\sum_{i\ne k}|a_{ki}|.
$$
cancelling $|x_k|$ contradicts strict diagonal dominance.

(2) If $a_{ii}>\sum_{j\ne i}|a_{ij}|$, then further $\det A>0$.

Construct $B(t)$ with diagonal entries $a_{ii}$, off-diagonal entries $ta_{ij}$, and $0\le t\le1$. Let $f(t)=\det B(t)$, a continuous polynomial, with $f(0)=\prod_i a_{ii}>0$ and $f(1)=\det A$.
For every $t$,
$$
|a_{ii}|=a_{ii}>\sum_{j\ne i}|a_{ij}|\ge\sum_{j\ne i}|ta_{ij}|.
$$
by (1), $f(t)$ is nonzero on this interval. By continuity it cannot change sign, so $f(1)>0$.

## Relationship between the eigenvalues of AB and BA ★

The original block construction is
$$
M=\begin{pmatrix}\lambda I_m&A\\B&I_n\end{pmatrix},\quad
M\begin{pmatrix}I_m&0\\-B&I_n\end{pmatrix}=\begin{pmatrix}\lambda I_m-AB&A\\0&I_n\end{pmatrix}.
$$
and when $\lambda\ne0$,
$$
\begin{pmatrix}I_m&0\\-B/\lambda&I_n\end{pmatrix}M=\begin{pmatrix}\lambda I_m&A\\0&I_n-BA/\lambda\end{pmatrix}.
$$
Comparing the two determinants gives
$$
\boxed{\lambda^n\det(\lambda I_m-AB)=\lambda^m\det(\lambda I_n-BA)}.
$$
The polynomial identity extends to $\lambda=0$. In particular, when $m=n$, $AB$ and $BA$ have exactly the same eigenvalues and algebraic multiplicities (Problem 42).

See also [HW11 Supplementary Exercises](Supplementary-Exercises/HW11.md) and [Complete HW13](Complete-Homework/HW13.md). The original notes also include a web link entitled "What is the relationship between AB and BA?" This document does not depend on the external page.

## Similarity of two rank-one matrices (Supplementary HW13 Problem 1)

Let $A$ be the all-ones matrix of order $n$, and $B$ be zero except in its last column $(1,2,\ldots,n)^T$.

Both $A,B$ have eigenvalue $n$ and $n-1$ zeros. Both null spaces have dimension $n-1$, equal to the algebraic multiplicity of eigenvalue zero. Nonzero eigenvalue $n$ has multiplicity 1, so both are diagonalizable to $\operatorname{diag}(n,0,\ldots,0)$.

**Original colored annotation:** The two matrices have the same eigenvalues and are both diagonalizable, so they are similar. One cannot infer similarity of general matrices only from equality of eigenvalues.
