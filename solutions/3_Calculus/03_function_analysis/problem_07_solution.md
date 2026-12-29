### Problem 7. A Trigonometric Function

Consider the function

$$f(x) = \sin x + \cos x, \qquad x \in [0, 2\pi].$$

**Derivative and critical points.** Differentiating gives

$$f'(x) = \cos x - \sin x.$$

Setting $f'(x) = 0$:

$$\cos x - \sin x = 0 \implies \sin x = \cos x \implies \tan x = 1.$$

In the interval $[0, 2\pi]$, the solutions are

$$x_1 = \frac{\pi}{4}, \qquad x_2 = \frac{5\pi}{4}.$$

**Monotonicity.** Testing the sign of $f'(x) = \cos x - \sin x$ on the subintervals of $[0, 2\pi]$:

- On $[0, \pi/4)$: $f'(0) = 1 > 0$, so $f$ is strictly increasing.
- On $(\pi/4, 5\pi/4)$: $f'(\pi/2) = -1 < 0$, so $f$ is strictly decreasing.
- On $(5\pi/4, 2\pi]$: $f'(3\pi/2) = 1 > 0$, so $f$ is strictly increasing.

**Values at critical points and endpoints.**

- $f(0) = \sin 0 + \cos 0 = 0 + 1 = 1$.
- $f\left(\frac{\pi}{4}\right) = \frac{\sqrt{2}}{2} + \frac{\sqrt{2}}{2} = \sqrt{2} \approx 1.414$.
- $f\left(\frac{5\pi}{4}\right) = -\frac{\sqrt{2}}{2} - \frac{\sqrt{2}}{2} = -\sqrt{2} \approx -1.414$.
- $f(2\pi) = \sin(2\pi) + \cos(2\pi) = 0 + 1 = 1$.

**Extrema on $[0, 2\pi]$.**

- Global maximum: $f(\pi/4) = \sqrt{2}$.
- Global minimum: $f(5\pi/4) = -\sqrt{2}$.
- At the endpoints, $f(0) = f(2\pi) = 1$, which is strictly between $-\sqrt{2}$ and $\sqrt{2}$ (a local minimum relative to the right side at $x = 0$, and a local maximum relative to the left side at $x = 2\pi$).

---