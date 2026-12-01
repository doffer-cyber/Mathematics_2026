### Exercise 13. Undoing a Composite Transformation

The matrices

$$S= \begin{pmatrix} 2 & 0 \\ 0 & 1 \\ \end{pmatrix},\qquad H= \begin{pmatrix} 1 & 1 \\ 0 & 1 \\ \end{pmatrix}$$

describe nonuniform scaling and shear. For $T=HS$, find $T^{-1}$ in two ways:

1. first compute $T$, then its inverse,
2. use $(HS)^{-1}=S^{-1}H^{-1}$.

Compare the results. Additionally compute $H^{-1}S^{-1}$ and verify that the incorrect order gives a different matrix. Explain the rule: “when undoing a composition of operations, we undo them from the end.”

> **Why this exercise:** reinforces the inverse of a product in a less direct configuration.

---

#### Solution

**Method 1: Compute $T = HS$ first, then invert $T$**

Multiply $H$ and $S$:

$$T = HS = \begin{pmatrix} 1 & 1 \\ 0 & 1 \\ \end{pmatrix} \begin{pmatrix} 2 & 0 \\ 0 & 1 \\ \end{pmatrix} = \begin{pmatrix} 2 & 1 \\ 0 & 1 \\ \end{pmatrix}.$$

Compute the determinant $\det T = 2 \cdot 1 - 1 \cdot 0 = 2 \neq 0$, and apply the $2 \times 2$ inverse formula:

$$T^{-1} = \frac{1}{2} \begin{pmatrix} 1 & -1 \\ 0 & 2 \\ \end{pmatrix} = \begin{pmatrix} \frac{1}{2} & -\frac{1}{2} \\ 0 & 1 \\ \end{pmatrix}.$$

**Method 2: Use $(HS)^{-1} = S^{-1}H^{-1}$**

Find the individual inverses of $S$ and $H$:

$$S^{-1} = \begin{pmatrix} \frac{1}{2} & 0 \\ 0 & 1 \\ \end{pmatrix}, \qquad H^{-1} = \begin{pmatrix} 1 & -1 \\ 0 & 1 \\ \end{pmatrix}.$$

Multiply $S^{-1}$ on the left by $H^{-1}$ on the right:

$$S^{-1}H^{-1} = \begin{pmatrix} \frac{1}{2} & 0 \\ 0 & 1 \\ \end{pmatrix} \begin{pmatrix} 1 & -1 \\ 0 & 1 \\ \end{pmatrix} = \begin{pmatrix} \frac{1}{2} & -\frac{1}{2} \\ 0 & 1 \\ \end{pmatrix}.$$

Both methods produce the exact same matrix $T^{-1} = \begin{pmatrix} \frac{1}{2} & -\frac{1}{2} \\ 0 & 1 \\ \end{pmatrix}$.

**Computation of $H^{-1}S^{-1}$ (incorrect order)**

Multiplying in the unreversed order gives:

$$H^{-1}S^{-1} = \begin{pmatrix} 1 & -1 \\ 0 & 1 \\ \end{pmatrix} \begin{pmatrix} \frac{1}{2} & 0 \\ 0 & 1 \\ \end{pmatrix} = \begin{pmatrix} \frac{1}{2} & -1 \\ 0 & 1 \\ \end{pmatrix}.$$

Since $-\frac{1}{2} \neq -1$, we see that $H^{-1}S^{-1} \neq S^{-1}H^{-1} = T^{-1}$.

**Explanation of the reversal rule**

In the composite transformation $Tx = H(Sx)$, the scaling $S$ is applied to $x$ first, and the shear $H$ is applied second to the result $Sx$. To recover the original vector $x$, the most recently applied operation ($H$) must be undone first using $H^{-1}$, returning $Sx$; only then can the initial operation ($S$) be undone using $S^{-1}$, returning $x$:

$$(S^{-1}H^{-1})(HS)x = S^{-1}(H^{-1}H)Sx = S^{-1}ISx = S^{-1}Sx = x.$$

---