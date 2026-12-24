# HW7

[Language / 语言选择](../../../README.md) · [中文](../../../zh/%E4%BD%9C%E4%B8%9A/%E5%85%A8%E4%BD%9C%E4%B8%9A/HW7.md)

## 3.1 Orthogonal Vectors and Subspaces

### Problem 6

Find all vectors orthogonal to both $(1,1,1)$ and $(1,-1,0)$ and construct an orthonormal basis.
$$
\begin{pmatrix}1&1&1\\1&-1&0\end{pmatrix}x=0
\longrightarrow \begin{pmatrix}1&1&1\\0&-2&-1\end{pmatrix}x=0.
$$
Take $x_3=-2$ to obtain $x_1=x_2=1$; all solutions are $c(1,1,-2)^T$. The two original vectors are already orthogonal, so normalizing the three vectors gives an orthonormal basis of $\mathbb R^3$:
$$\left\{\frac{(1,1,1)^T}{\sqrt3},\ \frac{(1,-1,0)^T}{\sqrt2},\ \frac{(1,1,-2)^T}{\sqrt6}\right\}.$$

### Problem 10

Construct a homogeneous equation whose solutions are precisely all linear combinations of $(1,1,2),(1,2,3)$. The normal vector satisfies
$$\begin{pmatrix}1&1&2\\1&2&3\end{pmatrix}n=0\longrightarrow
\begin{pmatrix}1&1&2\\0&1&1\end{pmatrix}n=0.$$
Take $n_3=-1$ to obtain $n_1=n_2=1$, so the plane equation is $x+y-z=0$.

### Problem 12

$$A=\begin{pmatrix}1&0&2\\1&1&4\end{pmatrix}.$$
The orthogonal complement of the row space is $N(A)$. Elimination gives
$$\begin{pmatrix}1&0&2\\0&1&2\end{pmatrix}x=0,$$
One basis is $\{(2,2,-1)^T\}$. Decompose $x=(3,3,3)^T$ into its row-space and null-space components. Using row-space basis $(1,0,2)^T,(1,1,4)^T$ and the null-space basis:
$$\begin{pmatrix}1&1&2\\0&1&2\\2&4&-1\end{pmatrix}
\begin{pmatrix}c_1\\c_2\\c_3\end{pmatrix}
=\begin{pmatrix}3\\3\\3\end{pmatrix}.$$
Solving gives $(c_1,c_2,c_3)=(0,1,1)$; hence $x_r=(1,1,4)^T\in C(A^T)$, $x_n=(2,2,-1)^T\in N(A)$, and $x=x_r+x_n$.

### Problem 32

$$A=\begin{pmatrix}1&2\\3&6\end{pmatrix},\quad B=\begin{pmatrix}1&0\\3&0\end{pmatrix}.$$
Determine the directions of the four fundamental subspaces. Eliminating $A$ gives $\begin{pmatrix}1&2\\0&0\end{pmatrix}$, and eliminating $A^T$ gives $\begin{pmatrix}1&3\\0&0\end{pmatrix}$. The null space of $B,B^T$ is obtained similarly.

| Subspace | Basis for $A$ | Basis for $B$ |
|---|---|---|
| Row space | $(1,2)^T$ | $(1,0)^T$ |
| Null space | $(2,-1)^T$ | $(0,1)^T$ |
| Column space | $(1,3)^T$ | $(1,3)^T$ |
| Left null space | $(3,-1)^T$ | $(3,-1)^T$ |

Each space is a one-dimensional line. Geometry of the original diagram: the input space is the orthogonal direct sum of the row space and null space, and the output space is the orthogonal direct sum of the column space and left null space. Let $x=x_r+x_n$, then $Ax_r=b$ and $Ax_n=0$, so $Ax=b$. The same holds for $B$. The matrix maps the row space onto the column space and maps the null space to the origin.

### Problem 36

If $V,W$ are $p,q$-dimensional subspaces of $\mathbb R^n$ and $p+q>n$, then
$$\dim(V\cap W)=p+q-\dim(V+W)\ge p+q-n>0.$$
They must have a nonzero common vector $v$. Since $v^Tv>0$, the two subspaces cannot be orthogonal.

### Problem 49

Explain why the following statements are false.

(a) $(1,1,1)$ and $(1,1,-2)$ are orthogonal, so the two planes $x+y+z=0,x+y-2z=0$ are orthogonal. Although the normal vectors are orthogonal, both planes are two-dimensional subspaces in $\mathbb R^3$, and $2+2>3$. Their intersection is nonzero, so they are not orthogonal subspaces. (Two perpendicular planes are not the same as two orthogonal subspaces.)

