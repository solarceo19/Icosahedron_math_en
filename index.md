<script>
MathJax = {
  tex: {
    inlineMath: [['$', '$'], ['\\(', '\\)']],
    displayMath: [['$$', '$$'], ['\\[', '\\]']]
  }
};
</script>
<script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
# The Numbers of the Icosahedron — An Essay on φ, sin 54°, and sin 72°

## 1. Introduction

The regular icosahedron is a Platonic solid made of 20 equilateral triangular faces. Once a single edge length ℓ is fixed, every other measurement of the shape is determined — and in computing those measurements, numbers like 0.618, 0.809, 0.951, and 1.618 keep reappearing. This essay derives, from scratch, using nothing beyond high-school mathematics (the angle sum of a triangle, similarity, the quadratic formula, and trigonometric ratios), what these numbers are and why they take exactly these values.

## 2. The basic numbers: 20, 30, 12

- Faces: **20** equilateral triangles
- Edges: **30**
- Vertices: **12**

These three numbers satisfy Euler's polyhedron formula:

$$V - E + F = 12 - 30 + 20 = 2$$

One more combinatorial fact worth holding onto: **exactly 5 triangles meet at every vertex.** This "5" is the root of every number that follows.

## 3. The golden ratio φ: an algebraic definition

The golden ratio is defined as the positive root of x² = x + 1:

$$\varphi = \frac{1+\sqrt{5}}{2} \approx 1.618$$

Nothing in this definition mentions an angle or a polyhedron — it is a purely algebraic number. Yet it turns up everywhere once you start computing the icosahedron's dimensions. Tracing why requires starting from one particular triangle.

## 4. The golden triangle: 36°-72°-72°

**4.1 Why the base angles are 72°**

In an isosceles triangle, the only choice we make is the apex angle: **36°**. The base angles follow automatically from the angle sum of a triangle, 180°.

$$36° + \text{base angle} \times 2 = 180° \;\;\Longrightarrow\;\; \text{base angle} = \frac{144°}{2} = 72°$$

The apex is set to 36° because that angle comes from the regular pentagon. A regular pentagon's central angle is 360° ÷ 5 = 72°, and the sharp point of a pentagram (five-pointed star) is exactly half that, 36°. If you take one side of a regular pentagon as the base and its two diagonals as the equal sides, this 36°-72°-72° triangle appears directly.

**4.2 Defining the side lengths and setting up the equation**

Let the two equal sides have length 1, and let the base be b. The figure below shows this setup and the next step.

![Golden triangle and bisection of the base angle](golden_triangle_bisection_en.png)

The left panel (①) is the starting point: equal sides AB = AC = 1, base BC = b (unknown). In the right panel (②), the base angle at B (72°) is bisected. Let D be the point where the bisector meets side AC. The side lengths are then fixed as follows:

- **Triangle BDC**: angle DBC = 36°, angle C = 72°, so angle BDC = 72°. This is a 36°-72°-72° triangle — **similar to the original**. Since it is isosceles, the sides opposite equal angles (72°) are equal: **BD = BC = b**
- **Triangle ABD**: angle A = 36°, angle ABD = 36°, so it too is isosceles. Hence **AD = BD = b**
- Therefore **DC = AC − AD = 1 − b**

Now read the ratio (equal side) : (base) from the two similar triangles. The large triangle gives 1 : b; the small triangle (BDC) gives b : (1−b). Similarity means the two ratios are equal:

$$\frac{1}{b} = \frac{b}{1-b}$$

Cross-multiplying (product of the extremes equals product of the means):

$$1-b = b^2 \;\;\Longrightarrow\;\; b^2 + b - 1 = 0$$

**4.3 Solving with the quadratic formula**

Comparing with the general form ax² + bx + c = 0 gives a = 1, b (coefficient) = 1, c = −1. Substituting into the quadratic formula:

$$x = \frac{-b \pm \sqrt{b^2-4ac}}{2a} = \frac{-1 \pm \sqrt{1-4(1)(-1)}}{2} = \frac{-1 \pm \sqrt{5}}{2}$$

Since √5 ≈ 2.236, the two roots are 0.618 and −1.618. Since a length must be positive:

$$b = \frac{\sqrt5-1}{2} \approx 0.618$$

Check: b² + b − 1 = 0.382 + 0.618 − 1 = 0 ✓

**4.4 Identifying this value — the reciprocal of the golden ratio**

$$\varphi \times \frac{\sqrt5-1}{2} = \frac{(1+\sqrt5)(\sqrt5-1)}{4} = \frac{5-1}{4} = 1 \;\;\Longrightarrow\;\; b = \frac{1}{\varphi}$$

The discarded negative root has magnitude exactly φ. A single bisection of the base angle was enough to produce the golden ratio — which is exactly why this triangle is called the golden triangle.

## 5. cos 72°

Drop a perpendicular from the apex of the golden triangle to the base. This splits the base into two segments of length b/2 and creates a right triangle containing the 72° base angle. By the definition of cosine (adjacent/hypotenuse):

$$\cos 72° = \frac{b/2}{1} = \frac{1}{2}\cdot\frac{\sqrt5-1}{2} = \frac{\sqrt5-1}{4} = \frac{1}{2\varphi} \approx 0.309$$

## 6. sin 72°: not an approximation, but an exact value

Substituting into sin² + cos² = 1:

