# HW9

[Language / 语言选择](../../../README.md) · [English](../../../en/Homework/Complete-Homework/HW9.md)

## 4.2 行列式的性质

### 第 2 题

三阶矩阵 $A$ 满足 $\det A=-1$，则
$$
\det(\tfrac12 A)=-\tfrac18,\quad\det(-A)=1,\quad
\det(A^2)=1,\quad\det(A^{-1})=-1.
$$
分别使用 $\det(kA)=k^n\det A$、乘法性质及逆矩阵性质。

### 第 4 题

对下列矩阵进行行消元（不缩放行）：
$$
A=\begin{pmatrix}1&2&-2&0\\2&3&-4&1\\-1&-2&0&2\\0&2&5&3\end{pmatrix}
\longrightarrow
\begin{pmatrix}1&2&-2&0\\0&-1&0&1\\0&0&-2&2\\0&0&0&10\end{pmatrix}.
$$
故 $\det A=1(-1)(-2)10=20$。

$$
B=\begin{pmatrix}2&-1&0&0\\-1&2&-1&0\\0&-1&2&-1\\0&0&-1&-2\end{pmatrix}
\longrightarrow
\begin{pmatrix}2&-1&0&0\\0&3/2&-1&0\\0&0&4/3&-1\\0&0&0&-11/4\end{pmatrix}.
$$
主元乘积为 $-11$。交换原矩阵第三、四行得到 $C$，再次消元主元为 $2,3/2,-1,-11/3$，故 $\det C=11$。

注意：四阶行列式一般有 $4!=24$ 项，不能把三阶的对角线记忆法直接推广。

### 第 7 题

(a) $A=(1,4,2)^T(2,-1,2)$ 是秩一矩阵，$\det A=0$。

(b) $U=\begin{pmatrix}4&4&8&8\\0&1&2&2\\0&0&2&6\\0&0&0&2\end{pmatrix}$，故 $\det U=16$。

(c) $\det U^T=16$；(d) $\det U^{-1}=1/16$。

(e) $M$ 是 $U$ 逆序排列各行的矩阵。反序置换等于两次行交换，符号为 $+1$，所以 $\det M=16$。

### 第 12 题：Vandermonde 行列式

$$
\begin{vmatrix}1&a&a^2\\1&b&b^2\\1&c&c^2\end{vmatrix}
=\begin{vmatrix}1&a&a^2\\0&b-a&b^2-a^2\\0&c-a&c^2-a^2\end{vmatrix}.
$$
提取后两行公因子：
$$
(b-a)(c-a)\begin{vmatrix}1&a&a^2\\0&1&b+a\\0&1&c+a\end{vmatrix}
=(b-a)(c-a)(c-b).
$$
此方法也适用于有相等参数时，不需除以 $b-a$。

### 第 25 题

$$
A=\begin{pmatrix}3&3&4\\6&8&7\\-3&5&-9\end{pmatrix}
=\begin{pmatrix}1&0&0\\2&1&0\\-1&4&1\end{pmatrix}
\begin{pmatrix}3&3&4\\0&2&-1\\0&0&-1\end{pmatrix}=LU.
$$
$\det L=1$，$\det U=-6$，$\det A=-6$，
$\det(U^{-1}L^{-1})=-1/6$，$\det(U^{-1}L^{-1}A)=1$。

### 第 35 题

四阶矩阵 $M$ 的每行均为 $(a,b,c,d)$。求 $\det(I+M)$。

将第一行从其余三行减去，然后把其余三列都加到第一列，得到
$$
\begin{pmatrix}1+a&b&c&d\\a&1+b&c&d\\a&b&1+c&d\\a&b&c&1+d\end{pmatrix}
\longrightarrow
\begin{pmatrix}1+a&b&c&d\\-1&1&0&0\\-1&0&1&0\\-1&0&0&1\end{pmatrix}
\longrightarrow
\begin{pmatrix}1+a+b+c+d&b&c&d\\0&1&0&0\\0&0&1&0\\0&0&0&1\end{pmatrix}.
$$
故 $\det(I+M)=1+a+b+c+d$。特别地四参数均为 1 时为 5。原稿最后一步的行列转换显示有误，以上保留其行减法与列加法思路并修正。

## 4.3 行列式展开

### 第 1 题

$$
A=\begin{pmatrix}0&1&0&0\\1&0&1&0\\0&1&0&1\\0&0&1&0\end{pmatrix},\quad
B=\begin{pmatrix}0&0&1&2\\0&3&4&5\\6&7&8&9\\0&0&0&1\end{pmatrix}.
$$
按排列公式，每个矩阵仅有一个非零项。$A$ 取 $a_{12}a_{21}a_{34}a_{43}$，两次交换故 $\det A=1$。$B$ 取 $b_{13}b_{22}b_{31}b_{44}$，一次交换故 $\det B=-18$。

### 第 4 题

