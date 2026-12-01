### Exercise 10. Continuity of a Piecewise Function

Find $a$ so that

$$f(x)= \begin{cases} ax+1,&x<2, \\ x^2-1,&x\ge2 \end{cases}$$

is continuous at $x=2$. Explicitly compare the left-hand limit, right-hand limit, and function value.

> **Why this exercise:** organizes the definition of continuity as agreement among three quantities.

---

#### Solution

**Three quantities required for continuity at $x = 2$**

1. **Function value at $x = 2$:**
   Since $2 \ge 2$, use the second branch $x^2 - 1$:

$$f(2) = 2^2 - 1 = 3.$$

2. **Right-hand limit as $x \to 2^+$:**
   For $x > 2$, $f(x) = x^2 - 1$, so

$$\lim_{x\to 2^+} f(x) = \lim_{x\to 2^+} (x^2 - 1) = 2^2 - 1 = 3.$$

3. **Left-hand limit as $x \to 2^-$:**
   For $x < 2$, $f(x) = ax + 1$, so

$$\lim_{x\to 2^-} f(x) = \lim_{x\to 2^-} (ax + 1) = 2a + 1.$$

**Condition for continuity**

The function $f$ is continuous at $x = 2$ if and only if

$$\lim_{x\to 2^-} f(x) = \lim_{x\to 2^+} f(x) = f(2).$$

Equating the three expressions gives:

$$2a + 1 = 3 \implies 2a = 2 \implies a = 1.$$

With $a = 1$, all three quantities equal $3$, so $f$ is continuous at $x = 2$.

---