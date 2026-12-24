# HW8

[Language / 语言选择](../../../README.md) · [English](../../../en/Homework/Complete-Homework/HW8.md)

## 3.3 投影与最小二乘

### 第 2 题

给定两个数据点 $(t,b)=(1,1),(2,7)$，用经过原点的直线 $b=Dt$ 拟合。令 $a=(1,2)^T,b=(1,7)^T$，则方程为 $aD=b$，最小二乘解
$$\widehat D=\frac{a^Tb}{a^Ta}=\frac{1+14}{1+4}=3.$$
最佳直线为 $b=3t$，图像经过原点和 $(1,3)$。

### 第 5 题

方程
$$A\begin{pmatrix}C\\D\end{pmatrix}=
\begin{pmatrix}1&-1\\1&0\\1&1\end{pmatrix}\begin{pmatrix}C\\D\end{pmatrix}
=\begin{pmatrix}4\\5\\9\end{pmatrix}=b$$
不相容。用直线 $b(t)=C+Dt$ 拟合三点，等价于最小化
$$(C-D-4)^2+(C-5)^2+(C+D-9)^2.$$
正规方程 $A^TA\widehat x=A^Tb$ 给出
$$\begin{pmatrix}3&0\\0&2\end{pmatrix}\widehat x=\begin{pmatrix}18\\5\end{pmatrix},\qquad \widehat C=6,\quad\widehat D=2.5.$$
最佳直线 $b(t)=6+2.5t$，列空间投影
$$p=A\widehat x=(3.5,6,8.5)^T.$$

### 第 11 题

令 $P$ 为到子空间 $S$ 的正交投影矩阵，$Q$ 为到 $S^\perp$ 的正交投影矩阵。

对任意 $x$，$(P+Q)x=Px+Qx=x$，故 $P+Q=I$。又 $PQx=P(Qx)=0$，故 $PQ=0$，同理 $QP=0$。
$$(P-Q)^2=P^2-PQ-QP+Q^2=P+Q=I.$$
因此 $P-Q$ 是自身的逆。

### 第 12 题

设 $V=\operatorname{span}\{(1,1,0,1)^T,(0,0,1,0)^T\}$。

（a）$V^\perp$ 的向量满足
$$\begin{pmatrix}1&1&0&1\\0&0&1&0\end{pmatrix}x=0,$$
所以一组基为 $\{(-1,1,0,0)^T,(-1,0,0,1)^T\}$。

（b）取 $A=\begin{pmatrix}1&0\\1&0\\0&1\\1&0\end{pmatrix}$，则
$$P=A(A^TA)^{-1}A^T=\frac13\begin{pmatrix}1&1&0&1\\1&1&0&1\\0&0&3&0\\1&1&0&1\end{pmatrix}.$$

（c）$b=(0,1,0,-1)^T\in V^\perp$，故距离 $b$ 最近的 $V$ 中向量是 $p=Pb=0$。

### 第 15 题

令 $P$ 为到某直线 $L$ 的正交投影，$H=I-2P$ 为反射矩阵。
将任意向量分解为 $v=v_p+v_\perp$（$v_p=Pv,v_\perp=(I-P)v$），则
$$Hv=-v_p+v_\perp.$$
几何上反射轴为 $L^\perp$，沿 $L$ 的分量反号，垂直 $L$ 的分量保持不变。原稿图画出了投影分量、垂直分量及反射向量，反射两次回到原向量。
代数上
$$H^2=(I-2P)^2=I-4P+4P^2=I.$$

### 第 21 题

直线 $L_1$ 为 $x_1a_1$，$L_2$ 为 $b+x_2a_2$。求两条直线上距离最近的点，即最小化 $\|x_1a_1-x_2a_2-b\|$。
最短连接向量垂直于两方向，
$$
\begin{pmatrix}a_1^T\\a_2^T\end{pmatrix}(x_1a_1-x_2a_2-b)=0.
$$
即
$$
\begin{pmatrix}a_1^Ta_1&-a_1^Ta_2\\a_2^Ta_1&-a_2^Ta_2\end{pmatrix}
\begin{pmatrix}x_1\\x_2\end{pmatrix}=
\begin{pmatrix}a_1^Tb\\a_2^Tb\end{pmatrix}.
$$
给定 $a_1=(1,1,0)^T,a_2=(0,1,0)^T,b=(2,1,4)^T$，得
$$\begin{pmatrix}2&-1\\1&-1\end{pmatrix}\begin{pmatrix}x_1\\x_2\end{pmatrix}=\begin{pmatrix}3\\1\end{pmatrix}.$$
故 $x_1=2,x_2=1$；最近点分别为 $(2,2,0)$ 与 $(2,2,4)$，距离为 4。

### 第 36 题

题目要求用三次多项式 $b=C+Dt+Et^2+Ft^3$ 精确拟合前题同一组四个点，并求投影 $p$ 与误差 $e$。原稿此处未附前题数据，未列具体数值方程。一般方程为
$$
\begin{pmatrix}
1&t_1&t_1^2&t_1^3\\1&t_2&t_2^2&t_2^3\\1&t_3&t_3^2&t_3^3\\1&t_4&t_4^2&t_4^3
\end{pmatrix}
\begin{pmatrix}C\\D\\E\\F\end{pmatrix}=\begin{pmatrix}b_1\\b_2\\b_3\\b_4\end{pmatrix}.
$$
由四个时间点互异可知 Vandermonde 矩阵可逆，$b$ 属于 $C(A)$，所以如原笔记所述 $p=b,e=0$。

