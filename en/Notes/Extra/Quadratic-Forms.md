# Quadratic Forms · Similarity, Congruence, Equivalence, and Positive Definiteness

[Language / 语言选择](../../../README.md) · [中文](../../../zh/%E7%AC%94%E8%AE%B0/extra/%E4%BA%8C%E6%AC%A1%E5%9E%8B.md)

## 1. Distinguishing four types of relationships

| Relationship | Definition | Criterion and applicable conditions |
|---|---|---|
| Matrix similarity | $B=P^{-1}AP$, $A,B$ are square matrices of the same order, $P$ invertible | If both are diagonalizable, they are similar if and only if their eigenvalues and multiplicities match; in general compare Jordan structures or invariant factors |
| Matrix congruence | $B=P^TAP$, $P$ invertible | Real symmetric matrices of the same order are congruent if and only if their positive and negative inertia indices respectively match |
| Matrix equivalence | $B=PAQ$, $A,B$ are both $m\times n$, $P,Q$ invertible | Equivalent if and only if $r(A)=r(B)$ |
| Column-vector set equivalence | Both sets can be expressed as linear combinations of each other (span the same space) | $r(A)=r(B)=r([A\ B])$ |
| Row-vector set equivalence | Both sets of rows can be expressed as linear combinations of each other | $r(A)=r(B)=r\begin{pmatrix}A\\B\end{pmatrix}$ |

Equivalence of vector sets does not require matrices of the same size.

### Six distinctions in the original notes

1. **Identical eigenvalues do not guarantee similarity:** one matrix may be diagonalizable and the other not, e.g., $I_2$ and $\begin{pmatrix}1&1\\0&1\end{pmatrix}$.
2. **Comparing only the numbers of positive and negative eigenvalues does not guarantee congruence:** the law of inertia applies to real symmetric matrices. If one is not real symmetric, this criterion is inapplicable.
3. **Similarity does not guarantee congruence:** for example, $\begin{pmatrix}1&0\\0&2\end{pmatrix}$ and $\begin{pmatrix}1&2\\0&2\end{pmatrix}$ share eigenvalues and are both diagonalizable, so they are similar. But the former is symmetric and the latter is not; they cannot be congruent.
4. **Congruence does not guarantee similarity:** $\begin{pmatrix}1&0\\0&1\end{pmatrix}$ and $\begin{pmatrix}1&0\\0&2\end{pmatrix}$ are both positive definite and therefore congruent, but have distinct eigenvalues and are not similar.
5. **Vector-set equivalence does not guarantee matrix equivalence:** the columns of $I_2$ and $\begin{pmatrix}1&1&0\\0&0&1\end{pmatrix}$ span the same $\mathbb R^2$, but the matrices have different sizes.
6. **Matrix equivalence does not guarantee vector-set equivalence:** matrix equivalence requires only equal sizes and ranks; column (or row) vector-set equivalence additionally requires equality of the ranks of the corresponding concatenated matrices.

## 2. Rayleigh Quotient

For real symmetric matrix $A$, let its smallest and largest eigenvalues be $\lambda_{\min},\lambda_{\max}$ respectively. For nonzero vector $x$,

$$
R_A(x)=\frac{x^TAx}{x^Tx}\in[\lambda_{\min},\lambda_{\max}].
$$

From $A=Q\Lambda Q^T$, let $y=Q^Tx$. Then

$$
R_A(x)=\frac{\sum_i\lambda_i y_i^2}{\sum_i y_i^2},
$$

This is a weighted average of the eigenvalues, so the bound follows. The minimum and maximum are attained along the corresponding eigenvectors.

## 3. Positive inertia index and positive definiteness

For real symmetric matrix $A$ of order $n$, the following conditions are equivalent:

- The quadratic form $x^TAx$ is positive for every nonzero $x$.
- Its positive inertia index is $p=n$, hence $r(A)=n$.
- All eigenvalues are positive.
- An invertible $P$ exists such that $P^TAP=I$.

If $A$ is positive definite, the following three types of matrices are also positive definite:

| Matrix | Symmetry | Eigenvalues |
|---|---|---|
| $A^T$ | $A^T=A$ | $\lambda_i>0$ |
| $A^{-1}$ | $(A^{-1})^T=(A^T)^{-1}=A^{-1}$ | $1/\lambda_i>0$ |
| $A^\ast$ (adjugate) | $(A^\ast)^T=(A^T)^\ast=A^\ast$ | $\det A/\lambda_i>0$ |

Conversely, $A^T>0$ or $A^{-1}>0$ each implies $A>0$, but in general $A^\ast>0$ does not imply $A>0$. The original counterexample is $A=-I_3$ with eigenvalues $-1,-1,-1$, while $A^\ast=I_3$ is positive definite.

$A>0$ does not guarantee that a general matrix function $f(A)$ is positive definite. For example, $A=I_3$ and $A-2I_3=-I_3$ is negative definite.

## 4. Factorizations of Positive Definite Matrices

Let $A$ be real symmetric positive definite. There exists an orthogonal matrix $P$ such that

$$
P^TAP=P^{-1}AP=\Lambda=\operatorname{diag}(\lambda_1,\ldots,\lambda_n),
\quad \lambda_i>0.
$$

### (1) Computing higher powers of a matrix

$$
A^2=P\Lambda P^TP\Lambda P^T=P\Lambda^2P^T.
$$

### (2) Writing as B² and CᵀC

Let

$$
\Lambda_0=\operatorname{diag}(\sqrt{\lambda_1},\ldots,\sqrt{\lambda_n}),\qquad
\Lambda=\Lambda_0^2.
$$

Define $B=P\Lambda_0P^T$, then

$$
B^2=P\Lambda_0P^TP\Lambda_0P^T=P\Lambda P^T=A.
$$

Let $C=\Lambda_0P^T$, giving

$$
C^TC=P\Lambda_0^T\Lambda_0P^T=P\Lambda P^T=A.
$$

$B$ is the symmetric positive definite square root and $C$ is an invertible factor. This $C^TC$ factorization does not require $C$ to be triangular.
