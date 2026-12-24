# HW5

[Language / 语言选择](../../../README.md) · [中文](../../../zh/%E4%BD%9C%E4%B8%9A/%E5%85%A8%E4%BD%9C%E4%B8%9A/HW5.md)

## 2.3 Linear Independence, Bases, and Dimension

### Problem 2

Given six column vectors
$$
\begin{aligned}
v_1&=(1,-1,0,0)^T,&v_2&=(1,0,-1,0)^T,&v_3&=(1,0,0,-1)^T,\\
v_4&=(0,1,-1,0)^T,&v_5&=(0,1,0,-1)^T,&v_6&=(0,0,1,-1)^T.
\end{aligned}
$$
Since $v_4=v_2-v_1,v_5=v_3-v_1,v_6=v_3-v_2$, at most three vectors can be linearly independent. Eliminate the matrix formed by the first three column vectors:
$$
\begin{pmatrix}1&1&1\\-1&0&0\\0&-1&0\\0&0&-1\end{pmatrix}
\longrightarrow\begin{pmatrix}1&1&1\\0&1&1\\0&-1&0\\0&0&-1\end{pmatrix}
\longrightarrow\begin{pmatrix}1&1&1\\0&1&1\\0&0&1\\0&0&0\end{pmatrix}.
$$
The rank is 3, so $v_1,v_2,v_3$ are linearly independent and the span has dimension 3.

### Problem 8

If $w_1,w_2,w_3$ are linearly independent, prove that $v_1=w_2+w_3,v_2=w_1+w_3,v_3=w_1+w_2$ are linearly independent.

Let $c_1v_1+c_2v_2+c_3v_3=0$, then
$$(c_2+c_3)w_1+(c_1+c_3)w_2+(c_1+c_2)w_3=0.$$
Linear independence of $w_i$ implies $c_2+c_3=c_1+c_3=c_1+c_2=0$. Over the real field, only $c_1=c_2=c_3=0$ is possible, so the claim follows.

### Problem 13

$$A=\begin{pmatrix}1&1&0\\1&3&1\\3&1&-1\end{pmatrix},\quad U=\begin{pmatrix}1&1&0\\0&2&1\\0&0&0\end{pmatrix}.$$
Using $R_2-R_1,R_3-3R_1,R_3+R_2$, transform $A$ into $U$. Both have rank 2.
$$\dim C(A)=\dim C(U)=\dim\operatorname{Row}(A)=\dim\operatorname{Row}(U)=2.$$
Their row spaces are identical; elementary row operations do not necessarily preserve the column space.

### Problem 20

Find bases for each subspace.

(a) Vectors with all four components equal: $\{(1,1,1,1)^T\}$; every vector is a scalar multiple of this column vector.

(b) Vectors with four components summing to zero: the constraint is $x_1+x_2+x_3+x_4=0$, the dimension is $4-1=3$, and one basis is
$$\{(-1,1,0,0)^T,(-1,0,1,0)^T,(-1,0,0,1)^T\}.$$

(c) Vectors orthogonal to both $(1,1,0,0)$ and $(1,0,1,1)$:
$$\begin{pmatrix}1&1&0&0\\1&0&1&1\end{pmatrix}x=0
\longrightarrow\begin{pmatrix}1&1&0&0\\0&-1&1&1\end{pmatrix}x=0.$$
One basis is $\{(-1,1,1,0)^T,(-1,1,0,1)^T\}$.

（d）$U=\begin{pmatrix}1&0&1&0&1\\0&1&0&1&0\end{pmatrix}$。
A basis of the column space is $\{(1,0)^T,(0,1)^T\}$; a basis of the null space is
$$\{(-1,0,1,0,0)^T,(0,-1,0,1,0)^T,(-1,0,0,0,1)^T\}.$$

### Problem 33

If $\dim V=k$:

(a) Any $k$ linearly independent vectors form a basis. Proof by contradiction: if they do not span $V$, choose $v\in V$ outside their span. Together with the $k$ vectors, it forms $k+1$ linearly independent vectors, a contradiction.

(b) Any $k$ vectors spanning $V$ form a basis. Proof by contradiction: if they are linearly dependent, one can be removed without changing their span, yielding a spanning set of fewer than $k$ vectors for a space of dimension $k$, a contradiction.

Thus, when the number of vectors equals the dimension of the space, the two basis conditions of independence and spanning imply each other.

### Problem 37

Let $E_{ij}$ be the $3\times3$ matrix units (entry $(i,j)$ is 1, with zeros elsewhere). Bases of the subspaces are:

(a) Diagonal matrices: $\{E_{11},E_{22},E_{33}\}$.

(b) Symmetric matrices: $\{E_{11},E_{12}+E_{21},E_{13}+E_{31},E_{22},E_{23}+E_{32},E_{33}\}$.

(c) Skew-symmetric matrices: $\{E_{21}-E_{12},E_{31}-E_{13},E_{32}-E_{23}\}$.

## 2.4 The Four Fundamental Subspaces

### Problem 3

$$A=\begin{pmatrix}1&2&0&1\\0&1&1&0\\1&2&0&1\end{pmatrix},\quad U=\begin{pmatrix}1&2&0&1\\0&1&1&0\\0&0&0&0\end{pmatrix}.$$
$U$ is obtained by row elimination of $A$; both have rank 2.

