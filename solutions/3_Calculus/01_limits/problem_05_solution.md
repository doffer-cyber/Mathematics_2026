### Exercise 5. The Classical Limit Leading to the Number $e$

Compute

$$\lim_{n\to\infty}\left(1+\frac1n\right)^n.$$

Calculate several values for increasing $n$ and compare the observed behavior with the value of the limit. Explain why a few values do not constitute a proof.

> **Why this exercise:** connects a central limit with intuition based on concrete terms of a sequence.

---

#### Solution

**Value of the limit**

By the classical definition of Euler's number $e$,

$$\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n = e \approx 2.7182818.$$

**Numerical values for increasing $n$**

| $n$ | Expression $\left(1 + \frac{1}{n}\right)^n$ | Approximate decimal value |
| :--- | :--- | :--- |
| $1$ | $(1 + 1)^1 = 2$ | $2.00000$ |
| $2$ | $(1.5)^2 = 2.25$ | $2.25000$ |
| $10$ | $(1.1)^{10}$ | $2.59374$ |
| $100$ | $(1.01)^{100}$ | $2.70481$ |
| $1000$ | $(1.001)^{1000}$ | $2.71692$ |
| $10000$ | $(1.0001)^{10000}$ | $2.71815$ |

**Comparison with the limit**

As $n$ increases, the terms grow steadily and approach $e \approx 2.71828$ from below, with successive differences becoming smaller as $n$ becomes large.

**Why a few calculated values do not constitute a proof**

The limit of a sequence describes its asymptotic behavior for **all** sufficiently large $n$ ($n > N$ for every prescribed tolerance $\varepsilon > 0$), not for a finite sample of indices. Inspecting a finite list of terms cannot rule out the possibility that the sequence eventually levels off at a slightly different value (such as $2.7183$) or changes behavior for indices beyond those computed. A proof requires a general argument valid for all $n \in \mathbb{N}$, such as proving that $a_n = \left(1+\frac{1}{n}\right)^n$ is strictly increasing and bounded above (e.g., by $3$) via the binomial theorem.

---