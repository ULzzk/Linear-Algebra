# HW3

[Language / 语言选择](../../../README.md) · [English](../../../en/Homework/Complete-Homework/HW3.md)

## 1.5 LU 分解

### 第 4 题

对下列矩阵进行 LU 分解（$L$ 为单位下三角矩阵）。

（1）
$$
A=\begin{pmatrix}2&1\\8&7\end{pmatrix},\quad
E=\begin{pmatrix}1&0\\-4&1\end{pmatrix}.
$$
用 $R_2\leftarrow R_2-4R_1$，得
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

### 第 8 题

设 $A_i,U_i$ 为相应矩阵的第 $i$ 行。消元过程中，第三行经过前两次消元得到 $U_3=A_3-l_{31}U_1-l_{32}U_2$。因此
$$A_3=l_{31}U_1+l_{32}U_2+U_3.$$
这正是矩阵乘积 $LU$ 第三行的表达式。其余行同理。

### 第 11 题

已知
$$
L=\begin{pmatrix}1&0&0\\1&1&0\\1&0&1\end{pmatrix},\quad
U=\begin{pmatrix}2&4&4\\0&1&2\\0&0&1\end{pmatrix},\quad
b=\begin{pmatrix}2\\0\\2\end{pmatrix}.
$$
先求 $Ly=b$：
$$L^{-1}=\begin{pmatrix}1&0&0\\-1&1&0\\-1&0&1\end{pmatrix},\quad y=L^{-1}b=\begin{pmatrix}2\\-2\\0\end{pmatrix}.$$
再由 $Ux=y$ 回代，$w=0,v=-2,2u-8=2$，故 $u=5$。

### 第 15 题

求 $PA=LDU$，其中 $L,U$ 为单位三角矩阵。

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
旁注：最后一个主元为零，但仍可令 $U_{33}=1$。

### 第 29 题

$$
A=\begin{pmatrix}a&a&a&a\\a&b&b&b\\a&b&c&c\\a&b&c&d\end{pmatrix}.
$$
先从第 2、3、4 行减第 1 行，再从第 3、4 行减更新后的第 2 行，最后从第 4 行减更新后的第 3 行。由消元矩阵的逆得到
$$
L=\begin{pmatrix}1&0&0&0\\1&1&0&0\\1&1&1&0\\1&1&1&1\end{pmatrix},\quad U=\begin{pmatrix}a&a&a&a\\0&b-a&b-a&b-a\\0&0&c-b&c-b\\0&0&0&d-c\end{pmatrix}.
$$
所有主元非零的条件是 $a\ne0, b\ne a,c\ne b,d\ne c$。即使某主元为零，上述不涉及除法的分解等式仍成立。

### 第 43 题

$$A=\begin{pmatrix}0&0&6\\1&2&3\\0&4&5\end{pmatrix}.$$
取
$$P=\begin{pmatrix}0&1&0\\0&0&1\\1&0&0\end{pmatrix},\quad PA=\begin{pmatrix}1&2&3\\0&4&5\\0&0&6\end{pmatrix}.$$
使其成为上三角矩阵。若要求下三角，取
$$
P_1=\begin{pmatrix}1&0&0\\0&0&1\\0&1&0\end{pmatrix},\quad P_2=\begin{pmatrix}0&0&1\\0&1&0\\1&0&0\end{pmatrix}.
$$
$$P_1A=\begin{pmatrix}0&0&6\\0&4&5\\1&2&3\end{pmatrix},\quad P_1AP_2=\begin{pmatrix}6&0&0\\5&4&0\\3&2&1\end{pmatrix}.$$
左乘置换矩阵交换行；右乘置换矩阵交换列。

## 1.6 逆矩阵、转置

### 第 2 题

（a）通过增广矩阵 $[P\mid I]$ 做行交换，得到 $[I\mid P^{-1}]$：
$$
P=\begin{pmatrix}0&0&1\\0&1&0\\1&0&0\end{pmatrix},\quad P^{-1}=P;
$$
$$
P=\begin{pmatrix}0&0&1\\1&0&0\\0&1&0\end{pmatrix},\quad P^{-1}=\begin{pmatrix}0&1&0\\0&0&1\\1&0&0\end{pmatrix}.
$$
（b）置换矩阵各行各列恰有一个 1，其余为 0，故行向量彼此正交且模长为 1，$PP^T=I$，即 $P^{-1}=P^T$。

### 第 6 题

对增广矩阵 $[A\mid I]$ 做 Gauss–Jordan 消元。

（1）
$$
A=\begin{pmatrix}1&0&0\\1&1&1\\0&0&1\end{pmatrix}
\quad\Rightarrow\quad
A^{-1}=\begin{pmatrix}1&0&0\\-1&1&-1\\0&0&1\end{pmatrix}.
$$
只需 $R_2\leftarrow R_2-R_1-R_3$。

