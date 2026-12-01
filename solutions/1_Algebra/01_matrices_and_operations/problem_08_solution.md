### Exercise 8. Row Operations and Their Reversibility

For

$$
A=
\begin{pmatrix}
1 & 2 & -1 \\
2 & 4 & 1 \\
-1 & 1 & 3 \\
\end{pmatrix}
$$

perform, in order:

1. $R_2\leftarrow R_2-2R_1$,
2. $R_3\leftarrow R_3+R_1$,
3. interchange $R_2$ and $R_3$.

Write the matrix after each step. Then, for each of the three operations, state an operation that reverses it.

> **Why this exercise:** prepares for elimination by showing that row operations are controlled and reversible transformations of a matrix.

---

#### Solution

**Step-by-step row reduction**

1. **Operation $R_2 \leftarrow R_2 - 2R_1$:**
   Subtract $2(1, 2, -1) = (2, 4, -2)$ from row $2$:

$$
A_1 =
\begin{pmatrix}
1 & 2 & -1 \\
0 & 0 & 3 \\
-1 & 1 & 3 \\
\end{pmatrix}
$$

2. **Operation $R_3 \leftarrow R_3 + R_1$:**
   Add $(1, 2, -1)$ to row $3$:

$$
A_2 =
\begin{pmatrix}
1 & 2 & -1 \\
0 & 0 & 3 \\
0 & 3 & 2 \\
\end{pmatrix}
$$

3. **Interchange $R_2$ and $R_3$ ($R_2 \leftrightarrow R_3$):**

$$
A_3 =
\begin{pmatrix}
1 & 2 & -1 \\
0 & 3 & 2 \\
0 & 0 & 3 \\
\end{pmatrix}
$$

**Inverse row operations**

Each elementary row operation is undone by applying the corresponding inverse operation:

1. **To reverse $R_2 \leftarrow R_2 - 2R_1$:** apply $R_2 \leftarrow R_2 + 2R_1$.
2. **To reverse $R_3 \leftarrow R_3 + R_1$:** apply $R_3 \leftarrow R_3 - R_1$.
3. **To reverse $R_2 \leftrightarrow R_3$:** apply $R_2 \leftrightarrow R_3$ again (a row swap is its own inverse).

---
