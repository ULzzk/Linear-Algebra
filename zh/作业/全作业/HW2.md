# HW2 · 方程组的几何意义及矩阵运算

[Language / 语言选择](../../../README.md) · [English](../../../en/Homework/Complete-Homework/HW2.md)

## 1.2 节

### 第 5 题：四维空间中的交线

三个超平面 $t=0,z=0,x+y+z+t=1$ 相交，得到 $x+y=1$。令 $y=0$ 或 $x=0$，分别得 $(1,0,0,0)$ 和 $(0,1,0,0)$。交线为

$$
(x,y,z,t)=(1-s,s,0,0),\quad s\in\mathbb R.
$$

### 第 7 题：可解与不可解的右端项

设

$$
u\begin{pmatrix}1\\2\\3\end{pmatrix}
+v\begin{pmatrix}1\\0\\1\end{pmatrix}
+w\begin{pmatrix}1\\3\\4\end{pmatrix}=b.
$$

三个列向量的第三分量均为前两个分量之和，因此可解条件为 $b_3=b_1+b_2$。例如：

- $b=(1,2,3)^T$，可取 $(u,v,w)=(1,0,0)$；
- $b=(1,0,1)^T$，可取 $(u,v,w)=(0,1,0)$；
- $b=(1,2,2)^T$ 与 $(1,3,5)^T$ 均不满足该条件，无解。

由于前两个列向量线性无关且都在平面 $b_3=b_1+b_2$ 内，实际上它们张成该平面。

### 第 8 题：不相容方程组

$$
\begin{cases}
u+v+w=2,\\
u+2v+3w=1,\\
v+2w=0.
\end{cases}
$$

行方程 $E_1-E_2+E_3$ 的左端为零，右端为 $2-1+0=1$，故无解。设末项为 $a$，做 $R_2-R_1$：

$$
\left[\begin{array}{ccc|c}1&1&1&2\\1&2&3&1\\0&1&2&a\end{array}\right]
\longrightarrow
\left[\begin{array}{ccc|c}1&1&1&2\\0&1&2&-1\\0&1&2&a\end{array}\right].
$$

因此必须取 $a=-1$；此时令 $w=0$，得 $v=-1,u=3$。一组解是 $(3,-1,0)$。

### 第 17 题：三个平面的公共交线

$$
\begin{cases}x+y+z=2,\\x+2y+z=3,\\2x+3y+2z=5.\end{cases}
$$

第三个方程是前两个方程之和，所以任何满足前两个方程的点也满足第三个方程。消元：

$$
\left[\begin{array}{ccc|c}1&1&1&2\\1&2&1&3\\2&3&2&5\end{array}\right]
\longrightarrow
\left[\begin{array}{ccc|c}1&1&1&2\\0&1&0&1\\0&0&0&0\end{array}\right].
$$

因此 $y=1,x+z=1$，例如三组解 $(1,1,0),(0,1,1),(2,1,-1)$。

### 第 18 题：移动第三个平面

将第 17 题第三行改为 $2x+3y+2z=9$。前两行相加仍为 $2x+3y+2z=5$，而 $5\ne9$，故无解。几何上第三个平面不与前两个平面的交线相交。

### 第 19 题：列向量的线性相关性

第 17 题的系数矩阵为

$$
A=\begin{pmatrix}1&1&1\\1&2&1\\2&3&2\end{pmatrix}.
$$

第三列等于第一列，因此矩阵奇异。使 $Ax=(2,3,5)^T$ 的两组系数为 $(1,1,0)^T,(0,1,1)^T$。

若右端换成 $(4,6,c)^T$，从第三行减去前两行，得到最后一行 $[0,0,0\mid c-10]$，可解当且仅当 $c=10$。

## 1.4 节

### 第 2 题：按列进行矩阵与向量的乘法

$$
\begin{pmatrix}4&1\\5&1\\6&1\end{pmatrix}\begin{pmatrix}1\\3\end{pmatrix}
=\begin{pmatrix}4\\5\\6\end{pmatrix}+3\begin{pmatrix}1\\1\\1\end{pmatrix}
=\begin{pmatrix}7\\8\\9\end{pmatrix}.
$$

