### Problem 14. Reconstructing Information from the Derivative

Given

$$f'(x) = (x - 1)(x + 2).$$

**Critical points.** Setting $f'(x) = 0$ gives $x_1 = -2$ and $x_2 = 1$.

**Monotonicity and extrema.** The quadratic $f'(x) = (x - 1)(x + 2)$ opens upward, so:

- On $(-\infty, -2)$: $f'(x) > 0$, so $f$ is strictly increasing.
- On $(-2, 1)$: $f'(x) < 0$, so $f$ is strictly decreasing.
- On $(1, \infty)$: $f'(x) > 0$, so $f$ is strictly increasing.

Therefore:

- $f$ has a local maximum at $x = -2$,
- $f$ has a local minimum at $x = 1$.

**Qualitative sketch.** The derivative determines the shape of $f$ up to an arbitrary vertical shift (constant of integration): the curve rises to a peak at $x = -2$, falls to a valley at $x = 1$, and then rises toward $\infty$.

```text
          y
          ^
       *  |  (local max at x = -2)
      / \ |
     /   \|      /
----+-----+-----+----> x
   -2     |    / 1
          |   *  (local min at x = 1)
```

**Verification for $g(x) = \frac{x^3}{3} + \frac{x^2}{2} - 2x$.**

Differentiating term by term:

$$
\begin{aligned}
g'(x) &= \frac{3x^2}{3} + \frac{2x}{2} - 2 \\
      &= x^2 + x - 2 \\
      &= (x - 1)(x + 2).
\end{aligned}
$$

Thus $g'(x) = f'(x)$ for all $x \in \mathbb{R}$.

**Comparison.** The specific function $g$ has the exact same intervals of monotonicity and the same extrema locations ($x = -2$ and $x = 1$) as the qualitative sketch. In addition, the formula fixes the vertical position of the graph:

$$
g(-2) = -\frac{8}{3} + 2 + 4 = \frac{10}{3}, \qquad g(1) = \frac{1}{3} + \frac{1}{2} - 2 = -\frac{7}{6}, \qquad g(0) = 0.
$$

---