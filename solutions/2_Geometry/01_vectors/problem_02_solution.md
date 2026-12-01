### Exercise 2. Distance as the Length of a Vector

The points are $A=(1,2,3)$ and $B=(4,-2,6)$.

1. Construct $\overrightarrow{AB}$.
2. Compute its length.
3. Compute the distance between the points using the coordinate formula.
4. Explain why both calculations give the same result.

> **Why this exercise:** shows that the point-distance formula comes directly from the length of a difference vector.

---

#### Solution

**1. Construction of $\overrightarrow{AB}$**

Subtract the coordinates of the initial point $A$ from the terminal point $B$:

$$
\overrightarrow{AB} = (4 - 1, -2 - 2, 6 - 3) = (3, -4, 3)
$$

**2. Length of $\overrightarrow{AB}$**

Compute the Euclidean norm of $\overrightarrow{AB}$:

$$
\left\|\overrightarrow{AB}\right\| = \sqrt{3^2 + (-4)^2 + 3^2} = \sqrt{9 + 16 + 9} = \sqrt{34}
$$

**3. Distance via the coordinate formula**

Apply the three-dimensional distance formula between $A = (x_1, y_1, z_1)$ and $B = (x_2, y_2, z_2)$:

$$
\begin{aligned}
d(A, B) &= \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2 + (z_2 - z_1)^2} \\
        &= \sqrt{(4 - 1)^2 + (-2 - 2)^2 + (6 - 3)^2} \\
        &= \sqrt{9 + 16 + 9} \\
        &= \sqrt{34}
\end{aligned}
$$

**4. Equivalence of the two calculations**

The displacement vector $\overrightarrow{AB}$ is defined by the coordinate differences $\Delta x = x_2 - x_1$, $\Delta y = y_2 - y_1$, and $\Delta z = z_2 - z_1$. Computing $\left\|\overrightarrow{AB}\right\| = \sqrt{(\Delta x)^2 + (\Delta y)^2 + (\Delta z)^2}$ applies the Pythagorean theorem in three dimensions to those exact coordinate differences, which is identical to the coordinate distance formula.

---