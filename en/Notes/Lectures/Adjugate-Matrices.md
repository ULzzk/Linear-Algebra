# Adjugate Matrices

[Language / 语言选择](../../../README.md) · [中文](../../../zh/%E7%AC%94%E8%AE%B0/%E8%AF%BE%E7%A8%8B/%E4%BC%B4%E9%9A%8F%E7%9F%A9%E9%98%B5.md)

Here $A^\ast=\operatorname{adj}A$ denotes the **classical adjugate** (the transpose of the cofactor matrix), not the conjugate transpose. The following matrices are all square of the same order $n\times n$, with $n\ge2$ assumed.

Fundamental identity:

$$
AA^\ast=A^\ast A=\det(A)I_n.
$$

## Property 1: Adjugate of a product

$$
(AB)^\ast=B^\ast A^\ast.
$$

For invertible matrices, the result follows immediately from $(AB)^{-1}=B^{-1}A^{-1}$ and determinant multiplicativity. The general case follows by a polynomial identity or density of invertible matrices.

## Property 2: Adjugate of an invertible matrix

If $A$ is invertible, then $A^\ast$ is also invertible and

$$
A^\ast=(\det A)A^{-1},\qquad
(A^{-1})^\ast=\frac1{\det A}A.
$$

Also $(A^\ast)^{-1}=A/\det A$.

## Properties 3 and 4: Rank of an adjugate (three-case rule)

$$
r(A^\ast)=
\begin{cases}
n,&r(A)=n,\\
1,&r(A)=n-1,\\
0,&r(A)<n-1.
\end{cases}
$$

Reason:

- When $A$ is invertible, $A^\ast=(\det A)A^{-1}$ is invertible.
- When $r(A)=n-1$, at least one minor of order $(n-1)$ is nonzero, so $A^\ast\ne0$. Also $AA^\ast=0$, so $C(A^\ast)\subseteq N(A)$, whose dimension is at most $1$, hence $r(A^\ast)=1$.
- When $r(A)\le n-2$, all minors of order $(n-1)$ are zero, so $A^\ast=0$.

## Property 5: Determinant of an adjugate

$$
\det(A^\ast)=(\det A)^{n-1}.
$$

When $A$ is invertible, directly take the determinant of $A^\ast=(\det A)A^{-1}$:

$$
\det(A^\ast)=(\det A)^n(\det A)^{-1}.
$$

When $A$ is singular, $A^\ast$ is singular by the three-case rank rule ($n\ge2$), and both sides of the identity are zero.

## Property 6: Adjugate of an adjugate

When $n>2$,

$$
(A^\ast)^\ast=(\det A)^{n-2}A.
$$

**Proof by cases in the original notes:**

- If $A$ is invertible,

  $$
  \begin{aligned}
  (A^\ast)^\ast&=\det(A^\ast)(A^\ast)^{-1}\\
  &=(\det A)^{n-1}\frac{1}{\det A}A\\
  &=(\det A)^{n-2}A.
  \end{aligned}
  $$

- If $A$ is singular, the right-hand side is zero. If $r(A)=n-1$, then $r(A^\ast)=1<n-1$, and the three-case rank rule gives $(A^\ast)^\ast=0$. If $r(A)<n-1$, then $A^\ast=0$, again giving the zero matrix.

When $n=2$, direct computation gives $(A^\ast)^\ast=A$, including singular matrices. The original screenshot says the general formula "does not hold"; more precisely, for singular matrices do not rely on ambiguous $0^0$, but use the separate second-order formula.

## Property 7: Adjugate of a scalar multiple

$$
(kA)^\ast=k^{n-1}A^\ast.
$$

Because each cofactor is a determinant of order $(n-1)$.

## Property 8: Adjugate of a transpose

$$
(A^T)^\ast=(A^\ast)^T.
$$

Corollaries:

- When $A^T=A$, $(A^\ast)^T=A^\ast$, so $A^\ast$ is symmetric.
- When $A^T=-A$,

  $$
  (A^\ast)^T=(-A)^\ast=(-1)^{n-1}A^\ast.
  $$

  Thus when $n$ is odd, $A^\ast$ is symmetric, and when $n$ is even, $A^\ast$ is skew-symmetric.

## Property 9: Adjugates of similar matrices

For invertible matrix $S$,

$$
(SAS^{-1})^\ast=SA^\ast S^{-1}.
$$

This follows using Properties 1 and 2. Therefore $A\sim B\Rightarrow A^\ast\sim B^\ast$.

## Property 10: Eigenvalues of the adjugate of an invertible matrix

If $A$ is invertible with eigenvalues $\lambda_1,\ldots,\lambda_n$, the eigenvalues of $A^\ast$ (with multiplicity) are

$$
\frac{\det A}{\lambda_1},\ldots,\frac{\det A}{\lambda_n}.
$$

Since $A^\ast=(\det A)A^{-1}$, the corresponding eigenvectors of the original matrix can also be used.

## Property 11: Eigenvalues of the adjugate of a singular matrix

If $A$ is singular, then $r(A^\ast)\le1$; hence there are at least $n-1$ zero eigenvalues (with algebraic multiplicity). If a nonzero eigenvalue exists, it equals

$$
\operatorname{tr}(A^\ast)=\sum_{i=1}^n\det A_{ii},
$$

where $A_{ii}$ denotes the submatrix obtained by deleting row $i$ and column $i$.

## Application: Possible rank values

Original notes: Let $A$ be a matrix of size $4\times4$ satisfying

$$
A(A-A^\ast)=0,\qquad A\ne A^\ast.
$$

Find the possible values of $r(A)$.

**Consider the cases:**

1. If $r(A)=4$, then $A$ is invertible; from $A(A-A^\ast)=0$ obtain $A=A^\ast$, a contradiction, so exclude it.
2. If $r(A)=0$, then $A=0=A^\ast$, a contradiction, so exclude it.
3. If $r(A)=3$, then $\det A=0$; from $AA^\ast=0$ and $A(A-A^\ast)=0$ obtain $A^2=0$. But Sylvester's rank inequality yields

   $$
   r(A^2)\ge r(A)+r(A)-4=2>0,
   $$

   a contradiction, so exclude it.

4. If $r(A)=1$ or $2$, then $r(A^\ast)=0$, i.e., $A^\ast=0$. It suffices to choose a nonzero square-zero matrix of the corresponding rank.

   Original construction:

   $$
   A_1=\begin{pmatrix}0&0&0&1\\0&0&0&0\\0&0&0&0\\0&0&0&0\end{pmatrix},
   \qquad
   A_2=\begin{pmatrix}0&0&0&1\\0&0&0&0\\0&1&0&0\\0&0&0&0\end{pmatrix}.
   $$

   The two matrices have ranks $1$ and $2$ respectively, and both square to zero and have zero adjugates, satisfying the conditions.

Therefore

$$
\boxed{r(A)\in\{1,2\}}.
$$
