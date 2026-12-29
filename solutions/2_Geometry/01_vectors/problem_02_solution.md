### Exercise 2. Distance as the Length of a Vector

Given the points $A = (1, 2, 3)$ and $B = (4, -2, 6)$:

**1. Construction of $\overrightarrow{AB}$.** Subtracting the coordinates of $A$ from those of $B$:

$$
\overrightarrow{AB} = B - A = (4 - 1, -2 - 2, 6 - 3) = (3, -4, 3).
$$

**2. Length of $\overrightarrow{AB}$.** Computing the Euclidean norm:

$$
\begin{aligned}
\|\overrightarrow{AB}\| &= \sqrt{3^2 + (-4)^2 + 3^2} \\
                        &= \sqrt{9 + 16 + 9} \\
                        &= \sqrt{34}.
\end{aligned}
$$

**3. Distance using the coordinate formula.**

$$
\begin{aligned}
d(A, B) &= \sqrt{(x_B - x_A)^2 + (y_B - y_A)^2 + (z_B - z_A)^2} \\
        &= \sqrt{(4 - 1)^2 + (-2 - 2)^2 + (6 - 3)^2} \\
        &= \sqrt{3^2 + (-4)^2 + 3^2} \\
        &= \sqrt{34}.
\end{aligned}
$$

**4. Why both calculations give the same result.** The coordinate distance formula computes the length of the displacement vector from $A$ to $B$. The differences $x_B - x_A$, $y_B - y_A$, and $z_B - z_A$ are exactly the components of $\overrightarrow{AB}$, so taking the square root of the sum of their squares is identical to computing $\|\overrightarrow{AB}\|$.

---