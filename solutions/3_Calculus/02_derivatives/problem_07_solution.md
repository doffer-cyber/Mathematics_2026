### Problem 7. A Trigonometric Composition

For

$$
f(x)=\sin(x^2+1)
$$

compute the derivative. Explicitly identify the outer function, the inner function, and the derivative of the inner function. Finally, determine the sign of $f'(0)$.

> **Why this problem:** it reinforces the chain rule in a different type of composition.

---

#### Solution

**Decomposition into outer and inner layers**

* **Outer function:** $g(u) = \sin u$, with derivative $g'(u) = \cos u$.
* **Inner function:** $u = h(x) = x^2 + 1$.
* **Derivative of the inner function:** $h'(x) = 2x$.

**Computation of $f'(x)$**

Applying the chain rule $f'(x) = g'(h(x)) \cdot h'(x)$ gives:

$$
\begin{aligned}
f'(x) &= \cos(x^2 + 1) \cdot 2x \\
      &= 2x\cos(x^2 + 1).
\end{aligned}
$$

**Sign of $f'(0)$**

Evaluating at $x = 0$:

$$
f'(0) = 2(0)\cos(0^2 + 1) = 0 \cdot \cos 1 = 0.
$$

Thus, $f'(0) = 0$ is **zero** (neither positive nor negative).

---