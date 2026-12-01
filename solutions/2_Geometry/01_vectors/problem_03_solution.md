### Exercise 3. Vector Normalization

For $v=(3,4)$ find a unit vector $e$ with the same direction and orientation. Check that $\|e\|=1$, reconstruct $v$ in the form $v=\|v\|e$, and explain what changes during normalization and what remains unchanged.

> **Why this exercise:** teaches how to separate direction from vector length.

---

#### Solution

**Norm of $v$ and unit vector $e$**

First compute the length of $v = (3, 4)$:

$$
\|v\| = \sqrt{3^2 + 4^2} = \sqrt{9 + 16} = \sqrt{25} = 5
$$

Divide $v$ by its norm $\|v\|$ to obtain the unit vector $e$:

$$
e = \frac{v}{\|v\|} = \frac{1}{5}(3, 4) = \left(\frac{3}{5}, \frac{4}{5}\right)
$$

**Verification that $\|e\| = 1$**

$$
\|e\| = \sqrt{\left(\frac{3}{5}\right)^2 + \left(\frac{4}{5}\right)^2} = \sqrt{\frac{9}{25} + \frac{16}{25}} = \sqrt{\frac{25}{25}} = 1
$$

**Reconstruction of $v$**

Multiplying $e$ by the scalar $\|v\| = 5$ gives:

$$
\|v\|e = 5\left(\frac{3}{5}, \frac{4}{5}\right) = (3, 4) = v
$$

**What changes and what remains unchanged**

* **Changes:** The **magnitude (length)** changes from $\|v\| = 5$ to $\|e\| = 1$ (the vector is rescaled by the positive factor $\frac{1}{\|v\|}$).
* **Remains unchanged:** Because the scaling factor $\frac{1}{\|v\|} > 0$ is strictly positive, both the **direction** (the line along which the vector lies) and the **orientation** (the sense in which it points along that line) remain identical.

---
