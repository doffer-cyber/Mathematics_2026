### Exercise 5. Angle Between Vectors

Given $u = (1, 1, 0)$ and $v = (1, 0, 1)$:

**1. Prediction from the sign of $u \cdot v$.**

$$
u \cdot v = (1)(1) + (1)(0) + (0)(1) = 1 > 0.
$$

Because $u \cdot v > 0$, we have $\cos\theta > 0$, which predicts that the angle $\theta$ between $u$ and $v$ is **acute** ($0 < \theta < \frac{\pi}{2}$).

**2. Exact calculation of the angle.** Computing the norms:

$$
\|u\| = \sqrt{1^2 + 1^2 + 0^2} = \sqrt{2}, \qquad \|v\| = \sqrt{1^2 + 0^2 + 1^2} = \sqrt{2}.
$$

Using the dot-product formula:

$$
\cos\theta = \frac{u \cdot v}{\|u\|\,\|v\|} = \frac{1}{\sqrt{2} \cdot \sqrt{2}} = \frac{1}{2}.
$$

Therefore,

$$
\theta = \arccos\left(\frac{1}{2}\right) = \frac{\pi}{3} = 60^\circ.
$$

**3. Comparison with the prediction.** The exact angle is $60^\circ$ ($\frac{\pi}{3}$), which lies strictly between $0^\circ$ and $90^\circ$ and is therefore acute, matching the prediction from the positive dot product.

---