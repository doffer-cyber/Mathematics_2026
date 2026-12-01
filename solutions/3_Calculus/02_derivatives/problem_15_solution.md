### Problem 15. The Difference Quotient as a Check of the Derivative

Choose one function from the problem set and a point $x_0$ at which the derivative exists. Compute $f'(x_0)$ exactly, and then calculate

$$
\frac{f(x_0+h)-f(x_0)}h
$$

for $h=1$, $0.1$, and $0.01$. Compare the values with $f'(x_0)$ and explain why the difference quotient approaching a single number is consistent with the definition of the derivative, while a few computations do not replace a limit argument.

> **Why this problem:** it connects the definition of the derivative with concrete calculations and teaches the distinction between observation and proof.

---

#### Solution

**Choice of function and point**

Choose $f(x) = x^2 - 3x + 1$ (from Problem 10) at the point $x_0 = 2$.

**Exact derivative $f'(2)$**

From $f'(x) = 2x - 3$, the exact value is

$$
f'(2) = 2(2) - 3 = 1.
$$

**Difference quotient values**

First note that $f(2) = 2^2 - 3(2) + 1 = -1$. Evaluating $Q(h) = \frac{f(2 + h) - f(2)}{h}$ for the given values of $h$:

| $h$ | $2 + h$ | $f(2 + h) = (2+h)^2 - 3(2+h) + 1$ | Difference quotient $\frac{f(2+h) - (-1)}{h}$ |
| :--- | :--- | :--- | :--- |
| $1$ | $3$ | $3^2 - 3(3) + 1 = 1$ | $\frac{1 - (-1)}{1} = 2$ |
| $0.1$ | $2.1$ | $(2.1)^2 - 3(2.1) + 1 = -0.89$ | $\frac{-0.89 - (-1)}{0.1} = 1.1$ |
| $0.01$ | $2.01$ | $(2.01)^2 - 3(2.01) + 1 = -0.9899$ | $\frac{-0.9899 - (-1)}{0.01} = 1.01$ |

**Comparison and distinction between observation and proof**

* **Comparison:** As $h$ decreases from $1$ to $0.1$ to $0.01$, the difference quotients $2$, $1.1$, and $1.01$ move steadily closer to the exact derivative $f'(2) = 1$ (specifically, $Q(h) = 1 + h$ for $h \neq 0$).
* **Consistency with the definition:** Because $f'(x_0) = \lim_{h\to0}\frac{f(x_0+h)-f(x_0)}{h}$, the slopes of secant lines over shrinking intervals $[x_0, x_0 + h]$ must approach the tangent slope $f'(x_0)$ as $h \to 0$.
* **Why a few computations do not replace a limit argument:** Evaluating the difference quotient at three positive step sizes checks neither negative values $h < 0$ (left-hand approach) nor infinitely many smaller values $0 < |h| < 0.01$. A function could have a corner, jump, or rapid oscillation for $|h| < 0.01$, or approach a slightly different limit such as $1.0001$. Only a general limit proof valid for all $h \to 0$ establishes the exact value of $f'(x_0)$.