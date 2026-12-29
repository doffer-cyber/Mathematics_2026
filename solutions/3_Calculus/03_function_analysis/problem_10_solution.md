### Problem 10. Complete Function Analysis

Consider the function

$$f(x) = \frac{x}{x^2 + 1}.$$

**1. Domain.** Since $x^2 + 1 \ge 1 > 0$ for all $x \in \mathbb{R}$, the domain is $D = \mathbb{R}$.

**2. Symmetry.** Computing $f(-x)$:

$$f(-x) = \frac{-x}{(-x)^2 + 1} = -\frac{x}{x^2 + 1} = -f(x).$$

Thus $f$ is an odd function, and its graph is symmetric with respect to the origin $(0, 0)$.

**3. Zeros.** Setting $f(x) = 0$ gives $x = 0$. The only zero (and $y$-intercept) is $(0, 0)$.

**4. Limits and asymptotes.** There are no vertical asymptotes because $f$ is continuous on $\mathbb{R}$. At infinity:

$$\lim_{x \to \pm\infty} \frac{x}{x^2 + 1} = \lim_{x \to \pm\infty} \frac{1/x}{1 + 1/x^2} = 0.$$

Thus the line $y = 0$ is a horizontal asymptote as $x \to \pm\infty$.

**5. First derivative, monotonicity, and extrema.** Applying the quotient rule:

$$\begin{aligned} f'(x) &= \frac{1 \cdot (x^2 + 1) - x \cdot (2x)}{(x^2 + 1)^2} \\ &= \frac{1 - x^2}{(x^2 + 1)^2} = \frac{(1 - x)(1 + x)}{(x^2 + 1)^2}. \end{aligned}$$

The critical points are $x = -1$ and $x = 1$. Since $(x^2 + 1)^2 > 0$:

- On $(-\infty, -1)$: $f'(x) < 0$, so $f$ is strictly decreasing.
- On $(-1, 1)$: $f'(x) > 0$, so $f$ is strictly increasing.
- On $(1, \infty)$: $f'(x) < 0$, so $f$ is strictly decreasing.

Extrema:

- Global minimum at $x = -1$: $f(-1) = -\frac{1}{2}$.
- Global maximum at $x = 1$: $f(1) = \frac{1}{2}$.

**6. Second derivative and convexity.** Differentiating $f'(x)$:

$$\begin{aligned} f''(x) &= \frac{-2x(x^2 + 1)^2 - (1 - x^2) \cdot 2(x^2 + 1)(2x)}{(x^2 + 1)^4} \\ &= \frac{2x\bigl(-(x^2 + 1) - 2(1 - x^2)\bigr)}{(x^2 + 1)^3} \\ &= \frac{2x(x^2 - 3)}{(x^2 + 1)^3}. \end{aligned}$$

Setting $f''(x) = 0$ gives $x = -\sqrt{3}$, $x = 0$, and $x = \sqrt{3}$. Sign analysis of $f''(x)$:

- On $(-\infty, -\sqrt{3})$: $f''(x) < 0$, so $f$ is concave (concave down).
- On $(-\sqrt{3}, 0)$: $f''(x) > 0$, so $f$ is convex (concave up).
- On $(0, \sqrt{3})$: $f''(x) < 0$, so $f$ is concave (concave down).
- On $(\sqrt{3}, \infty)$: $f''(x) > 0$, so $f$ is convex (concave up).

The inflection points are

$$\left(-\sqrt{3}, -\frac{\sqrt{3}}{4}\right), \qquad (0, 0), \qquad \left(\sqrt{3}, \frac{\sqrt{3}}{4}\right).$$

**7. Sketch.**

```text
               y
               ^
    1/2 -------+-------* (1, 1/2)
               |      / \
               |     /   o (sqrt(3), sqrt(3)/4)
               |    /     \____
---------------+---*-----------> x
               |  (0,0)
               |  /
    -sqrt(3)/4 o /
               |/
   -1/2 -------* (-1, -1/2)
```