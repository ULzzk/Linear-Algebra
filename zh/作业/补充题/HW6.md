# HW6 补充题

[Language / 语言选择](../../../README.md) · [English](../../../en/Homework/Supplementary-Exercises/HW6.md)

### 第 1 题

已知非齐次方程组
$$\begin{cases}
x_1+x_2+x_3+x_4=-1,\\
4x_1+3x_2+5x_3-x_4=-1,\\
ax_1+x_2+3x_3+bx_4=1
\end{cases}$$
存在三个线性无关的解。求系数矩阵的秩、$a,b$ 和通解。

（a）设三个线性无关的解为 $u,v,w$。则 $v-u,w-u$ 是齐次方程的两个线性无关解，故 $\dim N(A)\ge2$，从而 $\operatorname{rank}A\le 4-2=2$。由于前两行线性无关，$\operatorname{rank} A\ge2$，所以秩恰为 2。

（b）增广矩阵变换：
$$
\left(\begin{array}{rrrr|r}1&1&1&1&-1\\4&3&5&-1&-1\\a&1&3&b&1\end{array}\right)
\xrightarrow{R_2-4R_1,\ R_3-aR_1}
\left(\begin{array}{rrrr|r}1&1&1&1&-1\\0&-1&1&-5&3\\0&1-a&3-a&b-a&1+a\end{array}\right).
$$
由方程组相容且秩为 2，第三行必须是第二行的倍数，故
$$\frac{1-a}{-1}=\frac{3-a}{1}=\frac{b-a}{-5}=\frac{1+a}{3}.$$
得 $a=2,b=-3$。令自由变量 $x_3=x_4=0$，得特解 $x_p=(2,-3,0,0)^T$。
对齐次方程，分别令 $(x_3,x_4)=(1,0),(0,1)$，可得齐次特殊解 $(-2,1,1,0)^T,(4,-5,0,1)^T$。故
$$x=(2,-3,0,0)^T+c_1(-2,1,1,0)^T+c_2(4,-5,0,1)^T.$$
原稿后两向量取自由变量时仍代入非齐次右端，须减去特解后才是齐次特殊解，已更正。

### 第 2 题

齐次方程组（1）为 $x_1+x_3=0,x_3+x_4=0$，方程组（2）的特殊解为 $(0,1,2,0)^T,(-1,-3,-3,1)^T$。

（a）令 $x_2=c_1,x_4=c_2$，则 $x_3=-c_2,x_1=c_2$，通解为
$$x=c_1(0,1,0,0)^T+c_2(1,0,-1,1)^T.$$

（b）方程组（2）通解为 $x=a(0,1,2,0)^T+b(-1,-3,-3,1)^T$。代入（1）得到
$$\begin{cases}-b+2a-3b=0,\\2a-3b+b=0,\end{cases}\quad\Longrightarrow\quad a=2b,\ a=b.$$
所以 $a=b=0$，只有零向量为公共解。

### 第 3 题

设 $\alpha,\beta,\gamma\in\mathbb R^4$，$A=\alpha\alpha^T+\beta\beta^T+\gamma\gamma^T$。

（a）令 $M=(\alpha\ \beta\ \gamma)$，为 $4\times3$ 矩阵，则
$$MM^T=\alpha\alpha^T+\beta\beta^T+\gamma\gamma^T=A.$$
因为 $r(M)\le3$，$\operatorname{rank}A=\operatorname{rank}(MM^T)=\operatorname{rank}M\le3$。
秩相等可由 $x^TMM^Tx=\|M^Tx\|^2$ 证明。

（b）若 $\alpha,\beta,\gamma$ 线性相关，则 $r(M)<3$，故 $r(A)<3$。

### ★ 第 4 题

设 $A\in\mathbb R^{m\times n}$。

（a）若 $\operatorname{rank}A=n$，则 $A^TA$ 可逆。反证：若存在 $x\ne0$ 使 $A^TAx=0$，左乘 $x^T$ 得
$$x^TA^TAx=(Ax)^T(Ax)=\|Ax\|^2=0.$$
于是 $Ax=0$，与 $A$ 列线性无关矛盾。

（b）若 $\operatorname{rank}A=m$，则 $AA^T$ 可逆。类似地，若 $AA^Tx=0$，则
$$x^TAA^Tx=\|A^Tx\|^2=0\Rightarrow A^Tx=0.$$
$A^T$ 列满秩意味着 $x=0$，故 $AA^T$ 可逆。

