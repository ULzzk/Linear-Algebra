# Matrices · Powers and Block Inverses

[Language / 语言选择](../../../README.md) · [中文](../../../zh/%E7%AC%94%E8%AE%B0/extra/%E7%9F%A9%E9%98%B5.md)

## 1. Powers of rank-one matrices: absorbing the rank-one product

If $A=\alpha\beta^T$ is square and $r(A)=1$, then

$$
A^n=\alpha(\beta^T\alpha)^{n-1}\beta^T
=[\operatorname{tr}(A)]^{n-1}A,\quad n\ge1.
$$

The reason is that $\beta^T\alpha$ is a scalar equal to $\operatorname{tr}(A)$.

Example from the original notes:

$$
A=\begin{pmatrix}1&2&3\\2&4&6\\4&8&12\end{pmatrix}
=\begin{pmatrix}1\\2\\4\end{pmatrix}\begin{pmatrix}1&2&3\end{pmatrix}.
$$

Its trace is $17$, hence

$$
A^n=17^{n-1}\begin{pmatrix}1&2&3\\2&4&6\\4&8&12\end{pmatrix}.
$$

## 2. Powers of block diagonal matrices

$$
\begin{pmatrix}A&0&0\\0&B&0\\0&0&C\end{pmatrix}^{n}
=\begin{pmatrix}A^n&0&0\\0&B^n&0\\0&0&C^n\end{pmatrix}.
$$

## 3. Inverse of block matrices

All $A,B$ below are invertible square matrices, and the block dimensions are compatible.

### Invertible main diagonal blocks

$$
\begin{pmatrix}A&0\\0&B\end{pmatrix}^{-1}
=\begin{pmatrix}A^{-1}&0\\0&B^{-1}\end{pmatrix},
$$

$$
\begin{pmatrix}A&0\\C&B\end{pmatrix}^{-1}
=\begin{pmatrix}A^{-1}&0\\-B^{-1}CA^{-1}&B^{-1}\end{pmatrix},
$$

$$
\begin{pmatrix}A&C\\0&B\end{pmatrix}^{-1}
=\begin{pmatrix}A^{-1}&-A^{-1}CB^{-1}\\0&B^{-1}\end{pmatrix}.
$$

### Invertible off-diagonal blocks

$$
\begin{pmatrix}0&A\\B&0\end{pmatrix}^{-1}
=\begin{pmatrix}0&B^{-1}\\A^{-1}&0\end{pmatrix},
$$

$$
\begin{pmatrix}C&A\\B&0\end{pmatrix}^{-1}
=\begin{pmatrix}0&B^{-1}\\A^{-1}&-A^{-1}CB^{-1}\end{pmatrix},
$$

$$
\begin{pmatrix}0&A\\B&C\end{pmatrix}^{-1}
=\begin{pmatrix}-B^{-1}CA^{-1}&B^{-1}\\A^{-1}&0\end{pmatrix}.
$$

The off-diagonal formula assumes the two sets of invertible square blocks have compatible dimensions; it can be verified by direct block multiplication.

Original mnemonic: **Keep the main blocks, swap the off-diagonal blocks, multiply on the left by the same-row factor and on the right by the same-column factor, then add a negative sign.** In practice, follow the block product order, never interchange factors.
