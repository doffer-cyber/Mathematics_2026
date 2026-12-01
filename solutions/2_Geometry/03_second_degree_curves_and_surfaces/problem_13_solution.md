### Exercise 13. Intersection of a Sphere and a Plane

Given the sphere

$$x^2+y^2+z^2=25$$

and the plane $z=3$, find the equation of the intersection curve and its radius. Then describe what happens for $z=c$ depending on $c$.

> **Why this exercise:** connects a surface equation with the geometry of its intersection.

---

#### Solution

**Intersection with the plane $z = 3$**

Substitute $z = 3$ into the equation of the sphere:

$$\begin{aligned} x^2 + y^2 + 3^2 &= 25 \\ x^2 + y^2 + 9 &= 25 \\ x^2 + y^2 &= 16 \end{aligned}$$

* **Equation of the intersection curve:**

$$\begin{cases} x^2 + y^2 = 16, \\ z = 3. \end{cases}$$

* **Geometry and radius:** It is a **circle** lying in the plane $z = 3$, centered at $(0, 0, 3)$, with radius $r = \sqrt{16} = 4$.

**General case for $z = c$**

Substituting $z = c$ into $x^2 + y^2 + z^2 = 25$ gives:

$$x^2 + y^2 = 25 - c^2$$

* **$\vert{}c\vert{} < 5$:** Since $25 - c^2 > 0$, the intersection is a **circle** in the plane $z = c$ centered at $(0, 0, c)$ with radius $r(c) = \sqrt{25 - c^2}$. The maximum radius $r = 5$ occurs at the equator $c = 0$.
* **$c = 5$ or $c = -5$:** Since $25 - c^2 = 0$, the plane is tangent to the sphere and the intersection is a **single point**: $(0, 0, 5)$ or $(0, 0, -5)$, respectively.
* **$\vert{}c\vert{} > 5$:** Since $25 - c^2 < 0$, the equation $x^2 + y^2 = 25 - c^2$ has no real solutions, so the intersection is **empty**.

---