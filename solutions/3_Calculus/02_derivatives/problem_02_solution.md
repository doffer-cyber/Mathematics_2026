### Problem 2. Powers, Roots, and the Domain

For

$$
f(x)=2\sqrt{x}-\frac{3}{x^2}+x^{3/2}
$$

1. rewrite the function using powers,
2. determine the domain,
3. compute the derivative,
4. compare the domain of the function with the domain of its derivative.

> **Why this problem:** it teaches how to rewrite different forms so that the power rule can be applied and how to keep track of the domain.

---

#### Solution

**1. Power representation**

Using $\sqrt{x} = x^{1/2}$ and $\frac{1}{x^2} = x^{-2}$:

$$
f(x) = 2x^{1/2} - 3x^{-2} + x^{3/2}.
$$

**2. Domain of $f$**

* The root terms $x^{1/2}$ and $x^{3/2} = (\sqrt{x})^3$ require $x \ge 0$.
* The reciprocal term $-\frac{3}{x^2}$ requires $x \neq 0$.

Combining both restrictions gives the domain of $f$:

$$
D_f = (0, +\infty).
$$

**3. Derivative $f'(x)$**

Apply the power rule to each term for $x > 0$:

$$
\begin{aligned}
f'(x) &= 2\left(\frac{1}{2}x^{-1/2}\right) - 3(-2x^{-3}) + \frac{3}{2}x^{1/2} \\
      &= x^{-1/2} + 6x^{-3} + \frac{3}{2}x^{1/2} \\
      &= \frac{1}{\sqrt{x}} + \frac{6}{x^3} + \frac{3}{2}\sqrt{x}.
\end{aligned}
$$

**4. Comparison of domains**

For $f'(x)$, the terms $\frac{1}{\sqrt{x}}$ and $\frac{6}{x^3}$ require $x > 0$ (both to avoid negative values inside the square root and to avoid division by zero). Thus, the domain of the derivative is

$$
D_{f'} = (0, +\infty).
$$

Here $D_{f'} = D_f = (0, +\infty)$: both domains coincide because $x = 0$ was already excluded from $D_f$ by the term $-\frac{3}{x^2}$.

---