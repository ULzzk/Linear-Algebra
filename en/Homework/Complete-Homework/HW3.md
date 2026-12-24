# HW3

[Language / 语言选择](../../../README.md) · [中文](../../../zh/%E4%BD%9C%E4%B8%9A/%E5%85%A8%E4%BD%9C%E4%B8%9A/HW3.md)

## 1.5 LU Factorization

### Problem 4

Find the LU factorizations of the following matrices ($L$ is unit lower triangular).

（1）
$$
A=\begin{pmatrix}2&1\\8&7\end{pmatrix},\quad
E=\begin{pmatrix}1&0\\-4&1\end{pmatrix}.
$$
Using $R_2\leftarrow R_2-4R_1$, obtain
$$
U=EA=\begin{pmatrix}2&1\\0&3\end{pmatrix},\qquad L=E^{-1}=\begin{pmatrix}1&0\\4&1\end{pmatrix}.
$$

（2）
$$
A=\begin{pmatrix}3&1&1\\1&3&1\\1&1&3\end{pmatrix},\quad
E_1=\begin{pmatrix}1&0&0\\-1/3&1&0\\-1/3&0&1\end{pmatrix}.
$$
$$
E_1A=\begin{pmatrix}3&1&1\\0&8/3&2/3\\0&2/3&8/3\end{pmatrix},\quad
E_2=\begin{pmatrix}1&0&0\\0&1&0\\0&-1/4&1\end{pmatrix}.
$$
$$
U=E_2E_1A=\begin{pmatrix}3&1&1\\0&8/3&2/3\\0&0&5/2\end{pmatrix},\qquad
L=E_1^{-1}E_2^{-1}=\begin{pmatrix}1&0&0\\1/3&1&0\\1/3&1/4&1\end{pmatrix}.
$$

（3）
$$
A=\begin{pmatrix}1&1&1\\1&4&4\\1&4&8\end{pmatrix},\quad
E=\begin{pmatrix}1&0&0\\-1&1&0\\0&-1&1\end{pmatrix}.
$$
$$
U=EA=\begin{pmatrix}1&1&1\\0&3&3\\0&0&4\end{pmatrix},\quad
L=E^{-1}=\begin{pmatrix}1&0&0\\1&1&0\\1&1&1\end{pmatrix}.
$$

### Problem 8

Let $A_i,U_i$ be row $i$ of the corresponding matrix. During elimination, the third row becomes $U_3=A_3-l_{31}U_1-l_{32}U_2$ after the first two elimination steps. Therefore
$$A_3=l_{31}U_1+l_{32}U_2+U_3.$$
This is exactly the expression for the third row of the matrix product $LU$. The other rows are analogous.

### Problem 11

Given
$$
L=\begin{pmatrix}1&0&0\\1&1&0\\1&0&1\end{pmatrix},\quad
U=\begin{pmatrix}2&4&4\\0&1&2\\0&0&1\end{pmatrix},\quad
b=\begin{pmatrix}2\\0\\2\end{pmatrix}.
$$
First find $Ly=b$:
$$L^{-1}=\begin{pmatrix}1&0&0\\-1&1&0\\-1&0&1\end{pmatrix},\quad y=L^{-1}b=\begin{pmatrix}2\\-2\\0\end{pmatrix}.$$
Then back-substitute using $Ux=y$: $w=0,v=-2,2u-8=2$, hence $u=5$.

### Problem 15

Find $PA=LDU$, where $L,U$ is unit triangular.

（1）
$$
A=\begin{pmatrix}0&1&1\\1&0&1\\2&3&4\end{pmatrix},\quad P=\begin{pmatrix}0&1&0\\1&0&0\\0&0&1\end{pmatrix}.
$$
$$
PA=\begin{pmatrix}1&0&1\\0&1&1\\2&3&4\end{pmatrix}
\xrightarrow{R_3-2R_1-3R_2}
\begin{pmatrix}1&0&1\\0&1&1\\0&0&-1\end{pmatrix}.
$$
$$
L=\begin{pmatrix}1&0&0\\0&1&0\\2&3&1\end{pmatrix},\quad
D=\operatorname{diag}(1,1,-1),\quad U=\begin{pmatrix}1&0&1\\0&1&1\\0&0&1\end{pmatrix}.
$$

