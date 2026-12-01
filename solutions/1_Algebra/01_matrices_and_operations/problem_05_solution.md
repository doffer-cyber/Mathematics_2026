### Exercise 5. Matrix Times Vector

Let

$$
A=
\begin{pmatrix}
2 & -1 \\
1 & 3 \\
\end{pmatrix},\qquad x=
\begin{pmatrix}
4 \\
2 \\
\end{pmatrix}.
$$

Compute $Ax$. Then express $Ax$ as a linear combination of the columns of $A$, with coefficients coming from the vector $x$.

> **Why this exercise:** shows that multiplying a matrix by a vector can be understood as a linear combination of the matrix columns.

---

#### Solution

**Computation of $Ax$**

$$
\begin{aligned}
Ax &=
\begin{pmatrix}
2 & -1 \\
1 & 3 \\
\end{pmatrix}
\begin{pmatrix}
4 \\
2 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
2 \cdot 4 + (-1) \cdot 2 \\
1 \cdot 4 + 3 \cdot 2 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
6 \\
10 \\
\end{pmatrix}
\end{aligned}
$$

**Linear combination of the columns of $A$**

Denote the columns of $A$ by

$$
a_1 =
\begin{pmatrix}
2 \\
1 \\
\end{pmatrix},\qquad a_2 =
\begin{pmatrix}
-1 \\
3 \\
\end{pmatrix}.
$$

Using the entries $x_1 = 4$ and $x_2 = 2$ of $x$ as scalar weights gives

$$
\begin{aligned}
Ax &= 4a_1 + 2a_2 \\
   &= 4
\begin{pmatrix}
2 \\
1 \\
\end{pmatrix}
+ 2
\begin{pmatrix}
-1 \\
3 \\
\end{pmatrix} \\
   &=
\begin{pmatrix}
8 \\
4 \\
\end{pmatrix}
+
\begin{pmatrix}
-2 \\
6 \\
\end{pmatrix} \\
   &=
\begin{pmatrix}
6 \\
10 \\
\end{pmatrix}.
\end{aligned}
$$

---