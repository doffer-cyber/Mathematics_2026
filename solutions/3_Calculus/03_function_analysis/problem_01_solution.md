# Function Analysis: Solutions

### Problem 1. A Cubic Polynomial

Consider the function

$$f(x) = x^3 - 3x^2 + 2.$$

**Domain.** The function is a polynomial, so its domain is $D = \mathbb{R}$.

**First derivative and critical points.** Differentiating gives

$$f'(x) = 3x^2 - 6x = 3x(x - 2).$$

Setting $f'(x) = 0$ yields two critical points:

$$x_1 = 0, \qquad x_2 = 2.$$

**Monotonicity.** Analyzing the sign of $f'(x) = 3x(x - 2)$ on the intervals determined by the critical points:

- For $x \in (-\infty, 0)$, $f'(x) > 0$, so $f$ is strictly increasing.
- For $x \in (0, 2)$, $f'(x) < 0$, so $f$ is strictly decreasing.
- For $x \in (2, \infty)$, $f'(x) > 0$, so $f$ is strictly increasing.

**Extrema.**

- At $x = 0$, $f'$ changes sign from positive to negative, so $f$ attains a local maximum:

$$f(0) = 0^3 - 3(0)^2 + 2 = 2.$$

- At $x = 2$, $f'$ changes sign from negative to positive, so $f$ attains a local minimum:

$$f(2) = 2^3 - 3(2)^2 + 2 = 8 - 12 + 2 = -2.$$

**Graph behavior.** As $x \to -\infty$, $f(x) \to -\infty$; as $x \to \infty$, $f(x) \to \infty$. The graph rises from $-\infty$ to the local maximum at $(0, 2)$, falls to the local minimum at $(2, -2)$, and rises toward $\infty$.

```text
          y
          ^
          |   (0, 2)
      2 --+----*
          |   / \
          |  /   \
----------+ /-----\-----> x
          |/   1   \   3
     -2 --+---------*
          |       (2, -2)
          |
```

---