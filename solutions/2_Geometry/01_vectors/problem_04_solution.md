### Exercise 3. Vector Normalization

Given $v = (3, 4)$:

**1. Norm of $v$.**

$$
\|v\| = \sqrt{3^2 + 4^2} = \sqrt{9 + 16} = \sqrt{25} = 5.
$$

**2. Unit vector $e$.** Dividing $v$ by its norm:

$$
e = \frac{v}{\|v\|} = \frac{1}{5}(3, 4) = \left(\frac{3}{5}, \frac{4}{5}\right).
$$

**3. Verification that $\|e\| = 1$.**

$$
\begin{aligned}
\|e\| &= \sqrt{\left(\frac{3}{5}\right)^2 + \left(\frac{4}{5}\right)^2} \\
      &= \sqrt{\frac{9}{25} + \frac{16}{25}} \\
      &= \sqrt{\frac{25}{25}} = 1.
\end{aligned}
$$

**4. Reconstruction of $v$.**

$$
\|v\|e = 5\left(\frac{3}{5}, \frac{4}{5}\right) = (3, 4) = v.
$$

**What changes and what remains unchanged.** Because $e$ is obtained by multiplying $v$ by the positive scalar $\frac{1}{\|v\|} = \frac{1}{5}$:

- **Changes:** the length (magnitude) is scaled from $5$ to $1$.
- **Unchanged:** the direction and orientation of the vector remain identical.

---