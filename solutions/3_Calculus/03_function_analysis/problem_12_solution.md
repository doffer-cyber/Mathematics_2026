### Problem 12. A Function with an Absolute Value

Consider the function

$$f(x) = \vert{}x^2 - 4\vert{}.$$

**Step 1. Analysis and sketch of $g(x) = x^2 - 4$.**

The auxiliary function $g(x) = x^2 - 4$ is an upward-opening parabola with:

- vertex (global minimum) at $(0, -4)$,
- zeros at $x = -2$ and $x = 2$,
- $g(x) > 0$ on $(-\infty, -2) \cup (2, \infty)$,
- $g(x) < 0$ on $(-2, 2)$.

```text
          y
          ^
    \     |     /
     \    |    /
------+---+---+------> x
     -2   |   2
       \  |  /
        \_*_/  (0, -4)
```

**Step 2. Effect of the absolute value.**

Applying the absolute value leaves the graph unchanged where $g(x) \ge 0$ and reflects the portion where $g(x) < 0$ across the $x$-axis:

$$f(x) = \begin{cases} x^2 - 4, & x \le -2, \\ 4 - x^2, & -2 < x < 2, \\ x^2 - 4, & x \ge 2. \end{cases}$$

The vertex $(0, -4)$ is reflected to $(0, 4)$, which becomes a local maximum of $f$, while $(-2, 0)$ and $(2, 0)$ become global minima.

```text
          y
          ^
    \    _*_    /   (0, 4)
     \  /   \  /
      \/     \/
------+-------+------> x
     -2       2
```

**Step 3. Points of non-differentiability and geometric justification.**

Differentiating each branch yields

$$f'(x) = \begin{cases} 2x, & x < -2, \\ -2x, & -2 < x < 2, \\ 2x, & x > 2. \end{cases}$$

Checking the one-sided derivatives at $x = -2$ and $x = 2$:

- At $x = -2$:

$$f'_(-)(-2) = 2(-2) = -4, \qquad f'_+(-2) = -2(-2) = 4.$$

- At $x = 2$:

$$f'_-(2) = -2(2) = -4, \qquad f'_+(2) = 2(2) = 4.$$

Since $f'_(-)(-2) \neq f'_+(-2)$ and $f'_-(2) \neq f'_+(2)$, the derivative does not exist at $x = -2$ and $x = 2$.

**Geometric reason.** The smooth parabola $g(x) = x^2 - 4$ crosses the $x$-axis transversely at $x = -2$ and $x = 2$ with nonzero slopes ($-4$ and $4$). Reflecting the negative portion upward reverses the sign of the slope on one side of each zero, creating sharp corners (kinks) at $(-2, 0)$ and $(2, 0)$ where no unique tangent line exists.

---