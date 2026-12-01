### Exercise 11. Two Similar Surfaces

Compare

$$x^2+y^2-z^2=1$$

and

$$x^2+y^2-z^2=-1.$$

For several values $z=c$, check whether the cross-section exists and what its radius is. Based on this, describe qualitatively the difference between the surfaces and make sketches.

> **Why this exercise:** teaches how to recognize the shape of a surface from cross-sections instead of from a memorized catalog of names.

---

#### Solution

**1. First surface: $x^2 + y^2 - z^2 = 1$**

Rewriting the cross-section at $z = c$ gives:

$$x^2 + y^2 = 1 + c^2$$

Since $1 + c^2 \ge 1 > 0$ for every real $c$, the cross-section always exists and is a circle of radius $r(c) = \sqrt{1 + c^2}$.

| Plane $z = c$ | Equation of cross-section | Exists? | Radius $r(c)$ |
| :--- | :--- | :--- | :--- |
| $z = 0$ | $x^2 + y^2 = 1$ | Yes | $1$ |
| $z = \pm 1$ | $x^2 + y^2 = 2$ | Yes | $\sqrt{2} \approx 1.41$ |
| $z = \pm 2$ | $x^2 + y^2 = 5$ | Yes | $\sqrt{5} \approx 2.24$ |
| $z = \pm 3$ | $x^2 + y^2 = 10$ | Yes | $\sqrt{10} \approx 3.16$ |

**2. Second surface: $x^2 + y^2 - z^2 = -1$**

Rewriting the cross-section at $z = c$ gives:

$$x^2 + y^2 = c^2 - 1$$

The cross-section exists in $\mathbb{R}^3$ only when $c^2 - 1 \ge 0$, meaning $\vert{}c\vert{} \ge 1$.

| Plane $z = c$ | Equation of cross-section | Exists? | Radius $r(c)$ |
| :--- | :--- | :--- | :--- |
| $z = 0$ | $x^2 + y^2 = -1$ | No | — |
| $z = \pm 0.5$ | $x^2 + y^2 = -0.75$ | No | — |
| $z = \pm 1$ | $x^2 + y^2 = 0$ | Yes (point) | $0$ |
| $z = \pm 2$ | $x^2 + y^2 = 3$ | Yes | $\sqrt{3} \approx 1.73$ |
| $z = \pm 3$ | $x^2 + y^2 = 8$ | Yes | $\sqrt{8} \approx 2.83$ |

**Qualitative difference**

* $x^2 + y^2 - z^2 = 1$ is a **hyperboloid of one sheet**: it is a single connected tubular surface extending across all heights $z \in \mathbb{R}$, with a narrowest circular waist of radius $1$ at $z = 0$.
* $x^2 + y^2 - z^2 = -1$ is a **hyperboloid of two sheets**: there is an empty gap for $-1 < z < 1$, separating the surface into two disconnected bowl-like components (for $z \ge 1$ and $z \le -1$) with vertices at $(0, 0, 1)$ and $(0, 0, -1)$.

**Sketches**

```text
  x^2 + y^2 - z^2 = 1              x^2 + y^2 - z^2 = -1
    (One sheet)                        (Two sheets)

     . * * * * .                        . * * * * .
    *     |     *                        *   |   *
     *    |    *                          *  |  *
      * * * * *                            * | *
      *   |   *                              *  (0,0,1)
  ----+---+-------+--> y             --------+-------> y
      *   |   *                              *  (0,0,-1)
      * * * * *                            * | *
     *    |    *                          *  |  *
    *     |     *                        *   |   *
     . * * * * .                        . * * * * .
```

---