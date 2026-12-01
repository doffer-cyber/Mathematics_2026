### Exercise 11. When Do Matrices Commute?

Given

$$
A=
\begin{pmatrix}
1 & 1 \\
0 & 1 \\
\end{pmatrix},\qquad B=
\begin{pmatrix}
a & b \\
c & d \\
\end{pmatrix}.
$$

Find the conditions on $a,b,c,d$ under which $AB=BA$. Describe the general form of all such matrices $B$.

> **Why this exercise:** deepens the idea of noncommutativity by finding the conditions under which commutativity does hold.

---

#### Solution

**Computation of $AB$ and $BA$**

1. **Product $AB$:**

$$
AB =
\begin{pmatrix}
1 & 1 \\
0 & 1 \\
\end{pmatrix}
\begin{pmatrix}
a & b \\
c & d \\
\end{pmatrix}
=
\begin{pmatrix}
1 \cdot a + 1 \cdot c & 1 \cdot b + 1 \cdot d \\
0 \cdot a + 1 \cdot c & 0 \cdot b + 1 \cdot d \\
\end{pmatrix}
=
\begin{pmatrix}
a + c & b + d \\
c & d \\
\end{pmatrix}.
$$

2. **Product $BA$:**

$$
BA =
\begin{pmatrix}
a & b \\
c & d \\
\end{pmatrix}
\begin{pmatrix}
1 & 1 \\
0 & 1 \\
\end{pmatrix}
=
\begin{pmatrix}
a \cdot 1 + b \cdot 0 & a \cdot 1 + b \cdot 1 \\
c \cdot 1 + d \cdot 0 & c \cdot 1 + d \cdot 1 \\
\end{pmatrix}
=
\begin{pmatrix}
a & a + b \\
c & c + d \\
\end{pmatrix}.
$$

**Equating entries of $AB$ and $BA$**

Setting $AB = BA$ requires corresponding entries of both matrices to be equal:

$$
\begin{pmatrix}
a + c & b + d \\
c & d \\
\end{pmatrix}
=
\begin{pmatrix}
a & a + b \\
c & c + d \\
\end{pmatrix}.
$$

Comparing all four positions gives the system of conditions:

$$
\begin{cases}
a + c = a, \\
b + d = a + b, \\
c = c, \\
d = c + d.
\end{cases}
$$

* From the $(1, 1)$ and $(2, 2)$ entries: $a + c = a$ and $d = c + d$ both simplify to $c = 0$.
* From the $(1, 2)$ entry: $b + d = a + b$ simplifies to $d = a$.
* From the $(2, 1)$ entry: $c = c$ is satisfied identically.
* The parameter $b$ cancels out completely and can take any real value.

**Conditions and general form of $B$**

The matrices $A$ and $B$ commute ($AB = BA$) if and only if

$$
c = 0 \qquad \text{and} \qquad a = d,
$$

with $b$ arbitrary.

Substituting $c = 0$ and $d = a$ gives the general form of all matrices $B$ that commute with $A$:

$$
B =
\begin{pmatrix}
a & b \\
0 & a \\
\end{pmatrix}, \qquad a, b \in \mathbb{R}.
$$

Equivalently, every such matrix is a linear combination $B = aI + bN$, where $I = \begin{pmatrix} 1 & 0 \\ 0 & 1 \\ \end{pmatrix}$ and $N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \\ \end{pmatrix} = A - I$.