### Exercise 10. Columns of a Matrix Product

Given

$$
A=
\begin{pmatrix}
1 & 2 & 0 \\
0 & 1 & 1 \\
\end{pmatrix},\qquad B=
\begin{pmatrix}
1 & 2 \\
-1 & 0 \\
3 & 1 \\
\end{pmatrix}.
$$

Denote the columns of $B$ by $b_1,b_2$.

1. Compute $Ab_1$ and $Ab_2$.
2. Compute the matrix $AB$.
3. Compare the results and explain why the columns of $AB$ are exactly the vectors $Ab_1$ and $Ab_2$.

> **Why this exercise:** extends the interpretation of matrix-vector multiplication to a full product of two matrices instead of simply repeating another $Ax$ exercise.

---

#### Solution

**1. Computation of $Ab_1$ and $Ab_2$**

The columns of $B$ are

$$
b_1 =
\begin{pmatrix}
1 \\
-1 \\
3 \\
\end{pmatrix},\qquad b_2 =
\begin{pmatrix}
2 \\
0 \\
1 \\
\end{pmatrix}.
$$

Multiplying $A$ by each column vector gives:

$$
\begin{aligned}
Ab_1 &=
\begin{pmatrix}
1 & 2 & 0 \\
0 & 1 & 1 \\
\end{pmatrix}
\begin{pmatrix}
1 \\
-1 \\
3 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
1 \cdot 1 + 2 \cdot (-1) + 0 \cdot 3 \\
0 \cdot 1 + 1 \cdot (-1) + 1 \cdot 3 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
-1 \\
2 \\
\end{pmatrix}
\end{aligned}
$$

and

$$
\begin{aligned}
Ab_2 &=
\begin{pmatrix}
1 & 2 & 0 \\
0 & 1 & 1 \\
\end{pmatrix}
\begin{pmatrix}
2 \\
0 \\
1 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
1 \cdot 2 + 2 \cdot 0 + 0 \cdot 1 \\
0 \cdot 2 + 1 \cdot 0 + 1 \cdot 1 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
2 \\
1 \\
\end{pmatrix}.
\end{aligned}
$$

**2. Computation of $AB$**

$$
\begin{aligned}
AB &=
\begin{pmatrix}
1 & 2 & 0 \\
0 & 1 & 1 \\
\end{pmatrix}
\begin{pmatrix}
1 & 2 \\
-1 & 0 \\
3 & 1 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
1 \cdot 1 + 2 \cdot (-1) + 0 \cdot 3 & 1 \cdot 2 + 2 \cdot 0 + 0 \cdot 1 \\
0 \cdot 1 + 1 \cdot (-1) + 1 \cdot 3 & 0 \cdot 2 + 1 \cdot 0 + 1 \cdot 1 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
-1 & 2 \\
2 & 1 \\
\end{pmatrix}
\end{aligned}
$$

**3. Comparison and structural explanation**

The first column of $AB$ is $\begin{pmatrix} -1 \\ 2 \\ \end{pmatrix} = Ab_1$, and the second column of $AB$ is $\begin{pmatrix} 2 \\ 1 \\ \end{pmatrix} = Ab_2$.

By definition of matrix multiplication, the $(i, j)$-entry of $AB$ is the dot product of row $i$ of $A$ with column $j$ of $B$ ($b_j$). Collecting all rows $i = 1, \dots, m$ for a fixed column $j$ produces the exact sequence of dot products defining the matrix-vector product $Ab_j$. Thus, $B = \begin{pmatrix} b_1 & b_2 \end{pmatrix}$ implies

$$
AB = A\begin{pmatrix} b_1 & b_2 \end{pmatrix} = \begin{pmatrix} Ab_1 & Ab_2 \end{pmatrix}.
$$