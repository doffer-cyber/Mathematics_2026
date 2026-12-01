### Exercise 10. Paraboloids

Compare

$$z=x^2+y^2$$

and

$$z=x^2-y^2.$$

For each surface, describe the cross-sections $x=0$, $y=0$, and $z=c$, then make a qualitative sketch.

> **Why this exercise:** teaches how to distinguish two basic types of paraboloids from their cross-sections.

---

#### Solution

**1. Circular (elliptic) paraboloid: $z = x^2 + y^2$**

* **Cross-section $x = 0$:** $z = y^2$, a parabola in the $yz$-plane opening upward.
* **Cross-section $y = 0$:** $z = x^2$, a parabola in the $xz$-plane opening upward.
* **Cross-sections $z = c$:**
  * For $c > 0$: $x^2 + y^2 = c$, a **circle** of radius $\sqrt{c}$ centered on the $z$-axis.
  * For $c = 0$: $x^2 + y^2 = 0$, a single point at the origin $(0, 0, 0)$.
  * For $c < 0$: empty set (the surface lies entirely in the region $z \ge 0$).

**Qualitative sketch ($z = x^2 + y^2$)**

```text
          z
          ^
       . * * * .
     *     |     *
     . * * * * * .
      *    |    *
       *   |   *
        *  |  *
          *|*
  ---------+---------> y
          /
         v
        x
```

---

**2. Hyperbolic paraboloid: $z = x^2 - y^2$**

* **Cross-section $x = 0$:** $z = -y^2$, a parabola in the $yz$-plane opening **downward**.
* **Cross-section $y = 0$:** $z = x^2$, a parabola in the $xz$-plane opening **upward**.
* **Cross-sections $z = c$:**
  * For $c > 0$: $x^2 - y^2 = c$, a **hyperbola** opening along the $x$-direction.
  * For $c = 0$: $x^2 - y^2 = 0 \implies y = \pm x$, two intersecting lines in the $xy$-plane.
  * For $c < 0$: $y^2 - x^2 = -c$, a **hyperbola** opening along the $y$-direction.

**Qualitative sketch ($z = x^2 - y^2$, saddle surface)**

```text
            z
            ^
      *     |     *
       *   .|.   *
        * * | * *
         *  |  *
        *  *|*  *
       *  * | *  *
      *  *  |  *  *
  ----*-----+-----*----> y
           /
          v
         x
```

**Summary of comparison**

In $z = x^2 + y^2$, both vertical coordinate slices curve upward and horizontal slices are closed circles (bowl shape). In $z = x^2 - y^2$, the two vertical slices curve in opposite directions and horizontal slices are hyperbolas (saddle shape).

---