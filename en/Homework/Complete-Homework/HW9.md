# HW9

[Language / 语言选择](../../../README.md) · [中文](../../../zh/%E4%BD%9C%E4%B8%9A/%E5%85%A8%E4%BD%9C%E4%B8%9A/HW9.md)

## 4.2 Properties of Determinants

### Problem 2

A third-order matrix $A$ satisfies $\det A=-1$, then
$$
\det(\tfrac12 A)=-\tfrac18,\quad\det(-A)=1,\quad
\det(A^2)=1,\quad\det(A^{-1})=-1.
$$
Apply $\det(kA)=k^n\det A$, multiplicativity, and properties of inverses respectively.

### Problem 4

Perform row elimination on the following matrix (without scaling rows):
$$
A=\begin{pmatrix}1&2&-2&0\\2&3&-4&1\\-1&-2&0&2\\0&2&5&3\end{pmatrix}
\longrightarrow
\begin{pmatrix}1&2&-2&0\\0&-1&0&1\\0&0&-2&2\\0&0&0&10\end{pmatrix}.
$$
Hence $\det A=1(-1)(-2)10=20$.

$$
B=\begin{pmatrix}2&-1&0&0\\-1&2&-1&0\\0&-1&2&-1\\0&0&-1&-2\end{pmatrix}
\longrightarrow
\begin{pmatrix}2&-1&0&0\\0&3/2&-1&0\\0&0&4/3&-1\\0&0&0&-11/4\end{pmatrix}.
$$
The product of the pivots is $-11$. Swap the third and fourth rows of the original matrix to obtain $C$. The pivots after another elimination are $2,3/2,-1,-11/3$, hence $\det C=11$.

Note: A fourth-order determinant generally has $4!=24$ terms; the diagonal mnemonic for third-order determinants does not generalize directly.

### Problem 7

(a) $A=(1,4,2)^T(2,-1,2)$ is a rank-one matrix, $\det A=0$.

(b) $U=\begin{pmatrix}4&4&8&8\\0&1&2&2\\0&0&2&6\\0&0&0&2\end{pmatrix}$, hence $\det U=16$.

(c) $\det U^T=16$；(d) $\det U^{-1}=1/16$。

(e) $M$ is obtained from $U$ by reversing the order of the rows. This reversing permutation is equivalent to two row swaps, with sign $+1$, so $\det M=16$.

### Problem 12: Vandermonde determinant

$$
\begin{vmatrix}1&a&a^2\\1&b&b^2\\1&c&c^2\end{vmatrix}
=\begin{vmatrix}1&a&a^2\\0&b-a&b^2-a^2\\0&c-a&c^2-a^2\end{vmatrix}.
$$
Factor out the common factors from the last two rows:
$$
(b-a)(c-a)\begin{vmatrix}1&a&a^2\\0&1&b+a\\0&1&c+a\end{vmatrix}
=(b-a)(c-a)(c-b).
$$
This method also works when some parameters coincide, without needing division by $b-a$.

### Problem 25

$$
A=\begin{pmatrix}3&3&4\\6&8&7\\-3&5&-9\end{pmatrix}
=\begin{pmatrix}1&0&0\\2&1&0\\-1&4&1\end{pmatrix}
\begin{pmatrix}3&3&4\\0&2&-1\\0&0&-1\end{pmatrix}=LU.
$$
$\det L=1$，$\det U=-6$，$\det A=-6$，
$\det(U^{-1}L^{-1})=-1/6$，$\det(U^{-1}L^{-1}A)=1$。

### Problem 35

Every row of the fourth-order matrix $M$ is $(a,b,c,d)$. Find $\det(I+M)$.

Subtract the first row from each of the other three rows, then add each of the other three columns to the first column to obtain
$$
\begin{pmatrix}1+a&b&c&d\\a&1+b&c&d\\a&b&1+c&d\\a&b&c&1+d\end{pmatrix}
\longrightarrow
\begin{pmatrix}1+a&b&c&d\\-1&1&0&0\\-1&0&1&0\\-1&0&0&1\end{pmatrix}
\longrightarrow
\begin{pmatrix}1+a+b+c+d&b&c&d\\0&1&0&0\\0&0&1&0\\0&0&0&1\end{pmatrix}.
$$
Hence $\det(I+M)=1+a+b+c+d$. In particular, when all four parameters are 1 the result is 5. The last row/column transformation in the original manuscript was written incorrectly; the method of row subtraction and column addition is preserved and corrected above.

## 4.3 Determinant Expansion

### Problem 1

$$
A=\begin{pmatrix}0&1&0&0\\1&0&1&0\\0&1&0&1\\0&0&1&0\end{pmatrix},\quad
B=\begin{pmatrix}0&0&1&2\\0&3&4&5\\6&7&8&9\\0&0&0&1\end{pmatrix}.
$$
By the permutation formula, each matrix has only one nonzero term. For $A$ use $a_{12}a_{21}a_{34}a_{43}$, requiring two swaps, so $\det A=1$. For $B$ use $b_{13}b_{22}b_{31}b_{44}$, requiring one swap, so $\det B=-18$.

