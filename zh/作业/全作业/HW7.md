# HW7

[Language / 语言选择](../../../README.md) · [English](../../../en/Homework/Complete-Homework/HW7.md)

## 3.1 正交向量与子空间

### 第 6 题

求与 $(1,1,1)$ 及 $(1,-1,0)$ 均正交的所有向量，并构造标准正交基。
$$
\begin{pmatrix}1&1&1\\1&-1&0\end{pmatrix}x=0
\longrightarrow \begin{pmatrix}1&1&1\\0&-2&-1\end{pmatrix}x=0.
$$
取 $x_3=-2$，得 $x_1=x_2=1$，所有解为 $c(1,1,-2)^T$。原两向量本身正交，故归一化三向量可得 $\mathbb R^3$ 的一组标准正交基：
$$\left\{\frac{(1,1,1)^T}{\sqrt3},\ \frac{(1,-1,0)^T}{\sqrt2},\ \frac{(1,1,-2)^T}{\sqrt6}\right\}.$$

### 第 10 题

构造以 $(1,1,2),(1,2,3)$ 的所有线性组合为解的齐次方程。法向量满足
$$\begin{pmatrix}1&1&2\\1&2&3\end{pmatrix}n=0\longrightarrow
\begin{pmatrix}1&1&2\\0&1&1\end{pmatrix}n=0.$$
取 $n_3=-1$ 得 $n_1=n_2=1$，所以平面方程为 $x+y-z=0$。

### 第 12 题

$$A=\begin{pmatrix}1&0&2\\1&1&4\end{pmatrix}.$$
行空间的正交补为 $N(A)$。消元得
$$\begin{pmatrix}1&0&2\\0&1&2\end{pmatrix}x=0,$$
一组基为 $\{(2,2,-1)^T\}$。将 $x=(3,3,3)^T$ 分解成行空间分量和零空间分量。利用行空间基 $(1,0,2)^T,(1,1,4)^T$ 及零空间基：
$$\begin{pmatrix}1&1&2\\0&1&2\\2&4&-1\end{pmatrix}
\begin{pmatrix}c_1\\c_2\\c_3\end{pmatrix}
=\begin{pmatrix}3\\3\\3\end{pmatrix}.$$
解得 $(c_1,c_2,c_3)=(0,1,1)$，因此 $x_r=(1,1,4)^T\in C(A^T)$，$x_n=(2,2,-1)^T\in N(A)$，且 $x=x_r+x_n$。

### 第 32 题

$$A=\begin{pmatrix}1&2\\3&6\end{pmatrix},\quad B=\begin{pmatrix}1&0\\3&0\end{pmatrix}.$$
分别确定四个基本子空间的方向。对 $A$ 消元得 $\begin{pmatrix}1&2\\0&0\end{pmatrix}$，对 $A^T$ 消元得 $\begin{pmatrix}1&3\\0&0\end{pmatrix}$；$B,B^T$ 的零空间类似计算。

| 子空间 | $A$ 的基 | $B$ 的基 |
|---|---|---|
| 行空间 | $(1,2)^T$ | $(1,0)^T$ |
| 零空间 | $(2,-1)^T$ | $(0,1)^T$ |
| 列空间 | $(1,3)^T$ | $(1,3)^T$ |
| 左零空间 | $(3,-1)^T$ | $(3,-1)^T$ |

每个空间都为一维直线。原图的几何关系：输入空间为行空间与零空间的正交直和；输出空间为列空间与左零空间的正交直和。令 $x=x_r+x_n$，则 $Ax_r=b$、$Ax_n=0$，所以 $Ax=b$。对 $B$ 同理。行空间经矩阵映射到列空间，零空间映射到原点。

### 第 36 题

如果 $V,W$ 是 $\mathbb R^n$ 的 $p,q$ 维子空间，$p+q>n$ 则
$$\dim(V\cap W)=p+q-\dim(V+W)\ge p+q-n>0.$$
故它们必有非零公共向量 $v$。由于 $v^Tv>0$，两个子空间不可能正交。

### 第 49 题

解释下列说法为何错误。

（a）$(1,1,1)$ 与 $(1,1,-2)$ 正交，因此两个平面 $x+y+z=0,x+y-2z=0$ 正交。虽然法向量彼此正交，但两个平面均为 $\mathbb R^3$ 中二维子空间，$2+2>3$，存在非零交集，故不是正交子空间。（垂直的两个平面不等于两个正交子空间。）

