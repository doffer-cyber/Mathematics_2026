### Problem 15. Find the Error in the Monotonicity Analysis

Given $f(x) = x^3 - 3x$ and $f'(x) = 3(x - 1)(x + 1)$.

**1. Identifying the error.**

Knowing only the zeros of $f'$ ($x = -1$ and $x = 1$) partitions the real line into three intervals—$(-\infty, -1)$, $(-1, 1)$, and $(1, \infty)$—on each of which $f'$ has a constant sign, but the zeros alone do not determine what those signs are.

The student reversed the sign of the upward-opening quadratic $f'(x) = 3(x - 1)(x + 1) = 3x^2 - 3$: because its leading coefficient is positive ($3 > 0$), it is **positive outside** its roots and **negative between** them, not the other way around.

**2. Correct sign chart for $f'(x)$.**

| Interval / point | $(-\infty, -1)$ | $-1$ | $(-1, 1)$ | $1$ | $(1, \infty)$ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Sign of $f'(x)$ | $+$ | $0$ | $-$ | $0$ | $+$ |
| Behavior of $f(x)$ | strictly increasing | local max | strictly decreasing | local min | strictly increasing |

**3. Correct monotonicity and extrema.**

- Strictly increasing on $(-\infty, -1)$ and on $(1, \infty)$.
- Strictly decreasing on $(-1, 1)$.
- Local maximum at $x = -1$, with $f(-1) = (-1)^3 - 3(-1) = 2$.
- Local minimum at $x = 1$, with $f(1) = 1^3 - 3(1) = -2$.

**4. Test points.**

- On $(-\infty, -1)$, choose $x = -2$:

$$
f'(-2) = 3(-2 - 1)(-2 + 1) = 3(-3)(-1) = 9 > 0.
$$

  This confirms that $f$ is strictly increasing on $(-\infty, -1)$.

- On $(-1, 1)$, choose $x = 0$:

$$
f'(0) = 3(0 - 1)(0 + 1) = 3(-1)(1) = -3 < 0.
$$

  This confirms that $f$ is strictly decreasing on $(-1, 1)$.

- On $(1, \infty)$, choose $x = 2$:

$$
f'(2) = 3(2 - 1)(2 + 1) = 3(1)(3) = 9 > 0.
$$

  This confirms that $f$ is strictly increasing on $(1, \infty)$.