（2）
$$A=\begin{pmatrix}2&-1&0\\-1&2&-1\\0&-1&2\end{pmatrix}.$$
依次做 $R_1/2$、$R_2+R_1$、$R_3+\frac23R_2$、$\frac34R_3$、$R_2+R_3$、$\frac23R_2$、$R_1+\frac12R_2$（每步使用更新后的行）。得到
$$A^{-1}=\begin{pmatrix}3/4&1/2&1/4\\1/2&1&1/2\\1/4&1/2&3/4\end{pmatrix}.$$

（3）
$$A=\begin{pmatrix}0&0&1\\0&1&1\\1&1&1\end{pmatrix}.$$
交换第一、三行，再做 $R_1-R_2$、$R_2-R_3$，得到
$$A^{-1}=\begin{pmatrix}0&-1&1\\-1&1&0\\1&0&0\end{pmatrix}.$$

### 第 11 题

（a）两个可逆矩阵的和不一定可逆。例如 $A=I_2$，$B=\begin{pmatrix}0&1\\1&0\end{pmatrix}$，其和为全 1 矩阵，奇异。

（b）两个奇异矩阵的和可能可逆。取 $A=\operatorname{diag}(1,0)$、$B=\operatorname{diag}(0,1)$，则 $A+B=I_2$。

（c）三者都可逆：例如 $A=2I,B=-I,A+B=I$。

（d）设 $A,B,A+B$ 均可逆，
$$C=B^{-1}+A^{-1}=A^{-1}(A+B)B^{-1},\quad C^{-1}=B(A+B)^{-1}A.$$
注意矩阵乘积逆序，原稿末式笔误已纠正。

### 第 17 题

如果 $A$ 可逆，且存在两个单位三角 LDU 分解 $L_1D_1U_1=L_2D_2U_2$，则
$$L_1^{-1}L_2D_2=D_1U_1U_2^{-1}.$$
左侧是下三角，右侧是上三角，因而两者都是对角矩阵。单位三角矩阵乘积对角元为 1，比较对角元可知 $D_1=D_2$。由于 $D_i$ 可逆，得到 $L_1^{-1}L_2=I$ 和 $U_1U_2^{-1}=I$，即 $L_1=L_2,U_1=U_2$。这证明了分解的唯一性（前提是分解存在）。

### 第 19 题

（1）求对称矩阵的 $LDL^T$：
$$A=\begin{pmatrix}1&3&5\\3&12&18\\5&18&30\end{pmatrix}.$$
消元 $R_2-3R_1,R_3-5R_1,R_3-R_2$ 得
$$\begin{pmatrix}1&3&5\\0&3&3\\0&0&2\end{pmatrix}.$$
因此
$$L=\begin{pmatrix}1&0&0\\3&1&0\\5&1&1\end{pmatrix},\quad D=\operatorname{diag}(1,3,2),\quad A=LDL^T.$$

（2）
$$A=\begin{pmatrix}a&b\\b&d\end{pmatrix}=\begin{pmatrix}1&0\\b/a&1\end{pmatrix}\begin{pmatrix}a&0\\0&d-b^2/a\end{pmatrix}\begin{pmatrix}1&b/a\\0&1\end{pmatrix}\quad(a\ne0).$$
补充：若 $a=0,b\ne0$，不能直接采用上述标量主元分解；若 $a=b=0$，可取 $L=I,D=A$。

### 第 21 题

若 $I-AB$ 可逆，证明 $I-BA$ 可逆。令
$$S=I+B(I-AB)^{-1}A.$$
利用 $(I-BA)B=B(I-AB)$，有
$$\begin{aligned}(I-BA)S&=I-BA+(I-BA)B(I-AB)^{-1}A\\&=I-BA+BA=I.\end{aligned}$$
对于方阵，右逆即逆矩阵，故 $S=(I-BA)^{-1}$。原旁注的另一种推导也是先写出上述恒等式，再乘逆矩阵和 $A$。

### 第 45 题

求分块矩阵的逆，用分块行消元可得：
$$
\begin{pmatrix}I&0\\C&I\end{pmatrix}^{-1}=\begin{pmatrix}I&0\\-C&I\end{pmatrix};
$$
$$
\begin{pmatrix}A&0\\C&D\end{pmatrix}^{-1}=\begin{pmatrix}A^{-1}&0\\-D^{-1}CA^{-1}&D^{-1}\end{pmatrix}
$$
其中 $A,D$ 可逆。先用 $A^{-1},D^{-1}$ 化主对角块为单位矩阵，再消去左下块。
$$\begin{pmatrix}0&I\\I&D\end{pmatrix}^{-1}=\begin{pmatrix}-D&I\\I&0\end{pmatrix}.$$
这些结果可直接用分块乘法验证。

## 补充题

### 第 1 题

若 $I+AB$ 可逆，证明 $I+BA$ 也可逆。设 $S=I-B(I+AB)^{-1}A$，则
$$\begin{aligned}(I+BA)S&=I+BA-(I+BA)B(I+AB)^{-1}A\\&=I+BA-B(I+AB)(I+AB)^{-1}A=I.\end{aligned}$$
因此 $(I+BA)^{-1}=S$。

