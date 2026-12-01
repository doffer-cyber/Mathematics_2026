### Exercise 11. A Parameter in a System of Three Equations

Analyze the number of solutions depending on $t$:

$$
\begin{cases}
x+y+z=1, \\
x+ty+z=2, \\
x+y+tz=3.
\end{cases}
$$

Use elimination and separately analyze the parameter values for which a standard calculation step ceases to be valid.

> **Why this exercise:** develops parametric analysis while still relying only on elimination.

---

#### Solution

**Gaussian elimination**

Write the augmented matrix of the system:

$$
\begin{pmatrix}
1 & 1 & 1 & \mid & 1 \\
1 & t & 1 & \mid & 2 \\
1 & 1 & t & \mid & 3 \\
\end{pmatrix}
$$

Subtract row $1$ from row $2$ ($R_2 \leftarrow R_2 - R_1$) and subtract row $1$ from row $3$ ($R_3 \leftarrow R_3 - R_1$):

$$
\begin{pmatrix}
1 & 1 & 1 & \mid & 1 \\
0 & t-1 & 0 & \mid & 1 \\
0 & 0 & t-1 & \mid & 2 \\
\end{pmatrix}
$$

This corresponds to the equivalent triangular system

$$
\begin{cases}
x + y + z = 1, \\
(t - 1)y = 1, \\
(t - 1)z = 2.
\end{cases}
$$

**Critical parameter value where division ceases to be valid**

To solve the second and third equations for $y$ and $z$, the standard step is to divide by $t - 1$. This division is invalid when $t - 1 = 0$, that is, when $t = 1$.

**Case 1: $t = 1$**

Substituting $t = 1$ into the reduced system gives

$$
\begin{cases}
x + y + z = 1, \\
0 \cdot y = 1, \\
0 \cdot z = 2.
\end{cases}
$$

The equations $0 = 1$ and $0 = 2$ are contradictory. Therefore, for $t = 1$, the system is inconsistent and has **no solution**.

**Case 2: $t \neq 1$**

When $t \neq 1$, we have $t - 1 \neq 0$, so division by $t - 1$ is valid:

$$
y = \frac{1}{t - 1}, \qquad z = \frac{2}{t - 1}.
$$

Substituting $y$ and $z$ back into the first equation yields

$$
\begin{aligned}
x &= 1 - y - z \\
  &= 1 - \frac{1}{t - 1} - \frac{2}{t - 1} \\
  &= \frac{(t - 1) - 3}{t - 1} \\
  &= \frac{t - 4}{t - 1}.
\end{aligned}
$$

Therefore, for every $t \neq 1$, the system has a **unique solution**:

$$
(x, y, z) = \left(\frac{t - 4}{t - 1},\ \frac{1}{t - 1},\ \frac{2}{t - 1}\right).
$$

**Summary of cases**

* For $t = 1$: **no solution**.
* For $t \neq 1$: **one unique solution**.

---
