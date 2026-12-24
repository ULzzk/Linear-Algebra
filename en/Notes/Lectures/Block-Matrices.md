# Block Matrices · Determinant Formulas

[Language / 语言选择](../../../README.md) · [中文](../../../zh/%E7%AC%94%E8%AE%B0/%E8%AF%BE%E7%A8%8B/%E5%88%86%E5%9D%97%E7%9F%A9%E9%98%B5.md)

Let

$$
M=\begin{pmatrix} A&B\\C&D\end{pmatrix}.
$$

## Formula 1: Block triangular matrices (important)

If $A,D$ are square (possibly of different orders), then

$$
\det\begin{pmatrix}A&B\\0&D\end{pmatrix}
=\det A\det D.
$$

The block lower triangular case is analogous. Only the diagonal blocks must be square; the off-diagonal blocks need compatible dimensions.

## Formula 2: Schur complement (important)

If $A,D$ are square (possibly of different orders) and $A$ is invertible, then

$$
\boxed{\det M=\det(A)\det(D-CA^{-1}B)}.
$$

If $D$ are invertible, then

$$
\boxed{\det M=\det(D)\det(A-BD^{-1}C)}.
$$

**Proof:**

$$
\begin{pmatrix}A&B\\C&D\end{pmatrix}
=\begin{pmatrix}I&0\\CA^{-1}&I\end{pmatrix}
\begin{pmatrix}A&B\\0&D-CA^{-1}B\end{pmatrix}.
$$

Take determinants and use Formula 1 to obtain the first identity. If $D$ is invertible,

$$
\begin{pmatrix}A&B\\C&D\end{pmatrix}
=\begin{pmatrix}I&BD^{-1}\\0&I\end{pmatrix}
\begin{pmatrix}A-BD^{-1}C&0\\C&D\end{pmatrix},
$$

this yields the second identity.

## Formula 3: Equal-order blocks with one zero block (important)

If $A,B,C,D$ are all $n\times n$ and at least one is the zero matrix, then

$$
\det M=\det(AD-BC).
$$

- If $B=0$ or $C=0$, apply Formula 1 directly.
- If $A=0$, swap the first and second groups of rows (a total of $n$ paired swaps):

  $$
  \begin{aligned}
  \det\begin{pmatrix}0&B\\C&D\end{pmatrix}
  &=(-1)^n\det\begin{pmatrix}C&D\\0&B\end{pmatrix}\\
  &=(-1)^n\det C\det B
  =\det(-BC).
  \end{aligned}
  $$

- If $D=0$, swap the first and second groups of columns to obtain $\det(-BC)$ similarly.

## Formula 4: Equal-order blocks with certain commuting pairs

Suppose all four blocks are $n\times n$:

| Condition | Determinant |
|---|---|
| $AC=CA$ | $\det M=\det(AD-CB)$ |
| $CD=DC$ | $\det M=\det(AD-BC)$ |
| $BD=DB$ | $\det M=\det(DA-BC)$ |
| $AB=BA$ | $\det M=\det(DA-CB)$ |

**Note:** Matrix multiplication is not commutative. Even if one of the conditions holds, the factors in the expression cannot be interchanged arbitrarily.

**Proof of the first formula from the original notes:**

If $A$ is invertible, use the Schur complement:

$$
\begin{aligned}
\det M
&=\det A\det(D-CA^{-1}B)\\
&=\det(AD-ACA^{-1}B)\\
&=\det(AD-CAA^{-1}B)\\
&=\det(AD-CB).
\end{aligned}
$$

If $A$ is singular, use continuity. For sufficiently small $\varepsilon>0$, $A+\varepsilon I$ is invertible and $(A+\varepsilon I)C=C(A+\varepsilon I)$. Hence

$$
\det\begin{pmatrix}A+\varepsilon I&B\\C&D\end{pmatrix}
=\det((A+\varepsilon I)D-CB).
$$

Let $\varepsilon\to0$. Continuity of the determinant yields the original identity. The other three formulas follow analogously using the relevant Schur complement and commutativity condition.

### Direct corollaries

$$
\det\begin{pmatrix}I&B\\C&D\end{pmatrix}=\det(D-CB),
$$

$$
\det\begin{pmatrix}A&I\\C&D\end{pmatrix}=\det(DA-C),
$$

$$
\det\begin{pmatrix}A&B\\I&D\end{pmatrix}=\det(AD-B),
$$

$$
\det\begin{pmatrix}A&B\\C&I\end{pmatrix}=\det(A-BC).
$$

Formulas above involving off-diagonal identity blocks assume that the blocks have the same order.

## Formula 5: Cyclically symmetric blocks

If $A,B$ are all $n\times n$, then without assuming $AB=BA$,

$$
\boxed{\det\begin{pmatrix}A&B\\B&A\end{pmatrix}
=\det(A+B)\det(A-B)}.
$$

**Proof by block transformations from the original notes:**

$$
\begin{pmatrix}I&0\\-I&I\end{pmatrix}
\begin{pmatrix}A&B\\B&A\end{pmatrix}
\begin{pmatrix}I&0\\I&I\end{pmatrix}
=\begin{pmatrix}A+B&B\\0&A-B\end{pmatrix}.
$$

The block elementary matrices used for left and right multiplication each have determinant $1$; thus the result follows.