1. The row spaces coincide and have dimension 2. A basis is $\{(1,2,0,1),(0,1,1,0)\}$.
2. The null spaces coincide and have dimension $4-2=2$. Set $(x_3,x_4)=(1,0)$ and $(0,1)$ respectively to obtain $(2,-1,1,0)^T$ and $(-1,0,0,1)^T$, which form a basis.
3. Both column spaces have dimension 2, but their bases differ: a basis for $C(A)$ is $\{(1,0,1)^T,(2,1,2)^T\}$; a basis for $C(U)$ is $\{(1,0,0)^T,(2,1,0)^T\}$.
4. Both left null spaces have dimension $3-2=1$.
   $$A^T=\begin{pmatrix}1&0&1\\2&1&2\\0&1&0\\1&0&1\end{pmatrix}\longrightarrow\begin{pmatrix}1&0&1\\0&1&0\\0&0&0\\0&0&0\end{pmatrix},$$
   Therefore a basis for $N(A^T)$ is $\{(1,0,-1)^T\}$.
   $$U^T=\begin{pmatrix}1&0&0\\2&1&0\\0&1&0\\1&0&0\end{pmatrix}\longrightarrow\begin{pmatrix}1&0&0\\0&1&0\\0&0&0\\0&0&0\end{pmatrix},$$
   Hence a basis for $N(U^T)$ is $\{(0,0,1)^T\}$.

### Problem 14

Find the left or right inverses of the following matrices when they exist.

(1) $A=\begin{pmatrix}1&1&0\\0&1&1\end{pmatrix}$ has rank 2 and full row rank, so it has a right inverse but no left inverse. Use column elimination:
$$A\begin{pmatrix}1&-1&1\\0&1&-1\\0&0&1\end{pmatrix}=\begin{pmatrix}1&0&0\\0&1&0\end{pmatrix}.$$
Then multiply by $\begin{pmatrix}1&0\\0&1\\0&0\end{pmatrix}$ to obtain $I_2$, so one right inverse is
$$A_R=\begin{pmatrix}1&-1\\0&1\\0&0\end{pmatrix}.$$

(2) $M=\begin{pmatrix}1&0\\1&1\\0&1\end{pmatrix}$ has full column rank, so it has a left inverse but no right inverse. Directly obtain
$$M_L=\begin{pmatrix}1&0&0\\-1&1&0\end{pmatrix},\quad M_LM=I_2.$$

(3) $T=\begin{pmatrix}a&b\\0&a\end{pmatrix}$. When $a=0$, its rank is less than 2 and neither a left nor a right inverse exists; when $a\ne0$, both exist and coincide. Divide the two rows of the augmented matrix by $a$ respectively, then eliminate the second entry of the first row, obtaining
$$T^{-1}=\begin{pmatrix}1/a&-b/a^2\\0&1/a\end{pmatrix}.$$

### Problem 19

If $A$ and $B$ have the same four fundamental subspaces, must $A=cB$ hold? No. Counterexample:
$$A=I_2,\quad B=\begin{pmatrix}1&0\\0&2\end{pmatrix}.$$
Both have row and column spaces equal to $\mathbb R^2$, and null and left null spaces equal to $\{0\}$, but they are not proportional.

### Problem 27

$A$ is a matrix of size $m\times n$ with rank $r$. Suppose there exist some $b$ for which $Ax=b$ has no solution.

(a) $\operatorname{rank}(A)<\operatorname{rank}([A\mid b])\le m$, so $r<m$; also $r\le n$.

(b) The solution space of $A^Ty=0$ is the left null space of $A$ and has dimension $m-r>0$, so there must be a nonzero solution.

### Problem 33: Left null space

$$[A\mid b]=\left(\begin{array}{rrr|r}1&2&3&b_1\\4&5&6&b_2\\7&8&9&b_3\end{array}\right)\longrightarrow
\left(\begin{array}{rrr|r}1&2&3&b_1\\0&-3&-6&b_2-4b_1\\0&0&0&b_3-2b_2+b_1\end{array}\right).$$
Subtract twice the second row of the original matrix from the third and add the first row to obtain a zero row, i.e., $R_3-2R_2+R_1=0$.
The rank is 2. From $A^Ty=0\Leftrightarrow y^TA=0$ we obtain
$$N(A^T)=\{k(1,-2,1)^T:k\in\mathbb R\}.$$
For $Ax=0$, set $x_3=1$ to obtain $x_2=-2,x_1=1$, hence
$$N(A)=\{k(1,-2,1)^T:k\in\mathbb R\}.$$
In this example, the left and right null spaces happen to coincide. The nonhomogeneous system is solvable if $b_3-2b_2+b_1=0$.

### Problem 38

If $AB=0$, the columns of $B$ belong to the null space of $A$. If these columns belong to $\mathbb R^n$, then
$$C(B)\subseteq N(A)\Rightarrow \dim C(B)\le\dim N(A)=n-\operatorname{rank}(A).$$
Hence $\operatorname{rank}(A)+\operatorname{rank}(B)\le n$.

## Supplementary Exercises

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
