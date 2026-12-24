# HW5 Supplementary Exercises

[Language / 语言选择](../../../README.md) · [中文](../../../zh/%E4%BD%9C%E4%B8%9A/%E8%A1%A5%E5%85%85%E9%A2%98/HW5.md)

### Problem 1

Let
$$
W_1=\{(x,y,z)^T:x+2y+3z=0\},\qquad W_2=\{(x,y,z)^T:3x+2y+z=0\}.
$$

(a) $W_1\cap W_2$ is a subspace of $\mathbb R^3$. First, the zero vector satisfies both equations. Next, if $x_1,x_2\in W_1\cap W_2$, both vectors belong to $W_1,W_2$ respectively, so $x_1+x_2$ belongs to both. Finally, for $x\in W_1\cap W_2,k\in\mathbb R$, $kx$ also belongs to both. Thus the intersection is closed under addition and scalar multiplication.

(b) Let $W_3$ be arbitrary subspaces of $\mathbb R^3$. $W_1+W_2=\{w_1+w_2:w_1\in W_1,w_2\in W_2\}$ contains the zero vector, and linear combinations can still be written as sums of vectors from $W_1$ and $W_2$, so it is a subspace. Part (a) shows that the intersection of any two subspaces is a subspace; thus $(W_1+W_2)\cap W_3$ is also a subspace.

### ★ Problem 2

Discuss the solutions of the system as $\lambda$ varies:
$$
\begin{cases}
(2-\lambda)x_1+2x_2-2x_3=1,\\
2x_1+(5-\lambda)x_2-4x_3=2,\\
-2x_1-4x_2+(5-\lambda)x_3=-\lambda-1.
\end{cases}
$$
First perform $R_3+R_2$, interchange the first two rows, then perform $2R_2-(2-\lambda)R_1$:
$$
\left(\begin{array}{rrr|r}2-\lambda&2&-2&1\\2&5-\lambda&-4&2\\-2&-4&5-\lambda&-\lambda-1\end{array}\right)
\longrightarrow
\left(\begin{array}{rrr|r}2&5-\lambda&-4&2\\0&(1-\lambda)(\lambda-6)&4(1-\lambda)&-2(1-\lambda)\\0&1-\lambda&1-\lambda&1-\lambda\end{array}\right).
$$

- $\lambda=1$: only equation $x_1+2x_2-2x_3=1$ remains; rank 1, infinitely many solutions. Setting the free variables to $x_2=x_3=0$ gives the particular solution $(1,0,0)^T$. The homogeneous special solutions are $(-2,1,0)^T,(2,0,1)^T$, and the general solution is
  $$x=(1,0,0)^T+c_1(-2,1,0)^T+c_2(2,0,1)^T.$$
  The two homogeneous special solutions in the original notes contain transcription/calculation errors, corrected here.
- $\lambda\ne1$: first divide the last two rows by $1-\lambda$, interchange them, and finally perform $R_3-(\lambda-6)R_2$ to get
  $$\left(\begin{array}{rrr|r}2&5-\lambda&-4&2\\0&1&1&1\\0&0&10-\lambda&4-\lambda\end{array}\right).$$
  If $\lambda=10$, the last row is $0=-6$, so there is no solution; if $\lambda\ne10$, the rank is 3 and the solution is unique.

### ★ Problem 3

Prove Sylvester's rank inequality ($A\in\mathbb R^{m\times n}, B\in\mathbb R^{n\times p}$) and discuss equality:
$$\operatorname{rank}A+\operatorname{rank}B-n\le\operatorname{rank}(AB).$$

The original solution uses block elimination. Take $P=\begin{pmatrix}I_n&0\\0&AB\end{pmatrix}$ of rank $n+\operatorname{rank}(AB)$. Apply block row operations, column operations, negation of the second block column, and an interchange of block columns in order:
$$
P\longrightarrow\begin{pmatrix}I_n&0\\A&AB\end{pmatrix}
\longrightarrow\begin{pmatrix}I_n&-B\\A&0\end{pmatrix}
\longrightarrow\begin{pmatrix}I_n&B\\A&0\end{pmatrix}
\longrightarrow\begin{pmatrix}B&I_n\\0&A\end{pmatrix}.
$$
These transformations preserve rank, and the final block matrix has rank at least $\operatorname{rank}B+\operatorname{rank}A$ (select invertible submatrices of independent rows and columns from the two diagonal blocks). This yields the required inequality.

**Equality condition (correcting the overly strong restriction in the original notes):** Restrict $A$ to $C(B)$. The image is $C(AB)$ and the kernel is $C(B)\cap N(A)$. By the rank-nullity theorem,
$$\operatorname{rank}(AB)=\operatorname{rank}B-\dim(C(B)\cap N(A)).$$
Equality holds if and only if $N(A)\subseteq C(B)$. Full column rank of $A$ or full row rank of $B$ is sufficient, but not necessary.

### Problem 4

$$A=\begin{pmatrix}1&2&3&5\\2&4&8&12\\3&6&7&13\end{pmatrix}.$$

(a) Let $P$ be any invertible matrix of size $3\times3$ and $Q$ any invertible matrix of size $4\times4$. Prove $\operatorname{rank}(PAQ)=2$.
First perform row elimination:
$$
A\longrightarrow\begin{pmatrix}1&2&3&5\\0&0&2&2\\0&0&-2&-2\end{pmatrix}
\longrightarrow\begin{pmatrix}1&2&3&5\\0&0&2&2\\0&0&0&0\end{pmatrix}.
$$
Thus $\operatorname{rank}A=2$. Multiplication by invertible matrices preserves rank, giving the conclusion.

