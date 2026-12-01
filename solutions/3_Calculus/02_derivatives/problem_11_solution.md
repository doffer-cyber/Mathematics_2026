### Problem 11. Derivative from the Definition

Using only

$$
f'(x)=\lim_{h\to0}\frac{f(x+h)-f(x)}h,
$$

find the derivative of $f(x)=x^2$. Compare the result with the power rule and indicate where the limit is used in the calculation.

> **Why this problem:** it shows the origin of the power rule and the direct connection between the derivative and a limit.

---

#### Solution

**Calculation from the limit definition**

Substitute $f(x) = x^2$ and $f(x + h) = (x + h)^2$ into the difference quotient:

$$
\begin{aligned}
f'(x) &= \lim_{h\to0}\frac{(x + h)^2 - x^2}{h} \\
      &= \lim_{h\to0}\frac{x^2 + 2xh + h^2 - x^2}{h} \\
      &= \lim_{h\to0}\frac{2xh + h^2}{h} \\
      &= \lim_{h\to0}\frac{h(2x + h)}{h}.
\end{aligned}
$$

For $h \neq 0$, cancel the common factor $h$:

$$
\begin{aligned}
f'(x) &= \lim_{h\to0}(2x + h) \\
      &= 2x + 0 \\
      &= 2x.
\end{aligned}
$$

**Comparison with the power rule and where the limit is used**

* **Comparison:** Applying the power rule $(x^n)' = nx^{n-1}$ with $n = 2$ directly gives $(x^2)' = 2x^{2-1} = 2x$, matching the limit derivation.
* **Where the limit is used:** Algebraic simplification reduces the secant slope $\frac{f(x+h)-f(x)}{h}$ to $2x + h$ for all $h \neq 0$. The limit operation is used in the final step $\lim_{h\to0}(2x + h) = 2x$ to pass from the average rate of change over $[x, x+h]$ to the instantaneous rate of change at $x$ as the interval width $h$ shrinks to $0$.

---