### Exercise 2. Different Growth Rates

Compute

$$\lim_{n\to\infty}\frac{3n+1}{n^2+4},\qquad \lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}.$$

Compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

> **Why this exercise:** teaches how to compare growth rates and recognize qualitatively different cases.

---

#### Solution

**1. First limit: $\lim_{n\to\infty}\frac{3n+1}{n^2+4}$**

Divide both the numerator and the denominator by the highest power of $n$ in the denominator, $n^2$:

$$\begin{aligned} \lim_{n\to\infty}\frac{3n+1}{n^2+4} &= \lim_{n\to\infty}\frac{\frac{3}{n}+\frac{1}{n^2}}{1+\frac{4}{n^2}} \\ &= \frac{0+0}{1+0} \\ &= 0. \end{aligned}$$

**2. Second limit: $\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}$**

Divide both the numerator and the denominator by $n^2$:

$$\begin{aligned} \lim_{n\to\infty}\frac{2n^3-n}{5n^2+1} &= \lim_{n\to\infty}\frac{2n-\frac{1}{n}}{5+\frac{1}{n^2}} \\ &= +\infty. \end{aligned}$$

As $n \to \infty$, the numerator grows without bound ($2n - \frac{1}{n} \to +\infty$) while the denominator approaches the positive constant $5$, so the quotient diverges to $+\infty$.

**Comparison and general rule for rational expressions**

Let $P(n) = a_p n^p + \cdots + a_0$ ($a_p \neq 0$) and $Q(n) = b_q n^q + \cdots + b_0$ ($b_q \neq 0$) be polynomials of degrees $p$ and $q$, respectively:

* **Case $p < q$ (denominator grows faster):** As in the first limit ($p = 1 < q = 2$), $\lim_{n\to\infty}\frac{P(n)}{Q(n)} = 0$.
* **Case $p > q$ (numerator grows faster):** As in the second limit ($p = 3 > q = 2$), the quotient grows unboundedly in magnitude: $\lim_{n\to\infty}\frac{P(n)}{Q(n)} = +\infty$ if $\frac{a_p}{b_q} > 0$, and $-\infty$ if $\frac{a_p}{b_q} < 0$.
* **Case $p = q$ (equal growth rates):** The leading terms balance, giving $\lim_{n\to\infty}\frac{P(n)}{Q(n)} = \frac{a_p}{b_q}$.

---