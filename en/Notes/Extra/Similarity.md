# Similarity · Diagonalization Procedure and Properties

[Language / 语言选择](../../../README.md) · [中文](../../../zh/%E7%AC%94%E8%AE%B0/extra/%E7%9B%B8%E4%BC%BC.md)

## 1. Procedure for determining diagonalizability

Check in order:

1. Is the matrix real symmetric? If so, it is orthogonally diagonalizable.
2. Is it rank one with $\operatorname{tr}(A)\ne0$? If so, it is diagonalizable.
3. Is it triangular with distinct diagonal entries? If so, it is diagonalizable.
4. Does its characteristic polynomial split completely with no repeated roots? If so, it is diagonalizable.
5. Is the algebraic multiplicity equal to the geometric multiplicity for every eigenvalue? If the characteristic polynomial splits completely and all multiplicities agree, it is diagonalizable; otherwise it is not.

**Original marginal note:** If the problem supplies a matrix equation, the minimal polynomial can also be used. For example,

$$
A^2+2A=0\Rightarrow m_A(t)\mid t(t+2),
$$

$$
A^2+3A+2I=0\Rightarrow m_A(t)\mid(t+1)(t+2).
$$

In both cases the annihilating polynomial is a product of distinct linear factors, so the matrix is diagonalizable. Equivalently, the geometric multiplicity of every eigenvalue equals its algebraic multiplicity.

## 2. Relationship between an adjugate and eigenvalues

Let $A$ be invertible, with $Ax=\lambda x$. Since

$$
A^\ast=|A|A^{-1},
$$

Hence

$$
A^\ast x=|A|A^{-1}x=\frac{|A|}{\lambda}x.
$$

here $A^\ast$ denotes the adjugate, $|A|=\det A$.

## 3. Five transformations preserving similarity of A and B

Let $P^{-1}AP=B$. For inverses assume $A,B$ is invertible; the other properties generally do not require invertibility.

| Matrix operation | Similarity relationship | Corresponding similarity transformation |
|---|---|---|
| Shift | $A+kI\sim B+kI$ | $P$ |
| Higher powers | $A^n\sim B^n$ | $P$ |
| Inverse | $A^{-1}\sim B^{-1}$ | $P$ |
| Adjugate | $A^\ast\sim B^\ast$ | $P$ |
| Transpose | $A^T\sim B^T$ | $(P^T)^{-1}$ |

Proof:

$$
P^{-1}(A+kI)P=P^{-1}AP+kI=B+kI,
$$

$$
(P^{-1}AP)^n=P^{-1}A^nP=B^n,
$$

$$
(P^{-1}AP)^{-1}=P^{-1}A^{-1}P=B^{-1},
$$

$$
(P^{-1}AP)^\ast=P^\ast A^\ast(P^{-1})^\ast=P^{-1}A^\ast P=B^\ast
$$

(using $P^\ast=(\det P)P^{-1}$ and $(P^{-1})^\ast=(\det P)^{-1}P$),

$$
(P^{-1}AP)^T=P^TA^T(P^T)^{-1}=B^T.
$$

**Original note emphasis:** Similarity relationships implemented by the same $P$ can be combined linearly and transformed polynomially, for example

$$
f(A)+aA^\ast+bA^{-1}\sim f(B)+aB^\ast+bB^{-1}.
$$

for instance $A+A^{-1}\sim B+B^{-1}$, and $3A+2A^{-1}+A^\ast\sim3B+2B^{-1}+B^\ast$. The transpose generally uses a different similarity matrix; it cannot be arbitrarily mixed into the same linear combination.

Another example: if $A$ is invertible, then $AB\sim BA$, because

$$
A^{-1}(AB)A=BA.
$$

that is, directly take $P=A$ (there is no need to assume $A^{-1}\sim B^{-1}$ beforehand).

### Converse implications

Properties (1), (3), and (5) above can conversely imply $A\sim B$, whereas (2) and (4) generally cannot:

- If $A^n\sim B^n$, not necessarily $A\sim B$; e.g., two different matrices whose squares are zero.
- If $A^\ast\sim B^\ast$, not necessarily $A\sim B$; e.g., two matrices with ranks both $\le n-2$ but different ranks, each having zero adjugate.

