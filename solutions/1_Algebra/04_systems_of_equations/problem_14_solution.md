### Exercise 14. A Small Change in the Right-Hand Side

Compare the systems

$$
\begin{cases}
x+y=2, \\
2x-y=1, \\
3x=3
\end{cases}
$$

and

$$
\begin{cases}
x+y=2, \\
2x-y=1, \\
3x=3.1.
\end{cases}
$$

Check the consistency of each system and explain why a small change in one number can change the type of the system.

> **Why this exercise:** shows the difference between a consistent and an inconsistent system without introducing new theory.

---

#### Solution

**1. First system**

$$
\begin{cases}
x + y = 2, \\
2x - y = 1, \\
3x = 3.
\end{cases}
$$

Adding the first two equations gives $(x + y) + (2x - y) = 2 + 1$, which simplifies to $3x = 3$, or $x = 1$. Substituting $x = 1$ into $x + y = 2$ gives $y = 1$. Checking the third equation:

$$
3(1) = 3.
$$

All three equations hold simultaneously, so the first system is **consistent** with the unique solution $(x, y) = (1, 1)$.

**2. Second system**

$$
\begin{cases}
x + y = 2, \\
2x - y = 1, \\
3x = 3.1.
\end{cases}
$$

The first two equations uniquely determine $3x = 3$, so $x = 1$ and $y = 1$. However, the third equation requires $3x = 3.1$, which produces the contradiction

$$
3 = 3.1.
$$

Therefore, the second system is **inconsistent** (has **no solution**).

**Why a small change alters the type of the system**

The system has $3$ equations in only $2$ unknowns ($x$ and $y$), making it overdetermined. The first two equations represent two non-parallel lines in the plane that already intersect at a single point $(1, 1)$. For a third equation to be satisfied simultaneously, its line must pass through that exact intersection point $(1, 1)$, which requires the right-hand side of $3x = b_3$ to equal $b_3 = 3$ precisely. Changing $3$ to $3.1$ shifts the third line $x = \frac{3.1}{3}$ slightly away from $(1, 1)$, so the three lines no longer share a common point of intersection.

---