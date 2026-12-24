# Derived Results in Linear Algebra

[Language / 语言选择](../../README.md) · [中文](../../zh/%E7%AC%94%E8%AE%B0/%E4%BA%8C%E7%BA%A7%E7%BB%93%E8%AE%BA.md)

**Notation:** $A^T$ denotes transpose, $A^H=\overline A^T$ conjugate transpose, $r(A)$ rank, $N(A)=\ker A$ null space, and $\operatorname{Col}(A)$ column space. Unless otherwise stated, matrices involving symmetry, skew-symmetry, positive definiteness, or congruence are real square matrices; complex matrices are considered over the complex field.

## 1. Real Symmetric Matrices

Let $A$ be real symmetric, i.e., $A^T=A$.

### 1.1 All eigenvalues are real

**Result:** Every eigenvalue of a real symmetric matrix is real.

**Proof (original marginal note, extended to Hermitian matrices):** Let $A^H=A$, $Ax=\lambda x$, $x\ne0$. Taking conjugate transposes on both sides gives

$$
x^HA^H=\overline{\lambda}x^H.
$$

By $A^H=A$, on the one hand

$$
x^HAx=\lambda x^Hx,
$$

and on the other hand

$$
x^HAx=\overline{\lambda}x^Hx.
$$

Therefore

$$
(\lambda-\overline{\lambda})\|x\|^2=0.
$$

Since $x\ne0$, we have $\lambda=\overline{\lambda}$, i.e., $\lambda\in\mathbb R$.

### 1.2 Orthogonal diagonalization

There exists a real orthogonal matrix $Q$ such that

$$
Q^{-1}AQ=Q^TAQ=D
=\operatorname{diag}(\lambda_1,\lambda_2,\ldots,\lambda_n),
$$

where $\lambda_i$ are the eigenvalues of $A$.

### 1.3 Eigenvectors corresponding to distinct eigenvalues are orthogonal

Let $Ax=\lambda x$ and $Ay=\mu y$, with $\lambda\ne\mu$. Since $A^T=A$,

$$
\lambda x^Ty=(Ax)^Ty=x^TAy=\mu x^Ty.
$$

thus $(\lambda-\mu)x^Ty=0$, hence $x^Ty=0$.

**Supplement:** This property extends to normal complex matrices $A^HA=AA^H$. Their eigenvectors for distinct eigenvalues are orthogonal under the Hermitian inner product; see Section 8.3.

### 1.4 Always diagonalizable

Real symmetric matrices are always diagonalizable, so every eigenvalue has equal algebraic and geometric multiplicities. The eigenspaces of $A$ together provide an orthonormal basis.

### 1.5 Similarity criterion for two real symmetric matrices

If $A,B$ are both real symmetric matrices of the same order, then

$$
A\sim B
\iff \chi_A(t)=\chi_B(t),
$$

i.e.,

$$
\det(tI-A)=\det(tI-B).
$$

**Supplement:** Both can be orthogonally diagonalized, so if their characteristic polynomials agree, their eigenvalues (with multiplicities) can be placed in the same order on the diagonal, further yielding orthogonal similarity:

$$
B=S^{-1}AS,\qquad S^TS=I.
$$

For general matrices, equality of characteristic polynomials does not imply similarity.

## 2. Real Skew-Symmetric Matrices

Let $A$ be a real square matrix.

### 2.1 Skew-symmetry and the identically zero quadratic form

$$
A^T=-A
\iff
x^TAx=0,\quad \forall x\in\mathbb R^n.
$$

**Proof:**

If $A^T=-A$, then since $x^TAx$ is a scalar, transposition does not change its value, so

$$
x^TAx=(x^TAx)^T=x^TA^Tx=-x^TAx.
$$

Hence $x^TAx=0$.

Conversely, if $x^TAx=0$ holds for every $x$, take $x=e_i$ to obtain $a_{ii}=0$; then take $x=e_i+e_j$ ($i\ne j$) to obtain

$$
0=(e_i+e_j)^TA(e_i+e_j)=a_{ij}+a_{ji}.
$$

Therefore $a_{ji}=-a_{ij}$, i.e., $A^T=-A$.

### 2.2 Odd-order skew-symmetric matrices are singular

**Result:** If $A$ is a real skew-symmetric matrix of odd order, then $\det A=0$.

**Proof (original marginal note):**

$$
\det A=\det A^T=\det(-A)=(-1)^n\det A.
$$

Since $n$ is odd, $\det A=-\det A$, so $\det A=0$ and $A$ is singular.

### 2.3 Eigenvalues are zero or purely imaginary

A real skew-symmetric matrix satisfies $A^H=A^T=-A$. If $Ax=\lambda x$, then