$$
\begin{pmatrix}1&2&3\\4&5&6\\7&8&9\end{pmatrix}\begin{pmatrix}0\\1\\0\end{pmatrix}
=0\begin{pmatrix}1\\4\\7\end{pmatrix}+1\begin{pmatrix}2\\5\\8\end{pmatrix}+0\begin{pmatrix}3\\6\\9\end{pmatrix}
=\begin{pmatrix}2\\5\\8\end{pmatrix}.
$$

$$
\begin{pmatrix}4&3\\6&6\\8&9\end{pmatrix}\begin{pmatrix}1/2\\1/3\end{pmatrix}
=\tfrac12\begin{pmatrix}4\\6\\8\end{pmatrix}+\tfrac13\begin{pmatrix}3\\6\\9\end{pmatrix}
=\begin{pmatrix}3\\5\\7\end{pmatrix}.
$$

### 第 11 题：矩阵乘积的行解释

$$
A=\begin{pmatrix}2&1&4\\0&-1&1\end{pmatrix},\quad
B=\begin{pmatrix}1&1\\0&1\\1&0\end{pmatrix}.
$$

$AB$ 的第一行是以 $A$ 第一行的元素 $2,1,4$ 为系数，对 $B$ 的各行作线性组合：

$$
2(1,1)+(0,1)+4(1,0)=(6,3).
$$

### 第 13 题：特殊矩阵乘法例子

(a) 求二阶实矩阵使 $A^2=-I$。设 $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$，则

$$
A^2=\begin{pmatrix}a^2+bc&b(a+d)\\c(a+d)&bc+d^2\end{pmatrix}.
$$

取 $a=d=0,b=1,c=-1$，得 $A=\begin{pmatrix}0&1\\-1&0\end{pmatrix}$，平方为 $-I$。

(b) 取 $B=\begin{pmatrix}0&1\\0&0\end{pmatrix}$，则 $B\ne0$ 且 $B^2=0$。

(c) 取

$$
C=\begin{pmatrix}0&1\\1&0\end{pmatrix},\quad D=\begin{pmatrix}0&-1\\1&0\end{pmatrix}.
$$

$$
CD=\begin{pmatrix}1&0\\0&-1\end{pmatrix},\qquad
DC=\begin{pmatrix}-1&0\\0&1\end{pmatrix}.
$$

故 $CD=-DC\ne0$。

(d) 两个矩阵所有元素均非零，但乘积仍可为零，例如

$$
E=\begin{pmatrix}1&1\\1&1\end{pmatrix},\quad F=\begin{pmatrix}1&1\\-1&-1\end{pmatrix},\qquad
EF=\begin{pmatrix}0&0\\0&0\end{pmatrix}.
$$

### 第 19 题：矩阵乘法的外积表示

$$
AB=\sum_{k=1}^n A_{:,k}B_{k,:}.
$$

以 $A=\begin{pmatrix}1&2\\3&4\end{pmatrix}$，$B=\begin{pmatrix}5&6\\7&8\end{pmatrix}$ 为例：

$$
AB=\begin{pmatrix}1\\3\end{pmatrix}(5,6)+\begin{pmatrix}2\\4\end{pmatrix}(7,8)
=\begin{pmatrix}5&6\\15&18\end{pmatrix}
+\begin{pmatrix}14&16\\28&32\end{pmatrix}
=\begin{pmatrix}19&22\\43&50\end{pmatrix}.
$$

### 第 31 题：三对角矩阵的消元矩阵

$$
A=\begin{pmatrix}2&-1&0&0\\-1&2&-1&0\\0&-1&2&-1\\0&0&-1&2\end{pmatrix}.
$$

消元依次使用

$$
E_{21}=\begin{pmatrix}1&0&0&0\\1/2&1&0&0\\0&0&1&0\\0&0&0&1\end{pmatrix},\quad
E_{32}=\begin{pmatrix}1&0&0&0\\0&1&0&0\\0&2/3&1&0\\0&0&0&1\end{pmatrix},\quad
E_{43}=\begin{pmatrix}1&0&0&0\\0&1&0&0\\0&0&1&0\\0&0&3/4&1\end{pmatrix}.
$$

对应的各步结果为

$$
E_{21}A=\begin{pmatrix}2&-1&0&0\\0&3/2&-1&0\\0&-1&2&-1\\0&0&-1&2\end{pmatrix},
$$

$$
E_{32}E_{21}A=\begin{pmatrix}2&-1&0&0\\0&3/2&-1&0\\0&0&4/3&-1\\0&0&-1&2\end{pmatrix},
$$

