### Exercise 12. Exponential Function Limit

Compute

$$\lim_{x\to0}(1+3x)^{1/x}.$$

Connect the result with the limit from Exercise 5 and show the appropriate transformation.

> **Why this exercise:** teaches how to recognize the classical pattern after a transformation.

---

#### Solution

**Transformation and computation**

Rewrite the exponent $\frac{1}{x}$ as $\frac{3}{3x}$ so that the base $1 + 3x$ and the inner exponent $\frac{1}{3x}$ match the standard Euler limit form:

$$\begin{aligned} \lim_{x\to0}(1+3x)^{1/x} &= \lim_{x\to0}\left((1+3x)^{\frac{1}{3x}}\right)^3. \end{aligned}$$

Introduce the substitution $u = 3x$. As $x \to 0$, we have $u \to 0$, and the continuous-variable version of the Exercise 5 limit gives $\lim_{u\to0}(1+u)^{1/u} = e$. Because the power function $t \mapsto t^3$ is continuous,

$$\begin{aligned} \lim_{x\to0}\left((1+3x)^{\frac{1}{3x}}\right)^3 &= \left(\lim_{u\to0}(1+u)^{1/u}\right)^3 \\ &= e^3. \end{aligned}$$

**Connection with Exercise 5**

In Exercise 5, setting $u = \frac{1}{n}$ transforms $\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n = e$ into the continuous limit $\lim_{u\to0}(1+u)^{1/u} = e$. Recognizing that $3x$ plays the role of $u$ allows the indeterminate form $1^\infty$ to be reduced directly to that classical limit raised to the third power.

---