（2）
$$
A=\begin{pmatrix}1&2&1\\2&4&2\\1&1&1\end{pmatrix},\quad P=\begin{pmatrix}1&0&0\\0&0&1\\0&1&0\end{pmatrix}.
$$
$$
PA=\begin{pmatrix}1&2&1\\1&1&1\\2&4&2\end{pmatrix}
\xrightarrow{R_2-R_1,\ R_3-2R_1}\begin{pmatrix}1&2&1\\0&-1&0\\0&0&0\end{pmatrix}.
$$
$$
L=\begin{pmatrix}1&0&0\\1&1&0\\2&0&1\end{pmatrix},\quad
D=\operatorname{diag}(1,-1,0),\quad U=\begin{pmatrix}1&2&1\\0&1&0\\0&0&1\end{pmatrix}.
$$
Marginal note: The last pivot is zero, but we can still set $U_{33}=1$.

### Problem 29

$$
A=\begin{pmatrix}a&a&a&a\\a&b&b&b\\a&b&c&c\\a&b&c&d\end{pmatrix}.
$$
First subtract row 1 from rows 2, 3, and 4; then subtract the updated row 2 from rows 3 and 4; finally subtract the updated row 3 from row 4. Taking the inverse of the elimination matrix gives
$$
L=\begin{pmatrix}1&0&0&0\\1&1&0&0\\1&1&1&0\\1&1&1&1\end{pmatrix},\quad U=\begin{pmatrix}a&a&a&a\\0&b-a&b-a&b-a\\0&0&c-b&c-b\\0&0&0&d-c\end{pmatrix}.
$$
The condition for all pivots to be nonzero is $a\ne0, b\ne a,c\ne b,d\ne c$. Even if a pivot is zero, the factorization identity above still holds because it involves no division.

### Problem 43

$$A=\begin{pmatrix}0&0&6\\1&2&3\\0&4&5\end{pmatrix}.$$
Take
$$P=\begin{pmatrix}0&1&0\\0&0&1\\1&0&0\end{pmatrix},\quad PA=\begin{pmatrix}1&2&3\\0&4&5\\0&0&6\end{pmatrix}.$$
to make it upper triangular. If lower triangular form is required, take
$$
P_1=\begin{pmatrix}1&0&0\\0&0&1\\0&1&0\end{pmatrix},\quad P_2=\begin{pmatrix}0&0&1\\0&1&0\\1&0&0\end{pmatrix}.
$$
$$P_1A=\begin{pmatrix}0&0&6\\0&4&5\\1&2&3\end{pmatrix},\quad P_1AP_2=\begin{pmatrix}6&0&0\\5&4&0\\3&2&1\end{pmatrix}.$$
Left multiplication by a permutation matrix swaps rows; right multiplication swaps columns.

## 1.6 Inverse Matrices and Transposes

### Problem 2

(a) Interchange rows of the augmented matrix $[P\mid I]$ to obtain $[I\mid P^{-1}]$:
$$
P=\begin{pmatrix}0&0&1\\0&1&0\\1&0&0\end{pmatrix},\quad P^{-1}=P;
$$
$$
P=\begin{pmatrix}0&0&1\\1&0&0\\0&1&0\end{pmatrix},\quad P^{-1}=\begin{pmatrix}0&1&0\\0&0&1\\1&0&0\end{pmatrix}.
$$
(b) Each row and column of a permutation matrix contains exactly one 1, with zeros elsewhere. Its rows are therefore mutually orthogonal and have norm 1, so $PP^T=I$, i.e., $P^{-1}=P^T$.

### Problem 6

Perform Gauss–Jordan elimination on the augmented matrix $[A\mid I]$.

（1）
$$
A=\begin{pmatrix}1&0&0\\1&1&1\\0&0&1\end{pmatrix}
\quad\Rightarrow\quad
A^{-1}=\begin{pmatrix}1&0&0\\-1&1&-1\\0&0&1\end{pmatrix}.
$$
Only $R_2\leftarrow R_2-R_1-R_3$ is needed.

（2）
$$A=\begin{pmatrix}2&-1&0\\-1&2&-1\\0&-1&2\end{pmatrix}.$$
Perform $R_1/2$, $R_2+R_1$, $R_3+\frac23R_2$, $\frac34R_3$, $R_2+R_3$, $\frac23R_2$, and $R_1+\frac12R_2$ in order (using the updated rows at each step). Obtain
$$A^{-1}=\begin{pmatrix}3/4&1/2&1/4\\1/2&1&1/2\\1/4&1/2&3/4\end{pmatrix}.$$

（3）
$$A=\begin{pmatrix}0&0&1\\0&1&1\\1&1&1\end{pmatrix}.$$
Swap the first and third rows, then perform $R_1-R_2$ and $R_2-R_3$ to obtain
$$A^{-1}=\begin{pmatrix}0&-1&1\\-1&1&0\\1&0&0\end{pmatrix}.$$

### Problem 11

