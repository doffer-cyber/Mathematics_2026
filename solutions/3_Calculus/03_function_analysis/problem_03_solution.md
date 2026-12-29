
### Problem 3. A Rational Function

Consider the function

$$f(x) = \frac{x + 1}{x - 2}.$$

**Domain.** The denominator vanishes at $x = 2$, so

$$D = \mathbb{R} \setminus \{2\} = (-\infty, 2) \cup (2, \infty).$$

**Zeros.** Setting $f(x) = 0$ requires $x + 1 = 0$ with $x \neq 2$, giving a single zero at $x = -1$. The $y$-intercept is

$$f(0) = \frac{0 + 1}{0 - 2} = -\frac{1}{2}.$$

**Asymptotes.**

- *Vertical asymptote:* Examining the one-sided limits at $x = 2$:

$$\lim_{x \to 2^-} \frac{x + 1}{x - 2} = -\infty, \qquad \lim_{x \to 2^+} \frac{x + 1}{x - 2} = \infty.$$

  Hence the line $x = 2$ is a vertical asymptote.

- *Horizontal asymptote:* Evaluating the limits at infinity:

$$\lim_{x \to \pm\infty} \frac{x + 1}{x - 2} = \lim_{x \to \pm\infty} \frac{1 + 1/x}{1 - 2/x} = 1.$$

  Hence the line $y = 1$ is a horizontal asymptote.

**Monotonicity.** Applying the quotient rule:

$$\begin{aligned} f'(x) &= \frac{1 \cdot (x - 2) - (x + 1) \cdot 1}{(x - 2)^2} \\ &= \frac{-3}{(x - 2)^2}. \end{aligned}$$

For every $x \in D$, $(x - 2)^2 > 0$, so $f'(x) < 0$. Therefore, $f$ is strictly decreasing on $(-\infty, 2)$ and strictly decreasing on $(2, \infty)$. It has no local extrema.

**Graph sketch.**

```text
          y
          ^       :
          |       :     /
          |       :    /
      1 --+-------:---/---- (y = 1)
          |      /:  /
----------+-----/---*-----> x
         -1    /  : 2
              /   : (x = 2)
```

---