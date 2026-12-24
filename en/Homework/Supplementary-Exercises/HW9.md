# HW9 Supplementary Exercises

[Language / 语言选择](../../../README.md) · [中文](../../../zh/%E4%BD%9C%E4%B8%9A/%E8%A1%A5%E5%85%85%E9%A2%98/HW9.md)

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
