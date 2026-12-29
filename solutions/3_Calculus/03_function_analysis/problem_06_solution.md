### Problem 6. A Logarithmic Function

Consider the function

$$f(x) = \ln x - x + 1.$$

**Domain.** The natural logarithm $\ln x$ is defined only for positive real numbers, so

$$D = (0, \infty).$$

**Derivative and monotonicity.** Differentiating on $(0, \infty)$ gives

$$f'(x) = \frac{1}{x} - 1 = \frac{1 - x}{x}.$$

Since $x > 0$ on $D$:

- For $x \in (0, 1)$, $f'(x) > 0$, so $f$ is strictly increasing.
- For $x = 1$, $f'(1) = 0$.
- For $x \in (1, \infty)$, $f'(x) < 0$, so $f$ is strictly decreasing.

Hence $f$ attains its global maximum at $x = 1$, with value

$$f(1) = \ln 1 - 1 + 1 = 0.$$

**Zero.** Because $f(1) = 0$ is the strict global maximum (the function increases strictly to $0$ on $(0, 1)$ and decreases strictly from $0$ on $(1, \infty)$), $x = 1$ is the unique zero of $f$.

**Why the analysis must begin with the domain.** The expression for the derivative, $f'(x) = \frac{1}{x} - 1$, is algebraically defined for $x < 0$ as well as $x > 0$. Without first restricting to $D = (0, \infty)$, one would erroneously analyze the sign of $f'(x)$ on $(-\infty, 0)$, where the original function $f(x) = \ln x - x + 1$ does not exist.

---