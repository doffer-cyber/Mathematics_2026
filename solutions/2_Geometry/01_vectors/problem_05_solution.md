### Exercise 5. Angle Between Vectors

Given $u=(1,1,0)$ and $v=(1,0,1)$:

1. Use the sign of $u\cdot v$ to predict the type of angle.
2. Compute the angle.
3. Compare the result with the prediction.

> **Why this exercise:** teaches how to extract qualitative information first and only then perform the exact calculation.

---

#### Solution

**1. Qualitative prediction from the sign of $u \cdot v$**

Compute the dot product:

$$
u \cdot v = (1)(1) + (1)(0) + (0)(1) = 1
$$

Since $u \cdot v = 1 > 0$ and both vectors are nonzero, $\cos\theta > 0$, which predicts that the angle $\theta$ between $u$ and $v$ is **acute** ($0^\circ \le \theta < 90^\circ$).

**2. Exact computation of the angle**

Compute the norms of $u$ and $v$:

$$
\|u\| = \sqrt{1^2 + 1^2 + 0^2} = \sqrt{2}, \qquad \|v\| = \sqrt{1^2 + 0^2 + 1^2} = \sqrt{2}
$$

Use the dot product angle formula:

$$
\cos\theta = \frac{u \cdot v}{\|u\|\,\|v\|} = \frac{1}{\sqrt{2} \cdot \sqrt{2}} = \frac{1}{2}
$$

Since $\theta \in [0, \pi]$, this yields:

$$
\theta = \arccos\left(\frac{1}{2}\right) = \frac{\pi}{3}\,\mathrm{rad} = 60^\circ
$$

**3. Comparison with prediction**

The computed angle $\theta = 60^\circ$ lies strictly between $0^\circ$ and $90^\circ$, confirming the prediction that the angle is acute.

---