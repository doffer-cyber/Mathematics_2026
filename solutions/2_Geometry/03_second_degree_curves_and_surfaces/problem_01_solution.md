### Exercise 1. Recognizing Curves from Canonical Form

---

#### 1. $x^2 + y^2 = 9$

**Type of curve.** Circle centered at the origin.

**Recognition from the equation.** Both $x^2$ and $y^2$ appear with the same positive coefficient ($1$), there is no $xy$ term, and the right-hand side is a positive constant ($r^2 = 9$). This matches the canonical form $x^2 + y^2 = r^2$.

**Key features.**

- Center: $C = (0, 0)$.
- Radius: $r = \sqrt{9} = 3$.
- Intercepts: $(\pm 3, 0)$ and $(0, \pm 3)$.
- Symmetry: symmetric with respect to both coordinate axes and the origin.

**Sketch.**

```text
           y
           ^
           3 *
         .-+-.
        /  |  \
--+----*---+---*----+--> x
 -3   -3   |   3    3
        \  |  /
         '-+-'
          -3 *
```

---

#### 2. $\frac{x^2}{16} + \frac{y^2}{9} = 1$

**Type of curve.** Ellipse centered at the origin with horizontal major axis.

**Recognition from the equation.** Both $x^2$ and $y^2$ are added (same sign), but their denominators are unequal ($a^2 = 16 \neq 9 = b^2$), matching the canonical form $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$. Because $16 > 9$, the major axis lies along the $x$-axis.

**Key features.**

- Center: $C = (0, 0)$.
- Semi-axes: $a = \sqrt{16} = 4$ (horizontal), $b = \sqrt{9} = 3$ (vertical).
- Vertices: $(\pm 4, 0)$ and $(0, \pm 3)$.
- Focal distance: $c = \sqrt{a^2 - b^2} = \sqrt{16 - 9} = \sqrt{7} \approx 2.65$.
- Foci: $(-\sqrt{7}, 0)$ and $(\sqrt{7}, 0)$.
- Symmetry: symmetric with respect to both coordinate axes and the origin.

**Sketch.**

```text
             y
             ^
             3 *
         .---+---.
       .'    |    '.
--+---*--o---+---o--*---+--> x
     -4 -c   |   c  4
       '.    |    .'
         '---+---'
            -3 *
```

---

#### 3. $y^2 = 8x$

**Type of curve.** Parabola opening to the right with vertex at the origin.

**Recognition from the equation.** Only one variable is squared ($y^2$) while the other appears linearly ($8x$), matching the canonical form $y^2 = 2px$ (or $y^2 = 4cx$). The positive coefficient on $x$ indicates that the parabola opens in the positive $x$-direction.

**Key features.**

- Vertex: $V = (0, 0)$.
- Axis of symmetry: the $x$-axis ($y = 0$).
- Parameter: $2p = 8 \implies p = 4$, so the focal distance is $\frac{p}{2} = 2$.
- Focus: $F = (2, 0)$.
- Directrix: $x = -2$.
- Domain: $x \ge 0$.
- Notable points: at $x = 2$, $y^2 = 16 \implies y = \pm 4$, giving $(2, 4)$ and $(2, -4)$.

**Sketch.**

```text
        :    y
        :    ^       * (2, 4)
        :    |     .'
        :    |   .'
--------+----*--o----------> x
       -2   V|  F(2, 0)
        :    |   '.
        :    |     '.
        :    |       * (2, -4)
   (x = -2)
```

---

#### 4. $\frac{x^2}{9} - \frac{y^2}{4} = 1$

**Type of curve.** Hyperbola centered at the origin opening left and right.

**Recognition from the equation.** The squared terms $x^2$ and $y^2$ have opposite signs (subtraction), matching the canonical form $\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$. Because the $x^2$ term is positive, the transverse axis lies along the $x$-axis and the two branches open left and right.

**Key features.**

- Center: $C = (0, 0)$.
- Semi-axes: $a = \sqrt{9} = 3$ (transverse), $b = \sqrt{4} = 2$ (conjugate).
- Vertices: $(-3, 0)$ and $(3, 0)$.
- Focal distance: $c = \sqrt{a^2 + b^2} = \sqrt{9 + 4} = \sqrt{13} \approx 3.61$.
- Foci: $(-\sqrt{13}, 0)$ and $(\sqrt{13}, 0)$.
- Asymptotes: $y = \pm \frac{b}{a}x = \pm \frac{2}{3}x$.
- Symmetry: symmetric with respect to both coordinate axes and the origin.

**Sketch.**

```text
              y
              ^
      \       |       /
       \  .   |   .  /   (y = (2/3)x)
        \   . | .   /
--o--*--------+--------*--o--> x
 -c -3        |        3  c
        /   . | .   \
       /  .   |   .  \   (y = -(2/3)x)
      /       |       \
```