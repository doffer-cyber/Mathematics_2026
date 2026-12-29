### Problem 4. A Function with Two Vertical Asymptotes

Consider the function

$$f(x) = \frac{1}{x^2 - 1} = \frac{1}{(x - 1)(x + 1)}.$$

**Domain.** The denominator vanishes when $x^2 - 1 = 0$, i.e., at $x = -1$ and $x = 1$. Thus

$$D = (-\infty, -1) \cup (-1, 1) \cup (1, \infty).$$

**Asymptotes.**

- *Vertical asymptotes:* At $x = -1$ and $x = 1$:

$$\lim_{x \to -1^-} f(x) = \infty, \qquad \lim_{x \to -1^+} f(x) = -\infty,$$

$$\lim_{x \to 1^-} f(x) = -\infty, \qquad \lim_{x \to 1^+} f(x) = \infty.$$

  The lines $x = -1$ and $x = 1$ are vertical asymptotes.

- *Horizontal asymptote:*

$$\lim_{x \to \pm\infty} \frac{1}{x^2 - 1} = 0.$$

  The line $y = 0$ is a horizontal asymptote.

**Sign analysis.** The sign of $f(x)$ matches the sign of $x^2 - 1$:

- On $(-\infty, -1)$: $f(x) > 0$.
- On $(-1, 1)$: $f(x) < 0$.
- On $(1, \infty)$: $f(x) > 0$.

**Monotonicity.** Differentiating gives

$$f'(x) = \frac{-2x}{(x^2 - 1)^2}.$$

Since $(x^2 - 1)^2 > 0$ on $D$, the sign of $f'(x)$ is opposite to the sign of $x$:

- On $(-\infty, -1)$: $x < 0 \implies f'(x) > 0$, so $f$ is strictly increasing.
- On $(-1, 0)$: $x < 0 \implies f'(x) > 0$, so $f$ is strictly increasing.
- On $(0, 1)$: $x > 0 \implies f'(x) < 0$, so $f$ is strictly decreasing.
- On $(1, \infty)$: $x > 0 \implies f'(x) < 0$, so $f$ is strictly decreasing.

At $x = 0$, $f$ attains a local maximum with $f(0) = -1$.

**Reason for separate interval analysis.** The function is discontinuous at $x = -1$ and $x = 1$, where its value jumps between $+\infty$ and $-\infty$. Consequently, monotonicity statements cannot cross a vertical asymptote: for example, $f$ is strictly increasing on $(-\infty, -1)$ and on $(-1, 0)$, yet $f(-2) = \frac{1}{3} > -\frac{4}{3} = f(-1/2)$.

---