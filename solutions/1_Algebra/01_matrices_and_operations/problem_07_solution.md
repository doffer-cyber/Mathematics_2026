### Exercise 7. Identity Matrix, Zero Matrix, and Powers

For

$$
A=
\begin{pmatrix}
2 & 1 \\
0 & 2 \\
\end{pmatrix}
$$

compute

$$
AI,\qquad IA,\qquad A+0,\qquad A^2,\qquad A^3.
$$

Explain the roles of the matrices $I$ and $0$, and describe the pattern you observe in successive powers of $A$.

> **Why this exercise:** organizes the roles of neutral elements and reveals regularity in successive powers of a matrix.

---

#### Solution

**Neutral element operations**

Here $I$ and $0$ denote the $2 \times 2$ identity matrix and zero matrix:

$$
I =
\begin{pmatrix}
1 & 0 \\
0 & 1 \\
\end{pmatrix},\qquad 0 =
\begin{pmatrix}
0 & 0 \\
0 & 0 \\
\end{pmatrix}.
$$

1. **Right identity product $AI$:**

$$
AI =
\begin{pmatrix}
2 & 1 \\
0 & 2 \\
\end{pmatrix}
\begin{pmatrix}
1 & 0 \\
0 & 1 \\
\end{pmatrix}
=
\begin{pmatrix}
2 & 1 \\
0 & 2 \\
\end{pmatrix}
= A
$$

2. **Left identity product $IA$:**

$$
IA =
\begin{pmatrix}
1 & 0 \\
0 & 1 \\
\end{pmatrix}
\begin{pmatrix}
2 & 1 \\
0 & 2 \\
\end{pmatrix}
=
\begin{pmatrix}
2 & 1 \\
0 & 2 \\
\end{pmatrix}
= A
$$

3. **Zero matrix sum $A + 0$:**

$$
A + 0 =
\begin{pmatrix}
2 & 1 \\
0 & 2 \\
\end{pmatrix}
+
\begin{pmatrix}
0 & 0 \\
0 & 0 \\
\end{pmatrix}
=
\begin{pmatrix}
2 & 1 \\
0 & 2 \\
\end{pmatrix}
= A
$$

**Successive powers $A^2$ and $A^3$**

1. **Square $A^2$:**

$$
A^2 = AA =
\begin{pmatrix}
2 & 1 \\
0 & 2 \\
\end{pmatrix}
\begin{pmatrix}
2 & 1 \\
0 & 2 \\
\end{pmatrix}
=
\begin{pmatrix}
4 & 4 \\
0 & 4 \\
\end{pmatrix}
$$

2. **Cube $A^3$:**

$$
A^3 = A^2A =
\begin{pmatrix}
4 & 4 \\
0 & 4 \\
\end{pmatrix}
\begin{pmatrix}
2 & 1 \\
0 & 2 \\
\end{pmatrix}
=
\begin{pmatrix}
8 & 12 \\
0 & 8 \\
\end{pmatrix}
$$

**Roles of $I$ and $0$, and pattern in $A^n$**

* **Role of $I$:** $I$ is the multiplicative identity (neutral element for matrix multiplication), leaving any compatible matrix unchanged when multiplied from the left or right.
* **Role of $0$:** $0$ is the additive identity (neutral element for matrix addition), leaving any matrix of the same dimensions unchanged under addition.
* **Pattern in successive powers:** Examining $A^1$, $A^2$, and $A^3$:

$$
A^1 =
\begin{pmatrix}
2^1 & 1 \cdot 2^0 \\
0 & 2^1 \\
\end{pmatrix},\qquad A^2 =
\begin{pmatrix}
2^2 & 2 \cdot 2^1 \\
0 & 2^2 \\
\end{pmatrix},\qquad A^3 =
\begin{pmatrix}
2^3 & 3 \cdot 2^2 \\
0 & 2^3 \\
\end{pmatrix}.
$$

For any positive integer $n$, the diagonal entries equal $2^n$, the lower-left entry remains $0$, and the upper-right entry equals $n \cdot 2^{n-1}$:

$$
A^n =
\begin{pmatrix}
2^n & n \cdot 2^{n-1} \\
0 & 2^n \\
\end{pmatrix}.
$$

---