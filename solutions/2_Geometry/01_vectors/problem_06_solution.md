### Exercise 6. Projection and Perpendicular Component

Given $u = (4, 2)$ and $v = (1, 1)$:

**1. Projection of $u$ onto $v$.** Computing the required dot products:

$$
u \cdot v = (4)(1) + (2)(1) = 6, \qquad v \cdot v = 1^2 + 1^2 = 2.
$$

Thus,

$$
\mathrm{proj}_v\,u = \frac{u \cdot v}{v \cdot v}\,v = \frac{6}{2}(1, 1) = 3(1, 1) = (3, 3).
$$

**2. Perpendicular component $r$.**

$$
r = u - \mathrm{proj}_v\,u = (4, 2) - (3, 3) = (1, -1).
$$

**3. Verification that $r \cdot v = 0$.**

$$
r \cdot v = (1)(1) + (-1)(1) = 1 - 1 = 0.
$$

**Geometric explanation.** The projection $\mathrm{proj}_v\,u = (3, 3)$ is the foot of the perpendicular dropped from the tip of $u$ onto the line spanned by $v$. This decomposes $u$ into two orthogonal components:

$$
u = \mathrm{proj}_v\,u + r = (3, 3) + (1, -1),
$$

where $\mathrm{proj}_v\,u$ is parallel to $v$ and $r$ is perpendicular to $v$.

---