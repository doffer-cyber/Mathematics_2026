### Problem 13. A Logarithm and an Asymptote

Consider the function

$$f(x) = \frac{\ln x}{x}, \qquad x > 0.$$

**Domain.** $D = (0, \infty)$.

**Zeros and sign.** Setting $f(x) = 0$ gives $\ln x = 0$, so the unique zero is $x = 1$. Because $x > 0$ on $D$:

- $f(x) < 0$ for $x \in (0, 1)$,
- $f(1) = 0$,
- $f(x) > 0$ for $x \in (1, \infty)$.

**Behavior at the ends of the domain.**

- As $x \to 0^+$: $\ln x \to -\infty$ and $\frac{1}{x} \to \infty$, so

$$\lim_{x \to 0^+} \frac{\ln x}{x} = -\infty.$$

  Hence $x = 0$ (the positive $y$-axis) is a vertical asymptote.

- As $x \to \infty$: applying L'Hospital's rule,

$$\lim_{x \to \infty} \frac{\ln x}{x} = \lim_{x \to \infty} \frac{1/x}{1} = 0.$$

  Hence $y = 0$ is a horizontal asymptote as $x \to \infty$.

**First derivative, monotonicity, and maximum.** Applying the quotient rule:

$$f'(x) = \frac{\frac{1}{x} \cdot x - (\ln x) \cdot 1}{x^2} = \frac{1 - \ln x}{x^2}.$$

Setting $f'(x) = 0$ yields $1 - \ln x = 0 \implies \ln x = 1 \implies x = e$.

Since $x^2 > 0$ on $D$:

- On $(0, e)$: $\ln x < 1 \implies f'(x) > 0$, so $f$ is strictly increasing.
- On $(e, \infty)$: $\ln x > 1 \implies f'(x) < 0$, so $f$ is strictly decreasing.

Therefore, $f$ attains its global maximum at $x = e$, with value

$$f(e) = \frac{\ln e}{e} = \frac{1}{e}.$$

**Information necessary for a correct sketch.**

1. The domain $(0, \infty)$ and vertical asymptote $x = 0$ as $x \to 0^+$.
2. The zero at $(1, 0)$ showing where the graph crosses from negative to positive values.
3. The global maximum at $(e, 1/e)$ where monotonicity switches from increasing to decreasing.
4. The horizontal asymptote $y = 0$ as $x \to \infty$ showing that the graph decays back toward the $x$-axis from above without touching it.

---