(b) Let
$$V=\operatorname{span}\{(1,1,0,0,0),(0,0,0,1,1)\},$$
$$W=\operatorname{span}\{(1,-1,0,0,0),(2,-2,3,4,-4)\}.$$
Both are two-dimensional, $\dim V^\perp=5-2=3>2=\dim W$, so $W\ne V^\perp$. Although $V,W$ are orthogonal, they are not each other's full orthogonal complements.

(c) Subspaces whose intersection consists only of the zero vector must be orthogonal. Counterexample: $V=\operatorname{span}\{(1,2)^T\}$, $W=\operatorname{span}\{(2,1)^T\}$. Their intersection is $\{0\}$, but $(1,2)\cdot(2,1)=4\ne0$, so they are not orthogonal.

## 3.2 Projections

### Problem 3

$a=(1,1,1)^T,b=(2,4,4)^T$. Find the point on line $\operatorname{span}\{a\}$ closest to $b$:
$$p_1=\frac{a^Tb}{a^Ta}a=\frac{10}3a.$$
and the point on line $\operatorname{span}\{b\}$ closest to $a$:
$$p_2=\frac{b^Ta}{b^Tb}b=\frac5{18}b=(5/9,10/9,10/9)^T.$$

### Problem 11

(a) $a=(1,3)^T$; choose $v=(-3,1)^T$ orthogonal to it. The two projection matrices are
$$P_1=\frac{aa^T}{a^Ta}=\frac1{10}\begin{pmatrix}1&3\\3&9\end{pmatrix},\quad P_2=\frac{vv^T}{v^Tv}=\frac1{10}\begin{pmatrix}9&-3\\-3&1\end{pmatrix}.$$
(b) $P_1+P_2=I_2,P_1P_2=0$. The sum of the projections of any two-dimensional vector onto two perpendicular lines recovers the vector itself. Projecting onto one and then the other gives zero.

### Problem 14

Find the matrix for orthogonal projection onto the intersection line of the two planes $x+y+t=0,x-t=0$.
The normal vectors are $n_1=(1,1,1)^T,n_2=(1,0,-1)^T$, and the direction of the intersection line is
$$a=n_1\times n_2=(-1,2,-1)^T.$$
Therefore
$$P=\frac{aa^T}{a^Ta}=\frac16\begin{pmatrix}1&-2&1\\-2&4&-2\\1&-2&1\end{pmatrix}.$$

### Problem 17

Project $b$ onto the direction of $a$. Use $p=a(a^Tb)/(a^Ta),e=b-p,P=aa^T/(a^Ta)$.

（a）$b=(1,2,2)^T,a=(1,1,1)^T$，
$$p=\frac53(1,1,1)^T,\quad e=(-2/3,1/3,1/3)^T,\quad a^Te=0,$$
$$P=\frac13\begin{pmatrix}1&1&1\\1&1&1\\1&1&1\end{pmatrix}.$$

(b) $b=(1,3,1)^T,a=(-1,-3,-1)^T$; the two are collinear,
$$p=(1,3,1)^T,\quad e=0,\quad P=\frac1{11}\begin{pmatrix}1&3&1\\3&9&3\\1&3&1\end{pmatrix}.$$

### Problem 21

$a_1=(-1,2,2)^T,a_2=(2,2,-1)^T$. Find the projection matrices and compute their product:
$$P_1=\frac19\begin{pmatrix}1&-2&-2\\-2&4&4\\-2&4&4\end{pmatrix},\quad P_2=\frac19\begin{pmatrix}4&4&-2\\4&4&-2\\-2&-2&1\end{pmatrix}.$$
$a_1^Ta_2=0$, so $P_1P_2=0$. First projecting onto the direction $a_2$ and then the perpendicular direction $a_1$ gives zero.

### Problem 24

$b=(1,1)^T,a_1=(1,0)^T,a_2=(1,2)^T$，
$$p_1=\frac{a_1^Tb}{a_1^Ta_1}a_1=(1,0)^T,\quad p_2=\frac{a_2^Tb}{a_2^Ta_2}a_2=(3/5,6/5)^T.$$
$$p_1+p_2=(8/5,6/5)^T\ne b.$$
Original diagram instructions: draw the $x$-axis and the line $y=2x$, mark the projection endpoints $(1,0)$ and $(3/5,6/5)$ respectively, and use the parallelogram rule to draw from the origin to $(8/5,6/5)$. Since $a_1,a_2$ are not orthogonal, adding the two projections directly does not recover $b$.

## Supplementary Exercises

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
