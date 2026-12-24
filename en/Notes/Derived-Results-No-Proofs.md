# Derived Results (No Proofs)

[Language / 语言选择](../../README.md) · [中文](../../zh/%E7%AC%94%E8%AE%B0/%E4%BA%8C%E7%BA%A7%E7%BB%93%E8%AE%BA%EF%BC%88%E6%97%A0%E8%AF%81%E6%98%8E%E7%89%88%EF%BC%89.md) · [Full proof version](Derived-Results.md)

**Notation:** $A^T$ denotes transpose, $A^H=\overline A^T$ conjugate transpose, $r(A)$ rank, $N(A)=\ker A$ the null space, and $\operatorname{Col}(A)$ the column space. Unless otherwise stated, symmetry, skew-symmetry, positive definiteness, and congruence are discussed for real square matrices.

## 1. Real Symmetric Matrices

Let $A^T=A$.

### 1.1 All eigenvalues are real

All eigenvalues of $A$ are real. This property also holds for Hermitian matrices.

### 1.2 Orthogonal diagonalization

There exists a real orthogonal matrix $Q$ such that

$$
Q^{-1}AQ=Q^TAQ=\operatorname{diag}(\lambda_1,\ldots,\lambda_n).
$$

### 1.3 Eigenvectors corresponding to distinct eigenvalues are orthogonal

If $Ax=\lambda x$, $Ay=\mu y$, and $\lambda\ne\mu$, then $x^Ty=0$. This property extends to complex normal matrices under the Hermitian inner product.

### 1.4 Always diagonalizable

The algebraic and geometric multiplicities of every eigenvalue are equal, and an orthonormal basis of eigenvectors exists.

### 1.5 Similarity criterion for two real symmetric matrices

For real symmetric matrices $A,B$ of the same order,

$$
A\sim B\iff\chi_A(t)=\chi_B(t)\iff\det(tI-A)=\det(tI-B).
$$

In this case, they are also orthogonally similar: $B=S^{-1}AS$ with $S^TS=I$. For general matrices, equal characteristic polynomials do not guarantee similarity.

## 2. Real Skew-Symmetric Matrices

### 2.1 Skew-symmetry and the identically zero quadratic form

For a real square matrix $A$,

$$
A^T=-A\iff x^TAx=0,\quad\forall x\in\mathbb R^n.
$$

### 2.2 Odd-order skew-symmetric matrices are singular

If $A^T=-A$ and $n$ is odd, then $\det A=0$ and $A$ is singular.

### 2.3 Eigenvalues are zero or purely imaginary

The eigenvalues of a real skew-symmetric matrix are either $0$ or purely imaginary. Nonzero eigenvalues occur in conjugate pairs $\pm bi$ ($b\in\mathbb R\setminus\{0\}$).

### 2.4 Rank is always even

A real skew-symmetric matrix is normal, is unitarily diagonalizable over the complex field, and has even rank $r(A)$.

## 3. Matrices satisfying special power identities

### 3.1 If $A^k=I_n$, then $A$ is diagonalizable

Let $k\in\mathbb N^+$. If $A^k=I_n$, then $A$ is diagonalizable over the complex field and all its eigenvalues are $k$th roots of unity. A real matrix satisfying this identity is diagonalizable over the real field if and only if all its eigenvalues are real.

### 3.2 Idempotent matrices (projection matrices) $A^2=A$

- $A$ is diagonalizable; its eigenvalues can only be $0$ or $1$.
- If $r=r(A)$, then $A\sim\operatorname{diag}(I_r,0_{n-r})$.
- $\operatorname{tr}(A)=r(A)$.
- $r(A)+r(A-I_n)=n$.
- An idempotent matrix need not be symmetric; if it also satisfies $A^T=A$, it is an orthogonal projection matrix and is orthogonally diagonalizable.

## 4. Real Orthogonal and Unitary Matrices

Let a real square matrix $Q$ satisfy $Q^TQ=I$.

### 4.1 Orthogonal matrices preserve norms

$$
\|Qx\|=\|x\|,\quad\forall x\in\mathbb R^n.
$$

### 4.2 Orthogonal matrices are always invertible

$$
Q^{-1}=Q^T.
$$

### 4.3 Eigenvalues of odd-order real orthogonal matrices

- At least one real eigenvalue exists, and it can only be $1$ or $-1$.
- If $\det Q=1$, then at least one eigenvalue is $1$.
- If $\det Q=-1$, then at least one eigenvalue is $-1$.
- For $Q\in SO(3)$, there exists a nonzero $v\in\mathbb R^3$ such that $Qv=v$, giving the rotation-axis direction.

### 4.4 Eigenvalues of orthogonal matrices have modulus 1

