### Exercise 7. Linear Dependence Without Heavy Computation

Given

$$
u = (1, 2, 3), \qquad v = (2, 4, 6), \qquad w = (0, 1, 1).
$$

**1. Relation between $u$ and $v$.** Comparing components directly:

$$
v = (2, 4, 6) = 2(1, 2, 3) = 2u.
$$

Thus $v$ is a scalar multiple of $u$.

**2. Linear independence.** The three vectors **cannot be linearly independent**; they are **linearly dependent**. Writing a nontrivial linear combination equal to the zero vector:

$$
2u - v + 0w = (2, 4, 6) - (2, 4, 6) + (0, 0, 0) = (0, 0, 0),
$$

with coefficients $(2, -1, 0) \neq (0, 0, 0)$.

**3. Why no long calculation is needed.** A set of vectors is linearly dependent whenever any proper subset is already linearly dependent. Because $u$ and $v$ are collinear ($v = 2u$), the pair $\{u, v\}$ is dependent, so adding any third vector $w$ automatically yields a linearly dependent set—no determinant or Gaussian elimination is required.