(a) $a_{ij}=\min(i,j)$，四阶矩阵为
$$
A=\begin{pmatrix}1&1&1&1\\1&2&2&2\\1&2&3&3\\1&2&3&4\end{pmatrix}
=\begin{pmatrix}1&0&0&0\\1&1&0&0\\1&1&1&0\\1&1&1&1\end{pmatrix}
\begin{pmatrix}1&1&1&1\\0&1&1&1\\0&0&1&1\\0&0&0&1\end{pmatrix}.
$$
四个主元均为 1，$\det A=1$。（若 $U=E_3E_2E_1A$，则 $L=E_1^{-1}E_2^{-1}E_3^{-1}$。）

(b) 若 $a_{ij}=\min(n_i,n_j)$，$(n_1,n_2,n_3,n_4)=(2,6,8,10)$，
$$
\begin{pmatrix}2&2&2&2\\2&6&6&6\\2&6&8&8\\2&6&8&10\end{pmatrix}
\longrightarrow
\begin{pmatrix}2&2&2&2\\0&4&4&4\\0&0&2&2\\0&0&0&2\end{pmatrix}.
$$
行列式为 32。一般对于 $n_1\le n_2\le n_3\le n_4$，自底向上每行减去前一行，故行列式是 $n_1(n_2-n_1)(n_3-n_2)(n_4-n_3)$。

### 第 8 题

$A_n$ 对角线为 0、其余元素均为 1。$\det A_2=-1,\det A_3=2,\det A_4=-3$。

原稿按第一行余子式展开，记 $d_n=\det A_n$，用交换行和列使每个非零余子式的带符号值一致，得到
$$
d_n=-(n-1)(d_{n-1}+d_{n-2}),\qquad d_n=(-1)^{n-1}(n-1).
$$
另一种直接验证：$A_n=\mathbf1\mathbf1^T-I$，在 $\mathbf1$ 方向特征值 $n-1$，在其正交补上特征值 $-1$，因此行列式为上述乘积。

### 第 11 题

$A$ 为 $m\times n$，$B$ 为 $n\times m$。证明
$$
\det\begin{pmatrix}0&A\\-B&I\end{pmatrix}=\det(AB).
$$
右乘行列式为 1 的分块初等矩阵：
$$
\begin{pmatrix}0&A\\-B&I\end{pmatrix}\begin{pmatrix}I&0\\B&I\end{pmatrix}
=\begin{pmatrix}AB&A\\0&I\end{pmatrix}.
$$
两边取行列式即得。原稿例：
- $m<n$，$A=(1,2), B=(2,1)^T$，$\det(AB)=4=\det\begin{pmatrix}0&1&2\\-2&1&0\\-1&0&1\end{pmatrix}$。
- $m>n$，$A=(1,2)^T,B=(1,2)$，$\det(AB)=0=\det\begin{pmatrix}0&0&1\\0&0&2\\-1&-2&1\end{pmatrix}$。

后者因为 $\operatorname{rank}(AB)\le n<m$，一定奇异。

### 第 17 题

$$
A=\begin{pmatrix}1&0&0&1\\0&1&1&1\\1&1&0&1\\1&0&0&1\end{pmatrix},\quad
B=\begin{pmatrix}1&0&0&2\\0&3&4&5\\5&4&0&3\\2&0&0&1\end{pmatrix}.
$$
两种非零项选取是 $(1,3,2,4)$（奇排列）与 $(4,3,2,1)$（偶排列），所以
$\det A=1-1=0$，$\det B=2\cdot4\cdot4\cdot2-1\cdot4\cdot4\cdot1=48$。

### 第 27 题

$A_n$ 为对角线 2、相邻上下对角线 $-1$ 的二阶差分矩阵，$B_n$ 仅把 $a_{11}$ 换成 1。利用第一行的线性性：
$$
\det B_n=\det A_n-\det A_{n-1}=(n+1)-n=1.
$$

### 第 36 题：Schur 补

$$
\begin{pmatrix}I&0\\-CA^{-1}&I\end{pmatrix}
\begin{pmatrix}A&B\\C&D\end{pmatrix}
=\begin{pmatrix}A&B\\0&D-CA^{-1}B\end{pmatrix}.
$$
若 $A$ 可逆，左乘矩阵行列式为 1，故
$$
\det\begin{pmatrix}A&B\\C&D\end{pmatrix}=\det A\det(D-CA^{-1}B).
$$
如果各块同阶且 $AC=CA$，则 $ACA^{-1}=C$，于是
$$
\det A \det(D-CA^{-1}B)=\det(AD-CB).
$$
补充：若 $A$ 不可逆但仍与 $C$ 交换，用 $A+\varepsilon I$ 代替 $A$，再由连续性令 $\varepsilon\to0$，结论仍成立。

## 补充题

### 第 1 题：实上三角正交矩阵

