### Exercise 2. Circle by Completing the Square

Reduce

$$x^2+y^2-6x+4y-3=0$$

to canonical form. Find the center and radius, then substitute two simple points from the circle into both forms of the equation.

> **Why this exercise:** practices completing the square as a transition from a general equation to the geometry of the object.

---

#### Solution

**Reduction to canonical form**

Group the $x$-terms and $y$-terms separately and move the constant term to the right-hand side:

$$(x^2 - 6x) + (y^2 + 4y) = 3$$

Complete the square for each variable by adding $\left(\frac{-6}{2}\right)^2 = 9$ and $\left(\frac{4}{2}\right)^2 = 4$ to both sides:

$$\begin{aligned} (x^2 - 6x + 9) + (y^2 + 4y + 4) &= 3 + 9 + 4 \\ (x - 3)^2 + (y + 2)^2 &= 16 \end{aligned}$$

**Center and radius**

Comparing with the canonical equation $(x - h)^2 + (y - k)^2 = r^2$:

* **Center:** $C = (3, -2)$.
* **Radius:** $r = \sqrt{16} = 4$.

**Verification with two simple points**

Choose two points lying $r = 4$ units horizontally from the center $(3, -2)$: $P_1 = (7, -2)$ and $P_2 = (-1, -2)$.

1. **Point $P_1 = (7, -2)$:**
   * Canonical form:

$$(7 - 3)^2 + (-2 + 2)^2 = 4^2 + 0^2 = 16$$

   * General form:

$$7^2 + (-2)^2 - 6(7) + 4(-2) - 3 = 49 + 4 - 42 - 8 - 3 = 0$$

2. **Point $P_2 = (-1, -2)$:**
   * Canonical form:

$$(-1 - 3)^2 + (-2 + 2)^2 = (-4)^2 + 0^2 = 16$$

   * General form:

$$(-1)^2 + (-2)^2 - 6(-1) + 4(-2) - 3 = 1 + 4 + 6 - 8 - 3 = 0$$

Both points satisfy both forms of the equation.

---