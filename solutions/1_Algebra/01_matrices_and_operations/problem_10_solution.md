### Exercise 9. Composing Transformations

Let

$$
S=
\begin{pmatrix}
2 & 0 \\
0 & 1 \\
\end{pmatrix},\qquad R=
\begin{pmatrix}
0 & -1 \\
1 & 0 \\
\end{pmatrix}.
$$

The matrix $S$ describes nonuniform scaling, while $R$ describes a $90^\circ$ counterclockwise rotation.
For

$$
x=
\begin{pmatrix}
1 \\
2 \\
\end{pmatrix}
$$

compute $RSx$ and $SRx$. Compare the results and explain geometrically why the order of these transformations matters.

> **Why this exercise:** interprets matrix multiplication as composition of transformations.

---

#### Solution

**Computation of $RSx$ (scale first, then rotate)**

First apply $S$ to $x$:

$$
Sx =
\begin{pmatrix}
2 & 0 \\
0 & 1 \\
\end{pmatrix}
\begin{pmatrix}
1 \\
2 \\
\end{pmatrix}
=
\begin{pmatrix}
2 \\
2 \\
\end{pmatrix}
$$

Next apply $R$ to $Sx$:

$$
RSx = R(Sx) =
\begin{pmatrix}
0 & -1 \\
1 & 0 \\
\end{pmatrix}
\begin{pmatrix}
2 \\
2 \\
\end{pmatrix}
=
\begin{pmatrix}
-2 \\
2 \\
\end{pmatrix}
$$

**Computation of $SRx$ (rotate first, then scale)**

First apply $R$ to $x$:

$$
Rx =
\begin{pmatrix}
0 & -1 \\
1 & 0 \\
\end{pmatrix}
\begin{pmatrix}
1 \\
2 \\
\end{pmatrix}
=
\begin{pmatrix}
-2 \\
1 \\
\end{pmatrix}
$$

Next apply $S$ to $Rx$:

$$
SRx = S(Rx) =
\begin{pmatrix}
2 & 0 \\
0 & 1 \\
\end{pmatrix}
\begin{pmatrix}
-2 \\
1 \\
\end{pmatrix}
=
\begin{pmatrix}
-4 \\
1 \\
\end{pmatrix}
$$

**Comparison and geometric explanation**

The resulting vectors differ:

$$
RSx =
\begin{pmatrix}
-2 \\
2 \\
\end{pmatrix}
\neq
\begin{pmatrix}
-4 \\
1 \\
\end{pmatrix}
= SRx.
$$

Geometrically, $S$ stretches coordinates by a factor of $2$ strictly along the **horizontal ($x$) axis** while leaving the vertical ($y$) coordinate unchanged:

* In $RSx$, the original $x$-coordinate ($1$) is doubled first to $2$, and the subsequent $90^\circ$ counterclockwise rotation maps that doubled horizontal component onto the vertical axis, yielding $(-2, 2)$.
* In $SRx$, the rotation occurs first, moving the original $y$-coordinate ($2$) onto the negative $x$-axis as $-2$. The horizontal stretch $S$ then doubles that new $x$-coordinate to $-4$, yielding $(-4, 1)$.

Because $S$ acts anisotropically (stretching one coordinate axis differently from the other), rotating before scaling changes which geometric component of the vector lies along the stretched axis.

---