（b）令
$$V=\operatorname{span}\{(1,1,0,0,0),(0,0,0,1,1)\},$$
$$W=\operatorname{span}\{(1,-1,0,0,0),(2,-2,3,4,-4)\}.$$
两者均二维，$\dim V^\perp=5-2=3>2=\dim W$，所以 $W\ne V^\perp$。虽然 $V,W$ 正交，但不是彼此的完整正交补。

（c）仅交于零向量的子空间必正交。反例：$V=\operatorname{span}\{(1,2)^T\}$，$W=\operatorname{span}\{(2,1)^T\}$。交为 $\{0\}$，但 $(1,2)\cdot(2,1)=4\ne0$，不正交。

## 3.2 投影

### 第 3 题

$a=(1,1,1)^T,b=(2,4,4)^T$。求直线 $\operatorname{span}\{a\}$ 上距离 $b$ 最近的点：
$$p_1=\frac{a^Tb}{a^Ta}a=\frac{10}3a.$$
以及直线 $\operatorname{span}\{b\}$ 上距离 $a$ 最近的点：
$$p_2=\frac{b^Ta}{b^Tb}b=\frac5{18}b=(5/9,10/9,10/9)^T.$$

### 第 11 题

（a）$a=(1,3)^T$，取与之正交的 $v=(-3,1)^T$。两个投影矩阵为
$$P_1=\frac{aa^T}{a^Ta}=\frac1{10}\begin{pmatrix}1&3\\3&9\end{pmatrix},\quad P_2=\frac{vv^T}{v^Tv}=\frac1{10}\begin{pmatrix}9&-3\\-3&1\end{pmatrix}.$$
（b）$P_1+P_2=I_2,P_1P_2=0$。任意二维向量在两条相互垂直直线上的投影之和就是该向量本身；先投影至其中一条再投影至另一条，结果为零。

### 第 14 题

求向两个平面 $x+y+t=0,x-t=0$ 的交线作正交投影的矩阵。
法向量 $n_1=(1,1,1)^T,n_2=(1,0,-1)^T$，交线方向
$$a=n_1\times n_2=(-1,2,-1)^T.$$
因此
$$P=\frac{aa^T}{a^Ta}=\frac16\begin{pmatrix}1&-2&1\\-2&4&-2\\1&-2&1\end{pmatrix}.$$

### 第 17 题

将 $b$ 投影至 $a$ 的方向。使用 $p=a(a^Tb)/(a^Ta),e=b-p,P=aa^T/(a^Ta)$。

（a）$b=(1,2,2)^T,a=(1,1,1)^T$，
$$p=\frac53(1,1,1)^T,\quad e=(-2/3,1/3,1/3)^T,\quad a^Te=0,$$
$$P=\frac13\begin{pmatrix}1&1&1\\1&1&1\\1&1&1\end{pmatrix}.$$

（b）$b=(1,3,1)^T,a=(-1,-3,-1)^T$，二者共线，
$$p=(1,3,1)^T,\quad e=0,\quad P=\frac1{11}\begin{pmatrix}1&3&1\\3&9&3\\1&3&1\end{pmatrix}.$$

### 第 21 题

$a_1=(-1,2,2)^T,a_2=(2,2,-1)^T$，分别求投影矩阵并计算其乘积：
$$P_1=\frac19\begin{pmatrix}1&-2&-2\\-2&4&4\\-2&4&4\end{pmatrix},\quad P_2=\frac19\begin{pmatrix}4&4&-2\\4&4&-2\\-2&-2&1\end{pmatrix}.$$
$a_1^Ta_2=0$，所以 $P_1P_2=0$。先投影至 $a_2$ 方向，再到与之正交的 $a_1$ 方向，结果为零。

### 第 24 题

$b=(1,1)^T,a_1=(1,0)^T,a_2=(1,2)^T$，
$$p_1=\frac{a_1^Tb}{a_1^Ta_1}a_1=(1,0)^T,\quad p_2=\frac{a_2^Tb}{a_2^Ta_2}a_2=(3/5,6/5)^T.$$
$$p_1+p_2=(8/5,6/5)^T\ne b.$$
原图画法：在平面上画出 $x$ 轴及 $y=2x$ 直线，分别标记投影终点 $(1,0)$、$(3/5,6/5)$，再用平行四边形法从原点画到 $(8/5,6/5)$。因为 $a_1,a_2$ 不正交，所以直接把两个投影相加不会还原 $b$。

## 补充题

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
