# CSE304 · Computer Graphics and Visualization
## Unit IV · 3D viewing pipeline

**160 single-answer MCQs · 640 option explanations · 12 past-paper adaptations · 148 original practice questions**

[Paper analysis](#paper-analysis) · [Formula sheet](#formula-sheet) · [Past-paper practice](#past-paper-practice) · [Transformations](#transformations) · [Viewing](#viewing) · [Projections](#projections) · [Clipping](#clipping) · [Mixed test](#mixed-test) · [Answer key](#answer-key) · [Sources](#sources)

Use a Markdown reader with collapsible sections, such as GitHub. Pick an answer before opening **Check answer**. In plain text, cover the lines below the fourth option. Search for an ID such as **P21** to revisit a question.

## Paper analysis

The [public CSE304 end-term scan](https://www.sharecodepoint.com/2018/02/cse304-computer-graphics-and.html) shows a three-hour, 70-mark descriptive paper. The host attributes it to LPU. Its upload date does not establish the exam date. The table paraphrases the relevant printed questions. **None of the MCQ wording or answer choices below is presented as an official LPU question or key.**

| Printed item | What the paper asked | How to answer | Practice |
|---|---|---|---|
| Q1(d), 2 marks | Define a geometric transformation | Describe a point mapping and give a geometric example. This is a shared 2D/3D prerequisite. | R01, T01 |
| Q1(e), 2 marks | Define the viewing transformation | Explain world-to-camera conversion, including the change of origin and basis. | R02, V03–V12 |
| Q1(f), 2 marks | Define 3D translation | Add a common displacement to all points. Relative vectors stay unchanged. | R03, T03–T06 |
| Q4(a), 10 marks | Rotate a unit-axis pyramid by a clockwise 30° turn about a specified line through C and find its vertices | Normalise the direction, subtract C, rotate and restore C. Check that C stays fixed. | R04–R07, T28–T31 |
| Q4(b)(i), 5 marks | Enlarge that pyramid threefold about (2,2,2) | Apply the fixed-point formula separately to each vertex. | R08–R09, T18–T19 |
| Q4(b)(ii), 5 marks | Derive an x-then-y tilt and discuss the importance of order | Multiply the two matrices and demonstrate the difference on one vector. | R10–R12, T20–T25 |

**How to read the pattern.** Part A had ten compulsory two-mark items. Part B offered alternatives within five ten-mark questions. Q4(a) and Q4(b) were alternatives, so counting both would inflate the apparent weight. This paper pairs short definitions with calculations and a reasoning check. Start with R01–R12, then do the projection and clipping sets even though they have no comparable direct evidence in this scan. One readable paper cannot establish repetition rates, current marks, or a complete PYQ archive. A [second listing](https://www.sharecodepoint.com/2018/05/cse304-computer-graphics-and.html) did not provide enough readable question text to count separately.

**Three timed practice sets.** Each row covers 20 questions. Allow 25 minutes per row as a self-study target. Score one per correct answer and retry every guessed answer without the options.

| Set | Transformations | Viewing | Projection | Clipping |
|---|---|---|---|---|
| Foundations | T02, T04, T07, T14, T20 | V01, V03, V05, V15 | P01, P05, P11, P16, P18, P26 | C01, C02, C03, C05, C09 |
| Calculations | T08, T10, T15, T18, T29 | V07, V12, V18, V21 | P08, P14, P20, P24, P29, P31 | C04, C10, C11, C19, C24 |
| Tricky cases | T13, T23, T31, T35, T39 | V08, V23, V27, V28 | P04, P15, P21, P25, P36, P40 | C07, C14, C20, C23, C30 |

## Formula sheet

**Conventions.** Use active right-handed rotations, column vectors and degrees unless stated otherwise. A positive turn looks anticlockwise from the positive axis toward the origin. For R07, clockwise means −30° viewed from the positive directed axis. A question's stated conventions take priority.

### Transformations at a glance

Write c = cos θ and s = sin θ. A point has homogeneous w=1 and a direction w=0. For affine maps the last row is (0,0,0,1). A nonzero homogeneous w can be divided out.

| Map | Output or rule |
|---|---|
| Translation and scale | T(t)p = p+t. S p = (sₓx,sᵧy,s_z z). Translation occupies the last column. |
| Rx | (x, cy−sz, sy+cz) |
| Ry | (cx+sz, y, −sx+cz) |
| Rz | (cx−sy, sx+cy, z) |
| Scale, rotate, translate | p′ = TRSp. Undo with S⁻¹R⁻¹T⁻¹. A proper rotation has R⁻¹=Rᵀ and determinant +1. |
| Fixed point F | F + A(p−F). The equivalent translation column is F−AF. |
| Reflection across a plane through F with unit normal n | p′ = p−2n[n·(p−F)]. For the xy plane negate z. |
| Shear along x | x′ = x+ay+bz. Other coordinates stay fixed. |
| Volume and normals | Multiply volume by the absolute determinant of the linear part A. Transform normals with (A⁻¹)ᵀ when invertible, then normalise. |

**Worked Q4(a) method.** Take C=(0,1,0), u=(0,1,1)/√2 and q=p−C. Rodrigues gives p′=C+cq+s(u×q)+(1−c)u(u·q). With c=√3/2 and h=1/(2√2), the −30° results are below. For the opposite viewing convention replace h by −h.

| Vertex | Rotated position |
|---|---|
| A=(0,0,0) | (−h, (1−c)/2, (c−1)/2) |
| B=(1,0,0) | (c−h, (1−c)/2−h, (c−1)/2+h) |
| C=(0,1,0) | (0,1,0) |
| D=(0,0,1) | (−2h, 1−c, c) |

**Q4(b) cross-check.** The scaled vertices are (−4,−4,−4), (−1,−4,−4), (−4,−1,−4), (−4,−4,−1). For the separate tilt problem, write cα=cos α and sα=sin α, similarly for β. The rows of Ry(β)Rx(α) are (cβ,sβsα,sβcα), (0,cα,−sα), (−sβ,cβsα,cβcα). Append a zero translation column and the affine last row for 4×4 form.

### Camera and projections

**Pipeline** · Local → model → world → view → eye → projection → clip coordinates → clip primitives → divide by w → normalised device coordinates (NDC) → viewport → window coordinates → rasterisation. Depth testing resolves overlapping samples.

- With eye E and target G, use n=unit(E−G), u=unit(up×n), v=n×u. Dot p−E with u,v,n. A parallel up vector fails because the cross product vanishes.
- With lower-left viewport origin (a,b), width W and height H, window x=a+(x_ndc+1)W/2 and y=b+(y_ndc+1)H/2.
- Orthographic projectors meet the image plane at 90°. A simple xy drawing drops z. A rendering pipeline retains depth for visibility. Isometric has three equal axis scales, dimetric exactly two equal, trimetric three different.
- Oblique onto xy with receding angle φ and depth factor k gives (x+kz cos φ, y+kz sin φ). Cavalier uses k=1, cabinet k=1/2. For ray angle α to the plane, k=cot α.
- Perspective with eye at zero, plane z=−d and positive depth D=−z gives (dx/D,dy/D). At depth D the full vertical span is 2D tan(FOVᵧ/2). A principal direction has a finite vanishing point when it has nonzero camera z component.

### Clipping decision rules

- A box uses six planes. With one outside bit per plane, OR=0 accepts a segment and nonzero AND rejects it. Otherwise continue testing. Six bits allow 64 patterns but only 27 geometrically possible box regions.
- For P(t)=A+t(B−A), begin with [0,1]. Intersect all allowed intervals. Keep the largest entry and smallest exit. Equality leaves a point when boundaries are included.
- For pt≤q, p<0 gives a lower bound, p>0 an upper bound and p=0 requires q≥0. Liang–Barsky uses these inequalities. Cyrus–Beck uses convex boundary normals.
- In default OpenGL clip space each of x,y,z lies between −w and +w. For a plane function f with inside f≥0, a crossing occurs at t=f(A)/(f(A)−f(B)).
- Sutherland–Hodgman processes one plane at a time. Inside → inside emits the end vertex. Inside → outside emits the intersection. Outside → inside emits intersection then end. Outside → outside emits nothing for that plane.

## Past-paper practice

MCQ adaptations of the descriptive items in the scan. The subquestion numbers identify the source task.

### R01. Q1(d) · Which operation changes the geometry of a model in 3D space?

- A. Rotating its vertices
- B. Changing the light colour
- C. Raising image resolution
- D. Replacing a texture

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** The vertex positions change under a spatial map.
- **B · Incorrect.** Lighting changes appearance while the vertices stay fixed.
- **C · Incorrect.** This changes sampling density.
- **D · Incorrect.** This changes surface detail without moving geometry in standard texture mapping.

</details>

### R02. Q1(e) · A camera is at (3,0,5) with axes aligned to the world. What is the view-space position of (4,2,1)?

- A. (7,2,6)
- B. (1,2,−4)
- C. (4,2,1)
- D. (1,2,4)

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** Adding the eye position applies the camera pose in the wrong direction.
- **B · Correct.** Subtract the eye position to express the world point relative to the camera.
- **C · Incorrect.** This leaves the point in world coordinates.
- **D · Incorrect.** The point lies along negative camera z, so the depth coordinate is negative.

</details>

### R03. Q1(f) · A translation carries (1,2,3) to (4,0,5). Where does it carry (0,1,0)?

- A. (4,1,5)
- B. (−3,3,−2)
- C. (3,−1,2)
- D. (3,−2,2)

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** This adds the destination instead of the displacement.
- **B · Incorrect.** This applies the inverse displacement.
- **C · Correct.** The common displacement is (3,−2,2). Add it to the second point.
- **D · Incorrect.** This is the displacement alone. The input y is 1.

</details>

### R04. Q4(a) · A pyramid rotates about a line through C=(0,1,0) parallel to j+k. Which additional point must stay fixed for a 30° turn?

- A. (0,0,0)
- B. (0,1,1)
- C. (0,2,−1)
- D. (0,2,1)

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** Its offset from C is −j, which is off the axis.
- **B · Incorrect.** Its offset is k alone.
- **C · Incorrect.** Its offset j−k is perpendicular to the stated direction.
- **D · Correct.** Subtracting C gives exactly j+k, so this point lies on the line.

</details>

### R05. Q4(a) · Which unit vector should be used for the positive direction j+k in Rodrigues’ formula?

- A. (0,1,1)
- B. (0,1/√2,1/√2)
- C. (0,1/2,1/2)
- D. (0,−1/√2,1/√2)

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** Its length is √2, so it is unnormalised.
- **B · Correct.** The squared components sum to one and preserve the requested direction.
- **C · Incorrect.** The squared length is only 1/2.
- **D · Incorrect.** The y sign changes the line direction to k−j.

</details>

### R06. Q4(a) · If R rotates about the parallel axis through the origin, how do you rotate point X around the line through C?

- A. C + R(X−C)
- B. R(X+C)−C
- C. R(X−C)
- D. C + RX

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** Move the axis to the origin, turn the relative vector and restore C.
- **B · Incorrect.** This anchors the operation at −C.
- **C · Incorrect.** The result is still relative to C.
- **D · Incorrect.** This shifts after turning around the wrong line.

</details>

### R07. Q4(a) · For the line through (0,1,0) along j+k, rotate the origin by −30° using the right-hand rule. What is its new x?

- A. 0
- B. 1/2
- C. 1/(2√2)
- D. −1/(2√2)

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** The origin is off this line and the cross product gives a nonzero x.
- **B · Incorrect.** This omits the unit-axis factor 1/√2.
- **C · Incorrect.** This uses positive 30°.
- **D · Correct.** The relative vector is −j. The unit axis crossed with −j has x=1/√2. Multiply by sin(−30°).

</details>

### R08. Q4(b)(i) · Enlarge the tetrahedron with vertices O, i, j, k by factor 3 about F=(2,2,2). Where does O go?

- A. (0,0,0)
- B. (−6,−6,−6)
- C. (−4,−4,−4)
- D. (6,6,6)

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** Only origin-centred scaling would leave O fixed here.
- **B · Incorrect.** This is the scaled offset before adding F back.
- **C · Correct.** F + 3(O−F) equals −2F.
- **D · Incorrect.** This scales the pivot about the origin.

</details>

### R09. Q4(b)(i) · For the same factor 3 and pivot (2,2,2), which triplet gives the images of i, j, k in that order?

- A. (3,0,0), (0,3,0), (0,0,3)
- B. (−1,−4,−4), (−4,−1,−4), (−4,−4,−1)
- C. (−3,−4,−4), (−4,−3,−4), (−4,−4,−3)
- D. (5,2,2), (2,5,2), (2,2,5)

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** These use the origin as pivot.
- **B · Correct.** Use 3X−(4,4,4) on each basis point.
- **C · Incorrect.** This shifts the original edges without tripling them.
- **D · Incorrect.** This uses 3X+F, which also moves F.

</details>

### R10. Q4(b)(ii) · A tilt applies an x turn by α followed by a world y turn by β. Which matrix acts on a column vector?

- A. Ry(β) Rx(α)
- B. Rx(α) Ry(β)
- C. Rz(α+β)
- D. Rx(α) + Ry(β)

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** The x turn acts first from the right.
- **B · Incorrect.** The y turn would occur first.
- **C · Incorrect.** Adding angles directly works for rotations about the same oriented axis.
- **D · Incorrect.** Adding the matrices sums two separately rotated vectors.

</details>

### R11. Q4(b)(ii) · Start at +j. Apply +90° about world x then +90° about world y. What if the order is reversed?

- A. Both give +i
- B. Both give +k
- C. Forward gives +i, reversed gives +k
- D. Forward gives −i, reversed gives −k

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** A y turn first leaves j unchanged, so the reversed order ends at k.
- **B · Incorrect.** The forward sequence turns k again about y.
- **C · Correct.** Forward is j → k → i. Reverse is j → j → k.
- **D · Incorrect.** These signs conflict with the right-hand rule for the stated angles.

</details>

### R12. Q4(b)(ii) · Which observation is enough to disprove the claim that two rotation matrices commute?

- A. Both determinants equal one
- B. Both preserve the origin
- C. They agree on one nonzero vector
- D. Their products in opposite orders send one vector to different positions

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** Every proper rotation has this determinant regardless of order.
- **B · Incorrect.** Every linear rotation fixes the origin.
- **C · Incorrect.** Agreement on one vector cannot establish inequality.
- **D · Correct.** Equal matrices must agree on every input. One counterexample settles the question.

</details>

## Transformations

01–06 Homogeneous coordinates and translation · 07–13 Rotation · 14–19 Scaling · 20–31 Composition and arbitrary axes · 32–40 Reflection, shear and normals

### T01. Why is a 4 × 4 matrix commonly used for affine transformations in 3D?

- A. It combines translation and linear operations in one product
- B. A 3 × 3 matrix cannot rotate in 3D
- C. Every spatial point needs four independent distances
- D. The extra row stores a pixel colour

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** The fourth coordinate lets a constant offset enter through matrix multiplication.
- **B · Incorrect.** Three rows and columns suffice for rotations about the origin.
- **C · Incorrect.** The extra coordinate represents homogeneous scale.
- **D · Incorrect.** Geometry and colour are separate attributes.

</details>

### T02. Which homogeneous tuple represents the finite point (3, −2, 1)?

- A. (3, −2, 1, 0)
- B. (6, −4, 2, 1)
- C. (3, −2, 1, 2)
- D. (−6, 4, −2, −2)

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** Zero w represents a direction here.
- **B · Incorrect.** With w = 1 these coordinates are twice the desired ones.
- **C · Incorrect.** Division by 2 halves each desired coordinate.
- **D · Correct.** Dividing the first three entries by −2 recovers the point.

</details>

### T03. Where does the translation (5, −1, 2) appear in a standard column-vector affine matrix?

- A. In the first three entries of the last row
- B. On the first three diagonal entries
- C. In the top three entries of the last column
- D. In the first column

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** This changes w under the stated convention.
- **B · Incorrect.** Those entries would scale the coordinates in a diagonal matrix.
- **C · Correct.** They multiply the point’s w = 1 and add the offset.
- **D · Incorrect.** Those coefficients multiply x instead of w.

</details>

### T04. Translate (−2, 4, 1) by (5, −6, 3). What is the image?

- A. (−7, 10, −2)
- B. (3, −2, 4)
- C. (−10, −24, 3)
- D. (3, 10, 4)

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** Subtracting the translation applies the inverse.
- **B · Correct.** Add corresponding coordinates, including 4 − 6 = −2.
- **C · Incorrect.** Coordinatewise multiplication performs scaling.
- **D · Incorrect.** The y displacement is negative.

</details>

### T05. What does translation by (4, 5, 6) do to the direction (2, −1, 3, 0)?

- A. Returns (6, 4, 9, 0)
- B. Returns (2, −1, 3, 1)
- C. Returns (2, −1, 3, 0)
- D. Returns (0, 0, 0, 0)

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** Adding the displacement would require w = 1.
- **B · Incorrect.** An affine translation preserves w.
- **C · Correct.** The translation column is multiplied by zero.
- **D · Incorrect.** Zero w suppresses only the offset.

</details>

### T06. A translation maps A = (2, 1, −4) to B = (−1, 5, 2). Which translation undoes it?

- A. (3, −4, −6)
- B. (−3, 4, 6)
- C. (1, 6, −2)
- D. (3, −4, 6)

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** The return displacement is A − B.
- **B · Incorrect.** This is the forward displacement B − A.
- **C · Incorrect.** Adding the endpoints does not compute displacement.
- **D · Incorrect.** Moving from z = 2 back to −4 requires −6.

</details>

### T07. Apply a +90° rotation about x to (2, 3, 4). What results?

- A. (2, 4, −3)
- B. (−3, 2, 4)
- C. (4, 3, −2)
- D. (2, −4, 3)

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** This is the negative quarter-turn about x.
- **B · Incorrect.** This keeps z fixed and turns about z.
- **C · Incorrect.** This keeps y fixed and turns about y.
- **D · Correct.** The rule is (x, −z, y).

</details>

### T08. Apply a +90° rotation about y to (−1, 2, 5). What results?

- A. (−5, 2, −1)
- B. (5, 2, −1)
- C. (5, 2, 1)
- D. (−2, −1, 5)

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** This uses the negative angle.
- **B · Incorrect.** Simply exchanging x and z gives a reflection.
- **C · Correct.** The rule is (z, y, −x), so −x = 1.
- **D · Incorrect.** This is a positive quarter-turn about z.

</details>

### T09. Which formula gives the new y coordinate after an active positive rotation θ about z?

- A. x sin θ + y cos θ
- B. −x sin θ + y cos θ
- C. x cos θ − y sin θ
- D. y cos θ − z sin θ

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** This is the dot product with row two of Rz.
- **B · Incorrect.** This corresponds to the opposite angle.
- **C · Incorrect.** This computes the transformed x coordinate.
- **D · Incorrect.** This mixes y and z as in an x-axis rotation.

</details>

### T10. A point (2, 0, 7) rotates by +60° about z. Which is its image?

- A. (1, √3, 7)
- B. (√3, 1, 7)
- C. (1, −√3, 7)
- D. (1, 0, 7)

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** Use 2 cos 60° = 1 and 2 sin 60° = √3.
- **B · Incorrect.** These values correspond to +30°.
- **C · Incorrect.** Negative y indicates a −60° turn here.
- **D · Incorrect.** This loses the y component and shortens the radius.

</details>

### T11. Which property identifies a real 3 × 3 matrix R as a proper rotation?

- A. det R = +1 alone
- B. RᵀR = I and det R = +1
- C. RᵀR = I and det R = −1
- D. R = Rᵀ alone

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** A nonzero simple shear also has determinant one.
- **B · Correct.** Orthogonality preserves dot products and the determinant preserves orientation.
- **C · Incorrect.** Negative determinant reverses orientation.
- **D · Incorrect.** A diagonal stretch is symmetric yet changes lengths.

</details>

### T12. For a 3 × 3 proper rotation R, how can its inverse always be obtained?

- A. Negate every entry
- B. Transpose R
- C. Use R itself
- D. Replace every diagonal entry by 1

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** In 3D this changes the determinant to −1.
- **B · Correct.** Orthogonality gives RᵀR = I.
- **C · Incorrect.** A quarter-turn needs a reverse quarter-turn to undo it.
- **D · Incorrect.** That generally destroys orthogonality.

</details>

### T13. An object stays still while its coordinate frame rotates +90° about z at the origin. What are the new coordinates of (1, 0, 0)?

- A. (0, 1, 0)
- B. (1, 0, 0)
- C. (0, 0, 1)
- D. (0, −1, 0)

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** This actively rotates the point in a fixed frame.
- **B · Incorrect.** Only vectors on the z-axis remain unchanged under this frame rotation.
- **C · Incorrect.** A z-axis basis rotation leaves the z component zero.
- **D · Correct.** A moving basis requires the inverse rotation on coordinates.

</details>

### T14. What is the image of (2, −3, 4) under origin-based scaling by (−2, 3, 0.5)?

- A. (0, 0, 4.5)
- B. (4, −9, 2)
- C. (−4, −9, 2)
- D. (−4, −9, 8)

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** Adding the three factors treats them as a translation.
- **B · Incorrect.** The negative first factor reverses x.
- **C · Correct.** Multiply each coordinate by its own factor.
- **D · Incorrect.** A factor of 0.5 halves z.

</details>

### T15. A solid of volume 8 is scaled by (−2, 3, 0.5). What is its geometric volume?

- A. 24
- B. −24
- C. 8
- D. 48

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** Multiply 8 by the absolute determinant, which is 3.
- **B · Incorrect.** The negative sign records orientation in signed volume.
- **C · Incorrect.** The scale factors do not have a product of magnitude one.
- **D · Incorrect.** This leaves out the factor 0.5.

</details>

### T16. Which origin-based scaling has no inverse?

- A. (−1, 1, 1)
- B. (0.01, 1, 1)
- C. (1, 0, −2)
- D. (2, 2, 2)

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** A reflection is its own inverse.
- **B · Incorrect.** The first scale is small but has reciprocal 100.
- **C · Correct.** All input y values map to zero, losing information.
- **D · Incorrect.** Uniform scaling by one half reverses this.

</details>

### T17. A sphere of radius 2 centred at the origin is scaled by (3, 1, 2). What shape results?

- A. Ellipsoid with semi-axes (6, 2, 4)
- B. Sphere of radius 6
- C. Ellipsoid with semi-axes (3, 1, 2)
- D. Ellipsoid with semi-axes (12, 4, 8)

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** Each original radius is multiplied by its axis factor.
- **B · Incorrect.** Only the x radius reaches 6.
- **C · Incorrect.** These would be the radii for a unit sphere.
- **D · Incorrect.** These are the full diameters.

</details>

### T18. Scale P = (4, 3, 5) about F = (1, 1, 1) by (2, 3, 1). What is the image?

- A. (8, 9, 5)
- B. (6, 6, 4)
- C. (9, 11, 5)
- D. (7, 7, 5)

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** This scales about the origin.
- **B · Incorrect.** This omits the final translation back.
- **C · Incorrect.** This scales around −F by reversing the pivot translations.
- **D · Correct.** Scale P − F = (3, 2, 4) to (6, 6, 4) and add F.

</details>

### T19. Which expression is the translation column for scaling by the linear matrix S about fixed point F?

- A. SF − F
- B. F − SF
- C. F
- D. −SF

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** This reverses the offset and generally moves F.
- **B · Correct.** Expand F + S(P − F) to get SP + F − SF.
- **C · Incorrect.** This adds the pivot without compensating for its scaled position.
- **D · Incorrect.** This maps F to the origin.

</details>

### T20. A model is scaled, then rotated, then translated, using column vectors. Which matrix acts on its vertices?

- A. SRT
- B. TRS
- C. TSR
- D. RTS

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** This translates first and scales last.
- **B · Correct.** The rightmost factor S acts first.
- **C · Incorrect.** This rotates before scaling.
- **D · Incorrect.** This rotates the translation offset as well.

</details>

### T21. Let T shift x by 3 and S double x. At P = (1, 2, 3), what are the x values of TSP and STP respectively?

- A. 8 and 5
- B. 5 and 5
- C. 5 and 8
- D. 8 and 8

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** This reverses the product order.
- **B · Incorrect.** In STP the offset is also doubled.
- **C · Correct.** The two expressions are 2×1 + 3 and 2×(1 + 3).
- **D · Incorrect.** In TSP the offset is added after scaling.

</details>

### T22. Which operations always commute for arbitrary parameter values?

- A. A translation and a uniform scale
- B. Rotations about x and y
- C. Two translations
- D. A nonuniform scale and a rotation about z

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** Scaling after translating also scales the displacement.
- **B · Incorrect.** Quarter-turns in opposite orders can send the same point to different axes.
- **C · Correct.** Their displacement vectors add in either order.
- **D · Incorrect.** Unequal x and y factors generally depend on whether rotation comes first.

</details>

### T23. Which diagonal scaling commutes with every rotation about z?

- A. (2, 5, 2)
- B. (5, 2, 2)
- C. (2, −2, 5)
- D. (2, 2, 5)

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** A quarter-turn swaps the roles of unequal x and y factors.
- **B · Incorrect.** Matching y and z supports rotations about x.
- **C · Incorrect.** Opposite signs reflect one planar axis, reversing the sense of a general rotation.
- **D · Correct.** The xy plane scales uniformly, and z is independent.

</details>

### T24. Apply Rx(+90°) first and Ry(+90°) second to (0, 1, 0). What results?

- A. (0, 0, 1)
- B. (−1, 0, 0)
- C. (1, 0, 0)
- D. (0, −1, 0)

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** This stops after the first turn or reverses the order.
- **B · Incorrect.** This would follow a negative second turn.
- **C · Correct.** The first turn gives +z and the second sends +z to +x.
- **D · Incorrect.** This would follow two positive quarter-turns about x.

</details>

### T25. If M = TRS and every factor is invertible, which matrix recovers the original point?

- A. S⁻¹R⁻¹T⁻¹
- B. T⁻¹R⁻¹S⁻¹
- C. SRT
- D. Mᵀ

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** Undo the final translation first, followed by rotation and scale.
- **B · Incorrect.** Inverting each factor without reversing order generally fails.
- **C · Incorrect.** Reversal alone leaves each operation active.
- **D · Incorrect.** Translation and general scaling prevent the full matrix from being orthogonal.

</details>

### T26. An affine map sends P to AP + b, followed by a map sending Q to BQ + c. What is the combined translation column?

- A. b + c
- B. Ac + b
- C. Bb + c
- D. BA

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** The second linear part also acts on the first offset.
- **B · Incorrect.** This is the offset for the opposite composition.
- **C · Correct.** Substitution gives BAP + Bb + c.
- **D · Incorrect.** This is the combined linear part, a matrix.

</details>

### T27. What is the main advantage of composing fixed affine transformations before processing a large mesh?

- A. The operations become commutative
- B. All rounding error disappears
- C. The number of vertices decreases
- D. Fewer matrix–vector products per vertex

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** Composition still preserves the chosen order.
- **B · Incorrect.** Finite-precision matrix products can still round.
- **C · Incorrect.** Transforming positions leaves mesh connectivity and counts intact.
- **D · Correct.** The same composite matrix can be reused for all vertices.

</details>

### T28. Which matrix rotates about the line through F parallel to the z-axis by angle θ?

- A. T(−F) Rz(θ) T(F)
- B. T(F) Rz(θ) T(−F)
- C. Rz(θ) T(−F)
- D. T(F) Rz(θ)

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** This uses the line through −F.
- **B · Correct.** Shift the line to the z-axis, rotate, then shift back.
- **C · Incorrect.** The result remains in coordinates relative to F.
- **D · Incorrect.** The pivot was never moved to the origin before rotating.

</details>

### T29. Rotate (4, 2, 7) by +90° about the line x = 1, y = 2 directed along +z. What results?

- A. (−2, 4, 7)
- B. (1, 5, 7)
- C. (1, −1, 7)
- D. (0, 3, 7)

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** This uses the global z-axis.
- **B · Correct.** The planar offset (3, 0) becomes (0, 3), then add (1, 2).
- **C · Incorrect.** This turns the offset clockwise when seen from +z.
- **D · Incorrect.** This omits restoring the planar pivot.

</details>

### T30. A rotation A aligns a directed axis through the origin with +z. Which product rotates by θ about the original axis?

- A. A Rz(θ) A⁻¹
- B. Rz(θ) A
- C. A⁻¹ A Rz(θ)
- D. A⁻¹ Rz(θ) A

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** This uses the inverse alignment first.
- **B · Incorrect.** The result stays in the aligned frame.
- **C · Incorrect.** The two alignment factors cancel, leaving a global z turn.
- **D · Correct.** Align, turn, and undo the alignment.

</details>

### T31. In Rodrigues’ formula for a right-handed active rotation about unit axis u, what multiplies sin θ when rotating vector v?

- A. v × u
- B. u · v
- C. u(u · v)
- D. u × v

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** Reversing the cross product negates the tangent.
- **B · Incorrect.** This scalar measures the axial component.
- **C · Incorrect.** The axial projection multiplies 1 − cos θ in the expanded formula.
- **D · Correct.** This tangent direction agrees with the right-hand rule.

</details>

### T32. What is the reflection of (−2, 5, 3) across the yz-plane?

- A. (−2, −5, 3)
- B. (2, 5, 3)
- C. (−2, 5, −3)
- D. (−2, −5, −3)

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** This reflects across the xz-plane.
- **B · Correct.** The plane is x = 0, so only x changes sign.
- **C · Incorrect.** This reflects across the xy-plane.
- **D · Incorrect.** This rotates 180° about x.

</details>

### T33. What is the reflection of (3, 1, −2) across the plane z = 4?

- A. (3, 1, 2)
- B. (3, 1, 6)
- C. (3, 1, 10)
- D. (3, 1, 4)

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** This reflects across z = 0.
- **B · Incorrect.** The distance 6 was used as a coordinate.
- **C · Correct.** The point is six units below the plane, so its image lies six above.
- **D · Incorrect.** This projects onto the plane.

</details>

### T34. Which operation has exactly the same effect as reflecting across the xy-plane and then the xz-plane?

- A. A 180° turn about y
- B. Reflection across the yz-plane
- C. Inversion through the origin
- D. A 180° turn about x

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** That would preserve y and reverse x and z.
- **B · Incorrect.** That would reverse x alone.
- **C · Incorrect.** That would reverse all three coordinates.
- **D · Correct.** The two reflections produce (x, −y, −z).

</details>

### T35. What is the reflection of (2, −1, 4) across the plane x = y?

- A. (−1, 2, 4)
- B. (1, −2, 4)
- C. (−2, 1, 4)
- D. (0.5, 0.5, 4)

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** Swapping x and y reverses their difference and preserves their sum.
- **B · Incorrect.** Negating and swapping reflects across x = −y.
- **C · Incorrect.** This is a half-turn about z.
- **D · Incorrect.** Averaging gives the perpendicular foot on the plane.

</details>

### T36. A shear sets x′ = x + 2y − z and keeps y and z fixed. Where does (1, 3, 2) go?

- A. (5, 3, 2)
- B. (9, 3, 2)
- C. (7, 3, 2)
- D. (1, 5, 2)

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** The new x is 1 + 6 − 2 = 5.
- **B · Incorrect.** This adds z even though its coefficient is −1.
- **C · Incorrect.** This omits the z contribution.
- **D · Incorrect.** The changed coordinate is x.

</details>

### T37. Which plane is fixed pointwise by x′ = x + 3z, y′ = y − z, z′ = z?

- A. x = 0
- B. z = 0
- C. y = 0
- D. z = 1

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** A point with z = 1 gains 3 in x.
- **B · Correct.** Both displacements vanish everywhere on this plane.
- **C · Incorrect.** A point with z = 1 loses 1 in y.
- **D · Incorrect.** This plane maps to itself, but each point moves by (3, −1, 0).

</details>

### T38. What does the simple shear x′ = x + 2y, y′ = y, z′ = z preserve for every solid?

- A. Volume
- B. Every edge length
- C. Every right angle
- D. Every surface area

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** Its triangular matrix has diagonal (1, 1, 1) and determinant one.
- **B · Incorrect.** A unit y edge becomes (2, 1, 0), of length √5.
- **C · Incorrect.** The images of the x and y unit axes have dot product 2.
- **D · Incorrect.** A unit square in the yz-plane acquires area √5.

</details>

### T39. A plane has normal (1, 1, 0). After scaling geometry by (2, 1, 1), which vector is parallel to the transformed normal?

- A. (2, 1, 0)
- B. (1, 1, 0)
- C. (2, −1, 0)
- D. (1, 2, 0)

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** Direct scaling gives a nonzero dot product with the transformed tangent (2, −1, 0).
- **B · Incorrect.** This original normal no longer lies perpendicular to (2, −1, 0).
- **C · Incorrect.** This is a transformed tangent.
- **D · Correct.** The inverse transpose gives (0.5, 1, 0), proportional to this choice.

</details>

### T40. An affine transformation has an invertible linear part. Which property is guaranteed?

- A. Every circle stays circular
- B. Midpoints map to midpoints
- C. Every triangle retains its area
- D. Orientation always stays the same

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** Unequal scaling along in-plane axes can produce an ellipse.
- **B · Correct.** Applying AP + b to the average of two points gives the average of their images.
- **C · Incorrect.** Doubling all lengths multiplies triangle area by four.
- **D · Incorrect.** An invertible reflection has a negative determinant.

</details>

## Viewing

01–13 Camera and view parameters · 14–24 Pipeline, viewport and frustum · 25–28 Visibility and inverse mapping

### V01. Three copies of the same chair mesh occupy different places in one room. Which matrix normally differs between copies in a single camera view?

- A. View matrix
- B. Model matrix
- C. Projection matrix
- D. Viewport matrix

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** The room is viewed through one shared camera.
- **B · Correct.** Each copy needs its own placement from local coordinates into the room's world coordinates.
- **C · Incorrect.** The same lens and viewing volume apply to the entire room.
- **D · Incorrect.** All copies are drawn into the same display rectangle.

</details>

### V02. A local vertex is p. With column vectors and model M, view V and projection P, which expression gives its clip coordinates?

- A. MVPp
- B. VPMp
- C. PMVp
- D. PVMp

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** The rightmost matrix acts first, so this projects the local vertex before placing it.
- **B · Incorrect.** This places the model but projects it before converting to eye space.
- **C · Incorrect.** This applies the camera transformation to local coordinates before model placement.
- **D · Correct.** Mp is in world space, VMp is in eye space and PVMp is in clip space.

</details>

### V03. A camera pose matrix K maps camera coordinates to world coordinates. Which matrix transforms world coordinates into camera coordinates?

- A. K⁻¹
- B. K
- C. Kᵀ for every rigid pose
- D. K²

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** Inverting the pose reverses the direction of the mapping.
- **B · Incorrect.** The pose maps in the opposite direction.
- **C · Incorrect.** Transposing the rotation inverts that part, but a nonzero translation also needs to be undone.
- **D · Incorrect.** Repeated application generally compounds the pose instead of cancelling it.

</details>

### V04. A camera at (3, −2, 5) looks along world −Z with +Y up. Where does world point (7, 1, −1) lie in eye space?

- A. (10, −1, 4)
- B. (4, 3, 6)
- C. (4, 3, −6)
- D. (−4, −3, 6)

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** This adds the eye position to the point.
- **B · Incorrect.** This reverses the depth sign even though the camera axes match the world axes.
- **C · Correct.** Subtract the eye position component by component to get (7−3, 1+2, −1−5).
- **D · Incorrect.** This is the vector from the point back to the eye.

</details>

### V05. In the classical view-plane construction, which parameter specifies a point on the view plane and serves as the view reference coordinate origin?

- A. VPN
- B. VUP
- C. VRP
- D. PRP

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** The view plane normal specifies orientation and has no fixed position.
- **B · Incorrect.** The view-up vector supplies a preferred upward direction.
- **C · Correct.** The view reference point anchors the coordinate frame on the plane.
- **D · Incorrect.** The projection reference point gives the center of projection in a perspective setup.

</details>

### V06. In a right-handed view basis, n is the unit backward axis and a is a nonparallel up hint. Which construction gives unit right axis u and corrected up axis v?

- A. u = normalize(a × n), v = n × u
- B. u = normalize(n × a), v = n × u
- C. u = normalize(a × n), v = u × n
- D. u = normalize(a), v = n × u

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** The first cross product gives right, and the second completes an orthonormal basis with u × v = n.
- **B · Incorrect.** Reversing the first cross product flips both image axes relative to the requested up direction.
- **C · Incorrect.** Reversing the second cross product makes v point down.
- **D · Incorrect.** This uses the up hint as right and may leave u nonperpendicular to n.

</details>

### V07. A camera looks from E = (1, 2, 3) toward F = (1, 5, −1). What is its unit backward axis n?

- A. (0, 3/5, −4/5)
- B. (0, −3, 4)
- C. (0, −3/25, 4/25)
- D. (0, −3/5, 4/5)

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** This normalized F−E vector points forward.
- **B · Incorrect.** It points backward but has length 5.
- **C · Incorrect.** Dividing by the squared length gives length 1/5.
- **D · Correct.** E−F is (0, −3, 4), whose length is √(9+16) = 5.

</details>

### V08. A camera looks along +Y and uses (0, 2, 0) as its up hint. Why does a standard cross-product look-at construction fail?

- A. The up hint has length 2
- B. The forward and up directions are parallel
- C. A right-handed camera cannot face +Y
- D. The near plane must move farther away

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** Nonzero length alone can be handled by normalization.
- **B · Correct.** Their cross product vanishes, so no right axis can be normalized. Choose a nonparallel hint.
- **C · Incorrect.** A camera can rotate to face any world direction.
- **D · Incorrect.** Clipping distances cannot resolve an ambiguous camera orientation.

</details>

### V09. The view plane is the xy-plane. The up hint is (0, 3, 4). What is the normalized view-up axis obtained by projecting the hint onto that plane?

- A. (0, 1, 0)
- B. (0, 3/5, 4/5)
- C. (0, 0, 1)
- D. (1, 0, 0)

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** Removing the normal component leaves (0, 3, 0), which normalizes to +Y.
- **B · Incorrect.** This normalizes the original hint while retaining its out-of-plane component.
- **C · Incorrect.** This points perpendicular to the plane.
- **D · Incorrect.** This in-plane direction is perpendicular to the projected hint.

</details>

### V10. A camera stays in place and keeps aiming at the same target. Which change produces a 90° roll about the viewing axis?

- A. Halve the vertical field of view
- B. Move the target to the right
- C. Double the near clipping distance
- D. Rotate the up direction 90° about the viewing axis

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** This narrows the angular coverage and changes magnification.
- **B · Incorrect.** This changes the aiming direction.
- **C · Incorrect.** This changes the range of retained depths.
- **D · Correct.** This rotates the image axes while keeping the eye and line of sight fixed.

</details>

### V11. A rigid camera has unit world-space axes u, v, n and eye position E. What gives the eye-space x-coordinate of a world point Q?

- A. u · Q
- B. n · (Q−E)
- C. u · (Q−E)
- D. ‖Q−E‖

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** This omits the offset of the camera origin unless u · E happens to vanish.
- **B · Incorrect.** This measures the eye-space z-coordinate.
- **C · Correct.** First measure the displacement from the eye, then take its signed component along camera right.
- **D · Incorrect.** Euclidean distance is unsigned and mixes all three components.

</details>

### V12. The camera axes are u = (0, 0, −1), v = (0, 1, 0), n = (1, 0, 0). Its eye is (2, 1, 4). What are the eye coordinates of (−1, 3, 6)?

- A. (−3, 2, 2)
- B. (−2, 2, −3)
- C. (2, 2, 3)
- D. (−6, 3, −1)

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** This subtracts the eye but leaves the displacement in world axes.
- **B · Correct.** The displacement (−3, 2, 2) dotted with u, v and n gives −2, 2 and −3.
- **C · Incorrect.** This reverses both the right and backward axes.
- **D · Incorrect.** These dot products use the absolute point without subtracting the eye.

</details>

### V13. In the classical perspective viewing model, what is the role of the projection reference point (PRP)?

- A. It identifies the lower-left viewport corner
- B. It gives a unit normal to the view plane
- C. It must be the center of the view window
- D. It is the common center through which the perspective projectors pass

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** That corner belongs to the display mapping.
- **B · Incorrect.** VPN provides the normal direction.
- **C · Incorrect.** The eye normally lies away from the plane containing the window.
- **D · Correct.** Rays from this point through the window edges define the lateral viewing boundaries.

</details>

### V14. Which statement distinguishes a viewing window from a viewport in the classical viewing pipeline?

- A. Both specify exactly the same rectangle in physical pixels
- B. The viewport chooses the eye while the window sets its up vector
- C. The window selects a region on the view plane and the viewport locates the displayed image
- D. The window specifies depth precision while the viewport controls lighting

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** A viewing window can be expressed in view-plane units.
- **B · Incorrect.** Camera position and orientation are separate viewing parameters.
- **C · Correct.** The mapping places the selected region into a destination rectangle.
- **D · Incorrect.** Neither rectangle sets depth-buffer bit count or light intensity.

</details>

### V15. Which order correctly takes projected clip-space primitives toward fragments in the standard OpenGL pipeline?

- A. Divide → clip → viewport → rasterize
- B. Clip → divide → viewport → rasterize
- C. Clip → viewport → divide → rasterize
- D. Rasterize → divide → viewport → clip

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** Clipping after division loses the original homogeneous representation and can mishandle geometry crossing the eye.
- **B · Correct.** Clipping precedes division by w, the viewport maps normalized coordinates, and rasterization generates fragments.
- **C · Incorrect.** The standard viewport mapping expects normalized device coordinates.
- **D · Incorrect.** Rasterization requires projected positions already mapped into window space.

</details>

### V16. A surviving clip-space vertex is (−3, 2, 1, 4). What are its normalized device coordinates (NDC)?

- A. (−0.75, 0.5, 0.25)
- B. (−0.75, 0.5, 1)
- C. (−3, 2, 1)
- D. (0.125, 0.75, 0.625)

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** Divide all three spatial components by w = 4.
- **B · Incorrect.** The depth component also requires division by w.
- **C · Incorrect.** Dropping w performs no normalization.
- **D · Incorrect.** This adds a further remapping from [−1, 1] to [0, 1] on every axis.

</details>

### V17. Which description matches the default OpenGL normalized device volume after clipping and division?

- A. A truncated pyramid
- B. A cube with each coordinate in [0, 1]
- C. A cube with x, y and z each in [−1, 1]
- D. A box with x and y in [−1, 1] and z in [0, 1]

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** That is the usual perspective volume in eye space before normalization.
- **B · Incorrect.** Negative x and y values are valid in NDC.
- **C · Correct.** Default OpenGL uses this canonical range for all three coordinates.
- **D · Incorrect.** Zero-to-one NDC depth requires a different convention or explicit clip-control setting.

</details>

### V18. A lower-left-origin viewport starts at (100, 50) and has width 800 and height 600. Where does NDC (−0.5, 0.5) map?

- A. (200, 450)
- B. (300, 500)
- C. (300, 200)
- D. (−300, 350)

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** This ignores the viewport origin.
- **B · Correct.** The point lies 25% across and 75% up, giving (100+200, 50+450).
- **C · Incorrect.** This flips the vertical axis as if the origin were at the top left.
- **D · Incorrect.** This multiplies signed NDC by the full dimensions without first converting to unit fractions.

</details>

### V19. A viewport starts at (20, 40) with size 400 × 200. A point maps to continuous window coordinates (320, 90). What was its NDC pair?

- A. (0.75, 0.25)
- B. (0.60, −0.10)
- C. (−0.50, 0.50)
- D. (0.50, −0.50)

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** These are the fractions within the viewport before converting back to [−1, 1].
- **B · Incorrect.** These values come from dividing by dimensions without subtracting the origin.
- **C · Incorrect.** These signs put the point left of center and above it.
- **D · Correct.** The fractions are 300/400 and 50/200. Double each fraction and subtract 1.

</details>

### V20. A viewport has origin (0, 0) and size 640 × 480. What continuous window position corresponds to NDC (1, 1)?

- A. (640, 480)
- B. (639, 479)
- C. (639.5, 479.5)
- D. (320, 240)

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** Positive NDC limits map to the upper-right boundary of the viewport.
- **B · Incorrect.** These are the last integer pixel indices, which differ from the boundary coordinates.
- **C · Incorrect.** This is the conventional center of the last pixel.
- **D · Incorrect.** This is the image center corresponding to NDC (0, 0).

</details>

### V21. With the default OpenGL depth range [0, 1], what window depth corresponds to NDC z = −0.4?

- A. −0.4
- B. 0.3
- C. 0.4
- D. 0.7

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** This leaves the value in the NDC depth range.
- **B · Correct.** The default mapping is (z + 1)/2, giving 0.6/2.
- **C · Incorrect.** Taking an absolute value would merge positive and negative NDC depths.
- **D · Incorrect.** This would follow from reversing the default depth range.

</details>

### V22. A square viewing window is mapped directly into a 1200 × 600 viewport using independent x and y scales. What happens to a circle in the window with square display pixels?

- A. Its displayed width becomes twice its height
- B. Its displayed height becomes twice its width
- C. It stays circular because NDC is a square
- D. It is automatically cropped into a semicircle

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** The horizontal scale is twice the vertical scale, producing a wide ellipse.
- **B · Incorrect.** This reverses the scale ratio.
- **C · Incorrect.** The final viewport mapping stretches that square.
- **D · Incorrect.** Unequal scaling distorts proportions without automatically discarding half the geometry.

</details>

### V23. A 4∶3 image must fit entirely inside a 1920 × 1080 display without stretching. Which centered viewport uses the largest possible area?

- A. 1920 × 1080 at (0, 0)
- B. 1920 × 1440 at (0, −180)
- C. 1440 × 1080 at (240, 0)
- D. 1200 × 900 at (360, 90)

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** This fills a 16∶9 rectangle and changes the image proportions.
- **B · Incorrect.** This preserves the ratio but extends vertically beyond the display.
- **C · Correct.** Full height allows width 1080 × 4/3 = 1440, leaving 480 pixels split equally between the sides.
- **D · Incorrect.** This is centered and proportional, but it leaves unused room for a larger image.

</details>

### V24. A symmetric perspective camera looks along −Z. Its near and far distances are 2 and 20. Which point on the central axis is inside the viewing volume?

- A. (0, 0, 5)
- B. (0, 0, −1)
- C. (0, 0, −21)
- D. (0, 0, −8)

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** Positive eye-space z lies behind the eye.
- **B · Incorrect.** A forward distance of 1 falls short of the near plane.
- **C · Incorrect.** A forward distance of 21 exceeds the far limit.
- **D · Correct.** The axial point has forward distance 8, within [2, 20].

</details>

### V25. Which stage determines the candidate fragments covered by a projected triangle?

- A. Modeling
- B. Viewing
- C. Homogeneous division
- D. Rasterization

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** Modeling places the triangle in the scene.
- **B · Incorrect.** Viewing expresses the triangle relative to the camera.
- **C · Incorrect.** Division normalizes vertex coordinates without testing sample coverage.
- **D · Correct.** Rasterization evaluates primitive coverage at sample locations and generates fragments.

</details>

### V26. Two opaque triangles survive clipping and cover the same sample. With depth writes enabled, an initial depth of 1 and a LESS test, which result follows for depths 0.65 and 0.25?

- A. Depth 0.65 wins because it is larger
- B. Depth 0.25 wins regardless of draw order
- C. Whichever triangle is clipped first wins
- D. Their depths are averaged to 0.45

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** The comparison accepts smaller incoming depth values.
- **B · Correct.** It replaces 0.65 if drawn second and blocks 0.65 if drawn first.
- **C · Incorrect.** Clipping checks view boundaries and cannot decide which overlapping surface is closer.
- **D · Incorrect.** A standard depth test compares values without averaging.

</details>

### V27. Every object in a scene and the camera translate by the same world displacement d, with camera orientation and projection unchanged. How do the projected positions change?

- A. They stay the same
- B. They move by twice d
- C. They all move toward the screen center
- D. They rotate around the screen center

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** The relative displacement becomes (Q+d)−(E+d) = Q−E, so the eye coordinates are unchanged.
- **B · Incorrect.** The view transformation subtracts the camera displacement.
- **C · Incorrect.** The eye-space depths and lateral coordinates remain unchanged.
- **D · Incorrect.** No camera or object rotation has been introduced.

</details>

### V28. A mouse click supplies only continuous window x and y. For a known perspective camera, what else is generally needed to recover one unique 3D world point by inverse mapping?

- A. The viewport width alone
- B. The object's color
- C. A corresponding depth value
- D. A larger image resolution

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** Width helps undo horizontal scaling but supplies no position along the viewing ray.
- **B · Incorrect.** Multiple points can have identical colors and screen positions.
- **C · Correct.** With known viewport and invertible view-projection, depth selects a point on the ray. Undo the viewport, apply the inverse view-projection and divide by the resulting w.
- **D · Incorrect.** Finer sampling still leaves multiple depths projecting to the same position.

</details>

## Projections

01–04 Classification · 05–10 Orthographic · 11–15 Axonometric · 16–25 Oblique · 26–40 Perspective

### P01. Which observation uniquely identifies a perspective projection among the standard planar projections?

- A. The image lies on a plane.
- B. All projectors meet at a single finite eye point.
- C. Straight edges generally remain straight.
- D. Projectors have a common direction.

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** Parallel projections also produce planar images.
- **B · Correct.** Each image point is the intersection of an eye ray with the image plane.
- **C · Incorrect.** Both families map lines to lines or, in special cases, points.
- **D · Incorrect.** Parallel projection uses a fixed direction across the scene.

</details>

### P02. Which pair consists entirely of parallel projections?

- A. Orthographic and two-point
- B. Isometric and cabinet
- C. Cavalier and one-point
- D. Dimetric and three-point

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** Two-point perspective requires a finite eye.
- **B · Correct.** Isometric uses perpendicular projectors and cabinet uses inclined parallel projectors.
- **C · Incorrect.** Cavalier is parallel but one-point is perspective.
- **D · Incorrect.** Dimetric is parallel but three-point is perspective.

</details>

### P03. Two parallel rails have distinct, noncollapsed images under a parallel projection. What must be true?

- A. They meet at the image center.
- B. Their spacing equals the original 3D spacing.
- C. Each rail retains its exact length.
- D. Their image lines are parallel.

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** Convergence at a finite point requires perspective for these rails.
- **B · Incorrect.** Foreshortening can alter perpendicular separation.
- **C · Incorrect.** A component along the projectors can be lost.
- **D · Correct.** The same linear part transforms both direction vectors identically.

</details>

### P04. What happens to a straight segment aligned with the projectors in a parallel projection?

- A. It becomes one point.
- B. It retains its full length.
- C. Its image is always vertical.
- D. It becomes a vanishing line.

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** Every point on the segment travels along the same projector to the plane.
- **B · Incorrect.** That requires a segment parallel to the image plane.
- **C · Incorrect.** The projected displacement is zero, so it has no image direction.
- **D · Incorrect.** A vanishing line describes directions in perspective, unrelated to this collapse.

</details>

### P05. An unscaled orthographic view uses the plane z = 0. Where does (−3, 5, 8) land in 3D?

- A. (0, 5, 8)
- B. (−3, 5, 0)
- C. (−3, 0, 8)
- D. (−3/8, 5/8, 0)

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** This is a projection onto the yz-plane.
- **B · Correct.** The normal is the z direction, so only z is removed.
- **C · Incorrect.** This is a projection onto the xz-plane.
- **D · Incorrect.** Dividing by depth introduces perspective-like scaling.

</details>

### P06. Which homogeneous matrix directly flattens points orthogonally onto the xz-plane while keeping w = 1? Here diag lists diagonal entries.

- A. diag(1, 1, 0, 1)
- B. diag(0, 1, 1, 1)
- C. diag(1, 0, 1, 1)
- D. diag(1, 1, 1, 0)

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** This eliminates z and lands on the xy-plane.
- **B · Incorrect.** This eliminates x and lands on the yz-plane.
- **C · Correct.** This keeps x, z and w and eliminates y.
- **D · Incorrect.** This sets w to zero, preventing finite Cartesian division.

</details>

### P07. For an orthographic projection onto a plane through the origin with unit normal n, which expression gives the image of a vector p?

- A. (p·n)n
- B. p − 2(p·n)n
- C. p − (p·n)n
- D. p + (p·n)n

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** This keeps only the normal component.
- **B · Incorrect.** Doubling the subtraction reflects p across the plane.
- **C · Correct.** Subtracting the normal component leaves a vector lying in the plane.
- **D · Incorrect.** Adding the normal component doubles it instead of removing it.

</details>

### P08. What is the orthogonal projection of (4, 2, 7) onto x + y = 0?

- A. (1, −1, 7)
- B. (−2, −4, 7)
- C. (0, 0, 7)
- D. (3, 3, 0)

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** Subtract [(4+2)/(1+1)](1,1,0) = (3,3,0).
- **B · Incorrect.** Subtracting twice the required normal displacement gives the reflection.
- **C · Incorrect.** This lies on the plane, but the displacement (4,2,0) is not normal to it.
- **D · Incorrect.** This is the component removed from the point.

</details>

### P09. A flat circular plate must appear as a true-size circle under unscaled orthographic projection. How should it be placed?

- A. Perpendicular to the image plane
- B. Parallel to the image plane
- C. Tilted 45° to the image plane
- D. At any orientation, provided it is near the camera

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** The circle is seen edge-on as a segment.
- **B · Correct.** All in-plane displacements then retain their lengths.
- **C · Incorrect.** The tilted diameter shortens and the outline becomes elliptical.
- **D · Incorrect.** Orthographic size is depth-independent, but orientation still matters.

</details>

### P10. An orthographic camera maps x from [−2, 6] to [−1, 1] in increasing order. What normalized x corresponds to 4?

- A. 0.75
- B. 1
- C. 0.5
- D. −0.5

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** This is the fraction (4+2)/8 before mapping from [0,1] to [−1,1].
- **B · Incorrect.** The right boundary x = 6 maps to 1.
- **C · Correct.** The center is 2 and half-width is 4, so (4−2)/4 = 0.5.
- **D · Incorrect.** This reverses the direction of the specified mapping.

</details>

### P11. Which description distinguishes a conventional axonometric view from a principal front view?

- A. It uses a finite center of projection.
- B. It needs projectors inclined to the image plane at 45°.
- C. Several principal faces can be visible with perpendicular projectors.
- D. All three principal axes must have equal foreshortening.

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** That would be perspective.
- **B · Incorrect.** That is a typical cavalier construction.
- **C · Correct.** The object is oriented to reveal multiple faces while projection remains orthographic.
- **D · Incorrect.** Equal factors identify only the isometric subtype.

</details>

### P12. In an axonometric view with all three axes visible, exactly two principal axes have equal projected unit lengths. Which subtype applies?

- A. Isometric
- B. Trimetric
- C. Cabinet
- D. Dimetric

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** Isometric requires all three scales to agree.
- **B · Incorrect.** Trimetric requires three different scales.
- **C · Incorrect.** Cabinet is an oblique projection with half-depth scaling.
- **D · Correct.** Two axes share a scale while the third has a different scale.

</details>

### P13. The orthographic viewing direction is proportional to (1, 2, 3). What type of axonometric view results?

- A. Dimetric
- B. Trimetric
- C. Isometric
- D. Three-point perspective

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** Two equal absolute direction components would be required.
- **B · Correct.** The projected axis lengths are √(13/14), √(10/14) and √(5/14), all different.
- **C · Incorrect.** The three absolute components would have to agree.
- **D · Incorrect.** A general direction alone cannot turn parallel projectors into convergent rays.

</details>

### P14. Under true unrescaled isometric projection along (1, 1, 1), what length does a unit x-axis edge have?

- A. 1
- B. √(2/3)
- C. 1/√3
- D. 2/3

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** Some isometric drawings rescale to unit length, but this projection has no compensation.
- **B · Correct.** Its squared length after removing the normal component is 1 − (1/√3)².
- **C · Incorrect.** This measures the removed component along the viewing direction.
- **D · Incorrect.** This is the squared projected length.

</details>

### P15. For orthographic projection along (1, 1, 1), what is the angle between the projected positive x and positive y rays?

- A. 90°
- B. 120°
- C. 60°
- D. 30°

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** The original axes are perpendicular, but this projection changes that angle.
- **B · Correct.** Their projected dot product is −1/3 and each squared length is 2/3, giving cosine −1/2.
- **C · Incorrect.** This is the acute angle between the undirected lines, using one reversed ray.
- **D · Incorrect.** This can describe an axis inclination to the horizontal in a drawing, not the separation here.

</details>

### P16. What is the defining geometric difference between oblique and orthographic parallel projections?

- A. Oblique projectors converge at the eye.
- B. Oblique projection always halves depth.
- C. Oblique projection bends straight lines.
- D. Oblique projectors intersect the image plane at a non-right angle.

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** Both types use parallel projectors.
- **B · Incorrect.** Only the cabinet convention specifies half depth.
- **C · Incorrect.** A parallel projection is affine and preserves collinearity.
- **D · Correct.** Their slant transfers depth into displacement along the plane.

</details>

### P17. For projection onto z = 0, which image formula sends one positive z unit to a displacement of length k at angle θ counterclockwise from +x?

- A. (x + kz sin θ, y + kz cos θ)
- B. (x + k cos θ, y + k sin θ)
- C. (x + kz cos θ, y + kz sin θ)
- D. (x/z, y/z)

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** Swapping sine and cosine measures the inclination from the other axis.
- **B · Incorrect.** This shifts all points equally, including those at zero depth.
- **C · Correct.** The projected depth vector is kz times the unit direction (cos θ, sin θ).
- **D · Incorrect.** Division by depth describes perspective scaling and fails at z = 0.

</details>

### P18. A receding edge of length 14 perpendicular to the picture plane is drawn in cabinet projection. What is its image length at unit front-face scale?

- A. 14
- B. 14√2
- C. 7
- D. 0

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** Full depth identifies cavalier projection.
- **B · Incorrect.** This would add the full length on both screen axes.
- **C · Correct.** Cabinet scales receding lengths by one half.
- **D · Incorrect.** A perpendicular edge collapses in a front orthographic view.

</details>

### P19. A cavalier projection draws the positive depth axis 45° above +x. Where does (2, 3, 4) appear on the xy drawing?

- A. (2 + √2, 3 + √2)
- B. (6, 7)
- C. (2, 3)
- D. (2 + 2√2, 3 + 2√2)

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** These shifts use half depth as in cabinet.
- **B · Incorrect.** Adding 4 on both axes creates a shift of length 4√2.
- **C · Incorrect.** This drops depth as a front orthographic view would.
- **D · Correct.** Full depth gives a shift of 4/√2 on each axis.

</details>

### P20. In a cabinet drawing the +z axis points 30° above +x. What is the projected position of (1, 2, 8)?

- A. (1 + 4√3, 6)
- B. (1 + 2√3, 4)
- C. (3, 2 + 2√3)
- D. (5, 2)

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** This uses full depth instead of half.
- **B · Correct.** The shift is 4(cos 30°, sin 30°) = (2√3, 2).
- **C · Incorrect.** This swaps the horizontal and vertical components.
- **D · Incorrect.** This directs the entire half-depth shift horizontally.

</details>

### P21. A projector makes angle α with the image plane. Which α gives the cabinet depth factor of 1/2?

- A. About 26.565°
- B. About 63.435°
- C. 45°
- D. 90°

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** This is the complementary angle measured from the plane normal.
- **B · Correct.** The in-plane shift per unit depth is cot α, so tan α = 2.
- **C · Incorrect.** At 45°, cot α = 1, giving cavalier depth.
- **D · Incorrect.** At 90°, perpendicular projectors produce zero depth shift.

</details>

### P22. An oblique map is x′ = x + 0.3z and y′ = y + 0.4z. Which depth convention does it use?

- A. Cavalier
- B. Orthographic onto the xy-plane
- C. Cabinet
- D. A depth factor of 0.7

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** Its required unit displacement would have magnitude 1.
- **B · Incorrect.** That map would have zero coefficients for z.
- **C · Correct.** The depth displacement per unit is √(0.3² + 0.4²) = 0.5.
- **D · Incorrect.** Adding the components gives the Manhattan length, not Euclidean length.

</details>

### P23. Which sequence directly implements x′ = x + az, y′ = y + bz, z′ = 0 for arbitrary a and b?

- A. Flatten onto the xy-plane, then shear x and y by z.
- B. Translate by (a, b, 0), then flatten.
- C. Shear x and y by z, then flatten onto the xy-plane.
- D. Scale x by a and y by b, then flatten.

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** After flattening, z = 0 and the shear has no effect.
- **B · Incorrect.** A constant translation cannot reproduce a shift that varies with z.
- **C · Correct.** The shear uses the original z before flattening discards it.
- **D · Incorrect.** The desired formula retains the original x and y coefficients of 1.

</details>

### P24. What is the intersection of the projector through (3, 1, 6) in direction (2, −1, −3) with z = 0?

- A. (7, −1, 0)
- B. (−1, 3, 0)
- C. (5, 0, 0)
- D. (3, 1, 0)

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** Solving 6 − 3t = 0 gives t = 2, so add (4,−2,−6).
- **B · Incorrect.** This reverses both lateral shifts without reversing the depth shift.
- **C · Incorrect.** One direction step still leaves z = 3.
- **D · Incorrect.** This follows the plane normal and ignores the specified direction.

</details>

### P25. What happens when parallel projectors have direction (1, 2, 0) and the requested plane is z = 0 for a point at z = 4?

- A. There is no finite intersection.
- B. The image is obtained by dropping z.
- C. The intersection occurs at parameter 4.
- D. Every point of the projector is on the plane.

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** The ray keeps z = 4 for every parameter value.
- **B · Incorrect.** Dropping z assumes a direction along the z-axis.
- **C · Incorrect.** Even four steps add zero to z.
- **D · Incorrect.** That would require the starting point to have z = 0.

</details>

### P26. An eye at the origin looks along −z through a virtual image plane z = −2. What are the image coordinates of (6, −3, −6)?

- A. (2, −1)
- B. (−2, 1)
- C. (1, −0.5)
- D. (6, −3)

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** The eye ray reaches z = −2 at t = 1/3, scaling x and y by that factor.
- **B · Incorrect.** This reverses both signs by using signed z in place of positive depth.
- **C · Incorrect.** These values use a plane at z = −1.
- **D · Incorrect.** These values omit the perspective scale.

</details>

### P27. Two equal-height vertical objects face a pinhole camera at depths 4 and 10. What is the ratio of the nearer image height to the farther one?

- A. 0.4
- B. 2.5
- C. 1
- D. 6

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** This is the farther-to-nearer ratio.
- **B · Correct.** Image height is proportional to reciprocal depth, so the ratio is 10/4.
- **C · Incorrect.** Depth-independent sizing is an orthographic property.
- **D · Incorrect.** Subtracting depths gives a distance, not a magnification ratio.

</details>

### P28. A camera looks along −z from the origin. Which point shares the same perspective image as (2, 4, −8) on z = −1?

- A. (2, 4, −12)
- B. (4, 8, −8)
- C. (3, 4, −12)
- D. (3, 6, −12)

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** Greater depth with fixed x and y moves the image toward the center.
- **B · Incorrect.** Doubling only x and y doubles both image coordinates.
- **C · Incorrect.** The x ratio matches but the y ratio changes from 1/2 to 1/3.
- **D · Correct.** Every coordinate scales by 1.5, keeping the point on the same forward ray.

</details>

### P29. A camera has eye (0, 0, 10) and image plane z = 0. Where does (6, 3, −5) appear?

- A. (12, 6)
- B. (6, 3)
- C. (9, 4.5)
- D. (4, 2)

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** This incorrectly measures point depth from the image plane.
- **B · Incorrect.** This would preserve the lateral coordinates as a front orthographic view does.
- **C · Incorrect.** This inverts the distance ratio to 15/10.
- **D · Correct.** The plane is 10 units from the eye and the point is 15 units away in depth, so multiply by 10/15.

</details>

### P30. A pinhole camera with fixed sensor size doubles its focal length without moving. How does the image of an object that remains fully visible change?

- A. Its linear size doubles and the angular field narrows.
- B. Its linear size halves and the angular field widens.
- C. Its linear size stays fixed and the angular field narrows.
- D. Its linear size doubles and the angular field widens.

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** The formula h = fH/d doubles h while the fixed sensor spans a smaller angle.
- **B · Incorrect.** Those effects follow from halving the focal length.
- **C · Incorrect.** Narrowing the field on the same sensor increases magnification.
- **D · Incorrect.** A larger image occupies more sensor space, leaving less angular coverage.

</details>

### P31. A symmetric perspective frustum has vertical field of view 90° and a near-plane distance of 3. What is the full near-plane height?

- A. 6
- B. 3
- C. 12
- D. Infinite

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** The half-height is 3 tan(45°) = 3, so full height is 6.
- **B · Incorrect.** This is the half-height only.
- **C · Incorrect.** This doubles the full height a second time.
- **D · Incorrect.** Using tan(90°) ignores that the central axis bisects the field.

</details>

### P32. A symmetric perspective camera has a vertical field of 60° and a width-to-height ratio of 16/9. At depth 9, what is its full visible width?

- A. 18/√3
- B. 16/√3
- C. 32√3
- D. 32/√3

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** This is the visible height before applying the aspect ratio.
- **B · Incorrect.** This is half the visible width.
- **C · Incorrect.** This substitutes the full field angle for the half-angle.
- **D · Correct.** Height is 18 tan(30°) = 18/√3 and width is height times 16/9.

</details>

### P33. A box is viewed in perspective with one face parallel to the picture plane. How many finite vanishing points arise from its three edge directions?

- A. Zero
- B. Two
- C. Three
- D. One

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** This overlooks the convergence of the depth edges.
- **B · Incorrect.** Two directions would have to recede, leaving only one parallel to the plane.
- **C · Incorrect.** All three directions would need a nonzero depth component.
- **D · Correct.** Only the depth edges have a nonzero component normal to the image plane.

</details>

### P34. A perspective drawing has vertical building edges parallel to the image plane. Both distinct horizontal edge families recede. What is the classification?

- A. Two-point perspective
- B. One-point perspective
- C. Three-point perspective
- D. Isometric projection

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** Each receding direction has its own finite vanishing point.
- **B · Incorrect.** That would require one of the horizontal families also to be parallel to the plane.
- **C · Incorrect.** The vertical direction would need a finite vanishing point too.
- **D · Incorrect.** Isometric projectors are parallel, so receding parallel edges do not converge.

</details>

### P35. Which camera condition gives three finite principal vanishing points for a box?

- A. Every box-axis direction has a nonzero component along the viewing normal.
- B. The image plane is parallel to one box face.
- C. The camera is moved farther away without changing its orientation from a one-point view.
- D. Only the focal length changes in a two-point view.

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** Each direction then intersects the picture plane when traced through the eye.
- **B · Incorrect.** Two axis families then have vanishing points at infinity.
- **C · Incorrect.** Translation leaves the axis directions relative to the image plane unchanged.
- **D · Incorrect.** Focal length can change the spacing of vanishing points but cannot make a parallel direction recede.

</details>

### P36. For an eye at the origin and plane z = −2, where is the vanishing point of lines directed along (3, −1, −2)?

- A. (1.5, −0.5)
- B. (−3, 1)
- C. At infinity
- D. (3, −1)

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** This uses an image plane one unit from the eye.
- **B · Incorrect.** This reverses the image by mishandling the negative viewing direction.
- **C · Incorrect.** A direction parallel to this plane would have zero z component.
- **D · Correct.** Project the direction through the eye. Its z component already reaches the plane at parameter 1.

</details>

### P37. A pinhole camera at the origin projects onto z = −1. For endpoints A = (0, 0, −2) and B = (4, 0, −4), what is the image x of their 3D midpoint?

- A. 1/2
- B. 1
- C. 2/3
- D. 2

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** This averages the endpoint images 0 and 1, an invalid shortcut at unequal depths.
- **B · Incorrect.** This is the projected x of B.
- **C · Correct.** The midpoint is (2,0,−3), so its projected x is 2/3.
- **D · Incorrect.** This is the 3D midpoint x before division by depth.

</details>

### P38. After a perspective matrix, a vertex has clip coordinates (6, −3, 2, 8). What are its normalized device coordinates?

- A. (3, −1.5, 2)
- B. (0.75, −0.375, 2)
- C. (48, −24, 16)
- D. (0.75, −0.375, 0.25)

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** This divides x and y by clip z, which is not the homogeneous divisor.
- **B · Incorrect.** This forgets to divide clip z by w.
- **C · Incorrect.** This multiplies by w instead of dividing.
- **D · Correct.** Divide each of x, y and z by the same w = 8.

</details>

### P39. An eye is at the origin with plane z = −1. What happens to the point (2, 1, 0) under the ideal perspective mapping?

- A. It maps to (0, 0).
- B. It maps to (2, 1).
- C. There is no finite image.
- D. It maps to (−2, −1).

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** Only a valid point on the optical axis maps to the image center.
- **B · Incorrect.** This would require a unit positive depth.
- **C · Correct.** The eye ray is parallel to the image plane, so the perspective divisor is zero.
- **D · Incorrect.** Changing signs cannot resolve a zero denominator.

</details>

### P40. A point has a known perspective image (u, v) on z = −f for f > 0, with eye at the origin. What additional value uniquely recovers its 3D position?

- A. Its positive eye-space depth d
- B. The image-plane aspect ratio
- C. The image resolution
- D. The number of principal vanishing points

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** The point is (ud/f, vd/f, −d), fixing its position along the ray.
- **B · Incorrect.** This describes the frame shape but supplies no location along the ray.
- **C · Incorrect.** Pixel count changes sampling precision and leaves the same depth ambiguity.
- **D · Incorrect.** This describes viewing orientation and cannot identify the point's depth.

</details>

## Clipping

01–08 Outcodes · 09–20 Parametric clipping · 21–26 Homogeneous and camera-space clipping · 27–32 Polygon clipping and visibility

### C01. A triangle crosses the near plane of a viewing frustum. What does geometric clipping do?

- A. Move every outside vertex straight to the nearest point on the plane
- B. Sort it by distance from the camera
- C. Discard the triangle whenever one vertex is too close
- D. Keep its part inside the volume and create boundary vertices as needed

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** This can change the triangle’s outline. Intersections must follow its edges.
- **B · Incorrect.** Ordering primitives does not remove out-of-volume portions.
- **C · Incorrect.** Some of its area may still be visible.
- **D · Correct.** The retained polygon is the intersection with the viewing volume.

</details>

### C02. How many bits does a standard 3D Cohen–Sutherland outcode need for a rectangular box?

- A. Three
- B. Six
- C. Eight
- D. Four

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** One bit per axis cannot distinguish the two possible outside directions and the inside state.
- **B · Correct.** Each of the three axes has a lower and an upper boundary.
- **C · Incorrect.** Eight counts box corners, whereas a flag represents a violated plane.
- **D · Incorrect.** Four boundary flags suffice for a 2D rectangle only.

</details>

### C03. How many spatial regions, including the interior, does the outcode classification of a nondegenerate axis-aligned box distinguish?

- A. 26
- B. 27
- C. 64
- D. 9

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** This counts only the exterior regions.
- **B · Correct.** Each coordinate is below, within or above its interval, giving 3 × 3 × 3 combinations.
- **C · Incorrect.** Six bits permit 64 patterns, but opposite violations on one axis cannot coexist.
- **D · Incorrect.** Two independent coordinates yield nine regions. Depth adds a third coordinate.

</details>

### C04. For the box [0, 5]³, read flags from left to right as x-low, x-high, y-low, y-high, z-low, z-high. What is the outcode of (−2, 5, 8)?

- A. 100101
- B. 010001
- C. 100010
- D. 100001

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** A y-coordinate equal to 5 is on the closed boundary, so y-high is clear.
- **B · Incorrect.** The second bit means x exceeds 5, whereas −2 is below 0.
- **C · Incorrect.** This marks z below 0, although 8 exceeds the upper limit.
- **D · Correct.** Only the first and sixth inequalities are violated.

</details>

### C05. Which bitwise test guarantees that an entire segment lies inside a convex clipping box, including its boundary?

- A. The XOR of endpoint codes equals zero
- B. At least one endpoint code equals zero
- C. The AND of endpoint codes equals zero
- D. The OR of endpoint codes equals zero

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** Equal nonzero codes also give zero XOR.
- **B · Incorrect.** A segment can start inside and end outside.
- **C · Incorrect.** Outside endpoints can have different violation bits.
- **D · Correct.** Both endpoints satisfy all planes, and convexity includes the segment between them.

</details>

### C06. Endpoint codes are 100010 and 000110. What should Cohen–Sutherland do first?

- A. Compute intersections with three planes
- B. Ignore the two depth flags
- C. Accept the segment
- D. Reject the segment

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** The shared bit settles the result without any intersections.
- **B · Incorrect.** Omitting a coordinate can hide the very violation that establishes rejection.
- **C · Incorrect.** The OR is 100110, showing outside endpoints.
- **D · Correct.** Their AND is 000010, so the whole segment lies outside one common plane.

</details>

### C07. A segment joins (−2, 0.5, 0.5) and (0.5, 2, 0.5). Its endpoint codes have zero AND for the unit cube [0, 1]³. What survives?

- A. The corner (0, 1, 0.5) alone
- B. A segment from the left face to the top face
- C. Nothing
- D. The whole segment

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** When y = 1, x = −7/6, so the line misses that point.
- **B · Incorrect.** At x = 0, the line has already reached y = 1.7.
- **C · Correct.** The x constraint needs t ≥ 0.8 and the y constraint needs t ≤ 1/3. These intervals do not overlap.
- **D · Incorrect.** Both endpoints are outside, even though their codes share no bit.

</details>

### C08. After replacing an outside endpoint with an intersection in Cohen–Sutherland, why recompute its code?

- A. The other endpoint must also move
- B. The clipping box has moved
- C. Every intersection must now be inside all planes
- D. Other plane violations may remain or change

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** One update changes only the endpoint being clipped.
- **B · Incorrect.** Only the segment endpoint changes.
- **C · Incorrect.** The intersection may lie on an extension of a box face.
- **D · Correct.** Reclassification lets the next accept, reject or trim decision use the new coordinates.

</details>

### C09. For P(t) = A + t(B − A), what initial parameter interval represents the finite segment AB?

- A. [0, 1]
- B. All real numbers
- C. [0, ∞)
- D. [−1, 1]

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** Substitution gives A at zero and B at one, with all intervening points included.
- **B · Incorrect.** This represents the infinite supporting line when A and B differ.
- **C · Incorrect.** Values greater than one continue the ray beyond B.
- **D · Incorrect.** Negative t extends past A in the direction away from B.

</details>

### C10. A segment goes from (2, 1, −4) to (8, 7, 8). Where does it intersect z = 0?

- A. (5, 4, 0)
- B. (4, 3, 0)
- C. (6, 5, 0)
- D. (2, 1, 0)

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** The midpoint has z = 2, so its x and y values cannot be reused here.
- **B · Correct.** Solve −4 + 12t = 0 for t = 1/3, then add one third of (6, 6, 12) to the start.
- **C · Incorrect.** These x and y values occur at t = 2/3, where z = 4.
- **D · Incorrect.** Changing only z vertically projects the first endpoint off the segment.

</details>

### C11. Clip (−2, 2, 1) to (6, 2, 1) against [0, 4]³. Which t interval survives?

- A. [1/3, 2/3]
- B. [0, 1/2]
- C. [0, 4]
- D. [1/4, 3/4]

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** These parameters reach x = 2/3 and x = 10/3, leaving valid portions out.
- **B · Incorrect.** The start lies outside, and the midpoint is still inside.
- **C · Incorrect.** This is the coordinate interval, whereas t measures a fraction of the original segment.
- **D · Correct.** The inequality 0 ≤ −2 + 8t ≤ 4 gives these limits. Both constant coordinates pass.

</details>

### C12. Three slab tests give t intervals [0.1, 0.9], [0.4, 1.3] and [−0.2, 0.6]. Which interval survives for a segment?

- A. [0.1, 0.9]
- B. [0, 1]
- C. [0.4, 0.6]
- D. [−0.2, 1.3]

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** This uses only the first slab and includes values outside both other slabs.
- **B · Incorrect.** The finite segment’s initial interval still needs all three constraints.
- **C · Correct.** Take the largest lower bound and the smallest upper bound, including the segment bounds.
- **D · Incorrect.** The outermost endpoints span the union, although every slab must be satisfied simultaneously.

</details>

### C13. In parametric clipping, the final entry and exit parameters both equal 0.65. What is the geometric result for a nonzero segment and a closed box?

- A. The entire original segment
- B. An empty set
- C. A segment of length 0.65
- D. One point P(0.65)

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** Full acceptance would require the surviving interval [0, 1].
- **B · Incorrect.** With inclusive boundaries, rejection requires entry strictly greater than exit.
- **C · Incorrect.** The retained fraction is the difference of the bounds, which is zero.
- **D · Correct.** Equal bounds leave exactly one permissible parameter, regardless of whether a renderer draws it.

</details>

### C14. A segment has constant x = 7. The box requires 0 ≤ x ≤ 5. What is the correct slab-test action?

- A. Replace both x values by 5
- B. Ignore the x slab
- C. Divide the distance to x = 5 by the x direction component
- D. Reject immediately

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** This translates the segment onto a face and creates geometry outside the original segment.
- **B · Incorrect.** A parallel segment can be ignored for this slab only if its constant coordinate passes.
- **C · Incorrect.** That component is zero, so this division is undefined.
- **D · Correct.** Every point has x = 7, so no position on the segment satisfies the upper bound.

</details>

### C15. A nonzero segment lies entirely in the plane z = 2. A closed box has z range [2, 6]. What does the z slab do?

- A. Accepts the whole segment against the entire box
- B. Keeps only the first point
- C. Leaves the current t interval unchanged
- D. Rejects the segment because it is parallel

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** It may still extend beyond a side plane.
- **B · Incorrect.** The segment coincides with a boundary plane for every t.
- **C · Correct.** Every point passes both depth inequalities. The x and y constraints still apply.
- **D · Incorrect.** Parallelism alone says nothing about whether the constant depth is permitted.

</details>

### C16. In Liang–Barsky clipping, write each inequality as p·t ≤ q. For p = −4 and q = −1, what update is needed?

- A. Raise the lower bound to at least 1/4
- B. Reject because q is negative
- C. Set the upper bound to at most 1/4
- D. Raise the lower bound to at least −1/4

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** The constraint becomes t ≥ 1/4, which may tighten entry.
- **B · Incorrect.** For example, t = 1/2 satisfies −2 ≤ −1.
- **C · Incorrect.** Dividing by a negative coefficient reverses the inequality.
- **D · Incorrect.** The quotient of two negative values is positive.

</details>

### C17. Which line-clipping method directly uses face normals to handle a general convex polyhedron?

- A. Standard axis-aligned Liang–Barsky
- B. Cyrus–Beck
- C. Sutherland–Hodgman
- D. Bresenham

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** Its usual box formulation specializes the constraints to coordinate bounds.
- **B · Correct.** Each face provides a half-space inequality that restricts the line parameter.
- **C · Incorrect.** Its usual input is an ordered polygon vertex list processed plane by plane.
- **D · Incorrect.** This method chooses raster samples for a line after geometric decisions.

</details>

### C18. A face has outward normal n, a point F on it and interior condition n·(P − F) ≤ 0. For P(t) = A + tD, what does n·D > 0 indicate?

- A. A potential exiting crossing
- B. An entering crossing
- C. A parallel direction
- D. A guaranteed intersection within [0, 1]

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** The expression increases with t, so crossing zero moves from the permitted side to the outside.
- **B · Incorrect.** Entry would make the signed expression decrease through zero.
- **C · Incorrect.** Parallel movement has zero normal component.
- **D · Incorrect.** The sign determines direction only. The root can lie beyond either endpoint.

</details>

### C19. A clipping half-space is x + y + z ≤ 6. For P(t) = (1, 1, 1) + t(2, 3, 1), which portion of [0, 1] remains?

- A. [0, 1/2]
- B. [0, 1]
- C. [1/2, 1]
- D. [0, 1/3]

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** Summing coordinates gives 3 + 6t ≤ 6, so the exit is at 1/2.
- **B · Incorrect.** Testing each coordinate separately against 6 misses the constraint on their sum.
- **C · Incorrect.** At t = 1 the sum is 9, which violates the plane.
- **D · Incorrect.** At t = 1/3 the sum is only 5, leaving room to continue.

</details>

### C20. Why might a single entry–exit interval fail when clipping a line segment to a nonconvex solid?

- A. The retained portions may be disjoint
- B. Every nonconvex object has curved faces
- C. Nonconvex solids always have no interior
- D. The parameter t cannot represent a 3D segment

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** A segment can leave the solid and re-enter it, so a single interval may include an exterior gap.
- **B · Incorrect.** An L-shaped prism is nonconvex and has flat faces.
- **C · Incorrect.** A solid with a notch can still enclose positive volume.
- **D · Incorrect.** One scalar can locate a point along a line in any dimension.

</details>

### C21. Which default OpenGL test defines the canonical homogeneous clip volume for a position (x, y, z, w) with w > 0?

- A. Each of x, y and z lies in [−w, w]
- B. The x and y bounds are [−w, w], and z is in [0, w]
- C. Only x and y lie in [−w, w], with z unrestricted
- D. Each coordinate already lies in [−1, 1]

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** These six inequalities become the three intervals [−1, 1] after division by w.
- **B · Incorrect.** This is a valid zero-to-one depth convention, but default OpenGL includes negative clip-space z.
- **C · Incorrect.** This misses both depth planes.
- **D · Incorrect.** These fixed bounds apply after perspective division. Before it, the bounds depend on w.

</details>

### C22. Which homogeneous point passes all six default OpenGL clipping tests?

- A. (2, −1, −2, 2)
- B. (1, 0, 0, 0.5)
- C. (0, 0, 3, 2)
- D. (0, −2, 0, 1)

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** The x and z values sit on included boundaries, and y lies between −2 and 2.
- **B · Incorrect.** Its x exceeds w = 0.5.
- **C · Incorrect.** Its z exceeds the far bound of 2.
- **D · Incorrect.** Its y lies below −w = −1.

</details>

### C23. Why does the standard perspective pipeline clip primitives before dividing by w?

- A. To solve all hidden-surface problems
- B. To eliminate the need for any perspective division
- C. To handle edges that approach or cross w = 0 safely
- D. To force every endpoint’s w to become one during clipping

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** Two primitives can survive clipping and still overlap on screen.
- **B · Incorrect.** Surviving clip coordinates still require normalization.
- **C · Correct.** Linear half-space tests work before division, while dividing across zero introduces a singularity.
- **D · Incorrect.** Clipped vertices can retain different w values.

</details>

### C24. In clip space, A = (0, 0, 0, 1) and B = (4, 0, 0, 2). Where does A + t(B − A) meet the right plane x = w?

- A. At t = 1
- B. At t = 1/2
- C. At t = 1/3
- D. At t = 1/4

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** Endpoint B exceeds its own right bound by two units.
- **B · Incorrect.** There x = 2 and w = 1.5, so the point is already outside.
- **C · Correct.** Since x = 4t and w = 1 + t, equality gives 3t = 1.
- **D · Incorrect.** This solves x = 1 while w has increased to 1.25.

</details>

### C25. A linear clip-plane function f is nonnegative inside. If f(A) = −3 and f(B) = 9, which expression gives the intersection along A + t(B − A)?

- A. t = f(A)/(f(A) − f(B)) = 1/4
- B. t = −1/4
- C. t = 3/4
- D. t = 1/3

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** Linear interpolation gives −3 + 12t = 0.
- **B · Incorrect.** Opposite signs guarantee the crossing is between the endpoints.
- **C · Incorrect.** That fraction measures progress to the intersection when starting from B.
- **D · Incorrect.** This uses the ratio of distance magnitudes without dividing by their total.

</details>

### C26. In a right-handed camera looking along −z with near distance 2 and far distance 10, which eye-space z interval passes the depth tests?

- A. [2, 10]
- B. [−1, 1]
- C. [−2, 10]
- D. [−10, −2]

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** Those positive coordinates lie behind this camera.
- **B · Incorrect.** That is the default OpenGL normalized depth range after projection and division.
- **C · Incorrect.** This includes points behind the eye and omits much of the visible depth.
- **D · Correct.** Distance along the viewing direction is −z, so 2 ≤ −z ≤ 10.

</details>

### C27. A Sutherland–Hodgman pass processes a directed edge S → E. S is outside and E is inside the current half-space. What does it append?

- A. Only the intersection
- B. The intersection, then E
- C. E, then the intersection
- D. Only E

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** That is the usual inside-to-outside case, where the end is discarded.
- **B · Correct.** The retained traversal begins on the boundary and continues to the inside endpoint.
- **C · Incorrect.** Reversing these vertices breaks the edge’s traversal order.
- **D · Incorrect.** This loses the point at which the edge enters the permitted region.

</details>

### C28. In one polygon clipping pass, both edge endpoints are strictly outside the same plane. What should this edge contribute?

- A. Two intersections
- B. The midpoint only
- C. Both endpoints
- D. No vertices

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** A straight edge cannot leave and re-enter a single half-space when both endpoint evaluations are negative.
- **B · Incorrect.** Its plane evaluation is the average of two negative numbers.
- **C · Incorrect.** Neither satisfies the current half-space.
- **D · Correct.** Every linear interpolation of two strictly negative plane evaluations stays negative.

</details>

### C29. One vertex of a nondegenerate triangle is strictly outside a plane and the other two are strictly inside. What polygon remains after clipping to this one half-space?

- A. A triangle
- B. A quadrilateral
- C. A line segment
- D. A pentagon

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** A triangle would result with one inside vertex and two outside, assuming strict separation.
- **B · Correct.** Two original inside vertices plus two distinct edge intersections give four corners.
- **C · Incorrect.** The two strictly inside vertices and the retained portion next to them give positive area.
- **D · Incorrect.** Two intersections are added, but the outside vertex must also be removed.

</details>

### C30. A triangle’s three vertices are all outside a viewing box, each beyond a different face. What can be concluded from that information alone?

- A. Exactly one triangle will remain
- B. Further clipping tests are needed
- C. The entire triangle is outside
- D. The whole triangle can be accepted

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** Depending on placement, the intersection can be empty or have several sides.
- **B · Correct.** A large triangle may cover part of the box even with no vertex inside.
- **C · Incorrect.** Trivial rejection requires a common violated plane or another separating test.
- **D · Incorrect.** Its outside vertices already rule out complete containment.

</details>

### C31. At an edge intersection t = 0.3, a scalar varying is interpolated linearly in the original edge parameter. Its endpoint values are 20 and 80. What value should the new vertex carry?

- A. 50
- B. 18
- C. 62
- D. 38

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** The average assumes a midpoint at t = 0.5.
- **B · Incorrect.** This is the change 0.3 × (80 − 20), before adding the starting value.
- **C · Incorrect.** This reverses the endpoint weights.
- **D · Correct.** The weighted value is 0.7 × 20 + 0.3 × 80 = 38.

</details>

### C32. Two opaque triangles are entirely inside the viewing frustum. At a shared pixel, which operation normally selects the nearer fragment regardless of drawing order, assuming distinct depths and depth writes enabled?

- A. A depth-buffer test configured to favor nearer fragments
- B. Viewport mapping
- C. Near-plane clipping
- D. Back-face culling

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** The incoming depth is compared with the stored value at that sample.
- **B · Incorrect.** It converts normalized coordinates into window coordinates without comparing overlapping fragments.
- **C · Incorrect.** Both triangles already satisfy the near boundary.
- **D · Incorrect.** Both triangles may face the viewer while one hides the other.

</details>

## Mixed test

Try these eight original problems in 12 minutes. Write down the intermediate coordinates before choosing an option.

### M01. A local point (1,0,0) is rotated +90° about z, then translated by (2,0,−4). The eye is at (0,0,2) with aligned axes. For image plane z=−3 in eye space, what is the image?

- A. (1,0.5)
- B. (1.5,0.75)
- C. (0,1.5)
- D. (4,2)

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** The world point is (2,1,−4), eye depth is 6 and scale is 3/6.
- **B · Incorrect.** This uses world depth 4 and ignores the camera.
- **C · Incorrect.** This rotates the translation too, giving world y=3.
- **D · Incorrect.** This reverses the focal-length-to-depth ratio.

</details>

### M02. A point (2,0,−8) and a camera at the origin both keep their orientations. The object is scaled by 2 about the eye. Which image x stays unchanged?

- A. Only orthographic
- B. Only perspective
- C. Both
- D. Neither

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** Orthographic x doubles because it has no depth denominator.
- **B · Correct.** The perspective ratio 2/8 becomes 4/16. Orthographic x changes from 2 to 4.
- **C · Incorrect.** The orthographic projection records the doubled x.
- **D · Incorrect.** The new point is on the same ray from the eye.

</details>

### M03. A cabinet drawing uses a 60° receding direction. A depth edge of length 8 is first stretched by factor 3 along z. What is its horizontal projected length?

- A. 12
- B. 4
- C. 6
- D. 12√3

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** This is the full projected edge length before resolving its components.
- **B · Incorrect.** This uses the original edge and omits both stretch and horizontal resolution.
- **C · Correct.** The horizontal part is 8 × 3 × 0.5 × cos 60°.
- **D · Incorrect.** This uses full depth scale and the vertical component.

</details>

### M04. A symmetric 90° horizontal frustum looks down −z with near 1 and far 10. At y=0,z=−3 a segment spans x from −6 to 2. Which x interval remains?

- A. [−1,1]
- B. [−6,2]
- C. [−3,3]
- D. [−3,2]

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** This is the normalised range, not eye-space coordinates.
- **B · Incorrect.** The left endpoint exceeds the local half-width.
- **C · Incorrect.** This extends the existing endpoint beyond x=2.
- **D · Correct.** The half-width is 3 tan 45°=3. Intersect [−3,3] with the segment.

</details>

### M05. An orthographic box covers x from −4 to 4. Translate a segment with x from −7 to 1 by +2 along x, clip and map to a viewport from 100 to 900. Other coordinates are inside. Which window endpoints result?

- A. 100 and 600
- B. 100 and 800
- C. 0 and 800
- D. 100 and 900

<details>
<summary>Check answer</summary>

**Answer B**

- **A · Incorrect.** The upper endpoint 1 was mapped without translation.
- **B · Correct.** Clipping [−5,3] gives [−4,3]. Each world unit adds 100 pixels.
- **C · Incorrect.** The first coordinate still lies outside the viewport because clipping was skipped.
- **D · Incorrect.** The upper endpoint is one unit short of the right boundary.

</details>

### M06. A transformed triangle has edge vectors (1,0,0) and (0,1,1). Reflect in the yz plane then project orthogonally onto xy. What happens to signed projected area relative to the original xy projection?

- A. It changes from +1/2 to −1/2
- B. It stays +1/2
- C. It becomes zero
- D. It becomes −1

<details>
<summary>Check answer</summary>

**Answer A**

- **A · Correct.** The first projected edge reverses, so the 2D determinant flips sign.
- **B · Incorrect.** Unsigned area is unchanged, but winding reverses.
- **C · Incorrect.** The two projected edges still span the plane.
- **D · Incorrect.** The determinant gives twice the signed triangle area.

</details>

### M07. A segment in clip coordinates joins (−3,0,0,1) to (1,0,0,3). Where does it meet the left plane x=−w in terms of t from the first endpoint?

- A. 1/2
- B. 3/4
- C. 2/3
- D. 1/3

<details>
<summary>Check answer</summary>

**Answer D**

- **A · Incorrect.** This solves x=−1 while w is changing.
- **B · Incorrect.** This solves x=0, the centre plane.
- **C · Incorrect.** This is the complementary fraction measured from the second endpoint.
- **D · Correct.** Solve −3+4t=−(1+2t), giving 6t=2.

</details>

### M08. A model maps x to 2x+1. The aligned eye is at x=3. An orthographic window spans eye x from −2 to 2 and maps to window x from 0 to 800. A vertex appears at 600. What was its local x?

- A. 1
- B. 4
- C. 1.5
- D. 2

<details>
<summary>Check answer</summary>

**Answer C**

- **A · Incorrect.** This is the eye-space x after undoing the viewport alone.
- **B · Incorrect.** This is the world x after restoring the camera offset.
- **C · Correct.** Window fraction 0.75 gives eye x=1, world x=4 and local x=(4−1)/2.
- **D · Incorrect.** Dividing world x by 2 without undoing the model translation leaves a bias.

</details>

## Answer key

| ID | ID | ID | ID | ID | ID | ID | ID |
|---|---|---|---|---|---|---|---|
| R01 **A** | R02 **B** | R03 **C** | R04 **D** | R05 **B** | R06 **A** | R07 **D** | R08 **C** |
| R09 **B** | R10 **A** | R11 **C** | R12 **D** | T01 **A** | T02 **D** | T03 **C** | T04 **B** |
| T05 **C** | T06 **A** | T07 **D** | T08 **C** | T09 **A** | T10 **A** | T11 **B** | T12 **B** |
| T13 **D** | T14 **C** | T15 **A** | T16 **C** | T17 **A** | T18 **D** | T19 **B** | T20 **B** |
| T21 **C** | T22 **C** | T23 **D** | T24 **C** | T25 **A** | T26 **C** | T27 **D** | T28 **B** |
| T29 **B** | T30 **D** | T31 **D** | T32 **B** | T33 **C** | T34 **D** | T35 **A** | T36 **A** |
| T37 **B** | T38 **A** | T39 **D** | T40 **B** | V01 **B** | V02 **D** | V03 **A** | V04 **C** |
| V05 **C** | V06 **A** | V07 **D** | V08 **B** | V09 **A** | V10 **D** | V11 **C** | V12 **B** |
| V13 **D** | V14 **C** | V15 **B** | V16 **A** | V17 **C** | V18 **B** | V19 **D** | V20 **A** |
| V21 **B** | V22 **A** | V23 **C** | V24 **D** | V25 **D** | V26 **B** | V27 **A** | V28 **C** |
| P01 **B** | P02 **B** | P03 **D** | P04 **A** | P05 **B** | P06 **C** | P07 **C** | P08 **A** |
| P09 **B** | P10 **C** | P11 **C** | P12 **D** | P13 **B** | P14 **B** | P15 **B** | P16 **D** |
| P17 **C** | P18 **C** | P19 **D** | P20 **B** | P21 **B** | P22 **C** | P23 **C** | P24 **A** |
| P25 **A** | P26 **A** | P27 **B** | P28 **D** | P29 **D** | P30 **A** | P31 **A** | P32 **D** |
| P33 **D** | P34 **A** | P35 **A** | P36 **D** | P37 **C** | P38 **D** | P39 **C** | P40 **A** |
| C01 **D** | C02 **B** | C03 **B** | C04 **D** | C05 **D** | C06 **D** | C07 **C** | C08 **D** |
| C09 **A** | C10 **B** | C11 **D** | C12 **C** | C13 **D** | C14 **D** | C15 **C** | C16 **A** |
| C17 **B** | C18 **A** | C19 **A** | C20 **A** | C21 **A** | C22 **A** | C23 **C** | C24 **C** |
| C25 **A** | C26 **D** | C27 **B** | C28 **D** | C29 **B** | C30 **B** | C31 **D** | C32 **A** |
| M01 **A** | M02 **B** | M03 **C** | M04 **D** | M05 **B** | M06 **A** | M07 **D** | M08 **C** |

## Sources

- [ShareCodePoint · CSE304 scanned end-term paper](https://www.sharecodepoint.com/2018/02/cse304-computer-graphics-and.html) — basis of R01–R12. Read the actual scan below the introductory graphic.
- [LPU-attributed CSE304 course outline on Studocu](https://www.studocu.com/in/document/lovely-professional-university/computer-graphics-and-visualization/cse304-computer-graphics-and-visualization-course-overview/164868473) — course context. The ten topics supplied for Unit IV define the scope here.
- [Carnegie Mellon · Transforms](https://15462.courses.cs.cmu.edu/spring2024content/lectures/04_transforms/04_transforms_slides.pdf) — homogeneous matrices and composition.
- [Drexel · Introduction to 3D viewing](https://www.cs.drexel.edu/~deb39/Classes/CS430/Lectures/L-12_Intro3DViewing.pdf) — viewing parameters.
- [Princeton · Graphics pipeline](https://www.cs.princeton.edu/courses/archive/spring13/cos426/lectures/16-pipeline.pdf) and [MIT OpenCourseWare · Projection drawings](https://ocw.mit.edu/ans7870/4/4.105/f12/MIT4_105F12_lec1-intro.pdf) — projection families and drawing scales.
- [Khronos · Vertex post-processing](https://wikis.khronos.org/opengl/Vertex_Post-Processing) and [Illinois CS 418 · Homogeneous clipping](https://cs418.cs.illinois.edu/website/text/clipping.html) — clip coordinates and perspective division.
- [Michigan · Line clipping](https://web.eecs.umich.edu/~sugih/courses/eecs487/lectures/05-LineClipping.pdf) and [Toronto · Polygon clipping](https://www.dgp.toronto.edu/~ah/csc418/fall_2000/notes/clip2d.html) — line and polygon methods extended to 3D half-spaces.