(b) Find invertible $P,Q$ such that $PAQ=\begin{pmatrix}I_2&0\\0&0\end{pmatrix}$.
First reduce $A$ to reduced row echelon form,
$$
P=\begin{pmatrix}1&-3&0\\0&1&0\\0&0&1\end{pmatrix}
\begin{pmatrix}1&0&0\\0&1/2&0\\0&0&1\end{pmatrix}
\begin{pmatrix}1&0&0\\0&1&0\\0&1&1\end{pmatrix}
\begin{pmatrix}1&0&0\\-2&1&0\\-3&0&1\end{pmatrix}
=\begin{pmatrix}4&-3/2&0\\-1&1/2&0\\-5&1&1\end{pmatrix}.
$$
$$PA=\begin{pmatrix}1&2&0&2\\0&0&1&1\\0&0&0&0\end{pmatrix}.$$
Then perform column operations:
$$
Q=\begin{pmatrix}1&-2&0&-2\\0&1&0&0\\0&0&1&-1\\0&0&0&1\end{pmatrix}
\begin{pmatrix}1&0&0&0\\0&0&1&0\\0&1&0&0\\0&0&0&1\end{pmatrix}
=\begin{pmatrix}1&0&-2&-2\\0&0&1&0\\0&1&0&-1\\0&0&0&1\end{pmatrix}.
$$
Obtain $PAQ=\begin{pmatrix}1&0&0&0\\0&1&0&0\\0&0&0&0\end{pmatrix}$.

### Problem 5

Given the set of column vectors
$$
A=(v_1,v_2,v_3,v_4,v_5,v_6)=
\begin{pmatrix}1&2&1&1&2&0\\-1&-2&0&3&-3&-1\\1&2&2&5&2&2\\5&10&5&5&13&9\end{pmatrix}.
$$
find a maximal linearly independent subset and express the remaining vectors as linear combinations of that subset.

(a) Perform $R_2+R_1,R_3-R_1,R_4-5R_1$ in order, then $R_3-R_2,R_4-3R_3$:
$$
A\longrightarrow\begin{pmatrix}1&2&1&1&2&0\\0&0&1&4&-1&-1\\0&0&1&4&0&2\\0&0&0&0&3&9\end{pmatrix}
\longrightarrow\begin{pmatrix}1&2&1&1&2&0\\0&0&1&4&-1&-1\\0&0&0&0&1&3\\0&0&0&0&0&0\end{pmatrix}.
$$
$$\operatorname{rref}(A)=\begin{pmatrix}1&2&0&-3&0&-8\\0&0&1&4&0&2\\0&0&0&0&1&3\\0&0&0&0&0&0\end{pmatrix}.$$
The rank is 3, and columns 1, 3, and 5 are pivot columns; thus the original columns $\{v_1,v_3,v_5\}$ form a maximal linearly independent subset.

(b) Read the corresponding coefficients directly from the reduced row echelon form:
$$v_2=2v_1,\qquad v_4=-3v_1+4v_3,\qquad v_6=-8v_1+2v_3+3v_5.$$


## 4.3 Notes: Inverses and Matrix Rank Inequalities

### I. One-sided inverses

For a real matrix $A\in\mathbb R^{m\times n}$, if $\operatorname{rank}(A)=n$ (full column rank), a left inverse exists. Then $\operatorname{rank}(A^TA)=n$, and one left inverse is $(A^TA)^{-1}A^T$.

### II. Matrix rank inequalities

Let $r(A)=\operatorname{rank}(A)$.

1. $r(AB)\le\min\{r(A),r(B)\}$. The marginal note concerns equality in the upper bound, but the original screenshot's necessary and sufficient full-rank condition is incorrect. Precisely, if $r(B)\le r(A)$, equality holds if and only if $C(B)\cap N(A)=\{0\}$; if $r(A)\le r(B)$, equality holds if and only if $C(B)+N(A)=\mathbb R^n$, i.e., $C(AB)=C(A)$. This follows from the relationship between rank and intersection spaces in the preceding problem.
2. $r(A+B)\le r(A)+r(B)$. The original marginal note only states that the column-space intersection is zero. In fact, equality requires **both the row-space and column-space intersections to be zero**. Necessity follows from $C(A+B)\subseteq C(A)+C(B)$ and its transpose. For sufficiency, take full-rank factorizations $A=U_AV_A,B=U_BV_B$. Then $[U_A\ U_B]$ has full column rank and $\begin{pmatrix}V_A\\V_B\end{pmatrix}$ has full row rank, so their product $A+B$ has rank $r(A)+r(B)$.
3. $r(kA)=r(A)$, where $k\ne0$.
4. For real matrices, $r(A^TA)=r(AA^T)=r(A)=r(A^T)=r((A^TA)^2)=r((AA^T)^2)$. The reason is $N(A^TA)=N(A)$ ($x^TA^TAx=\|Ax\|^2$); the argument for $A^T$ is analogous. Squaring a real symmetric matrix also preserves its rank.
5. If $AB=0$ (with intermediate dimension $n$), then $r(A)+r(B)\le n$.
6. $r(A)+r(B)\le n+r(AB)$, with equality if and only if $N(A)\subseteq C(B)$ (Sylvester's inequality).
7. $r(ABC)\ge r(AB)+r(BC)-r(B)$ (Frobenius rank inequality).
