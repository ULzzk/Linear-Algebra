# HW5

[Language / 语言选择](../../../README.md) · [English](../../../en/Homework/Complete-Homework/HW5.md)

## 2.3 线性无关、基与维数

### 第 2 题

给定六个列向量
$$
\begin{aligned}
v_1&=(1,-1,0,0)^T,&v_2&=(1,0,-1,0)^T,&v_3&=(1,0,0,-1)^T,\\
v_4&=(0,1,-1,0)^T,&v_5&=(0,1,0,-1)^T,&v_6&=(0,0,1,-1)^T.
\end{aligned}
$$
因为 $v_4=v_2-v_1,v_5=v_3-v_1,v_6=v_3-v_2$，最多有三个线性无关的向量。对前三个列向量构成的矩阵消元：
$$
\begin{pmatrix}1&1&1\\-1&0&0\\0&-1&0\\0&0&-1\end{pmatrix}
\longrightarrow\begin{pmatrix}1&1&1\\0&1&1\\0&-1&0\\0&0&-1\end{pmatrix}
\longrightarrow\begin{pmatrix}1&1&1\\0&1&1\\0&0&1\\0&0&0\end{pmatrix}.
$$
秩为 3，因此 $v_1,v_2,v_3$ 线性无关，张成空间维数为 3。

### 第 8 题

若 $w_1,w_2,w_3$ 线性无关，证明 $v_1=w_2+w_3,v_2=w_1+w_3,v_3=w_1+w_2$ 线性无关。

设 $c_1v_1+c_2v_2+c_3v_3=0$，则
$$(c_2+c_3)w_1+(c_1+c_3)w_2+(c_1+c_2)w_3=0.$$
由 $w_i$ 线性无关可得 $c_2+c_3=c_1+c_3=c_1+c_2=0$，在实数域上只有 $c_1=c_2=c_3=0$，故结论成立。

### 第 13 题

$$A=\begin{pmatrix}1&1&0\\1&3&1\\3&1&-1\end{pmatrix},\quad U=\begin{pmatrix}1&1&0\\0&2&1\\0&0&0\end{pmatrix}.$$
经过 $R_2-R_1,R_3-3R_1,R_3+R_2$，将 $A$ 化为 $U$。两者秩为 2。
$$\dim C(A)=\dim C(U)=\dim\operatorname{Row}(A)=\dim\operatorname{Row}(U)=2.$$
两者的行空间相同；初等行变换不保证列空间保持原样。

### 第 20 题

求各个子空间的基。

（a）四个分量均相等的向量：$\{(1,1,1,1)^T\}$；任意向量都是这一列向量的标量倍数。

（b）四个分量之和为零：约束方程 $x_1+x_2+x_3+x_4=0$，维数 $4-1=3$，一组基为
$$\{(-1,1,0,0)^T,(-1,0,1,0)^T,(-1,0,0,1)^T\}.$$

（c）同时垂直于 $(1,1,0,0)$ 与 $(1,0,1,1)$：
$$\begin{pmatrix}1&1&0&0\\1&0&1&1\end{pmatrix}x=0
\longrightarrow\begin{pmatrix}1&1&0&0\\0&-1&1&1\end{pmatrix}x=0.$$
一组基为 $\{(-1,1,1,0)^T,(-1,1,0,1)^T\}$。

（d）$U=\begin{pmatrix}1&0&1&0&1\\0&1&0&1&0\end{pmatrix}$。
列空间的一组基为 $\{(1,0)^T,(0,1)^T\}$；零空间的一组基为
$$\{(-1,0,1,0,0)^T,(0,-1,0,1,0)^T,(-1,0,0,0,1)^T\}.$$

### 第 33 题

若 $\dim V=k$：

（a）任意 $k$ 个线性无关向量构成基。反证：若不能张成 $V$，则存在 $v\in V$ 不在它们的张成空间，与这 $k$ 个向量共同构成 $k+1$ 个线性无关向量，矛盾。

（b）任意 $k$ 个张成 $V$ 的向量构成基。反证：若它们线性相关，则可以删除其中一个而不改变张成空间，导致少于 $k$ 个向量就能张成 $k$ 维空间，矛盾。

因此，当向量数恰等于空间的维数时，线性无关与张成空间这两个基的条件互相蕴含。

### 第 37 题

令 $E_{ij}$ 为 $3\times3$ 矩阵单位（第 $(i,j)$ 元素为 1，其余为 0）。各子空间的一组基为：

（a）对角矩阵：$\{E_{11},E_{22},E_{33}\}$。

