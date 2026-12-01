### Exercise 12. Recognizing a Surface from Cross-Sections

A certain surface has the following properties:
- the cross-section $z=0$ is a point,
- for $z>0$, the cross-sections $z=\mathrm{const}$ are circles with increasing radius,
- vertical cross-sections through the $Oz$ axis are parabolas.

Propose a simple equation for such a surface and justify your choice.

> **Why this exercise:** reverses the usual reasoning: from geometry to an equation.

---

#### Solution

**Proposed equation**

$$z = x^2 + y^2$$

(More generally, $z = k(x^2 + y^2)$ for any constant $k > 0$.)

**Justification**

1. **Cross-section at $z = 0$:**
   Setting $z = 0$ gives $x^2 + y^2 = 0$, whose only real solution is $(x, y) = (0, 0)$. Thus, the intersection with the plane $z = 0$ is the single point $(0, 0, 0)$.
2. **Horizontal cross-sections for $z = c > 0$:**
   Setting $z = c > 0$ gives $x^2 + y^2 = c$, which is a circle in the plane $z = c$ centered on the $Oz$ axis with radius $r(c) = \sqrt{c}$. Because $\sqrt{c}$ is strictly increasing for $c > 0$, the circle radius grows as $z$ increases. (For $z < 0$, $x^2 + y^2 = c$ has no real points, so the surface starts at $z = 0$.)
3. **Vertical cross-sections through the $Oz$ axis:**
   Any vertical plane containing the $Oz$ axis can be parameterized by $x = t\cos\theta$, $y = t\sin\theta$ for a fixed angle $\theta$ and signed radial distance $t \in \mathbb{R}$. Substituting into the equation gives:

$$z = (t\cos\theta)^2 + (t\sin\theta)^2 = t^2(\cos^2\theta + \sin^2\theta) = t^2$$

   In every vertical plane through the $Oz$ axis, the cross-section is the parabola $z = t^2$.

---