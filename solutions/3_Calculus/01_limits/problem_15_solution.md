### Exercise 15. Observation Versus Proof

Choose one sequence and one function from this set. For the sequence, compute several values for increasingly large $n$. For the function, prepare a table of values with arguments approaching the limit point from the left and right. Sketch the behavior of both objects.

Compare the observation with the analytical result and explain why a finite number of calculations or a sketch does not constitute a proof that the limit exists.

> **Why this exercise:** teaches how to distinguish intuition and observation from mathematical argument.

---

#### Solution

**1. Sequence choice: $a_n = \sqrt{n^2 + 5n} - n$ as $n \to \infty$ (from Exercise 3)**

| $n$ | $a_n = \sqrt{n^2 + 5n} - n$ | Approximate value |
| :--- | :--- | :--- |
| $1$ | $\sqrt{6} - 1$ | $1.4495$ |
| $10$ | $\sqrt{150} - 10$ | $2.2474$ |
| $100$ | $\sqrt{10500} - 100$ | $2.4695$ |
| $1000$ | $\sqrt{1005000} - 1000$ | $2.4969$ |
| $10000$ | $\sqrt{100050000} - 10000$ | $2.4997$ |

**Sketch of the sequence**

```text
  a_n
   ^
2.5+ - - - - - - - - - - - - - - - - - - - - - (limit = 2.5)
   |                 *       *       *
2.0+         *
   |
1.5+   *
   +---+-----+-------+-------+-------+-------> n
       1     10     100    1000   10000
```

* **Comparison with analytical result:** The numerical values approach $2.5 = \frac{5}{2}$ monotonically from below, matching the exact value $\frac{5}{2}$ obtained via conjugation in Exercise 3.

---

**2. Function choice: $f(x) = \frac{\sqrt{x} - 2}{x - 4}$ as $x \to 4$ (from Exercise 8)**

| Left approach ($x < 4$) | $f(x)$ | Right approach ($x > 4$) | $f(x)$ |
| :--- | :--- | :--- | :--- |
| $x = 3.5$ | $0.25834$ | $x = 4.5$ | $0.24264$ |
| $x = 3.9$ | $0.25158$ | $x = 4.1$ | $0.24846$ |
| $x = 3.99$ | $0.25016$ | $x = 4.01$ | $0.24984$ |
| $x = 3.999$ | $0.25002$ | $x = 4.001$ | $0.24998$ |

**Sketch of the function**

```text
     y
     ^
     |
0.25 + - - - - - - - o (hole at (4, 0.25))
     |   *           |   *
     |       *       |       *
     |           *   |           *
-----+---------------+---------------> x
     0               4
```

* **Comparison with analytical result:** As $x$ approaches $4$ from both sides, $f(x)$ approaches $0.25 = \frac{1}{4}$, matching the exact analytical limit found in Exercise 8 even though $f(4)$ is undefined (indicated by the open circle at $(4, 0.25)$).

---

**Why finite calculations and sketches do not constitute a proof**

1. **Incompleteness of finite sampling:** A limit statement requires controlling all infinitely many indices $n > N$ or all infinitely many points $0 < |x - a| < \delta$. Checking any finite table leaves infinitely many unchecked values where the expression could oscillate, jump, or diverge.
2. **Numerical rounding and visual resolution:** On a computer or calculator, subtracting nearly equal numbers (such as $\sqrt{n^2+5n} - n$ for $n = 10^{12}$) suffers from catastrophic cancellation, producing $0$ instead of $2.5$ due to finite floating-point precision. Similarly, a graph has finite line thickness and cannot distinguish a hole, a tiny spike near $x = 4$, or a limit of $0.2500001$ from $0.25$.
3. **Role of deductive proof:** Only algebraic transformation (such as conjugation or factoring) combined with rigorous limit theorems establishes certainty across the entire infinite domain.