$$\sin^2 72° = 1 - \left(\frac{\sqrt5-1}{4}\right)^2 = 1 - \frac{6-2\sqrt5}{16} = \frac{10+2\sqrt5}{16}$$

$$\sin 72° = \frac{\sqrt{10+2\sqrt5}}{4} \approx 0.951$$

This is the point worth pausing on. The number 0.951 that will shortly reappear as the icosahedron's circumradius coefficient is not a rounded, empirical, or approximate figure — it is the exact closed-form value of sin 72°, expressible entirely in terms of √5. Every digit of "0.951…" is fully determined by this radical expression; nothing about it is left to numerical approximation. When this number resurfaces in Section 8, it will carry that same exactness with it.

## 7. sin 54° and the golden gnomon

For an isosceles triangle with equal sides ℓ and apex angle θ, the base is b = 2ℓ sin(θ/2). Now look for the triangle whose base-to-side ratio is the golden ratio itself (b = φℓ):

$$\sin\frac{\theta}{2} = \frac{\varphi}{2} \approx 0.809 \;\;\Longrightarrow\;\; \frac{\theta}{2}=54°,\;\;\theta = 108°$$

A wide isosceles triangle with apex angle 108° — this is the **golden gnomon**. Cutting a regular pentagon along its diagonals produces only two kinds of triangle: the sharp golden triangle and this wide golden gnomon. From here comes a key identity:

$$\frac{\varphi}{2} = \sin 54° = \cos 36° \approx 0.809 \qquad\Longleftrightarrow\qquad \varphi = 2\sin 54°$$

## 8. The icosahedron's radii

For an icosahedron with edge length ℓ, the characteristic lengths are:

- **Circumradius** (center → vertex): (ℓ/4)√(10+2√5) = **ℓ sin 72° ≈ 0.951ℓ**
- **Midradius** (center → edge midpoint): (ℓ/4)(1+√5) = **(φ/2)ℓ = ℓ sin 54° ≈ 0.809ℓ**
- Inradius (center → face center): ≈ 0.756ℓ

0.951 and 0.809 are not a contradiction — they are two different answers to two different questions (distance to a vertex versus distance to an edge midpoint). In any calculation, it's essential to first pin down which of these R refers to. And as Section 6 established, the 0.951 figure in particular is not a measured or approximated quantity: it is ℓ multiplied by the exact algebraic number sin 72°, derived without any reference to the icosahedron itself, yet reappearing here as one of its two defining radii.

## 9. The root cause: 72° = 360°/5

72° is the central angle of a regular pentagon. And because 5 triangles meet at every vertex of the icosahedron, the 5 neighboring vertices of any one vertex form a regular pentagon. This five-fold rotational symmetry is why pentagon angles seep into every dimension of the icosahedron.

| Angle | Geometric meaning | Value |
|---|---|---|
| 72° | Central angle of a regular pentagon (360°/5) | sin 72° ≈ 0.951 |
| 36° | Half of 72°, the pentagram's point angle | cos 36° = φ/2 ≈ 0.809 |
| 54° | 90° − 36° | sin 54° = φ/2 ≈ 0.809 |
| 108° | Interior angle of a regular pentagon (180° − 72°) | apex angle of the golden gnomon |

The chain of logic can be summarized in one line:

**5 triangles per vertex → 5-fold symmetry → regular pentagon (72°) → golden triangle & golden gnomon → quadratic formula → φ**

## 10. Conclusion

Combinatorially, the icosahedron is 20-30-12 (faces-edges-vertices), and metrically it carries two characteristic lengths in terms of edge ℓ: 0.951ℓ (circumradius, sin 72°) and 0.809ℓ (midradius, sin 54° = φ/2). Both values fall out of a single calculation: bisect the base angle of the 36°-72°-72° golden triangle, use similarity to set up b² + b − 1 = 0, and solve with the quadratic formula to get b = (√5−1)/2 = 1/φ. From there, cos 72° follows, sin 72° follows from the Pythagorean identity, and those values become the polyhedron's radii.

The remarkable aspect of the regular icosahedron is not merely that it contains the golden ratio. Rather, the same quadratic equation generates the golden ratio, the characteristic trigonometric values of the pentagon, and ultimately the principal radii of the polyhedron. What first appears to be a collection of unrelated constants — 0.618, 0.809, 0.951, 1.618 — is, in fact, a single mathematical story, told once and echoed at every scale of the shape. The tools used throughout — the angle sum of a triangle, similarity, the quadratic formula, and the definitions of the trigonometric ratios — are all high-school mathematics, and the whole chain starts from a single line: the quadratic formula.

## Appendix A. Coordinate verification

The icosahedron's 12 vertices are given by the following coordinates and their cyclic permutations:

$$(0,\ \pm1,\ \pm\varphi),\quad (\pm1,\ \pm\varphi,\ 0),\quad (\pm\varphi,\ 0,\ \pm1)$$

These are the vertices of three mutually perpendicular golden rectangles (side ratio 1 : φ). In this coordinate system:

- Edge length: the distance between (0, 1, φ) and (0, −1, φ) is 2
- Circumradius: from the origin to (0, 1, φ) is √(1+φ²) ≈ 1.902
- Ratio: 1.902 / 2 ≈ **0.951 = sin 72°** ✓

This numerical check confirms Section 8's closed-form result independently, using nothing but the coordinate definition of the icosahedron.
