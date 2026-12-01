### Problem 5. The Chain Rule as Working Through Layers

For

$$
f(x)=(3x^2-2x+1)^5
$$

identify the inner and outer functions, compute their derivatives, and combine the result according to the chain rule. Explain the origin of the additional factor.

> **Why this problem:** it teaches how to recognize the structure of a composition instead of memorizing the rule as a meaningless pattern.

---

#### Solution

**Inner and outer functions**

Write $f(x) = g(h(x))$ as a composition of two functions:

* **Inner function:** $u = h(x) = 3x^2 - 2x + 1$.
* **Outer function:** $g(u) = u^5$.

**Individual derivatives**

* Derivative of the outer function with respect to $u$: $g'(u) = 5u^4$.
* Derivative of the inner function with respect to $x$: $h'(x) = 6x - 2$.

**Combining via the chain rule**

Applying $\frac{d}{dx}g(h(x)) = g'(h(x)) \cdot h'(x)$ gives:

$$
\begin{aligned}
f'(x) &= 5(3x^2 - 2x + 1)^4 \cdot (6x - 2) \\
      &= 10(3x - 1)(3x^2 - 2x + 1)^4.
\end{aligned}
$$

**Origin of the additional factor**

The outer function $g(u) = u^5$ measures how fast the output changes per unit change in the intermediate quantity $u$ (giving $5u^4$), whereas the inner function $h(x)$ determines how fast $u$ itself changes per unit change in $x$ (giving $6x - 2$). By the chain rule, the overall rate of change with respect to $x$ is the product of these two rates:

$$
\frac{df}{dx} = \frac{dg}{du} \cdot \frac{du}{dx} = 5u^4 \cdot (6x - 2).
$$

---