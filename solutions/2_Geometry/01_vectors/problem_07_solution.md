### Exercise 7. Linear Dependence Without Heavy Computation

Given

$$
u=(1,2,3),\qquad v=(2,4,6),\qquad w=(0,1,1).
$$

Identify a specific relation between $u$ and $v$, decide whether the three vectors can be linearly independent, and explain why no long calculation is needed.

> **Why this exercise:** develops the habit of recognizing structure before applying a computational procedure.

---

#### Solution

**Specific relation between $u$ and $v$**

Every coordinate of $v$ is twice the corresponding coordinate of $u$:

$$
v = 2u
$$

Equivalently, $2u - v = (0, 0, 0)$.

**Linear independence decision**

The set $\{u, v, w\}$ **cannot be linearly independent**; it is **linearly dependent**.

**Explanation**

A set of vectors is linearly dependent if there exists a nontrivial linear combination equal to the zero vector. Using the relation $v = 2u$, we immediately form:

$$
2u - 1v + 0w = (0, 0, 0)
$$

Because the coefficients $(2, -1, 0)$ are not all zero, linear dependence is established directly without computing a $3 \times 3$ determinant or performing Gaussian elimination (and in general, any set containing two proportional vectors is automatically linearly dependent regardless of the remaining vectors).