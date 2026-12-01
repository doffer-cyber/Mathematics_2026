### Problem 4. A Quotient and Domain Control

For

$$
f(x)=\frac{x^2+1}{x-1}
$$

determine the domain, compute the derivative, simplify the result, and explain why the restriction $x\neq1$ remains important.

> **Why this problem:** it practices the quotient rule together with domain control.

---

#### Solution

**Domain of $f$**

The denominator $x - 1$ vanishes when $x = 1$, so the domain is

$$
D_f = \mathbb{R} \setminus \{1\}.
$$

**Derivative and simplification**

For $x \neq 1$, apply the quotient rule $\left(\frac{u}{v}\right)' = \frac{u'v - uv'}{v^2}$ with $u(x) = x^2 + 1$ and $v(x) = x - 1$:

$$
\begin{aligned}
f'(x) &= \frac{(2x)(x - 1) - (x^2 + 1)(1)}{(x - 1)^2} \\
      &= \frac{2x^2 - 2x - x^2 - 1}{(x - 1)^2} \\
      &= \frac{x^2 - 2x - 1}{(x - 1)^2}.
\end{aligned}
$$

**Why the restriction $x \neq 1$ remains important**

1. **Undefined original function:** A derivative $f'(a)$ can only exist at points $a$ where $f(a)$ is defined (and continuous). Since $f(1)$ does not exist, $f'(1)$ is undefined by definition.
2. **Undefined derivative formula:** In the simplified expression $\frac{x^2 - 2x - 1}{(x - 1)^2}$, substituting $x = 1$ yields $\frac{-2}{0}$, which is division by zero. Geometrically, the graph has a vertical asymptote at $x = 1$, so no tangent line exists there.

---