（b）对称矩阵：$\{E_{11},E_{12}+E_{21},E_{13}+E_{31},E_{22},E_{23}+E_{32},E_{33}\}$。

（c）反对称矩阵：$\{E_{21}-E_{12},E_{31}-E_{13},E_{32}-E_{23}\}$。

## 2.4 四个基本子空间

### 第 3 题

$$A=\begin{pmatrix}1&2&0&1\\0&1&1&0\\1&2&0&1\end{pmatrix},\quad U=\begin{pmatrix}1&2&0&1\\0&1&1&0\\0&0&0&0\end{pmatrix}.$$
$U$ 由 $A$ 行消元而得；两者秩均为 2。

1. 行空间相同，维数为 2。基为 $\{(1,2,0,1),(0,1,1,0)\}$。
2. 零空间相同，维数为 $4-2=2$。令 $(x_3,x_4)=(1,0)$ 及 $(0,1)$，分别得到 $(2,-1,1,0)^T$、$(-1,0,0,1)^T$，二者为基。
3. 列空间维数均为 2，但基不同：$C(A)$ 的基为 $\{(1,0,1)^T,(2,1,2)^T\}$；$C(U)$ 的基为 $\{(1,0,0)^T,(2,1,0)^T\}$。
4. 左零空间维数均为 $3-2=1$。
   $$A^T=\begin{pmatrix}1&0&1\\2&1&2\\0&1&0\\1&0&1\end{pmatrix}\longrightarrow\begin{pmatrix}1&0&1\\0&1&0\\0&0&0\\0&0&0\end{pmatrix},$$
   因此 $N(A^T)$ 的基为 $\{(1,0,-1)^T\}$。
   $$U^T=\begin{pmatrix}1&0&0\\2&1&0\\0&1&0\\1&0&0\end{pmatrix}\longrightarrow\begin{pmatrix}1&0&0\\0&1&0\\0&0&0\\0&0&0\end{pmatrix},$$
   故 $N(U^T)$ 的基为 $\{(0,0,1)^T\}$。

### 第 14 题

求下列矩阵存在的左逆或右逆。

（1）$A=\begin{pmatrix}1&1&0\\0&1&1\end{pmatrix}$，秩为 2，行满秩，存在右逆但无左逆。利用列消元：
$$A\begin{pmatrix}1&-1&1\\0&1&-1\\0&0&1\end{pmatrix}=\begin{pmatrix}1&0&0\\0&1&0\end{pmatrix}.$$
再乘 $\begin{pmatrix}1&0\\0&1\\0&0\end{pmatrix}$ 得 $I_2$，故一个右逆为
$$A_R=\begin{pmatrix}1&-1\\0&1\\0&0\end{pmatrix}.$$

（2）$M=\begin{pmatrix}1&0\\1&1\\0&1\end{pmatrix}$，列满秩，存在左逆但不存在右逆。直接得到
$$M_L=\begin{pmatrix}1&0&0\\-1&1&0\end{pmatrix},\quad M_LM=I_2.$$

（3）$T=\begin{pmatrix}a&b\\0&a\end{pmatrix}$。当 $a=0$ 时秩小于 2，没有左逆也没有右逆；$a\ne0$ 时左右逆均存在，且相同。将增广矩阵的两行分别除以 $a$，再消去第一行第二列，得
$$T^{-1}=\begin{pmatrix}1/a&-b/a^2\\0&1/a\end{pmatrix}.$$

### 第 19 题

若 $A$ 和 $B$ 具有相同的四个基本子空间，是否一定有 $A=cB$？否。反例：
$$A=I_2,\quad B=\begin{pmatrix}1&0\\0&2\end{pmatrix}.$$
两者的行空间和列空间都为 $\mathbb R^2$，零空间和左零空间都为 $\{0\}$，但不成比例。

### 第 27 题

$A$ 为 $m\times n$ 矩阵，秩为 $r$。假设存在某些 $b$ 使 $Ax=b$ 无解。

（a）$\operatorname{rank}(A)<\operatorname{rank}([A\mid b])\le m$，所以 $r<m$；另外 $r\le n$。

（b）$A^Ty=0$ 的解空间为 $A$ 的左零空间，其维数 $m-r>0$，故一定存在非零解。

### 第 33 题：左零空间

