### Exercise 15. Classifying Three Systems

For each of the following systems, perform only as much elimination as necessary to recognize its type:

**System 1**

$$
\begin{cases}
x+y=2, \\
x-y=0,
\end{cases}
$$

**System 2**

$$
\begin{cases}
x+y=2, \\
2x+2y=4,
\end{cases}
$$

**System 3**

$$
\begin{cases}
x+y=2, \\
2x+2y=5.
\end{cases}
$$

For each, justify the classification: one solution, infinitely many solutions, or no solution.

> **Why this exercise:** brings together the three basic cases and requires recognizing them from the structure after elimination.

---

#### Solution

**System 1**

$$
\begin{cases}
x + y = 2, \\
x - y = 0.
\end{cases}
$$

Subtract row $1$ from row $2$ ($R_2 \leftarrow R_2 - R_1$):

$$
\begin{cases}
x + y = 2, \\
-2y = -2.
\end{cases}
$$

* **Classification:** **one solution**.
* **Justification:** Both variables $x$ and $y$ have nonzero pivot coefficients ($1$ and $-2$), leaving no free variables and no contradictory equations. Back-substitution uniquely determines $y = 1$ and $x = 1$.

---

**System 2**

$$
\begin{cases}
x + y = 2, \\
2x + 2y = 4.
\end{cases}
$$

Subtract twice row $1$ from row $2$ ($R_2 \leftarrow R_2 - 2R_1$):

$$
\begin{cases}
x + y = 2, \\
0 = 0.
\end{cases}
$$

* **Classification:** **infinitely many solutions**.
* **Justification:** The second equation reduces to the tautology $0 = 0$, leaving a single non-trivial equation $x + y = 2$ in two unknowns. Consequently, $y = t \in \mathbb{R}$ can be chosen freely, giving infinitely many solutions $(x, y) = (2 - t, t)$.

---

**System 3**

$$
\begin{cases}
x + y = 2, \\
2x + 2y = 5.
\end{cases}
$$

Subtract twice row $1$ from row $2$ ($R_2 \leftarrow R_2 - 2R_1$):

$$
\begin{cases}
x + y = 2, \\
0 = 1.
\end{cases}
$$

* **Classification:** **no solution**.
* **Justification:** Elimination produces the false statement $0 = 1$, which cannot be satisfied by any real values of $x$ and $y$. The system is inconsistent.