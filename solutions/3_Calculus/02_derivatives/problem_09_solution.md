### Problem 9. A Logarithm and the Chain Rule

For

$$
f(x)=\ln(x^2+1)
$$

compute the derivative. Then determine the sign of $f'(x)$ for $x<0$, $x=0$, and $x>0$, and describe qualitatively how the function behaves around zero.

> **Why this problem:** it connects differentiation with sign analysis and the behavior of a function.

---

#### Solution

**Derivative $f'(x)$**

Since $x^2 + 1 \ge 1 > 0$ for all $x \in \mathbb{R}$, $f$ is defined and differentiable everywhere. Applying the chain rule with outer function $\ln u$ and inner function $u = x^2 + 1$:

$$
f'(x) = \frac{1}{x^2 + 1} \cdot (x^2 + 1)' = \frac{2x}{x^2 + 1}.
$$

**Sign analysis of $f'(x)$**

Because the denominator $x^2 + 1$ is strictly positive for all $x \in \mathbb{R}$, the sign of $f'(x)$ is determined entirely by the numerator $2x$:

* **For $x < 0$:** $2x < 0$, so $f'(x) < 0$ (**negative**).
* **For $x = 0$:** $2(0) = 0$, so $f'(0) = 0$ (**zero**).
* **For $x > 0$:** $2x > 0$, so $f'(x) > 0$ (**positive**).

**Qualitative behavior around $x = 0$**

The function decreases for $x < 0$, has a horizontal tangent at $x = 0$ with $f(0) = \ln 1 = 0$, and increases for $x > 0$. Consequently, $f$ attains a **global minimum** at $(0, 0)$ and is symmetric about the $y$-axis ($f(-x) = f(x)$), forming a smooth U-shaped valley near the origin.

---