$$[A\mid b]=\left(\begin{array}{rrr|r}1&2&3&b_1\\4&5&6&b_2\\7&8&9&b_3\end{array}\right)\longrightarrow
\left(\begin{array}{rrr|r}1&2&3&b_1\\0&-3&-6&b_2-4b_1\\0&0&0&b_3-2b_2+b_1\end{array}\right).$$
原矩阵第 3 行减去第 2 行的两倍，再加第 1 行，得到零行，即 $R_3-2R_2+R_1=0$。
秩为 2。由 $A^Ty=0\Leftrightarrow y^TA=0$，得到
$$N(A^T)=\{k(1,-2,1)^T:k\in\mathbb R\}.$$
对 $Ax=0$，令 $x_3=1$，得 $x_2=-2,x_1=1$，因此
$$N(A)=\{k(1,-2,1)^T:k\in\mathbb R\}.$$
本例左右零空间碰巧相同。非齐次系统有解的条件是 $b_3-2b_2+b_1=0$。

### 第 38 题

若 $AB=0$，$B$ 的列向量属于 $A$ 的零空间。若这些列向量属于 $\mathbb R^n$，则
$$C(B)\subseteq N(A)\Rightarrow \dim C(B)\le\dim N(A)=n-\operatorname{rank}(A).$$
故 $\operatorname{rank}(A)+\operatorname{rank}(B)\le n$。

## 补充题

### 第 1 题

设
$$
W_1=\{(x,y,z)^T:x+2y+3z=0\},\qquad W_2=\{(x,y,z)^T:3x+2y+z=0\}.
$$

（a）$W_1\cap W_2$ 是 $\mathbb R^3$ 的子空间。首先零向量满足两个方程。其次若 $x_1,x_2\in W_1\cap W_2$，则二者分别属于 $W_1,W_2$，所以 $x_1+x_2$ 同时属于两者。最后，对 $x\in W_1\cap W_2,k\in\mathbb R$，$kx$ 也同时属于两者。故交集对加法、数乘封闭。

（b）$W_3$ 为任意 $\mathbb R^3$ 子空间。$W_1+W_2=\{w_1+w_2:w_1\in W_1,w_2\in W_2\}$ 包含零向量，并且线性组合仍能写成 $W_1$ 中向量与 $W_2$ 中向量的和，故是子空间。由（a）的证明可知任意两个子空间的交仍为子空间，所以 $(W_1+W_2)\cap W_3$ 亦为子空间。

### ★ 第 2 题

讨论 $\lambda$ 改变时方程组的解：
$$
\begin{cases}
(2-\lambda)x_1+2x_2-2x_3=1,\\
2x_1+(5-\lambda)x_2-4x_3=2,\\
-2x_1-4x_2+(5-\lambda)x_3=-\lambda-1.
\end{cases}
$$
先做 $R_3+R_2$，交换首两行，再做 $2R_2-(2-\lambda)R_1$：
$$
\left(\begin{array}{rrr|r}2-\lambda&2&-2&1\\2&5-\lambda&-4&2\\-2&-4&5-\lambda&-\lambda-1\end{array}\right)
\longrightarrow
\left(\begin{array}{rrr|r}2&5-\lambda&-4&2\\0&(1-\lambda)(\lambda-6)&4(1-\lambda)&-2(1-\lambda)\\0&1-\lambda&1-\lambda&1-\lambda\end{array}\right).
$$

- $\lambda=1$：仅有方程 $x_1+2x_2-2x_3=1$，秩为 1，无穷多解。令自由变量 $x_2=x_3=0$ 得特解 $(1,0,0)^T$。齐次特殊解为 $(-2,1,0)^T,(2,0,1)^T$，通解
  $$x=(1,0,0)^T+c_1(-2,1,0)^T+c_2(2,0,1)^T.$$
  原稿的两个齐次特殊解存在抄算错误，此处已核正。
- $\lambda\ne1$：先将后两行除以 $1-\lambda$，交换，最后做 $R_3-(\lambda-6)R_2$，得
  $$\left(\begin{array}{rrr|r}2&5-\lambda&-4&2\\0&1&1&1\\0&0&10-\lambda&4-\lambda\end{array}\right).$$
  若 $\lambda=10$，最后一行为 $0=-6$，无解；若 $\lambda\ne10$，秩为 3，唯一解。

### ★ 第 3 题

证明 Sylvester 秩不等式（$A\in\mathbb R^{m\times n}, B\in\mathbb R^{n\times p}$），并讨论等号：
$$\operatorname{rank}A+\operatorname{rank}B-n\le\operatorname{rank}(AB).$$

原解的分块消元法：取 $P=\begin{pmatrix}I_n&0\\0&AB\end{pmatrix}$，秩为 $n+\operatorname{rank}(AB)$。依次作分块行变换、列变换、第二块列变号及交换块列：
$$
P\longrightarrow\begin{pmatrix}I_n&0\\A&AB\end{pmatrix}
\longrightarrow\begin{pmatrix}I_n&-B\\A&0\end{pmatrix}
\longrightarrow\begin{pmatrix}I_n&B\\A&0\end{pmatrix}
\longrightarrow\begin{pmatrix}B&I_n\\0&A\end{pmatrix}.
$$
这些变换不改变秩，而最后一个分块矩阵的秩至少为 $\operatorname{rank}B+\operatorname{rank}A$（分别在两个对角块选取独立行列的可逆子矩阵）。因此得到所需不等式。

