# HW7 补充题

[Language / 语言选择](../../../README.md) · [English](../../../en/Homework/Supplementary-Exercises/HW7.md)

### 第 1 题

$$A=\begin{pmatrix}3&6&6\\4&8&8\end{pmatrix}.$$
（a）$C(A)=\operatorname{span}\{(3,4)^T\}$，投影矩阵
$$P_C=\frac1{25}\begin{pmatrix}9&12\\12&16\end{pmatrix}.$$
（b）行空间为 $\operatorname{span}\{(1,2,2)^T\}$，投影矩阵
$$P_R=\frac19\begin{pmatrix}1&2&2\\2&4&4\\2&4&4\end{pmatrix}.$$
（c）$B=P_CAP_R=A$。$P_C$ 把 $A$ 的各列投影到其自身列空间，不改变任何列；而右乘对称矩阵 $P_R$ 将各行投影至其自身行空间，也不改变 $A$。

### 第 2 题

若 $P_i^2=P_i=P_i^T$，证明 $P_1P_2$ 是正交投影矩阵当且仅当 $P_1P_2=P_2P_1$。

必要性：若 $P_1P_2$ 为正交投影，则
$$P_1P_2=(P_1P_2)^T=P_2^TP_1^T=P_2P_1.$$

充分性：若两矩阵可交换，则
$$(P_1P_2)^T=P_2P_1=P_1P_2,$$
且
$$(P_1P_2)^2=P_1(P_2P_1)P_2=P_1^2P_2^2=P_1P_2.$$
对称且幂等，因此为正交投影矩阵。

### ★ 第 3 题

取 $2\times2$ 矩阵空间有序基
$$M_1=\begin{pmatrix}1&0\\0&0\end{pmatrix},\ M_2=\begin{pmatrix}1&1\\0&0\end{pmatrix},\
M_3=\begin{pmatrix}1&1\\1&0\end{pmatrix},\ M_4=\begin{pmatrix}1&1\\1&1\end{pmatrix}.$$
令 $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$、$T(X)=AX$。对四个基依次计算：
$$
\begin{aligned}
AM_1&=\begin{pmatrix}a&0\\c&0\end{pmatrix},&[AM_1]_M&=(a,-c,c,0)^T,\\
AM_2&=\begin{pmatrix}a&a\\c&c\end{pmatrix},&[AM_2]_M&=(0,a-c,0,c)^T,\\
AM_3&=\begin{pmatrix}a+b&a\\c+d&c\end{pmatrix},&[AM_3]_M&=(b,a-c-d,d,c)^T,\\
AM_4&=\begin{pmatrix}a+b&a+b\\c+d&c+d\end{pmatrix},&[AM_4]_M&=(0,a+b-c-d,0,c+d)^T.
\end{aligned}
$$
故矩阵表示为
$$\begin{pmatrix}a&0&b&0\\-c&a-c&a-c-d&a+b-c-d\\c&0&d&0\\0&c&c&c+d\end{pmatrix}.$$

### ★ 第 4 题

两组 $\mathbb R^3$ 基为
$$u_1=(1,0,1)^T,\ u_2=(2,1,0)^T,\ u_3=(1,1,1)^T,$$
$$v_1=(1,2,-1)^T,\ v_2=(2,2,-1)^T,\ v_3=(2,-1,-1)^T.$$
定义 $T(u_i)=v_i$。

（a）令 $U=(u_1,u_2,u_3),V=(v_1,v_2,v_3)$。求 $V=UC$ 的过渡矩阵。先求第一列：
$$
\left(\begin{array}{rrr|r}1&2&1&1\\0&1&1&2\\1&0&1&-1\end{array}\right)
\longrightarrow
\left(\begin{array}{rrr|r}1&2&1&1\\0&1&1&2\\0&-2&0&-2\end{array}\right)
\longrightarrow
\left(\begin{array}{rrr|r}1&2&1&1\\0&1&0&1\\0&0&1&1\end{array}\right),
$$
回代得到 $(-2,1,1)^T$；同理第二、三列是 $(-3/2,3/2,1/2)^T,(3/2,3/2,-5/2)^T$。
$$C=U^{-1}V=\begin{pmatrix}-2&-3/2&3/2\\1&3/2&3/2\\1&1/2&-5/2\end{pmatrix}.$$

（b）关于基 $U$ 的矩阵 $A$ 满足 $T(U)=UA=V$，所以 $A=C$。

（c）关于基 $V$ 的矩阵 $B$ 满足 $T(V)=VB$。从 $V=UC$ 得
$$VB=T(V)=T(U)C=UAC=VC^{-1}AC,$$
因此 $B=C^{-1}AC=C$。（原手稿相似变换次序写反，结果碰巧不变，此处纠正。）

（d）本例 $A=B=C$，因为变换恰好将每个 $u_i$ 映射到 $v_i$ 且 $A=C$。一般而言换基后矩阵相似，但不一定相同。
