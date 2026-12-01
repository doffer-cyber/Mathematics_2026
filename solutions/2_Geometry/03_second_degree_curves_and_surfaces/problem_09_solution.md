### Exercise 9. Ellipsoid and Its Cross-Sections

Consider

$$\frac{x^2}{9}+\frac{y^2}{4}+\frac{z^2}{16}=1.$$

Give the semiaxis lengths, describe the cross-section $z=0$, and explain how the cross-sections $z=c$ change for $\vert{}c\vert{}<4$.

> **Why this exercise:** teaches how to understand a 3D surface through a family of simpler 2D cross-sections.

---

#### Solution

**Semiaxis lengths**

Comparing with $\frac{x^2}{a^2}+\frac{y^2}{b^2}+\frac{z^2}{c^2}=1$:

* Along the $x$-axis: $a = \sqrt{9} = 3$.
* Along the $y$-axis: $b = \sqrt{4} = 2$.
* Along the $z$-axis: $c_{\mathrm{axis}} = \sqrt{16} = 4$.

**Cross-section $z = 0$**

Setting $z = 0$ gives the equation in the $xy$-plane:

$$\frac{x^2}{9} + \frac{y^2}{4} = 1$$

This is an **ellipse** centered at $(0, 0, 0)$ with semiaxes $3$ along the $x$-axis and $2$ along the $y$-axis.

**Behavior of cross-sections $z = c$ for $\vert{}c\vert{} < 4$**

Substituting $z = c$ yields:

$$\frac{x^2}{9} + \frac{y^2}{4} = 1 - \frac{c^2}{16}$$

For $\vert{}c\vert{} < 4$, the right-hand side $k(c) = 1 - \frac{c^2}{16}$ is strictly positive ($0 < k(c) \le 1$). Dividing through by $k(c)$ gives:

$$\frac{x^2}{9\left(1 - \frac{c^2}{16}\right)} + \frac{y^2}{4\left(1 - \frac{c^2}{16}\right)} = 1$$

* Every horizontal slice for $\vert{}c\vert{} < 4$ is an **ellipse** with semiaxes $a(c) = 3\sqrt{1 - \frac{c^2}{16}}$ and $b(c) = 2\sqrt{1 - \frac{c^2}{16}}$.
* Because the ratio $\frac{a(c)}{b(c)} = \frac{3}{2}$ is independent of $c$, all cross-sections are geometrically similar ellipses.
* The ellipse is largest at $c = 0$ (semiaxes $3$ and $2$) and shrinks continuously as $\vert{}c\vert{}$ increases toward $4$, collapsing to single points $(0, 0, 4)$ and $(0, 0, -4)$ when $c = \pm 4$.

---