$$
x^HAx=\lambda\|x\|^2.
$$

Taking conjugates gives

$$
\overline{x^HAx}=x^HA^Hx=-x^HAx,
$$

hence $\overline\lambda=-\lambda$, i.e., $\operatorname{Re}\lambda=0$.

Since nonreal eigenvalues of a real matrix occur in conjugate pairs, the nonzero eigenvalues are $\pm bi$ ($b\in\mathbb R\setminus\{0\}$).

### 2.4 Rank is always even

**Proof (completing the marginal note):** $A^H=-A$, therefore

$$
A^HA=AA^H=-A^2,
$$

Hence $A$ is normal and unitarily diagonalizable over the complex field. Its diagonal entries are zero or paired purely imaginary eigenvalues $\pm bi$.

The rank equals the number of nonzero eigenvalues counted with algebraic multiplicity. Since nonzero eigenvalues occur in pairs, $r(A)$ is even.

## 3. Matrices satisfying special power identities

### 3.1 If $A^k=I_n$, then $A$ is diagonalizable

Let $k\in\mathbb N^+$. If

$$
A^k=I_n,
$$

then $A$ is diagonalizable over the complex field.

**Proof (marginal note: minimal and annihilating polynomials):**

$A$ satisfies annihilating polynomial $p(t)=t^k-1$, so its minimal polynomial $m_A(t)$ divides $p(t)$.

Furthermore, since

$$
p'(t)=kt^{k-1},\qquad
\gcd(t^k-1,kt^{k-1})=1,
$$

$p(t)$ has no repeated roots, $m_A(t)$ is also a product of distinct linear factors. Therefore $A$ is diagonalizable.

**Note:** The preceding conclusion holds over $\mathbb C$. Diagonalization over $\mathbb R$ additionally requires all eigenvalues to be real. The eigenvalues of $A$ are $k$-th roots of unity.

### 3.2 Idempotent matrices (projection matrices) $A^2=A$

Let $A^2=A$. Then:

1. $A$ is diagonalizable.
2. $\operatorname{tr}(A)=r(A)$。
3. The eigenvalues of $A$ can only be $0$ or $1$.
4. $r(A)+r(A-I_n)=n$。

**Proof:**

From $A^2-A=0$ it follows that $m_A(t)\mid t(t-1)$. Since $0,1$ are distinct roots, $A$ is diagonalizable.

If $Ax=\lambda x$, then $A^2x=\lambda^2x$; also $A^2x=Ax=\lambda x$, hence

$$
\lambda^2-\lambda=0\quad\Rightarrow\quad \lambda=0\ \text{or}\ 1.
$$

Let the algebraic multiplicity of $1$ be $r$. There exists an invertible matrix $S$ such that

$$
S^{-1}AS=\begin{pmatrix}I_r&0\\0&0_{n-r}\end{pmatrix}.
$$

Hence $r(A)=r$, $\operatorname{tr}(A)=r$, and

$$
S^{-1}(A-I)S=\begin{pmatrix}0_r&0\\0&-I_{n-r}\end{pmatrix},
$$

Therefore $r(A-I)=n-r$, proving the desired conclusion.

**Supplement:** The original notes mark $A^T=A$. An idempotent matrix need not be symmetric; if it also satisfies $A^T=A$, then $A$ is an orthogonal projection matrix and can be diagonalized by an orthogonal matrix (by the spectral theorem for real symmetric matrices).

## 4. Real Orthogonal and Unitary Matrices

### 4.1 Orthogonal matrices preserve norms

Define $Q^TQ=I$. Then for any real vector $x$,

$$
\|Qx\|^2=x^TQ^TQx=x^Tx=\|x\|^2.
$$

Therefore $\|Qx\|=\|x\|$.

### 4.2 Orthogonal matrices are always invertible

$$
Q^{-1}=Q^T.
$$

### 4.3 Eigenvalues of odd-order real orthogonal matrices

**Precise result:** A real orthogonal matrix of odd order has at least one real eigenvalue, which can only be $1$ or $-1$. If $\det Q=1$, then at least one eigenvalue is $1$; if $\det Q=-1$, then at least one is $-1$.

For a three-dimensional rotation matrix ($Q\in SO(3)$), there exists a nonzero vector $v\in\mathbb R^3$ satisfying $Qv=v$. This is a vector along the rotation axis ($v$ itself need not be normalized).

**Proof 1 (algebraic approach in the original notes):**

- A real matrix has a characteristic polynomial with real coefficients; nonreal roots occur in conjugate pairs. For odd order, at least one real root remains.
- If $Qx=\lambda x$, $x\in\mathbb C^n\setminus\{0\}$, then since a real orthogonal matrix is also unitary over the complex field,

  $$
  \|x\|=\|Qx\|=\|\lambda x\|=|\lambda|\|x\|,
  $$

  hence $|\lambda|=1$. A real eigenvalue can only be $1$ or $-1$.
