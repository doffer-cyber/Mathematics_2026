### Problem 12. Several Rules at Once

For

$$
f(x)=(x^2+1)^3e^x
$$

compute the derivative. Before calculating, write down a plan: which rule applies to the whole expression and which rule applies to one of its factors. Finally, organize the result by factoring out common factors.

> **Why this problem:** it practices the order of decisions when combining familiar differentiation rules.

---

#### Solution

**Differentiation plan**

1. **Top-level structure:** $f(x)$ is a product of two functions, $u(x) = (x^2 + 1)^3$ and $v(x) = e^x$, so the **product rule** $(uv)' = u'v + uv'$ applies first to the whole expression.
2. **Inner factor structure:** Differentiating the first factor $u(x) = (x^2 + 1)^3$ requires the **chain rule** (outer power $w^3$, inner quadratic $w = x^2 + 1$), while $v'(x) = e^x$ uses the exponential rule.

**Computation and factoring**

Apply the product rule, then the chain rule for $\left((x^2 + 1)^3\right)'$:

$$
\begin{aligned}
f'(x) &= \left((x^2 + 1)^3\right)' e^x + (x^2 + 1)^3 (e^x)' \\
      &= \left(3(x^2 + 1)^2 \cdot 2x\right)e^x + (x^2 + 1)^3 e^x \\
      &= 6x(x^2 + 1)^2 e^x + (x^2 + 1)^3 e^x.
\end{aligned}
$$

Factor out the common factors $(x^2 + 1)^2$ and $e^x$:

$$
\begin{aligned}
f'(x) &= (x^2 + 1)^2 e^x \left(6x + (x^2 + 1)\right) \\
      &= (x^2 + 1)^2 (x^2 + 6x + 1) e^x.
\end{aligned}
$$

---