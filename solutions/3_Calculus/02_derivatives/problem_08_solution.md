### Problem 8. Two Exponential Functions

For

$$
f(x)=e^{2x-3}+5^x
$$

compute the derivative. Explain why the factor $2$ appears in the first term and why $\ln5$ appears in the second.

> **Why this problem:** it organizes two different mechanisms that produce additional factors.

---

#### Solution

**Computation of $f'(x)$**

Differentiate each exponential term separately:

$$
\begin{aligned}
f'(x) &= e^{2x-3} \cdot (2x - 3)' + 5^x \ln 5 \\
      &= 2e^{2x-3} + 5^x \ln 5.
\end{aligned}
$$

**Origin of the factors $2$ and $\ln 5$**

1. **Why $2$ appears in the first term:**
   The first term $e^{2x-3}$ is a composite function with outer function $e^u$ and inner linear function $u(x) = 2x - 3$. Differentiating the inner exponent via the chain rule multiplies $e^{2x-3}$ by $u'(x) = 2$.
2. **Why $\ln 5$ appears in the second term:**
   The base of $5^x$ is $5$ rather than Euler's constant $e$. Rewriting $5^x$ in base $e$ as $5^x = e^{x\ln 5}$ reveals an inner linear exponent $x\ln 5$ whose derivative is $\ln 5$:

$$
(5^x)' = \left(e^{x\ln 5}\right)' = e^{x\ln 5} \cdot \ln 5 = 5^x \ln 5.
$$

---