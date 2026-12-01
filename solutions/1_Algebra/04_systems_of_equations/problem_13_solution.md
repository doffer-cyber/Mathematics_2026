### Exercise 13. Does Every Equation Add New Information?

Consider the system

$$
x_1+x_2=10,\qquad x_2+x_3=8,\qquad x_1-x_3=2.
$$

Solve it and check whether all three equations are independently necessary to describe the solution set. If one follows from the others, show this by calculation.

> **Why this exercise:** teaches how to recognize redundant equations within a system.

---

#### Solution

**Solving the system**

Write the system in standard vertical form:

$$
\begin{cases}
x_1 + x_2 = 10, \\
x_2 + x_3 = 8, \\
x_1 - x_3 = 2.
\end{cases}
$$

Form the augmented matrix and apply row reduction:

$$
\begin{pmatrix}
1 & 1 & 0 & \mid & 10 \\
0 & 1 & 1 & \mid & 8 \\
1 & 0 & -1 & \mid & 2 \\
\end{pmatrix}
$$

Subtract row $1$ from row $3$ ($R_3 \leftarrow R_3 - R_1$):

$$
\begin{pmatrix}
1 & 1 & 0 & \mid & 10 \\
0 & 1 & 1 & \mid & 8 \\
0 & -1 & -1 & \mid & -8 \\
\end{pmatrix}
$$

Add row $2$ to row $3$ ($R_3 \leftarrow R_3 + R_2$):

$$
\begin{pmatrix}
1 & 1 & 0 & \mid & 10 \\
0 & 1 & 1 & \mid & 8 \\
0 & 0 & 0 & \mid & 0 \\
\end{pmatrix}
$$

Choosing $x_3 = t \in \mathbb{R}$ as a free parameter gives

$$
x_2 = 8 - t, \qquad x_1 = 10 - x_2 = 10 - (8 - t) = 2 + t.
$$

All solutions have the form

$$
(x_1, x_2, x_3) = (2 + t,\ 8 - t,\ t), \qquad t \in \mathbb{R}.
$$

**Redundancy of the third equation**

Not all three equations are independently necessary; any one equation is a linear combination of the other two and can be removed without changing the solution set.

Subtracting the second equation from the first directly yields the third equation:

$$
\begin{aligned}
(x_1 + x_2) - (x_2 + x_3) &= 10 - 8 \\
x_1 + x_2 - x_2 - x_3 &= 2 \\
x_1 - x_3 &= 2.
\end{aligned}
$$

Because $x_1 - x_3 = 2$ follows algebraically from $x_1 + x_2 = 10$ and $x_2 + x_3 = 8$, it imposes no additional restriction on $(x_1, x_2, x_3)$.

---