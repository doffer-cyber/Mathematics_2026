### Problem 5. An Exponential Function with a Maximum

Consider the function

$$f(x) = x e^{-x}.$$

**Domain.** $D = \mathbb{R}$.

**Derivative and critical point.** Applying the product rule:

$$\begin{aligned} f'(x) &= 1 \cdot e^{-x} + x(-e^{-x}) \\ &= (1 - x)e^{-x}. \end{aligned}$$

Since $e^{-x} > 0$ for all $x \in \mathbb{R}$, $f'(x) = 0$ if and only if $x = 1$.

**Monotonicity and extrema.**

- For $x \in (-\infty, 1)$, $f'(x) > 0$, so $f$ is strictly increasing.
- For $x \in (1, \infty)$, $f'(x) < 0$, so $f$ is strictly decreasing.

Therefore, $f$ has a global maximum at $x = 1$, with value

$$f(1) = 1 \cdot e^{-1} = \frac{1}{e}.$$

**Behavior as $x \to \infty$.** Using L'Hospital's rule:

$$\lim_{x \to \infty} x e^{-x} = \lim_{x \to \infty} \frac{x}{e^x} = \lim_{x \to \infty} \frac{1}{e^x} = 0.$$

**Effect on the graph.** Because $f(x) > 0$ for all $x > 0$ and $\lim_{x \to \infty} f(x) = 0$, the graph decreases after reaching its peak at $(1, 1/e)$ and approaches the positive $x$-axis ($y = 0$) asymptotically from above without ever touching it.

---