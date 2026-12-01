### Exercise 4. Powers and Oscillation

Analyze

$$\left(\frac23\right)^n,\qquad \left(\frac32\right)^n,\qquad (-1)^n,\qquad \frac{(-1)^n}{n}.$$

For each sequence, describe the type of behavior and justify your answer.

> **Why this exercise:** organizes the basic types of sequence behavior and shows that oscillation does not always rule out convergence.

---

#### Solution

1. **$a_n = \left(\frac{2}{3}\right)^n$:**
   * **Behavior:** **Monotonically decreasing and convergent to $0$** ($\lim_{n\to\infty}\left(\frac{2}{3}\right)^n = 0$).
   * **Justification:** This is a geometric sequence $r^n$ with base $r = \frac{2}{3}$ satisfying $\vert{}r\vert{} < 1$. Multiplying by $\frac{2}{3}$ at each step shrinks the positive terms toward $0$ arbitrarily closely.

2. **$b_n = \left(\frac{3}{2}\right)^n$:**
   * **Behavior:** **Monotonically increasing and divergent to $+\infty$** ($\lim_{n\to\infty}\left(\frac{3}{2}\right)^n = +\infty$).
   * **Justification:** This is a geometric sequence $r^n$ with base $r = \frac{3}{2} > 1$. Writing $\frac{3}{2} = 1 + \frac{1}{2}$, Bernoulli's inequality gives $\left(1 + \frac{1}{2}\right)^n \ge 1 + \frac{n}{2}$, which grows without bound as $n \to \infty$.

3. **$c_n = (-1)^n$:**
   * **Behavior:** **Bounded, oscillating, and divergent** (no limit exists).
   * **Justification:** The sequence alternates indefinitely between $-1$ (for odd $n$) and $1$ (for even $n$). Because two subsequences converge to different limits ($\lim_{k\to\infty} c_{2k} = 1$ and $\lim_{k\to\infty} c_{2k+1} = -1$), the sequence does not approach a single limit.

4. **$d_n = \frac{(-1)^n}{n}$:**
   * **Behavior:** **Oscillating and convergent to $0$** ($\lim_{n\to\infty}\frac{(-1)^n}{n} = 0$).
   * **Justification:** The terms alternate in sign, but their magnitudes $\left\vert{}\frac{(-1)^n}{n}\right\vert{} = \frac{1}{n}$ shrink to $0$. By the squeeze theorem, since $-\frac{1}{n} \le \frac{(-1)^n}{n} \le \frac{1}{n}$ for all $n \ge 1$ and both bounding sequences tend to $0$, the sequence converges to $0$.

---