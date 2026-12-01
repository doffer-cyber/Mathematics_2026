### Exercise 3. A Square Root and Removing an Indeterminate Form

Compute

$$\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right).$$

Use the conjugate expression and explain why this transformation removes the difficulty.

> **Why this exercise:** introduces conjugation as a deliberate technique for removing an indeterminate form.

---

#### Solution

**Computation via conjugation**

Direct substitution as $n \to \infty$ produces the indeterminate form $\infty - \infty$. Multiply and divide by the conjugate expression $\sqrt{n^2+5n}+n$:

$$\begin{aligned} \lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right) &= \lim_{n\to\infty}\frac{\left(\sqrt{n^2+5n}-n\right)\left(\sqrt{n^2+5n}+n\right)}{\sqrt{n^2+5n}+n} \\ &= \lim_{n\to\infty}\frac{(n^2+5n)-n^2}{\sqrt{n^2+5n}+n} \\ &= \lim_{n\to\infty}\frac{5n}{\sqrt{n^2+5n}+n}. \end{aligned}$$

Factor $n = \sqrt{n^2}$ (valid since $n > 0$) out of the denominator and cancel:

$$\begin{aligned} \lim_{n\to\infty}\frac{5n}{n\left(\sqrt{1+\frac{5}{n}}+1\right)} &= \lim_{n\to\infty}\frac{5}{\sqrt{1+\frac{5}{n}}+1} \\ &= \frac{5}{\sqrt{1+0}+1} \\ &= \frac{5}{2}. \end{aligned}$$

**Why conjugation removes the difficulty**

In $\sqrt{n^2+5n}-n$, two large quantities of comparable size are subtracted, causing their dominant $n$-terms to cancel out in a way that is hidden inside the radical. Multiplying by the conjugate uses the algebraic identity $(A - B)(A + B) = A^2 - B^2$ to eliminate the square root in the numerator, canceling $n^2$ explicitly and leaving $5n$. Simultaneously, the denominator becomes a **sum** $\sqrt{n^2+5n}+n$ of two positive growing quantities ($\infty + \infty$), which is no longer indeterminate and allows direct comparison of growth rates.

---