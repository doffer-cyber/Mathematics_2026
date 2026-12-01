### Exercise 4. Matrix Multiplication and Noncommutativity

For

$$
A=
\begin{pmatrix}
1 & 2 \\
0 & 1 \\
\end{pmatrix},\qquad B=
\begin{pmatrix}
2 & 0 \\
3 & 1 \\
\end{pmatrix}
$$

compute $AB$ and $BA$. Is $AB=BA$? Use this example to explain what noncommutativity of matrix multiplication means.

> **Why this exercise:** shows one of the most important differences between matrix multiplication and multiplication of numbers.

---

#### Solution

**Computation of $AB$**

$$
\begin{aligned}
AB &=
\begin{pmatrix}
1 & 2 \\
0 & 1 \\
\end{pmatrix}
\begin{pmatrix}
2 & 0 \\
3 & 1 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
1 \cdot 2 + 2 \cdot 3 & 1 \cdot 0 + 2 \cdot 1 \\
0 \cdot 2 + 1 \cdot 3 & 0 \cdot 0 + 1 \cdot 1 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
8 & 2 \\
3 & 1 \\
\end{pmatrix}
\end{aligned}
$$

**Computation of $BA$**

$$
\begin{aligned}
BA &=
\begin{pmatrix}
2 & 0 \\
3 & 1 \\
\end{pmatrix}
\begin{pmatrix}
1 & 2 \\
0 & 1 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
2 \cdot 1 + 0 \cdot 0 & 2 \cdot 2 + 0 \cdot 1 \\
3 \cdot 1 + 1 \cdot 0 & 3 \cdot 2 + 1 \cdot 1 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
2 & 4 \\
3 & 7 \\
\end{pmatrix}
\end{aligned}
$$

**Comparison and meaning of noncommutativity**

Comparing the two results gives

$$
\begin{pmatrix}
8 & 2 \\
3 & 1 \\
\end{pmatrix}
\neq
\begin{pmatrix}
2 & 4 \\
3 & 7 \\
\end{pmatrix},
$$

so $AB \neq BA$.

Noncommutativity of matrix multiplication means that the order of the factors affects the product: even when both products $AB$ and $BA$ are defined and have the same size, they generally produce different matrices. Unlike multiplication of real numbers, where $ab = ba$ holds identically, matrix factors cannot be freely swapped.

---