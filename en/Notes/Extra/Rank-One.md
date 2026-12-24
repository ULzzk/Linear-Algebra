# Rank-One Matrices

[Language / 语言选择](../../../README.md) · [中文](../../../zh/%E7%AC%94%E8%AE%B0/extra/%E7%A7%A9%E4%B8%80.md)

Let $A\in\mathbb R^{n\times n}$ with $r(A)=1$. There exist nonzero vectors $\alpha,\beta$ such that

$$
A=\alpha\beta^T.
$$

## 1. Trace

Using the cyclic property of trace,

$$
\operatorname{tr}(A)=\operatorname{tr}(\alpha\beta^T)
=\operatorname{tr}(\beta^T\alpha)=\beta^T\alpha.
$$

## 2. Higher Powers

$$
A^2=\alpha\beta^T\alpha\beta^T
=(\beta^T\alpha)A,
$$

Therefore, for positive integers $k$,

$$
A^k=[\operatorname{tr}(A)]^{k-1}A.
$$

## 3. Eigenvalues

$$
\lambda_1=\cdots=\lambda_{n-1}=0,\qquad
\lambda_n=\operatorname{tr}(A).
$$

Since $\dim N(A)=n-1$ and the sum of all eigenvalues is the trace. Correspondingly, $\alpha$ is an eigenvector associated with eigenvalue $\beta^T\alpha$.

## 4. Condition for Diagonalizability

For a nonzero rank-one square matrix,

$$
A\text{ is diagonalizable}\iff\operatorname{tr}(A)\ne0.
$$

If the trace is nonzero, the zero eigenspace has dimension $n-1$, and adding $\alpha$ forms $n$ linearly independent eigenvectors. If the trace is zero, all eigenvalues are zero, but $A\ne0$, so it is not diagonalizable.
