# HW6

[Language / 语言选择](../../../README.md) · [中文](../../../zh/%E4%BD%9C%E4%B8%9A/%E5%85%A8%E4%BD%9C%E4%B8%9A/HW6.md)

## Linear Transformations

### Problem 1

First rotate a plane vector counterclockwise by $90^\circ$, then project it onto the $x$-axis:
$$A=\begin{pmatrix}1&0\\0&0\end{pmatrix}\begin{pmatrix}0&-1\\1&0\end{pmatrix}=\begin{pmatrix}0&-1\\0&0\end{pmatrix}.$$
First project onto the $x$-axis, then onto the $y$-axis:
$$B=\begin{pmatrix}0&0\\0&1\end{pmatrix}\begin{pmatrix}1&0\\0&0\end{pmatrix}=\begin{pmatrix}0&0\\0&0\end{pmatrix}.$$
Note that the transformation performed first is on the right in the product.

### Problem 6

Represent the following transformations by matrices of order three.

(a) Projection onto the $xy$ plane: $\operatorname{diag}(1,1,0)$.

(b) Reflection across the $xy$ plane: $\operatorname{diag}(1,1,-1)$.

(c) Rotation by $90^\circ$ in the $xy$ plane, leaving the $z$ coordinate unchanged:
$$R_{xy}=\begin{pmatrix}0&-1&0\\1&0&0\\0&0&1\end{pmatrix}.$$

(d) Rotate by $90^\circ$ in the $xy,xz,yz$ planes successively in the coordinate order stated in the problem:
$$
R_{yz}R_{xz}R_{xy}=
\begin{pmatrix}1&0&0\\0&0&-1\\0&1&0\end{pmatrix}
\begin{pmatrix}0&0&-1\\0&1&0\\1&0&0\end{pmatrix}
\begin{pmatrix}0&-1&0\\1&0&0\\0&0&1\end{pmatrix}
=\begin{pmatrix}0&0&-1\\0&1&0\\1&0&0\end{pmatrix}.
$$

(e) Rotate by $180^\circ$ in the same order:
$$\operatorname{diag}(1,-1,-1)\operatorname{diag}(-1,1,-1)\operatorname{diag}(-1,-1,1)=I_3.$$

### Problem 14

If $T:\mathbb R^3\to\mathbb R^3$ are linear transformations, prove that $T^2$ is also a linear transformation.
$$T^2(cv+u)=T(cT(v)+T(u))=cT^2(v)+T^2(u),$$
Thus $T^2$ preserves arbitrary linear combinations.

### Problem 15

In the space of $2\times2$ matrices, choose the basis
$$E_1=E_{11},\ E_2=E_{12},\ E_3=E_{21},\ E_4=E_{22}.$$
Consider the transpose transformation $T(M)=M^T$. The images of the basis vectors are $E_1,E_3,E_2,E_4$ respectively. Their coordinates form the four columns of the representation matrix, so
$$A=\begin{pmatrix}1&0&0&0\\0&0&1&0\\0&1&0&0\\0&0&0&1\end{pmatrix}.$$
Transposing twice returns the original matrix, i.e., $T^2(M)=(M^T)^T=M$, so $A^2=I_4$.

### ★ Problem 33

Prove there is no fixed $2\times2$ matrix $A$ such that every $2\times2$ matrix $M$ satisfies $AM=M^T$.

Suppose $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$. Taking $M=E_{11}$ gives $AM=\begin{pmatrix}a&0\\c&0\end{pmatrix}=E_{11}$, hence $a=1,c=0$. Next take $M=E_{12}$, then
$$AM=\begin{pmatrix}0&a\\0&c\end{pmatrix}\ne E_{21}=M^T,$$
a contradiction.
Note: Transposition is still a linear transformation, but its representation is the $4\times4$ matrix of the preceding problem, rather than ordinary left multiplication of the original $2\times2$ matrix.

### Problem 34

For the transpose transformation $T$:

- (a) $T^2$ is the identity map: true, $(M^T)^T=M$.
- (b) The kernel consists of the zero matrix: true, $T(M)=0\Rightarrow M=0$.
- (c) All matrices of the corresponding size are in the range: true. For any $M$, take $N=M^T$ so that $T(N)=M$.
- (d) $T(M)=-M$ is impossible: false. For example, $M=\begin{pmatrix}0&1\\-1&0\end{pmatrix}$ is skew-symmetric.

