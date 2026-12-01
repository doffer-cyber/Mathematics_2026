### Exercise 12. Homogeneous System

Solve

$$
\begin{cases}
x+2y-z=0, \\
2x+4y-2z=0, \\
x-y+2z=0.
\end{cases}
$$

Give all solutions in parametric form and explain why $(0,0,0)$ always satisfies a homogeneous system.

> **Why this exercise:** shows the special case of a system with a zero right-hand side without introducing additional theory.

---

#### Solution

**Gaussian elimination**

Write the augmented matrix:

$$
\begin{pmatrix}
1 & 2 & -1 & \mid & 0 \\
2 & 4 & -2 & \mid & 0 \\
1 & -1 & 2 & \mid & 0 \\
\end{pmatrix}
$$

Perform $R_2 \leftarrow R_2 - 2R_1$ and $R_3 \leftarrow R_3 - R_1$:

$$
\begin{pmatrix}
1 & 2 & -1 & \mid & 0 \\
0 & 0 & 0 & \mid & 0 \\
0 & -3 & 3 & \mid & 0 \\
\end{pmatrix}
$$

Swap row $2$ and row $3$ ($R_2 \leftrightarrow R_3$), then divide the new row $2$ by $-3$ ($R_2 \leftarrow -\frac{1}{3}R_2$):

$$
\begin{pmatrix}
1 & 2 & -1 & \mid & 0 \\
0 & 1 & -1 & \mid & 0 \\
0 & 0 & 0 & \mid & 0 \\
\end{pmatrix}
$$

Eliminate $y$ from row $1$ using $R_1 \leftarrow R_1 - 2R_2$:

$$
\begin{pmatrix}
1 & 0 & 1 & \mid & 0 \\
0 & 1 & -1 & \mid & 0 \\
0 & 0 & 0 & \mid & 0 \\
\end{pmatrix}
$$

**Parametric solution**

The reduced system is

$$
\begin{cases}
x + z = 0, \\
y - z = 0.
\end{cases}
$$

Let $z = t \in \mathbb{R}$ be the free parameter. Expressing the leading variables $x$ and $y$ in terms of $t$ gives

$$
x = -t, \qquad y = t, \qquad z = t.
$$

In vector parametric form, the set of all solutions is

$$
\begin{pmatrix}
x \\
y \\
z \\
\end{pmatrix}
= t
\begin{pmatrix}
-1 \\
1 \\
1 \\
\end{pmatrix}, \qquad t \in \mathbb{R}.
$$

**Why $(0, 0, 0)$ always satisfies a homogeneous system**

In any homogeneous linear system, every equation has the form

$$
a_{i1}x_1 + a_{i2}x_2 + \cdots + a_{in}x_n = 0.
$$

Substituting $x_1 = x_2 = \cdots = x_n = 0$ into the left-hand side produces a sum of products in which every term is multiplied by $0$:

$$
a_{i1}(0) + a_{i2}(0) + \cdots + a_{in}(0) = 0 + 0 + \cdots + 0 = 0.
$$

Since every equation evaluates to $0 = 0$ identically regardless of the coefficients $a_{ij}$, the zero tuple $(0, 0, \dots, 0)$ (the trivial solution) always satisfies every homogeneous linear system.

---