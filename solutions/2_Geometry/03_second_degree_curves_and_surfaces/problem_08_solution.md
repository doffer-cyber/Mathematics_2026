### Exercise 8. Sphere

Reduce

$$x^2+y^2+z^2-4x+2y-6z-2=0$$

to canonical form. Find the center and radius. Give two points on the sphere and check them in the equation.

> **Why this exercise:** transfers the technique known from circles from two dimensions to three.

---

#### Solution

**Reduction to canonical form**

Group the terms by variable and move the constant to the right-hand side:

$$(x^2 - 4x) + (y^2 + 2y) + (z^2 - 6z) = 2$$

Complete the square for $x$, $y$, and $z$:

$$\begin{aligned} (x^2 - 4x + 4) + (y^2 + 2y + 1) + (z^2 - 6z + 9) &= 2 + 4 + 1 + 9 \\ (x - 2)^2 + (y + 1)^2 + (z - 3)^2 &= 16 \end{aligned}$$

**Center and radius**

Comparing with $(x - x_0)^2 + (y - y_0)^2 + (z - z_0)^2 = R^2$:

* **Center:** $C = (2, -1, 3)$.
* **Radius:** $R = \sqrt{16} = 4$.

**Two points on the sphere and verification**

Move $R = 4$ units from the center $(2, -1, 3)$ along the $x$-direction and the $z$-direction to obtain $P_1 = (6, -1, 3)$ and $P_2 = (2, -1, 7)$.

1. **Point $P_1 = (6, -1, 3)$:**
   * Canonical form:

$$(6 - 2)^2 + (-1 + 1)^2 + (3 - 3)^2 = 4^2 + 0 + 0 = 16$$

   * General form:

$$6^2 + (-1)^2 + 3^2 - 4(6) + 2(-1) - 6(3) - 2 = 36 + 1 + 9 - 24 - 2 - 18 - 2 = 0$$

2. **Point $P_2 = (2, -1, 7)$:**
   * Canonical form:

$$(2 - 2)^2 + (-1 + 1)^2 + (7 - 3)^2 = 0 + 0 + 4^2 = 16$$

   * General form:

$$2^2 + (-1)^2 + 7^2 - 4(2) + 2(-1) - 6(7) - 2 = 4 + 1 + 49 - 8 - 2 - 42 - 2 = 0$$

---