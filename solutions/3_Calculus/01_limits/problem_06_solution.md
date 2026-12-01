### Exercise 6. From a Sequence to a Function — Limit at Infinity

Compute

$$\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}.$$

Compare the method with Exercise 1. Explain what changes when moving from $n$ to a real variable $x$, and what stays the same.

> **Why this exercise:** deliberately transfers a technique from sequence limits to function limits.

---

#### Solution

**Computation of the limit**

Divide both the numerator and the denominator by the highest power of $x$, which is $x^2$ (for $x \neq 0$):

$$\begin{aligned} \lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2} &= \lim_{x\to\infty}\frac{3-\frac{1}{x}+\frac{1}{x^2}}{5+\frac{4}{x}-\frac{2}{x^2}} \\ &= \frac{3-0+0}{5+0-0} \\ &= \frac{3}{5}. \end{aligned}$$

**Comparison with sequence limits**

* **What stays the same:** The algebraic manipulation is identical: dividing numerator and denominator by the dominant power of the variable isolates the ratio of the leading coefficients, while all lower-order terms of the form $\frac{c}{x^k}$ ($k \ge 1$) vanish as the variable grows without bound.
* **What changes:** A sequence variable $n$ takes only discrete positive integer values ($n \in \mathbb{N}$), whereas $x$ varies continuously over real numbers ($x \in \mathbb{R}$) and can approach either $+\infty$ or $-\infty$. For a real variable $x$, one must also verify that the denominator does not vanish for sufficiently large $\vert{}x\vert{}$ (here $5x^2+4x-2 > 0$ for all $x > 1$).

---
