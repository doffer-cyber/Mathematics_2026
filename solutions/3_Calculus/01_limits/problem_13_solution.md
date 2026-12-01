### Exercise 13. Fundamental Trigonometric Limit

Using

$$\lim_{x\to0}\frac{\sin x}{x}=1,$$

compute

$$\lim_{x\to0}\frac{\sin5x}{x},\qquad \lim_{x\to0}\frac{\sin2x}{\sin3x}.$$

In each case, show how you reduce the expression to the fundamental limit.

> **Why this exercise:** teaches how to reduce new limits to one known pattern.

---

#### Solution

**1. First limit: $\lim_{x\to0}\frac{\sin 5x}{x}$**

Multiply and divide by $5$ so that the denominator matches the argument $5x$ of the sine function:

$$\lim_{x\to0}\frac{\sin 5x}{x} = 5\lim_{x\to0}\frac{\sin 5x}{5x}.$$

Let $u = 5x$. Since $u \to 0$ as $x \to 0$, the fundamental trigonometric limit applies:

$$5\lim_{u\to0}\frac{\sin u}{u} = 5 \cdot 1 = 5.$$

**2. Second limit: $\lim_{x\to0}\frac{\sin 2x}{\sin 3x}$**

Divide both the numerator and the denominator by $x$ (for $x \neq 0$), then adjust the constants to match the arguments $2x$ and $3x$:

$$\begin{aligned} \lim_{x\to0}\frac{\sin 2x}{\sin 3x} &= \lim_{x\to0}\frac{\frac{\sin 2x}{x}}{\frac{\sin 3x}{x}} \\ &= \lim_{x\to0}\frac{2 \cdot \frac{\sin 2x}{2x}}{3 \cdot \frac{\sin 3x}{3x}} \\ &= \frac{2 \cdot 1}{3 \cdot 1} \\ &= \frac{2}{3}. \end{aligned}$$

---
