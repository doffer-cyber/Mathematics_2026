### Exercise 15. Two Methods for Solving the Same System

For

$$A= \begin{pmatrix} 2 & 1 \\ 1 & 3 \\ \end{pmatrix},\qquad b= \begin{pmatrix} 7 \\ 8 \\ \end{pmatrix}$$

solve $Ax=b$ in two ways:

1. using $A^{-1}b$,
2. using Gaussian elimination.

Compare both solutions, the number of essential steps, and state which method was simpler in this example.

> **Why this exercise:** compares two known methods and prepares the student to choose a solution method consciously.

---

#### Solution

**Method 1: Using $x = A^{-1}b$**

1. Compute the determinant of $A$:

$$\det A = 2 \cdot 3 - 1 \cdot 1 = 6 - 1 = 5.$$

2. Form the inverse matrix $A^{-1}$:

$$A^{-1} = \frac{1}{5} \begin{pmatrix} 3 & -1 \\ -1 & 2 \\ \end{pmatrix}.$$

3. Multiply $A^{-1}$ by $b$:

$$x = A^{-1}b = \frac{1}{5} \begin{pmatrix} 3 & -1 \\ -1 & 2 \\ \end{pmatrix} \begin{pmatrix} 7 \\ 8 \\ \end{pmatrix} = \frac{1}{5} \begin{pmatrix} 3 \cdot 7 + (-1) \cdot 8 \\ (-1) \cdot 7 + 2 \cdot 8 \\ \end{pmatrix} = \frac{1}{5} \begin{pmatrix} 13 \\ 9 \\ \end{pmatrix} = \begin{pmatrix} \frac{13}{5} \\ \frac{9}{5} \\ \end{pmatrix}.$$

**Method 2: Gaussian elimination**

Form the augmented matrix $[A \mid b]$:

$$\begin{pmatrix} 2 & 1 & \mid & 7 \\ 1 & 3 & \mid & 8 \\ \end{pmatrix}$$

1. Swap row $1$ and row $2$ ($R_1 \leftrightarrow R_2$) to obtain a leading $1$ without fractions:

$$\begin{pmatrix} 1 & 3 & \mid & 8 \\ 2 & 1 & \mid & 7 \\ \end{pmatrix}$$

2. Eliminate the entry below the pivot using $R_2 \leftarrow R_2 - 2R_1$:  $$
\begin{pmatrix}
1 & 3 & \mid & 8 \\
0 & -5 &