- Each nonreal conjugate pair has product $1$, so the parity of the multiplicity of $-1$ among real eigenvalues is determined by $\det Q$. If the order is odd and $\det Q=1$, then $1$; if $\det Q=-1$, then $-1$.

**Proof 2 (handwritten determinant proof in the original notes):**

For example, let $n$ be odd and $\det Q=1$; we must prove $\det(Q-I)=0$.

$$
\begin{aligned}
\det(Q-I)
&=\det(Q-QQ^T)\\
&=\det Q\cdot\det(I-Q^T)\\
&=\det Q\cdot\det((I-Q)^T)\\
&=\det Q\cdot\det(I-Q)\\
&=\det Q\cdot(-1)^n\det(Q-I)\\
&=-\det(Q-I).
\end{aligned}
$$

Therefore $\det(Q-I)=0$, i.e., $1$ is an eigenvalue.

If $\det Q=-1$, then $-Q$ is still a real orthogonal matrix of odd order, with $\det(-Q)=1$. By the result above, $-Q$ has eigenvalue $1$, so $Q$ has eigenvalue $-1$.

### 4.4 Eigenvalues of orthogonal matrices have modulus 1

$$
|\lambda_i|=1.
$$

See Section 4.3 for the proof. The result also holds for any unitary matrix $U^HU=I$.

### 4.5 Orthogonal matrices are not necessarily diagonalizable over the real field

The original note stating that "no real invertible matrix $P$ makes $P^{-1}QP$ diagonal" needs qualification:

- If $Q$ has nonreal eigenvalues, no real invertible matrix can transform it to a real diagonal matrix.
- If every eigenvalue of $Q$ is real, it is necessarily orthogonally diagonalizable over the real field.

For example, $\operatorname{diag}(1,-1)$ is an already diagonalized real orthogonal matrix, showing diagonalization can occur. Another example is the rotation matrix

$$
R=\begin{pmatrix}0&-1\\1&0\end{pmatrix},
$$

whose eigenvalues are $\pm i$, so it cannot be diagonalized over the real field.

However, every real orthogonal matrix, viewed as a complex normal matrix, can be unitarily diagonalized over the complex field.

### 4.6 Determinant of an orthogonal matrix

$$
\det Q=\pm1.
$$

Since $Q^TQ=I$, we have $(\det Q)^2=1$.

## 5. Matrix Similarity and Related Properties

Define $A\sim B$, meaning there exists an invertible matrix $S$ such that

$$
B=S^{-1}AS.
$$

### 5.1 Similarity invariants

If $A\sim B$, then $A,B$ have the same eigenvalues (with multiplicity) and characteristic polynomial, and

$$
\operatorname{tr}(A)=\operatorname{tr}(B),\qquad
\det A=\det B,\qquad r(A)=r(B).
$$

**Marginal note:** The trace has the cyclic property, i.e., for square matrices $X,Y$, $\operatorname{tr}(XY)=\operatorname{tr}(YX)$; more generally, factors in the trace of a product can be cyclically permuted. Therefore

$$
\operatorname{tr}(B)=\operatorname{tr}(S^{-1}AS)
=\operatorname{tr}(ASS^{-1})=\operatorname{tr}(A).
$$

### 5.2 Simultaneous diagonalization and commuting matrices

If $A,B$ have the same order and both are diagonalizable over the field under consideration, then

$$
A,B\text{ are simultaneously diagonalizable}\iff AB=BA.
$$

**Direction one: Simultaneous diagonalization $\Rightarrow$ commutativity.**

Let

$$
P^{-1}AP=\Lambda_1,\qquad P^{-1}BP=\Lambda_2,
$$

where $\Lambda_1,\Lambda_2$ are diagonal matrices, then

$$
\begin{aligned}
AB&=P\Lambda_1P^{-1}P\Lambda_2P^{-1}\\
&=P\Lambda_1\Lambda_2P^{-1}\\
&=P\Lambda_2\Lambda_1P^{-1}\\
&=BA.
\end{aligned}
$$

**Direction two: Commutativity $\Rightarrow$ simultaneous diagonalization (original block construction).**

First diagonalize $A$. Choose an invertible matrix $P$ such that

$$
P^{-1}AP=\Lambda,\qquad P^{-1}BP=C.
$$

From $AB=BA$, obtain $\Lambda C=C\Lambda$.

Denote the distinct eigenvalues of $A$ by $\lambda_1,\ldots,\lambda_k$ and their corresponding multiplicities by $n_1,\ldots,n_k$. With an appropriate ordering,

