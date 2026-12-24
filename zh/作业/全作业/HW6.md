# HW6

[Language / 语言选择](../../../README.md) · [English](../../../en/Homework/Complete-Homework/HW6.md)

## 线性变换

### 第 1 题

先将平面向量逆时针旋转 $90^\circ$，再投影至 $x$ 轴：
$$A=\begin{pmatrix}1&0\\0&0\end{pmatrix}\begin{pmatrix}0&-1\\1&0\end{pmatrix}=\begin{pmatrix}0&-1\\0&0\end{pmatrix}.$$
先投影至 $x$ 轴再至 $y$ 轴：
$$B=\begin{pmatrix}0&0\\0&1\end{pmatrix}\begin{pmatrix}1&0\\0&0\end{pmatrix}=\begin{pmatrix}0&0\\0&0\end{pmatrix}.$$
注意先执行的变换在乘积右侧。

### 第 6 题

用三阶矩阵表示下列变换。

（a）投影至 $xy$ 平面：$\operatorname{diag}(1,1,0)$。

（b）关于 $xy$ 平面反射：$\operatorname{diag}(1,1,-1)$。

（c）$xy$ 平面中旋转 $90^\circ$，保持 $z$ 坐标不变：
$$R_{xy}=\begin{pmatrix}0&-1&0\\1&0&0\\0&0&1\end{pmatrix}.$$

（d）依次在 $xy,xz,yz$ 平面按题中坐标顺序旋转 $90^\circ$：
$$
R_{yz}R_{xz}R_{xy}=
\begin{pmatrix}1&0&0\\0&0&-1\\0&1&0\end{pmatrix}
\begin{pmatrix}0&0&-1\\0&1&0\\1&0&0\end{pmatrix}
\begin{pmatrix}0&-1&0\\1&0&0\\0&0&1\end{pmatrix}
=\begin{pmatrix}0&0&-1\\0&1&0\\1&0&0\end{pmatrix}.
$$

（e）同次序均旋转 $180^\circ$：
$$\operatorname{diag}(1,-1,-1)\operatorname{diag}(-1,1,-1)\operatorname{diag}(-1,-1,1)=I_3.$$

### 第 14 题

若 $T:\mathbb R^3\to\mathbb R^3$ 为线性变换，证明 $T^2$ 也为线性变换。
$$T^2(cv+u)=T(cT(v)+T(u))=cT^2(v)+T^2(u),$$
所以 $T^2$ 对一般线性组合保持线性。

### 第 15 题

在 $2\times2$ 矩阵空间中，选取基
$$E_1=E_{11},\ E_2=E_{12},\ E_3=E_{21},\ E_4=E_{22}.$$
考虑转置变换 $T(M)=M^T$。各基向量的像分别为 $E_1,E_3,E_2,E_4$，对应坐标组成矩阵的四列，故
$$A=\begin{pmatrix}1&0&0&0\\0&0&1&0\\0&1&0&0\\0&0&0&1\end{pmatrix}.$$
转置两次回到原矩阵，即 $T^2(M)=(M^T)^T=M$，所以 $A^2=I_4$。

### ★ 第 33 题

证明不存在固定的 $2\times2$ 矩阵 $A$ 使所有 $2\times2$ 矩阵 $M$ 都满足 $AM=M^T$。

反设 $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$。取 $M=E_{11}$，则 $AM=\begin{pmatrix}a&0\\c&0\end{pmatrix}=E_{11}$，故 $a=1,c=0$。再取 $M=E_{12}$，则
$$AM=\begin{pmatrix}0&a\\0&c\end{pmatrix}\ne E_{21}=M^T,$$
矛盾。
注意：转置仍是线性变换，其矩阵表示是上一题的 $4\times4$ 矩阵，而不是对原 $2\times2$ 矩阵普通左乘。

### 第 34 题

关于转置变换 $T$：

- （a）$T^2$ 为恒等映射：正确，$(M^T)^T=M$。
- （b）核为零矩阵组成的集合：正确，$T(M)=0\Rightarrow M=0$。
- （c）所有相应大小的矩阵都在值域内：正确，任意 $M$ 取 $N=M^T$，则 $T(N)=M$。
- （d）$T(M)=-M$ 不可能：错误。例如 $M=\begin{pmatrix}0&1\\-1&0\end{pmatrix}$，它是反对称矩阵。

### ★ 第 50 题

把单位正方形 $0\le x_1,x_2\le1$ 经过 $A\in\mathbb R^{2\times2}$ 变换。
令 $e_1=(1,0)^T,e_2=(0,1)^T$，则 $Ax=x_1Ae_1+x_2Ae_2$。

（a）若 $\operatorname{rank}A=2$，像为平行四边形；秩为 1 时为线段；秩为 0 时为原点。

（b）像为非退化正方形，当且仅当 $Ae_1,Ae_2$ 垂直且等长。令 $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$，条件是
$$a^2+c^2=b^2+d^2>0,\quad ab+cd=0.$$
等价于
$$A=\begin{pmatrix}a&b\\b&-a\end{pmatrix}\quad\text{或}\quad A=\begin{pmatrix}a&b\\-b&a\end{pmatrix},\qquad a^2+b^2>0.$$

（c）像为非退化线段当且仅当 $\operatorname{rank}A=1$（列空间一维）。

（d）面积仍为 1 当且仅当
$$S=|\det(Ae_1,Ae_2)|=|ad-bc|=1,$$
即 $\det A=\pm1$。

## 补充题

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
