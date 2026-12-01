### Exercise 3. When Can Matrices Be Multiplied?

The matrix sizes are

$$
A_{2\times3},\qquad B_{3\times4},\qquad C_{4\times2},\qquad D_{2\times2}.
$$

For the products

$$
AB,\ BA,\ BC,\ CB,\ AC,\ CA,\ AD,\ DA
$$

determine whether they are defined. If so, state the size of the result. Justify each decision using the dimension compatibility condition.

> **Why this exercise:** forces an understanding of dimension compatibility before carrying out any calculation.

---

#### Solution

**Dimension compatibility condition**

A matrix product $XY$ is defined if and only if the number of columns of the left factor $X$ equals the number of rows of the right factor $Y$. If $X$ has size $m \times n$ and $Y$ has size $n \times p$, then the product $XY$ has size $m \times p$.

| Product | Factor dimensions | Inner dimensions equal? | Defined? | Result size |
| :--- | :--- | :--- | :--- | :--- |
| $AB$ | $(2 \times 3)(3 \times 4)$ | $3 = 3$ | Yes | $2 \times 4$ |
| $BA$ | $(3 \times 4)(2 \times 3)$ | $4 \neq 2$ | No | — |
| $BC$ | $(3 \times 4)(4 \times 2)$ | $4 = 4$ | Yes | $3 \times 2$ |
| $CB$ | $(4 \times 2)(3 \times 4)$ | $2 \neq 3$ | No | — |
| $AC$ | $(2 \times 3)(4 \times 2)$ | $3 \neq 4$ | No | — |
| $CA$ | $(4 \times 2)(2 \times 3)$ | $2 = 2$ | Yes | $4 \times 3$ |
| $AD$ | $(2 \times 3)(2 \times 2)$ | $3 \neq 2$ | No | — |
| $DA$ | $(2 \times 2)(2 \times 3)$ | $2 = 2$ | Yes | $2 \times 3$ |

---