$$
\Lambda=\operatorname{diag}
(\lambda_1I_{n_1},\ldots,\lambda_kI_{n_k}).
$$

Partition $C=(C_{ij})$ into the same blocks. From $\Lambda C=C\Lambda$ it follows that

$$
\lambda_iC_{ij}=\lambda_jC_{ij}.
$$

When $i\ne j$, $\lambda_i\ne\lambda_j$, so $C_{ij}=0$. Thus $C$ is block diagonal:

$$
C=\operatorname{diag}(C_1,C_2,\ldots,C_k).
$$

Since $B$ is diagonalizable, so is $C$; each block $C_i$ is diagonalizable (each block's minimal polynomial divides that of $C$). Choose invertible matrices $Q_i$ such that

$$
Q_i^{-1}C_iQ_i=D_i,
$$

where $D_i$ are diagonal matrices. Construct

$$
Q=\operatorname{diag}(Q_1,Q_2,\ldots,Q_k).
$$

Then

$$
Q^{-1}CQ=\operatorname{diag}(D_1,D_2,\ldots,D_k),
$$

and also

$$
Q_i^{-1}(\lambda_iI_{n_i})Q_i
=\lambda_iI_{n_i},
$$

so $Q^{-1}\Lambda Q=\Lambda$ remains unchanged.

Thus $PQ$ simultaneously diagonalizes $A,B$:

$$
(PQ)^{-1}A(PQ)=\Lambda,\qquad
(PQ)^{-1}B(PQ)=\operatorname{diag}(D_1,\ldots,D_k).
$$

**Supplement: Matrix polynomial representations (requiring the extra distinct-eigenvalue condition).**

If matrix $A$ of order $n$ has $n$ distinct eigenvalues, then

$$
AB=BA\iff B=g(A)
$$

where $g(t)$ is a polynomial of degree less than $n$.

Proof: Let $P^{-1}AP=\operatorname{diag}(\lambda_1,\ldots,\lambda_n)$. Since the $\lambda_i$ are distinct, $P^{-1}BP$ must be diagonal, denoted $\operatorname{diag}(\mu_1,\ldots,\mu_n)$. By Lagrange interpolation, construct

$$
g(t)=\sum_{i=1}^{n}\mu_i
\prod_{\substack{1\le j\le n\\j\ne i}}
\frac{t-\lambda_j}{\lambda_i-\lambda_j},
$$

then $g(\lambda_i)=\mu_i$, hence $B=g(A)$. Conversely, $A$ clearly commutes with every polynomial in itself.

If $B$ also has $n$ distinct eigenvalues, similarly there exists $h(t)$ of degree less than $n$ such that $A=h(B)$.

**Note:** The fact that "$A,B$ are both diagonalizable" alone is insufficient for the polynomial representation above. For instance, $A=I$ and $B=\operatorname{diag}(1,2)$ commute and are both diagonalizable, yet $g(A)=g(1)I$ cannot equal $B$.

### 5.3 Powers, transposes, and inverses of similar matrices

If $A\sim B$, i.e., $B=S^{-1}AS$, then

$$
A^k\sim B^k,\quad k\in\mathbb N;
$$

$$
A^T\sim B^T;
$$

If $A,B$ are invertible, then

$$
A^{-1}\sim B^{-1},
\qquad A+A^{-1}\sim B+B^{-1}.
$$

**Proof (following the original notes by applying the same operations term by term):**

$$
B^k=(S^{-1}AS)^k=S^{-1}A^kS,
$$

$$
B^T=S^TA^T(S^{-1})^T
=((S^{-1})^T)^{-1}A^T(S^{-1})^T,
$$

$$
B^{-1}=S^{-1}A^{-1}S,
$$

$$
B+B^{-1}=S^{-1}(A+A^{-1})S.
$$

More generally, for any polynomial $f$, $f(A)\sim f(B)$.

### 5.4 Cayley–Hamilton theorem

Let the eigenvalues of $A$ (counted with algebraic multiplicity) be $\lambda_1,\ldots,\lambda_n$. Then

$$
\chi_A(t)=\prod_{i=1}^{n}(t-\lambda_i).
$$

By the Cayley–Hamilton theorem, a matrix satisfies its own characteristic polynomial:

$$
\chi_A(A)=(A-\lambda_1I_n)\cdots(A-\lambda_nI_n)=0.
$$

**Original example:** If $A$ is a matrix of size $3\times3$ with eigenvalues $0,1,2$, then

$$
A(A-I_3)(A-2I_3)=0,
$$

i.e., $A^3-3A^2+2A=0$.

### 5.5 $A$ is similar to $A^T$; $A^TA$ is similar to $AA^T$

Any square matrix $A$ is similar to its transpose $A^T$. This follows from Jordan canonical form: each Jordan block $J$ is similar to $J^T$ through a reversing permutation matrix, so $A$ and $A^T$ have the same Jordan structure over the complex field. For real matrices, if a complex invertible matrix $S=X+iY$ satisfies $AS=SA^T$, then $AX=XA^T$ and $AY=YA^T$. The polynomial $\det(X+tY)$ is nonzero at $t=i$, so there exists a real number $t$ making $X+tY$ invertible. Thus a real matrix is also similar to its transpose over the real field.

If $A$ is a real matrix of size $n\times n$, then

$$
A^TA\sim AA^T.
$$

**Proof 1 (original notes: characteristic polynomials and real symmetry):**

Using $\det(I-XY)=\det(I-YX)$, for nonzero $t$,

$$
\begin{aligned}
\det(tI-A^TA)
&=t^n\det(I-t^{-1}A^TA)\\
&=t^n\det(I-t^{-1}AA^T)\\
&=\det(tI-AA^T).
\end{aligned}
$$

Both sides are polynomials in $t$, so the equality holds for every $t$. Since $A^TA$ and $AA^T$ are real symmetric, Section 1.5 implies they are similar.

**Proof 2 (original notes: SVD):** If $A=U\Sigma V^T$, then

$$
A^TA=V\Sigma^2V^T,\qquad
AA^T=U\Sigma^2U^T.
$$

Both are similar to $\Sigma^2$, hence similar to each other.

**Note:** $A$ must be square; for a rectangular matrix, $A^TA$ and $AA^T$ have different orders and generally cannot be called similar. However, their nonzero eigenvalues (with multiplicity) agree.

### 5.6 Nilpotent matrices

If there exists a positive integer $k$ such that $A^k=0$, then $A$ is nilpotent.

Its eigenvalues can only be $0$, since if $Ax=\lambda x$, then

$$
0=A^kx=\lambda^kx\quad\Rightarrow\quad \lambda=0.
$$

A nonzero nilpotent matrix cannot be diagonalized. If it were diagonalizable, its diagonal form would have to be the zero matrix, implying $A=0$, a contradiction.

**Note:** The zero matrix itself is nilpotent, but of course it can be diagonalized.

### 5.7 Reordering the entries of a diagonal matrix preserves its similarity class

If two diagonal matrices have the same diagonal entries arranged in different orders, they are similar, with the similarity realized by a permutation matrix.

**Original example:**

$$
D_1=\operatorname{diag}(d_1,d_2,d_3,d_4),\qquad
D_2=\operatorname{diag}(d_3,d_4,d_1,d_2).
$$

Take

$$
P=\begin{pmatrix}
0&0&1&0\\
0&0&0&1\\
1&0&0&0\\
0&1&0&0
\end{pmatrix},
$$

then $P^{-1}D_1P=D_2$.

### 5.8 Eigenvectors associated with distinct eigenvalues are linearly independent

Let $Ax_i=\lambda_i x_i$, where $\lambda_i$ are pairwise distinct and $x_i\ne0$. Then $x_1,\ldots,x_k$ are linearly independent.

### 5.9 Nonzero orthogonal vectors are linearly independent

If $x_1,\ldots,x_k$ are pairwise orthogonal and nonzero, then they are linearly independent.

Proof: Let $\sum_i c_ix_i=0$ and take the inner product with $x_j$ on both sides, obtaining

$$
c_j\|x_j\|^2=0.
$$

Hence all $c_j=0$.

### 5.10 Similar matrices have equal sums of principal minors of each order

If $A\sim B$, the sums of their principal minors of order $k$ coincide ($1\le k\le n$).

Let $\sigma_k(A)$ denote the sum of all principal minors of order $k$ of $A$. Then

$$
\chi_A(t)
=t^n-\sigma_1(A)t^{n-1}
+\sigma_2(A)t^{n-2}-\cdots+(-1)^n\sigma_n(A).
$$

Since similar matrices have identical characteristic polynomials, comparing coefficients term by term gives $\sigma_k(A)=\sigma_k(B)$.

In particular:

- $k=1$：$\sigma_1(A)=\operatorname{tr}(A)$；
- $k=n$：$\sigma_n(A)=\det A$。

**Original example:** $D=\operatorname{diag}(1,2,3)$, whose sum of second-order principal minors is

$$
\begin{vmatrix}1&0\\0&2\end{vmatrix}
+\begin{vmatrix}1&0\\0&3\end{vmatrix}
+\begin{vmatrix}2&0\\0&3\end{vmatrix}
=2+3+6=11.
$$

## 6. Congruence of Real Symmetric Matrices

Let $A,B$ be real symmetric matrices of the same order. If an invertible matrix $P$ exists such that

$$
B=P^TAP,
$$

then $A,B$ are called congruent.

### 6.1 Equal inertia indices

Congruent matrices have the same respective numbers of positive, negative, and zero eigenvalues counted with multiplicity, but the eigenvalues themselves need not be equal. This is Sylvester's law of inertia.

For real symmetric matrices of the same order, equal inertia indices are also sufficient for congruence.

### 6.2 Equal rank and null-space dimension

$$
r(A)=r(B)\iff\dim N(A)=\dim N(B).
$$

This follows from the rank-nullity theorem $r(A)+\dim N(A)=n$; since $P$ is invertible, congruent matrices also satisfy $r(A)=r(B)$.

### 6.3 Determinants need not be equal

$$
\det B=\det(P^TAP)=(\det P)^2\det A.
$$

Thus congruence does not guarantee equal determinants. The original notes say "unless $P$ is orthogonal"; more precisely, orthogonality of $P$ is sufficient, but not necessary, for equal determinants. If $\det P=\pm1$ or $\det A=0$, then $\det B=\det A$ also holds.

### 6.4 Column spaces need not be equal

The original note says "unless $A,B$ has full rank." The precise result is

$$
\operatorname{Col}(B)
=P^T\operatorname{Col}(A),
$$

Thus the dimensions are equal, but the subspaces themselves need not be identical.

At full rank, both column spaces equal $\mathbb R^n$. Without full rank they may also coincide, e.g., $P=I$, so lack of full rank does not imply unequal column spaces.

## 7. Positive Definite and Positive Semidefinite Matrices

### 7.1 Square roots of positive semidefinite matrices

If real symmetric matrix $A$ is positive semidefinite, there exists a real symmetric positive semidefinite matrix $B$ such that

$$
A=B^2=B^TB.
$$

**Proof (original marginal note: "square root matrix"):**

By the spectral theorem for real symmetric matrices,

$$
A=Q\Lambda Q^T,\qquad
\Lambda=\operatorname{diag}(\lambda_1,\ldots,\lambda_n),\quad
\lambda_i\ge0.
$$

Define

$$
B=Q\Lambda^{1/2}Q^T,\qquad
\Lambda^{1/2}=\operatorname{diag}(\sqrt{\lambda_1},\ldots,\sqrt{\lambda_n}),
$$

then $B^T=B$, $B$ is positive semidefinite, and $B^2=A$.

If $A$ is positive definite, its symmetric positive semidefinite square root is also positive definite and invertible.

### 7.2 Simultaneous diagonalization by congruence of a positive definite and a real symmetric matrix

If $A$ is positive definite and $B$ is real symmetric of the same order, there exists an invertible matrix $S$ such that

$$
S^TAS=I,\qquad
S^TBS=D=\operatorname{diag}(\lambda_1,\ldots,\lambda_n),
$$

where $\lambda_i$ are the eigenvalues of $A^{-1}B$.

**Proof (the two transformations in the original notes):**

First perform a congruence transformation on $A$. By positive definiteness, choose

$$
P=A^{-1/2},\qquad P^TAP=I.
$$

Apply the same congruence to $B$, and let $C=P^TBP$. Since $B^T=B$, $C^T=C$.

Thus choose another orthogonal matrix $Q$ such that

$$
Q^TCQ=D,\qquad Q^TIQ=I.
$$

Taking $S=PQ$ gives

$$
S^TAS=I,\qquad S^TBS=D.
$$

From $S^TAS=I$ we also obtain $A^{-1}=SS^T$, hence

$$
S^{-1}(A^{-1}B)S
=S^{-1}SS^TBS=S^TBS=D.
$$

Therefore the diagonal entries of $D$ are exactly the eigenvalues of $A^{-1}B$.

### 7.3 Inverses and powers of positive definite matrices remain positive definite

If $A$ is positive definite, then $A^{-1}$ is also positive definite, and for any integer $k$, $A^k$ is positive definite (in particular, when $k=0$, $A^0=I$).

**Proof 1 (original notes: quadratic form):** $A$ is positive definite and hence invertible. For any $x\ne0$, take $y=A^{-1}x\ne0$; $x=Ay$ holds, so

$$
x^TA^{-1}x=(Ay)^TA^{-1}(Ay)=y^TAy>0.
$$

Also $A^{-1}$ is symmetric, so $A^{-1}$ is positive definite.

**Proof 2 (original notes: eigenvalues):** $A=Q\Lambda Q^T$, where $\lambda_i>0$, so

$$
A^{-1}=Q\Lambda^{-1}Q^T,\qquad
A^k=Q\Lambda^kQ^T.
$$

The eigenvalues are $1/\lambda_i>0$ and $\lambda_i^k>0$ respectively, and hence both matrices are positive definite.

### 7.4 Product of two positive (semi)definite matrices

If $A,B$ are real symmetric positive definite matrices, then all eigenvalues of $AB$ are positive real numbers.

If $A$ is positive definite and $B$ positive semidefinite, then all eigenvalues of $AB$ are nonnegative real numbers.

**Proof (using the positive definite square root above):**

$$
A^{-1/2}(AB)A^{1/2}=A^{1/2}BA^{1/2}.
$$

The right-hand side is real symmetric and is positive definite or semidefinite according to the positive definiteness or semidefiniteness of $B$. Since $AB$ is similar to the right-hand side, they have the same eigenvalues.

**Supplement in the original notes:** If additionally $AB=BA$, then

$$
(AB)^T=B^TA^T=BA=AB.
$$

Thus $AB$ itself is real symmetric. By the eigenvalue criterion, $AB$ is positive definite or semidefinite.

If commutativity does not hold, $AB$ is generally not symmetric, so it cannot directly be called a real symmetric positive definite matrix; the eigenvalue property above still holds.

## 8. Complex Matrices

### 8.1 Schur triangularization theorem

Any complex square matrix $A$ (including real square matrices viewed as complex matrices) is similar to an upper triangular matrix, and the similarity transformation matrix may be chosen as a unitary matrix $U$:

$$
U^HAU=T,\qquad U^HU=I,
$$

where $T$ is upper triangular, with eigenvalues of $A$ on its main diagonal.

**Proof (stepwise construction in the original notes):**

Over the complex field, $A$ must have an eigenvalue $\lambda_1$ and a corresponding unit eigenvector $u_1$.

Extend $u_1$ to an orthonormal basis $u_1,v_2,\ldots,v_n$ and let

$$
U_1=[u_1,v_2,\ldots,v_n].
$$

Since $Au_1=\lambda_1u_1$,

$$
U_1^HAU_1=
\begin{pmatrix}
\lambda_1 & *\\
0&A_{n-1}
\end{pmatrix}.
$$

where $A_{n-1}$ is a complex matrix of size $(n-1)\times(n-1)$. Choose a unit eigenvector of $A_{n-1}$, construct a unitary matrix $V_2$ of order $(n-1)$, and embed it as

$$
U_2=\begin{pmatrix}1&0\\0&V_2\end{pmatrix}.
$$

then

$$
U_2^H(U_1^HAU_1)U_2
=\begin{pmatrix}
\lambda_1&*&*\\
0&\lambda_2&*\\
0&0&A_{n-2}
\end{pmatrix}.
$$

Proceed recursively, eventually obtaining

$$
U=U_1U_2\cdots U_n
$$

which is unitary, and

$$
U^HAU=T=
\begin{pmatrix}
\lambda_1&*&\cdots&*\\
0&\lambda_2&\cdots&*\\
\vdots&\ddots&\ddots&\vdots\\
0&\cdots&0&\lambda_n
\end{pmatrix}.
$$

### 8.2 Commuting matrices are simultaneously triangularizable

If complex square matrices $A,B$ of equal order satisfy $AB=BA$, there exists a single invertible matrix $P$ such that

$$
P^{-1}AP=T_A,\qquad P^{-1}BP=T_B,
$$

where $T_A,T_B$ are upper triangular and their diagonals consist of the eigenvalues of $A,B$ respectively. Moreover, $P$ can be chosen unitary.

**Key supplement (starred in the original): $A$ and $B$ have at least one common eigenvector.**

Take any eigenvalue $\lambda$ of $A$. Its eigenspace $E_\lambda(A)$ is nonzero. If $x\in E_\lambda(A)$, then

$$
A(Bx)=B(Ax)=\lambda Bx.
$$

so $Bx\in E_\lambda(A)$ (allowing $Bx=0$). This shows that $E_\lambda(A)$ is an invariant subspace of $B$.

The restriction of $B$ to the nonzero complex vector space $E_\lambda(A)$ must have an eigenvector $x_1\ne0$. Hence there exists $\mu$ such that

$$
Ax_1=\lambda x_1,\qquad Bx_1=\mu x_1.
$$

Thus $x_1$ is an eigenvector of both $A$ and $B$.

**Proof (original notes: mathematical induction):**

1. **Base case $n=1$: ** $A,B$ are themselves upper triangular; take $P=[1]$.

2. **Induction hypothesis:** For any pair of commuting complex matrices of order $(n-1)$, there is a common invertible matrix depending on that pair which simultaneously triangularizes them.

3. **Inductive step:** For commuting complex matrices $A,B$ of order $n$, choose a common unit eigenvector $x_1$. Extend it to an orthonormal basis of $\mathbb C^n$ and construct unitary matrix $P_1=[x_1,*]$. Then

   $$
   P_1^{-1}AP_1=
   \begin{pmatrix}
   \lambda&\alpha^T\\
   0&A_1
   \end{pmatrix},
   \qquad
   P_1^{-1}BP_1=
   \begin{pmatrix}
   \mu&\beta^T\\
   0&B_1
   \end{pmatrix}.
   $$

   where $A_1,B_1$ are both matrices of order $(n-1)$.

   **Original marginal note:** Simultaneous similarity transformations preserve commutativity because

   $$
   (P_1^{-1}AP_1)(P_1^{-1}BP_1)
   =P_1^{-1}ABP_1
   =P_1^{-1}BAP_1.
   $$

   Comparing the lower-right blocks of the matrix products above yields $A_1B_1=B_1A_1$.

   By the induction hypothesis, an invertible matrix $P_2$ of order $(n-1)$ exists such that $P_2^{-1}A_1P_2$ and $P_2^{-1}B_1P_2$ are upper triangular.

   Construct the overall transformation matrix

   $$
   P=P_1\begin{pmatrix}1&0\\0&P_2\end{pmatrix},
   $$

   Then $P^{-1}AP,P^{-1}BP$ are both upper triangular. If an orthonormal basis is chosen at every recursive step, the overall $P$ may be chosen unitary.

**Note:** Commuting matrices can be simultaneously triangularized without requiring either matrix to be diagonalizable. Simultaneous diagonalization in Section 5.2 additionally requires both matrices to be diagonalizable.

### 8.3 Normal matrices: $A^HA=AA^H$

Normal matrices are unitarily diagonalizable, and eigenvectors corresponding to distinct eigenvalues are orthogonal.

If $Ax=\lambda x$, then

$$
A^Hx=\overline\lambda x.
$$

That is, $A^H$ and $A$ have corresponding conjugate eigenvalues and identical eigenvectors.

**Proof (original handwritten norm construction):**

Let $Ax=\lambda x$ and $x\ne0$. Consider

$$
\begin{aligned}
\|A^Hx-\overline\lambda x\|^2
&=(A^Hx-\overline\lambda x)^H(A^Hx-\overline\lambda x)\\
&=x^HAA^Hx-\overline\lambda x^HAx
-\lambda x^HA^Hx+|\lambda|^2\|x\|^2.
\end{aligned}
$$

Since $A$ is normal, $AA^H=A^HA$, so

$$
x^HAA^Hx=x^HA^HAx=\|Ax\|^2
=|\lambda|^2\|x\|^2.
$$

and also

$$
x^HAx=\lambda\|x\|^2,\qquad
x^HA^Hx=\overline\lambda\|x\|^2.
$$

Substituting back gives

$$
\|A^Hx-\overline\lambda x\|^2=0.
$$

Hence $A^Hx=\overline\lambda x$.

**Why eigenvectors for distinct eigenvalues are orthogonal:** If $Ax=\lambda x$, $Ay=\mu y$, and $\lambda\ne\mu$, the result just proved, $A^Hx=\overline\lambda x$, gives

$$
x^HAy=(A^Hx)^Hy=\lambda x^Hy.
$$

Also, since $Ay=\mu y$, $x^HAy=\mu x^Hy$, hence $(\lambda-\mu)x^Hy=0$, so $x^Hy=0$.

**Unitary diagonalization:** By Schur's theorem, $A$ is unitarily similar to some upper triangular matrix $T$. Normality is preserved by unitary similarity, so $T$ is normal as well. A normal upper triangular matrix must be diagonal (compare the first diagonal entries of $TT^H$ and $T^HT$ to show that all off-diagonal entries of the first row vanish; proceed recursively). Hence $A$ is unitarily diagonalizable.

### 8.4 Special cases: Hermitian and unitary matrices

**(1) Hermitian matrices:** $A^H=A$.

They are normal and hence unitarily diagonalizable. If $Ax=\lambda x$, then by Section 8.3,

$$
Ax=A^Hx=\overline\lambda x,
$$

so $\lambda=\overline\lambda$; that is, all eigenvalues are real.

**(2) Unitary matrices:** $U^H=U^{-1}$.

They are also normal and hence unitarily diagonalizable. Let $Ux=\lambda x$. By Section 8.3,

$$
U^Hx=\overline\lambda x.
$$

Also $U^H=U^{-1}$, so

$$
U^{-1}x=\frac1\lambda x=\overline\lambda x.
$$

i.e.,

$$
\lambda\overline\lambda=1\quad\Rightarrow\quad|\lambda|=1.
$$

Therefore every eigenvalue of a unitary matrix lies on the unit circle in the complex plane.
