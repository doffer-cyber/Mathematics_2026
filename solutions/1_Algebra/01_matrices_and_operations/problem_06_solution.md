### Exercise 6. Transpose

For

$$
A=
\begin{pmatrix}
1 & 2 & 3 \\
4 & 5 & 6 \\
\end{pmatrix},\qquad B=
\begin{pmatrix}
1 & 0 \\
2 & 1 \\
-1 & 3 \\
\end{pmatrix}
$$

compute $A^T$, $B^T$, and $AB$. Then verify in this example that

$$
(AB)^T=B^TA^T.
$$

> **Why this exercise:** teaches transposition and an important property that reverses the order of factors.

---

#### Solution

**Transposes $A^T$ and $B^T$**

Interchanging the rows and columns of $A$ ($2 \times 3$) and $B$ ($3 \times 2$) yields $A^T$ ($3 \times 2$) and $B^T$ ($2 \times 3$):

$$
A^T =
\begin{pmatrix}
1 & 4 \\
2 & 5 \\
3 & 6 \\
\end{pmatrix},\qquad B^T =
\begin{pmatrix}
1 & 2 & -1 \\
0 & 1 & 3 \\
\end{pmatrix}.
$$

**Product $AB$**

Multiplying the $2 \times 3$ matrix $A$ by the $3 \times 2$ matrix $B$ produces a $2 \times 2$ matrix:

$$
\begin{aligned}
AB &=
\begin{pmatrix}
1 & 2 & 3 \\
4 & 5 & 6 \\
\end{pmatrix}
\begin{pmatrix}
1 & 0 \\
2 & 1 \\
-1 & 3 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
1 \cdot 1 + 2 \cdot 2 + 3 \cdot (-1) & 1 \cdot 0 + 2 \cdot 1 + 3 \cdot 3 \\
4 \cdot 1 + 5 \cdot 2 + 6 \cdot (-1) & 4 \cdot 0 + 5 \cdot 1 + 6 \cdot 3 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
1 + 4 - 3 & 0 + 2 + 9 \\
4 + 10 - 6 & 0 + 5 + 18 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
2 & 11 \\
8 & 23 \\
\end{pmatrix}.
\end{aligned}
$$

**Verification of $(AB)^T = B^TA^T$**

1. **Left-hand side $(AB)^T$:**
   Transposing $AB$ gives

$$
(AB)^T =
\begin{pmatrix}
2 & 11 \\
8 & 23 \\
\end{pmatrix}^T
=
\begin{pmatrix}
2 & 8 \\
11 & 23 \\
\end{pmatrix}.
$$

2. **Right-hand side $B^TA^T$:**
   Multiplying $B^T$ ($2 \times 3$) by $A^T$ ($3 \times 2$) gives

$$
\begin{aligned}
B^TA^T &=
\begin{pmatrix}
1 & 2 & -1 \\
0 & 1 & 3 \\
\end{pmatrix}
\begin{pmatrix}
1 & 4 \\
2 & 5 \\
3 & 6 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
1 \cdot 1 + 2 \cdot 2 + (-1) \cdot 3 & 1 \cdot 4 + 2 \cdot 5 + (-1) \cdot 6 \\
0 \cdot 1 + 1 \cdot 2 + 3 \cdot 3 & 0 \cdot 4 + 1 \cdot 5 + 3 \cdot 6 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
1 + 4 - 3 & 4 + 10 - 6 \\
0 + 2 + 9 & 0 + 5 + 18 \\
\end{pmatrix} \\
&=
\begin{pmatrix}
2 & 8 \\
11 & 23 \\
\end{pmatrix}.
\end{aligned}
$$

Both sides equal $\begin{pmatrix} 2 & 8 \\ 11 & 23 \\ \end{pmatrix}$, confirming that $(AB)^T = B^TA^T$.