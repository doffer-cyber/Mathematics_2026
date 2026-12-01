### Exercise 8. A Square Root in a Function Limit

Compute

$$\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}$$

by rationalizing the numerator. Compare the idea with Exercise 3 involving a sequence.

> **Why this exercise:** reinforces transferring the same algebraic technique between two types of limits.

---

#### Solution

**Computation by rationalizing the numerator**

Direct substitution of $x = 4$ gives $\frac{0}{0}$. Multiply the numerator and denominator by the conjugate expression $\sqrt{x} + 2$ (for $x \ge 0$, $x \neq 4$):

$$\begin{aligned} \lim_{x\to4}\frac{\sqrt{x}-2}{x-4} &= \lim_{x\to4}\frac{(\sqrt{x}-2)(\sqrt{x}+2)}{(x-4)(\sqrt{x}+2)} \\ &= \lim_{x\to4}\frac{x-4}{(x-4)(\sqrt{x}+2)} \\ &= \lim_{x\to4}\frac{1}{\sqrt{x}+2} \\ &= \frac{1}{\sqrt{4}+2} \\ &= \frac{1}{4}. \end{aligned}$$

(Alternatively, factoring the denominator as a difference of squares $x - 4 = (\sqrt{x} - 2)(\sqrt{x} + 2)$ immediately cancels $\sqrt{x} - 2$.)

**Comparison with Exercise 3**

In both Exercise 3 ($\infty - \infty$) and Exercise 8 ($\frac{0}{0}$), a difference containing a square root hides a cancellation that prevents direct evaluation. Multiplying by the conjugate applies $(A - B)(A + B) = A^2 - B^2$ to eliminate the radical from the problematic difference, turning the conjugate factor into a strictly positive sum ($\sqrt{n^2+5n}+n$ or $\sqrt{x}+2$) that causes no division by zero or subtraction of infinities.

---