## 3.4 最小二乘近似

### 第 1 题

拟合 $y=C+Dt$，数据为 $(-2,-4),(-1,-3),(1,-1),(2,0)$。

（a）四个方程为
$$
\begin{cases}C-2D=-4\\C-D=-3\\C+D=-1\\C+2D=0.\end{cases}
$$
系数矩阵
$$A=\begin{pmatrix}1&-2\\1&-1\\1&1\\1&2\end{pmatrix}$$
的两列内积 $-2-1+1+2=0$，正交。

（b）由 $A^TA\widehat x=A^Tb$ 得 $\widehat x=(-2,1)^T$，最佳直线 $y=t-2$，斜率为1、纵截距为 $-2$。误差平方和为
$$E^2=\sum_i(y_i-C-Dt_i)^2=0.$$

（c）零误差意味着右端 $(-4,-3,-1,0)^T$ 属于 $A$ 的列空间，原方程精确有解。

### 第 5 题

若 $u$ 是单位向量，证明 Householder 反射矩阵 $Q=I-2uu^T$ 对称且正交。
$$Q^T=(I-2uu^T)^T=Q,$$
$$Q^TQ=I-4uu^T+4u(u^Tu)u^T=I.$$
给定 $u=\frac12(1,1,-1,-1)^T$，
$$Q=\frac12\begin{pmatrix}1&-1&1&1\\-1&1&1&1\\1&1&1&-1\\1&1&-1&1\end{pmatrix}.$$

### 第 11 题

证明上三角正交矩阵必为对角矩阵。设 $A$ 为上三角且正交，那么 $A^T$ 为下三角，$A^{-1}$ 为上三角。由正交性 $A^T=A^{-1}$，两者必为对角矩阵，从而 $A$ 也是对角矩阵。其对角元只能为 $\pm1$。

### 第 13 题

对 $a=(0,0,1)^T,b=(0,1,1)^T,c=(1,1,1)^T$ 做 Gram–Schmidt 正交化。
首先 $q_1=a/\|a\|=(0,0,1)^T$，然后
$$q_2=\frac{b-(q_1^Tb)q_1}{\|b-(q_1^Tb)q_1\|}=(0,1,0)^T,$$
$$q_3=\frac{c-(q_1^Tc)q_1-(q_2^Tc)q_2}{\|c-(q_1^Tc)q_1-(q_2^Tc)q_2\|}=(1,0,0)^T.$$
原稿第三步应减去已经正交化的 $q_2$ 方向的投影，而非直接减去原向量 $b$ 的投影。
$$Q=\begin{pmatrix}0&0&1\\0&1&0\\1&0&0\end{pmatrix},\quad R=Q^TA=\begin{pmatrix}1&1&1\\0&1&1\\0&0&1\end{pmatrix}.$$
所以
$$A=\begin{pmatrix}0&0&1\\0&1&1\\1&1&1\end{pmatrix}=QR.$$

### 第 30 题

若 $A=QR$，则 $A^TA=R^TQ^TQR=R^TR$（下三角乘以上三角）；$A$ 的 Gram–Schmidt 对应于 $A^TA$ 的消元。

$$A=\begin{pmatrix}1&0&0\\-1&1&0\\0&-1&1\\0&0&-1\end{pmatrix},\quad A^TA=\begin{pmatrix}2&-1&0\\-1&2&-1\\0&-1&2\end{pmatrix}.$$
对 $A$ 的三列逐项正交化并归一化：
$$q_1=\frac1{\sqrt2}(1,-1,0,0)^T,\quad q_2=\frac1{\sqrt6}(1,1,-2,0)^T,\quad q_3=\frac1{2\sqrt3}(1,1,1,-3)^T.$$
$$Q=(q_1,q_2,q_3),\quad R=Q^TA=\begin{pmatrix}\sqrt2&-1/\sqrt2&0\\0&\sqrt6/2&-2/\sqrt6\\0&0&2/\sqrt3\end{pmatrix}.$$
计算得到 $R^TR=A^TA$。$A^TA$ 高斯消元的主元为 $2,3/2,4/3$，消元乘数为 $-1/2,-2/3$。注意 $R$ 对角元的平方正是消元主元。

### 第 32 题

（a）$\mathbb R^4$ 中所有满足 $x_1+x_2+x_3-x_4=0$ 的向量构成子空间 $S$。令 $x_2,x_3,x_4$ 为自由变量，一组基为
$$\{(-1,1,0,0)^T,(-1,0,1,0)^T,(1,0,0,1)^T\}.$$

（b）若 $A=(1\quad1\quad1\quad-1)$，则 $S=N(A)$，$S^\perp=C(A^T)$，基为 $\{(1,1,1,-1)^T\}$。

（c）令 $b=(1,1,1,1)^T$，$n=(1,1,1,-1)^T$。投影得到
$$b_2=\frac{n^Tb}{n^Tn}n=\frac12(1,1,1,-1)^T\in S^\perp,$$
$$b_1=b-b_2=\frac12(1,1,1,3)^T\in S.$$
于是 $b=b_1+b_2$。

## 旁注：一组互相正交的投影

若 $P_1,\dots,P_n$ 分别投影到 $\mathbb R^n$ 中一组非零、两两正交的方向（一组标准正交基的方向），则
$$P_1+\cdots+P_n=I_n.$$
更一般地，若正交投影的像空间两两正交且直和为整个空间，投影矩阵之和为恒等矩阵。若没有张成整个空间，和仅是到这些子空间之和的投影，而不一定为 $I$。
