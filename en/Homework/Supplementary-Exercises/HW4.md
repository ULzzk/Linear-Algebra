# HW4 Supplementary Exercises

[Language / 语言选择](../../../README.md) · [中文](../../../zh/%E4%BD%9C%E4%B8%9A/%E8%A1%A5%E5%85%85%E9%A2%98/HW4.md)

### ★ Problem 1: Schur complement

When $A$ is invertible, block elimination gives
$$
\begin{pmatrix}I&0\\-CA^{-1}&I\end{pmatrix}\begin{pmatrix}A&B\\C&D\end{pmatrix}
=\begin{pmatrix}A&B\\0&D-CA^{-1}B\end{pmatrix}
=\begin{pmatrix}A&B\\0&S\end{pmatrix}.
$$
Continue by right-multiplying by the block elimination matrix:
$$\begin{pmatrix}A&B\\0&S\end{pmatrix}\begin{pmatrix}I&-A^{-1}B\\0&I\end{pmatrix}=\begin{pmatrix}A&0\\0&S\end{pmatrix}.$$
Find the Schur complement in matrix $\begin{pmatrix}2&3&3\\4&1&0\\4&0&1\end{pmatrix}$ ($D=I$).

First partition: $A=(2),B=(3\quad3),C=(4,4)^T,D=I_2$, hence
$$S=I_2-CA^{-1}B=\begin{pmatrix}-5&-6\\-6&-5\end{pmatrix}.$$

Second partition in the marginal note:
$$A=\begin{pmatrix}2&3\\4&1\end{pmatrix},\quad B=(3,0)^T,\quad C=(4\quad0),\quad D=1,$$
Thus $S=1-CA^{-1}B=11/5$.

### Problem 2

Suppose $B$ is an invertible matrix of size $n\times n$ and $C$ is an invertible matrix of size $m\times m$. Find
$$A=\begin{pmatrix}0&B\\C&0\end{pmatrix}$$
its inverse. Swap the two block rows of the augmented matrix, then multiply the two left blocks by $C^{-1},B^{-1}$ respectively, obtaining
$$\left(\begin{array}{cc|cc}0&B&I_n&0\\C&0&0&I_m\end{array}\right)
\longrightarrow
\left(\begin{array}{cc|cc}C&0&0&I_m\\0&B&I_n&0\end{array}\right)
\longrightarrow
\left(\begin{array}{cc|cc}I_m&0&0&C^{-1}\\0&I_n&B^{-1}&0\end{array}\right).$$
Therefore
$$A^{-1}=\begin{pmatrix}0&C^{-1}\\B^{-1}&0\end{pmatrix}.$$
The product of the two block matrices is the identity, as can be verified directly.

### Problem 3

Redefine addition and scalar multiplication on the set $V=\mathbb R^2$:
$$
X\oplus Y=\begin{pmatrix}x_1+y_1\\x_2+y_2+x_1y_1\end{pmatrix},\qquad
\lambda\odot X=\begin{pmatrix}\lambda x_1\\\lambda x_2+\frac{\lambda(\lambda-1)}2x_1^2\end{pmatrix}.
$$
Prove that $V$ is a real vector space. Both operations produce real coordinates and are therefore closed. Verify the eight axioms individually:

1. Commutativity of addition: $x_1y_1=y_1x_1$ directly gives $X\oplus Y=Y\oplus X$.
2. Associativity of addition: both groupings give
   $$(x_1+y_1+z_1,\ x_2+y_2+z_2+x_1y_1+x_1z_1+y_1z_1)^T.$$
3. Zero vector: take $(0,0)^T$; clearly $X\oplus0=X$.
4. Additive inverse: take $X'=(-x_1,x_1^2-x_2)^T$, then $X\oplus X'=0$.
5. Identity scalar: substitute $\lambda=1$ to obtain $1\odot X=X$.
6. Associativity of scalar multiplication:
   $$c_1\odot(c_2\odot X)=\begin{pmatrix}c_1c_2x_1\\c_1c_2x_2+\frac{c_1c_2(c_1c_2-1)}2x_1^2\end{pmatrix}=(c_1c_2)\odot X.$$
7. Distributivity over vector addition: the first coordinate of $c\odot(X\oplus Y)$ is $c(x_1+y_1)$ and the second is
   $$c(x_2+y_2)+cx_1y_1+\frac{c(c-1)}2(x_1+y_1)^2.$$
   The second coordinate of $(c\odot X)\oplus(c\odot Y)$ is
   $$c(x_2+y_2)+\frac{c(c-1)}2(x_1^2+y_1^2)+c^2x_1y_1,$$
   The two expressions agree.
8. Distributivity over scalar addition: the first coordinate of $(c_1+c_2)\odot X$ is $(c_1+c_2)x_1$ and the second is
   $$(c_1+c_2)x_2+\frac{(c_1+c_2)(c_1+c_2-1)}2x_1^2.$$
   On the other side, the second coordinate of $(c_1\odot X)\oplus(c_2\odot X)$ is
   $$(c_1+c_2)x_2+\left[\frac{c_1(c_1-1)+c_2(c_2-1)}2+c_1c_2\right]x_1^2,$$
   These also agree.

Thus all the axioms hold.

Additional insight: The bijection $\phi(x_1,x_2)=(x_1,x_2-x_1^2/2)$ converts the defined operations into ordinary vector addition and scalar multiplication, offering another concise proof.