$$
E_{43}E_{32}E_{21}A=\begin{pmatrix}2&-1&0&0\\0&3/2&-1&0\\0&0&4/3&-1\\0&0&0&5/4\end{pmatrix}.
$$

注意：后两步应左乘前一步的结果，而不是只左乘原矩阵 $A$。

### 第 44 题：矩阵乘法结合律

设 $B=(b_1,\ldots,b_n)$。对任意列 $c=(c_1,\ldots,c_n)^T$，

$$
(AB)c=\sum_k c_kAb_k=A\Big(\sum_k c_kb_k\Big)=A(Bc).
$$

对 $C$ 的所有列逐个应用该式，因此 $(AB)C=A(BC)$。原填空为 **columns（列）**。

### 第 46 题：验证分块矩阵乘法

(1) 取 $A=(1,2),B=(3,4),C=(5,6)^T,D=(7,8)^T$，

$$
(A\ B)\binom CD=(1,2,3,4)\begin{pmatrix}5\\6\\7\\8\end{pmatrix}=70,
\qquad
AC+BD=17+53=70.
$$

(2) 令两个三阶矩阵元素均为 1。按 $2+1$ 分块，取

$$
A=\begin{pmatrix}1&1\\1&1\end{pmatrix},\quad
B=\begin{pmatrix}1\\1\end{pmatrix},\quad C=(1,1),\quad D=(1).
$$

$$
\begin{pmatrix}A&B\\C&D\end{pmatrix}^2=
\begin{pmatrix}A^2+BC&AB+BD\\CA+DC&CB+D^2\end{pmatrix}
=\begin{pmatrix}3&3&3\\3&3&3\\3&3&3\end{pmatrix}.
$$

与逐元素乘法一致。原手写左下及右下分块乘法次序有误，必须按维度匹配取 $CA+DC$ 与 $CB+D^2$。

### 第 49 题：Schur 补

设 $A$ 可逆，将第一分块行左乘 $CA^{-1}$ 并从第二分块行减去，得到

$$
\begin{pmatrix}I&0\\-CA^{-1}&I\end{pmatrix}
\begin{pmatrix}A&B\\C&D\end{pmatrix}
=\begin{pmatrix}A&B\\0&D-CA^{-1}B\end{pmatrix}.
$$

故 Schur 补为 $\boxed{S=D-CA^{-1}B}$。

## 补充题

### 第 1 题 (a)：旋转矩阵的幂

设 $A=\begin{pmatrix}\cos\theta&-\sin\theta\\\sin\theta&\cos\theta\end{pmatrix}$，证明对正整数 $n$，

$$
A^n=\begin{pmatrix}\cos n\theta&-\sin n\theta\\\sin n\theta&\cos n\theta\end{pmatrix}.
$$

**数学归纳法：** $n=1$ 显然成立。原稿同时计算了平方：

$$
A^2=\begin{pmatrix}
\cos^2\theta-\sin^2\theta&-2\sin\theta\cos\theta\\
2\sin\theta\cos\theta&\cos^2\theta-\sin^2\theta
\end{pmatrix}
=\begin{pmatrix}\cos2\theta&-\sin2\theta\\\sin2\theta&\cos2\theta\end{pmatrix}.
$$

若 $n=k$ 时成立，则

$$
A^{k+1}=A^kA
=\begin{pmatrix}
\cos k\theta\cos\theta-\sin k\theta\sin\theta&-\cos k\theta\sin\theta-\sin k\theta\cos\theta\\
\cos k\theta\sin\theta+\sin k\theta\cos\theta&\cos k\theta\cos\theta-\sin k\theta\sin\theta
\end{pmatrix}
$$

$$
=\begin{pmatrix}\cos((k+1)\theta)&-\sin((k+1)\theta)\\\sin((k+1)\theta)&\cos((k+1)\theta)\end{pmatrix}.
$$

故结论成立。原全作业手写仅记录 (a)，(b) 的解答见[补充题 HW2](../补充题/HW2.md)，在此补入同页旁注。

**(a) 几何旁注：** $A$ 是行列式为 1 的旋转矩阵，旋转 $n$ 次角度 $\theta$ 等价于旋转一次角度 $n\theta$。

**(b) 三阶 Jordan 型矩阵的幂（原补充题旁注）。**

令