**★ 旁注：等价结论和另一种证明。** $I+AB$ 可逆当且仅当 $I+BA$ 可逆（交换 $A,B$ 即得逆方向）。从 $(I+AB)(I+AB)^{-1}=I$ 出发，左乘 $B$ 后整理：
$$
(I+BA)B(I+AB)^{-1}=B.
$$
右乘 $A$，得 $(I+BA)B(I+AB)^{-1}A=BA$，移项即得到上述逆矩阵公式。

类似地，若 $I-AB$ 可逆，则
$$B(I-AB)=(I-BA)B\Rightarrow BA=(I-BA)B(I-AB)^{-1}A,$$
所以 $(I-BA)^{-1}=I+B(I-AB)^{-1}A$。

### 第 2 题

设 $A^2+2A-3I=0$。

（1）$A(A+2I)=3I$，故两矩阵均可逆：
$$A^{-1}=\frac{A+2I}{3},\qquad (A+2I)^{-1}=\frac{A}{3}.$$

（2）当 $A\ne I$ 时，$(A+3I)(A-I)=0$。若 $A+3I$ 可逆，左乘其逆得 $A-I=0$，矛盾，故 $A+3I$ 不可逆。

### 第 3 题

矩阵 $A$ 经初等列变换变为 $B$，判断：

1. 存在 $P$ 使 $PA=B$：不一定。
2. 存在 $P$ 使 $BP=A$：正确，$B=AQ$，其中 $Q$ 为可逆初等矩阵的乘积，取 $P=Q^{-1}$。
3. 存在 $P$ 使 $PB=A$：不一定。
4. $Ax=0$ 和 $Bx=0$ 同解：不一定，列变换会改变未知量对应关系。

补充反例：令 $A=(1\quad0)$、$B=(0\quad1)$，由交换两列得到。左乘只能给这一行乘标量，因此不能实现（1）或（3）。两个方程的解分别满足 $x_1=0$、$x_2=0$，并不同解。

### 第 4 题

（1）若 $A$ 是可逆对称矩阵，
$$(A^{-1})^T=(A^T)^{-1}=A^{-1},$$
故 $A^{-1}$ 对称。

（2）若 $n$ 阶方阵 $A$ 不可逆，则存在非零列向量 $x$ 使 $Ax=0$。取 $B=(x\ x\ \cdots\ x)$，则 $B\ne0$ 且 $AB=0$。

（3）设 $A$ 可逆且为上三角矩阵。从增广矩阵 $[A\mid I]$ 的最后一行开始，把主元化为 1，再使其上方各项为 0，逐行向上重复，直至左边成为单位矩阵。这些行操作只会改变右侧单位矩阵对角线及其上方的元素，故 $A^{-1}$ 也是上三角矩阵。下三角矩阵同理（从首行向下）。

原笔记旁注的分块逆可进一步写为
$$\begin{pmatrix}A&C\\0&B\end{pmatrix}^{-1}=\begin{pmatrix}A^{-1}&-A^{-1}CB^{-1}\\0&B^{-1}\end{pmatrix}.$$

### 第 5 题

用两种方法求
$$A=\begin{pmatrix}1&1&1&1\\1&-1&1&-1\\1&1&-1&-1\\1&-1&-1&1\end{pmatrix}$$
的逆。

（1）普通初等变换。对 $[A\mid I]$，将第 2、3、4 行各减第 1 行，再分别除以 $-2$：
$$
\left(\begin{array}{rrrr|rrrr}
1&1&1&1&1&0&0&0\\0&1&0&1&1/2&-1/2&0&0\\
0&0&1&1&1/2&0&-1/2&0\\0&1&1&0&1/2&0&0&-1/2
\end{array}\right).
$$
第 4 行减第 2、3 行，再除以 $-2$，得到第 4 行
$$ (0,0,0,1\mid 1/4,-1/4,-1/4,1/4). $$
消去第 2、3 行的第 4 列项，再用第 2、3、4 行消去首行的非对角元，得
$$
A^{-1}=\frac14\begin{pmatrix}1&1&1&1\\1&-1&1&-1\\1&1&-1&-1\\1&-1&-1&1\end{pmatrix}=\frac14A.
$$

（2）分块初等变换。取 $B=\begin{pmatrix}1&1\\1&-1\end{pmatrix}$，有 $B^{-1}=\frac12B$、$(-B)^{-1}=-\frac12B$。将 $A$ 写为
$$A=\begin{pmatrix}B&B\\B&-B\end{pmatrix}.$$
对分块增广矩阵先用第二块行减第一块行，再左乘相应对角块的逆并消去右上块，得到
$$A^{-1}=\frac12\begin{pmatrix}B^{-1}&B^{-1}\\B^{-1}&-B^{-1}\end{pmatrix}=\frac14A.$$
