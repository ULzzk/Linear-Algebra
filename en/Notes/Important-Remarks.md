# Important Remarks

[Language / 语言选择](../../README.md) · [中文](../../zh/%E7%AC%94%E8%AE%B0/%E6%B3%A8%E6%84%8F.md)

## 1. Triangular matrices, pivots, and eigenvalues

The eigenvalues of an upper or lower triangular matrix are its diagonal entries (counted with algebraic multiplicity). Nonzero diagonal entries can sometimes be used directly as elimination pivots, but if any diagonal entry is zero, the actual elimination procedure must be considered.

Elementary row operations can be used to identify pivots and rank, but not to find eigenvalues directly. They generally preserve only rank and equivalence of linear systems; similarity transformations $P^{-1}AP$ preserve eigenvalues.

## 2. Shifting eigenvalues

If $Ax=\lambda x$, then

$$
(A+kI)x=Ax+kx=(\lambda+k)x.
$$

Thus the eigenvalues of $A+kI$ are $\lambda_i+k$, and the original eigenvectors remain unchanged; this is the eigenvalue shift property.

## 3. Important properties of positive definite matrices

Let $A,B$ be real symmetric matrices of the same order. $A>B$ denotes that $A-B$ is positive definite.

### (1) Positive definite matrix times a symmetric matrix

If $A$ is positive definite and $B$ is symmetric, then

$$
B>0\iff AB\text{ has only positive real eigenvalues}.
$$

**Proof:** $AB$ is similar to the symmetric matrix $A^{1/2}BA^{1/2}$:

$$
AB=A^{1/2}(A^{1/2}BA^{1/2})A^{-1/2}.
$$

The latter is congruent to $B$, so $B$ is positive definite if and only if the latter is positive definite, i.e., all eigenvalues of $AB$ are positive.

If $AB$ is also symmetric, this may be written succinctly as $B>0\iff AB>0$.

### (2) A positive definite and a symmetric matrix can be simultaneously diagonalized by congruence

If $A$ is positive definite and $B$ symmetric, first choose $P$ so that $P^TAP=I$. Then use orthogonal matrix $Q$ to diagonalize real symmetric matrix $P^TBP$. Hence

$$
(PQ)^TA(PQ)=I,\qquad (PQ)^TB(PQ)=D.
$$

### (3) Inversion reverses the inequality for positive definite matrices

If $A,B$ are positive definite and $A>B$, then $B^{-1}>A^{-1}$.

**Proof (original marginal note):** By simultaneous diagonalization by congruence, choose $P$ such that

$$
P^TAP=I,\qquad P^TBP=\Lambda.
$$

Since $A-B>0$, we obtain $I-\Lambda>0$, so $0<\lambda_i<1$.

Taking inverses gives

$$
P^{-1}A^{-1}(P^{-1})^T=I,\qquad
P^{-1}B^{-1}(P^{-1})^T=\Lambda^{-1}.
$$

Thus $\Lambda^{-1}-I>0$. Congruence preserves positive definiteness, hence $B^{-1}-A^{-1}>0$.

### (4) Lyapunov-type criterion

If $A>0$, $AB+BA>0$, and $B$ is symmetric, then $B>0$.

Take any unit eigenvector $\alpha$ of $B$, satisfying $B\alpha=\lambda\alpha$. Then

$$
\begin{aligned}
\alpha^T(AB+BA)\alpha
&=\alpha^TA(B\alpha)+(B\alpha)^TA\alpha\\
&=2\lambda\alpha^TA\alpha.
\end{aligned}
$$

Since the left-hand side is positive and $\alpha^TA\alpha>0$, we have $\lambda>0$. All eigenvalues of $B$ are positive, so $B>0$.

### (5) Monotonicity of the positive definite square root

If $A,B>0$ and $A>B$, then $A^{1/2}>B^{1/2}$.

Let

$$
X=A^{1/2}+B^{1/2},\qquad Y=A^{1/2}-B^{1/2}.
$$

$X>0$ and $Y$ are symmetric, and

$$
XY+YX=2(A-B)>0.
$$

From (4) we obtain $Y>0$.

## 4. Rank, pivots, and the number of nonzero eigenvalues

| Matrix type | Relationship between number of nonzero eigenvalues (with multiplicity) and rank | Relationship between number of pivots and rank |
|---|---|---|
| Arbitrary square matrix | Not necessarily equal; the number of nonzero eigenvalues is at most the rank | Always equal |
| Nonsquare matrix | No eigenvalues in the usual sense | Always equal |
| Real symmetric matrix or positive definite matrix | Equal | Always equal |

**Distinction of necessary conditions:** Diagonalizability is sufficient for the number of nonzero eigenvalues to equal rank, but not necessary. Precisely, equality of algebraic and geometric multiplicities of eigenvalue zero suffices (invertible matrices satisfy this automatically).

For real symmetric matrices under the corresponding congruence diagonalization, the positive and negative inertia indices equal the numbers of positive and negative eigenvalues respectively. This cannot be inferred directly from pivot signs after arbitrary row elimination.

The eigenvalues of real skew-symmetric matrices are zero or purely imaginary conjugate pairs. Such matrices are normal and unitarily diagonalizable; hence their rank also equals the number of nonzero eigenvalues and is even.