$$
J=\begin{pmatrix}\lambda&1&0\\0&\lambda&1\\0&0&\lambda\end{pmatrix}=\lambda I+N,
\qquad
N=\begin{pmatrix}0&1&0\\0&0&1\\0&0&0\end{pmatrix}.
$$

$$
N^2=\begin{pmatrix}0&0&1\\0&0&0\\0&0&0\end{pmatrix},\qquad N^3=0.
$$

$\lambda I$ 与 $N$ 可交换，且 $N^k=0$ 对 $k\ge3$ 成立，所以二项式展开只需保留前三项。对 $n\ge2$，

$$
J^n=\lambda^nI+n\lambda^{n-1}N+\binom n2\lambda^{n-2}N^2
=\begin{pmatrix}
\lambda^n&n\lambda^{n-1}&\frac{n(n-1)}2\lambda^{n-2}\\
0&\lambda^n&n\lambda^{n-1}\\
0&0&\lambda^n
\end{pmatrix}.
$$

若 $n=1$，直接取 $J$；对 $\lambda=0$，按有限二项式或 $N$ 的幂计算，避免将零系数与负指数形式相乘。


### 第 2 题：二阶对合矩阵

对 $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$，条件 $A^2=I$ 等价于

$$
a^2+bc=1,\quad b(a+d)=0,\quad c(a+d)=0,\quad bc+d^2=1.
$$

- 若 $a+d\ne0$，则 $b=c=0$，且 $a^2=d^2=1$。只能 $a=d=1$ 或 $a=d=-1$。
- 若 $a+d=0$，则 $d=-a$，只须 $a^2+bc=1$。

因此所有二阶实对合矩阵为

$$
\boxed{I_2,\quad -I_2,\quad \begin{pmatrix}a&b\\c&-a\end{pmatrix}\ (a^2+bc=1)}.
$$

### 第 3 题：单位下三角矩阵乘积仍为单位下三角

设 $A,B$ 为对角元均为 1 的 $n$ 阶下三角矩阵。当 $i<j$，$a_{ij}=b_{ij}=0$。令 $C=AB$。

当 $i<j$：

$$
c_{ij}=\sum_{k=1}^n a_{ik}b_{kj}=0,
$$

因为若 $k>i$ 则 $a_{ik}=0$；若 $k\le i$，则 $k<j$，有 $b_{kj}=0$。所以 $C$ 下三角。

对角线上：

$$
c_{ii}=\sum_{k=1}^n a_{ik}b_{ki}.
$$

若 $k<i$ 则 $b_{ki}=0$；若 $k>i$ 则 $a_{ik}=0$；只有 $k=i$ 时 $a_{ii}b_{ii}=1$。因此 $c_{ii}=1$，$C$ 为单位下三角矩阵。

### 第 4 题：矩阵乘积的迹的交换性

设 $A\in\mathbb R^{m\times n},B\in\mathbb R^{n\times m}$，令 $C=AB,D=BA$。由于二重有限求和可交换次序，

$$
\begin{aligned}
\operatorname{tr}(AB)&=\sum_{i=1}^m c_{ii}=\sum_{i=1}^m\sum_{k=1}^n a_{ik}b_{ki},\\
\operatorname{tr}(BA)&=\sum_{k=1}^n d_{kk}=\sum_{k=1}^n\sum_{i=1}^m b_{ki}a_{ik}=\operatorname{tr}(AB).
\end{aligned}
$$

两乘积的阶数可以不同，迹仍相等。

### 第 5 题：与所有方阵可交换的矩阵

设 $A$ 与任意同阶实矩阵可交换。取仅第 $(i,j)$ 个元素为 1、其余均为 0 的矩阵 $E_{ij}=e_ie_j^T$。由

$$
AE_{ij}=E_{ij}A,
$$

左边只有第 $j$ 列可能非零，它是 $A$ 的第 $i$ 列；右边只有第 $i$ 行可能非零，它是 $A$ 的第 $j$ 行。比较 $(i,j)$ 元素，得到 $a_{ii}=a_{jj}$，即全部对角元相同。而取 $E_{ii}$ 并比较其余位置可得第 $i$ 行、第 $i$ 列的非对角元为零，因此 $A$ 是对角矩阵。

所以 $\boxed{A=\lambda I_n}$，其中 $\lambda\in\mathbb R$。反之，任意数量矩阵都与所有同阶矩阵可交换。