### Problem 4

(a) $a_{ij}=\min(i,j)$, and the fourth-order matrix is
$$
A=\begin{pmatrix}1&1&1&1\\1&2&2&2\\1&2&3&3\\1&2&3&4\end{pmatrix}
=\begin{pmatrix}1&0&0&0\\1&1&0&0\\1&1&1&0\\1&1&1&1\end{pmatrix}
\begin{pmatrix}1&1&1&1\\0&1&1&1\\0&0&1&1\\0&0&0&1\end{pmatrix}.
$$
All four pivots are 1, so $\det A=1$. (If $U=E_3E_2E_1A$, then $L=E_1^{-1}E_2^{-1}E_3^{-1}$.)

(b) If $a_{ij}=\min(n_i,n_j)$, $(n_1,n_2,n_3,n_4)=(2,6,8,10)$,
$$
\begin{pmatrix}2&2&2&2\\2&6&6&6\\2&6&8&8\\2&6&8&10\end{pmatrix}
\longrightarrow
\begin{pmatrix}2&2&2&2\\0&4&4&4\\0&0&2&2\\0&0&0&2\end{pmatrix}.
$$
the determinant is 32. In general, for $n_1\le n_2\le n_3\le n_4$, subtract the preceding row from each row from bottom to top. Hence the determinant is $n_1(n_2-n_1)(n_3-n_2)(n_4-n_3)$.

### Problem 8

$A_n$ has zero diagonal entries and all off-diagonal entries equal to 1. $\det A_2=-1,\det A_3=2,\det A_4=-3$.

The original notes expand by cofactors along the first row. Denote $d_n=\det A_n$, and use row and column swaps to make all nonzero signed cofactor values identical, obtaining
$$
d_n=-(n-1)(d_{n-1}+d_{n-2}),\qquad d_n=(-1)^{n-1}(n-1).
$$
Another direct verification: $A_n=\mathbf1\mathbf1^T-I$; the eigenvalue along $\mathbf1$ is $n-1$ and the eigenvalue on its orthogonal complement is $-1$. Therefore the determinant is the product above.

### Problem 11

$A$ is $m\times n$, and $B$ is $n\times m$. Prove
$$
\det\begin{pmatrix}0&A\\-B&I\end{pmatrix}=\det(AB).
$$
Right-multiply by a block elementary matrix of determinant 1:
$$
\begin{pmatrix}0&A\\-B&I\end{pmatrix}\begin{pmatrix}I&0\\B&I\end{pmatrix}
=\begin{pmatrix}AB&A\\0&I\end{pmatrix}.
$$
Taking determinants on both sides gives the result. Original example:
- $m<n$，$A=(1,2), B=(2,1)^T$，$\det(AB)=4=\det\begin{pmatrix}0&1&2\\-2&1&0\\-1&0&1\end{pmatrix}$。
- $m>n$，$A=(1,2)^T,B=(1,2)$，$\det(AB)=0=\det\begin{pmatrix}0&0&1\\0&0&2\\-1&-2&1\end{pmatrix}$。

The latter is necessarily singular because $\operatorname{rank}(AB)\le n<m$.

### Problem 17

$$
A=\begin{pmatrix}1&0&0&1\\0&1&1&1\\1&1&0&1\\1&0&0&1\end{pmatrix},\quad
B=\begin{pmatrix}1&0&0&2\\0&3&4&5\\5&4&0&3\\2&0&0&1\end{pmatrix}.
$$
The two choices of nonzero terms are $(1,3,2,4)$ (odd permutation) and $(4,3,2,1)$ (even permutation), so
$\det A=1-1=0$，$\det B=2\cdot4\cdot4\cdot2-1\cdot4\cdot4\cdot1=48$。

### Problem 27

$A_n$ is the second-difference matrix with diagonal 2 and adjacent upper and lower diagonals $-1$; $B_n$ only changes $a_{11}$ to 1. Using linearity in the first row:
$$
\det B_n=\det A_n-\det A_{n-1}=(n+1)-n=1.
$$

### Problem 36: Schur complement

$$
\begin{pmatrix}I&0\\-CA^{-1}&I\end{pmatrix}
\begin{pmatrix}A&B\\C&D\end{pmatrix}
=\begin{pmatrix}A&B\\0&D-CA^{-1}B\end{pmatrix}.
$$
If $A$ is invertible, the left multiplier has determinant 1, so
$$
\det\begin{pmatrix}A&B\\C&D\end{pmatrix}=\det A\det(D-CA^{-1}B).
$$
If all blocks have the same order and $AC=CA$, then $ACA^{-1}=C$, hence
$$
\det A \det(D-CA^{-1}B)=\det(AD-CB).
$$
Supplement: If $A$ is singular but still commutes with $C$, replace $A$ with $A+\varepsilon I$ and let $\varepsilon\to0$ by continuity. The conclusion still holds.

## Supplementary Exercises

### Problem 1: Real upper triangular orthogonal matrices

