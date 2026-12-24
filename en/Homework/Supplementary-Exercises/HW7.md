# HW7 Supplementary Exercises

[Language / 语言选择](../../../README.md) · [中文](../../../zh/%E4%BD%9C%E4%B8%9A/%E8%A1%A5%E5%85%85%E9%A2%98/HW7.md)

### Problem 1

$$A=\begin{pmatrix}3&6&6\\4&8&8\end{pmatrix}.$$
(a) $C(A)=\operatorname{span}\{(3,4)^T\}$, with projection matrix
$$P_C=\frac1{25}\begin{pmatrix}9&12\\12&16\end{pmatrix}.$$
(b) The row space is $\operatorname{span}\{(1,2,2)^T\}$, with projection matrix
$$P_R=\frac19\begin{pmatrix}1&2&2\\2&4&4\\2&4&4\end{pmatrix}.$$
(c) $B=P_CAP_R=A$. $P_C$ projects the columns of $A$ onto their own column space, leaving each column unchanged. Right-multiplication by symmetric matrix $P_R$ projects each row onto its own row space, also leaving $A$ unchanged.

### Problem 2

If $P_i^2=P_i=P_i^T$, prove that $P_1P_2$ is an orthogonal projection matrix if and only if $P_1P_2=P_2P_1$.

Necessity: If $P_1P_2$ is an orthogonal projection, then
$$P_1P_2=(P_1P_2)^T=P_2^TP_1^T=P_2P_1.$$

Sufficiency: If the two matrices commute, then
$$(P_1P_2)^T=P_2P_1=P_1P_2,$$
and
$$(P_1P_2)^2=P_1(P_2P_1)P_2=P_1^2P_2^2=P_1P_2.$$
it is symmetric and idempotent, hence an orthogonal projection matrix.

### ★ Problem 3

Take the ordered basis of the space of $2\times2$ matrices:
$$M_1=\begin{pmatrix}1&0\\0&0\end{pmatrix},\ M_2=\begin{pmatrix}1&1\\0&0\end{pmatrix},\
M_3=\begin{pmatrix}1&1\\1&0\end{pmatrix},\ M_4=\begin{pmatrix}1&1\\1&1\end{pmatrix}.$$
Let $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$ and $T(X)=AX$. Compute successively for the four basis vectors:
$$
\begin{aligned}
AM_1&=\begin{pmatrix}a&0\\c&0\end{pmatrix},&[AM_1]_M&=(a,-c,c,0)^T,\\
AM_2&=\begin{pmatrix}a&a\\c&c\end{pmatrix},&[AM_2]_M&=(0,a-c,0,c)^T,\\
AM_3&=\begin{pmatrix}a+b&a\\c+d&c\end{pmatrix},&[AM_3]_M&=(b,a-c-d,d,c)^T,\\
AM_4&=\begin{pmatrix}a+b&a+b\\c+d&c+d\end{pmatrix},&[AM_4]_M&=(0,a+b-c-d,0,c+d)^T.
\end{aligned}
$$
Hence the matrix representation is
$$\begin{pmatrix}a&0&b&0\\-c&a-c&a-c-d&a+b-c-d\\c&0&d&0\\0&c&c&c+d\end{pmatrix}.$$

### ★ Problem 4

The two bases of $\mathbb R^3$ are
$$u_1=(1,0,1)^T,\ u_2=(2,1,0)^T,\ u_3=(1,1,1)^T,$$
$$v_1=(1,2,-1)^T,\ v_2=(2,2,-1)^T,\ v_3=(2,-1,-1)^T.$$
Define $T(u_i)=v_i$.

(a) Let $U=(u_1,u_2,u_3),V=(v_1,v_2,v_3)$. Find the transition matrix for $V=UC$. First find the first column:
$$
\left(\begin{array}{rrr|r}1&2&1&1\\0&1&1&2\\1&0&1&-1\end{array}\right)
\longrightarrow
\left(\begin{array}{rrr|r}1&2&1&1\\0&1&1&2\\0&-2&0&-2\end{array}\right)
\longrightarrow
\left(\begin{array}{rrr|r}1&2&1&1\\0&1&0&1\\0&0&1&1\end{array}\right),
$$
Back substitution gives $(-2,1,1)^T$; likewise the second and third columns are $(-3/2,3/2,1/2)^T,(3/2,3/2,-5/2)^T$.
$$C=U^{-1}V=\begin{pmatrix}-2&-3/2&3/2\\1&3/2&3/2\\1&1/2&-5/2\end{pmatrix}.$$

(b) The matrix $A$ with respect to basis $U$ satisfies $T(U)=UA=V$, so $A=C$.

(c) The matrix $B$ with respect to basis $V$ satisfies $T(V)=VB$. From $V=UC$ obtain
$$VB=T(V)=T(U)C=UAC=VC^{-1}AC,$$
Hence $B=C^{-1}AC=C$. (The handwritten manuscript reversed the order of the similarity transformation; the result happened to be unchanged. This is corrected here.)

(d) In this example $A=B=C$ because the transformation maps each $u_i$ precisely to $v_i$ and $A=C$. In general, the matrices after a change of basis are similar but need not be identical.
