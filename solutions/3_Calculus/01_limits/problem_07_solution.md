### Exercise 7. Limit at a Point and Canceling a Factor

Compute

$$\lim_{x\to3}\frac{x^2-4x+3}{x-3}.$$

Explain why the value of the function at $x=3$ is not needed to compute the limit.

> **Why this exercise:** separates the concept of a limit from the value of a function at a point.

---

#### Solution

**Computation of the limit**

Direct substitution of $x = 3$ yields the indeterminate form $\frac{0}{0}$. Factor the quadratic numerator:

$$x^2 - 4x + 3 = (x - 1)(x - 3).$$

For all $x \neq 3$, the factor $x - 3$ is nonzero and can be canceled:

$$\begin{aligned} \lim_{x\to3}\frac{x^2-4x+3}{x-3} &= \lim_{x\to3}\frac{(x-1)(x-3)}{x-3} \\ &= \lim_{x\to3}(x-1) \\ &= 3 - 1 \\ &= 2. \end{aligned}$$

**Why the function value at $x = 3$ is not needed**

By definition, $\lim_{x\to a} f(x) = L$ depends solely on the values of $f(x)$ for $x$ in a punctured neighborhood $0 < \vert{}x - a\vert{} < \delta$, explicitly excluding $x = a$. Here, $f(x) = \frac{x^2-4x+3}{x-3}$ is undefined at $x = 3$, yet for every $x \neq 3$ it agrees identically with the continuous linear function $g(x) = x - 1$. Because two functions that agree everywhere near $x = 3$ (except possibly at $x = 3$ itself) must have the same limit as $x \to 3$, the limit equals $g(3) = 2$ regardless of whether $f(3)$ exists.

---