（c）若 $\operatorname{rank}A=r$，证明存在列满秩的 $P\in\mathbb R^{m\times r}$ 与行满秩的 $Q\in\mathbb R^{r\times n}$ 使 $A=PQ$。
从 $A$ 中选取 $r$ 个极大线性无关列 $p_1,\dots,p_r$，设 $P=(p_1,\dots,p_r)$。对任意一列 $a_j$：
$$a_j=q_{1j}p_1+\cdots+q_{rj}p_r=Pq_j,\qquad j=1,\dots,n.$$
将 $q_j=(q_{1j},\dots,q_{rj})^T$ 组成 $Q$，于是 $A=PQ$。因为 $A$ 的各行都是 $Q$ 的行的线性组合，
$$\operatorname{Row}(A)\subseteq\operatorname{Row}(Q)\quad\Rightarrow\quad r\le r(Q).$$
而 $Q$ 只有 $r$ 行，所以 $r(Q)\le r$，从而 $r(Q)=r$。这就是满秩分解。

### ★ 第 5 题

给定三平面
$$\Pi_1:x+y+z=0,\quad \Pi_2:2x-y+4z=0,\quad\Pi_3:-x+2y-z=0.$$
求将 $xy$ 平面映射至 $\Pi_1$、$yz$ 平面至 $\Pi_2$、$zx$ 平面至 $\Pi_3$ 的线性变换矩阵。

令 $A=(\alpha_1,\alpha_2,\alpha_3)$，其三列应线性无关，且
$$
\begin{aligned}
\alpha_1^T\begin{pmatrix}1&-1\\1&2\\1&-1\end{pmatrix}&=0,\\
\alpha_2^T\begin{pmatrix}1&2\\1&-1\\1&4\end{pmatrix}&=0,\\
\alpha_3^T\begin{pmatrix}2&-1\\-1&2\\4&-1\end{pmatrix}&=0.
\end{aligned}
$$
即 $\alpha_1$ 在 $\Pi_1\cap\Pi_3$ 中，$\alpha_2$ 在 $\Pi_1\cap\Pi_2$ 中，$\alpha_3$ 在 $\Pi_2\cap\Pi_3$ 中。
取 $z_1=-1,z_2=-3,z_3=-3$，分别求得
$$\alpha_1=(1,0,-1)^T,\quad\alpha_2=(5,-2,-3)^T,\quad\alpha_3=(7,2,-3)^T.$$
故一个符合要求的矩阵为
$$A=\begin{pmatrix}1&5&7\\0&-2&2\\-1&-3&-3\end{pmatrix}.$$
三列线性无关，各对列向量张成相应目标平面，因此不是仅仅映入平面，而是映满对应平面。


## 4.10 笔记：线性变换

### ★ 线性变换的判定与表示

线性变换要满足加法与数乘两条性质：
$$L(A_1+A_2)=L(A_1)+L(A_2),\qquad L(kA)=kL(A).$$
证明某个映射为线性变换，可以分别检验两式。在线性坐标空间中常写 $Y=AX$；但对于元素本身就是矩阵的向量空间，不能将所有线性变换表示成对原矩阵普通左乘。例如 $L(A)=A^T$ 满足上述两条性质，但不存在一个固定的同阶矩阵对所有 $A$ 左乘而得到转置（见全作业第 33 题）。

一般地，选择输入基 $(u_1,\dots,u_n)$ 与输出基 $(v_1,\dots,v_m)$，线性变换的矩阵表示满足
$$(L(u_1),\ldots,L(u_n))=(v_1,\ldots,v_m)S.$$
解题步骤：

1. 找到输入、输出的有序基。
2. 找到变换方程。
3. 将每个 $L(u_j)$ 写成输出基的线性组合 $L(u_j)=\sum_i s_{ij}v_i$。
4. 把系数列向量作为第 $j$ 列，组成矩阵 $S$。

### 题型一：前后基相同

**例 1：** 取 $2\times2$ 矩阵空间标准基 $e_1=E_{11},e_2=E_{12},e_3=E_{21},e_4=E_{22}$，变换为 $L(M)=M^T$。四个坐标列依次为 $(1,0,0,0)^T,(0,0,1,0)^T,(0,1,0,0)^T,(0,0,0,1)^T$，因此
$$S=\begin{pmatrix}1&0&0&0\\0&0&1&0\\0&1&0&0\\0&0&0&1\end{pmatrix}.$$
$S^2=I_4$，因为转置两次是恒等变换。

