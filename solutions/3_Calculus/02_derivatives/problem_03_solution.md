### Problem 3. The Product Rule — Why Is It Needed?

For

$$
f(x)=(x^2+1)e^x
$$

compute the derivative. Then compare the correct result with the incorrect idea

$$
f'(x)\stackrel{?}{=}(2x)e^x
$$

and explain which term is missing.

> **Why this problem:** it teaches the product rule by analyzing a common mistake.

---

#### Solution

**Correct derivative using the product rule**

Let $u(x) = x^2 + 1$ and $v(x) = e^x$. Then $u'(x) = 2x$ and $v'(x) = e^x$. Applying $(uv)' = u'v + uv'$ gives:

$$
\begin{aligned}
f'(x) &= (x^2 + 1)'e^x + (x^2 + 1)(e^x)' \\
      &= 2xe^x + (x^2 + 1)e^x \\
      &= (x^2 + 2x + 1)e^x \\
      &= (x + 1)^2 e^x.
\end{aligned}
$$

**Comparison and identification of the missing term**

The incorrect formula $2xe^x$ corresponds to $u'(x)v(x)$ alone—differentiating only the first factor $x^2 + 1$ while treating $e^x$ as if it were a constant.

The missing term is

$$
u(x)v'(x) = (x^2 + 1)e^x,
$$

which accounts for the rate of change contributed by the second factor $e^x$ while the first factor $x^2 + 1$ varies.

---
