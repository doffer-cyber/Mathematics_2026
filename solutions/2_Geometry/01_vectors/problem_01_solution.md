### Exercise 1. Vector Operations and Their Meaning

For $u=(2,-1,3)$ and $v=(-1,4,2)$ compute

$$
u+v,\qquad u-v,\qquad 3u-2v.
$$

Then verify that $(u+v)-v=u$, and explain geometrically what adding two vectors means.

> **Why this exercise:** reinforces basic operations and immediately connects them with their geometric meaning.

---

#### Solution

**Componentwise calculations**

1. **Sum $u + v$:**

$$
u + v = (2 + (-1), -1 + 4, 3 + 2) = (1, 3, 5)
$$

2. **Difference $u - v$:**

$$
u - v = (2 - (-1), -1 - 4, 3 - 2) = (3, -5, 1)
$$

3. **Linear combination $3u - 2v$:**

$$
\begin{aligned}
3u - 2v &= 3(2, -1, 3) - 2(-1, 4, 2) \\
        &= (6, -3, 9) - (-2, 8, 4) \\
        &= (8, -11, 5)
\end{aligned}
$$

**Verification of $(u + v) - v = u$**

Subtracting $v = (-1, 4, 2)$ from $u + v = (1, 3, 5)$ gives:

$$
(u + v) - v = (1 - (-1), 3 - 4, 5 - 2) = (2, -1, 3) = u
$$

**Geometric meaning of vector addition**

Geometrically, vector addition represents the **composition of displacements** (consecutive translations in space):

* **Triangle (head-to-tail) rule:** Placing the tail of $v$ at the head of $u$ produces a combined displacement from the tail of $u$ to the head of $v$, represented by $u + v$.
* **Parallelogram rule:** When $u$ and $v$ share the same initial point, $u + v$ is the main diagonal of the parallelogram spanned by $u$ and $v$.

---