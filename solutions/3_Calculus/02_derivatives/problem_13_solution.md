### Problem 13. A Multi-Layer Composition

For

$$
f(x)=e^{\sin(x^2)}
$$

compute the derivative. First write the layers

$$
x\longrightarrow x^2\longrightarrow \sin(x^2)\longrightarrow e^{\sin(x^2)}
$$

and explain why differentiation moves through them in the reverse order.

> **Why this problem:** it develops the chain rule as a method for working with multiple layers.

---

#### Solution

**Composition layers**

$$
x \longrightarrow u = x^2 \longrightarrow v = \sin u = \sin(x^2) \longrightarrow y = e^v = e^{\sin(x^2)}.
$$

**Computation of $f'(x)$**

Differentiating from the outermost layer inward:

$$
\begin{aligned}
f'(x) &= \frac{dy}{dv} \cdot \frac{dv}{du} \cdot \frac{du}{dx} \\
      &= e^{\sin(x^2)} \cdot \cos(x^2) \cdot 2x \\
      &= 2x\cos(x^2)e^{\sin(x^2)}.
\end{aligned}
$$

**Why differentiation moves in the reverse order**

When evaluating $f(x)$, $x$ is transformed from the inside out ($x \to u \to v \to y$). However, at the moment of differentiation, $f$ is expressed directly as a function of the outermost intermediate variable $v$ ($y = e^v$), not directly in terms of $x$. Therefore, the derivative rule we know immediately applies to the outermost operation first ($\frac{dy}{dv} = e^v$), leaving the inner variable $v = \sin(x^2)$ intact as its argument; we then differentiate $v$ with respect to $u$, and finally $u$ with respect to $x$, peeling off one outer layer at each step.

---