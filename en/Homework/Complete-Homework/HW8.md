# HW8

[Language / 语言选择](../../../README.md) · [中文](../../../zh/%E4%BD%9C%E4%B8%9A/%E5%85%A8%E4%BD%9C%E4%B8%9A/HW8.md)

## 3.3 Projections and Least Squares

### Problem 2

Given two data points $(t,b)=(1,1),(2,7)$, fit a line $b=Dt$ through the origin. Let $a=(1,2)^T,b=(1,7)^T$, then the equation is $aD=b$ and the least-squares solution is
$$\widehat D=\frac{a^Tb}{a^Ta}=\frac{1+14}{1+4}=3.$$
The best-fit line is $b=3t$, passing through the origin and $(1,3)$.

### Problem 5

The equation
$$A\begin{pmatrix}C\\D\end{pmatrix}=
\begin{pmatrix}1&-1\\1&0\\1&1\end{pmatrix}\begin{pmatrix}C\\D\end{pmatrix}
=\begin{pmatrix}4\\5\\9\end{pmatrix}=b$$
is inconsistent. Fitting the three points with line $b(t)=C+Dt$ is equivalent to minimizing
$$(C-D-4)^2+(C-5)^2+(C+D-9)^2.$$
The normal equation $A^TA\widehat x=A^Tb$ gives
$$\begin{pmatrix}3&0\\0&2\end{pmatrix}\widehat x=\begin{pmatrix}18\\5\end{pmatrix},\qquad \widehat C=6,\quad\widehat D=2.5.$$
The best-fit line is $b(t)=6+2.5t$; the column-space projection is
$$p=A\widehat x=(3.5,6,8.5)^T.$$

### Problem 11

Let $P$ be the orthogonal projection matrix onto subspace $S$ and $Q$ the orthogonal projection matrix onto $S^\perp$.

For any $x$, $(P+Q)x=Px+Qx=x$, so $P+Q=I$. Also $PQx=P(Qx)=0$, so $PQ=0$; similarly $QP=0$.
$$(P-Q)^2=P^2-PQ-QP+Q^2=P+Q=I.$$
Therefore $P-Q$ is its own inverse.

### Problem 12

Let $V=\operatorname{span}\{(1,1,0,1)^T,(0,0,1,0)^T\}$.

(a) The vectors of $V^\perp$ satisfy
$$\begin{pmatrix}1&1&0&1\\0&0&1&0\end{pmatrix}x=0,$$
so one basis is $\{(-1,1,0,0)^T,(-1,0,0,1)^T\}$.

(b) Take $A=\begin{pmatrix}1&0\\1&0\\0&1\\1&0\end{pmatrix}$; then
$$P=A(A^TA)^{-1}A^T=\frac13\begin{pmatrix}1&1&0&1\\1&1&0&1\\0&0&3&0\\1&1&0&1\end{pmatrix}.$$

(c) $b=(0,1,0,-1)^T\in V^\perp$, so the vector in $V$ closest to $b$ is $p=Pb=0$.

### Problem 15

Let $P$ be the orthogonal projection onto a line $L$, and $H=I-2P$ the reflection matrix.
Decompose any vector as $v=v_p+v_\perp$ ($v_p=Pv,v_\perp=(I-P)v$), then
$$Hv=-v_p+v_\perp.$$
Geometrically, the reflection axis is $L^\perp$; the component along $L$ changes sign and the component perpendicular to $L$ stays unchanged. The original diagram shows the projected component, perpendicular component, and reflected vector; reflecting twice returns the original vector.
Algebraically,
$$H^2=(I-2P)^2=I-4P+4P^2=I.$$

### Problem 21

Line $L_1$ is $x_1a_1$ and $L_2$ is $b+x_2a_2$. Find the closest points on the two lines, i.e., minimize $\|x_1a_1-x_2a_2-b\|$.
The shortest connecting vector is perpendicular to both directions,
$$
\begin{pmatrix}a_1^T\\a_2^T\end{pmatrix}(x_1a_1-x_2a_2-b)=0.
$$
i.e.,
$$
\begin{pmatrix}a_1^Ta_1&-a_1^Ta_2\\a_2^Ta_1&-a_2^Ta_2\end{pmatrix}
\begin{pmatrix}x_1\\x_2\end{pmatrix}=
\begin{pmatrix}a_1^Tb\\a_2^Tb\end{pmatrix}.
$$
Given $a_1=(1,1,0)^T,a_2=(0,1,0)^T,b=(2,1,4)^T$, obtain
$$\begin{pmatrix}2&-1\\1&-1\end{pmatrix}\begin{pmatrix}x_1\\x_2\end{pmatrix}=\begin{pmatrix}3\\1\end{pmatrix}.$$
Hence $x_1=2,x_2=1$. The closest points are $(2,2,0)$ and $(2,2,4)$ respectively, and the distance is 4.

### Problem 36

The problem asks to fit the same four points from the preceding problem exactly with cubic polynomial $b=C+Dt+Et^2+Ft^3$, and find projection $p$ and error $e$. The original notes do not include the preceding data here and do not give specific numerical equations. The general equation is
$$
\begin{pmatrix}
1&t_1&t_1^2&t_1^3\\1&t_2&t_2^2&t_2^3\\1&t_3&t_3^2&t_3^3\\1&t_4&t_4^2&t_4^3
\end{pmatrix}
\begin{pmatrix}C\\D\\E\\F\end{pmatrix}=\begin{pmatrix}b_1\\b_2\\b_3\\b_4\end{pmatrix}.
$$
Since the four time points are distinct, the Vandermonde matrix is invertible and $b$ belongs to $C(A)$. Thus, as stated in the original notes, $p=b,e=0$.

