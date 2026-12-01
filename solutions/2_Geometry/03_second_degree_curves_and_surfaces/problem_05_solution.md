### Exercise 5. Hyperbola and Asymptotes

For

$$\frac{x^2}{16}-\frac{y^2}{9}=1,$$

find the intercepts with the $x$-axis, the asymptotes, and make a sketch. Explain why the asymptotes describe the behavior of the curve far from the center.

> **Why this exercise:** shows the role of asymptotes in understanding the global shape of a hyperbola.

---

#### Solution

**Intercepts with the $x$-axis**

Set $y = 0$:

$$\frac{x^2}{16} = 1 \implies x = \pm 4$$

The $x$-intercepts (vertices) are $(-4, 0)$ and $(4, 0)$. (There are no $y$-intercepts because setting $x = 0$ yields $-\frac{y^2}{9} = 1$, which has no real solutions.)

**Asymptotes**

From $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$, we have $a = \sqrt{16} = 4$ and $b = \sqrt{9} = 3$. Setting the right-hand side to $0$ gives the equations of the asymptotes:

$$\frac{x^2}{16} - \frac{y^2}{9} = 0 \implies y = \pm \frac{3}{4}x$$

**Behavior far from the center**

Solving the hyperbola equation for $y$ gives:

$$y = \pm \frac{3}{4}\sqrt{x^2 - 16} = \pm \frac{3}{4}\vert{}x\vert{}\sqrt{1 - \frac{16}{x^2}}$$

As $\vert{}x\vert{} \to \infty$, the term $\frac{16}{x^2}$ approaches $0$, so $\sqrt{1 - \frac{16}{x^2}} \to 1$. Consequently, the difference between the $y$-coordinates of the hyperbola and the lines $y = \pm \frac{3}{4}x$ approaches $0$, meaning the curve approaches the asymptotes arbitrarily closely far from the origin.

**Sketch**

```text
          \       y       /
        *  \      ^      /  *
          * \     |     / *
            *\    |    /*
------------+*----+----*+------------> x
           -4     0     4
            */    |    \*
          * /     |     \ *
        *  /      |      \  *
          /               \
```

---