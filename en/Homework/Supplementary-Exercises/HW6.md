# HW6 Supplementary Exercises

[Language / 语言选择](../../../README.md) · [中文](../../../zh/%E4%BD%9C%E4%B8%9A/%E8%A1%A5%E5%85%85%E9%A2%98/HW6.md)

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


## 4.10 Notes: Linear Transformations

### ★ Identifying and representing linear transformations

Linear transformations must satisfy both additivity and homogeneity:
$$L(A_1+A_2)=L(A_1)+L(A_2),\qquad L(kA)=kL(A).$$
To prove a map is linear, verify the two identities separately. In linear coordinate spaces one often writes $Y=AX$, but for a vector space whose elements are themselves matrices, not every linear transformation can be represented by ordinary left multiplication of the original matrix. For example, $L(A)=A^T$ satisfies both properties, yet no fixed matrix of the same order left-multiplies every $A$ to obtain its transpose (see Complete Homework Problem 33).

Generally, select input basis $(u_1,\dots,u_n)$ and output basis $(v_1,\dots,v_m)$. The matrix representation of the linear transformation satisfies
$$(L(u_1),\ldots,L(u_n))=(v_1,\ldots,v_m)S.$$
Solution steps:

1. Identify the ordered input and output bases.
2. Identify the transformation equation.
3. Express each $L(u_j)$ as a linear combination $L(u_j)=\sum_i s_{ij}v_i$ of the output basis.
4. Place the coefficient vector as column $j$ to form matrix $S$.

### Problem type 1: Same input and output basis

**Example 1:** Choose standard basis $e_1=E_{11},e_2=E_{12},e_3=E_{21},e_4=E_{22}$ of the space of $2\times2$ matrices and transformation $L(M)=M^T$. The four coordinate columns are $(1,0,0,0)^T,(0,0,1,0)^T,(0,1,0,0)^T,(0,0,0,1)^T$ in order, so
$$S=\begin{pmatrix}1&0&0&0\\0&0&1&0\\0&1&0&0\\0&0&0&1\end{pmatrix}.$$
$S^2=I_4$, because transposing twice gives the identity transformation.

**Example 2:** Choose the ordered basis
$$e_1=\begin{pmatrix}1&0\\0&0\end{pmatrix}, e_2=\begin{pmatrix}1&1\\0&0\end{pmatrix}, e_3=\begin{pmatrix}1&1\\1&0\end{pmatrix}, e_4=\begin{pmatrix}1&1\\1&1\end{pmatrix}.$$
Let $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$ and $T(X)=AX$. The coordinates of a general matrix $\begin{pmatrix}x&y\\z&w\end{pmatrix}$ are then $(x-y,y-z,z-w,w)^T$. The images and coordinates of the basis elements are:
$$
\begin{aligned}
T(e_1)&=\begin{pmatrix}a&0\\c&0\end{pmatrix},&[T(e_1)]_e&=(a,-c,c,0)^T,\\
T(e_2)&=\begin{pmatrix}a&a\\c&c\end{pmatrix},&[T(e_2)]_e&=(0,a-c,0,c)^T,\\
T(e_3)&=\begin{pmatrix}a+b&a\\c+d&c\end{pmatrix},&[T(e_3)]_e&=(b,a-c-d,d,c)^T,\\
T(e_4)&=\begin{pmatrix}a+b&a+b\\c+d&c+d\end{pmatrix},&[T(e_4)]_e&=(0,a+b-c-d,0,c+d)^T.
\end{aligned}
$$
Thus the matrix representation of the transformation is
$$S=\begin{pmatrix}a&0&b&0\\-c&a-c&a-c-d&a+b-c-d\\c&0&d&0\\0&c&c&c+d\end{pmatrix}.$$

**Example 3 (originally marked Spring 2024 midterm):** $A=\begin{pmatrix}1&1\\0&2\end{pmatrix}$, $T(X)=XA+AX$.

(a) With respect to the standard ordered basis $v_1=E_{11},v_2=E_{12},v_3=E_{21},v_4=E_{22}$,
$$
\begin{aligned}
T(v_1)&=\begin{pmatrix}2&1\\0&0\end{pmatrix},&
T(v_2)&=\begin{pmatrix}0&3\\0&0\end{pmatrix},\\
T(v_3)&=\begin{pmatrix}1&0\\3&1\end{pmatrix},&
T(v_4)&=\begin{pmatrix}0&1\\0&4\end{pmatrix}.
\end{aligned}
$$
Therefore
$$S=\begin{pmatrix}2&0&1&0\\1&3&0&1\\0&0&3&0\\0&0&1&4\end{pmatrix}.$$

(b) Find $B$ such that $T(B)=0$. $S$ is invertible; solving $S[B]_v=0$ gives zero for all coordinates, so $B=0$.

(c) Find $C$ such that $T(C)=\begin{pmatrix}1&2\\3&4\end{pmatrix}$. Solve $S[C]_v=(1,2,3,4)^T$:
$$c_3=1,\quad c_4=3/4,\quad c_1=0,\quad c_2=5/12.$$
Hence $C=\begin{pmatrix}0&5/12\\1&3/4\end{pmatrix}$.

### Problem type 2: Different input and output bases

Given two bases of $\mathbb R^3$,
$$u_1=(1,0,1)^T,\ u_2=(2,1,0)^T,\ u_3=(1,1,1)^T,$$
$$v_1=(1,2,-1)^T,\ v_2=(2,2,-1)^T,\ v_3=(2,-1,-1)^T.$$
Define $T(u_i)=v_i$.

(a) Find transition matrix $C$ such that $V=UC$, where $U,V$ are the matrices formed by the columns of the two bases respectively.

(b) Find the matrix $A$ of $T$ with respect to basis $U$, i.e., $T(U)=UA$.

(c) Find the matrix $B$ of $T$ with respect to basis $V$, i.e., $T(V)=VB$.

(d) Discuss the relationship between $A,B$.

The original notes only indicate that (a) is omitted and specify $U$ for the input/output bases in (b); the rest were incomplete. The following completes the solution and is cross-checked against the later original solution in [HW7 Supplementary Problem 4](HW7.md):
$$C=U^{-1}V=\begin{pmatrix}-2&-3/2&3/2\\1&3/2&3/2\\1&1/2&-5/2\end{pmatrix}.$$
From $T(U)=V=UC$ we have $A=C$. Also $T(V)=T(UC)=T(U)C=VC$, so $B=C$. In general, the representations of the same transformation in different bases satisfy $B=C^{-1}AC$. In this problem $A=C$ happens to hold, so $B=A=C$. If the input basis is $U$ and the output basis is $V$, the transformation matrix is $I_3$.