$$
|\lambda_i|=1.
$$

This also holds for a general unitary matrix $U^HU=I$.

### 4.5 Orthogonal matrices are not necessarily diagonalizable over the real field

- If a nonreal eigenvalue exists, then the matrix cannot be diagonalized over the real field.
- If all eigenvalues are real, then it is orthogonally diagonalizable over the real field.
- Every real orthogonal matrix is unitarily diagonalizable over the complex field.

### 4.6 Determinant of an orthogonal matrix

$$
\det Q=\pm1.
$$

## 5. Matrix Similarity and Related Properties

Define $A\sim B$ to mean that there exists an invertible matrix $S$ such that $B=S^{-1}AS$.

### 5.1 Similarity invariants

Similar matrices have equal eigenvalues (including multiplicities), characteristic polynomials, traces, determinants, and ranks:

$$
\operatorname{tr}(A)=\operatorname{tr}(B),\quad
\det A=\det B,\quad r(A)=r(B).
$$

The trace is cyclic: $\operatorname{tr}(XY)=\operatorname{tr}(YX)$, and the factors in a multi-matrix trace may be cyclically permuted.

### 5.2 Simultaneous diagonalization and commuting matrices

If $A,B$ have the same order and are both diagonalizable over the field under consideration, then

$$
A,B\text{ are simultaneously diagonalizable}\iff AB=BA.
$$

If an $n\times n$ matrix $A$ has $n$ distinct eigenvalues in that field, then

$$
AB=BA\iff B=g(A),\qquad\deg g<n.
$$

If the eigenvalues of $A$ are $\lambda_i$ and the corresponding eigenvalues of $B$ on common eigenvectors are $\mu_i$, one may take

$$
g(t)=\sum_{i=1}^{n}\mu_i
\prod_{\substack{1\le j\le n\\j\ne i}}
\frac{t-\lambda_j}{\lambda_i-\lambda_j}.
$$

If $B$ also has $n$ distinct eigenvalues, then $A=h(B)$ for a polynomial $h$ of degree less than $n$. Even if both matrices commute and are diagonalizable, the polynomial representation is not guaranteed.

### 5.3 Powers, transposes, and inverses of similar matrices

If $A\sim B$, then

$$
A^k\sim B^k\ (k\in\mathbb N),\qquad A^T\sim B^T.
$$

If $A,B$ are invertible, then

$$
A^{-1}\sim B^{-1},\qquad A+A^{-1}\sim B+B^{-1}.
$$

For any polynomial $f$, $f(A)\sim f(B)$.

### 5.4 Cayley–Hamilton theorem

If the eigenvalues of $A$, counted with algebraic multiplicity, are $\lambda_1,\ldots,\lambda_n$, then

$$
\chi_A(t)=\prod_{i=1}^{n}(t-\lambda_i),\qquad
\chi_A(A)=\prod_{i=1}^{n}(A-\lambda_i I_n)=0.
$$

### 5.5 $A$ is similar to $A^T$; $A^TA$ is similar to $AA^T$

- Every real or complex square matrix satisfies $A\sim A^T$ over its respective field.
- If $A$ is a real square matrix, then $A^TA\sim AA^T$.
- For a real rectangular matrix, $A^TA$ and $AA^T$ may have different orders and need not be similar, but their nonzero eigenvalues are equal, including multiplicities.

### 5.6 Nilpotent matrices

If $A^k=0$ for some $k\in\mathbb N^+$, then the eigenvalues of $A$ can only be $0$. A nonzero nilpotent matrix is not diagonalizable; the zero matrix is diagonalizable.

### 5.7 Reordering the entries of a diagonal matrix preserves its similarity class

Two diagonal matrices differing only in the order of their diagonal entries are similar, and the similarity can be realized by a permutation matrix.

### 5.8 Eigenvectors associated with distinct eigenvalues are linearly independent

Nonzero eigenvectors associated with pairwise distinct eigenvalues are linearly independent.

### 5.9 Nonzero orthogonal vectors are linearly independent

Pairwise orthogonal, nonzero vectors are linearly independent.

### 5.10 Similar matrices have equal sums of principal minors of each order

Let $\sigma_k(A)$ denote the sum of all principal minors of order $k$. Then

$$
\chi_A(t)=t^n-\sigma_1(A)t^{n-1}+\sigma_2(A)t^{n-2}-\cdots+(-1)^n\sigma_n(A).
$$

If $A\sim B$, then $\sigma_k(A)=\sigma_k(B)$ for $1\le k\le n$.

In particular, $\sigma_1(A)=\operatorname{tr}(A)$ and $\sigma_n(A)=\det A$.