(a) The sum of two invertible matrices need not be invertible. For example, $A=I_2$ and $B=\begin{pmatrix}0&1\\1&0\end{pmatrix}$ sum to an all-ones matrix, which is singular.

(b) The sum of two singular matrices can be invertible. Take $A=\operatorname{diag}(1,0)$ and $B=\operatorname{diag}(0,1)$; then $A+B=I_2$.

(c) All three are invertible: for example, $A=2I,B=-I,A+B=I$.

(d) Assume $A,B,A+B$ are all invertible,
$$C=B^{-1}+A^{-1}=A^{-1}(A+B)B^{-1},\quad C^{-1}=B(A+B)^{-1}A.$$
Note the reversal of order in the inverse of a matrix product; the original final expression's typo has been corrected.

### Problem 17

If $A$ is invertible and has two unit triangular LDU factorizations $L_1D_1U_1=L_2D_2U_2$, then
$$L_1^{-1}L_2D_2=D_1U_1U_2^{-1}.$$
The left-hand side is lower triangular and the right-hand side upper triangular, so both are diagonal. The product of unit triangular matrices has diagonal entries equal to 1; comparing diagonals gives $D_1=D_2$. Since $D_i$ is invertible, we obtain $L_1^{-1}L_2=I$ and $U_1U_2^{-1}=I$, i.e., $L_1=L_2,U_1=U_2$. This proves uniqueness of the factorization, provided it exists.

### Problem 19

(1) Find $LDL^T$ of the symmetric matrix:
$$A=\begin{pmatrix}1&3&5\\3&12&18\\5&18&30\end{pmatrix}.$$
Elimination $R_2-3R_1,R_3-5R_1,R_3-R_2$ gives
$$\begin{pmatrix}1&3&5\\0&3&3\\0&0&2\end{pmatrix}.$$
Therefore
$$L=\begin{pmatrix}1&0&0\\3&1&0\\5&1&1\end{pmatrix},\quad D=\operatorname{diag}(1,3,2),\quad A=LDL^T.$$

（2）
$$A=\begin{pmatrix}a&b\\b&d\end{pmatrix}=\begin{pmatrix}1&0\\b/a&1\end{pmatrix}\begin{pmatrix}a&0\\0&d-b^2/a\end{pmatrix}\begin{pmatrix}1&b/a\\0&1\end{pmatrix}\quad(a\ne0).$$
Supplement: If $a=0,b\ne0$, the scalar-pivot factorization above cannot be applied directly; if $a=b=0$, take $L=I,D=A$.

### Problem 21

If $I-AB$ is invertible, prove $I-BA$ is invertible. Let
$$S=I+B(I-AB)^{-1}A.$$
Using $(I-BA)B=B(I-AB)$, we have
$$\begin{aligned}(I-BA)S&=I-BA+(I-BA)B(I-AB)^{-1}A\\&=I-BA+BA=I.\end{aligned}$$
For a square matrix, a right inverse is its inverse, so $S=(I-BA)^{-1}$. The alternative derivation in the marginal note also starts with the identity above, then multiplies by the inverse matrix and $A$.

### Problem 45

Find the inverse of the block matrix. Block row elimination gives:
$$
\begin{pmatrix}I&0\\C&I\end{pmatrix}^{-1}=\begin{pmatrix}I&0\\-C&I\end{pmatrix};
$$
$$
\begin{pmatrix}A&0\\C&D\end{pmatrix}^{-1}=\begin{pmatrix}A^{-1}&0\\-D^{-1}CA^{-1}&D^{-1}\end{pmatrix}
$$
where $A,D$ is invertible. First use $A^{-1},D^{-1}$ to turn the main diagonal block into the identity, then eliminate the lower-left block.
$$\begin{pmatrix}0&I\\I&D\end{pmatrix}^{-1}=\begin{pmatrix}-D&I\\I&0\end{pmatrix}.$$
These results can be verified directly by block multiplication.

## Supplementary Exercises

### Problem 1

If $I+AB$ is invertible, prove that $I+BA$ is also invertible. Let $S=I-B(I+AB)^{-1}A$, then
$$\begin{aligned}(I+BA)S&=I+BA-(I+BA)B(I+AB)^{-1}A\\&=I+BA-B(I+AB)(I+AB)^{-1}A=I.\end{aligned}$$
Therefore $(I+BA)^{-1}=S$.

**★ Marginal note: Equivalent result and an alternative proof.** $I+AB$ is invertible if and only if $I+BA$ is invertible (swap $A,B$ to obtain the reverse implication). Starting from $(I+AB)(I+AB)^{-1}=I$, left-multiply by $B$ and rearrange:
$$
(I+BA)B(I+AB)^{-1}=B.
$$
Right-multiply by $A$ to obtain $(I+BA)B(I+AB)^{-1}A=BA$; rearranging gives the inverse formula above.