## 5. Any square matrix $A$ is similar to $A^T$

If $A$ is diagonalizable, let $S^{-1}AS=\Lambda$. Then

$$
S^TA^T(S^T)^{-1}=\Lambda^T=\Lambda.
$$

hence $S^{-1}AS=S^TA^T(S^T)^{-1}$, so

$$
(SS^T)^{-1}A(SS^T)=A^T.
$$

Here $Q=SS^T$ is the required similarity transformation matrix.

Supplement: General non-diagonalizable square matrices are also similar to their transposes. This can be proved using Jordan canonical form (see Section 5.5 of [Derived Results](Derived-Results.md)).

## 6. Left multiplication by a full-column-rank matrix and right multiplication by a full-row-rank matrix preserve rank

Assume $A\in\mathbb R^{m\times n}$ has full column rank and $B\in\mathbb R^{n\times s}$. Then

$$
r(AB)=r(B).
$$

**Proof:** $Bx=0$ always implies $ABx=0$, so $N(B)\subseteq N(AB)$. Full column rank of $A$ means $Ay=0$ has only the zero solution, so $A(Bx)=0\Rightarrow Bx=0$, and hence $N(AB)\subseteq N(B)$. Therefore $N(AB)=N(B)$; apply the rank-nullity theorem:

$$
r(AB)=s-\dim N(AB)=s-\dim N(B)=r(B).
$$

Dually, if $B$ has full row rank, then $r(AB)=r(A)$.

## 7. $AA^T$ and $A^TA$ are positive semidefinite

For any real matrix $A$,

$$
x^TAA^Tx=\|A^Tx\|^2\ge0,\qquad
y^TA^TAy=\|Ay\|^2\ge0.
$$

Both are symmetric and thus positive semidefinite. $AA^T$ is positive definite if and only if $A$ has full row rank; $A^TA$ is positive definite if and only if $A$ has full column rank.

## 8. Characteristic polynomials of $AB$ and $BA$

Let $A\in\mathbb F^{m\times n}$ and $B\in\mathbb F^{n\times m}$. Then

$$
\lambda^n\det(\lambda I_m-AB)=\lambda^m\det(\lambda I_n-BA).
$$

Thus both have identical nonzero eigenvalues (counted with algebraic multiplicity); when $m=n$, their characteristic polynomials are completely identical.

**Original block matrix proof:** Let

$$
M=\begin{pmatrix}\lambda I_m&A\\B&I_n\end{pmatrix}.
$$

On the one hand,

$$
M\begin{pmatrix}I_m&0\\-B&I_n\end{pmatrix}
=\begin{pmatrix}\lambda I_m-AB&A\\0&I_n\end{pmatrix}.
$$

On the other hand, for $\lambda\ne0$,

$$
\begin{pmatrix}I_m&0\\-\lambda^{-1}B&I_n\end{pmatrix}M
=\begin{pmatrix}\lambda I_m&A\\0&I_n-\lambda^{-1}BA\end{pmatrix}.
$$

The block elementary matrices used on both sides have determinant $1$, so

$$
\det M=\det(\lambda I_m-AB)
=\lambda^m\det(I_n-\lambda^{-1}BA)
=\lambda^{m-n}\det(\lambda I_n-BA).
$$

Multiplying by $\lambda^n$ gives the desired identity; since both sides are polynomials, it also applies for $\lambda=0$.

## 9. Similarity and characteristic polynomials

Similarity $\Rightarrow$ equality of characteristic polynomials; the converse is generally false. If $A,B$ are both diagonalizable over the same field, equality of characteristic polynomials suffices to establish similarity.

## 10. Similarity, congruence, and equivalence

Rank is invariant under similarity, congruence, and equivalence. Matrix equivalence means $B=PAQ$, where $P,Q$ are invertible; two matrices are equivalent if and only if they have the same dimensions and rank.

## 11. Second-order linear recurrence

$$
a_n=pa_{n-1}+qa_{n-2}.
$$

The characteristic equation is $r^2-pr-q=0$.

- If the roots are $r_1\ne r_2$, then $a_n=Ar_1^n+Br_2^n$.
- If there is a repeated root $r_1=r_2=r\ne0$, then $a_n=(A+Bn)r^n$.

The constants $A,B$ are determined by the initial values. If both characteristic roots are zero, use the original recurrence directly in this degenerate case.

## 12. Ranks associated with transposition

For any real matrix $A$,

$$
r(A)=r(A^T)=r(AA^T)=r(A^TA)
=r(AA^TAA^T)=r(A^TAA^TA).
$$

because $N(A^TA)=N(A)$, as can be proved using the quadratic form identity; similarly $N(AA^T)=N(A^T)$. A real symmetric matrix is diagonalizable, so squaring preserves the number of nonzero eigenvalues and thus the rank.

## 13. Homogeneous systems with identical solution sets

If $Ax=0$ and $Bx=0$ have identical solution sets and the same number of unknowns, then

$$
N(A)=N(B),\qquad
r(A)=r(B)=r\begin{pmatrix}A\\B\end{pmatrix}.
$$

Because the null space of the stacked matrix is $N(A)\cap N(B)$, the rank-nullity theorem gives the result.
