### Problem 6. Product Rule and Trigonometry

For

$$
f(x)=x\sin x+\cos x
$$

compute the derivative and simplify the result. Then compute $f'(0)$ and interpret the direction of the tangent line at that point.

> **Why this problem:** it combines the product rule with trigonometric derivatives and geometric interpretation.

---

#### Solution

**Derivative and simplification**

Apply the product rule to $x\sin x$ and differentiate $\cos x$:

$$
\begin{aligned}
f'(x) &= (x)'\sin x + x(\sin x)' + (\cos x)' \\
      &= 1 \cdot \sin x + x\cos x - \sin x \\
      &= x\cos x.
\end{aligned}
$$

**Value at $x = 0$ and tangent direction**

Substitute $x = 0$ into $f'(x)$:

$$
f'(0) = 0 \cdot \cos 0 = 0 \cdot 1 = 0.
$$

Because $f'(0) = 0$, the tangent line to the graph at $(0, f(0)) = (0, 1)$ has slope $0$, meaning it is **horizontal** (parallel to the $x$-axis, given by $y = 1$).

---
