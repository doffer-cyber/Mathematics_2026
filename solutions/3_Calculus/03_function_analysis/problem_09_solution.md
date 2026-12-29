### Problem 8. The Second Derivative

Consider the function

$$f(x) = x^4 - 4x^2.$$

**Domain.** $D = \mathbb{R}$.

**First derivative and critical points.**

$$f'(x) = 4x^3 - 8x = 4x(x^2 - 2) = 4x(x - \sqrt{2})(x + \sqrt{2}).$$

The critical points are $x_1 = -\sqrt{2}$, $x_2 = 0$, and $x_3 = \sqrt{2}$.

**Second derivative.**

$$f''(x) = 12x^2 - 8 = 4(3x^2 - 2).$$

**Local extrema (second derivative test).**

- At $x = -\sqrt{2}$: $f''(-\sqrt{2}) = 12(2) - 8 = 16 > 0$, so $f$ has a local minimum:

$$f(-\sqrt{2}) = (-\sqrt{2})^4 - 4(-\sqrt{2})^2 = 4 - 8 = -4.$$

- At $x = 0$: $f''(0) = -8 < 0$, so $f$ has a local maximum:

$$f(0) = 0.$$

- At $x = \sqrt{2}$: $f''(\sqrt{2}) = 16 > 0$, so $f$ has a local minimum:

$$f(\sqrt{2}) = -4.$$

**Convexity, concavity, and inflection points.** Setting $f''(x) = 0$:

$$3x^2 - 2 = 0 \implies x = \pm\sqrt{\frac{2}{3}} = \pm\frac{\sqrt{6}}{3}.$$

Sign of $f''(x)$:

- On $(-\infty, -\sqrt{6}/3)$: $f''(x) > 0$, so $f$ is convex (concave up).
- On $(-\sqrt{6}/3, \sqrt{6}/3)$: $f''(x) < 0$, so $f$ is concave (concave down).
- On $(\sqrt{6}/3, \infty)$: $f''(x) > 0$, so $f$ is convex (concave up).

Since $f''$ changes sign at $x = \pm\sqrt{6}/3$, the inflection points are

$$\left(-\frac{\sqrt{6}}{3}, -\frac{20}{9}\right), \qquad \left(\frac{\sqrt{6}}{3}, -\frac{20}{9}\right),$$

where

$$f\left(\pm\sqrt{\frac{2}{3}}\right) = \frac{4}{9} - \frac{8}{3} = -\frac{20}{9}.$$

**Graph sketch.** The curve is even (symmetric with respect to the $y$-axis), touches the origin as a local maximum, has inflection points at $(\pm\sqrt{6}/3, -20/9)$, and reaches global minima at $(\pm\sqrt{2}, -4)$.

```text
          y
          ^
          |
   \      * (0, 0)     /
----+----/ \----------+---> x
   -2   /   \         2
       o     o  (inflection points)
       \     /
        *   *   (minima at (+/- sqrt(2), -4))
```

---