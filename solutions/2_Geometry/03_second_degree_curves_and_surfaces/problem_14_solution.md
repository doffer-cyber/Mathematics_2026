### Exercise 14. Cone and Cylinder

Compare

$$
x^2+y^2=z^2
$$

and

$$
x^2+y^2=4.
$$

For each surface, describe the cross-sections $z=c$, $x=0$, and $y=0$, make a sketch, and explain why the radius of the cross-section depends on $z$ in the first case but is constant in the second.

> **Why this exercise:** teaches how to distinguish a cone from a cylinder by the behavior of their cross-sections.

---

#### Solution

**1. Circular cone: $x^2 + y^2 = z^2$**

* **Cross-sections $z = c$:** $x^2 + y^2 = c^2$.
  * For $c \neq 0$: a **circle** of radius $r(c) = \vert{}c\vert{}$.
  * For $c = 0$: a single point at the apex $(0, 0, 0)$.
* **Cross-section $x = 0$:** $y^2 = z^2 \implies z = \pm y$, a pair of intersecting lines through the origin in the $yz$-plane.
* **Cross-section $y = 0$:** $x^2 = z^2 \implies z = \pm x$, a pair of intersecting lines through the origin in the $xz$-plane.

**2. Circular cylinder: $x^2 + y^2 = 4$**

* **Cross-sections $z = c$:** $x^2 + y^2 = 4$, a **circle** of constant radius $r = 2$ for every $c \in \mathbb{R}$.
* **Cross-section $x = 0$:** $y^2 = 4 \implies y = \pm 2$, two parallel vertical lines in the $yz$-plane.
* **Cross-section $y = 0$:** $x^2 = 4 \implies x = \pm 2$, two parallel vertical lines in the $xz$-plane.

**Why the radius behavior differs**

In $x^2 + y^2 = z^2$, the variable $z$ appears explicitly in the equation, coupling the horizontal distance $\sqrt{x^2 + y^2}$ from the $z$-axis linearly to the height $|z|$ ($r = \vert{}z\vert{}$). In $x^2 + y^2 = 4$, the variable $z$ does not appear in the equation at all; therefore, any point $(x, y, z)$ satisfying $x^2 + y^2 = 4$ belongs to the surface regardless of its $z$-coordinate, keeping the radius fixed at $2$ at every height.

**Sketches**

```text
       Cone: x^2 + y^2 = z^2          Cylinder: x^2 + y^2 = 4

            . * * * * .                     . * * * * .
             *   |   *                      *    |    *
              *  |  *                       *    |    *
               * | *                        *    |    *
                 *   (0,0,0)            ----+----+----+----> y
               * | *                        *    |    *
              *  |  *                       *    |    *
             *   |   *                      *    |    *
            . * * * * .                     . * * * * .
```

---