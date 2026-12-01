### Problem 1. Derivative of a Polynomial and the Slope of a Tangent Line

For

$$
f(x)=3x^5-2x^3+7x-4
$$

find $f'(x)$. Then compute $f'(0)$ and $f'(1)$, determine the signs of the obtained values, and explain what they say about the slope of the tangent line to the graph at these two points.

> **Why this problem:** it reinforces the power rule and connects the value of the derivative at a point with the geometric meaning of the tangent slope.

---

#### Solution

**Derivative $f'(x)$**

Apply linearity of differentiation and the power rule $(x^n)' = nx^{n-1}$ term by term:

$$
\begin{aligned}
f'(x) &= 3(5x^4) - 2(3x^2) + 7(1) - 0 \\
      &= 15x^4 - 6x^2 + 7.
\end{aligned}
$$

**Evaluation at $x = 0$ and $x = 1$**

1. **At $x = 0$:**

$$
f'(0) = 15(0)^4 - 6(0)^2 + 7 = 7.
$$

   The sign is **positive** ($f'(0) > 0$).

2. **At $x = 1$:**

$$
f'(1) = 15(1)^4 - 6(1)^2 + 7 = 15 - 6 + 7 = 16.
$$

   The sign is **positive** ($f'(1) > 0$).

**Geometric interpretation of the tangent slopes**

* At $(0, -4)$, the tangent line has positive slope $m = 7$, so the graph of $f$ is rising as $x$ increases through $0$.
* At $(1, 4)$, the tangent line has a larger positive slope $m = 16$, so the graph is also rising at $x = 1$, and it rises more steeply at $x = 1$ than at $x = 0$.

---