Let the real upper triangular matrix $Q$ be orthogonal. Then $Q^{-1}=Q^T$. The inverse of an invertible upper triangular matrix remains upper triangular, so $Q^T$ is both upper and lower triangular and must be diagonal. Also $Q^TQ=I$, so every diagonal entry $q_{ii}^2=1$, i.e., $q_{ii}=\pm1$.

### Problem 2: Gram–Schmidt and QR

Given the basis $\alpha_1=(1,1,0,0)^T,\alpha_2=(1,0,1,0)^T,\alpha_3=(-1,0,0,1)^T,\alpha_4=(1,-1,-1,1)^T$ of $\mathbb R^4$.

Successively remove projections onto the preceding orthogonal vectors, then normalize:
$$
u_k=\alpha_k-\sum_{i<k}(q_i^T\alpha_k)q_i,\qquad q_k=\frac{u_k}{\|u_k\|}.
$$
Obtain
$$
q_1=\frac{(1,1,0,0)^T}{\sqrt2},\quad
q_2=\frac{(1,-1,2,0)^T}{\sqrt6},\quad
q_3=\frac{(-1,1,1,3)^T}{2\sqrt3},\quad
q_4=\frac{(1,-1,-1,1)^T}{2}.
$$
Arrange the given basis as columns of
$$
A=\begin{pmatrix}1&1&-1&1\\1&0&0&-1\\0&1&0&-1\\0&0&1&1\end{pmatrix}=QR,
$$
$$
Q=(q_1,q_2,q_3,q_4),\qquad
R=Q^TA=\begin{pmatrix}
\sqrt2&\sqrt2/2&-\sqrt2/2&0\\
0&\sqrt6/2&-\sqrt6/6&0\\
0&0&2/\sqrt3&0\\0&0&0&2
\end{pmatrix}.
$$

### Problem 3: QR factorization and its uniqueness for real invertible square matrices

**Existence:** Let $A=(\alpha_1,\ldots,\alpha_n)$. Because the columns are linearly independent, sequential Gram–Schmidt orthogonalization yields each $u_k\ne0$. The method of Problem 2 gives $Q=(q_1,\ldots,q_n)$ satisfying $Q^TQ=I$.
$$
\alpha_k=\sum_{i=1}^k q_i r_{ik},\quad r_{ik}=q_i^T\alpha_k,\quad r_{kk}=\|u_k\|>0.
$$
Therefore $R=Q^TA$ is upper triangular with positive diagonal entries, and $A=QR$.

**Uniqueness:** If $A=Q_1R_1=Q_2R_2$, then $Q_2^TQ_1=R_2R_1^{-1}$. The left-hand side is orthogonal and the right-hand side is upper triangular. By Problem 1, this matrix is diagonal with diagonal entries $\pm1$. Since the diagonal entries of $R_1,R_2$ are positive, it must equal $I$. Thus $Q_1=Q_2,R_1=R_2$.

### Problem 4: Orthonormal basis of a solution space in six-dimensional space

Find an orthonormal basis of the solution space of $x_1-x_2+x_3-x_4+x_5-x_6=0$.

Take the general basis $(1,1,0,0,0,0)^T,(-1,0,1,0,0,0)^T,(1,0,0,1,0,0)^T,(-1,0,0,0,1,0)^T,(1,0,0,0,0,1)^T$ corresponding to five free variables. Applying Gram–Schmidt as in Problem 2 gives
$$
\begin{aligned}
q_1&=(1,1,0,0,0,0)^T/\sqrt2,\\
q_2&=(-1,1,2,0,0,0)^T/\sqrt6,\\
q_3&=(1,-1,1,3,0,0)^T/\sqrt{12},\\
q_4&=(-1,1,-1,1,4,0)^T/\sqrt{20},\\
q_5&=(1,-1,1,-1,1,5)^T/\sqrt{30}.
\end{aligned}
$$
The first component of the second initial basis vector was written as 1 in the original notes, which does not satisfy the equation. It has been changed to -1 (consistent with the subsequent orthogonalization). The fourth initial basis vector was given with opposite sign $ (1,0,0,0,-1,0)^T$, so $q_4$ may be negated as a whole without changing the rest. The five unit vectors are mutually orthogonal and satisfy the original equation, forming the required basis.

### Problem 5: Full QR and the four fundamental subspaces

$A$ is a full-column-rank matrix of size $m\times n$. MATLAB's `[Q,R]=qr(A)` gives the full QR factorization:
$$
A=\underbrace{(Q_1\ Q_2)}_{m\times m}\begin{pmatrix}R_1\\0\end{pmatrix}=Q_1R_1,
$$
where $Q_1$ is $m\times n$, $Q_2$ is $m\times(m-n)$, and $R_1$ is an invertible upper triangular matrix of size $n\times n$.

(a) The columns of $Q_1$ are an orthonormal basis of $C(A)$ (the column space).

(b) $Q_1^TQ_2=0$, so $A^TQ_2=R_1^TQ_1^TQ_2=0$. $Q_2$ has $m-n$ orthonormal columns, which form an orthonormal basis of the left null space $N(A^T)$.