Similarly, if $I-AB$ is invertible, then
$$B(I-AB)=(I-BA)B\Rightarrow BA=(I-BA)B(I-AB)^{-1}A,$$
Therefore $(I-BA)^{-1}=I+B(I-AB)^{-1}A$.

### Problem 2

Let $A^2+2A-3I=0$.

(1) $A(A+2I)=3I$; hence both matrices are invertible:
$$A^{-1}=\frac{A+2I}{3},\qquad (A+2I)^{-1}=\frac{A}{3}.$$

(2) When $A\ne I$, $(A+3I)(A-I)=0$. If $A+3I$ were invertible, left multiplication by its inverse would give $A-I=0$, a contradiction. Hence $A+3I$ is singular.

### Problem 3

Matrix $A$ becomes $B$ by elementary column operations. Determine:

1. There exists $P$ such that $PA=B$: not necessarily.
2. There exists $P$ such that $BP=A$: true, $B=AQ$, where $Q$ is a product of invertible elementary matrices; take $P=Q^{-1}$.
3. There exists $P$ such that $PB=A$: not necessarily.
4. $Ax=0$ and $Bx=0$ have the same solution set: not necessarily, since column operations change the correspondence between unknowns.

Additional counterexample: Let $A=(1\quad0)$ and $B=(0\quad1)$, related by swapping columns. Left multiplication can only scale this row, so it cannot accomplish (1) or (3). The two equations have solutions satisfying $x_1=0$ and $x_2=0$ respectively, and their solution sets differ.

### Problem 4

(1) If $A$ is an invertible symmetric matrix,
$$(A^{-1})^T=(A^T)^{-1}=A^{-1},$$
then $A^{-1}$ is symmetric.

(2) If square matrix $A$ of order $n$ is singular, a nonzero column vector $x$ exists such that $Ax=0$. Take $B=(x\ x\ \cdots\ x)$; then $B\ne0$ and $AB=0$.

(3) Let $A$ be invertible and upper triangular. Starting from the last row of augmented matrix $[A\mid I]$, normalize the pivot to 1 and eliminate all entries above it. Repeat upward until the left block is the identity. These operations change only the diagonal entries and entries above the diagonal of the identity on the right. Hence $A^{-1}$ is also upper triangular. The lower triangular case is analogous (from the first row downward).

The block inverse in the original marginal note can further be written as
$$\begin{pmatrix}A&C\\0&B\end{pmatrix}^{-1}=\begin{pmatrix}A^{-1}&-A^{-1}CB^{-1}\\0&B^{-1}\end{pmatrix}.$$

### Problem 5

Use two methods to find
$$A=\begin{pmatrix}1&1&1&1\\1&-1&1&-1\\1&1&-1&-1\\1&-1&-1&1\end{pmatrix}$$
its inverse.

(1) Ordinary elementary operations. For $[A\mid I]$, subtract row 1 from each of rows 2, 3, and 4, and divide them respectively by $-2$:
$$
\left(\begin{array}{rrrr|rrrr}
1&1&1&1&1&0&0&0\\0&1&0&1&1/2&-1/2&0&0\\
0&0&1&1&1/2&0&-1/2&0\\0&1&1&0&1/2&0&0&-1/2
\end{array}\right).
$$
Subtract rows 2 and 3 from row 4, then divide by $-2$ to obtain row 4:
$$ (0,0,0,1\mid 1/4,-1/4,-1/4,1/4). $$
Eliminate the fourth-column entries of rows 2 and 3. Use rows 2, 3, and 4 to eliminate the off-diagonal entries of the first row, obtaining
$$
A^{-1}=\frac14\begin{pmatrix}1&1&1&1\\1&-1&1&-1\\1&1&-1&-1\\1&-1&-1&1\end{pmatrix}=\frac14A.
$$

(2) Block elementary operations. Take $B=\begin{pmatrix}1&1\\1&-1\end{pmatrix}$; then $B^{-1}=\frac12B$ and $(-B)^{-1}=-\frac12B$. Write $A$ as
$$A=\begin{pmatrix}B&B\\B&-B\end{pmatrix}.$$
For the augmented block matrix, subtract the first block row from the second, then left-multiply by the inverse of each relevant diagonal block and eliminate the upper-right block, obtaining
$$A^{-1}=\frac12\begin{pmatrix}B^{-1}&B^{-1}\\B^{-1}&-B^{-1}\end{pmatrix}=\frac14A.$$
