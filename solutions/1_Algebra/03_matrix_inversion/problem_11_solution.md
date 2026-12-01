### Exercise 11. Parameter and Invertibility

For

$$A(t)= \begin{pmatrix} 1 & t \\ t & 1 \\ \end{pmatrix}$$

find all $t$ for which the matrix is invertible, and then give a formula for $A(t)^{-1}$. Explain what happens to this formula at the excluded values.

> **Why this exercise:** combines a parameter, determinant, and an explicit inverse formula in one problem.

---

#### Solution

**Condition for invertibility**

A square matrix $A(t)$ is invertible if and only if $\det A(t) \neq 0$. Computing the determinant gives

$$\det A(t) = 1 \cdot 1 - t \cdot t = 1 - t^2.$$

Setting $\det A(t) \neq 0$ yields

$$1 - t^2 \neq 0 \iff (1 - t)(1 + t) \neq 0 \iff t \neq 1 \quad \text{and} \quad t \neq -1.$$

Wait—avoiding `\text{...}` per repository rendering rules:

$$1 - t^2 \neq 0 \iff (1 - t)(1 + t) \neq 0 \iff t \neq \pm 1.$$

Thus, $A(t)$ is invertible for all $t \in \mathbb{R} \setminus \{-1, 1\}$.

**Formula for $A(t)^{-1}$**

Using the $2 \times 2$ inverse formula $\begin{pmatrix} a & b \\ c & d \\ \end{pmatrix}^{-1} = \frac{1}{ad - bc}\begin{pmatrix} d & -b \\ -c & a \\ \end{pmatrix}$ for $t \neq \pm 1$:

$$A(t)^{-1} = \frac{1}{1 - t^2} \begin{pmatrix} 1 & -t \\ -t & 1 \\ \end{pmatrix} = \begin{pmatrix} \frac{1}{1 - t^2} & \frac{-t}{1 - t^2} \\ \frac{-t}{1 - t^2} & \frac{1}{1 - t^2} \\ \end{pmatrix}.$$

**Behavior at the excluded values $t = 1$ and $t = -1$**

At $t = 1$ and $t = -1$, the denominator $1 - t^2$ equals $0$, causing division by zero in every entry of the formula for $A(t)^{-1}$, so the expression is undefined. Geometrically and algebraically, at these values the rows (and columns) of $A(t)$ become linearly dependent:

* For $t = 1$, $A(1) = \begin{pmatrix} 1 & 1 \\ 1 & 1 \\ \end{pmatrix}$ has two identical rows.
* For $t = -1$, $A(-1) = \begin{pmatrix} 1 & -1 \\ -1 & 1 \\ \end{pmatrix}$ has rows that are negatives of each other.

In both cases, $A(t)$ collapses $\mathbb{R}^2$ onto a one-dimensional line, so no inverse transformation exists.

---