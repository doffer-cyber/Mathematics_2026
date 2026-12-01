### Exercise 9. One-Sided Limits and an Asymptote

Analyze the left-hand and right-hand limits of

$$f(x)=\frac1{x-2}$$

as $x\to2$. Does the two-sided limit exist? Interpret the result on a sketch of the graph and identify the vertical asymptote.

> **Why this exercise:** teaches how to distinguish one-sided limits and connect them with the geometry of an asymptote.

---

#### Solution

**One-sided limits**

1. **Left-hand limit ($x \to 2^-$):**
   When $x < 2$ and $x$ approaches $2$, the denominator $x - 2$ is negative and approaches $0$ ($x - 2 \to 0^-$). Dividing $1$ by a small negative number yields arbitrarily large negative values:

$$\lim_{x\to 2^-}\frac{1}{x-2} = -\infty.$$

2. **Right-hand limit ($x \to 2^+$):**
   When $x > 2$ and $x$ approaches $2$, the denominator $x - 2$ is positive and approaches $0$ ($x - 2 \to 0^+$). Dividing $1$ by a small positive number yields arbitrarily large positive values:

$$\lim_{x\to 2^+}\frac{1}{x-2} = +\infty.$$

**Existence of the two-sided limit**

The two-sided limit $\lim_{x\to 2}\frac{1}{x-2}$ **does not exist**, both because the one-sided limits are infinite and because they diverge in opposite directions ($-\infty \neq +\infty$).

**Vertical asymptote and geometric interpretation**

* **Vertical asymptote:** the vertical line $x = 2$.
* **Geometric interpretation:** As the graph approaches the dashed vertical line $x = 2$ from the left, the curve plunges downward toward $-\infty$; as it approaches $x = 2$ from the right, the curve shoots upward toward $+\infty$.

```text
                y
                ^   | (x = 2)
                |   | *
                |   | *
                |   |  *
                |   |    *
  --------------+---+------*-------> x
                0   2        *
              * |   |
            *   |   |
          *     |   |
                | * |
                | * |
```

---
