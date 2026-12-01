### Exercise 14. A $0/0$ Limit with Trigonometry

Compute

$$\lim_{x\to0}\frac{1-\cos x}{x^2}.$$

Justify the result without using l'Hôpital's rule, using a trigonometric identity and the fundamental limit.

> **Why this exercise:** requires combining two known tools in one argument.

---

#### Solution

**Method 1: Using the half-angle identity**

Apply the trigonometric identity $1 - \cos x = 2\sin^2\left(\frac{x}{2}\right)$:

$$\begin{aligned} \lim_{x\to0}\frac{1-\cos x}{x^2} &= \lim_{x\to0}\frac{2\sin^2\left(\frac{x}{2}\right)}{x^2} \\ &= \lim_{x\to0}\frac{2\sin^2\left(\frac{x}{2}\right)}{4\left(\frac{x}{2}\right)^2} \\ &= \frac{1}{2}\lim_{x\to0}\left(\frac{\sin\left(\frac{x}{2}\right)}{\frac{x}{2}}\right)^2. \end{aligned}$$

Using $u = \frac{x}{2} \to 0$ as $x \to 0$ and the fundamental limit $\lim_{u\to0}\frac{\sin u}{u} = 1$:

$$\frac{1}{2}\left(\lim_{u\to0}\frac{\sin u}{u}\right)^2 = \frac{1}{2} \cdot 1^2 = \frac{1}{2}.$$

**Method 2: Multiplying by the conjugate $1 + \cos x$**

Multiply numerator and denominator by $1 + \cos x$ and use $1 - \cos^2 x = \sin^2 x$:

$$\begin{aligned} \lim_{x\to0}\frac{1-\cos x}{x^2} &= \lim_{x\to0}\frac{(1-\cos x)(1+\cos x)}{x^2(1+\cos x)} \\ &= \lim_{x\to0}\frac{\sin^2 x}{x^2(1+\cos x)} \\ &= \left(\lim_{x\to0}\frac{\sin x}{x}\right)^2 \cdot \lim_{x\to0}\frac{1}{1+\cos x} \\ &= 1^2 \cdot \frac{1}{1 + \cos 0} \\ &= \frac{1}{2}. \end{aligned}$$

---