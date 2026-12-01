### Exercise 4. Gauss–Jordan

Find $A^{-1}$ using the Gauss–Jordan method for

$$
A=
\begin{pmatrix}
1 & 2 \\
3 & 5 \\
\end{pmatrix}.
$$

Show the augmented matrix $[A\mid I]$ after successive operations and explain why obtaining $I$ on the left gives the inverse on the right.

> **Why this exercise:** introduces the Gauss–Jordan method together with its meaning, not merely as a sequence of operations.

---

#### Solution

**Gauss–Jordan elimination**

Form the augmented matrix $[A \mid I]$:

$$
\begin{pmatrix}
1 & 2 & \mid & 1 & 0 \\
3 & 5 & \mid & 0 & 1 \\
\end{pmatrix}
$$

1. Eliminate the entry below the top-left pivot by applying $R_2 \leftarrow R_2 - 3R_1$:

$$
\begin{pmatrix}
1 & 2 & \mid & 1 & 0 \\
0 & -1 & \mid & -3 & 1 \\
\end{pmatrix}
$$

2. Scale the second row so its pivot equals $1$ by applying $R_2 \leftarrow -R_2$:

$$
\begin{pmatrix}
1 & 2 & \mid & 1 & 0 \\
0 & 1 & \mid & 3 & -1 \\
\end{pmatrix}
$$

3. Eliminate the entry above the second pivot by applying $R_1 \leftarrow R_1 - 2R_2$:

$$
\begin{pmatrix}
1 & 0 & \mid & -5 & 2 \\
0 & 1 & \mid & 3 & -1 \\
\end{pmatrix}
$$

**Inverse matrix**

Reading the right block of the reduced augmented matrix gives

$$
A^{-1}=
\begin{pmatrix}
-5 & 2 \\
3 & -1 \\
\end{pmatrix}.
$$

**Verification**

$$
AA^{-1}=
\begin{pmatrix}
1 & 2 \\
3 & 5 \\
\end{pmatrix}
\begin{pmatrix}
-5 & 2 \\
3 & -1 \\
\end{pmatrix}
=
\begin{pmatrix}
-5 + 6 & 2 - 2 \\
-15 + 15 & 6 - 5 \\
\end{pmatrix}
=
\begin{pmatrix}
1 & 0 \\
0 & 1 \\
\end{pmatrix}
= I.
$$

**Why obtaining $I$ on the left gives $A^{-1}$ on the right**

Performing elementary row operations on a matrix is algebraically equivalent to multiplying that matrix on the left by a sequence of elementary matrices $E_1, E_2, \dots, E_k$. Applying the same row operations simultaneously to both blocks of $[A \mid I]$ produces

$$
[E_k \cdots E_2 E_1 A \mid E_k \cdots E_2 E_1 I].
$$

Let $P = E_k \cdots E_2 E_1$ denote the product of these elementary matrices. When the sequence of row operations transforms the left block into the identity matrix, we have

$$
PA = I,
$$

which by definition means $P = A^{-1}$. Simultaneously, the right block becomes

$$
PI = P = A^{-1}.
$$

Equivalently, finding the columns $x_1, x_2$ of $A^{-1}$ solves the two linear systems $Ax_1 = e_1$ and $Ax_2 = e_2$ simultaneously; reducing the coefficient matrix $A$ to $I$ solves both systems at once, leaving the solution vectors $x_1$ and $x_2$ directly on the right-hand side.