### Problem 11. A Parameter and the Number of Extrema

Consider the family of cubic polynomials

$$f_a(x) = x^3 - 3ax, \qquad a \in \mathbb{R}.$$

**Domain.** For every $a \in \mathbb{R}$, the domain is $D = \mathbb{R}$.

**First derivative.** Differentiating with respect to $x$ gives

$$f_a'(x) = 3x^2 - 3a = 3(x^2 - a).$$

**Second derivative.**

$$f_a''(x) = 6x.$$

**Parameter cases.** The critical points satisfy $x^2 = a$. The number of real solutions depends on the sign of $a$.

**Case 1: $a < 0$.**

- Since $x^2 \ge 0 > a$, the equation $x^2 = a$ has no real solutions.
- There are $0$ critical points.
- For all $x \in \mathbb{R}$, $f_a'(x) = 3(x^2 - a) > 0$.
- The function $f_a$ is strictly increasing on $\mathbb{R}$ and has no local extrema.

**Case 2: $a = 0$.**

- The equation $x^2 = 0$ has a single solution $x = 0$ (a double root of $f_0'$).
- There is $1$ critical point: $x = 0$.
- Here $f_0(x) = x^3$ and $f_0'(x) = 3x^2 \ge 0$ for all $x \in \mathbb{R}$, vanishing only at $x = 0$.
- Since $f_0'$ does not change sign across $x = 0$, the point $(0, 0)$ is a horizontal inflection point (saddle point), not a local extremum. The function $f_0$ is strictly increasing on $\mathbb{R}$.

**Case 3: $a > 0$.**

- The equation $x^2 = a$ has two distinct real solutions:

$$x_1 = -\sqrt{a}, \qquad x_2 = \sqrt{a}.$$

- There are $2$ critical points.
- Using the sign of $f_a'(x) = 3(x + \sqrt{a})(x - \sqrt{a})$ (or the second derivative test $f_a''(\pm\sqrt{a}) = \pm 6\sqrt{a}$):
  - At $x_1 = -\sqrt{a}$, $f_a''(-\sqrt{a}) = -6\sqrt{a} < 0$, so $f_a$ attains a local maximum:

$$f_a(-\sqrt{a}) = (-\sqrt{a})^3 - 3a(-\sqrt{a}) = 2a\sqrt{a}.$$

  - At $x_2 = \sqrt{a}$, $f_a''(\sqrt{a}) = 6\sqrt{a} > 0$, so $f_a$ attains a local minimum:

$$f_a(\sqrt{a}) = (\sqrt{a})^3 - 3a(\sqrt{a}) = -2a\sqrt{a}.$$

- Monotonicity: $f_a$ is strictly increasing on $(-\infty, -\sqrt{a})$, strictly decreasing on $(-\sqrt{a}, \sqrt{a})$, and strictly increasing on $(\sqrt{a}, \infty)$.

**Why the structure of the graph changes.** The derivative $f_a'(x) = 3x^2 - 3a$ is an upward-opening parabola whose vertex is $(0, -3a)$. As $a$ increases across $0$, this vertex crosses the $x$-axis from above ($-3a > 0$) to below ($-3a < 0$). That transition determines whether $f_a'$ stays strictly positive, touches zero tangentially, or changes sign twice—corresponding to zero, one, or two critical points.

---