设实上三角矩阵 $Q$ 正交，则 $Q^{-1}=Q^T$。上三角可逆矩阵的逆仍上三角，所以 $Q^T$ 既上三角又下三角，只能为对角矩阵。又 $Q^TQ=I$，故每个对角元素 $q_{ii}^2=1$，即 $q_{ii}=\pm1$。

### 第 2 题：Gram–Schmidt 与 QR

在 $\mathbb R^4$ 中给定基 $\alpha_1=(1,1,0,0)^T,\alpha_2=(1,0,1,0)^T,\alpha_3=(-1,0,0,1)^T,\alpha_4=(1,-1,-1,1)^T$。

逐次去除前面正交向量方向上的投影，再单位化：
$$
u_k=\alpha_k-\sum_{i<k}(q_i^T\alpha_k)q_i,\qquad q_k=\frac{u_k}{\|u_k\|}.
$$
得到
$$
q_1=\frac{(1,1,0,0)^T}{\sqrt2},\quad
q_2=\frac{(1,-1,2,0)^T}{\sqrt6},\quad
q_3=\frac{(-1,1,1,3)^T}{2\sqrt3},\quad
q_4=\frac{(1,-1,-1,1)^T}{2}.
$$
将给定基按列组成
$$
A=\begin{pmatrix}1&1&-1&1\\1&0&0&-1\\0&1&0&-1\\0&0&1&1\end{pmatrix}=QR,
$$
$$
Q=(q_1,q_2,q_3,q_4),\qquad
R=Q^TA=\begin{pmatrix}
\sqrt2&\sqrt2/2&-\sqrt2/2&0\\
0&\sqrt6/2&-\sqrt6/6&0\\
0&0&2/\sqrt3&0\\0&0&0&2
\end{pmatrix}.
$$

### 第 3 题：可逆实方阵的 QR 分解及唯一性

**存在性：** 设 $A=(\alpha_1,\ldots,\alpha_n)$。因为列向量线性无关，逐次施密特正交化后各 $u_k\ne0$，可由第 2 题方法获得 $Q=(q_1,\ldots,q_n)$，满足 $Q^TQ=I$。
$$
\alpha_k=\sum_{i=1}^k q_i r_{ik},\quad r_{ik}=q_i^T\alpha_k,\quad r_{kk}=\|u_k\|>0.
$$
因此 $R=Q^TA$ 是正对角元的上三角阵，且 $A=QR$。

**唯一性：** 若 $A=Q_1R_1=Q_2R_2$，则 $Q_2^TQ_1=R_2R_1^{-1}$。左边为正交矩阵，右边为上三角矩阵。由第 1 题，这个矩阵为对角矩阵且对角元为 $\pm1$；又 $R_1,R_2$ 对角元为正，故只能是 $I$。所以 $Q_1=Q_2,R_1=R_2$。

### 第 4 题：六维解空间的标准正交基

求 $x_1-x_2+x_3-x_4+x_5-x_6=0$ 的解空间的一组标准正交基。

取一般基 $(1,1,0,0,0,0)^T,(-1,0,1,0,0,0)^T,(1,0,0,1,0,0)^T,(-1,0,0,0,1,0)^T,(1,0,0,0,0,1)^T$，分别对应五个自由变量。按第 2 题公式 Gram–Schmidt 后，有
$$
\begin{aligned}
q_1&=(1,1,0,0,0,0)^T/\sqrt2,\\
q_2&=(-1,1,2,0,0,0)^T/\sqrt6,\\
q_3&=(1,-1,1,3,0,0)^T/\sqrt{12},\\
q_4&=(-1,1,-1,1,4,0)^T/\sqrt{20},\\
q_5&=(1,-1,1,-1,1,5)^T/\sqrt{30}.
\end{aligned}
$$
原稿第二个初始基向量首分量写为 1，不满足方程，已改为 -1（后续正交化结果与此修正一致）。原稿第四个初始基向量采用相反符号 $ (1,0,0,0,-1,0)^T$，相应 $q_4$ 可整体取负，其余不变。五个单位向量互相正交，且满足原方程，构成所求基。

### 第 5 题：完整 QR 与四个基本子空间

$A$ 为满列秩 $m\times n$ 矩阵，MATLAB 的 `[Q,R]=qr(A)` 给出完整 QR：
$$
A=\underbrace{(Q_1\ Q_2)}_{m\times m}\begin{pmatrix}R_1\\0\end{pmatrix}=Q_1R_1,
$$
其中 $Q_1$ 为 $m\times n$，$Q_2$ 为 $m\times(m-n)$，$R_1$ 为可逆 $n\times n$ 上三角阵。

(a) $Q_1$ 的列是一组 $C(A)$（列空间）的标准正交基。

(b) $Q_1^TQ_2=0$，所以 $A^TQ_2=R_1^TQ_1^TQ_2=0$。$Q_2$ 有 $m-n$ 个标准正交列，恰好是左零空间 $N(A^T)$ 的标准正交基。
