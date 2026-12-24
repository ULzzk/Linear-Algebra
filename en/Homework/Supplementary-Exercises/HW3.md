# HW3 Supplementary Exercises

[Language / 语言选择](../../../README.md) · [中文](../../../zh/%E4%BD%9C%E4%B8%9A/%E8%A1%A5%E5%85%85%E9%A2%98/HW3.md)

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


## Additional results at the end of the original notes

- This section focuses on LU factorization of square matrices; rectangular matrices may also admit generalized LU factorizations.
- If $A^T=A$ and the appropriate conditions for elimination without row exchanges hold, such as positive definiteness, then $A=LDL^T$ can be obtained. Symmetry alone does not guarantee this form with scalar diagonal $D$ (e.g., $\begin{pmatrix}0&1\\1&0\end{pmatrix}$).
- The original notes discuss the existence and uniqueness of $PA=LU$ according to the number of zero pivots. More precisely, a square matrix can be given some $PA=LU$ by row pivoting, skipping zero columns if necessary. For fixed $P$ and a nonsingular matrix, requiring $L$ to be unit lower triangular makes the corresponding factorization unique. For singular matrices, uniqueness depends on the locations of zero pivots and the specific constraints, not merely their count.
- If $AB=I$, then $B$ is a right inverse of $A$; if $BA=I$, then $B$ is a left inverse. A rectangular matrix may have only a one-sided inverse; for square matrices of the same order, a one-sided inverse is a two-sided inverse.
- For a permutation matrix, $P^T=P^{-1}$.
