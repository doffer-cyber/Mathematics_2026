### Exercise 15. Recognition and Sketch Without a Given Name

Consider the two equations:

$$
4x^2+9y^2-8x+36y+4=0,
$$

$$
4x^2+y^2=z^2.
$$

For the first equation, reduce it to canonical form, recognize the curve, give its most important features, and make a sketch.

For the second equation, do not begin by using a ready-made name for the surface. First describe the cross-sections $z=c$ and the cross-sections by the planes $x=0$ and $y=0$, paying attention to the different scales along the axes. Only then identify the surface and make a sketch.

> **Why this exercise:** tests transfer of the two main mechanisms of the set—moving to canonical form and recognizing an object from its cross-sections.

---

#### Solution

#### Part 1: Planar curve $4x^2 + 9y^2 - 8x + 36y + 4 = 0$

**Reduction to canonical form**

Group the $x$-terms and $y$-terms and move the constant to the right-hand side:

$$
4(x^2 - 2x) + 9(y^2 + 4y) = -4
$$

Complete the square for each variable:

$$
\begin{aligned}
4(x^2 - 2x + 1) + 9(y^2 + 4y + 4) &= -4 + 4(1) + 9(4) \\
4(x - 1)^2 + 9(y + 2)^2 &= 36
\end{aligned}
$$

Divide both sides by $36$:

$$
\frac{(x - 1)^2}{9} + \frac{(y + 2)^2}{4} = 1
$$

**Recognition and key features**

* **Type of curve:** shifted **ellipse** with horizontal major axis.
* **Center:** $C = (1, -2)$.
* **Semiaxes:** $a = \sqrt{9} = 3$ (horizontal) and $b = \sqrt{4} = 2$ (vertical).
* **Vertices:** $(1 \pm 3, -2)$, which are $(-2, -2)$ and $(4, -2)$.
* **Co-vertices:** $(1, -2 \pm 2)$, which are $(1, -4)$ and $(1, 0)$ (tangent to the $x$-axis at $(1, 0)$).
* **Focal distance:** $c = \sqrt{a^2 - b^2} = \sqrt{9 - 4} = \sqrt{5}$.
* **Foci:** $(1 \pm \sqrt{5}, -2)$.

**Sketch**

```text
          y
          ^
          0   * (1,0)
  --------+---+--------+---> x
 -2       0   1        4
    *         |      *
  * (-2,-2)   C    (4,-2) *
    *         |      *
          -4  * (1,-4)
```

---

#### Part 2: Surface $4x^2 + y^2 = z^2$

**Analysis of cross-sections**

1. **Horizontal cross-sections $z = c$:**
   * For $c = 0$: $4x^2 + y^2 = 0$, whose only real solution is $(0, 0, 0)$ (a **single point** at the origin).
   * For $c \neq 0$: dividing $4x^2 + y^2 = c^2$ by $c^2$ yields

$$
\frac{x^2}{(c/2)^2} + \frac{y^2}{c^2} = 1
$$

   Each horizontal slice is an **ellipse** centered on the $z$-axis with semiaxes $a_x = \frac{|c|}{2}$ along the $x$-axis and $b_y = |c|$ along the $y$-axis. The ellipse is twice as wide in the $y$-direction as in the $x$-direction, and its dimensions scale linearly with $|c|$.

2. **Cross-section by the plane $x = 0$:**
   Setting $x = 0$ gives:

$$
y^2 = z^2 \implies z = \pm y
$$

   In the $yz$-plane, the cross-section consists of **two intersecting lines** with slopes $\pm 1$.

3. **Cross-section by the plane $y = 0$:**
   Setting $y = 0$ gives:

$$
4x^2 = z^2 \implies z = \pm 2x
$$

   In the $xz$-plane, the cross-section consists of **two intersecting lines** with steeper slopes $\pm 2$.

**Identification of the surface**

Because every vertical slice through the $z$-axis consists of straight lines meeting at $(0, 0, 0)$ and every horizontal slice $z = c \neq 0$ is an ellipse whose semiaxes grow proportionally to $|c|$, the surface is an **elliptic double cone** centered at the origin with its axis along the $z$-axis (compressed by a factor of $2$ along the $x$-axis relative to the $y$-axis).

**Sketch**

```text
              z
              ^
        . * * * * * .
       *      |      *
         *    |    *
           *  |  *
             *|*  (0,0,0)
      --------+--------> y
             *|*
           *  |  *
         *    |    *
       *      |      *
        . * * * * * .
```