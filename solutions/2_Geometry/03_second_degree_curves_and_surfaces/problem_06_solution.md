### Exercise 6. Shifted Ellipse

Reduce

$$4x^2+9y^2-16x+18y-11=0$$

to canonical form. Give the center and semiaxis lengths. Check that substituting the coordinates of the center into the left-hand side gives a value consistent with the form you obtained.

> **Why this exercise:** reinforces completing the square and recognizing a shift of the coordinate system.

---

#### Solution

**Reduction to canonical form**

Group the $x$-terms and $y$-terms and factor out the leading coefficients:

$$4(x^2 - 4x) + 9(y^2 + 2y) = 11$$

Complete the square inside each parenthesis:

$$\begin{aligned} 4(x^2 - 4x + 4) + 9(y^2 + 2y + 1) &= 11 + 4(4) + 9(1) \\ 4(x - 2)^2 + 9(y + 1)^2 &= 11 + 16 + 9 \\ 4(x - 2)^2 + 9(y + 1)^2 &= 36 \end{aligned}$$

Divide both sides by $36$:

$$\frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1$$

**Center and semiaxis lengths**

* **Center:** $(2, -1)$.
* **Semiaxis lengths:** $a = \sqrt{9} = 3$ (along $x$) and $b = \sqrt{4} = 2$ (along $y$).

**Consistency check at the center**

Before dividing by $36$, the original left-hand side can be written identically as:

$$4x^2 + 9y^2 - 16x + 18y - 11 = 4(x - 2)^2 + 9(y + 1)^2 - 36$$

Substituting the center $(x, y) = (2, -1)$ into the original left-hand side gives:

$$4(2)^2 + 9(-1)^2 - 16(2) + 18(-1) - 11 = 16 + 9 - 32 - 18 - 11 = -36$$

This equals $-36$, which matches $4(2 - 2)^2 + 9(-1 + 1)^2 - 36 = -36$, confirming that the constant term after completing the square is $36$.

---