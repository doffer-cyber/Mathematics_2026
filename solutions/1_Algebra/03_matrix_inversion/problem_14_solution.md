### Exercise 14. A Matrix That Is Its Own Inverse

Assume that a square matrix $A$ satisfies

$$A^2=I.$$

Show that

$$A^{-1}=A.$$

Then give an example of a $2\times2$ matrix different from $I$ and $-I$ that satisfies this condition, and verify it by multiplication.

> **Why this exercise:** requires using the definition of the inverse in a short argument and constructing an example independently, without introducing a new topic.

---

#### Solution

**Proof that $A^{-1} = A$**

By definition, a square matrix $B$ is the inverse of $A$ if $AB = I$ and $BA = I$. Rewrite the given condition $A^2 = I$ as a product of two factors:

$$A \cdot A = I.$$

Both left multiplication and right multiplication of $A$ by $A$ yield the identity matrix $I$. By uniqueness of the matrix inverse, it follows directly that $A$ is invertible and

$$A^{-1} = A.$$

**Example of a $2 \times 2$ matrix with $A^2 = I$ ($A \neq \pm I$)**

Consider the reflection matrix across the line $y = x$:

$$A = \begin{pmatrix} 0 & 1 \\ 1 & 0 \\ \end{pmatrix}.$$

Clearly $A \neq I$ and $A \neq -I$.

**Verification by multiplication**

$$A^2 = AA = \begin{pmatrix} 0 & 1 \\ 1 & 0 \\ \end{pmatrix} \begin{pmatrix} 0 & 1 \\ 1 & 0 \\ \end{pmatrix} = \begin{pmatrix} 0 \cdot 0 + 1 \cdot 1 & 0 \cdot 1 + 1 \cdot 0 \\ 1 \cdot 0 + 0 \cdot 1 & 1 \cdot 1 + 0 \cdot 0 \\ \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ 0 & 1 \\ \end{pmatrix} = I.$$

---