## 6. Congruence of Real Symmetric Matrices

Let $A,B$ be real symmetric matrices of the same order. They are congruent if there exists an invertible matrix $P$ such that $B=P^TAP$.

### 6.1 Equal inertia indices

Two real symmetric matrices of the same order are congruent if and only if they have equal numbers of positive, negative, and zero eigenvalues, counted with multiplicity (Sylvester's law of inertia). The eigenvalues themselves need not be equal.

### 6.2 Equal rank and null-space dimension

Congruent matrices satisfy

$$
r(A)=r(B),\qquad\dim N(A)=\dim N(B).
$$

For square matrices of the same order, $r(A)=r(B)\iff\dim N(A)=\dim N(B)$.

### 6.3 Determinants need not be equal

$$
\det B=(\det P)^2\det A.
$$

If $\det P=\pm1$ or $\det A=0$, then $\det A=\det B$. Orthogonality of $P$ is a sufficient but not necessary condition for equality of determinants.

### 6.4 Column spaces need not be equal

$$
\operatorname{Col}(B)=P^T\operatorname{Col}(A).
$$

The column spaces have equal dimensions but need not be the same subspace. If both matrices have full rank, both column spaces are $\mathbb R^n$; they can also be equal without full rank.

## 7. Positive Definite and Positive Semidefinite Matrices

### 7.1 Square roots of positive semidefinite matrices

If a real symmetric matrix $A$ is positive semidefinite, there exists a real symmetric positive semidefinite matrix $B$ such that

$$
A=B^2=B^TB.
$$

For an orthogonal spectral decomposition $A=Q\Lambda Q^T$, one may take

$$
B=Q\Lambda^{1/2}Q^T,\qquad\Lambda^{1/2}=\operatorname{diag}(\sqrt{\lambda_1},\ldots,\sqrt{\lambda_n}).
$$

If $A$ is positive definite, this square root is positive definite and invertible.

### 7.2 Simultaneous diagonalization by congruence of a positive definite and a real symmetric matrix

If $A$ is positive definite and $B$ is real symmetric of the same order, there exists an invertible matrix $S$ such that

$$
S^TAS=I,\qquad S^TBS=\operatorname{diag}(\lambda_1,\ldots,\lambda_n),
$$

where $\lambda_i$ are the eigenvalues of $A^{-1}B$.

### 7.3 Inverses and powers of positive definite matrices remain positive definite

If $A$ is positive definite, then $A^{-1}$ is positive definite, and $A^k$ is positive definite for every integer $k$ (including $A^0=I$).

### 7.4 Product of two positive (semi)definite matrices

- If $A,B$ are real symmetric positive definite matrices, all eigenvalues of $AB$ are positive real numbers.
- If $A$ is positive definite and $B$ is positive semidefinite, all eigenvalues of $AB$ are nonnegative real numbers.
- In these two cases, if $AB=BA$, then $AB$ itself is real symmetric positive definite or positive semidefinite, respectively. Otherwise, $AB$ is generally not symmetric and cannot directly be called a real symmetric positive definite or positive semidefinite matrix.

## 8. Complex Matrices

### 8.1 Schur triangularization theorem

Every complex square matrix $A$ is unitarily similar to an upper triangular matrix:

$$
U^HAU=T,\qquad U^HU=I.
$$

The diagonal entries of $T$ are the eigenvalues of $A$.

### 8.2 Commuting matrices are simultaneously triangularizable

If complex square matrices $A,B$ of the same order satisfy $AB=BA$, they have a common nonzero eigenvector $x$ satisfying $Ax=\lambda x$, $Bx=\mu x$; there also exists a common unitary matrix $U$ such that

$$
U^HAU=T_A,\qquad U^HBU=T_B,
$$

where $T_A,T_B$ are both upper triangular and their diagonal entries are the eigenvalues of $A,B$, respectively. Neither matrix is required to be diagonalizable.

### 8.3 Normal matrices: $A^HA=AA^H$

- A normal matrix is unitarily diagonalizable.
- Eigenvectors corresponding to distinct eigenvalues are orthogonal under the Hermitian inner product.
- If $Ax=\lambda x$, then $A^Hx=\overline{\lambda}x$.
- $A^H$ and $A$ have corresponding conjugate eigenvalues and the same eigenvectors.

### 8.4 Special cases: Hermitian and unitary matrices

- **Hermitian matrices:** $A^H=A$. They are normal, unitarily diagonalizable, and all their eigenvalues are real.
- **Unitary matrices:** $U^H=U^{-1}$. They are normal, unitarily diagonalizable, and all their eigenvalues satisfy $|\lambda|=1$ (on the unit circle in the complex plane).