### ★ Problem 50

Transform the unit square $0\le x_1,x_2\le1$ by $A\in\mathbb R^{2\times2}$.
Let $e_1=(1,0)^T,e_2=(0,1)^T$; then $Ax=x_1Ae_1+x_2Ae_2$.

(a) If $\operatorname{rank}A=2$, the image is a parallelogram; at rank 1 it is a line segment, and at rank 0 it is the origin.

(b) The image is a nondegenerate square if and only if $Ae_1,Ae_2$ are perpendicular and of equal length. Let $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$. The conditions are
$$a^2+c^2=b^2+d^2>0,\quad ab+cd=0.$$
equivalently
$$A=\begin{pmatrix}a&b\\b&-a\end{pmatrix}\quad\text{or}\quad A=\begin{pmatrix}a&b\\-b&a\end{pmatrix},\qquad a^2+b^2>0.$$

(c) The image is a nondegenerate line segment if and only if $\operatorname{rank}A=1$ (a one-dimensional column space).

(d) The area remains 1 if and only if
$$S=|\det(Ae_1,Ae_2)|=|ad-bc|=1,$$
i.e., $\det A=\pm1$.

## Supplementary Exercises

### Problem 1

Given the nonhomogeneous system
$$\begin{cases}
x_1+x_2+x_3+x_4=-1,\\
4x_1+3x_2+5x_3-x_4=-1,\\
ax_1+x_2+3x_3+bx_4=1
\end{cases}$$
with three linearly independent solutions, find the rank of the coefficient matrix, $a,b$, and the general solution.

(a) Let the three linearly independent solutions be $u,v,w$. Then $v-u,w-u$ are two linearly independent solutions of the homogeneous system, so $\dim N(A)\ge2$ and hence $\operatorname{rank}A\le 4-2=2$. Since the first two rows are linearly independent, $\operatorname{rank} A\ge2$, and the rank is exactly 2.

(b) Transform the augmented matrix:
$$
\left(\begin{array}{rrrr|r}1&1&1&1&-1\\4&3&5&-1&-1\\a&1&3&b&1\end{array}\right)
\xrightarrow{R_2-4R_1,\ R_3-aR_1}
\left(\begin{array}{rrrr|r}1&1&1&1&-1\\0&-1&1&-5&3\\0&1-a&3-a&b-a&1+a\end{array}\right).
$$
As the system is consistent and has rank 2, the third row must be a multiple of the second, so
$$\frac{1-a}{-1}=\frac{3-a}{1}=\frac{b-a}{-5}=\frac{1+a}{3}.$$
obtain $a=2,b=-3$. Set the free variables $x_3=x_4=0$ to obtain the particular solution $x_p=(2,-3,0,0)^T$.
For the homogeneous system, set $(x_3,x_4)=(1,0),(0,1)$ respectively to obtain the special solutions $(-2,1,1,0)^T,(4,-5,0,1)^T$. Hence
$$x=(2,-3,0,0)^T+c_1(-2,1,1,0)^T+c_2(4,-5,0,1)^T.$$
In the original notes, the last two vectors were obtained using the nonhomogeneous right-hand side when assigning free variables. The particular solution must be subtracted to obtain homogeneous special solutions; this has been corrected.

### Problem 2

Homogeneous system (1) is $x_1+x_3=0,x_3+x_4=0$, and the special solutions of system (2) are $(0,1,2,0)^T,(-1,-3,-3,1)^T$.

(a) Let $x_2=c_1,x_4=c_2$; then $x_3=-c_2,x_1=c_2$, and the general solution is
$$x=c_1(0,1,0,0)^T+c_2(1,0,-1,1)^T.$$

(b) The general solution of system (2) is $x=a(0,1,2,0)^T+b(-1,-3,-3,1)^T$. Substituting into (1) gives
$$\begin{cases}-b+2a-3b=0,\\2a-3b+b=0,\end{cases}\quad\Longrightarrow\quad a=2b,\ a=b.$$
Therefore $a=b=0$; only the zero vector is a common solution.

