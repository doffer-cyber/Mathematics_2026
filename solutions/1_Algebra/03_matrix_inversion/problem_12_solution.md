### Exercise 12. Finding Inverses Without Starting from Scratch

It is known that

$$A^{-1}= \begin{pmatrix} 2 & -1 \\ -3 & 2 \\ \end{pmatrix}.$$

Without finding $A$, compute $(3A)^{-1}$, $(A^T)^{-1}$, and $(A^2)^{-1}$. Justify each result using the appropriate property.

> **Why this exercise:** teaches how to use inverse properties instead of carrying out unnecessary full calculations.

---

#### Solution

**1. Computation of $(3A)^{-1}$**

Using the scalar multiple property $(cA)^{-1} = \frac{1}{c}A^{-1}$ for any nonzero scalar $c$ (justified since $(3A)\left(\frac{1}{3}A^{-1}\right) = \left(3 \cdot \frac{1}{3}\right)(AA^{-1}) = I$):

$$(3A)^{-1} = \frac{1}{3}A^{-1} = \frac{1}{3} \begin{pmatrix} 2 & -1 \\ -3 & 2 \\ \end{pmatrix} = \begin{pmatrix} \frac{2}{3} & -\frac{1}{3} \\ -1 & \frac{2}{3} \\ \end{pmatrix}.$$

**2. Computation of $(A^T)^{-1}$**

Using the transpose-inverse property $(A^T)^{-1} = (A^{-1})^T$ (justified by taking the transpose of $AA^{-1} = I$, which gives $(A^{-1})^T A^T = I^T = I$):

$$(A^T)^{-1} = (A^{-1})^T = \begin{pmatrix} 2 & -1 \\ -3 & 2 \\ \end{pmatrix}^T = \begin{pmatrix} 2 & -3 \\ -1 & 2 \\ \end{pmatrix}.$$

**3. Computation of $(A^2)^{-1}$**

Using the product/power inverse property $(A^2)^{-1} = (AA)^{-1} = A^{-1}A^{-1} = (A^{-1})^2$ (justified since $A^2(A^{-1})^2 = A(AA^{-1})A^{-1} = AIA^{-1} = AA^{-1} = I$):

$$\begin{aligned} (A^2)^{-1} = (A^{-1})^2 &= \begin{pmatrix} 2 & -1 \\ -3 & 2 \\ \end{pmatrix} \begin{pmatrix} 2 & -1 \\ -3 & 2 \\ \end{pmatrix} \\ &= \begin{pmatrix} 2 \cdot 2 + (-1)(-3) & 2(-1) + (-1)(2) \\ (-3)(2) + 2(-3) & (-3)(-1) + 2 \cdot 2 \\ \end{pmatrix} \\ &= \begin{pmatrix} 7 & -4 \\ -12 & 7 \\ \end{pmatrix}. \end{aligned}$$

---