## 3.4 Least-Squares Approximation

### Problem 1

Fit $y=C+Dt$ to the data $(-2,-4),(-1,-3),(1,-1),(2,0)$.

(a) The four equations are
$$
\begin{cases}C-2D=-4\\C-D=-3\\C+D=-1\\C+2D=0.\end{cases}
$$
The coefficient matrix
$$A=\begin{pmatrix}1&-2\\1&-1\\1&1\\1&2\end{pmatrix}$$
has two orthogonal columns, whose inner product is $-2-1+1+2=0$.

(b) From $A^TA\widehat x=A^Tb$ obtain $\widehat x=(-2,1)^T$. The best-fit line is $y=t-2$, with slope 1 and vertical intercept $-2$. The sum of squared errors is
$$E^2=\sum_i(y_i-C-Dt_i)^2=0.$$

(c) Zero error means that the right-hand side $(-4,-3,-1,0)^T$ belongs to the column space of $A$ and the original equations have an exact solution.

### Problem 5

If $u$ is a unit vector, prove that the Householder reflection matrix $Q=I-2uu^T$ is symmetric and orthogonal.
$$Q^T=(I-2uu^T)^T=Q,$$
$$Q^TQ=I-4uu^T+4u(u^Tu)u^T=I.$$
Given $u=\frac12(1,1,-1,-1)^T$,
$$Q=\frac12\begin{pmatrix}1&-1&1&1\\-1&1&1&1\\1&1&1&-1\\1&1&-1&1\end{pmatrix}.$$

### Problem 11

Prove that an upper triangular orthogonal matrix must be diagonal. Let $A$ be upper triangular and orthogonal. Then $A^T$ is lower triangular and $A^{-1}$ is upper triangular. By orthogonality, $A^T=A^{-1}$, so both must be diagonal; hence $A$ is diagonal as well. Its diagonal entries can only be $\pm1$.

### Problem 13

Apply Gram–Schmidt orthogonalization to $a=(0,0,1)^T,b=(0,1,1)^T,c=(1,1,1)^T$.
First $q_1=a/\|a\|=(0,0,1)^T$, then
$$q_2=\frac{b-(q_1^Tb)q_1}{\|b-(q_1^Tb)q_1\|}=(0,1,0)^T,$$
$$q_3=\frac{c-(q_1^Tc)q_1-(q_2^Tc)q_2}{\|c-(q_1^Tc)q_1-(q_2^Tc)q_2\|}=(1,0,0)^T.$$
In the third step of the original notes, subtract the projection in the already orthogonalized direction $q_2$, not directly the projection onto the original vector $b$.
$$Q=\begin{pmatrix}0&0&1\\0&1&0\\1&0&0\end{pmatrix},\quad R=Q^TA=\begin{pmatrix}1&1&1\\0&1&1\\0&0&1\end{pmatrix}.$$
Therefore
$$A=\begin{pmatrix}0&0&1\\0&1&1\\1&1&1\end{pmatrix}=QR.$$

### Problem 30

If $A=QR$, then $A^TA=R^TQ^TQR=R^TR$ (lower triangular times upper triangular); Gram–Schmidt on $A$ corresponds to elimination on $A^TA$.

$$A=\begin{pmatrix}1&0&0\\-1&1&0\\0&-1&1\\0&0&-1\end{pmatrix},\quad A^TA=\begin{pmatrix}2&-1&0\\-1&2&-1\\0&-1&2\end{pmatrix}.$$
Orthogonalize and normalize the three columns of $A$ one by one:
$$q_1=\frac1{\sqrt2}(1,-1,0,0)^T,\quad q_2=\frac1{\sqrt6}(1,1,-2,0)^T,\quad q_3=\frac1{2\sqrt3}(1,1,1,-3)^T.$$
$$Q=(q_1,q_2,q_3),\quad R=Q^TA=\begin{pmatrix}\sqrt2&-1/\sqrt2&0\\0&\sqrt6/2&-2/\sqrt6\\0&0&2/\sqrt3\end{pmatrix}.$$
Calculation gives $R^TR=A^TA$. The Gaussian elimination pivots of $A^TA$ are $2,3/2,4/3$, and the elimination multipliers are $-1/2,-2/3$. Note that the squares of the diagonal entries of $R$ are precisely the elimination pivots.

### Problem 32

(a) All vectors in $\mathbb R^4$ satisfying $x_1+x_2+x_3-x_4=0$ form subspace $S$. Let $x_2,x_3,x_4$ be free variables. One basis is
$$\{(-1,1,0,0)^T,(-1,0,1,0)^T,(1,0,0,1)^T\}.$$

(b) If $A=(1\quad1\quad1\quad-1)$, then $S=N(A)$, $S^\perp=C(A^T)$, and a basis is $\{(1,1,1,-1)^T\}$.

(c) Let $b=(1,1,1,1)^T$, $n=(1,1,1,-1)^T$. Projection gives
$$b_2=\frac{n^Tb}{n^Tn}n=\frac12(1,1,1,-1)^T\in S^\perp,$$
$$b_1=b-b_2=\frac12(1,1,1,3)^T\in S.$$
Thus $b=b_1+b_2$.

## Marginal note: A set of mutually orthogonal projections

If $P_1,\dots,P_n$ project onto a set of nonzero, pairwise orthogonal directions in $\mathbb R^n$ (directions forming an orthonormal basis), then
$$P_1+\cdots+P_n=I_n.$$
More generally, if the ranges of orthogonal projections are pairwise orthogonal and their direct sum is the whole space, the sum of the projection matrices is the identity. If they do not span the whole space, their sum is only the projection onto the sum of those subspaces, not necessarily $I$.
