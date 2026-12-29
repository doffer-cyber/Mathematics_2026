### Problem 2. A Parabola from the Perspective of the Derivative

Consider the quadratic function

$$f(x) = x^2 - 4x + 1.$$

**Derivative approach.** Differentiating yields

$$f'(x) = 2x - 4.$$

Setting $f'(x) = 0$:

$$2x - 4 = 0 \implies x = 2.$$

Sign of $f'(x)$:

- For $x < 2$, $f'(x) < 0$, so $f$ is strictly decreasing.
- For $x > 2$, $f'(x) > 0$, so $f$ is strictly increasing.

Thus $f$ attains its global minimum at $x = 2$, with value

$$f(2) = 2^2 - 4(2) + 1 = -3.$$

The minimum point is $(2, -3)$.

**Vertex form approach.** Completing the square gives

$$\begin{aligned} f(x) &= x^2 - 4x + 1 \\ &= (x^2 - 4x + 4) - 4 + 1 \\ &= (x - 2)^2 - 3. \end{aligned}$$

Since $(x - 2)^2 \ge 0$ for all $x \in \mathbb{R}$, with equality if and only if $x = 2$, the minimum value is $-3$ at $x = 2$. The vertex is $(2, -3)$.

**Comparison.** Both methods yield the same point $(2, -3)$. Geometrically, a parabola opening upward has a unique lowest point (its vertex), where the tangent line is horizontal. The slope of a horizontal line is $0$, so finding the vertex algebraically by completing the square is equivalent to solving $f'(x) = 0$.

---