### Problem 3

Let $\alpha,\beta,\gamma\in\mathbb R^4$, $A=\alpha\alpha^T+\beta\beta^T+\gamma\gamma^T$.

(a) Let $M=(\alpha\ \beta\ \gamma)$, a matrix of size $4\times3$. Then
$$MM^T=\alpha\alpha^T+\beta\beta^T+\gamma\gamma^T=A.$$
Since $r(M)\le3$, $\operatorname{rank}A=\operatorname{rank}(MM^T)=\operatorname{rank}M\le3$.
Equality of ranks follows from $x^TMM^Tx=\|M^Tx\|^2$.

(b) If $\alpha,\beta,\gamma$ are linearly dependent, then $r(M)<3$, hence $r(A)<3$.

### ★ Problem 4

Let $A\in\mathbb R^{m\times n}$.

(a) If $\operatorname{rank}A=n$, then $A^TA$ is invertible. Suppose otherwise: if $x\ne0$ exists such that $A^TAx=0$, left-multiplication by $x^T$ gives
$$x^TA^TAx=(Ax)^T(Ax)=\|Ax\|^2=0.$$
Thus $Ax=0$, contradicting the linear independence of the columns of $A$.

(b) If $\operatorname{rank}A=m$, then $AA^T$ is invertible. Similarly, if $AA^Tx=0$, then
$$x^TAA^Tx=\|A^Tx\|^2=0\Rightarrow A^Tx=0.$$
Full column rank of $A^T$ means $x=0$, so $AA^T$ is invertible.

(c) If $\operatorname{rank}A=r$, prove that there are a full-column-rank matrix $P\in\mathbb R^{m\times r}$ and a full-row-rank matrix $Q\in\mathbb R^{r\times n}$ such that $A=PQ$.
Select $r$ maximally independent columns $p_1,\dots,p_r$ from $A$ and let $P=(p_1,\dots,p_r)$. For any column $a_j$:
$$a_j=q_{1j}p_1+\cdots+q_{rj}p_r=Pq_j,\qquad j=1,\dots,n.$$
Collect $q_j=(q_{1j},\dots,q_{rj})^T$ into $Q$, so $A=PQ$. Since each row of $A$ is a linear combination of the rows of $Q$,
$$\operatorname{Row}(A)\subseteq\operatorname{Row}(Q)\quad\Rightarrow\quad r\le r(Q).$$
and $Q$ has only $r$ rows, $r(Q)\le r$, hence $r(Q)=r$. This is the full-rank factorization.

### ★ Problem 5

Given the three planes
$$\Pi_1:x+y+z=0,\quad \Pi_2:2x-y+4z=0,\quad\Pi_3:-x+2y-z=0.$$
find a matrix of a linear transformation mapping the $xy$ plane onto $\Pi_1$, the $yz$ plane onto $\Pi_2$, and the $zx$ plane onto $\Pi_3$.

Let $A=(\alpha_1,\alpha_2,\alpha_3)$. Its three columns must be linearly independent, with
$$
\begin{aligned}
\alpha_1^T\begin{pmatrix}1&-1\\1&2\\1&-1\end{pmatrix}&=0,\\
\alpha_2^T\begin{pmatrix}1&2\\1&-1\\1&4\end{pmatrix}&=0,\\
\alpha_3^T\begin{pmatrix}2&-1\\-1&2\\4&-1\end{pmatrix}&=0.
\end{aligned}
$$
that is, $\alpha_1$ lies in $\Pi_1\cap\Pi_3$, $\alpha_2$ lies in $\Pi_1\cap\Pi_2$, and $\alpha_3$ lies in $\Pi_2\cap\Pi_3$.
Take $z_1=-1,z_2=-3,z_3=-3$ and obtain respectively
$$\alpha_1=(1,0,-1)^T,\quad\alpha_2=(5,-2,-3)^T,\quad\alpha_3=(7,2,-3)^T.$$
Thus one matrix satisfying the requirements is
$$A=\begin{pmatrix}1&5&7\\0&-2&2\\-1&-3&-3\end{pmatrix}.$$
The three columns are linearly independent and each pair spans the corresponding target plane. Thus the transformation maps onto each entire plane, not merely into it.
