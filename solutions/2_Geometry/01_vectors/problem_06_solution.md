### Exercise 6. Projection and Perpendicular Component

Find the projection of $u=(4,2)$ onto the direction $v=(1,1)$. Then compute

$$
r=u-\mathrm{proj}_v\,u
$$

and verify that $r\cdot v=0$. Explain this result geometrically.

> **Why this exercise:** shows projection as a decomposition into parallel and perpendicular components.

---

#### Solution

**Projection of $u$ onto $v$**

Compute $u \cdot v$ and $\|v\|^2$:

$$
u \cdot v = (4)(1) + (2)(1) = 6, \qquad \|v\|^2 = 1^2 + 1^2 = 2
$$

Apply the orthogonal projection formula:

$$
\mathrm{proj}_v\,u = \frac{u \cdot v}{\|v\|^2}v = \frac{6}{2}(1, 1) = 3(1, 1) = (3, 3)
$$

**Perpendicular component $r$**

$$
r = u - \mathrm{proj}_v\,u = (4, 2) - (3, 3) = (1, -1)
$$

**Verification that $r \cdot v = 0$**

$$
r \cdot v = (1)(1) + (-1)(1) = 1 - 1 = 0
$$

**Geometric explanation**

Orthogonal projection decomposes the vector $u$ into a sum of two mutually perpendicular vectors:

$$
u = \mathrm{proj}_v\,u + r
$$

The component $\mathrm{proj}_v\,u = (3, 3)$ is the shadow of $u$ cast perpendicularly onto the line spanned by $v$, while $r = (1, -1)$ is the shortest displacement vector connecting the tip of $\mathrm{proj}_v\,u$ on that line to the tip of $u$. Because the shortest segment from a point to a line meets the line at a right angle, $r$ is orthogonal to $v$.

---