**例 2：** 取有序基
$$e_1=\begin{pmatrix}1&0\\0&0\end{pmatrix}, e_2=\begin{pmatrix}1&1\\0&0\end{pmatrix}, e_3=\begin{pmatrix}1&1\\1&0\end{pmatrix}, e_4=\begin{pmatrix}1&1\\1&1\end{pmatrix}.$$
设 $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$，$T(X)=AX$。此时一般矩阵 $\begin{pmatrix}x&y\\z&w\end{pmatrix}$ 的坐标为 $(x-y,y-z,z-w,w)^T$。各基的像及坐标：
$$
\begin{aligned}
T(e_1)&=\begin{pmatrix}a&0\\c&0\end{pmatrix},&[T(e_1)]_e&=(a,-c,c,0)^T,\\
T(e_2)&=\begin{pmatrix}a&a\\c&c\end{pmatrix},&[T(e_2)]_e&=(0,a-c,0,c)^T,\\
T(e_3)&=\begin{pmatrix}a+b&a\\c+d&c\end{pmatrix},&[T(e_3)]_e&=(b,a-c-d,d,c)^T,\\
T(e_4)&=\begin{pmatrix}a+b&a+b\\c+d&c+d\end{pmatrix},&[T(e_4)]_e&=(0,a+b-c-d,0,c+d)^T.
\end{aligned}
$$
所以变换的矩阵表示为
$$S=\begin{pmatrix}a&0&b&0\\-c&a-c&a-c-d&a+b-c-d\\c&0&d&0\\0&c&c&c+d\end{pmatrix}.$$

**例 3（原标注为 2024 春期中）：** $A=\begin{pmatrix}1&1\\0&2\end{pmatrix}$，$T(X)=XA+AX$。

（a）在标准有序基 $v_1=E_{11},v_2=E_{12},v_3=E_{21},v_4=E_{22}$ 下，
$$
\begin{aligned}
T(v_1)&=\begin{pmatrix}2&1\\0&0\end{pmatrix},&
T(v_2)&=\begin{pmatrix}0&3\\0&0\end{pmatrix},\\
T(v_3)&=\begin{pmatrix}1&0\\3&1\end{pmatrix},&
T(v_4)&=\begin{pmatrix}0&1\\0&4\end{pmatrix}.
\end{aligned}
$$
因此
$$S=\begin{pmatrix}2&0&1&0\\1&3&0&1\\0&0&3&0\\0&0&1&4\end{pmatrix}.$$

（b）求 $B$ 使 $T(B)=0$。$S$ 可逆，解 $S[B]_v=0$ 得坐标均为零，故 $B=0$。

（c）求 $C$ 使 $T(C)=\begin{pmatrix}1&2\\3&4\end{pmatrix}$。解 $S[C]_v=(1,2,3,4)^T$：
$$c_3=1,\quad c_4=3/4,\quad c_1=0,\quad c_2=5/12.$$
故 $C=\begin{pmatrix}0&5/12\\1&3/4\end{pmatrix}$。

### 题型二：前后基不同

给定 $\mathbb R^3$ 的两组基
$$u_1=(1,0,1)^T,\ u_2=(2,1,0)^T,\ u_3=(1,1,1)^T,$$
$$v_1=(1,2,-1)^T,\ v_2=(2,2,-1)^T,\ v_3=(2,-1,-1)^T.$$
定义 $T(u_i)=v_i$。

（a）求过渡矩阵 $C$ 使 $V=UC$，其中 $U,V$ 分别是两组基按列组成的矩阵。

（b）求 $T$ 关于基 $U$ 的矩阵 $A$，即 $T(U)=UA$。

（c）求 $T$ 关于基 $V$ 的矩阵 $B$，即 $T(V)=VB$。

（d）讨论 $A,B$ 的关系。

原稿只写了（a）略去，以及（b）前后基选择 $U$，其余未完成。以下是整理时补全的解答，并与 [HW7 补充题第 4 题](HW7.md) 中后来完成的原稿交叉核对：
$$C=U^{-1}V=\begin{pmatrix}-2&-3/2&3/2\\1&3/2&3/2\\1&1/2&-5/2\end{pmatrix}.$$
由 $T(U)=V=UC$，有 $A=C$。又 $T(V)=T(UC)=T(U)C=VC$，故 $B=C$。一般情况下同一变换在不同基的矩阵表示满足 $B=C^{-1}AC$，本题恰有 $A=C$，所以 $B=A=C$。若输入基取 $U$、输出基取 $V$，则变换矩阵是 $I_3$。
