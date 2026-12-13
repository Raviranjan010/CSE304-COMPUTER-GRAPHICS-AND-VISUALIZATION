# CSE304 · Computer Graphics and Visualization
## Unit 5 — Visibility and shading

**160 single-answer MCQs · 640 option explanations · 2 archived papers · 3 mixed tests**

Start with [the paper analysis](#paper-analysis), try [the ten adaptations](#adaptations), then use the [revision sheet](#revision-sheet) to review mistakes. Open each answer after committing to a choice. A [compact key](#answer-key) is available for timed practice.

| Section | Questions | Focus |
|---|---|---|
| [Past-paper adaptations](#adaptations) | 001–010 | All ten in-scope subparts located |
| [Sources and effects](#lights) | 011–035 | Light sources, attenuation, shadows and material response |
| [Visibility](#visibility) | 036–060 | Classification, backface tests and winding |
| [Depth buffer](#depth) | 061–082 | Updates, storage, precision and failure cases |
| [Scan lines](#scan) | 083–097 | Edge lists, flags and spans |
| [Area subdivision](#area) | 098–112 | Warnock cases, recursion and cost |
| [Illumination](#illum) | 113–137 | Lambert, Phong, Blinn–Phong and RGB calculations |
| [Polygon rendering](#polygon) | 138–160 | Flat, Gouraud, Phong and interpolation |

## Paper analysis

The [LPU course outline posted on Studocu](https://www.studocu.com/in/document/lovely-professional-university/computer-graphics-and-visualization/cse304-computer-graphics-and-visualization-course-overview/164868473) lists the nine topics and emphasizes comparison in CO5. Two readable third-party scans carry the CSE304 title and code. **F** and **M** refer to archive publication months, not confirmed exam dates. Each scan shows a three-hour, 70-mark written exam. Neither provides original MCQ choices or an official answer key.

| Paper and link | Compulsory short answers | Long question | Alternative |
|---|---|---|---|
| F · [7 February 2018](https://www.sharecodepoint.com/2018/02/cse304-computer-graphics-and.html) | 1(g) justify the visibility classification, 1(h) explain surface lighting, 2 marks each | 5(a) present and explain the depth-buffer algorithm, 10 marks | 5(b)(i) backface method with strengths and weaknesses, (ii) illustrate scan-line visibility, 5 each |
| M · [8 May 2018](https://www.sharecodepoint.com/2018/05/cse304-computer-graphics-and.html) | 1(g) define the Z-buffer, 1(h) distinguish natural and artificial lighting, 2 marks each | 5(a) resolve three triangles numerically with the Z-buffer, 10 marks | 5(b)(i) explain basic illumination models, (ii) demonstrate scan-line visibility, 5 each |

**What repeated?** In both scans, Q5(a) tests depth buffering and Q5(b)(ii) tests scan lines. The first paper asks for an algorithm and the second tests its application. Both place two short Unit 5 prompts at Q1(g–h). That makes 4 compulsory marks plus 10 from one Q5 route in each paper. Counting both alternatives as compulsory would inflate the total.

**How to revise.** First learn to trace a depth update and explain a scan-line overlap. Then practise classifying algorithms, testing normals and distinguishing lighting terms. Finish with Warnock and flat/Gouraud/Phong comparisons. Those last topics are explicitly within scope even though neither scan names them directly. Two papers cannot establish current weightage, repeat probabilities or a complete LPU archive. The table paraphrases the past questions. Q001–010 convert them to MCQs with new choices and examples. Q011–160 are original practice.

### Worked solution for F 5(a)

For smaller-is-nearer depth, maintain the invariant that each stored value is the minimum depth encountered at its sample. Start with a background colour and a sentinel beyond all valid depths.

```text
for each sample s:
    depth[s] = +infinity
    colour[s] = background
for each opaque triangle t:
    for each covered sample s:
        z = interpolated_depth(t, s)
        if z < depth[s]:
            depth[s] = z
            colour[s] = shaded_colour(t, s)
```

A rejected fragment changes neither buffer. Strict comparison keeps the first equal-depth winner. For P samples and F covered fragment visits the basic loop costs O(P + F) time and O(P) depth storage. It handles intersecting opaque polygons, but finite precision can produce flicker between nearly coincident faces.

### Worked solution for M 5(a)

The scan gives three triangles. Use an orthographic sample grid with integer coordinates, inclusive edges, opaque faces, draw order A → B → C and first-wins ties. The scan does not specify a near direction or an edge rule. The two tables below cover both depth directions. A hardware rasterizer using half-pixel centres or a top-left edge rule can produce different boundary samples.

| Triangle | Vertices (x,y,z) | Affine depth | Covered region |
|---|---|---|---|
| A | (2,1,3), (2,7,9), (5,4,6) | y + 2 | x ≥ 2, x − 1 ≤ y ≤ 9 − x |
| B | (3,3,6), (3,6,3), (6,3,6) | 9 − y | x ≥ 3, y ≥ 3, x + y ≤ 9 |
| C | (1,1,2), (1,6,7), (6,1,7) | x + y | x ≥ 1, y ≥ 1, x + y ≤ 7 |

Fit each plane as z = ax + by + c. For A, going from vertex 1 to 2 adds 6 to y and 6 to z, so b = 1. The third vertex also satisfies z = y + 2, giving a = 0. For B, changing x alone leaves depth fixed and increasing y by 3 drops z by 3. For C, moving 5 units along either axis increases z by 5. Test coverage before comparing the planes.

At (3,3) the candidates are A5, B6 and C6. The minimum selects A. The maximum selects B because C ties it and arrives later. Each cell gives the winning triangle and depth. A dash means background.

**Smaller z nearer**

| y / x | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| 7 | — | A9 | — | — | — | — |
| 6 | C7 | A8 | B3 | — | — | — |
| 5 | C6 | A7 | B4 | B4 | — | — |
| 4 | C5 | A6 | B5 | B5 | B5 | — |
| 3 | C4 | A5 | A5 | A5 | B6 | B6 |
| 2 | C3 | A4 | A4 | C6 | C7 | — |
| 1 | C2 | A3 | C4 | C5 | C6 | C7 |

**Larger z nearer**

| y / x | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| 7 | — | A9 | — | — | — | — |
| 6 | C7 | A8 | A8 | — | — | — |
| 5 | C6 | A7 | A7 | A7 | — | — |
| 4 | C5 | A6 | C7 | A6 | A6 | — |
| 3 | C4 | A5 | B6 | C7 | B6 | B6 |
| 2 | C3 | A4 | C5 | C6 | C7 | — |
| 1 | C2 | A3 | C4 | C5 | C6 | C7 |

## Revision sheet

| Cue | Decision rule | Common trap |
|---|---|---|
| Facing the eye | With outward N and V from surface to eye, N·V > 0 means front-facing. Zero is edge-on. | Eye-to-surface reverses the sign. Facing the camera cannot guarantee visibility. |
| Triangle normal | N = (B − A) × (C − A) | Swapping two vertices flips N. A zero cross product means a degenerate triangle. |
| Depth storage | Width × height × samples × bits per sample ÷ 8 bytes | 1 MiB = 1,048,576 bytes. Packed 24-bit depth differs from a 32-bit allocation. |
| Scan line | Sort active edge crossings by x, update polygon membership and choose nearest over each span | Depth order can change inside a span. For Ax + By + Cz + D = 0, a unit x step adds −A/C to z when C ≠ 0. |
| Warnock | Classify projected polygons as disjoint, contained, intersecting or surrounding. Resolve simple tiles and split ambiguous ones into four. | Surrounding means the polygon covers the tile. It must also win depth to fill it unconditionally. |
| Light geometry | Directional rays are parallel. Point rays diverge. A spotlight adds a cone. An extended emitter permits partial shadows. | Use the half-angle for a cone test. Doubling distance quarters ideal inverse-square irradiance at fixed incidence. |
| Surface response | Matte diffuse depends on incidence. Glossy reflection depends on view. Ambient approximates indirect fill. | A shadow blocks a direct contribution. Other lights can remain. |
| Polygon shading | Flat uses a face value, Gouraud interpolates lit vertex colours, Phong interpolates normals and lights each fragment. | Phong reflection is an equation. Phong shading specifies where lighting is evaluated. |

### Illumination calculation

Use unit N, L and V in the same coordinate space. L points toward the light and V toward the eye. In this one-sided classroom model, suppress direct terms when N·L ≤ 0. For each visible light on the lit side compute

```text
R = 2(N·L)N − L
diffuse  = kd × max(0, N·L)
specular = ks × max(0, R·V)^n
I = ka × Ia + sum over lights of [attenuation × light intensity × (diffuse + specular)]
```

For Blinn–Phong replace the specular cosine by max(0, N·H), where H is the normalized sum L + V when defined. Apply RGB products channel by channel in linear space.

**Worked check.** With ambient 0.1, light intensity 0.8, attenuation 0.5, kd = 0.6, N·L = 0.5, ks = 0.4, R·V = 0.5 and n = 2, the result is 0.1 + 0.4 × (0.3 + 0.1) = **0.26**. The ambient contribution is already supplied and is added once.

## Mixed tests

Allow 20 minutes for each 15-question set. These are selections from the bank. Award one point per correct response for self-study. For wrong answers, write down the assumption that made your choice fail.

- **Test A · Fundamentals** — 011, 013, 024, 037, 044, 049, 061, 063, 083, 088, 098, 113, 121, 138, 139
- **Test B · Calculations** — 017, 020, 051, 052, 056, 070, 074, 091, 093, 109, 119, 126, 128, 148, 151
- **Test C · Traps and applications** — 026, 032, 043, 047, 055, 065, 077, 079, 095, 105, 112, 134, 143, 155, 160

## Adaptations

### Q001

F · Q1(g) — Which pair correctly contrasts object-space and image-space visibility decisions?

- **A.** Sort by brightness vs sort by hue
- **B.** Compare geometric portions vs decide the winner at image samples
- **C.** Use perspective vs use orthographic projection
- **D.** Compare image samples vs compare geometric portions

<details>
<summary>Show answer and explanations</summary>

**Answer B · Compare geometric portions vs decide the winner at image samples**

- **A · Incorrect.** Both describe colour, which cannot establish occlusion.
- **B · Correct.** The decision domain distinguishes these approaches.
- **C · Incorrect.** Both methods can operate with either projection.
- **D · Incorrect.** This reverses the two categories.

</details>

### Q002

F · Q1(h) — A matte patch turns away from a fixed lamp while remaining visible. Why does its direct diffuse brightness fall as incidence changes from 0° to 60°?

- **A.** The projected area facing the light halves
- **B.** Its depth must double
- **C.** Its ambient term becomes zero
- **D.** Its material coefficient halves

<details>
<summary>Show answer and explanations</summary>

**Answer A · The projected area facing the light halves**

- **A · Correct.** Cosine of 60° is 0.5, so half the direct diffuse contribution remains.
- **B · Incorrect.** Rotation alone implies no such distance change.
- **C · Incorrect.** A constant ambient term ignores orientation.
- **D · Incorrect.** Rotating a rigid patch does not change its reflectance.

</details>

### Q003

F · Q5(a) — With smaller depths nearer, which loop implements opaque Z buffering on distinct depths?

- **A.** Keep the largest incoming value
- **B.** Clear to infinity and replace depth and colour together on a smaller value
- **C.** Clear to zero and accept smaller positive depths
- **D.** Clear to infinity and update only colour on a pass

<details>
<summary>Show answer and explanations</summary>

**Answer B · Clear to infinity and replace depth and colour together on a smaller value**

- **A · Incorrect.** That retains the farthest candidate in this convention.
- **B · Correct.** Each sample retains the closest candidate seen so far.
- **C · Incorrect.** No positive value can pass.
- **D · Incorrect.** The stale depth lets farther fragments overwrite nearer ones.

</details>

### Q004

F · Q5(b)(i) — What is the main benefit and limitation of culling rear faces of closed opaque meshes viewed externally?

- **A.** It eliminates precisely half of all triangles
- **B.** It makes double-sided sheets safe to view from both sides
- **C.** It removes unnecessary work but leaves some occlusion unresolved
- **D.** It resolves every overlap but requires sorting by colour

<details>
<summary>Show answer and explanations</summary>

**Answer C · It removes unnecessary work but leaves some occlusion unresolved**

- **A · Incorrect.** Triangle counts depend on mesh density and orientation.
- **B · Incorrect.** Culling may remove the side visible from behind.
- **C · Correct.** Two separate objects may still have overlapping front faces.
- **D · Incorrect.** Orientation alone cannot order front faces.

</details>

### Q005

F · Q5(b)(ii) — A scan line meets edges in order P enters, Q enters, Q leaves, P leaves. In which interval must two depths be considered?

- **A.** Between the first and second
- **B.** Beyond the fourth
- **C.** Between the third and fourth
- **D.** Between the second and third events

<details>
<summary>Show answer and explanations</summary>

**Answer D · Between the second and third events**

- **A · Incorrect.** Only P has entered.
- **B · Incorrect.** Both flags are off.
- **C · Incorrect.** Q has already left.
- **D · Correct.** Both flags are on only there.

</details>

### Q006

M · Q1(g) — Which minimum extra per-sample information lets a colour buffer reject later, more distant opaque fragments without sorting?

- **A.** Winning depth
- **B.** Total triangle count
- **C.** Winning brightness
- **D.** Normal of the last triangle

<details>
<summary>Show answer and explanations</summary>

**Answer A · Winning depth**

- **A · Correct.** Compare each candidate with the nearest depth retained.
- **B · Incorrect.** A count gives no distance ordering.
- **C · Incorrect.** A bright object can be far away.
- **D · Incorrect.** Orientation does not locate a surface along a viewing ray.

</details>

### Q007

M · Q1(h) — Which statement correctly separates a light’s origin from its geometric model?

- **A.** Ambient is another word for natural
- **B.** Every natural light is a point source
- **C.** Sunlight is natural and an electric lamp artificial, yet either can be approximated by a directional light at sufficient distance
- **D.** Every artificial light is a spotlight

<details>
<summary>Show answer and explanations</summary>

**Answer C · Sunlight is natural and an electric lamp artificial, yet either can be approximated by a directional light at sufficient distance**

- **A · Incorrect.** Ambient is a lighting approximation independent of origin.
- **B · Incorrect.** The sky covers an extended region.
- **C · Correct.** Origin concerns production, while parallel rays approximate a distant source over a small scene.
- **D · Incorrect.** A luminous panel can emit over a broad area.

</details>

### Q008

M · Q5(a) — Using the three planes derived above at (3.2, 3.6), with smaller z nearer, what survives after drawing A, B, C?

- **A.** A at 5.6
- **B.** C at 6.8
- **C.** A blend at 5.93
- **D.** B at 5.4

<details>
<summary>Show answer and explanations</summary>

**Answer D · B at 5.4**

- **A · Incorrect.** A wins only until B arrives.
- **B · Incorrect.** C is farthest by this convention.
- **C · Incorrect.** Averaging depths does not select the closest opaque surface.
- **D · Correct.** B replaces 5.6 with 5.4 and C at 6.8 fails.

</details>

### Q009

M · Q5(b)(i) — Which triple matches constant background illumination, matte response and a glossy highlight in order?

- **A.** Diffuse, ambient, specular
- **B.** Ambient, specular, diffuse
- **C.** Specular, diffuse, ambient
- **D.** Ambient, diffuse, specular

<details>
<summary>Show answer and explanations</summary>

**Answer D · Ambient, diffuse, specular**

- **A · Incorrect.** Diffuse depends on incidence, unlike constant fill.
- **B · Incorrect.** The last two swap the glossy and matte terms.
- **C · Incorrect.** A highlight varies with view and cannot serve as constant fill.
- **D · Correct.** The three terms approximate indirect fill, cosine response and a directional highlight.

</details>

### Q010

M · Q5(b)(ii) — On a shared span from x = 1 to 7, depths are P = x and Q = 8 − x. With smaller nearer, what should the scan-line algorithm do?

- **A.** Draw Q throughout
- **B.** Draw P before 4 and Q after 4, handling the tie at 4
- **C.** Draw P throughout
- **D.** Switch at 8

<details>
<summary>Show answer and explanations</summary>

**Answer B · Draw P before 4 and Q after 4, handling the tie at 4**

- **A · Incorrect.** At 1, P has depth 1 against Q at 7.
- **B · Correct.** Equating the planes gives 2x = 8 and the sign reverses there.
- **C · Incorrect.** At 7, Q has depth 1 against P at 7.
- **D · Incorrect.** That is the zero of Q, not the equality of the depths.

</details>

## Lights

### Q011

A stadium model treats sunlight as parallel rays of constant strength across the pitch. Which ideal source directly represents this assumption?

- **A.** Directional light
- **B.** Nearby point light
- **C.** Ambient term
- **D.** Finite luminous panel

<details>
<summary>Show answer and explanations</summary>

**Answer A · Directional light**

- **A · Correct.** A single direction and strength apply throughout the scene.
- **B · Incorrect.** Rays diverge from its location.
- **C · Incorrect.** It supplies no preferred direction for the rays.
- **D · Incorrect.** A point receives rays from multiple parts of the panel.

</details>

### Q012

Which simplest source describes a tiny bare bulb radiating equally in every direction from a finite position?

- **A.** Uniform ambient term
- **B.** Directional source
- **C.** Isotropic point source
- **D.** Narrow spotlight

<details>
<summary>Show answer and explanations</summary>

**Answer C · Isotropic point source**

- **A · Incorrect.** It lacks a bulb position.
- **B · Incorrect.** It supplies parallel rays from an ideal infinite distance.
- **C · Correct.** Isotropic means equal intensity in all directions, and a point has negligible extent.
- **D · Incorrect.** Its cone limits the illuminated directions.

</details>

### Q013

Which light needs a position, a beam axis and a cone cutoff to model a torch?

- **A.** Directional light
- **B.** Spotlight
- **C.** Ambient light
- **D.** Isotropic point light

<details>
<summary>Show answer and explanations</summary>

**Answer B · Spotlight**

- **A · Incorrect.** Its rays are parallel across the scene and have no cone apex.
- **B · Correct.** The axis aims the beam and the cutoff limits its spread.
- **C · Incorrect.** Its contribution has neither a beam axis nor a cutoff.
- **D · Incorrect.** It has a position but no preferred beam axis.

</details>

### Q014

In the classic homogeneous light-position convention, what does (2, 3, 4, 0) encode?

- **A.** A disabled lamp
- **B.** A light with zero power
- **C.** A light at (2, 3, 4)
- **D.** A direction

<details>
<summary>Show answer and explanations</summary>

**Answer D · A direction**

- **A · Incorrect.** The final component represents geometry, not an on/off switch.
- **B · Incorrect.** Intensity is supplied separately.
- **C · Incorrect.** That ordinary position would use a final coordinate of one.
- **D · Correct.** The final zero makes translation irrelevant to this vector.

</details>

### Q015

A source is at (4, 6, 3) and a surface point is at (1, 2, 3). Which unit vector points from the point toward the light?

- **A.** (0.8, 0.6, 0)
- **B.** (3, 4, 0)
- **C.** (0.6, 0.8, 0)
- **D.** (−0.6, −0.8, 0)

<details>
<summary>Show answer and explanations</summary>

**Answer C · (0.6, 0.8, 0)**

- **A · Incorrect.** The x and y displacements have been exchanged.
- **B · Incorrect.** This has the correct direction but length 5.
- **C · Correct.** Subtract the point from the source and divide (3, 4, 0) by its length 5.
- **D · Incorrect.** This points from the light toward the surface.

</details>

### Q016

Light rays travel in direction (0, −1, 0). Which vector should a shader use for L if L points toward the source?

- **A.** (0, 0, 0)
- **B.** (0, 1, 0)
- **C.** (1, 0, 0)
- **D.** (0, −1, 0)

<details>
<summary>Show answer and explanations</summary>

**Answer B · (0, 1, 0)**

- **A · Incorrect.** A zero vector cannot specify a direction.
- **B · Correct.** The direction toward the source reverses the travel direction.
- **C · Incorrect.** This runs perpendicular to the rays.
- **D · Incorrect.** This follows the arriving rays away from the source.

</details>

### Q017

A small patch moves from 2 m to 6 m from an isotropic point source along the same ray. Its orientation stays fixed. Under inverse-square falloff, what fraction of its original direct irradiance remains?

- **A.** 1/3
- **B.** 1/9
- **C.** 9
- **D.** 1/4

<details>
<summary>Show answer and explanations</summary>

**Answer B · 1/9**

- **A · Incorrect.** This assumes inverse-linear falloff.
- **B · Correct.** The distance triples, so the factor is (2/6)².
- **C · Incorrect.** This reverses the ratio and predicts brightening.
- **D · Incorrect.** This would follow from doubling the distance.

</details>

### Q018

A renderer uses attenuation 1/(1 + 0.2d + 0.05d²). What is the factor at d = 4?

- **A.** 5/9
- **B.** 1/2
- **C.** 13/5
- **D.** 5/13

<details>
<summary>Show answer and explanations</summary>

**Answer D · 5/13**

- **A · Incorrect.** This omits one of the two 0.8 terms.
- **B · Incorrect.** This uses d instead of d² in the final term.
- **C · Incorrect.** This is the denominator before taking its reciprocal.
- **D · Correct.** The denominator is 1 + 0.8 + 0.8 = 2.6, giving 1/2.6.

</details>

### Q019

For attenuation 1/(a + bd + cd²), which coefficients give a factor of exactly one at every positive distance?

- **A.** (0, 0, 0)
- **B.** (0, 1, 0)
- **C.** (1, 0, 0)
- **D.** (0, 0, 1)

<details>
<summary>Show answer and explanations</summary>

**Answer C · (1, 0, 0)**

- **A · Incorrect.** Division by zero is undefined.
- **B · Incorrect.** The result changes as 1/d.
- **C · Correct.** The denominator is always one.
- **D · Incorrect.** The result changes as 1/d².

</details>

### Q020

A hard spotlight has a full cone opening of 50°. Which point lies inside the cone, measured by angular offset from the beam axis?

- **A.** 60°
- **B.** 20°
- **C.** 45°
- **D.** 30°

<details>
<summary>Show answer and explanations</summary>

**Answer B · 20°**

- **A · Incorrect.** This exceeds even the full opening.
- **B · Correct.** The half-angle is 25°, and 20° falls within it.
- **C · Incorrect.** Comparing 45° to the full opening incorrectly admits this point.
- **D · Incorrect.** This exceeds the half-angle by 5°.

</details>

### Q021

For a spotlight, D is the unit outward axis and U points from the lamp to the sample with unit length. The cutoff half-angle is 30°. Which test includes the cone boundary?

- **A.** D·U ≤ cos(30°)
- **B.** D·U ≥ cos(30°)
- **C.** D·U ≥ sin(30°)
- **D.** D·U ≥ 30

<details>
<summary>Show answer and explanations</summary>

**Answer B · D·U ≥ cos(30°)**

- **A · Incorrect.** This includes points farther from the axis while excluding the beam centre.
- **B · Correct.** Cosine decreases as the angular offset grows from 0° to 180°.
- **C · Incorrect.** The threshold 0.5 admits offsets up to 60°.
- **D · Incorrect.** A unit-vector dot product cannot reach 30.

</details>

### Q022

A soft spotlight ramps linearly in cosine space from zero at 0.80 to full strength at 0.96. What is its weight at 0.84?

- **A.** 0.75
- **B.** 0.25
- **C.** 1
- **D.** 0.84

<details>
<summary>Show answer and explanations</summary>

**Answer B · 0.25**

- **A · Incorrect.** This measures the remaining fraction to the inner edge.
- **B · Correct.** The sample lies 0.04 through an interval of width 0.16.
- **C · Incorrect.** Full strength begins at 0.96.
- **D · Incorrect.** This is the input cosine before remapping.

</details>

### Q023

Which source most directly models an illuminated rectangular ceiling panel whose physical extent affects shadows?

- **A.** Single ideal directional light
- **B.** Constant ambient term
- **C.** Single point light
- **D.** Rectangular area light

<details>
<summary>Show answer and explanations</summary>

**Answer D · Rectangular area light**

- **A · Incorrect.** It gives all rays the same direction and has no angular spread.
- **B · Incorrect.** It contains no panel geometry for shadow tests.
- **C · Incorrect.** It collapses the whole panel to one position.
- **D · Correct.** Different positions on the rectangle emit light toward the receiver.

</details>

### Q024

An opaque object hides only part of a luminous disk from a receiving point. What is the resulting partial-shadow region called?

- **A.** Specular highlight
- **B.** Umbra
- **C.** Penumbra
- **D.** Silhouette

<details>
<summary>Show answer and explanations</summary>

**Answer C · Penumbra**

- **A · Incorrect.** A highlight describes directional reflection from the material.
- **B · Incorrect.** Here the entire disk would be hidden.
- **C · Correct.** The receiver still sees part of the disk.
- **D · Incorrect.** A silhouette is the projected outline of an object.

</details>

### Q025

With blocker and receiver fixed, a disk emitter grows in radius at the same distance. What generally happens to a cast shadow edge?

- **A.** Only the shadow colour can change
- **B.** The blocker becomes transparent
- **C.** The edge becomes perfectly sharp
- **D.** The partial-shadow band widens

<details>
<summary>Show answer and explanations</summary>

**Answer D · The partial-shadow band widens**

- **A · Incorrect.** Emitter size changes the geometry of visibility.
- **B · Incorrect.** The material of the blocker remains unchanged.
- **C · Incorrect.** Sharp geometric edges are characteristic of a point emitter.
- **D · Correct.** The larger angular extent allows partial visibility over a wider region.

</details>

### Q026

Why can a single shadow ray to the centre of an area light give the wrong direct illumination?

- **A.** Visibility can vary across the emitter
- **B.** Every point on an area light is always equally visible
- **C.** A shadow ray measures only the viewer direction
- **D.** Area lights cannot be occluded

<details>
<summary>Show answer and explanations</summary>

**Answer A · Visibility can vary across the emitter**

- **A · Correct.** The centre may be blocked while the rim remains visible.
- **B · Incorrect.** An occluder can cover only a portion of the source.
- **C · Incorrect.** It tests a path from the receiver toward a light sample.
- **D · Incorrect.** Opaque geometry can obstruct rays from any part of the emitter.

</details>

### Q027

A camera sees a patch, but a wall blocks its path to the only point lamp. In a shadow-aware local model with positive ambient contribution, what remains at the non-emissive patch?

- **A.** Exactly black
- **B.** Direct specular only
- **C.** Direct diffuse only
- **D.** Ambient contribution only

<details>
<summary>Show answer and explanations</summary>

**Answer D · Ambient contribution only**

- **A · Incorrect.** The problem specifies a positive ambient contribution.
- **B · Incorrect.** The highlight also requires a clear light path.
- **C · Incorrect.** Diffuse reflection still requires incoming light from the lamp.
- **D · Correct.** The wall removes the direct diffuse and specular contributions from this lamp.

</details>

### Q028

Which effect best describes a bright red wall giving a nearby white floor a reddish tint under white light, with no red lamp?

- **A.** Indirect diffuse reflection
- **B.** Distance attenuation alone
- **C.** Backface culling
- **D.** Pure white constant ambient light on the white floor

<details>
<summary>Show answer and explanations</summary>

**Answer A · Indirect diffuse reflection**

- **A · Correct.** Light reflected by the wall carries its colour to the floor.
- **B · Incorrect.** A common scalar falloff reduces all channels proportionally.
- **C · Incorrect.** Culling decides which faces to discard.
- **D · Incorrect.** This supplies no red preference or wall-dependent colour.

</details>

### Q029

In a local shader with no light transport between objects, a sign has a nonzero emission term and all lamps are off. What should happen?

- **A.** The sign can remain visible while nearby objects stay dark
- **B.** The sign automatically lights every object equally
- **C.** The sign must turn black
- **D.** Only a mirror-like highlight can keep it visible

<details>
<summary>Show answer and explanations</summary>

**Answer A · The sign can remain visible while nearby objects stay dark**

- **A · Correct.** Emission adds to the sign’s own colour without propagating to neighbours.
- **B · Incorrect.** This shader lacks a mechanism for transferring emitted light.
- **C · Incorrect.** Emission does not require external incident light.
- **D · Incorrect.** A direct highlight requires incident light, whereas emission supplies its own colour.

</details>

### Q030

A matte surface has linear RGB diffuse reflectance (0.8, 0.4, 0.2). Incident RGB is (0.5, 1, 0). With all other factors equal to one, what is the reflected RGB?

- **A.** (1.3, 1.4, 0.2)
- **B.** (0.8, 0.4, 0.2)
- **C.** (0.4, 0.4, 0)
- **D.** (0.5, 1, 0)

<details>
<summary>Show answer and explanations</summary>

**Answer C · (0.4, 0.4, 0)**

- **A · Incorrect.** This adds the source and surface colours.
- **B · Incorrect.** This assumes white illumination in every channel.
- **C · Correct.** Multiply corresponding channels, giving 0.8×0.5, 0.4×1 and 0.2×0.
- **D · Incorrect.** This assumes a perfectly white reflector.

</details>

### Q031

An ideal purely red diffuse patch is lit only by pure blue light. Under component-wise RGB reflection, how does it appear?

- **A.** Black
- **B.** Red
- **C.** Magenta
- **D.** Blue

<details>
<summary>Show answer and explanations</summary>

**Answer A · Black**

- **A · Correct.** The source and reflectance have no nonzero channel in common.
- **B · Incorrect.** There is no incident red light to reflect.
- **C · Incorrect.** Adding red and blue light would give magenta, but the patch is a reflector.
- **D · Incorrect.** The ideal patch absorbs the blue component.

</details>

### Q032

Why can a glossy red plastic sphere display a white highlight under a white lamp in a basic lighting model?

- **A.** The sphere must emit white light
- **B.** A depth comparison creates the white spot
- **C.** A red diffuse term alone generates white at normal incidence
- **D.** A neutral specular coefficient can be independent of red diffuse reflectance

<details>
<summary>Show answer and explanations</summary>

**Answer D · A neutral specular coefficient can be independent of red diffuse reflectance**

- **A · Incorrect.** Reflected lamp light can produce the highlight without emission.
- **B · Incorrect.** Depth comparisons select visible fragments without computing their reflection.
- **C · Incorrect.** Changing incidence scales red without creating green or blue.
- **D · Correct.** The specular term can preserve the lamp’s colour while the diffuse term is red.

</details>

### Q033

A camera moves while a light and a matte patch stay fixed. The same point remains visible. Which quantity stays constant in ideal Lambertian reflection?

- **A.** Diffuse outgoing radiance at that point
- **B.** Projected area for every camera position
- **C.** The angle between the normal and view vector for every move
- **D.** Direction from the point to the camera for every possible move

<details>
<summary>Show answer and explanations</summary>

**Answer A · Diffuse outgoing radiance at that point**

- **A · Correct.** Lambertian radiance is independent of the outgoing viewing direction.
- **B · Incorrect.** Distance and viewing angle can alter apparent area.
- **C · Incorrect.** Moving around the patch can change the viewing angle.
- **D · Incorrect.** A lateral camera movement changes this direction.

</details>

### Q034

An artist wants a clear reflection of a neighbouring building in a mirror. Why is a local specular highlight alone insufficient?

- **A.** A stronger uniform ambient term reconstructs the building
- **B.** The shininess exponent alone contains the building image
- **C.** The shader must obtain colour information from the reflected scene
- **D.** Increasing depth precision supplies the building’s reflected colours

<details>
<summary>Show answer and explanations</summary>

**Answer C · The shader must obtain colour information from the reflected scene**

- **A · Incorrect.** A constant term cannot reproduce spatial image detail.
- **B · Incorrect.** The exponent controls highlight spread without encoding scene colours.
- **C · Correct.** A reflected ray or an appropriate scene texture can provide that information.
- **D · Incorrect.** Depth values do not store the colours seen along reflected directions.

</details>

### Q035

Two visible lamps contribute linear RGB (0.6, 0.1, 0.3) and (0.7, 0.2, 0.1) at a point. What is their additive total before clamping or tone mapping?

- **A.** (1.3, 0.3, 0.4)
- **B.** (0.42, 0.02, 0.03)
- **C.** (1, 0.3, 0.4)
- **D.** (0.65, 0.15, 0.2)

<details>
<summary>Show answer and explanations</summary>

**Answer A · (1.3, 0.3, 0.4)**

- **A · Correct.** Add each channel separately. Linear values may exceed one before display processing.
- **B · Incorrect.** This multiplies the two independent contributions.
- **C · Incorrect.** This prematurely clamps red to one.
- **D · Incorrect.** This averages the contributions and loses half the sum.

</details>

## Visibility

### Q036

What must a visible-surface algorithm determine for an opaque scene at one camera sample?

- **A.** Which surface is hit first along the viewing ray within the view volume
- **B.** Which polygon has the greatest area
- **C.** Which surface receives the most light
- **D.** Which vertex is nearest the eye

<details>
<summary>Show answer and explanations</summary>

**Answer A · Which surface is hit first along the viewing ray within the view volume**

- **A · Correct.** An opaque first hit hides all farther hits on that ray.
- **B · Incorrect.** A small near polygon can cover part of a large far one.
- **C · Incorrect.** Brightness does not determine depth order.
- **D · Incorrect.** The ray can hit the middle of a face without hitting any vertex.

</details>

### Q037

Which distinction defines the usual object-space versus image-space classification?

- **A.** Whether visibility decisions concern geometric pieces or image samples and regions
- **B.** Whether the program runs on a CPU or GPU
- **C.** Whether the objects are static or moving
- **D.** Whether projection is perspective or parallel

<details>
<summary>Show answer and explanations</summary>

**Answer A · Whether visibility decisions concern geometric pieces or image samples and regions**

- **A · Correct.** The classification follows the domain in which visibility is resolved.
- **B · Incorrect.** Either processor can implement geometric or sample-based tests.
- **C · Incorrect.** Motion affects opportunities to reuse results, not the domain of the decision.
- **D · Incorrect.** Both projections allow both kinds of tests.

</details>

### Q038

A program intersects polygon planes and cuts away hidden portions before rasterization. What kind of decision is this?

- **A.** Vertex shading
- **B.** Object-space visibility
- **C.** Image-space depth testing
- **D.** Image-space area subdivision

<details>
<summary>Show answer and explanations</summary>

**Answer B · Object-space visibility**

- **A · Incorrect.** Vertex shading computes vertex attributes and does not itself extract visible pieces.
- **B · Correct.** It works directly on geometric portions before pixels exist.
- **C · Incorrect.** A depth test compares values at specific samples.
- **D · Incorrect.** That subdivides the projected viewing rectangle, whereas the program cuts polygons.

</details>

### Q039

Which pair consists of two classical image-space visibility methods?

- **A.** Polygon-plane splitting and normal-based backface detection
- **B.** Normal-based backface detection and depth buffering
- **C.** Depth buffer and Warnock subdivision
- **D.** Gouraud and Phong shading

<details>
<summary>Show answer and explanations</summary>

**Answer C · Depth buffer and Warnock subdivision**

- **A · Incorrect.** Both operate directly on geometry in these formulations.
- **B · Incorrect.** The first uses face geometry, making this a mixed pair.
- **C · Correct.** One resolves samples and the other recursively resolves screen regions.
- **D · Incorrect.** These specify how shading varies across a polygon.

</details>

### Q040

A naive object-space routine checks every unordered pair of 40 distinct faces exactly once. How many checks occur?

- **A.** 1,600
- **B.** 780
- **C.** 1,560
- **D.** 820

<details>
<summary>Show answer and explanations</summary>

**Answer B · 780**

- **A · Incorrect.** This counts ordered pairs and even includes each face with itself.
- **B · Correct.** Each face has 39 partners and dividing 40 × 39 by 2 removes double counting.
- **C · Incorrect.** This counts both orders of every pair.
- **D · Incorrect.** This counts the 780 distinct pairs plus 40 self-comparisons.

</details>

### Q041

A renderer doubles both viewport dimensions at fixed scene geometry and camera. What necessarily quadruples at one sample per pixel?

- **A.** Number of unordered face pairs
- **B.** Number of screen sample positions
- **C.** Number of geometric faces
- **D.** Total rendering time

<details>
<summary>Show answer and explanations</summary>

**Answer B · Number of screen sample positions**

- **A · Incorrect.** The pair count depends on the face count, which is fixed.
- **B · Correct.** The product of width and height becomes 2W × 2H.
- **C · Incorrect.** Changing the viewport leaves the supplied mesh unchanged.
- **D · Incorrect.** Some costs stay fixed, so total time need not follow pixel count exactly.

</details>

### Q042

Which situation illustrates spatial coherence in visibility?

- **A.** Every polygon has equal reflectance
- **B.** Adjacent screen samples often see the same polygon
- **C.** The same model is stored in two files
- **D.** A surface remains visible in consecutive frames

<details>
<summary>Show answer and explanations</summary>

**Answer B · Adjacent screen samples often see the same polygon**

- **A · Incorrect.** Equal materials do not establish which samples share geometry.
- **B · Correct.** Neighbouring positions frequently share a visible surface, permitting reuse with checks.
- **C · Incorrect.** Duplicate storage conveys no visibility relationship.
- **D · Incorrect.** This is temporal coherence across time.

</details>

### Q043

Why can one fixed drawing order fail even for three opaque polygons with no depth ties?

- **A.** A covers B, B covers C and C covers A in three different overlaps
- **B.** All three projections are disjoint
- **C.** The polygons use different colours
- **D.** The polygons lie in three distinct constant-depth planes parallel to the image plane

<details>
<summary>Show answer and explanations</summary>

**Answer A · A covers B, B covers C and C covers A in three different overlaps**

- **A · Correct.** The required order is cyclic, so whole polygons cannot satisfy it without splitting or local tests.
- **B · Incorrect.** With no shared samples, drawing order has no effect.
- **C · Incorrect.** A valid depth order can exist regardless of colour.
- **D · Incorrect.** These planes admit a consistent far-to-near order.

</details>

### Q044

Which operation removes a triangle lying entirely outside the camera frustum even if its normal faces the eye?

- **A.** Specular evaluation
- **B.** A test for occlusion by another triangle
- **C.** View-frustum rejection
- **D.** Backface culling

<details>
<summary>Show answer and explanations</summary>

**Answer C · View-frustum rejection**

- **A · Incorrect.** This determines highlights on a lit surface.
- **B · Incorrect.** No foreground blocker is required to reject geometry outside the view.
- **C · Correct.** The triangle fails the spatial bounds of the camera view.
- **D · Incorrect.** Its orientation passes a front-face test.

</details>

### Q045

Under what conditions can backface removal alone resolve self-visibility for face interiors, ignoring silhouette ties?

- **A.** One closed, convex, opaque polyhedron viewed from outside with consistent outward normals
- **B.** One deeply concave solid
- **C.** Two convex solids overlapping in projection
- **D.** An open two-sided sheet

<details>
<summary>Show answer and explanations</summary>

**Answer A · One closed, convex, opaque polyhedron viewed from outside with consistent outward normals**

- **A · Correct.** A crossing ray enters the convex solid once and exits once, so the front face is the entry surface.
- **B · Incorrect.** A ray may enter it more than once, leaving several front-facing candidates.
- **C · Incorrect.** A front face on one solid may hide a front face on the other.
- **D · Incorrect.** Its reverse side may be intended to remain visible.

</details>

### Q046

A front-facing triangle passes culling but contributes no samples because a wall lies in front. What does this show?

- **A.** Facing is only a candidate test in a general scene
- **B.** Backface culling sorts all surviving triangles
- **C.** The triangle must have its normal reversed
- **D.** The wall must be transparent

<details>
<summary>Show answer and explanations</summary>

**Answer A · Facing is only a candidate test in a general scene**

- **A · Correct.** Another surface can win every depth comparison.
- **B · Incorrect.** Orientation gives no pairwise ordering among survivors.
- **C · Incorrect.** Correctly oriented faces can still be hidden.
- **D · Incorrect.** An opaque wall directly explains complete occlusion.

</details>

### Q047

A thin flag should show a printed pattern from either side. What is the simplest suitable culling policy for its single sheet?

- **A.** Raise the ambient light level
- **B.** Always cull front faces
- **C.** Always cull back faces
- **D.** Disable face culling for the flag and shade both sides appropriately

<details>
<summary>Show answer and explanations</summary>

**Answer D · Disable face culling for the flag and shade both sides appropriately**

- **A · Incorrect.** Lighting cannot restore a discarded primitive.
- **B · Incorrect.** The opposite side now disappears.
- **C · Incorrect.** The flag disappears from its reverse side.
- **D · Correct.** The single sheet must survive from either direction.

</details>

### Q048

A mesh contains 600 triangles. Can the exact count removed by backface culling be inferred from that alone?

- **A.** Yes, zero if the material is bright
- **B.** Yes, precisely 599
- **C.** Yes, precisely 300
- **D.** No, the count depends on orientations and the view

<details>
<summary>Show answer and explanations</summary>

**Answer D · No, the count depends on orientations and the view**

- **A · Incorrect.** Material brightness does not determine face orientation.
- **B · Incorrect.** Several faces may simultaneously point toward the viewer.
- **C · Incorrect.** About half is a rough expectation for some meshes, not an invariant.
- **D · Correct.** A mesh can concentrate many small triangles on one side.

</details>

### Q049

For outward normal N and V pointing from a face point to the eye, which condition means strictly front-facing?

- **A.** N·V > 0
- **B.** N·V < 0
- **C.** N·V = 0
- **D.** N·V = 1 only

<details>
<summary>Show answer and explanations</summary>

**Answer A · N·V > 0**

- **A · Correct.** The eye lies in the outward half-space, forming an acute angle with N.
- **B · Incorrect.** That puts the eye in the inward half-space.
- **C · Incorrect.** The viewing direction is tangent to the plane.
- **D · Incorrect.** Many acute angles produce positive values other than 1.

</details>

### Q050

A textbook uses D from the eye to the face, whereas your notes use V from the face to the eye. With outward normal N, which test selects a strict back face?

- **A.** N·D and N·V are both positive
- **B.** N·D < 0
- **C.** N·D = 0
- **D.** N·D > 0

<details>
<summary>Show answer and explanations</summary>

**Answer D · N·D > 0**

- **A · Incorrect.** Opposite vectors give opposite signs for a nonzero dot product.
- **B · Incorrect.** This is front-facing under the stated eye-to-face convention.
- **C · Incorrect.** This is the edge-on boundary.
- **D · Correct.** Since D = −V, the usual back-face result N·V < 0 changes sign.

</details>

### Q051

For N = (2, −1, 3) outward and V = (1, 4, −2) toward the eye, what is the facing test result?

- **A.** 0, edge-on
- **B.** 4, front-facing
- **C.** −8, back-facing
- **D.** −8, front-facing

<details>
<summary>Show answer and explanations</summary>

**Answer C · −8, back-facing**

- **A · Incorrect.** The three terms do not cancel.
- **B · Incorrect.** This changes the final product from −6 to +6.
- **C · Correct.** The sum is 2 − 4 − 6 = −8, so the eye is on the inward side.
- **D · Incorrect.** The arithmetic is right but V points toward the eye, so a negative result means back.

</details>

### Q052

The eye is E = (5, 1, 2), a face point is P = (2, 2, 4), and outward N = (1, −2, 1). What is N·(E − P)?

- **A.** −3
- **B.** 3
- **C.** 5
- **D.** 2

<details>
<summary>Show answer and explanations</summary>

**Answer B · 3**

- **A · Incorrect.** This uses P − E, reversing the direction.
- **B · Correct.** E − P = (3, −1, −2), giving 3 + 2 − 2 = 3.
- **C · Incorrect.** This is N·E and ignores the face position.
- **D · Incorrect.** This is N·P alone, which supplies only the offset.

</details>

### Q053

For a face on 2x − y + 3z − 7 = 0 with outward normal (2, −1, 3), where is the eye (2, 1, 2)?

- **A.** On the back side, expression −2
- **B.** On the front side, signed plane expression +2
- **C.** On the plane, expression 0
- **D.** On the front side, expression +9

<details>
<summary>Show answer and explanations</summary>

**Answer B · On the front side, signed plane expression +2**

- **A · Incorrect.** This reverses the specified plane orientation.
- **B · Correct.** Substitution gives 4 − 1 + 6 − 7 = 2.
- **C · Incorrect.** The eye coordinates do not satisfy the plane equation.
- **D · Incorrect.** This omits the constant offset −7.

</details>

### Q054

An orthographic camera looks along (0, 0, −1). For outward normal (A, B, C) in camera coordinates, which condition marks a strict back face?

- **A.** C < 0
- **B.** C > 0
- **C.** A + B < 0
- **D.** C = 0

<details>
<summary>Show answer and explanations</summary>

**Answer A · C < 0**

- **A · Correct.** The direction toward the eye is +z, whose dot product with the normal is C.
- **B · Incorrect.** The normal then has a component toward the eye.
- **C · Incorrect.** The x and y terms vanish against the axial viewing direction.
- **D · Incorrect.** The face is edge-on to the parallel rays.

</details>

### Q055

Why can testing only the camera-space z component of a face normal fail under perspective projection?

- **A.** The direction from a face point to the eye can have nonzero x and y components
- **B.** Perspective makes all face normals zero
- **C.** All perspective viewing rays are parallel
- **D.** The material colour determines the view direction

<details>
<summary>Show answer and explanations</summary>

**Answer A · The direction from a face point to the eye can have nonzero x and y components**

- **A · Correct.** Those components can change the sign of the full dot product.
- **B · Incorrect.** Projection does not erase the original geometric normals.
- **C · Incorrect.** They meet at the eye and vary across the image.
- **D · Incorrect.** The camera and surface position determine the direction.

</details>

### Q056

Given A = (1, 1, 0), B = (4, 1, 0) and C = (1, 3, 0), what is the unnormalized normal (B − A) × (C − A)?

- **A.** (0, 0, −6)
- **B.** (0, 0, 6)
- **C.** (3, 2, 0)
- **D.** (0, 0, 1)

<details>
<summary>Show answer and explanations</summary>

**Answer B · (0, 0, 6)**

- **A · Incorrect.** This reverses the edge order.
- **B · Correct.** The edges (3, 0, 0) and (0, 2, 0) produce +6 along z by the right-hand rule.
- **C · Incorrect.** This adds the two edges instead of taking their cross product.
- **D · Incorrect.** This is the unit normal after normalization.

</details>

### Q057

What happens to the oriented normal of a nondegenerate triangle when its second and third vertices are exchanged?

- **A.** It reverses direction and keeps its magnitude
- **B.** It becomes zero
- **C.** It doubles in length
- **D.** It stays identical

<details>
<summary>Show answer and explanations</summary>

**Answer A · It reverses direction and keeps its magnitude**

- **A · Correct.** Exchanging the operands of a cross product negates the result.
- **B · Incorrect.** Swapping vertices does not make the points collinear.
- **C · Incorrect.** The triangle area is unchanged, so the cross-product magnitude is unchanged.
- **D · Incorrect.** A cyclic permutation preserves orientation, but a single swap reverses it.

</details>

### Q058

In screen coordinates with y upward, counterclockwise is defined as front. For A = (1, 1), B = (1, 4), C = (3, 1), what is the signed double area and facing?

- **A.** −6, back-facing
- **B.** −3, back-facing
- **C.** −6, front-facing
- **D.** +6, front-facing

<details>
<summary>Show answer and explanations</summary>

**Answer A · −6, back-facing**

- **A · Correct.** The determinant is 0 × 0 − 3 × 2 = −6, indicating clockwise order.
- **B · Incorrect.** That is the signed area, whereas the question asks for twice the area.
- **C · Incorrect.** A negative determinant is clockwise with the stated axes.
- **D · Incorrect.** This reverses the determinant order.

</details>

### Q059

What can safely be skipped when testing only the sign of N·V for nonzero vectors in the same coordinate system, assuming exact arithmetic?

- **A.** Using a common coordinate system
- **B.** Keeping the normals consistently oriented
- **C.** Normalizing the vectors
- **D.** Checking which way V points

<details>
<summary>Show answer and explanations</summary>

**Answer C · Normalizing the vectors**

- **A · Incorrect.** Unrelated coordinate axes can make component products meaningless.
- **B · Incorrect.** An inward normal exchanges front and back.
- **C · Correct.** Dividing by positive lengths preserves the sign.
- **D · Incorrect.** Reversing V reverses every nonzero sign.

</details>

### Q060

A triangle has vertices (0, 0, 0), (1, 2, 3) and (2, 4, 6). How should a cross-product facing test interpret its zero normal?

- **A.** Strict front face
- **B.** Valid face viewed edge-on
- **C.** Strict back face
- **D.** Degenerate triangle with no unique face normal

<details>
<summary>Show answer and explanations</summary>

**Answer D · Degenerate triangle with no unique face normal**

- **A · Incorrect.** A zero vector cannot establish an outward direction.
- **B · Incorrect.** A valid edge-on face has a nonzero normal perpendicular to the view.
- **C · Incorrect.** The zero cross product gives no evidence of a negative facing sign.
- **D · Correct.** One edge is twice the other, so the area vanishes before the view is considered.

</details>

## Depth

### Q061

In a single-sample renderer with opaque surfaces, what does a populated Z-buffer entry represent after all depth writes finish under a nearest-wins test?

- **A.** The RGB of the nearest fragment
- **B.** The average depth of all fragments
- **C.** The depth of the nearest accepted fragment at that pixel
- **D.** The number of surfaces covering that pixel

<details>
<summary>Show answer and explanations</summary>

**Answer C · The depth of the nearest accepted fragment at that pixel**

- **A · Incorrect.** RGB belongs to the color buffer.
- **B · Incorrect.** A mean can fall in empty space between two surfaces.
- **C · Correct.** The winner keeps the depth against which later fragments compete.
- **D · Incorrect.** A depth comparison selects a value without counting layers.

</details>

### Q062

Depth ranges from 0 at the near plane to 1 at the far plane. With a strict LESS test, which clear value admits every depth in [0, 1)?

- **A.** 0
- **B.** −1
- **C.** 1
- **D.** 0.5

<details>
<summary>Show answer and explanations</summary>

**Answer C · 1**

- **A · Incorrect.** No nonnegative depth can be strictly smaller than zero.
- **B · Incorrect.** All incoming depths exceed this value, so none pass.
- **C · Correct.** Every permitted incoming value is smaller than 1.
- **D · Incorrect.** Depths of 0.5 and above would fail on an empty pixel.

</details>

### Q063

At a pixel cleared to 1, red at 0.72, green at 0.29 and blue at 0.51 arrive in that order. With LESS and normal opaque writes, what remains?

- **A.** Blue at 0.51
- **B.** Green at 0.29
- **C.** Background at 1
- **D.** Red at 0.72

<details>
<summary>Show answer and explanations</summary>

**Answer B · Green at 0.29**

- **A · Incorrect.** Blue arrives last but fails the comparison with 0.29.
- **B · Correct.** Red and green successively pass. Blue is farther than green.
- **C · Incorrect.** The first fragment already passes against 1.
- **D · Incorrect.** Green replaces red because 0.29 is smaller.

</details>

### Q064

A textbook assigns larger z to nearer points. A stored z of 12 competes with 4, 17 and 9 under a strict nearest-wins rule. Which value survives?

- **A.** 4
- **B.** 9
- **C.** 12
- **D.** 17

<details>
<summary>Show answer and explanations</summary>

**Answer D · 17**

- **A · Incorrect.** Taking the minimum reverses this question’s convention.
- **B · Incorrect.** The final candidate must still beat 17.
- **C · Incorrect.** The initial value loses when 17 arrives.
- **D · Correct.** Only 17 exceeds the initial 12, and 9 cannot displace it.

</details>

### Q065

Red and then blue have identical stored-precision depth 0.4 at an initially empty pixel cleared to 1. With opaque writes, what colors result under LESS and LEQUAL respectively?

- **A.** Red, blue
- **B.** Red, red
- **C.** Blue, blue
- **D.** Blue, red

<details>
<summary>Show answer and explanations</summary>

**Answer A · Red, blue**

- **A · Correct.** LESS rejects the equal newcomer. LEQUAL accepts it.
- **B · Incorrect.** The second comparison succeeds with LEQUAL.
- **C · Incorrect.** Blue cannot pass strict LESS on a tie.
- **D · Incorrect.** This reverses the two equality policies.

</details>

### Q066

An opaque fragment fails the depth test. With ordinary color and depth writes and no other effects, what changes at the sample?

- **A.** Both depth and color
- **B.** Only color
- **C.** Only depth
- **D.** Neither depth nor color

<details>
<summary>Show answer and explanations</summary>

**Answer D · Neither depth nor color**

- **A · Incorrect.** That is the usual update for a passing fragment.
- **B · Incorrect.** This would make a hidden surface visible.
- **C · Incorrect.** This would corrupt the depth associated with the visible surface.
- **D · Correct.** Rejection preserves the existing winner and its color.

</details>

### Q067

Depth is cleared to 1 and depth writes are disabled. LESS testing and opaque color writes remain enabled. Red at 0.25 precedes blue at 0.75. What is the final color and stored depth?

- **A.** Red and 0.25
- **B.** Red and 1
- **C.** Blue and 0.75
- **D.** Blue and 1

<details>
<summary>Show answer and explanations</summary>

**Answer D · Blue and 1**

- **A · Incorrect.** This assumes red wrote its own depth.
- **B · Incorrect.** The unchanged 1 also admits blue.
- **C · Incorrect.** Blue passes but has no permission to write depth.
- **D · Correct.** Both compare against 1, so blue overwrites red while the clear depth persists.

</details>

### Q068

When is the final color independent of polygon submission order for ordinary Z-buffer rendering with LESS, depth writes and a clear value of 1?

- **A.** Different colors tied at the nearest depth
- **B.** Ordinary alpha blending with multiple translucent layers
- **C.** Opaque fragments with distinct depths below 1 and fixed colors
- **D.** Depth writes disabled for all visible candidates

<details>
<summary>Show answer and explanations</summary>

**Answer C · Opaque fragments with distinct depths below 1 and fixed colors**

- **A · Incorrect.** The first of the tied fragments wins under LESS.
- **B · Incorrect.** Each blend can depend on the color already accumulated.
- **C · Correct.** Repeated minimum selection leaves a unique winner regardless of order.
- **D · Incorrect.** Passing fragments can overwrite color without recording a nearer depth.

</details>

### Q069

Two opaque triangles intersect. A is closer on the left and B is closer on the right. Why can a Z-buffer display both correctly at distinct-depth samples?

- **A.** The triangle with the nearer centroid wins everywhere
- **B.** The algorithm must split both triangles at the intersection first
- **C.** The triangle with greater projected area always wins
- **D.** Each sample has its own comparison

<details>
<summary>Show answer and explanations</summary>

**Answer D · Each sample has its own comparison**

- **A · Incorrect.** A single centroid cannot represent the depth reversal.
- **B · Incorrect.** Sample comparisons work directly on unsplit triangles.
- **C · Incorrect.** Area says nothing about which surface is closer at a sample.
- **D · Correct.** The winning triangle can change across the overlap.

</details>

### Q070

What is the exact size in bytes of a tightly packed 800 × 600 depth-only buffer at 24 bits per pixel with one sample?

- **A.** 480,000
- **B.** 11,520,000
- **C.** 1,440,000
- **D.** 1,920,000

<details>
<summary>Show answer and explanations</summary>

**Answer C · 1,440,000**

- **A · Incorrect.** This assumes one byte per pixel.
- **B · Incorrect.** This is the bit count before division by eight.
- **C · Correct.** 480,000 pixels times 3 bytes gives 1,440,000 bytes.
- **D · Incorrect.** This assumes 32 bits per pixel including padding.

</details>

### Q071

A 1024 × 1024 image stores 32 bits of color and 16 bits of depth per pixel. With one sample and no padding, how many MiB are required together?

- **A.** 48 MiB
- **B.** 2 MiB
- **C.** 4 MiB
- **D.** 6 MiB

<details>
<summary>Show answer and explanations</summary>

**Answer D · 6 MiB**

- **A · Incorrect.** 48 is the bits per pixel, so the total is 48 Mib in bits.
- **B · Incorrect.** This counts only the two depth bytes per pixel.
- **C · Incorrect.** This counts only the four color bytes per pixel.
- **D · Correct.** Each pixel uses 6 bytes and the image has 2²⁰ pixels.

</details>

### Q072

Both width and height double and depth samples per pixel rise from one to four. How does uncompressed depth storage change at fixed bits per sample?

- **A.** 16 times
- **B.** 4 times
- **C.** 2 times
- **D.** 8 times

<details>
<summary>Show answer and explanations</summary>

**Answer A · 16 times**

- **A · Correct.** Four times as many pixels each require four times as many samples.
- **B · Incorrect.** This accounts for just one of the two fourfold factors.
- **C · Incorrect.** Pixel count scales with the product of both dimensions.
- **D · Incorrect.** This doubles only one dimension before counting samples.

</details>

### Q073

For a 12-bit unsigned integer depth field, which pair gives the number of codes and the largest code?

- **A.** 4095 and 4096
- **B.** 4096 and 4096
- **C.** 2048 and 2047
- **D.** 4096 and 4095

<details>
<summary>Show answer and explanations</summary>

**Answer D · 4096 and 4095**

- **A · Incorrect.** The count and maximum are reversed.
- **B · Incorrect.** Counting zero means the largest code is one below the count.
- **C · Incorrect.** These would describe an 11-bit unsigned field.
- **D · Correct.** There are 2¹² combinations numbered from zero.

</details>

### Q074

On a projected plane 2x + 3y + 4z − 20 = 0, what depth is tested at (2, 4)?

- **A.** 4
- **B.** 1
- **C.** 5
- **D.** −1

<details>
<summary>Show answer and explanations</summary>

**Answer B · 1**

- **A · Incorrect.** This is the value of 4z before division.
- **B · Correct.** Substitution gives 4 + 12 + 4z = 20, so 4z = 4.
- **C · Incorrect.** This is the intercept at x = y = 0.
- **D · Incorrect.** Moving the constant to the other side gives a positive 20.

</details>

### Q075

A projected plane satisfies 3x − 2y + 6z + 12 = 0. At fixed y, depth starts at 8. What is it four pixels to the right?

- **A.** 6
- **B.** 0
- **C.** 7.5
- **D.** 10

<details>
<summary>Show answer and explanations</summary>

**Answer A · 6**

- **A · Correct.** Each rightward step changes z by −3/6, so four steps subtract 2.
- **B · Incorrect.** This uses the reciprocal slope −6/3 for each step.
- **C · Incorrect.** This applies just one step.
- **D · Incorrect.** This uses the opposite sign for the horizontal increment.

</details>

### Q076

Window depth is linear along a span, with z = 0.2 at x = 2 and z = 0.8 at x = 8. What is z at x = 4?

- **A.** 0.5
- **B.** 0.4
- **C.** 0.6
- **D.** 0.3

<details>
<summary>Show answer and explanations</summary>

**Answer B · 0.4**

- **A · Incorrect.** This is the midpoint depth at x = 5.
- **B · Correct.** The point is one third along the span, giving 0.2 + 0.6/3.
- **C · Incorrect.** This is two thirds along the span at x = 6.
- **D · Incorrect.** This corresponds to only one step from x = 2.

</details>

### Q077

A stationary wall and a nearly coplanar poster show flickering patches as the camera moves. What is the likely cause?

- **A.** Texture magnification
- **B.** Gouraud interpolation
- **C.** Back-face culling
- **D.** Z-fighting

<details>
<summary>Show answer and explanations</summary>

**Answer D · Z-fighting**

- **A · Incorrect.** Magnification affects texel appearance even when only one surface exists.
- **B · Incorrect.** Interpolating vertex colors can miss highlights but does not select the winning surface.
- **C · Incorrect.** Culling rejects faces by orientation, which does not explain alternating winners on two parallel front faces.
- **D · Correct.** Finite precision can make the two surfaces tie or swap depth order at nearby samples.

</details>

### Q078

With conventional perspective projection and fixed-point depth, which change usually improves distant depth discrimination if all required geometry remains visible?

- **A.** Increase the far distance substantially
- **B.** Increase RGB precision
- **C.** Move the near plane farther from the eye while keeping the far plane fixed
- **D.** Move the near plane closer to zero

<details>
<summary>Show answer and explanations</summary>

**Answer C · Move the near plane farther from the eye while keeping the far plane fixed**

- **A · Incorrect.** This extends the depth range without increasing the number of codes.
- **B · Incorrect.** Extra color bits cannot separate depth codes.
- **C · Correct.** This reduces the far-to-near ratio and wastes fewer codes on empty space near the eye.
- **D · Incorrect.** This concentrates more precision very close to the camera.

</details>

### Q079

Why does keeping only the nearest fragment fail for a translucent red pane over a blue wall?

- **A.** The pane lacks a geometric depth
- **B.** The wall and pane must have equal depth
- **C.** A larger depth field automatically combines both colors
- **D.** The wall must contribute through the pane

<details>
<summary>Show answer and explanations</summary>

**Answer D · The wall must contribute through the pane**

- **A · Incorrect.** Transparent geometry still has a position and depth.
- **B · Incorrect.** Transmission can occur across widely separated layers.
- **C · Incorrect.** Precision improves ordering but does not perform color blending.
- **D · Correct.** Partial transmission requires information from more than one layer.

</details>

### Q080

An implementation clears P depth samples and tests F generated fragments once each. Ignoring geometry setup and assuming constant work per operation, what is the time complexity?

- **A.** Θ(P + F)
- **B.** Θ(P) regardless of overdraw
- **C.** Θ(F log F) for mandatory sorting
- **D.** Θ(P × F)

<details>
<summary>Show answer and explanations</summary>

**Answer A · Θ(P + F)**

- **A · Correct.** Clearing visits P entries and comparisons visit F fragments.
- **B · Incorrect.** Many fragments can compete for a single sample.
- **C · Incorrect.** The method needs no global fragment sort.
- **D · Incorrect.** Each fragment indexes its own sample directly instead of searching every entry.

</details>

### Q081

A moving object leaves invisible regions where it stood in the previous frame. Color is cleared each frame but old depths remain. What should an independent new frame do?

- **A.** Draw the background last with the same depth test
- **B.** Clear color twice
- **C.** Clear depth to the far sentinel before drawing
- **D.** Increase ambient intensity

<details>
<summary>Show answer and explanations</summary>

**Answer C · Clear depth to the far sentinel before drawing**

- **A · Incorrect.** Stale nearer values still block it.
- **B · Incorrect.** Color clears leave old depth comparisons unchanged.
- **C · Correct.** Stale near values can reject newly exposed background fragments.
- **D · Incorrect.** Brighter shading cannot restore rejected fragments.

</details>

### Q082

For opaque geometry with safe early depth rejection, why might front-to-back drawing improve performance even with distinct depths?

- **A.** Near surfaces can reject hidden fragments before costly shading
- **B.** It gives the depth buffer more representable codes
- **C.** It prevents the rasterizer from generating any overlapping coverage
- **D.** It reduces allocated depth-buffer dimensions

<details>
<summary>Show answer and explanations</summary>

**Answer A · Near surfaces can reject hidden fragments before costly shading**

- **A · Correct.** Early tests can avoid work on farther layers without changing the winner.
- **B · Incorrect.** The depth format controls precision.
- **C · Incorrect.** Triangles can still cover the same samples even if later shading is skipped.
- **D · Incorrect.** Ordering does not change the target resolution.

</details>

## Scan

### Q083

What decision does scan-line visibility add to ordinary polygon filling?

- **A.** Which vertices form the original mesh
- **B.** Which camera lens is used
- **C.** Which covering face is nearest
- **D.** Which material reflects the most light

<details>
<summary>Show answer and explanations</summary>

**Answer C · Which covering face is nearest**

- **A · Incorrect.** The input already defines connectivity.
- **B · Incorrect.** Projection is already specified when processing screen rows.
- **C · Correct.** Filling determines coverage, and depth decides which opaque face is seen.
- **D · Incorrect.** Brightness cannot establish depth order.

</details>

### Q084

Why is classic scan-line visibility classified as an image-space technique?

- **A.** It resolves coverage along rows of the projected image
- **B.** It requires photographic textures
- **C.** It removes every rear-facing polygon first
- **D.** It tests every pair of solids in world coordinates

<details>
<summary>Show answer and explanations</summary>

**Answer A · It resolves coverage along rows of the projected image**

- **A · Correct.** Screen locations organize the visibility decisions.
- **B · Incorrect.** Image space describes coordinates and allows untextured faces.
- **C · Incorrect.** Culling is optional and does not define the sweep.
- **D · Incorrect.** That would organize comparisons around geometry.

</details>

### Q085

How should the active edges be ordered for a left-to-right sweep of one row?

- **A.** Increasing inverse slope
- **B.** Increasing current x intersection
- **C.** Increasing depth at the first vertex
- **D.** Increasing minimum y

<details>
<summary>Show answer and explanations</summary>

**Answer B · Increasing current x intersection**

- **A · Incorrect.** Slope controls the next row's update, not current order.
- **B · Correct.** This presents boundary crossings in encounter order.
- **C · Incorrect.** Vertex depth need not follow horizontal position.
- **D · Incorrect.** Minimum y identifies when to activate an edge.

</details>

### Q086

For a nonhorizontal edge, which data most directly advance its crossing to the next row and identify its face?

- **A.** A face normal and shininess alone
- **B.** Current x, Δx/Δy and a polygon reference
- **C.** Current depth and a material ID alone
- **D.** Minimum y and maximum y alone

<details>
<summary>Show answer and explanations</summary>

**Answer B · Current x, Δx/Δy and a polygon reference**

- **A · Incorrect.** These do not locate the boundary.
- **B · Correct.** Add the horizontal step and follow the reference for face data.
- **C · Incorrect.** Neither gives the horizontal step.
- **D · Incorrect.** The range gives active rows but no x position.

</details>

### Q087

Which data belong in a polygon table used for scan-line depth comparisons?

- **A.** Plane coefficients and a surface identifier
- **B.** Only the dimensions of the viewport
- **C.** Only the background colour
- **D.** Only a sorted list of current edge crossings

<details>
<summary>Show answer and explanations</summary>

**Answer A · Plane coefficients and a surface identifier**

- **A · Correct.** They let a candidate be identified and its depth evaluated.
- **B · Incorrect.** Resolution cannot supply a face's plane.
- **C · Incorrect.** It fills gaps and gives no surface geometry.
- **D · Incorrect.** Those belong to the active edge list and do not define depth.

</details>

### Q088

What does an ON flag mean for a polygon during an ordinary parity sweep between crossings?

- **A.** It faces the light
- **B.** Its last edge has been removed permanently
- **C.** The sweep is inside its projected region
- **D.** It is guaranteed nearest

<details>
<summary>Show answer and explanations</summary>

**Answer C · The sweep is inside its projected region**

- **A · Incorrect.** The flag uses boundary crossings, independent of lighting.
- **B · Incorrect.** Leaving the region normally switches the flag off.
- **C · Correct.** The flag records coverage before hidden surfaces are resolved.
- **D · Incorrect.** Several polygons may be active at once.

</details>

### Q089

On one row, A covers [2,9) and B covers [5,12). Which interval requires comparing their depths?

- **A.** [9,12)
- **B.** [2,12)
- **C.** [2,5)
- **D.** [5,9)

<details>
<summary>Show answer and explanations</summary>

**Answer D · [5,9)**

- **A · Incorrect.** A has already ended here.
- **B · Incorrect.** This is the union, which includes two single-face spans.
- **C · Incorrect.** Only A covers this interval.
- **D · Correct.** The overlap starts at the later entry and ends at the earlier exit.

</details>

### Q090

A simple concave polygon crosses a row at x = 1, 3, 6, 11 with no vertex hits. Under even–odd filling, what total horizontal length is inside?

- **A.** 5
- **B.** 7
- **C.** 3
- **D.** 10

<details>
<summary>Show answer and explanations</summary>

**Answer B · 7**

- **A · Incorrect.** This counts only the second span.
- **B · Correct.** The spans have lengths 3−1 and 11−6, giving 2+5.
- **C · Incorrect.** This measures the gap between the filled spans.
- **D · Incorrect.** The outermost span includes the gap between 3 and 6.

</details>

### Q091

An edge joins (2,1) to (10,5). What x does it reach at y = 4?

- **A.** 6
- **B.** 8
- **C.** 10
- **D.** 3.5

<details>
<summary>Show answer and explanations</summary>

**Answer B · 8**

- **A · Incorrect.** This is the displacement before adding the starting x.
- **B · Correct.** The row increment is 8/4 = 2. Three increments from x = 2 give 8.
- **C · Incorrect.** The edge only reaches this endpoint at y = 5.
- **D · Incorrect.** This uses Δy/Δx instead of Δx/Δy.

</details>

### Q092

An edge is active for y_min ≤ y < y_max. Its endpoints have y = 3 and 8. Which integer rows use it?

- **A.** 3 through 8
- **B.** 4 through 7
- **C.** 4 through 8
- **D.** 3 through 7

<details>
<summary>Show answer and explanations</summary>

**Answer D · 3 through 7**

- **A · Incorrect.** The upper endpoint fails the strict upper bound.
- **B · Incorrect.** This incorrectly excludes the lower endpoint too.
- **C · Incorrect.** This reverses the inclusion rule.
- **D · Correct.** Five rows include the lower endpoint and exclude the upper.

</details>

### Q093

For the plane 2x − 3y + 4z − 8 = 0, how much does z change when x increases by 1 on the same row?

- **A.** +0.75
- **B.** +0.5
- **C.** −2
- **D.** −0.5

<details>
<summary>Show answer and explanations</summary>

**Answer D · −0.5**

- **A · Incorrect.** That is the increment from increasing y alone.
- **B · Incorrect.** This omits the minus sign when isolating z.
- **C · Incorrect.** This uses the reciprocal ratio of the x and z coefficients.
- **D · Correct.** At fixed y, 2 + 4Δz = 0 gives Δz = −1/2.

</details>

### Q094

Two opaque faces cover x from 0 to 6. Their depths are zA = 2 + x and zB = 8 − x, with smaller nearer. What happens?

- **A.** B wins before 3 and A after
- **B.** They tie at x = 6
- **C.** A wins everywhere
- **D.** A wins before x = 3 and B after, with a tie at 3

<details>
<summary>Show answer and explanations</summary>

**Answer D · A wins before x = 3 and B after, with a tie at 3**

- **A · Incorrect.** That reverses the smaller-nearer convention.
- **B · Incorrect.** The difference closes by two depth units per step.
- **C · Incorrect.** At x = 6, B has depth 2 while A has 8.
- **D · Correct.** Equating the depths gives 2x = 6. At x = 0, A is nearer.

</details>

### Q095

When can one depth comparison safely select the visible opaque face across an entire overlapping span?

- **A.** No projected boundary crosses the span, even if the planes intersect inside it
- **B.** The first face has the smallest minimum y
- **C.** The candidate set stays fixed and depth order cannot change
- **D.** The face colours match at the left endpoint

<details>
<summary>Show answer and explanations</summary>

**Answer C · The candidate set stays fixed and depth order cannot change**

- **A · Incorrect.** The planes may exchange depth order within the overlap.
- **B · Incorrect.** An earlier activation row does not imply proximity.
- **C · Correct.** The same nearest candidate then persists over the span.
- **D · Incorrect.** Matching colours give no depth-order guarantee.

</details>

### Q096

What property allows edge intersections from one row to be updated cheaply for a neighbouring row?

- **A.** Scan-line coherence
- **B.** Depth quantization
- **C.** Specular reflection
- **D.** Temporal coherence

<details>
<summary>Show answer and explanations</summary>

**Answer A · Scan-line coherence**

- **A · Correct.** Many of the same edges persist and their crossings advance predictably.
- **B · Incorrect.** Rounding depths does not determine x intersections.
- **C · Incorrect.** A highlight cannot predict a boundary location.
- **D · Incorrect.** That concerns successive frames.

</details>

### Q097

A row has 1,920 samples. A renderer reuses one row of 32-bit depths instead of storing 1,080 rows. How many bytes does just the reusable row need?

- **A.** 8,294,400
- **B.** 7,680
- **C.** 61,440
- **D.** 1,920

<details>
<summary>Show answer and explanations</summary>

**Answer B · 7,680**

- **A · Incorrect.** This stores all 1,080 rows at once.
- **B · Correct.** Each entry uses 4 bytes, giving 1,920 × 4.
- **C · Incorrect.** That is the bit count before converting to bytes.
- **D · Incorrect.** This allocates only one byte per depth.

</details>

## Area

### Q098

Which method recursively splits unresolved screen rectangles into quadrants to find visible surfaces?

- **A.** Warnock's algorithm
- **B.** Painter's algorithm
- **C.** Cohen–Sutherland
- **D.** Gouraud shading

<details>
<summary>Show answer and explanations</summary>

**Answer A · Warnock's algorithm**

- **A · Correct.** It applies a visibility test to each region before deciding to split.
- **B · Incorrect.** It draws surfaces in depth order.
- **C · Incorrect.** It uses region codes to clip lines.
- **D · Incorrect.** It interpolates vertex colours across a face.

</details>

### Q099

What makes a large uniform foreground wall favourable for Warnock's method?

- **A.** Area coherence
- **B.** Edge coherence alone
- **C.** Temporal coherence
- **D.** Greater depth precision

<details>
<summary>Show answer and explanations</summary>

**Answer A · Area coherence**

- **A · Correct.** A single visibility decision can cover a large screen region.
- **B · Incorrect.** Following adjacent edge crossings is a scan-line optimization.
- **C · Incorrect.** The wall can be handled even in a single frame.
- **D · Incorrect.** Wall size does not add depth bits.

</details>

### Q100

A projected triangle lies strictly inside a rectangular tile with space around every edge. What is the triangle relative to the tile?

- **A.** Disjoint
- **B.** Intersecting in the boundary-crossing sense
- **C.** Contained
- **D.** Surrounding

<details>
<summary>Show answer and explanations</summary>

**Answer C · Contained**

- **A · Incorrect.** The triangle occupies part of the tile.
- **B · Incorrect.** No triangle edge crosses the tile boundary.
- **C · Correct.** The tile encloses the whole triangle.
- **D · Incorrect.** That would require the triangle to enclose the tile.

</details>

### Q101

A projected rectangle extends beyond the tile on all sides and covers every point of it. What is the rectangle relative to the tile?

- **A.** Surrounding
- **B.** Partially intersecting
- **C.** Contained
- **D.** Disjoint

<details>
<summary>Show answer and explanations</summary>

**Answer A · Surrounding**

- **A · Correct.** Every point of the tile lies in the projected rectangle.
- **B · Incorrect.** No part of the tile is left uncovered.
- **C · Incorrect.** The rectangle extends outside the tile.
- **D · Incorrect.** The two regions share the entire tile.

</details>

### Q102

A diagonal strip crosses a tile, leaving uncovered corners and extending past two edges. How does Warnock classify the strip?

- **A.** Intersecting
- **B.** Contained
- **C.** Disjoint
- **D.** Surrounding

<details>
<summary>Show answer and explanations</summary>

**Answer A · Intersecting**

- **A · Correct.** Its projection crosses the tile boundary with only partial coverage.
- **B · Incorrect.** Some of the strip lies beyond the tile.
- **C · Incorrect.** The strip covers part of the tile.
- **D · Incorrect.** The uncovered corners prevent full coverage.

</details>

### Q103

All projected polygons are disjoint from a tile. What can be done immediately?

- **A.** Fill with the last polygon drawn
- **B.** Choose the polygon with smallest average depth
- **C.** Subdivide until each pixel is reached
- **D.** Use the background throughout the tile

<details>
<summary>Show answer and explanations</summary>

**Answer D · Use the background throughout the tile**

- **A · Incorrect.** That would invent coverage.
- **B · Incorrect.** Even a nearby polygon cannot contribute without coverage.
- **C · Incorrect.** The empty-region test already resolves the tile.
- **D · Correct.** No candidate can contribute a visible sample there.

</details>

### Q104

A single opaque triangle partly overlaps a tile. Every other polygon is disjoint. What is sufficient?

- **A.** Use background outside the triangle and draw its covered portion
- **B.** Fill the whole tile with the triangle colour
- **C.** Discard the triangle because it crosses the boundary
- **D.** Always split into four children

<details>
<summary>Show answer and explanations</summary>

**Answer A · Use background outside the triangle and draw its covered portion**

- **A · Correct.** Only one surface contributes, so clipping or masked filling resolves the tile.
- **B · Incorrect.** The triangle covers only part of it.
- **C · Incorrect.** The part inside the tile remains visible.
- **D · Incorrect.** There is no competing surface that requires subdivision.

</details>

### Q105

A covers an entire tile at depth 4. B covers only its centre at depth 2. Smaller is nearer. What should appear?

- **A.** B throughout
- **B.** A throughout
- **C.** B in the centre and A elsewhere
- **D.** Background around B

<details>
<summary>Show answer and explanations</summary>

**Answer C · B in the centre and A elsewhere**

- **A · Incorrect.** B cannot contribute outside its footprint.
- **B · Incorrect.** Surrounding the tile does not prove A is nearest.
- **C · Correct.** B wins wherever it covers, while A remains visible around it.
- **D · Incorrect.** A covers the region outside B.

</details>

### Q106

Which condition lets Warnock assign a whole tile to one opaque polygon despite many competitors?

- **A.** It is nearest at the centre alone
- **B.** It covers the tile and is strictly nearest wherever competitors overlap
- **C.** It has the largest projected area
- **D.** It is the only polygon with every vertex inside the tile

<details>
<summary>Show answer and explanations</summary>

**Answer B · It covers the tile and is strictly nearest wherever competitors overlap**

- **A · Incorrect.** Another face can win near an edge.
- **B · Correct.** This proves both full coverage and visibility.
- **C · Incorrect.** A smaller foreground object may hide part of it.
- **D · Incorrect.** That describes containment and does not ensure full coverage.

</details>

### Q107

Two opaque planes cover a rectangle. Their depth difference zA − zB is affine in screen x and y and is negative at all four corners. Smaller is nearer. What follows?

- **A.** A wins throughout
- **B.** B wins throughout
- **C.** A wins only on the perimeter
- **D.** A depth reversal must occur inside

<details>
<summary>Show answer and explanations</summary>

**Answer A · A wins throughout**

- **A · Correct.** An affine function on a rectangle reaches its maximum at a corner, so even its maximum is negative.
- **B · Incorrect.** Negative difference means A has the smaller depth.
- **C · Incorrect.** Interior values are convex combinations of the corner values.
- **D · Incorrect.** A sign reversal is impossible with these affine corner values.

</details>

### Q108

A polygon is disjoint from a parent tile. How should its reference be handled in the four children?

- **A.** Pass it to all children for depth testing
- **B.** Exclude it from all four child candidate lists
- **C.** Mark it surrounding in each child
- **D.** Pass it to the nearest child

<details>
<summary>Show answer and explanations</summary>

**Answer B · Exclude it from all four child candidate lists**

- **A · Incorrect.** The parent already proved no coverage.
- **B · Correct.** Every child is a subset of the parent.
- **C · Incorrect.** Subdivision cannot produce overlap from disjoint regions.
- **D · Incorrect.** Proximity to a child does not imply overlap.

</details>

### Q109

A 512 × 512 tile is halved in both dimensions at each split. How many splits along one path reach 1 × 1?

- **A.** 10
- **B.** 8
- **C.** 9
- **D.** 18

<details>
<summary>Show answer and explanations</summary>

**Answer C · 9**

- **A · Incorrect.** Ten counts the root as a level as well as the nine splits.
- **B · Incorrect.** Eight halvings leave a 2 × 2 tile.
- **C · Correct.** 512 = 2⁹, so nine halvings reduce each side to one.
- **D · Incorrect.** Both dimensions shrink in the same split.

</details>

### Q110

Every tile splits into four children for exactly three rounds. How many final leaf tiles exist?

- **A.** 64
- **B.** 12
- **C.** 85
- **D.** 16

<details>
<summary>Show answer and explanations</summary>

**Answer A · 64**

- **A · Correct.** Each round multiplies the leaf count by four, giving 4³.
- **B · Incorrect.** Multiplying four by three misses branching at later rounds.
- **C · Incorrect.** This counts internal nodes as well as leaves.
- **D · Incorrect.** This is the count after only two rounds.

</details>

### Q111

Starting with one root, a Warnock traversal splits precisely five tiles in total. How many terminal tiles remain?

- **A.** 16
- **B.** 21
- **C.** 1,024
- **D.** 20

<details>
<summary>Show answer and explanations</summary>

**Answer A · 16**

- **A · Correct.** Each split replaces one leaf with four, so the count is 1 + 5 × 3.
- **B · Incorrect.** This counts all nodes, including the root and internal tiles.
- **C · Incorrect.** This assumes five complete rounds instead of five individual splits.
- **D · Incorrect.** This counts all children created, including ones later split.

</details>

### Q112

An unresolved tile reaches one pixel in a renderer with one centre sample per pixel. What is the correct fallback for opaque faces?

- **A.** Average the colours of all candidates
- **B.** Test centre coverage and select the nearest covering face, or background if none
- **C.** Keep splitting indefinitely
- **D.** Use the nearest plane even if its polygon misses the centre

<details>
<summary>Show answer and explanations</summary>

**Answer B · Test centre coverage and select the nearest covering face, or background if none**

- **A · Incorrect.** That mixes hidden faces into an opaque result.
- **B · Correct.** The chosen sampling rule defines the remaining visibility decision.
- **C · Incorrect.** The renderer has already reached its chosen sampling resolution.
- **D · Incorrect.** A plane can extend beyond its actual polygon.

</details>

## Illum

### Q113

Which expression gives the classic three-term local Phong intensity before display mapping?

- **A.** Ambient × diffuse × specular
- **B.** Diffuse + refraction + transmission
- **C.** Ambient + diffuse + depth
- **D.** Ambient + diffuse + specular

<details>
<summary>Show answer and explanations</summary>

**Answer D · Ambient + diffuse + specular**

- **A · Incorrect.** Multiplication would erase all light whenever one contribution vanished.
- **B · Incorrect.** The basic opaque model omits both transmission terms.
- **C · Incorrect.** Depth orders surfaces and is not a reflected-light contribution.
- **D · Correct.** These contributions are added independently per colour channel.

</details>

### Q114

For a global ambient intensity of 0.30 and ambient coefficient 0.40, what is the ambient contribution?

- **A.** 0.40
- **B.** 0.12
- **C.** 0.30
- **D.** 0.70

<details>
<summary>Show answer and explanations</summary>

**Answer B · 0.12**

- **A · Incorrect.** This uses the material coefficient alone.
- **B · Correct.** The product is 0.30 × 0.40.
- **C · Incorrect.** This assumes the entire ambient input is reflected.
- **D · Incorrect.** The material coefficient scales incident light instead of adding to it.

</details>

### Q115

A shader uses one global ambient term and three direct lights. Which accumulation rule avoids counting ambient repeatedly?

- **A.** Keep only the strongest light
- **B.** Average all three direct terms
- **C.** Add global ambient inside every light iteration
- **D.** Add global ambient once, then sum the direct terms

<details>
<summary>Show answer and explanations</summary>

**Answer D · Add global ambient once, then sum the direct terms**

- **A · Incorrect.** Other visible sources can illuminate the same point.
- **B · Incorrect.** Averaging divides the additive light contributions by three.
- **C · Incorrect.** This triples the stipulated global contribution.
- **D · Correct.** The single background approximation is independent of the number of direct lights.

</details>

### Q116

At a surface point P, a point source is at Q and the camera at E. Which unit vectors point toward light and viewer respectively?

- **A.** normalize(Q), normalize(E)
- **B.** normalize(P − Q), normalize(E − P)
- **C.** normalize(Q − P), normalize(E − P)
- **D.** normalize(Q − P), normalize(P − E)

<details>
<summary>Show answer and explanations</summary>

**Answer C · normalize(Q − P), normalize(E − P)**

- **A · Incorrect.** These directions start at the coordinate origin and generally depend on the wrong reference point.
- **B · Incorrect.** The light vector points along incoming travel instead of toward the source.
- **C · Correct.** Both displacements start at the shaded point.
- **D · Incorrect.** The second vector points away from the viewer.

</details>

### Q117

A surface normal is in object space and the light direction is in world space. What must be fixed before taking their cosine?

- **A.** Subtract the camera position from both vectors
- **B.** Transform both into one common space and normalize
- **C.** Normalize each in its original space only
- **D.** Compute the absolute dot product

<details>
<summary>Show answer and explanations</summary>

**Answer B · Transform both into one common space and normalize**

- **A · Incorrect.** A direction is unaffected by translation.
- **B · Correct.** A cosine requires unit directions expressed in the same orthonormal basis.
- **C · Incorrect.** Normalization fixes length but leaves the basis mismatch.
- **D · Incorrect.** Taking magnitude cannot align coordinate systems.

</details>

### Q118

For a nonsingular linear transform M containing nonuniform scale, which operation generally preserves normal perpendicularity to transformed tangents?

- **A.** Apply M directly and normalize
- **B.** Apply the translation component only
- **C.** Apply the inverse transpose of M and normalize
- **D.** Keep the original normal for every M

<details>
<summary>Show answer and explanations</summary>

**Answer C · Apply the inverse transpose of M and normalize**

- **A · Incorrect.** Nonuniform scale generally changes the angle between a normal and tangent.
- **B · Incorrect.** Translation leaves directions unchanged and cannot compensate for scaling.
- **C · Correct.** For any tangent T, the transformed dot product equals the original N·T before normalization.
- **D · Incorrect.** Even a rotation can change a surface’s orientation.

</details>

### Q119

Given raw normal (0,0,4) and light direction (0,3,4), what is the cosine of the incidence angle?

- **A.** 0.8
- **B.** 0.6
- **C.** 16
- **D.** 1

<details>
<summary>Show answer and explanations</summary>

**Answer A · 0.8**

- **A · Correct.** The dot product is 16 and the lengths are 4 and 5, giving 16/20.
- **B · Incorrect.** This uses the light’s y component even though the normal follows z.
- **C · Incorrect.** The unnormalized dot product exceeds the cosine range.
- **D · Incorrect.** Clamping a raw dot product before normalization gives a false maximum.

</details>

### Q120

A light ray makes 30° with the surface plane on the lit side. What is the Lambert cosine factor?

- **A.** 0.866
- **B.** 0.5
- **C.** 0
- **D.** 1

<details>
<summary>Show answer and explanations</summary>

**Answer B · 0.5**

- **A · Incorrect.** This takes the cosine of the angle to the plane.
- **B · Correct.** The angle to the normal is 60°, so use cos 60°.
- **C · Incorrect.** Zero requires a ray parallel to the plane.
- **D · Incorrect.** Full strength requires incidence along the normal.

</details>

### Q121

With unit vectors N·L = −0.6, what diffuse factor does a one-sided opaque Lambert model use?

- **A.** 0.6
- **B.** −0.6
- **C.** 0
- **D.** 0.4

<details>
<summary>Show answer and explanations</summary>

**Answer C · 0**

- **A · Incorrect.** An absolute value would illuminate both sides.
- **B · Incorrect.** Negative illumination would subtract energy.
- **C · Correct.** The factor max(0,N·L) suppresses illumination from behind.
- **D · Incorrect.** Adding one to the dot product changes the lighting law.

</details>

### Q122

A matte patch has diffuse coefficient 0.75. A source of intensity 0.80 strikes it at 60° to the normal. With no attenuation, find the textbook diffuse term.

- **A.** 0.60
- **B.** 0.40
- **C.** 0.375
- **D.** 0.30

<details>
<summary>Show answer and explanations</summary>

**Answer D · 0.30**

- **A · Incorrect.** This omits the incidence factor.
- **B · Incorrect.** This omits the material coefficient.
- **C · Incorrect.** This omits the source intensity.
- **D · Correct.** Compute 0.75 × 0.80 × 0.50.

</details>

### Q123

An unattenuated diffuse term is 0.24 for light intensity 0.8 and N·L = 0.5. What is the diffuse coefficient?

- **A.** 0.096
- **B.** 0.3
- **C.** 0.6
- **D.** 0.48

<details>
<summary>Show answer and explanations</summary>

**Answer C · 0.6**

- **A · Incorrect.** Multiplying by both known factors applies their effect a second time.
- **B · Incorrect.** Dividing by intensity alone leaves the angle factor in the result.
- **C · Correct.** Divide 0.24 by the product 0.8 × 0.5.
- **D · Incorrect.** Dividing by the cosine alone leaves the light intensity in the result.

</details>

### Q124

A diffuse RGB coefficient is (0.8,0.4,0.2), the light is (0.5,1,0) and N·L = 0.5. What is the linear diffuse RGB result?

- **A.** (0.25,0.5,0)
- **B.** (0.4,0.4,0)
- **C.** (0.4,0.2,0.1)
- **D.** (0.2,0.2,0)

<details>
<summary>Show answer and explanations</summary>

**Answer D · (0.2,0.2,0)**

- **A · Incorrect.** This assumes a perfectly white material.
- **B · Incorrect.** This omits the incidence cosine.
- **C · Incorrect.** This assumes a white source.
- **D · Correct.** Multiply corresponding channels and then halve each product.

</details>

### Q125

For unit normal N and unit L pointing from the surface toward the source, what is the ideal reflected direction away from the surface?

- **A.** 2(N·L)N − L
- **B.** N + L
- **C.** L − 2(N·L)N
- **D.** (N·L)N

<details>
<summary>Show answer and explanations</summary>

**Answer A · 2(N·L)N − L**

- **A · Correct.** Reflect the incoming travel vector −L about the tangent plane.
- **B · Incorrect.** An unscaled sum does not enforce the law of reflection.
- **C · Incorrect.** This reflects L instead of the incoming vector −L.
- **D · Incorrect.** This retains only the normal projection and loses the tangential component.

</details>

### Q126

Let N = (0,1,0) and L = (0.6,0.8,0) point toward the light. Find the outgoing mirror direction.

- **A.** (−0.6,−0.8,0)
- **B.** (0.6,−0.8,0)
- **C.** (−0.6,0.8,0)
- **D.** (0.6,0.8,0)

<details>
<summary>Show answer and explanations</summary>

**Answer C · (−0.6,0.8,0)**

- **A · Incorrect.** This is the incoming direction before reflection.
- **B · Incorrect.** This is the negative of the outgoing reflection.
- **C · Correct.** Twice the normal projection is (0,1.6,0). Subtract L.
- **D · Incorrect.** Returning L would send the ray straight back to the source at oblique incidence.

</details>

### Q127

For a lit point in classic Phong reflection, which angle controls the specular power term?

- **A.** Angle between N and the halfway direction H
- **B.** Angle between N and L
- **C.** Angle between V and L alone
- **D.** Angle between reflected direction R and viewing direction V

<details>
<summary>Show answer and explanations</summary>

**Answer D · Angle between reflected direction R and viewing direction V**

- **A · Incorrect.** This is the Blinn–Phong alternative.
- **B · Incorrect.** This cosine controls the Lambert contribution.
- **C · Incorrect.** It ignores the surface orientation that defines R.
- **D · Correct.** The term uses max(0,R·V) raised to a positive exponent.

</details>

### Q128

At a lit point, specular coefficient = 0.5, source intensity = 0.8, R·V = 0.5 and exponent = 3. What is the Phong specular term?

- **A.** 0.064
- **B.** 0.05
- **C.** 0.20
- **D.** 0.125

<details>
<summary>Show answer and explanations</summary>

**Answer B · 0.05**

- **A · Incorrect.** Cubing the product 0.5 × 0.8 applies the exponent to the wrong quantities.
- **B · Correct.** The result is 0.5 × 0.8 × 0.5³ = 0.05.
- **C · Incorrect.** This uses a first power instead of a cube.
- **D · Incorrect.** This is the angular factor before material and source scaling.

</details>

### Q129

Why clamp R·V to zero from below before raising it to an even Phong exponent?

- **A.** A negative dot product could otherwise create a false positive highlight
- **B.** It calculates the light’s distance
- **C.** It makes every reflection equally bright
- **D.** It normalizes the reflection vector

<details>
<summary>Show answer and explanations</summary>

**Answer A · A negative dot product could otherwise create a false positive highlight**

- **A · Correct.** For example, (−0.5)² = 0.25 even though the viewer is outside the intended lobe.
- **B · Incorrect.** A directional cosine contains no distance information.
- **C · Incorrect.** Positive dot products still vary with viewing direction.
- **D · Incorrect.** Clamping a scalar does not change vector length.

</details>

### Q130

At R·V = 0.5, how does the unnormalized Phong angular factor change when the exponent rises from 2 to 4?

- **A.** It stays constant
- **B.** It becomes one quarter of its old value
- **C.** It doubles
- **D.** It becomes half its old value

<details>
<summary>Show answer and explanations</summary>

**Answer B · It becomes one quarter of its old value**

- **A · Incorrect.** This would hold at perfect alignment, where the base is one.
- **B · Correct.** The factor falls from 0.25 to 0.0625, a ratio of 1/4.
- **C · Incorrect.** Higher positive powers reduce a base strictly between zero and one.
- **D · Incorrect.** Halving would give 0.125, corresponding to exponent 3.

</details>

### Q131

A viewer is exactly along the reflected direction. In the basic unnormalized Phong formula, what happens to the peak when the positive exponent increases and other factors stay fixed?

- **A.** The peak always doubles
- **B.** The peak moves toward the light direction
- **C.** The peak becomes zero
- **D.** The peak value stays fixed

<details>
<summary>Show answer and explanations</summary>

**Answer D · The peak value stays fixed**

- **A · Incorrect.** The exponent controls angular falloff without multiplying the peak.
- **B · Incorrect.** Changing the exponent does not change the ideal reflection direction.
- **C · Incorrect.** Zero requires a zero angular base or zero intensity scale.
- **D · Correct.** At alignment, 1 raised to any positive power is 1.

</details>

### Q132

With nonopposite unit L and V, how is the Blinn–Phong halfway direction constructed?

- **A.** (L + V)/2 without normalization
- **B.** normalize(L × V)
- **C.** normalize(L − V)
- **D.** normalize(L + V)

<details>
<summary>Show answer and explanations</summary>

**Answer D · normalize(L + V)**

- **A · Incorrect.** The arithmetic mean generally has length below one, biasing the power term.
- **B · Incorrect.** The cross product is perpendicular to the plane of nonparallel inputs.
- **C · Incorrect.** The difference is perpendicular to the sum for equal-length directions.
- **D · Correct.** The normalized sum bisects the smaller angle between the two unit directions.

</details>

### Q133

Let L = (1,0,0), V = (0,1,0) and N = (1,1,0)/√2. What is the Blinn–Phong angular factor for exponent 8?

- **A.** 1
- **B.** 0
- **C.** 1/2
- **D.** 1/16

<details>
<summary>Show answer and explanations</summary>

**Answer A · 1**

- **A · Correct.** The normalized halfway vector equals N, so (N·H)⁸ = 1.
- **B · Incorrect.** The light and viewer are perpendicular to each other, but their bisector aligns with N.
- **C · Incorrect.** This is the squared length of the unnormalized arithmetic mean.
- **D · Incorrect.** This uses (N·L)⁸ instead of (N·H)⁸.

</details>

### Q134

Why is the halfway-vector formula degenerate when unit L = −V?

- **A.** The surface normal must also vanish
- **B.** Their dot product is zero
- **C.** Their sum is the zero vector
- **D.** Their sum has length two

<details>
<summary>Show answer and explanations</summary>

**Answer C · Their sum is the zero vector**

- **A · Incorrect.** The normal depends on the surface geometry independently of L and V.
- **B · Incorrect.** Opposite unit vectors have dot product −1.
- **C · Correct.** A zero vector has no direction and cannot be normalized.
- **D · Incorrect.** Length two occurs for identical unit directions.

</details>

### Q135

A point has ambient contribution 0.08, unattenuated diffuse 0.40 and unattenuated specular 0.12. A factor 0.5 affects only direct light. What is the total?

- **A.** 0.34
- **B.** 0.40
- **C.** 0.60
- **D.** 0.30

<details>
<summary>Show answer and explanations</summary>

**Answer A · 0.34**

- **A · Correct.** Add 0.08 to 0.5 × (0.40 + 0.12).
- **B · Incorrect.** This leaves specular light unattenuated.
- **C · Incorrect.** This ignores attenuation completely.
- **D · Incorrect.** This attenuates the global ambient term too.

</details>

### Q136

Two direct lights would contribute 0.30 and 0.45. The first is fully blocked, the second fully visible and global ambient is 0.10. What intensity remains?

- **A.** 0.85
- **B.** 0.55
- **C.** 0.45
- **D.** 0.10

<details>
<summary>Show answer and explanations</summary>

**Answer B · 0.55**

- **A · Incorrect.** This includes the blocked light.
- **B · Correct.** The shadow removes the first light’s direct contribution, leaving 0.10 + 0.45.
- **C · Incorrect.** This drops the global ambient contribution.
- **D · Incorrect.** This treats the point as shadowed from both lights.

</details>

### Q137

An additive lighting model produces linear contributions 0.15, 0.65 and 0.50. What are the raw sum and the result after simple clamping to [0,1]?

- **A.** 1.30 and 1.00
- **B.** 0.65 and 0.65
- **C.** 1.00 and 1.00
- **D.** 1.30 and 0.30

<details>
<summary>Show answer and explanations</summary>

**Answer A · 1.30 and 1.00**

- **A · Correct.** The terms sum to 1.30 and the upper bound clips it to 1.00.
- **B · Incorrect.** Taking the maximum discards two additive components.
- **C · Incorrect.** The raw arithmetic sum can exceed one before clamping.
- **D · Incorrect.** Clamping saturates at the maximum instead of wrapping around.

</details>

## Polygon

### Q138

A low-poly gemstone should show one uniform lighting value on each triangular facet. Which classic method directly produces this look?

- **A.** Flat shading
- **B.** Phong shading
- **C.** Depth buffering
- **D.** Gouraud shading

<details>
<summary>Show answer and explanations</summary>

**Answer A · Flat shading**

- **A · Correct.** A single lighting result is assigned to the whole face.
- **B · Incorrect.** Lighting is evaluated across the face and can vary within it.
- **C · Incorrect.** Depth testing selects visible fragments without specifying their color.
- **D · Incorrect.** Different vertex colors can form a gradient within a facet.

</details>

### Q139

Which quantity does classical Gouraud shading interpolate after evaluating illumination at the vertices?

- **A.** Lit colors or intensities
- **B.** Only the z coordinate
- **C.** Unlit surface normals for fragment lighting
- **D.** Only the material shininess

<details>
<summary>Show answer and explanations</summary>

**Answer A · Lit colors or intensities**

- **A · Correct.** The lighting calculations have already produced the endpoint values.
- **B · Incorrect.** Interpolating depth alone supplies no color gradient.
- **C · Incorrect.** This is the central step in Phong shading.
- **D · Incorrect.** The method interpolates the lighting result, which can include multiple terms.

</details>

### Q140

Which ordering implements conventional Phong shading for nonzero interpolated normals?

- **A.** Interpolate normals, use their length as brightness
- **B.** Interpolate normals, normalize, evaluate lighting per fragment
- **C.** Evaluate vertex lighting, interpolate lit colors
- **D.** Normalize vertex normals, average lit colors once per face

<details>
<summary>Show answer and explanations</summary>

**Answer B · Interpolate normals, normalize, evaluate lighting per fragment**

- **A · Incorrect.** Length measures cancellation between vectors and ignores the light direction.
- **B · Correct.** The lighting model receives a unit direction at each sample.
- **C · Incorrect.** That sequence implements Gouraud shading.
- **D · Incorrect.** This produces a single face color and skips fragment lighting.

</details>

### Q141

A shader evaluates the Phong reflection formula at vertices and interpolates the resulting RGB values. Which description is accurate?

- **A.** An impossible combination
- **B.** Flat shading with Phong illumination
- **C.** Phong shading with flat illumination
- **D.** Gouraud shading with Phong illumination

<details>
<summary>Show answer and explanations</summary>

**Answer D · Gouraud shading with Phong illumination**

- **A · Incorrect.** A reflection formula can be evaluated at vertices.
- **B · Incorrect.** Vertex results may differ, so a single face value is not enforced.
- **C · Incorrect.** Phong shading would interpolate normals and light each fragment.
- **D · Correct.** The formula gives the lighting law. Interpolation of its outputs determines the shading method.

</details>

### Q142

When does one lighting evaluation accurately represent an entire planar triangle with uniform material, no shadows and both diffuse and specular terms?

- **A.** Constant normal and directional light with a nearby perspective eye
- **B.** Constant normal with a nearby point lamp
- **C.** Constant normal, directional light and constant view direction
- **D.** Varying shading normals and constant light direction

<details>
<summary>Show answer and explanations</summary>

**Answer C · Constant normal, directional light and constant view direction**

- **A · Incorrect.** The view vector can vary, changing specular intensity.
- **B · Incorrect.** Both distance and incident direction can vary over the triangle.
- **C · Correct.** Every angular input and incident intensity remains fixed.
- **D · Incorrect.** The diffuse cosine can vary with the normals.

</details>

### Q143

A very narrow highlight falls inside a triangle. All three vertex specular values are zero. What does ordinary Gouraud interpolation produce for that term?

- **A.** A bright peak at the centroid
- **B.** A peak along the longest edge
- **C.** Zero everywhere inside
- **D.** A peak whenever the depth test passes

<details>
<summary>Show answer and explanations</summary>

**Answer C · Zero everywhere inside**

- **A · Incorrect.** The centroid receives a weighted mean, with no new lighting evaluation.
- **B · Incorrect.** Edge interpolation also combines zeros.
- **C · Correct.** Any weighted sum of three zeros remains zero.
- **D · Incorrect.** Passing the test permits a write without generating a highlight.

</details>

### Q144

Why can a bright streak appear at a shared edge even when interpolated intensity is continuous there?

- **A.** The depth buffer must be overflowing
- **B.** Both triangles must have different intensities on the edge
- **C.** The renderer must have added a point light
- **D.** The intensity slope changes abruptly, producing a Mach band

<details>
<summary>Show answer and explanations</summary>

**Answer D · The intensity slope changes abruptly, producing a Mach band**

- **A · Incorrect.** A shading gradient can create this perceptual effect even on a fully visible surface.
- **B · Incorrect.** Continuity explicitly rules out a jump in value.
- **C · Incorrect.** A gradient change alone suffices.
- **D · Correct.** Vision can exaggerate a change in gradient even when the values match.

</details>

### Q145

Two adjacent triangles share the same endpoint colors on a common edge. Under consistent linear Gouraud interpolation, what is guaranteed there?

- **A.** The mesh silhouette becomes curved
- **B.** Their colors agree everywhere along that edge
- **C.** Their color gradients across the edge agree
- **D.** Each triangle has constant color

<details>
<summary>Show answer and explanations</summary>

**Answer B · Their colors agree everywhere along that edge**

- **A · Incorrect.** Colors do not move the triangle boundaries.
- **B · Correct.** Both triangles apply the same interpolation to the same endpoint values.
- **C · Incorrect.** The two opposite vertices may impose different slopes.
- **D · Incorrect.** Matching an edge still permits variation within each face.

</details>

### Q146

An edge runs from intensity 20 to 100. What is the Gouraud intensity one quarter of the way from the first endpoint under linear interpolation?

- **A.** 40
- **B.** 25
- **C.** 80
- **D.** 60

<details>
<summary>Show answer and explanations</summary>

**Answer A · 40**

- **A · Correct.** 20 + 0.25 × (100 − 20) = 40.
- **B · Incorrect.** This takes a quarter of the final value and ignores the starting intensity.
- **C · Incorrect.** This uses three quarters of the distance from the first endpoint.
- **D · Incorrect.** This is the midpoint value.

</details>

### Q147

A scan line crosses a triangle at x = 4 and x = 12 with intensity 30 and 90 respectively. What is the linearly interpolated intensity at x = 10?

- **A.** 75
- **B.** 90
- **C.** 45
- **D.** 60

<details>
<summary>Show answer and explanations</summary>

**Answer A · 75**

- **A · Correct.** The fraction is (10 − 4)/(12 − 4) = 0.75, giving 30 + 45.
- **B · Incorrect.** The right endpoint is two units farther along.
- **C · Incorrect.** This is the change from the left endpoint, before adding 30.
- **D · Incorrect.** The midpoint lies at x = 8.

</details>

### Q148

Triangle intensities are 10, 40 and 100. The corresponding interpolation weights are 0.2, 0.3 and 0.5. What is the Gouraud result?

- **A.** 37
- **B.** 54
- **C.** 64
- **D.** 50

<details>
<summary>Show answer and explanations</summary>

**Answer C · 64**

- **A · Incorrect.** This swaps the first and last weights, giving 5 + 12 + 20.
- **B · Incorrect.** This undercounts the middle contribution as 2 instead of 12.
- **C · Correct.** The contributions are 2 + 12 + 50.
- **D · Incorrect.** This is the unweighted average of the vertices.

</details>

### Q149

A triangle has linear RGB vertex colors (1,0,0), (0,1,0) and (0,0,1). What color results at equal weights without gamma correction?

- **A.** (0,0,0)
- **B.** (1,1,1)
- **C.** (1/3,1/3,1/3)
- **D.** (0.5,0.5,0)

<details>
<summary>Show answer and explanations</summary>

**Answer C · (1/3,1/3,1/3)**

- **A · Incorrect.** Positive contributions in separate channels do not cancel.
- **B · Incorrect.** This sums without weighting.
- **C · Correct.** Each channel receives one third of its source value.
- **D · Incorrect.** This is the midpoint of the red and green edge.

</details>

### Q150

Gouraud vertex intensities are 0.15, 0.55 and 0.80. Which result is impossible inside the triangle with nonnegative weights summing to one and no later processing?

- **A.** 0.90
- **B.** 0.75
- **C.** 0.50
- **D.** 0.20

<details>
<summary>Show answer and explanations</summary>

**Answer A · 0.90**

- **A · Correct.** A convex combination cannot exceed 0.80.
- **B · Incorrect.** This can occur near the brightest vertex.
- **C · Incorrect.** This is the equal-weight mean.
- **D · Incorrect.** This lies just above the minimum and can occur close to the darkest vertex.

</details>

### Q151

At the midpoint of two unit normals (1,0,0) and (0,1,0), which normal should be used after linear interpolation and normalization?

- **A.** (0.5,0.5,0)
- **B.** (1/√2,1/√2,0)
- **C.** (0,0,1)
- **D.** (1,1,0)

<details>
<summary>Show answer and explanations</summary>

**Answer B · (1/√2,1/√2,0)**

- **A · Incorrect.** This is the intermediate vector of length about 0.707.
- **B · Correct.** Dividing (0.5,0.5,0) by its length √0.5 gives this unit direction.
- **C · Incorrect.** This is their cross product, perpendicular to both.
- **D · Incorrect.** This sum has length √2.

</details>

### Q152

Two opposite normals are blended with equal weights. What problem should a shader handle before normalizing?

- **A.** The blend equals the first normal
- **B.** The resulting zero vector has no direction
- **C.** The blend always has unit length
- **D.** The blend automatically points at the camera

<details>
<summary>Show answer and explanations</summary>

**Answer B · The resulting zero vector has no direction**

- **A · Incorrect.** Equal weights give neither endpoint priority.
- **B · Correct.** Equal and opposite contributions cancel, so division by length is undefined.
- **C · Incorrect.** Unit endpoints do not guarantee a unit average.
- **D · Incorrect.** The calculation has no camera input.

</details>

### Q153

Normals at the ends of an edge are (1,0,0) and (0,1,0). Light direction is (1,0,0). With unit diffuse factors and no other terms, what midpoint intensities do Gouraud and normalized Phong shading give respectively?

- **A.** 1 and 0
- **B.** About 0.707 and 0.5
- **C.** 0.5 and about 0.707
- **D.** 0.5 and 0.5

<details>
<summary>Show answer and explanations</summary>

**Answer C · 0.5 and about 0.707**

- **A · Incorrect.** These are the endpoint intensities.
- **B · Incorrect.** This reverses the two methods.
- **C · Correct.** Gouraud averages 1 and 0. Phong uses the x component of the normalized diagonal.
- **D · Incorrect.** This omits renormalization in Phong shading.

</details>

### Q154

How can a smooth vertex normal be estimated when only consistently oriented incident face normals are available and their sum is nonzero?

- **A.** Normalize a weighted sum of incident face normals
- **B.** Average the screen coordinates of neighboring vertices
- **C.** Take the largest depth among adjacent faces
- **D.** Use the vector to the eye

<details>
<summary>Show answer and explanations</summary>

**Answer A · Normalize a weighted sum of incident face normals**

- **A · Correct.** Averaging nearby directions estimates the local smooth orientation.
- **B · Incorrect.** This gives a location in the image.
- **C · Incorrect.** Depth selects a distance and supplies no orientation.
- **D · Incorrect.** That vector changes with the camera even if the surface stays fixed.

</details>

### Q155

A cube looks rounded after smooth shading. How can its sharp edges be preserved while retaining smooth shading elsewhere?

- **A.** Increase depth precision
- **B.** Average all incident normals more aggressively
- **C.** Raise the ambient term
- **D.** Store separate normals on opposite sides of each crease

<details>
<summary>Show answer and explanations</summary>

**Answer D · Store separate normals on opposite sides of each crease**

- **A · Incorrect.** Depth precision affects visibility and cannot restore normal discontinuities.
- **B · Incorrect.** This blends the orientations that should remain distinct.
- **C · Incorrect.** This can reduce contrast while leaving the erroneous normals unchanged.
- **D · Correct.** Each face can keep its own orientation at the same geometric position.

</details>

### Q156

A coarse polygonal sphere looks smooth inside but its outline is angular. Which change directly improves the outline?

- **A.** Use more bits per color channel
- **B.** Subdivide the mesh and project new vertices onto the sphere
- **C.** Replace Gouraud with Phong shading alone
- **D.** Increase the specular exponent

<details>
<summary>Show answer and explanations</summary>

**Answer B · Subdivide the mesh and project new vertices onto the sphere**

- **A · Incorrect.** This reduces quantization in color gradients.
- **B · Correct.** More boundary segments approximate the curved silhouette.
- **C · Incorrect.** Interior lighting improves while the outline vertices remain fixed.
- **D · Incorrect.** This changes highlight width.

</details>

### Q157

A mesh has 120 triangles, 80 shared vertices and 9,600 shaded fragments. Assume one evaluation per face, unique vertex or fragment as appropriate. How many lighting evaluations occur for flat, Gouraud and Phong shading in that order?

- **A.** 80, 120, 9,600
- **B.** 120, 360, 9,600
- **C.** 120, 80, 120
- **D.** 120, 80, 9,600

<details>
<summary>Show answer and explanations</summary>

**Answer D · 120, 80, 9,600**

- **A · Incorrect.** This swaps face and vertex counts.
- **B · Incorrect.** This counts every triangle corner separately despite vertex reuse.
- **C · Incorrect.** This assigns one Phong evaluation per triangle.
- **D · Correct.** The counts follow faces, reused vertices and fragments respectively.

</details>

### Q158

When is the additional lighting work of Phong shading over Gouraud most pronounced with the same lighting formula?

- **A.** A few large triangles cover many fragments
- **B.** Only the number of depth bits increases
- **C.** Each triangle covers roughly one fragment
- **D.** The object is entirely clipped before rasterization

<details>
<summary>Show answer and explanations</summary>

**Answer A · A few large triangles cover many fragments**

- **A · Correct.** Many fragments share only a few vertex inputs.
- **B · Incorrect.** Storage precision alone does not increase the number of lighting samples.
- **C · Incorrect.** The number of fragment evaluations is small relative to the vertex count.
- **D · Incorrect.** No fragments remain for the lighting pass.

</details>

### Q159

A renderer must keep Gouraud shading. Which mesh change best helps it capture a small highlight at a known location?

- **A.** Add vertices near the expected highlight and compute suitable normals there
- **B.** Add vertices only in a distant dark region
- **C.** Remove vertices near the highlight
- **D.** Duplicate each existing vertex at its original position with identical attributes

<details>
<summary>Show answer and explanations</summary>

**Answer A · Add vertices near the expected highlight and compute suitable normals there**

- **A · Correct.** Lighting samples closer to the peak can capture its brightness.
- **B · Incorrect.** Those extra samples do not affect the highlighted triangle.
- **C · Incorrect.** This reduces sampling where lighting changes rapidly.
- **D · Incorrect.** The lighting sample positions remain unchanged.

</details>

### Q160

In a perspective projection, two endpoints have attribute values 0 and 1 and clip-space w values 1 and 2. At equal screen weights, what is the perspective-correct value using the weighted sum of attribute/w divided by the weighted sum of 1/w?

- **A.** 1/4
- **B.** 1/2
- **C.** 2/3
- **D.** 1/3

<details>
<summary>Show answer and explanations</summary>

**Answer D · 1/3**

- **A · Incorrect.** This is the numerator before division.
- **B · Incorrect.** This is the uncorrected screen-space average.
- **C · Incorrect.** This weights by w instead of its reciprocal.
- **D · Correct.** The numerator is 0.25 and the denominator is 0.75.

</details>

## Answer key

| Range | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| 001–010 | B | A | B | C | D | A | C | D | D | B |
| 011–020 | A | C | B | D | C | B | B | D | C | B |
| 021–030 | B | B | D | C | D | A | D | A | A | C |
| 031–040 | A | D | A | C | A | A | A | B | C | B |
| 041–050 | B | B | A | C | A | A | D | D | A | D |
| 051–060 | C | B | B | A | A | B | A | A | C | D |
| 061–070 | C | C | B | D | A | D | D | C | D | C |
| 071–080 | D | A | D | B | A | B | D | C | D | A |
| 081–090 | C | A | C | A | B | B | A | C | D | B |
| 091–100 | B | D | D | D | C | A | B | A | A | C |
| 101–110 | A | A | D | A | C | B | A | B | C | A |
| 111–120 | A | B | D | B | D | C | B | C | A | B |
| 121–130 | C | D | C | D | A | C | D | B | A | B |
| 131–140 | D | D | A | C | A | B | A | A | A | B |
| 141–150 | D | C | C | D | B | A | A | C | C | A |
| 151–160 | B | B | C | A | D | B | D | A | A | D |

## Technical references

### Light sources and surface effects

- [LearnOpenGL — Light casters](https://learnopengl.com/Lighting/Light-casters) covers source geometry, attenuation and spot cones.
- [Physically Based Rendering, 4th ed. — Area lights](https://pbr-book.org/4ed/Light_Sources/Area_Lights) illustrates how emitter size changes shadows.
- [Hobart and William Smith Colleges — Lights and materials](https://math.hws.edu/~bridgeman/courses/424/f25/inclass/0917-lighting.pdf) explains the lighting terms and their dependencies.

### Classification and culling

- [INFLIBNET • Visible surface detection](https://ebooks.inflibnet.ac.in/csp06/chapter/visible-surface-detection/)
- [Pace University • Classification, face normals and plane equations](https://csis.pace.edu/~marchese/CG/Lect9New/cg_l9new.htm)
- [TU Wien • Visibility determination and view-vector conventions](https://www.cg.tuwien.ac.at/courses/CG1/textblaetter/englisch/05%20Visibility%20Determination%20%28engl%29.pdf)

### Depth buffering

- [University of Texas at Austin, Lecture 20](https://www.cs.utexas.edu/~bajaj/graphics25/cs354/lect20.pdf#page=8) — Z-buffer representation, initialization and resolution.
- [UC Berkeley, depth interpolation](https://people.eecs.berkeley.edu/~sequin/CS184/TEXT/ScanAlg.html) — plane increments and span updates.
- [LSU, visibility](https://www.csc.lsu.edu/~jye/CSC4356/lectures/Lecture_13_Visibility.pdf#page=35) — precision and transparency limits.
- [LearnOpenGL, depth testing](https://learnopengl.com/Advanced-OpenGL/Depth-testing) — comparisons, depth writes, perspective precision and Z-fighting.

### Scan lines and area subdivision

- [INFLIBNET • Scan-line visibility and active flags](https://ebooks.inflibnet.ac.in/csp06/chapter/visible-surface-detection/)
- [University of Illinois Chicago • Warnock cases and termination](https://www.cs.uic.edu/~jbell/CourseNotes/ComputerGraphics/VisibleSurfaces.html)
- [IIT Delhi • Hidden surface elimination and subdivision diagrams](https://www.cse.iitd.ac.in/~pkalra/col781-2018/slides/hidden-jan18.pdf#page=36)

### Illumination models

- [University of Toronto · Phong reflectance notes](https://www.cs.toronto.edu/~jepson/csc2503/readings/Phong.pdf) — diffuse, ambient and specular terms.
- [LearnOpenGL · Basic lighting](https://learnopengl.com/Lighting/Basic-Lighting) — direction conventions, normals and reflection.
- [LearnOpenGL · Advanced lighting](https://learnopengl.com/Advanced-Lighting/Advanced-Lighting) — Blinn–Phong and halfway vectors.

### Polygon rendering

- [Western Washington University • Flat, Gouraud and Phong comparisons](https://facultyweb.cs.wwu.edu/~wehrwes/courses/csci480_20w/lectures/L22/L22.pdf)
- [University of Maryland • Face and vertex normals](https://www.cs.umd.edu/class/fall2019/cmsc425/handouts/CMSC425Nov5Meshes.pdf)
- [Bui Tuong Phong • Illumination for Computer Generated Pictures, 1975](https://people.computing.clemson.edu/~ekp/courses/dpa8090/assets/papers/Phong1975Shading.pdf)
- [University of Washington • Shading and Mach bands](https://courses.cs.washington.edu/courses/csep557/02sp/lectures/shading.pdf)

