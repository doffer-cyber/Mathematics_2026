### Problem 14. Continuity and Differentiability of a Piecewise Function

Investigate the behavior at $x=0$ of

$$
f(x)=
\begin{cases}
x^2,&x\ge0, \\
ax,&x<0.
\end{cases}
$$

For which values of $a$ is the function continuous? For which values do the one-sided derivatives exist and agree? For which value of $a$ is the function differentiable? Explain why continuity alone is not sufficient.

> **Why this problem:** it requires an organized argument and a clear distinction between two concepts.

---

#### Solution

**1. Continuity at $x = 0$**

Compute the function value and the one-sided limits at $x = 0$:

* $f(0) = 0^2 = 0$,
* $\lim_{x\to 0^+} f(x) = \lim_{x\to 0^+} x^2 = 0$,
* $\lim_{x\to 0^-} f(x) = \lim_{x\to 0^-} ax = 0$.

Because $\lim_{x\to 0^-} f(x) = \lim_{x\to 0^+} f(x) = f(0) = 0$ holds for every real number $a$, the function $f$ is **continuous at $x = 0$ for all $a \in \mathbb{R}$**.

**2. One-sided derivatives at $x = 0$**

Use the definition of one-sided derivatives at $x = 0$ (with $f(0) = 0$):

* **Right-hand derivative $f'_+(0)$:**

$$
f'_+(0) = \lim_{h\to 0^+}\frac{f(0 + h) - f(0)}{h} = \lim_{h\to 0^+}\frac{h^2 - 0}{h} = \lim_{h\to 0^+} h = 0.
$$

* **Left-hand derivative $f'_-(0)$:**

$$
f'_-(0) = \lim_{h\to 0^-}\frac{f(0 + h) - f(0)}{h} = \lim_{h\to 0^-}\frac{ah - 0}{h} = \lim_{h\to 0^-} a = a.
$$

Both one-sided derivatives exist for **all $a \in \mathbb{R}$**, and they agree ($f'_-(0) = f'_+(0)$) if and only if

$$
a = 0.
$$

**3. Differentiability at $x = 0$**

A function is differentiable at $x = 0$ if and only if both one-sided derivatives exist and are equal. Therefore, $f$ is **differentiable at $x = 0$ only for $a = 0$** (in which case $f'(0) = 0$).

**4. Why continuity alone is not sufficient**

Continuity at $x = 0$ only guarantees that the left and right pieces of the graph meet without a break at $(0, 0)$. For $a \neq 0$, the graph arrives at $(0, 0)$ from the left with slope $a \neq 0$ and leaves to the right with slope $0$, forming a **sharp corner (kink)** at the origin where no unique tangent line exists.

---