Counterexamples involving powers and adjugates depend on the particular dimension and exponent. Both were starred in the original notes.

## 4. Shifting eigenvalues: changing the object of study

If the diagonalizable matrix $A$ of order $3$ has eigenvalues $\lambda_1=\lambda_2=k$ and $\lambda_3\ne k$, then $A-kI$ has eigenvalues $0,0,\lambda_3-k$ and rank one.

Let $P=(\xi_1,\xi_2,\xi_3)$ be an eigenvector matrix. Then

$$
(A-kI)P=[0,0,(\lambda_3-k)\xi_3],
$$

$$
A=[0,0,(\lambda_3-k)\xi_3]P^{-1}+kI.
$$

If $A$ is real symmetric, choose an orthonormal eigenvector basis $Q=(e_1,e_2,e_3)$, so

$$
A-kI=(\lambda_3-k)e_3e_3^T,\qquad
\boxed{A=(\lambda_3-k)e_3e_3^T+kI}.
$$

This trick reduces the problem to a rank-one matrix by shifting the repeated eigenvalue to zero.

## 5. Deriving the eigenvalues of new matrices from one known eigenpair

Let $A\xi=\lambda\xi$, $\xi\ne0$.

| New matrix | Corresponding eigenvalue ($\xi$ can still be used as an eigenvector) |
|---|---|
| $A$ | $\lambda$ |
| $A-kI$ | $\lambda-k$ |
| $A^n$ | $\lambda^n$ |
| $f(A)$ | $f(\lambda)$ |
| $A^{-1}$ (invertible) | $1/\lambda$ |
| $A^\ast$ (invertible) | $\det A/\lambda$ |
| $A+2A^2+3A^\ast+4A^{-1}+5I$ (invertible) | $\lambda+2\lambda^2+3\det A/\lambda+4/\lambda+5$ |

When $\lambda=0$ occurs, do not divide directly in formulas for the inverse or adjugate. Instead, use the definitions of the original and new matrices. The adjugate of a singular matrix still exists, but $\det A/\lambda$ cannot be used for a zero eigenvalue.

## 6. Diagonalization of block diagonal matrices

Let $C=\operatorname{diag}(A,B)$, where $A,B$ are square matrices.

$$
\det(C-\lambda I)=\det(A-\lambda I)\det(B-\lambda I).
$$

Thus the eigenvalues of $C$ are the combined eigenvalues of the two blocks, counted with multiplicity.

If $P_1^{-1}AP_1=\Lambda_1$ and $P_2^{-1}BP_2=\Lambda_2$, let

$$
P=\begin{pmatrix}P_1&0\\0&P_2\end{pmatrix},
$$

then

$$
P^{-1}CP=\begin{pmatrix}\Lambda_1&0\\0&\Lambda_2\end{pmatrix}.
$$

The columns of $P$ form an eigenvector basis of $C$.

### Original multiple-choice problem

Let $A_1,B_1$ be a square matrix of order $m$ and $A_2,B_2$ a square matrix of order $n$, with $A=\operatorname{diag}(A_1,A_2)$ and $B=\operatorname{diag}(B_1,B_2)$. Identify the false conclusion:

- (A) If $A_1\sim B_1$ and $A_2\sim B_2$, then $A\sim B$: true; construct a block diagonal similarity matrix.
- (B) If $A\sim B$, then $A_1\sim B_1$ and $A_2\sim B_2$: false.
- (C) If $A\sim B$ and $A_1\sim B_1$, then $A_2\sim B_2$: true; multisets of Jordan blocks (or elementary divisors) in direct sums satisfy cancellation.
- (D) If $A$ is diagonalizable, then $A_1,A_2$ are both diagonalizable: true because each block's minimal polynomial divides the minimal polynomial of $A$, which has distinct linear factors.

Answer: B. Original counterexample: $A=\operatorname{diag}(1,2)$ and $B=\operatorname{diag}(2,1)$ are similar via a permutation matrix, but the corresponding one-dimensional blocks $1$ and $2$ are not similar.

For (C), cancel the contributions of $A_1$ and $B_1$ to the number and sizes of Jordan blocks associated with each eigenvalue to obtain identical Jordan structures for $A_2,B_2$. Over the real field the same cancellation law can be expressed using elementary divisors.
