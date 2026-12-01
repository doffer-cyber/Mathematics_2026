### Exercise 11. An n-th Root

Compute

$$\lim_{n\to\infty}\sqrt[n]{5^n+2^n}.$$

Explain which term dominates and why the transformation looks different from the case of a quotient of polynomials.

> **Why this exercise:** extends the idea of dominance to exponential expressions.

---

#### Solution

**Computation of the limit**

Factor the dominant exponential term $5^n$ out from inside the $n$-th root:

$$\begin{aligned} \sqrt[n]{5^n + 2^n} &= \left(5^n\left(1 + \left(\frac{2}{5}\right)^n\right)\right)^{1/n} \\ &= 5\sqrt[n]{1 + \left(\frac{2}{5}\right)^n}. \end{aligned}$$

Using the squeeze theorem for $n \ge 1$, since $0 < \left(\frac{2}{5}\right)^n < 1$:

$$5 < 5\sqrt[n]{1 + \left(\frac{2}{5}\right)^n} < 5\sqrt[n]{2}.$$

Because $\lim_{n\to\infty}\sqrt[n]{2} = 1$, both bounding sequences converge to $5$, so

$$\lim_{n\to\infty}\sqrt[n]{5^n+2^n} = 5.$$

**Dominant term and comparison with polynomial quotients**

* **Dominant term:** $5^n$ dominates $2^n$ because its base is larger ($5 > 2$), causing the ratio $\frac{2^n}{5^n} = \left(\frac{2}{5}\right)^n$ to decay exponentially to $0$.
* **Why the transformation differs from polynomial quotients:** In a rational function $\frac{P(n)}{Q(n)}$, polynomial growth is governed by powers $n^k$, so dividing numerator and denominator by the highest power $n^d$ turns secondary terms into $\frac{c}{n^m} \to 0$. Here, the growth is exponential ($b^n$) inside an $n$-th root, so factoring out the largest base $5^n$ brings $5$ outside the radical ($\sqrt[n]{5^n} = 5$) and converts the remaining term into a decaying geometric ratio $\left(\frac{2}{5}\right)^n \to 0$.

---