**等号条件（纠正原稿的过强限制）：** 把 $A$ 限制在 $C(B)$ 上，像空间为 $C(AB)$，核为 $C(B)\cap N(A)$。由秩-零度定理，
$$\operatorname{rank}(AB)=\operatorname{rank}B-\dim(C(B)\cap N(A)).$$
故等号成立当且仅当 $N(A)\subseteq C(B)$。$A$ 列满秩或 $B$ 行满秩均是充分条件，但不是必要条件。

### 第 4 题

$$A=\begin{pmatrix}1&2&3&5\\2&4&8&12\\3&6&7&13\end{pmatrix}.$$

（a）$P$ 为任意 $3\times3$ 可逆矩阵、$Q$ 为任意 $4\times4$ 可逆矩阵，证明 $\operatorname{rank}(PAQ)=2$。
先行消元：
$$
A\longrightarrow\begin{pmatrix}1&2&3&5\\0&0&2&2\\0&0&-2&-2\end{pmatrix}
\longrightarrow\begin{pmatrix}1&2&3&5\\0&0&2&2\\0&0&0&0\end{pmatrix}.
$$
所以 $\operatorname{rank}A=2$，可逆矩阵乘法不改变秩，即得结论。

（b）求可逆 $P,Q$ 使 $PAQ=\begin{pmatrix}I_2&0\\0&0\end{pmatrix}$。
先把 $A$ 化为行最简形，
$$
P=\begin{pmatrix}1&-3&0\\0&1&0\\0&0&1\end{pmatrix}
\begin{pmatrix}1&0&0\\0&1/2&0\\0&0&1\end{pmatrix}
\begin{pmatrix}1&0&0\\0&1&0\\0&1&1\end{pmatrix}
\begin{pmatrix}1&0&0\\-2&1&0\\-3&0&1\end{pmatrix}
=\begin{pmatrix}4&-3/2&0\\-1&1/2&0\\-5&1&1\end{pmatrix}.
$$
$$PA=\begin{pmatrix}1&2&0&2\\0&0&1&1\\0&0&0&0\end{pmatrix}.$$
再进行列变换：
$$
Q=\begin{pmatrix}1&-2&0&-2\\0&1&0&0\\0&0&1&-1\\0&0&0&1\end{pmatrix}
\begin{pmatrix}1&0&0&0\\0&0&1&0\\0&1&0&0\\0&0&0&1\end{pmatrix}
=\begin{pmatrix}1&0&-2&-2\\0&0&1&0\\0&1&0&-1\\0&0&0&1\end{pmatrix}.
$$
得到 $PAQ=\begin{pmatrix}1&0&0&0\\0&1&0&0\\0&0&0&0\end{pmatrix}$。

### 第 5 题

给定列向量组
$$
A=(v_1,v_2,v_3,v_4,v_5,v_6)=
\begin{pmatrix}1&2&1&1&2&0\\-1&-2&0&3&-3&-1\\1&2&2&5&2&2\\5&10&5&5&13&9\end{pmatrix}.
$$
求一组极大线性无关组，并将其余向量表示为该组的线性组合。

（a）依次 $R_2+R_1,R_3-R_1,R_4-5R_1$，再做 $R_3-R_2,R_4-3R_3$：
$$
A\longrightarrow\begin{pmatrix}1&2&1&1&2&0\\0&0&1&4&-1&-1\\0&0&1&4&0&2\\0&0&0&0&3&9\end{pmatrix}
\longrightarrow\begin{pmatrix}1&2&1&1&2&0\\0&0&1&4&-1&-1\\0&0&0&0&1&3\\0&0&0&0&0&0\end{pmatrix}.
$$
$$\operatorname{rref}(A)=\begin{pmatrix}1&2&0&-3&0&-8\\0&0&1&4&0&2\\0&0&0&0&1&3\\0&0&0&0&0&0\end{pmatrix}.$$
秩为 3，主元列为第 1、3、5 列，故原矩阵的 $\{v_1,v_3,v_5\}$ 为一组极大线性无关组。

（b）从行最简形中直接读取相应系数：
$$v_2=2v_1,\qquad v_4=-3v_1+4v_3,\qquad v_6=-8v_1+2v_3+3v_5.$$
