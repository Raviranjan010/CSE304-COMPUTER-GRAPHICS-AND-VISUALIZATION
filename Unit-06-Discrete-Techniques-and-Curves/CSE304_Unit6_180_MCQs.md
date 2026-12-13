# CSE304 • Computer Graphics and Visualization
## Unit 6 — Discrete Techniques and Object Representation

**180 single-answer MCQs · 720 option explanations · 5 past-paper prompts with model answers**

[Past paper](#past-paper) · [Revision sheet](#revision-sheet) · [Practice](#practice) · [Answer key](#answer-key) · [References](#references)

**How to use this file** — Try each question before opening its explanation. In a plain-text editor, cover the lines below each set of options. For a timed diagnostic, attempt Q172–180 in 12 minutes before reading the notes. For a longer practice test, take Q006–010, Q036–040, Q066–070, Q092–096, Q112–116 and Q142–146. Allow 30 minutes. These are suggested practice times.

## Past paper

I could inspect **one** publicly posted [CSE304 end-term scan on Sharecodepoint](https://www.sharecodepoint.com/2018/05/cse304-computer-graphics-and.html) (second image). It shows the course code and title. The archive labels it LPU and dates the post 8 May 2018. The sitting date and official university provenance remain unconfirmed. The five entries below cover every prompt in that scan matching the supplied Unit 6 list. They are paraphrased, with original model answers. The scan contains written questions. **No original LPU multiple-choice paper was verified.** Q001–005 convert these prompts into MCQs. Q006–180 are original practice.

| Scan reference | Marks | Task | Practice |
|---|---:|---|---|
| Q1(i) | 2 | Define texture mapping | Q001 |
| Q1(j) | 2 | Define a B-spline curve | Q002 |
| Q6(a) | 10 | Compare ray tracing and rasterization using examples | Q003 |
| Q6(b)(i) | 5 | Explain texture mapping through an example | Q004 |
| Q6(b)(ii) | 5 | Present B-spline properties | Q005 |

**Pattern observed.** This 70-mark paper had ten compulsory two-mark prompts and five ten-mark questions with alternatives. Texture mapping and B-splines each appeared twice, first as definitions and then as applications or properties. Q6 offered a choice between the comparison and the two five-mark parts. The available marks matching this unit were therefore 4 + 10 = **14 out of 70**, not 24. One paper cannot establish current weightage, repeat rates or a forecast.

### Model answers

**Q1(i).** Texture mapping assigns surface points coordinates that select values from an image or function. A shader can use those values to vary colour across a polygon without adding geometry.

**Q1(j).** A B-spline curve is a piecewise polynomial curve formed by weighting control points with basis functions defined by a degree and a nondecreasing knot vector. Each basis function acts over a limited parameter interval.

**Q6(a).** Consider a shiny sphere over a checkerboard. A backward ray tracer shoots a ray from the eye through an image sample. It finds the closest valid hit, tests visibility toward each light and can trace a reflected ray to the checkerboard. A rasterizer projects triangles, determines which samples they cover, interpolates attributes and typically uses depth testing to keep visible fragments.

| Comparison | Ray tracing | Rasterization |
|---|---|---|
| Starting question | What does this ray hit? | Which samples does this primitive cover? |
| Visibility | Closest valid intersection for a camera ray | Typically a depth comparison per covered sample |
| Shadow example | Check the segment to the light for blockers | Compare with a light-space depth map |
| Reflection example | Follow a reflected ray, even off screen | Use a cube map, planar pass or another technique |
| Cost drivers | Rays, traversal, intersection work and bounces | Primitive count, coverage, overdraw and shading |

Both can texture the floor. A hybrid renderer can rasterize the primary view and trace reflections. Avoid claiming one technique is always faster.

**Q6(b)(i).** Put a printed label on a cylinder. Assign u by angle around the axis and v by normalized height. Duplicate the seam coordinates where u wraps from 1 to 0. Interpolate the coordinates at a visible sample, filter the image there, then use that colour in lighting. The label follows the can as it rotates. A colour map alone leaves the outline unchanged.

**Q6(b)(ii).** For an ordinary B-spline, (1) each nonempty span is polynomial of degree at most p, (2) basis weights are nonnegative and sum to one on the base domain, (3) each point lies in the convex hull of its active controls, (4) moving one control affects only its basis support, and (5) an interior knot of multiplicity r ≤ p guarantees at least C^(p−r) continuity. Clamping both ends gives endpoint interpolation.

### What to practise next

The [archived LPU course plan](https://www.scribd.com/document/325218273/Computer-Graphics) also covers recursive rays, spline construction and curve properties. The [Studocu course index](https://www.studocu.com/in/course/lovely-professional-university/computer-graphics-and-visualization/4455375) did not establish an additional readable dated paper. Use the following as study priorities inferred from the syllabus.

- **First pass** — Reproduce both short definitions and the comparison above. Give one example of local control and one of texture filtering.
- **Second pass** — Calculate a Bézier midpoint, an endpoint derivative, a knot count and a ray count without looking at the options.
- **Challenge pass** — Look for qualifiers such as *clamped*, *unit direction*, *including repeats*, *guaranteed* and *excluding shadow rays*. Filtering details, rational curves and acceleration techniques extend the core topics.

## Revision sheet

### Textures and recursive rays

- **Texel** means an image element in texture space. A pixel belongs to the output. Magnification spreads a small texture region over many pixels. Minification compresses many texels into one pixel and can cause shimmer.
- **Nearest** takes one texel. **Bilinear** interpolates across two rows and then between them. **Trilinear** blends two bilinear mip samples. **Anisotropic** filtering handles elongated footprints. A square 2ⁿ texture has n+1 levels including the base and 1×1.
- **Ray** P(t) = O + tD. Distance for t ≥ 0 is t times the length of D. For a plane through Q, t = ((Q−O)·N)/(D·N) when the denominator is nonzero. For a sphere with centre S and radius R, solve (O+tD−S)·(O+tD−S) = R².
- **Reflection** uses D − 2(D·N)N for a unit normal and incoming D. **Refraction** obeys n₁ sin θ₁ = n₂ sin θ₂, with angles from the normal. A required transmitted sine above 1 means total internal reflection.
- **Ray count** with two children per hit, root at 0 and final depth d, is 2^(d+1) − 1 before shadows. At d = 2, draw 1 + 2 + 4 = 7. Add shadow rays only for actual light tests.

```text
trace(ray, depth):
    hit = nearest valid intersection
    if no hit: return background
    colour = local lighting, testing visibility toward lights
    if depth reaches limit: return colour
    if reflective: add weighted trace(reflection, depth + 1)
    if transmissive and refraction exists: add weighted trace(transmission, depth + 1)
    return colour
```

### Curves and surfaces

| Cue | Rule | Common mistake |
|---|---|---|
| Interpolation vs approximation | Interpolation meets each prescribed datum. Approximation allows fitting error. | Control points need not be data points. |
| C⁰, C¹, C² | Match position, then also first derivative, then also second derivative. | G¹ needs aligned, same-direction nonzero tangents, allowing different lengths. |
| Cubic Hermite | Two endpoint positions and two endpoint derivatives specify the segment. | A natural cubic spline instead sets second derivatives to zero at the outer ends. |
| Bézier | N controls give nominal degree N−1. Weight i is binomial(n,i) tⁱ (1−t)^(n−i). | A special configuration can reduce actual degree. |
| Endpoint derivatives | n(P₁−P₀) and n(Pₙ−Pₙ₋₁) on [0,1]. | Divide by segment duration for physical velocity. |
| B-spline | N controls, degree p, order p+1, N+p+1 knot entries. | N counts points, not the final index. Count repeated knots. |
| Tensor product | A Bézier patch of bidegree (p,q) has (p+1)(q+1) controls. | For a B-spline surface this product bounds local activity, not total controls. |

**Worked checks**

1. A cubic Bézier at t = ½ uses weights (1,3,3,1)/8. With x controls 0, 2, 6, 8 the result is (0+6+18+8)/8 = 4. De Casteljau gives the same result by taking successive midpoints of adjacent controls.
2. Six cubic B-spline controls need ten knots. The vector [0,0,0,0,1,2,3,3,3,3] has three positive spans. Its simple interior knots guarantee C². Doubling an interior knot reduces the generic guarantee to C¹.
3. For a surface S(u,v), fix u to obtain a curve in v. At a regular point, normalize Sᵤ × Sᵥ for a unit normal. Reversing the cross product flips its orientation.

## Practice


- [Q001–005 · Past question adaptations](#past-question-adaptations)
- [Q006–035 · Texture mapping](#texture-mapping)
- [Q036–065 · Recursive ray tracing](#recursive-ray-tracing)
- [Q066–091 · Spline specification and fitting](#spline-specification-and-fitting)
- [Q092–111 · Spline surfaces](#spline-surfaces)
- [Q112–141 · Bézier curves](#bézier-curves)
- [Q142–171 · B-spline curves](#b-spline-curves)
- [Q172–180 · Mixed diagnostic](#mixed-diagnostic)

## Past question adaptations

### Q001 · Q1(i) adaptation • Which operation best defines ordinary image texture mapping?

- **A.** Use surface coordinates to sample image data for shading
- **B.** Keep the closest fragment in a depth buffer
- **C.** Subdivide every triangle into four
- **D.** Project all vertices onto the screen

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — Use surface coordinates to sample image data for shading**

- **A · Correct** — This associates image values with locations on a model.
- **B · Incorrect** — Depth testing resolves visibility.
- **C · Incorrect** — Subdivision refines geometry without assigning an image.
- **D · Incorrect** — Projection gives screen positions but supplies no texture data.

</details>

### Q002 · Q1(j) adaptation • Which description identifies a polynomial B-spline curve?

- **A.** A polyline forced through every control at every degree
- **B.** One global Bernstein polynomial basis regardless of knots
- **C.** Control points weighted by piecewise polynomial basis functions defined on knots
- **D.** A list of unconnected pixel positions

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — Control points weighted by piecewise polynomial basis functions defined on knots**

- **A · Incorrect** — Higher-degree B-splines generally miss internal controls.
- **B · Incorrect** — That describes the single Bézier case and omits general knot spans.
- **C · Correct** — Degree and knots determine how the weights vary across spans.
- **D · Incorrect** — Pixels alone specify neither a parameter nor basis functions.

</details>

### Q003 · Q6(a) adaptation • Which pair correctly compares the typical visibility queries?

- **A.** Only rasterization can render triangles.
- **B.** Ray tracing finds intersections along a sample ray. Rasterization finds samples covered by projected primitives.
- **C.** Only ray tracing can display a shadow.
- **D.** Ray tracing projects triangles first. Rasterization follows mirror rays by definition.

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — Ray tracing finds intersections along a sample ray. Rasterization finds samples covered by projected primitives.**

- **A · Incorrect** — A ray can intersect a triangle directly.
- **B · Correct** — The first follows a ray through the scene. The second starts with projected geometry.
- **C · Incorrect** — Rasterization can use a shadow map to test visibility from a light.
- **D · Incorrect** — These descriptions reverse the typical operations.

</details>

### Q004 · Q6(b)(i) adaptation • A label looks correct on a can until the camera moves. It then stays fixed on the screen. Which change would attach it to the can?

- **A.** Turn on depth testing alone
- **B.** Use the fragment’s window position as the sole lookup coordinate
- **C.** Use coordinates tied to the can, with u around its circumference and v along its height
- **D.** Increase the resolution of the screen image

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — Use coordinates tied to the can, with u around its circumference and v along its height**

- **A · Incorrect** — Depth controls which surface is visible, not how its label is placed.
- **B · Incorrect** — This reproduces the screen-fixed effect.
- **C · Correct** — The coordinates move with the cylinder and keep the label attached.
- **D · Incorrect** — More samples leave the screen anchoring unchanged.

</details>

### Q005 · Q6(b)(ii) adaptation • Which pair of properties holds for an ordinary polynomial B-spline on its standard domain?

- **A.** Degree always equals control count minus one and edits always act globally
- **B.** Mandatory passage through every control and uniform spacing of all knots
- **C.** Negative basis weights and unavoidable overshoot outside the control hull
- **D.** Local basis support and partition of unity

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — Local basis support and partition of unity**

- **A · Incorrect** — Those are typical of a single Bézier representation. Multi-span B-splines permit lower degree and local edits.
- **B · Incorrect** — Neither interpolation of all controls nor uniform spacing is required.
- **C · Incorrect** — Nonnegative normalized basis functions keep the curve in the hull.
- **D · Correct** — A basis has bounded knot support and the active weights sum to one.

</details>

## Texture mapping

### Q006 · A brick image supplies colour to an otherwise flat wall. What does ordinary colour texture mapping change directly?

- **A.** Camera focal length
- **B.** Silhouette geometry
- **C.** Surface colour at sampled locations
- **D.** Triangle count

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — Surface colour at sampled locations**

- **A · Incorrect** — The projection settings are independent of the colour lookup.
- **B · Incorrect** — Changing colour alone does not move boundary vertices.
- **C · Correct** — The shader looks up colour using surface coordinates.
- **D · Incorrect** — Sampling leaves the mesh topology intact.

</details>

### Q007 · What is a texel in a stored 2D image texture?

- **A.** One element of the texture array
- **B.** One mesh vertex
- **C.** One output pixel
- **D.** One texture coordinate pair

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — One element of the texture array**

- **A · Correct** — A texel stores a sample such as colour or a normal.
- **B · Incorrect** — Vertices carry attributes and need not correspond one-to-one to texels.
- **C · Incorrect** — A pixel can combine data from many texels.
- **D · Incorrect** — A coordinate is an address and may lie between texel centres.

</details>

### Q008 · Why can the same normalized UV layout generally address both 256² and 1024² versions of the same image?

- **A.** Resizing preserves every sampled colour exactly
- **B.** Both images contain equal texel counts
- **C.** UVs identify relative positions within the image
- **D.** UVs are measured in screen pixels

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — UVs identify relative positions within the image**

- **A · Incorrect** — Different resolutions can store different amounts of detail.
- **B · Incorrect** — The larger version has 16 times as many texels.
- **C · Correct** — The sampler converts relative coordinates according to the texture dimensions.
- **D · Incorrect** — Screen resolution is independent of normalized UVs.

</details>

### Q009 · Which mapping most naturally wraps a rectangular label once around the straight side of a circular can?

- **A.** Screen-space mapping
- **B.** Cylindrical mapping
- **C.** Single planar projection from the front
- **D.** Spherical latitude and longitude about the centre

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — Cylindrical mapping**

- **A · Incorrect** — The label would depend on the camera view.
- **B · Correct** — Angle around the axis gives one coordinate and height gives the other.
- **C · Incorrect** — Front and back can project to the same location.
- **D · Incorrect** — Latitude varies nonlinearly with height along a cylinder.

</details>

### Q010 · An Earth texture uses longitude for u. Why can two triangles sharing a geometric point need u near 0 and 1 respectively?

- **A.** The point must have two world positions
- **B.** The image must be monochrome
- **C.** The point lies at a UV seam
- **D.** A depth buffer requires two u values

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — The point lies at a UV seam**

- **A · Incorrect** — A single position can carry different per-face UVs.
- **B · Incorrect** — Seams arise from parameterization regardless of colour channels.
- **C · Correct** — The longitude wrap places adjacent regions at opposite edges of the image.
- **D · Incorrect** — Depth testing compares depth values independently of the UV seam.

</details>

### Q011 · What does inverse mapping do when texturing a rasterized triangle?

- **A.** Finds the texture location corresponding to an output sample
- **B.** Reflects all surface normals
- **C.** Reverses the stored colour channels
- **D.** Projects every texel forward onto the screen

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — Finds the texture location corresponding to an output sample**

- **A · Correct** — Each covered sample obtains an address from the surface mapping.
- **B · Incorrect** — Normal orientation determines shading and cannot identify a unique UV.
- **C · Incorrect** — Channel order concerns format conversion.
- **D · Incorrect** — Forward mapping distributes texture samples and can leave gaps.

</details>

### Q012 · With normalized repeat wrapping, which u is equivalent to −0.20 in the base tile?

- **A.** 0.20
- **B.** 0
- **C.** 0.80
- **D.** 1.20

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — 0.80**

- **A · Incorrect** — Taking the absolute value mirrors the negative interval.
- **B · Incorrect** — Clamping would stop at the left edge.
- **C · Correct** — Subtract floor(−0.20) = −1 to obtain 0.80.
- **D · Incorrect** — Removing one whole tile from 1.20 gives 0.20.

</details>

### Q013 · With mirrored repeat, where does u = 1.30 land in the base tile?

- **A.** 0.65
- **B.** 0.70
- **C.** 1
- **D.** 0.30

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — 0.70**

- **A · Incorrect** — Dividing by two rescales the coordinate without mirroring it.
- **B · Correct** — The second tile runs backwards, giving 2 − 1.30.
- **C · Incorrect** — Clamping stops at the upper edge.
- **D · Incorrect** — Ordinary repeat drops the integer part.

</details>

### Q014 · A normalized texture is sampled far beyond the right edge. Which mode extends the final column of texels horizontally?

- **A.** Clamp to edge
- **B.** Repeat
- **C.** Mirrored repeat
- **D.** Clamp to border with a distinct border colour

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — Clamp to edge**

- **A · Correct** — Out-of-range samples use edge texels.
- **B · Incorrect** — The image starts over at each tile boundary.
- **C · Incorrect** — Alternate tiles reverse the image.
- **D · Incorrect** — Far outside the image the sampler returns the chosen border colour.

</details>

### Q015 · A 16×16 icon fills 256×256 screen pixels with each texel covering many pixels. Which condition applies?

- **A.** Minification
- **B.** UV wrapping
- **C.** Mip level reduction as a requirement
- **D.** Magnification

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — Magnification**

- **A · Incorrect** — Minification occurs when many source samples fit within a smaller output footprint.
- **B · Incorrect** — A single enlarged copy needs no coordinate repetition.
- **C · Incorrect** — Choosing a coarser level would discard more detail.
- **D · Correct** — The image expands by a factor of 16 along each axis.

</details>

### Q016 · Which filter best preserves sharp square blocks when enlarging pixel art at an integer scale?

- **A.** A wide Gaussian blur
- **B.** Trilinear with linear sampling in each level
- **C.** Bilinear
- **D.** Nearest neighbour

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — Nearest neighbour**

- **A · Incorrect** — A wide kernel explicitly spreads colour across boundaries.
- **B · Incorrect** — The within-level interpolation still smooths boundaries.
- **C · Incorrect** — Neighbour blending introduces transition colours.
- **D · Correct** — Each lookup selects one texel, preserving sharp changes.

</details>

### Q017 · Four neighbouring scalar texels have lower row (0, 8) and upper row (4, 12). At local fractions x = ¼ and y = ½, what is the bilinear sample?

- **A.** 4
- **B.** 2
- **C.** 8
- **D.** 6

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — 4**

- **A · Correct** — Horizontal blends give 2 and 6, then their midpoint gives 4.
- **B · Incorrect** — This is only the lower-row blend.
- **C · Incorrect** — This selects the lower-right corner without interpolation.
- **D · Incorrect** — The equal average of all four assumes x = ½ too.

</details>

### Q018 · At an interior sample between four distinct texel centres in a 2D image, how many texels can contribute to standard bilinear filtering at one level?

- **A.** 4
- **B.** 2
- **C.** 8
- **D.** 1

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — 4**

- **A · Correct** — Two neighbours along each axis give 2 × 2 contributions.
- **B · Incorrect** — Two samples suffice along only one axis.
- **C · Incorrect** — Two bilinear samples across adjacent mip levels can use eight.
- **D · Incorrect** — One sample describes nearest-neighbour selection.

</details>

### Q019 · A distant checkerboard flickers as the camera moves. Each pixel covers dozens of checks. What is the best explanation?

- **A.** Undersampling during minification
- **B.** Insufficient polygon count as the sole possible cause
- **C.** Magnification of a single texel
- **D.** Loss of all texture coordinates

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — Undersampling during minification**

- **A · Correct** — High-frequency variation folds into visible false patterns without adequate filtering.
- **B · Incorrect** — Even a precisely projected flat plane can exhibit texture aliasing.
- **C · Incorrect** — The stated footprint covers many checks per pixel.
- **D · Incorrect** — Absent UV variation would typically show a constant lookup for a fixed UV.

</details>

### Q020 · How many levels are in a complete mip chain for a 512×512 image, counting the original and 1×1?

- **A.** 11
- **B.** 10
- **C.** 18
- **D.** 9

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — 10**

- **A · Incorrect** — An extra halving after 1×1 produces no smaller positive image.
- **B · Correct** — 512 = 2⁹, so levels 0 through 9 give ten images.
- **C · Incorrect** — Width and height halve together in each step.
- **D · Incorrect** — Nine counts halving steps and excludes one endpoint.

</details>

### Q021 · A 1024×512 texture is level 0. What are its dimensions at mip level 3?

- **A.** 256×128
- **B.** 128×512
- **C.** 64×32
- **D.** 128×64

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — 128×64**

- **A · Incorrect** — This is level 2.
- **B · Incorrect** — The height must also shrink at each of these steps.
- **C · Incorrect** — This is level 4.
- **D · Correct** — Divide both dimensions by 2³ = 8.

</details>

### Q022 · For a large square power-of-two image with constant bytes per texel and no padding, approximately how much extra memory does the full mip chain require beyond the original?

- **A.** 25%
- **B.** 100%
- **C.** 33.3%
- **D.** 133.3%

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — 33.3%**

- **A · Incorrect** — This counts only the first reduced level.
- **B · Incorrect** — A half-area series would add this much, but both dimensions halve.
- **C · Correct** — The added areas form ¼ + 1/16 + … ≈ ⅓ of the base.
- **D · Incorrect** — That is the approximate total including the base.

</details>

### Q023 · Two bilinear mip samples at levels 2 and 3 are 40 and 100. With linear blending at LOD 2.25, what is returned?

- **A.** 55
- **B.** 40
- **C.** 70
- **D.** 85

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — 55**

- **A · Correct** — The blend is 0.75 × 40 + 0.25 × 100.
- **B · Incorrect** — Selecting only the nearer mip level ignores the fractional blend.
- **C · Incorrect** — Equal weighting corresponds to LOD 2.5.
- **D · Incorrect** — Reversing the weights gives LOD 2.75.

</details>

### Q024 · A road recedes toward the horizon. Its projected pixel footprint in texture space is long and narrow. Which filtering approach best preserves detail across the narrow direction?

- **A.** Mirrored repeat
- **B.** Anisotropic filtering
- **C.** Nearest neighbour
- **D.** Isotropic filtering using only the longest dimension

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — Anisotropic filtering**

- **A · Incorrect** — Wrapping changes boundary addressing without filtering the footprint.
- **B · Correct** — It adapts sampling to unequal footprint lengths along different directions.
- **C · Incorrect** — One texel cannot summarize the long dimension.
- **D · Incorrect** — A broad symmetric footprint blurs detail along the short direction.

</details>

### Q025 · In a simple isotropic mip rule LOD = log₂(ρ), a pixel spans 8 base texels along each axis. Which level is selected?

- **A.** 8
- **B.** 6
- **C.** 3
- **D.** 4

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — 3**

- **A · Incorrect** — Eight is the linear footprint before taking the logarithm.
- **B · Incorrect** — This uses the footprint area of 64 instead of its side length.
- **C · Correct** — Three halvings reduce eight texels per side to one.
- **D · Incorrect** — Level 4 corresponds to a span of 16 texels per side.

</details>

### Q026 · Why can direct linear interpolation of u in screen space warp a receding textured polygon?

- **A.** The normals are unit length
- **B.** The texture lacks an alpha channel
- **C.** Perspective division makes u generally nonlinear in screen position
- **D.** All texture images must be square

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — Perspective division makes u generally nonlinear in screen position**

- **A · Incorrect** — Normal length concerns lighting calculations.
- **B · Incorrect** — Opacity data does not correct projective distortion.
- **C · Correct** — Interpolate u/w and 1/w in screen space, then divide the results.
- **D · Incorrect** — Non-square images support perspective-correct mapping too.

</details>

### Q027 · At an edge’s screen midpoint, endpoint pairs (u,w) are (0,1) and (1,3). What is the perspective-correct u?

- **A.** 0.25
- **B.** 0.75
- **C.** 0.50
- **D.** 1/6

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — 0.25**

- **A · Correct** — The ratio of averaged u/w to averaged 1/w is (1/6)/(2/3) = 1/4.
- **B · Incorrect** — Weighting by w instead of reciprocal w favours the farther endpoint.
- **C · Incorrect** — This is the uncorrected arithmetic mean of u.
- **D · Incorrect** — This is the interpolated numerator before division.

</details>

### Q028 · Under what condition is direct screen-space interpolation of arbitrary vertex UVs exact for a nondegenerate triangle under standard perspective correction?

- **A.** The texture is a power-of-two image
- **B.** The triangle is equilateral on screen
- **C.** All three clip-space w values are equal and nonzero
- **D.** All normals are equal

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — All three clip-space w values are equal and nonzero**

- **A · Incorrect** — Texture dimensions do not constrain projective weights.
- **B · Incorrect** — Projected shape alone does not guarantee equal w.
- **C · Correct** — The common reciprocal factor cancels in the interpolation ratio.
- **D · Incorrect** — A flat tilted triangle can still have varying depths.

</details>

### Q029 · Which technique simulates small bumps by using the slope of a scalar height field to perturb shading normals while keeping geometry fixed?

- **A.** True geometric displacement
- **B.** Colour mapping alone
- **C.** Height-based bump mapping
- **D.** Depth testing

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — Height-based bump mapping**

- **A · Incorrect** — Displacement moves surface points.
- **B · Incorrect** — Colour values alone do not define changes to the lighting normal.
- **C · Correct** — Local height differences determine the apparent tilt.
- **D · Incorrect** — Depth comparisons choose visible fragments.

</details>

### Q030 · A tangent-space normal map stores a direction encoded as RGB in [0,1]. Using 2c − 1 per channel, what does (0.5, 0.5, 1) decode to?

- **A.** (0, 0, −1)
- **B.** (0.5, 0.5, 1)
- **C.** (0, 0, 1)
- **D.** (1, 1, 1)

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — (0, 0, 1)**

- **A · Incorrect** — A negative z direction would require blue equal to zero.
- **B · Incorrect** — These are the stored values before decoding.
- **C · Correct** — Red and green map to zero and blue maps to positive one.
- **D · Incorrect** — Doubling the first two channels without subtracting one leaves them too large.

</details>

### Q031 · Which technique can change a sphere’s actual outline to show raised ridges when sufficient geometry is available?

- **A.** Geometric displacement mapping
- **B.** A roughness map alone
- **C.** Tangent-space normal mapping alone
- **D.** A colour map alone on an opaque sphere

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — Geometric displacement mapping**

- **A · Correct** — Offsets change the positions of surface points and potentially the silhouette.
- **B · Incorrect** — Roughness affects reflected highlight spread.
- **C · Incorrect** — Changing lighting normals leaves the boundary geometry fixed.
- **D · Incorrect** — Colour changes do not move the surface.

</details>

### Q032 · How is a conventional cube environment map sampled for a mirror-like surface?

- **A.** Use a reflected direction to choose a face and location
- **B.** Use the distance to the camera alone
- **C.** Choose the face with the most texels
- **D.** Use only the object’s fixed diffuse UVs

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — Use a reflected direction to choose a face and location**

- **A · Correct** — The direction identifies a point on one of six cube faces.
- **B · Incorrect** — Distance lacks angular information.
- **C · Incorrect** — Selection is directional and standard cube faces have equal dimensions.
- **D · Incorrect** — Fixed UVs cannot respond to changes in viewing direction by themselves.

</details>

### Q033 · What distinguishes a procedural 3D wood texture evaluated in object space from a stored 2D photograph?

- **A.** A function computes the pattern from local spatial coordinates
- **B.** It guarantees alias-free images
- **C.** It must move whenever the camera moves
- **D.** It must use a separate image for every triangle

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — A function computes the pattern from local spatial coordinates**

- **A · Correct** — Sampling the object’s interior can reveal consistent grain through a cut.
- **B · Incorrect** — A high-frequency function still requires appropriate sampling.
- **C · Incorrect** — Object-space positions remain fixed on the object under camera changes.
- **D · Incorrect** — A shared spatial function can cover the whole model.

</details>

### Q034 · A texture atlas shows colours from an adjacent sprite at tile edges when using bilinear filtering and mipmaps. Which fix most directly addresses this?

- **A.** Increase the depth buffer precision
- **B.** Increase the camera near distance
- **C.** Clamp only at the outer boundary of the entire atlas
- **D.** Add extruded edge padding and generate mip levels with tile boundaries in mind

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — Add extruded edge padding and generate mip levels with tile boundaries in mind**

- **A · Incorrect** — Depth precision does not control the texture filter’s neighbours.
- **B · Incorrect** — Changing clipping planes does not isolate atlas tiles.
- **C · Incorrect** — Internal sprite boundaries remain unprotected.
- **D · Correct** — The sample footprint then sees matching edge colours across the intended levels.

</details>

### Q035 · In linear RGB, a shader multiplies a base colour (0.8, 0.5, 1) by a sampled texture (0.5, 0.4, 0.25) component by component. What is the result?

- **A.** (1.3, 0.9, 1.25)
- **B.** (0.65, 0.45, 0.625)
- **C.** (0.4, 0.2, 0.25)
- **D.** (0.5, 0.4, 0.25)

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — (0.4, 0.2, 0.25)**

- **A · Incorrect** — These are sums before any clamping.
- **B · Incorrect** — This averages the two colours.
- **C · Correct** — Each output channel is the product of its two corresponding inputs.
- **D · Incorrect** — This replaces the base colour with the texture.

</details>

## Recursive ray tracing

### Q036 · In a pinhole camera, which path starts a backward ray trace for an image sample?

- **A.** Eye through the sample into the scene
- **B.** Light toward every surface
- **C.** Mirror toward a second object
- **D.** Hit point toward a light

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — Eye through the sample into the scene**

- **A · Correct** — The pinhole and sample determine the primary direction.
- **B · Incorrect** — This describes forward light tracing.
- **C · Incorrect** — A reflected path starts after the primary intersection.
- **D · Incorrect** — A shadow test requires an existing hit.

</details>

### Q037 · Which feature distinguishes classical Whitted tracing from first-hit ray casting with local shading?

- **A.** Using a camera projection
- **B.** Computing the first visible intersection
- **C.** Evaluating a local diffuse term
- **D.** Tracing reflected and transmitted rays recursively

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — Tracing reflected and transmitted rays recursively**

- **A · Incorrect** — A camera defines the view in both approaches.
- **B · Incorrect** — Both approaches need a visible surface.
- **C · Incorrect** — Local illumination is already available to ray casting.
- **D · Correct** — A child hit can supply colour to its parent.

</details>

### Q038 · For P(t) = O + tD with O = (1,2,3) and D = (2,0,−1), what is P(3)?

- **A.** (7,2,0)
- **B.** (6,0,−3)
- **C.** (3,2,2)
- **D.** (−5,2,6)

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — (7,2,0)**

- **A · Correct** — Adding (6,0,−3) to O gives this point.
- **B · Incorrect** — This is the displacement alone.
- **C · Incorrect** — This substitutes t = 1.
- **D · Incorrect** — This uses t = −3 and moves backwards.

</details>

### Q039 · A ray has direction (0,0,−2). How far from its origin is the point at t = 4?

- **A.** 4 units
- **B.** 2 units
- **C.** −8 units
- **D.** 8 units

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — 8 units**

- **A · Incorrect** — The parameter equals distance only for a unit direction here.
- **B · Incorrect** — This is the length of a single parameter step.
- **C · Incorrect** — The z displacement is signed, while distance is nonnegative.
- **D · Correct** — Distance is t times the direction length, or 4 × 2.

</details>

### Q040 · Opaque surfaces give candidate t values −2, 0.0001, 3 and 7. Which hit is visible if t must exceed 0.001?

- **A.** 0.0001
- **B.** −2
- **C.** 3
- **D.** 7

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — 3**

- **A · Incorrect** — It falls below the specified minimum.
- **B · Incorrect** — The point lies behind the origin.
- **C · Correct** — It is the smallest value above the cutoff.
- **D · Incorrect** — The nearer opaque hit at 3 hides this one.

</details>

### Q041 · A ray starts at (0,0,0) along +z with unit speed. A sphere has centre (0,0,5) and radius 2. What is the first hit parameter?

- **A.** 7
- **B.** 2
- **C.** 5
- **D.** 3

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — 3**

- **A · Incorrect** — This is the exit point.
- **B · Incorrect** — The radius is measured from the sphere centre.
- **C · Incorrect** — This reaches the centre inside the sphere.
- **D · Correct** — The equation (t−5)² = 4 gives 3 and 7, with 3 nearer.

</details>

### Q042 · For a nonzero ray direction, a sphere intersection quadratic has discriminant zero and root t = −4. What follows for t ≥ 0?

- **A.** The infinite line misses the sphere
- **B.** The ray crosses the sphere twice
- **C.** The line is tangent behind the ray origin
- **D.** A forward tangent hit occurs

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — The line is tangent behind the ray origin**

- **A · Incorrect** — A zero discriminant still gives one contact point.
- **B · Incorrect** — Two distinct crossings require a positive discriminant.
- **C · Correct** — A repeated root is tangency, and its negative sign excludes a forward hit.
- **D · Incorrect** — Tangency alone does not ensure a valid parameter.

</details>

### Q043 · A ray starts at z = 8 with direction (1,0,−2). At what t does it meet the plane z = 2?

- **A.** 6
- **B.** 3
- **C.** 4
- **D.** −3

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — 3**

- **A · Incorrect** — This is the change in z magnitude, which takes three steps.
- **B · Correct** — Solve 8 − 2t = 2.
- **C · Incorrect** — This reaches z = 0.
- **D · Incorrect** — This would move the ray to z = 14.

</details>

### Q044 · For a plane through Q with normal N, what if D·N = 0 and (Q−O)·N ≠ 0?

- **A.** There is a unique hit at t = 0
- **B.** The ray lies in the plane
- **C.** The ray is perpendicular to the plane
- **D.** The ray is parallel and off the plane

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — The ray is parallel and off the plane**

- **A · Incorrect** — The origin fails the plane equation.
- **B · Incorrect** — That also requires zero initial separation.
- **C · Incorrect** — A perpendicular direction would be parallel to N.
- **D · Correct** — The normal separation stays constant and nonzero.

</details>

### Q045 · What does a standard opaque shadow ray determine at a surface hit?

- **A.** Which surface the camera sees first
- **B.** The material’s refractive index
- **C.** The colour of a reflected object
- **D.** Whether a particular light is visible

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — Whether a particular light is visible**

- **A · Incorrect** — The primary ray establishes camera visibility.
- **B · Incorrect** — This is an input to transmission calculations.
- **C · Incorrect** — A reflection ray samples the mirror direction.
- **D · Correct** — An intervening opaque object blocks that direct contribution.

</details>

### Q046 · From a surface, a point light is 6 units away. A unit shadow ray finds its only opaque hit at t = 9. What happens?

- **A.** The hit becomes the light source
- **B.** The light is half blocked
- **C.** The light is unblocked
- **D.** The light is fully blocked

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — The light is unblocked**

- **A · Incorrect** — Intersecting geometry does not make it emissive.
- **B · Incorrect** — One point source has binary visibility under the stated model.
- **C · Correct** — The blocker lies beyond the finite segment to the light.
- **D · Incorrect** — A positive hit must also occur before the light.

</details>

### Q047 · Why can an opaque shadow query often stop sooner than a closest-hit query?

- **A.** Any valid blocker proves occlusion
- **B.** Shadow rays never intersect geometry
- **C.** All shadow rays have unit length
- **D.** The nearest blocker must be shaded first

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — Any valid blocker proves occlusion**

- **A · Correct** — The nearest blocker’s identity is irrelevant to binary visibility.
- **B · Incorrect** — They explicitly test geometry for obstruction.
- **C · Incorrect** — Their relevant interval depends on direction scaling and light distance.
- **D · Incorrect** — Visibility needs no blocker colour.

</details>

### Q048 · Tiny dark speckles appear where secondary rays immediately re-hit their starting surface. Which fix targets the cause?

- **A.** Use a small scale-aware origin offset toward the outgoing side
- **B.** Use a very large minimum t everywhere
- **C.** Increase the light intensity
- **D.** Increase recursion depth

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — Use a small scale-aware origin offset toward the outgoing side**

- **A · Correct** — This avoids numerical self-intersections while limiting missed nearby hits.
- **B · Incorrect** — That can skip genuine nearby blockers and cause light leaks.
- **C · Incorrect** — A false visibility test still reports a blocked light.
- **D · Incorrect** — More bounces can repeat the same error.

</details>

### Q049 · For incident direction D pointing toward a surface with unit normal N, which expression gives ideal reflection?

- **A.** D + 2(D·N)N
- **B.** D − (D·N)N
- **C.** −D
- **D.** D − 2(D·N)N

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — D − 2(D·N)N**

- **A · Incorrect** — Adding doubles the correction in the wrong direction and triples the original normal component.
- **B · Incorrect** — This removes the normal component and leaves a tangent vector.
- **C · Incorrect** — This reverses both tangent and normal components at oblique incidence.
- **D · Correct** — It reverses only the normal component.

</details>

### Q050 · A ray travels along (3,−4,0) and strikes a mirror with normal (0,1,0). Which outgoing vector preserves its length and gives reflection?

- **A.** (3,0,0)
- **B.** (3,4,0)
- **C.** (3,−4,0)
- **D.** (−3,4,0)

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — (3,4,0)**

- **A · Incorrect** — This discards the normal component and changes length.
- **B · Correct** — The y component changes sign while the tangent component stays fixed.
- **C · Incorrect** — This continues through the mirror.
- **D · Incorrect** — This sends the ray straight back along its incoming path.

</details>

### Q051 · Light travels from air (n₁ = 1) into glass (n₂ = 1.5) at 30° to the normal. What is sin θ₂?

- **A.** 1/2
- **B.** 3/4
- **C.** 1/3
- **D.** 2/3

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — 1/3**

- **A · Incorrect** — This preserves the incident angle despite unequal indices and oblique incidence.
- **B · Incorrect** — This inverts the index ratio.
- **C · Correct** — Snell’s law gives (1/1.5) sin 30° = 1/3.
- **D · Incorrect** — This omits the incident sine factor.

</details>

### Q052 · A glass-to-air ray has n₁ = 1.5, n₂ = 1 and sin θ₁ = 0.8. Which event occurs at an ideal interface?

- **A.** Complete absorption
- **B.** Total internal reflection
- **C.** Transmission at 90°
- **D.** Transmission toward the normal

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — Total internal reflection**

- **A · Incorrect** — The absence of a transmitted ray here follows from reflection, with no absorbing medium specified.
- **B · Correct** — Snell’s law would require sin θ₂ = 1.2, which is impossible.
- **C · Incorrect** — Grazing transmission requires a computed sine of exactly 1.
- **D · Incorrect** — Passing toward a lower index bends away when transmission is possible.

</details>

### Q053 · At a smooth air–glass boundary, what does the Fresnel reflectance describe?

- **A.** The distance to the next object
- **B.** The number of allowed recursive calls
- **C.** The transmitted ray direction alone
- **D.** The fraction of incident power reflected as a function of angle and indices

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — The fraction of incident power reflected as a function of angle and indices**

- **A · Incorrect** — An intersection test supplies that distance.
- **B · Incorrect** — The renderer chooses a depth or contribution limit.
- **C · Incorrect** — Snell’s law gives that direction.
- **D · Correct** — It determines the reflected share at the interface.

</details>

### Q054 · In a scene with an environment map, what should a mirror’s reflected ray normally return if it misses all objects?

- **A.** The camera’s original background sample
- **B.** Always black
- **C.** Environment radiance along the reflected direction
- **D.** The mirror’s surface normal

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — Environment radiance along the reflected direction**

- **A · Incorrect** — The reflected direction can differ from the camera direction.
- **B · Incorrect** — This ignores the potentially bright environment.
- **C · Correct** — The miss samples distant surroundings seen in the mirror.
- **D · Incorrect** — A normal describes orientation and is not incoming light.

</details>

### Q055 · A tracer uses C = C\_local + kᵣC\_reflected + kₜC\_transmitted. For one channel the local, reflected and transmitted values are 0.2, 0.8 and 0.4, with weights 0.5 and 0.25. What is C?

- **A.** 1.40
- **B.** 0.70
- **C.** 0.50
- **D.** 0.60

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — 0.70**

- **A · Incorrect** — This adds all three colours without applying the weights.
- **B · Correct** — Compute 0.2 + 0.5 × 0.8 + 0.25 × 0.4.
- **C · Incorrect** — This includes both child terms but drops local shading.
- **D · Incorrect** — This omits the transmitted contribution of 0.10.

</details>

### Q056 · Two facing perfect mirrors keep sending a ray back and forth. Which rule guarantees a finite recursion chain even if weights stay at 1?

- **A.** Stop only when the path weight falls below 0.01
- **B.** Stop only on a miss
- **C.** Enforce a finite maximum bounce count
- **D.** Normalize every direction

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — Enforce a finite maximum bounce count**

- **A · Incorrect** — Unit weights never cross that threshold.
- **B · Incorrect** — The mirrors can keep producing hits.
- **C · Correct** — The counter advances even when energy stays constant.
- **D · Incorrect** — Unit directions have no effect on how many bounces occur.

</details>

### Q057 · One primary ray is at depth 0. Every ray at depths 0–2 spawns one reflected and one transmitted ray. Depth 3 spawns none. How many rays are traced excluding shadows?

- **A.** 7
- **B.** 14
- **C.** 8
- **D.** 15

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — 15**

- **A · Incorrect** — This stops after depth 2.
- **B · Incorrect** — This omits the primary ray.
- **C · Incorrect** — This counts only depth 3.
- **D · Correct** — The four levels contain 1 + 2 + 4 + 8 rays.

</details>

### Q058 · One primary ray hits a mirror, its reflected ray hits a matte wall, and both hits test three point lights each. With no other rays, how many rays are traced in total?

- **A.** 2
- **B.** 8
- **C.** 6
- **D.** 5

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — 8**

- **A · Incorrect** — This omits all visibility queries.
- **B · Correct** — There are two viewing-path rays and 2 × 3 shadow rays.
- **C · Incorrect** — This counts only shadow tests.
- **D · Incorrect** — This counts both viewing-path rays but tests lights at only one hit.

</details>

### Q059 · A renderer starts with path weight 1, multiplies by 0.5 per reflection and stops when the weight is strictly below 0.1. At which reflection is the cutoff first reached?

- **A.** Fifth
- **B.** Second
- **C.** Fourth
- **D.** Third

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — Fourth**

- **A · Incorrect** — The fourth weight already satisfied the stopping test.
- **B · Incorrect** — The second weight is 0.25.
- **C · Correct** — The weights are 0.5, 0.25, 0.125 and 0.0625.
- **D · Incorrect** — The third weight of 0.125 still exceeds 0.1.

</details>

### Q060 · A camera renders 800 × 600 pixels with four primary samples per pixel. How many primary rays are generated?

- **A.** 1,920,000
- **B.** 480,000
- **C.** 120,000
- **D.** 7,680,000

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — 1,920,000**

- **A · Correct** — Multiply 800 × 600 × 4.
- **B · Incorrect** — This assumes one sample per pixel.
- **C · Incorrect** — This divides the pixel count by four.
- **D · Incorrect** — This assumes a 4 × 4 grid of sixteen samples per pixel.

</details>

### Q061 · What best reduces jagged opaque silhouettes in a basic single-sample ray tracer?

- **A.** Trace more shadow rays from the same hit
- **B.** Normalize all camera directions
- **C.** Increase mirror bounce depth
- **D.** Average several well-distributed subpixel samples

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — Average several well-distributed subpixel samples**

- **A · Incorrect** — Those samples refine lighting, while the same camera hit remains.
- **B · Incorrect** — Direction scaling leaves the sampled lines unchanged.
- **C · Incorrect** — This improves reflected paths while leaving primary coverage unchanged.
- **D · Correct** — Different rays estimate how much of the pixel the object covers.

</details>

### Q062 · Which change can produce a physical penumbra around a blocker under direct illumination?

- **A.** Increase the point light’s brightness
- **B.** Sample different positions across an area light and average visibility
- **C.** Add another mirror bounce
- **D.** Repeat the same exact ray to a point light

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — Sample different positions across an area light and average visibility**

- **A · Incorrect** — Intensity alone does not give the source spatial extent.
- **B · Correct** — A blocker may hide only part of the emitter.
- **C · Incorrect** — An extra reflected path does not sample the light’s area.
- **D · Incorrect** — Identical visibility tests give the same binary result.

</details>

### Q063 · A ray misses the bounding box of a BVH node. What can the tracer safely skip if the bounds are correct?

- **A.** Nothing until each triangle is tested
- **B.** Only the nearest primitive in the subtree
- **C.** Every primitive in that subtree
- **D.** Every primitive in the whole scene

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — Every primitive in that subtree**

- **A · Incorrect** — Conservative bounds already rule out intersections there.
- **B · Incorrect** — The same exclusion holds for all enclosed primitives.
- **C · Correct** — All descendants lie within the missed volume.
- **D · Incorrect** — Other branches outside this node may still be hit.

</details>

### Q064 · A brute-force tracer tests each of R primary rays against all N objects, with constant cost per test. What is the total intersection-test complexity?

- **A.** Θ(RN)
- **B.** Θ(N²)
- **C.** Θ(R + N)
- **D.** Θ(R log N)

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — Θ(RN)**

- **A · Correct** — Each ray performs N tests, repeated R times.
- **B · Incorrect** — This assumes R scales like N, which the problem does not require.
- **C · Incorrect** — This would visit all objects just once across the entire image.
- **D · Incorrect** — The stated algorithm performs a full scan without hierarchical pruning.

</details>

### Q065 · Which effect is generally missing from a classic Whitted tracer limited to direct lighting, ideal reflection and refraction, with no indirect diffuse model?

- **A.** A hard shadow from a point light
- **B.** Red colour bleeding from a matte wall onto a matte floor
- **C.** A transparent sphere bending the background
- **D.** A mirror showing another mirror

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — Red colour bleeding from a matte wall onto a matte floor**

- **A · Incorrect** — A single opaque visibility test can produce this effect.
- **B · Correct** — This requires a diffuse-to-diffuse indirect light path.
- **C · Incorrect** — Transmission rays account for refractive bending.
- **D · Incorrect** — Successive specular reflection rays can sample this path.

</details>

## Spline specification and fitting

### Q066 · A camera must visit each marked position at its specified time tᵢ. What constraint expresses this requirement?

- **A.** C(tᵢ) lies inside the data hull
- **B.** C′(tᵢ) = Pᵢ
- **C.** C(tᵢ) = Pᵢ for every i
- **D.** C passes through only the first and last marks

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — C(tᵢ) = Pᵢ for every i**

- **A · Incorrect** — A point inside the hull can still miss the mark.
- **B · Incorrect** — The derivative describes velocity, so this sets no position directly.
- **C · Correct** — Interpolation fixes the position at each listed time.
- **D · Incorrect** — This leaves every intermediate visit unfulfilled.

</details>

### Q067 · A pen tablet records hundreds of slightly noisy points. Which strategy best suppresses jitter while retaining the overall stroke?

- **A.** Evaluate the same interpolant at more parameter values
- **B.** Join consecutive samples with straight lines
- **C.** Fit an approximating spline with a smoothness penalty
- **D.** Interpolate every jittery point exactly

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — Fit an approximating spline with a smoothness penalty**

- **A · Incorrect** — More evaluations refine its display but preserve the underlying jitter.
- **B · Incorrect** — Every measurement survives and the joins can introduce sharp corners.
- **C · Correct** — The fit trades small position errors against excessive bending.
- **D · Incorrect** — All recorded deviations remain at the sample times.

</details>

### Q068 · Which statement about an approximating curve is accurate?

- **A.** It may pass through selected controls
- **B.** It must avoid every control point
- **C.** It must pass through every control point
- **D.** It must be a single straight line

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — It may pass through selected controls**

- **A · Correct** — Endpoint constraints can enforce exact contact while other controls guide shape.
- **B · Incorrect** — Approximation permits contact, including accidental intersections.
- **C · Incorrect** — That stronger requirement describes interpolation of those points.
- **D · Incorrect** — Piecewise nonlinear curves can also approximate data.

</details>

### Q069 · Why use a piecewise cubic spline as the number of samples grows?

- **A.** It reduces the whole curve to four scalar coefficients
- **B.** The polynomial degree per span can stay at three
- **C.** It always eliminates overshoot
- **D.** It guarantees entirely local edits for every spline family

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — The polynomial degree per span can stay at three**

- **A · Incorrect** — Each scalar cubic piece has four coefficients before constraints.
- **B · Correct** — Extra intervals add pieces while the local polynomial degree stays bounded.
- **C · Incorrect** — Some cubic interpolants still overshoot, particularly near steep changes.
- **D · Incorrect** — A natural cubic interpolant can couple distant pieces through its global solve.

</details>

### Q070 · In a piecewise polynomial spline, what is a knot?

- **A.** A vertex that must lie on the rendered curve
- **B.** A tangent vector at a control point
- **C.** An intersection between two visible branches
- **D.** A parameter value marking a potential piece boundary

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — A parameter value marking a potential piece boundary**

- **A · Incorrect** — A knot is a parameter value, while a vertex has spatial coordinates.
- **B · Incorrect** — A tangent describes direction and rate of change.
- **C · Incorrect** — A simple curve without self-intersections can still have many knots.
- **D · Correct** — Knots divide the parameter domain and can repeat.

</details>

### Q071 · Which form directly specifies a parametric space curve with a single independent variable?

- **A.** C(t) = (x(t), y(t), z(t))
- **B.** x² + y² + z² = 1
- **C.** S(u,v) = (u,v,u+v)
- **D.** z = x² + y²

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — C(t) = (x(t), y(t), z(t))**

- **A · Correct** — One value of t gives one three-dimensional position.
- **B · Incorrect** — This implicit equation defines a sphere surface.
- **C · Incorrect** — Two independent parameters here sweep out a plane.
- **D · Incorrect** — Independent x and y specify a paraboloid surface.

</details>

### Q072 · In C(t) = Σ bᵢ(t)Pᵢ, what do the blending functions bᵢ(t) supply?

- **A.** The coordinates of the control points
- **B.** The arc length from the start
- **C.** Scalar weights for the control points
- **D.** The number of curve segments

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — Scalar weights for the control points**

- **A · Incorrect** — Those coordinates are stored in Pᵢ.
- **B · Incorrect** — Arc length requires integrating speed in a general parameterization.
- **C · Correct** — Each function determines how much its point contributes at t.
- **D · Incorrect** — The pieces depend on the chosen basis and parameter intervals, not a sampled weight.

</details>

### Q073 · Two segments meet at the same point. Their incoming and outgoing derivatives are (1,0) and (0,1). What is the highest parametric continuity there?

- **A.** C⁰
- **B.** C²
- **C.** C¹
- **D.** Discontinuous in position

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — C⁰**

- **A · Correct** — The position agrees, but the right-angle turn breaks derivative continuity.
- **B · Incorrect** — Second-order continuity also requires first-order continuity.
- **C · Incorrect** — The first derivatives point in different directions.
- **D · Incorrect** — A sharp corner still has a shared point.

</details>

### Q074 · At a shared endpoint the derivatives in the direction of travel are (2,4) and (3,6). Which statement holds?

- **A.** C¹ holds
- **B.** Even G¹ fails
- **C.** C² holds
- **D.** G¹ holds but C¹ fails

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — G¹ holds but C¹ fails**

- **A · Incorrect** — Matching direction alone leaves the magnitudes unequal.
- **B · Incorrect** — Both vectors are nonzero and positive multiples.
- **C · Incorrect** — C² requires equal first derivatives before testing second derivatives.
- **D · Correct** — The second vector is 1.5 times the first, preserving direction while changing speed.

</details>

### Q075 · At a shared endpoint, nonzero derivatives in travel order are (1,2) and (−2,−4). Why does oriented G¹ fail?

- **A.** The path reverses direction
- **B.** G¹ always requires equal speeds
- **C.** Their tangent lines are perpendicular
- **D.** Their positions must differ

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — The path reverses direction**

- **A · Correct** — The multiplier is negative, whereas oriented G¹ requires a positive scale.
- **B · Incorrect** — Positive rescaling is permitted for G¹.
- **C · Incorrect** — The vectors are collinear and have dot product −10.
- **D · Incorrect** — Different derivatives are possible at the same endpoint.

</details>

### Q076 · At a join, positions and first derivatives agree but the second derivatives are (0,3) and (0,5). What is the highest C continuity?

- **A.** C¹
- **B.** C⁰ only
- **C.** C²
- **D.** C³

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — C¹**

- **A · Correct** — Only the derivatives through order one match.
- **B · Incorrect** — Equal first derivatives already establish the next level.
- **C · Incorrect** — The unequal second components violate second-derivative equality.
- **D · Incorrect** — Third-order continuity requires all lower orders, including C².

</details>

### Q077 · If the curve parameter is physical time, which triplet must remain continuous at a C² join?

- **A.** Position, speed and jerk only
- **B.** Position, direction and constant speed throughout the path
- **C.** Velocity, acceleration and jerk with a possible position jump
- **D.** Position, velocity and acceleration

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — Position, velocity and acceleration**

- **A · Incorrect** — Speed omits direction and jerk is the third derivative.
- **B · Incorrect** — C² allows the speed to vary smoothly over time.
- **C · Incorrect** — A position jump defeats even C⁰ and jerk continuity exceeds C².
- **D · Correct** — These are the value and first two derivatives with respect to time.

</details>

### Q078 · For a regular curve, which additional geometric quantity must match at a G² join after oriented tangent continuity is established?

- **A.** Third derivative with respect to time
- **B.** Parameter speed
- **C.** Curvature vector with respect to arc length
- **D.** Total lengths of adjacent segments

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — Curvature vector with respect to arc length**

- **A · Incorrect** — This concerns higher-order motion and depends on timing.
- **B · Incorrect** — Speed can change under reparameterization without changing shape.
- **C · Correct** — G² matches the bending of the geometric path independently of traversal speed.
- **D · Incorrect** — Long and short arcs of the same circle can join smoothly.

</details>

### Q079 · Which data uniquely determine a standard cubic Hermite segment on [0,1]?

- **A.** Only the two endpoint positions
- **B.** Only the two first derivatives at the endpoints
- **C.** One endpoint and its first two derivatives
- **D.** Two endpoint positions and their two first-derivative vectors

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — Two endpoint positions and their two first-derivative vectors**

- **A · Incorrect** — Many cubics share the same endpoints but differ in slope.
- **B · Incorrect** — Even translating a solution would preserve these derivatives.
- **C · Incorrect** — These three conditions leave the cubic coefficient free.
- **D · Correct** — Four independent vector conditions fix the four vector coefficients.

</details>

### Q080 · What is the smallest polynomial degree that can satisfy arbitrary independent scalar values and first derivatives at two distinct endpoints?

- **A.** 3
- **B.** 4
- **C.** 1
- **D.** 2

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — 3**

- **A · Correct** — A cubic has four coefficients and the four Hermite conditions determine them uniquely.
- **B · Incorrect** — A quartic has five coefficients, so it exceeds the minimum.
- **C · Incorrect** — Two coefficients can fit two values but leave no slope freedom.
- **D · Incorrect** — Three coefficients cannot generally satisfy four independent conditions.

</details>

### Q081 · For C(t) = at³ + bt² + ct + d with C(0) = 5 and C′(0) = −2, find (c,d).

- **A.** (−2,5)
- **B.** (−1,5)
- **C.** (−2,0)
- **D.** (5,−2)

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — (−2,5)**

- **A · Correct** — At zero only d remains in C and only c remains in C′.
- **B · Incorrect** — The factor of two belongs to the quadratic term after differentiation.
- **C · Incorrect** — A zero constant term would put the start at zero.
- **D · Incorrect** — The position and derivative roles are reversed.

</details>

### Q082 · Which cubic Hermite basis function multiplies the starting position on [0,1]?

- **A.** 2t³ − 3t² + 1
- **B.** −2t³ + 3t²
- **C.** t³ − 2t² + t
- **D.** t³ − t²

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — 2t³ − 3t² + 1**

- **A · Correct** — It starts at one, ends at zero and has zero slope at both ends.
- **B · Incorrect** — This rises from zero to one and weights the ending position.
- **C · Incorrect** — Its initial slope is one, so it weights the initial derivative.
- **D · Incorrect** — Its final slope is one, so it weights the final derivative.

</details>

### Q083 · A scalar Hermite cubic on [0,1] has endpoint values 2 and 10 and endpoint derivatives 4 and 0. What is C(0.5)?

- **A.** 8
- **B.** 6.5
- **C.** 6
- **D.** 5.5

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — 6.5**

- **A · Incorrect** — The starting derivative receives weight 1/8 here, not 1/2.
- **B · Correct** — Midpoint weights give (2+10)/2 + (4−0)/8 = 6.5.
- **C · Incorrect** — Averaging the endpoints drops the nonzero starting derivative.
- **D · Incorrect** — This subtracts the starting derivative contribution instead of adding it.

</details>

### Q084 · A segment lasts 3 seconds. Its local parameter is u = (t − t₀)/3. If initial physical velocity is 4 units/s, what initial derivative dC/du enters the normalized Hermite formula?

- **A.** 4
- **B.** 12
- **C.** 4/3
- **D.** 3

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — 12**

- **A · Incorrect** — This retains the derivative per second instead of per unit u.
- **B · Correct** — The chain rule gives dC/du = (dC/dt)(dt/du) = 4 × 3.
- **C · Incorrect** — Division converts a local derivative back to physical velocity, the reverse operation.
- **D · Incorrect** — This is the duration alone and omits the physical velocity.

</details>

### Q085 · Two Hermite pieces share a position. Their local end and start derivatives are 6 and 9, and durations are 2 and 3 seconds respectively. Are they C¹ in physical time?

- **A.** No, because 6 differs from 9
- **B.** No, because durations must match
- **C.** Yes, both physical velocities are 3
- **D.** Yes, because sharing a position always suffices

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — Yes, both physical velocities are 3**

- **A · Incorrect** — These quantities refer to differently scaled local parameters.
- **B · Incorrect** — Unequal durations work when the local derivatives scale proportionally.
- **C · Correct** — Dividing each local derivative by its duration produces 6/2 = 9/3.
- **D · Incorrect** — A shared position establishes C⁰ alone, so the velocities still need checking.

</details>

### Q086 · For a standard uniform Catmull–Rom spline with unit parameter spacing, Pᵢ₋₁ = (1,2) and Pᵢ₊₁ = (7,6). What tangent is used at Pᵢ?

- **A.** (−3,−2)
- **B.** (6,4)
- **C.** (4,4)
- **D.** (3,2)

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — (3,2)**

- **A · Incorrect** — Reversing the subtraction flips the direction of travel.
- **B · Incorrect** — This omits the division by the two parameter intervals.
- **C · Incorrect** — Averaging the neighbors gives their midpoint, not a tangent.
- **D · Correct** — The centered difference is [(7,6) − (1,2)]/2.

</details>

### Q087 · How many scalar polynomial coefficients are present before applying constraints in a piecewise cubic interpolant through 7 distinct ordered x-values with one piece per gap?

- **A.** 18
- **B.** 24
- **C.** 28
- **D.** 6

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — 24**

- **A · Incorrect** — A cubic includes a constant term as well as three nonconstant terms.
- **B · Correct** — Six gaps each require four scalar coefficients.
- **C · Incorrect** — This counts one piece per data point rather than per gap.
- **D · Incorrect** — This counts intervals without accounting for coefficients per interval.

</details>

### Q088 · Five scalar cubic pieces interpolate their prescribed values at both ends. First and second derivatives match at the four internal joins. How many more independent conditions are needed for uniqueness?

- **A.** 10
- **B.** 0
- **C.** 2
- **D.** 4

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — 2**

- **A · Incorrect** — Ten ignores the eight derivative equations already imposed.
- **B · Incorrect** — Interpolation and interior smoothness still leave boundary freedom.
- **C · Correct** — There are 20 unknowns, 10 endpoint equations and 8 derivative equations, leaving two.
- **D · Incorrect** — Four counts the internal joins, each of which has already provided two derivative conditions.

</details>

### Q089 · Which boundary conditions define a natural cubic interpolating spline S on [a,b]?

- **A.** S(a) = S(b) = 0
- **B.** S″(a) = S″(b) = 0
- **C.** S″(x) = 0 everywhere
- **D.** S′(a) = S′(b) = 0

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — S″(a) = S″(b) = 0**

- **A · Incorrect** — Endpoint values come from the data and need not vanish.
- **B · Correct** — The natural condition imposes zero second derivative at each outer endpoint.
- **C · Incorrect** — This would force the smooth spline to be a straight line throughout.
- **D · Incorrect** — These prescribe horizontal end tangents, a special clamped choice.

</details>

### Q090 · An animation specifies initial and final velocities as well as positions. Which classical cubic spline boundary choice directly incorporates those velocities?

- **A.** Natural endpoint conditions
- **B.** Clamped endpoint conditions
- **C.** Not-a-knot conditions
- **D.** Periodic endpoint conditions

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — Clamped endpoint conditions**

- **A · Incorrect** — Zero second derivatives leave the endpoint velocities to be determined.
- **B · Correct** — This prescribes first derivatives at the two ends of the interpolation interval.
- **C · Incorrect** — These merge polynomial pieces across the first and last interior joins by matching third derivatives.
- **D · Incorrect** — Matching end derivatives to each other does not prescribe arbitrary independent velocities.

</details>

### Q091 · For points (0,0), (3,0), (3,4), what normalized parameter belongs to the middle point under chord-length parameterization on [0,1]?

- **A.** 4/7
- **B.** 3/7
- **C.** 1/2
- **D.** 3/5

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — 3/7**

- **A · Incorrect** — This is the second chord’s fraction, measuring the remaining interval.
- **B · Correct** — The first chord is 3 and the full polygonal length is 3 + 4 = 7.
- **C · Incorrect** — Uniform spacing gives equal parameter intervals despite unequal chord lengths.
- **D · Incorrect** — Five is the direct endpoint distance, which skips the bend.

</details>

## Spline surfaces

### Q092 · How many independent parameters locate a point on an ordinary regular spline surface in 3D?

- **A.** Four
- **B.** Three
- **C.** One
- **D.** Two

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — Two**

- **A · Incorrect** — Four homogeneous coordinates can represent a position but do not give four independent surface parameters.
- **B · Incorrect** — Three counts the output coordinates in space.
- **C · Incorrect** — One varying parameter traces a curve.
- **D · Correct** — A pair (u,v) maps to a position (x,y,z).

</details>

### Q093 · In a polynomial tensor-product patch, how is the coefficient of control point Pᵢⱼ formed from the directional bases?

- **A.** Nᵢ(u) Mⱼ(v)
- **B.** Nᵢ(u) − Mⱼ(v)
- **C.** Nᵢ(u) / Mⱼ(v)
- **D.** Nᵢ(u) + Mⱼ(v)

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — Nᵢ(u) Mⱼ(v)**

- **A · Correct** — The product gives influence in both directions and the products sum to one for normalized bases.
- **B · Incorrect** — The difference can turn negative even for nonnegative bases.
- **C · Incorrect** — Division fails wherever the second basis vanishes.
- **D · Incorrect** — Adding lets a point contribute even where one factor vanishes.

</details>

### Q094 · How many control points define one standard bicubic tensor-product Bézier patch?

- **A.** 8
- **B.** 9
- **C.** 12
- **D.** 16

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — 16**

- **A · Incorrect** — Adding the two counts misses the grid of pairs.
- **B · Incorrect** — A 3 × 3 net defines a biquadratic patch.
- **C · Incorrect** — A 3 × 4 net is quadratic in one direction.
- **D · Correct** — Four controls in each direction give 4 × 4.

</details>

### Q095 · A single Bézier patch has 5 controls along u and 3 along v. What is its bidegree (u,v)?

- **A.** (4,2)
- **B.** (14,14)
- **C.** (5,3)
- **D.** (2,4)

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — (4,2)**

- **A · Correct** — Subtract one from each directional count.
- **B · Incorrect** — Fifteen controls form a grid, not fifteen controls along each axis.
- **C · Incorrect** — These are the orders, each one above the degree.
- **D · Incorrect** — This swaps the two parameter directions.

</details>

### Q096 · For a rectangular Bézier net Pᵢⱼ with i = 0…3 along u and j = 0…2 along v, what is S(1,0)?

- **A.** P₃₀
- **B.** P₀₃
- **C.** P₀₀
- **D.** P₃₂

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — P₃₀**

- **A · Correct** — At u = 1 the last u basis survives and at v = 0 the first v basis survives.
- **B · Incorrect** — The second index cannot exceed 2.
- **C · Incorrect** — This corner corresponds to (0,0).
- **D · Incorrect** — This corner corresponds to (1,1).

</details>

### Q097 · Which control points determine the Bézier boundary S(0,v) when i indexes u and j indexes v?

- **A.** All P₀ⱼ
- **B.** All Pᵢ₀
- **C.** All interior controls
- **D.** Only P₀₀

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — All P₀ⱼ**

- **A · Correct** — At u = 0 only the i = 0 Bernstein basis survives, while v varies.
- **B · Incorrect** — These define S(u,0), the other edge from the origin.
- **C · Incorrect** — Their u factors vanish on this edge.
- **D · Incorrect** — A single corner fixes just the starting position of this edge.

</details>

### Q098 · A Bézier patch has bidegree (2,3). With u fixed at 0.4, how is the resulting isoparametric curve naturally represented?

- **A.** A cubic Bézier curve in v
- **B.** A quadratic curve in u
- **C.** A single point
- **D.** A degree-five curve in v

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — A cubic Bézier curve in v**

- **A · Correct** — Blending along u leaves four effective controls for the cubic v basis.
- **B · Incorrect** — Fixing u removes its variation entirely.
- **C · Incorrect** — A point would require fixing v as well for a general patch.
- **D · Incorrect** — The constant u factors do not increase the degree in v.

</details>

### Q099 · A bilinear patch has corner heights 0, 4, 8 and 12. What is the height at (0.5,0.5)?

- **A.** 24
- **B.** 3
- **C.** 12
- **D.** 6

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — 6**

- **A · Incorrect** — The raw sum ignores the interpolation weights.
- **B · Incorrect** — Dividing by eight averages twice as many values as there are corners.
- **C · Incorrect** — This halves the sum only once, omitting the second averaging step.
- **D · Correct** — Each corner has weight 0.25, so the height is 24/4.

</details>

### Q100 · In a bilinear patch, only P₁₁ has nonzero height, equal to 20. What is the height at u = 0.25, v = 0.8?

- **A.** 1
- **B.** 4
- **C.** 5
- **D.** 12

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — 4**

- **A · Incorrect** — This uses u(1 − v), which weights P₁₀.
- **B · Correct** — The P₁₁ weight is uv, giving 20 × 0.25 × 0.8.
- **C · Incorrect** — This uses u alone, effectively setting v to 1.
- **D · Incorrect** — This uses (1 − u)v, which weights P₀₁.

</details>

### Q101 · All control points of a polynomial Bézier patch have z between 2 and 7. Which statement holds over the unit parameter square?

- **A.** The patch must attain both 2 and 7
- **B.** Some heights must exceed 7
- **C.** Every surface height lies in [2,7]
- **D.** Every height equals 4.5

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — Every surface height lies in [2,7]**

- **A · Incorrect** — Extreme control heights need not be sampled, particularly at interior controls.
- **B · Incorrect** — Nonnegative weights summing to one rule out such overshoot.
- **C · Correct** — Each height is a convex combination of the control heights.
- **D · Incorrect** — The basis weights vary and need not balance around the midpoint.

</details>

### Q102 · A designer translates every control point of a Bézier surface by (2,−1,3). What happens at each fixed (u,v)?

- **A.** The surface point moves by (2,−1,3)
- **B.** Only the corners move
- **C.** The surface stays fixed
- **D.** The offset is multiplied by the number of controls

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — The surface point moves by (2,−1,3)**

- **A · Correct** — The common offset is multiplied by the sum of basis products, which is one.
- **B · Incorrect** — Interior samples also receive the common offset.
- **C · Incorrect** — Relative positions stay fixed, but absolute positions translate.
- **D · Incorrect** — Each control contributes a weighted fraction of the translation.

</details>

### Q103 · At a regular point of S(u,v), which expression gives a vector normal to the surface? Let Sᵤ and Sᵥ denote partial derivatives.

- **A.** Sᵤ + Sᵥ
- **B.** Sᵤ · Sᵥ
- **C.** Sᵤ alone
- **D.** Sᵤ × Sᵥ

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — Sᵤ × Sᵥ**

- **A · Incorrect** — This sum stays in the tangent plane.
- **B · Incorrect** — A dot product yields a scalar, so it cannot specify a direction.
- **C · Incorrect** — This is the tangent for variation in u.
- **D · Correct** — The cross product is nonzero and perpendicular to both independent tangents.

</details>

### Q104 · For S(u,v) = (u,v,uv), which vector equals Sᵤ × Sᵥ at (1,2)?

- **A.** (−2,−1,1)
- **B.** (1,1,3)
- **C.** (2,1,−1)
- **D.** (−1,−2,1)

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — (−2,−1,1)**

- **A · Correct** — The tangents are (1,0,2) and (0,1,1). Their ordered cross product gives this vector.
- **B · Incorrect** — This adds the tangents instead of taking their cross product.
- **C · Incorrect** — This reverses the specified cross product and hence its orientation.
- **D · Incorrect** — This swaps the derivative values v and u.

</details>

### Q105 · What is the usual two-stage de Casteljau evaluation of a tensor-product Bézier patch with rows running along v?

- **A.** Join opposite corners by a line
- **B.** Average all rows equally, then evaluate at u
- **C.** Evaluate each row at v, then evaluate the resulting control polygon at u
- **D.** Evaluate only the first row at v

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — Evaluate each row at v, then evaluate the resulting control polygon at u**

- **A · Incorrect** — The diagonal of the control net generally misses the curved patch.
- **B · Incorrect** — Uniform averaging discards the requested v-dependent weights.
- **C · Correct** — The first stage reduces every row to one point and the second blends those points.
- **D · Incorrect** — This obtains a boundary point and ignores the remaining rows.

</details>

### Q106 · A B-spline surface has degrees (3,2). How many control points can contribute at most inside one nonempty knot rectangle?

- **A.** 7
- **B.** 12
- **C.** 16
- **D.** 6

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — 12**

- **A · Incorrect** — Adding 4 and 3 misses combinations between the active sets.
- **B · Correct** — At most 4 u bases and 3 v bases are active, producing 12 products.
- **C · Incorrect** — This assumes cubic degree along both axes.
- **D · Incorrect** — Multiplying the degrees omits one basis per direction.

</details>

### Q107 · For a B-spline patch, Nᵢ is supported on [1,4] and Mⱼ on [2,6]. Which sample is guaranteed unchanged if only Pᵢⱼ moves?

- **A.** S(3,5)
- **B.** S(1.5,4)
- **C.** S(3,7)
- **D.** S(2,3)

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — S(3,7)**

- **A · Incorrect** — Both factors can be active here, allowing the edit to contribute.
- **B · Incorrect** — The sample lies within the rectangle in both directions.
- **C · Correct** — At v = 7 the second factor is zero, so this control has no effect.
- **D · Incorrect** — Both parameters lie inside the support intervals, so the point may change.

</details>

### Q108 · A clamped B-spline surface has 7 controls along u and 5 along v. Its degrees are (3,2). How many entries, including repetitions, are in the two standard full knot vectors respectively?

- **A.** 4 and 3
- **B.** 11 and 8
- **C.** 10 and 7
- **D.** 7 and 5

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — 11 and 8**

- **A · Incorrect** — These are the orders and hence the usual clamped endpoint multiplicities.
- **B · Correct** — Use control count + degree + 1 independently, giving 7 + 3 + 1 and 5 + 2 + 1.
- **C · Incorrect** — This omits the extra one in both knot counts.
- **D · Incorrect** — These are control counts, which exclude the additional degree-dependent knot entries.

</details>

### Q109 · A standard clamped B-spline surface has 4 nonzero knot spans along u and 3 along v. How many rectangular polynomial pieces arise before any merging?

- **A.** 20
- **B.** 7
- **C.** 6
- **D.** 12

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — 12**

- **A · Incorrect** — Using 5 × 4 counts grid intersections, including the outer boundaries.
- **B · Incorrect** — Adding span counts gives no count of their pairings.
- **C · Incorrect** — This removes one span in each direction despite the given counts already being intervals.
- **D · Correct** — Every u span pairs with every v span to form a rectangle.

</details>

### Q110 · Two bicubic Bézier patches use matching parameter directions along a shared edge. Their four corresponding boundary controls agree. What is guaranteed without further conditions?

- **A.** G¹ continuity across that edge
- **B.** C² continuity across that edge
- **C.** C⁰ continuity along that edge
- **D.** C¹ continuity across that edge

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — C⁰ continuity along that edge**

- **A · Incorrect** — Matching edge positions alone allows a crease and different tangent planes.
- **B · Incorrect** — Second derivatives require additional control-row constraints beyond matching positions.
- **C · Correct** — The same boundary controls produce the same positions for every edge parameter.
- **D · Incorrect** — Cross-edge derivatives also depend on the adjacent control rows.

</details>

### Q111 · A designer tessellates a patch into 8 intervals along u and 5 along v. Each grid cell becomes two triangles. How many triangles result?

- **A.** 40
- **B.** 80
- **C.** 54
- **D.** 108

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — 80**

- **A · Incorrect** — This counts the rectangular cells before splitting.
- **B · Correct** — The 8 × 5 cells each produce two triangles.
- **C · Incorrect** — This counts the 9 × 6 grid vertices, including boundaries.
- **D · Incorrect** — Doubling the vertex count mistakenly treats each vertex as a cell.

</details>

## Bézier curves

### Q112 · A single polynomial Bézier segment is specified by P₀ through P₆. What is its nominal degree?

- **A.** 7
- **B.** 6
- **C.** 3
- **D.** 5

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — 6**

- **A · Incorrect** — Seven is the control count, also called the order here.
- **B · Correct** — Seven controls give degree 7 − 1 = 6.
- **C · Incorrect** — A cubic segment uses only four controls.
- **D · Incorrect** — This would use six controls.

</details>

### Q113 · Which family supplies the blending functions of a standard polynomial Bézier curve?

- **A.** Hermite endpoint basis
- **B.** Lagrange cardinal polynomials
- **C.** Bernstein polynomials
- **D.** Fourier harmonics

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — Bernstein polynomials**

- **A · Incorrect** — That basis blends endpoints and derivative data directly.
- **B · Incorrect** — Those select individual data values at prescribed interpolation nodes.
- **C · Correct** — The i-th weight is binom(n,i)tⁱ(1−t)ⁿ⁻ⁱ.
- **D · Incorrect** — Sines and cosines form a trigonometric basis.

</details>

### Q114 · What multiplies P₂ in a cubic Bézier curve indexed from zero?

- **A.** 3t(1−t)²
- **B.** 3t²(1−t)
- **C.** t²(1−t)
- **D.** t³

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — 3t²(1−t)**

- **A · Incorrect** — This multiplies P₁.
- **B · Correct** — The binomial coefficient is 3, with powers 2 and 1.
- **C · Incorrect** — The binomial factor 3 is missing.
- **D · Incorrect** — This multiplies P₃.

</details>

### Q115 · At t = 0.3, what is the sum of all degree-5 Bernstein basis functions?

- **A.** 0.3
- **B.** 1
- **C.** 6
- **D.** 5

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — 1**

- **A · Incorrect** — This is the parameter, not the total weight.
- **B · Correct** — The binomial expansion gives (0.3 + 0.7)⁵ = 1.
- **C · Incorrect** — Six terms share a total weight of one.
- **D · Incorrect** — The degree sets the exponent of the sum.

</details>

### Q116 · Which control points must a general cubic Bézier segment pass through on [0,1]?

- **A.** All four controls
- **B.** P₀ and P₃
- **C.** P₁ and P₂ only
- **D.** P₀ only

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — P₀ and P₃**

- **A · Incorrect** — Interior controls generally shape the curve without lying on it.
- **B · Correct** — At each endpoint exactly one corresponding basis weight is 1.
- **C · Incorrect** — The interior weights vanish at both endpoints.
- **D · Incorrect** — The final weight t³ also reaches 1 at t = 1.

</details>

### Q117 · All Bézier control points have y between 2 and 7. What follows for 0 ≤ t ≤ 1?

- **A.** y(t) must increase
- **B.** y(t) must attain 7
- **C.** y(t) may exceed 7
- **D.** 2 ≤ y(t) ≤ 7

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — 2 ≤ y(t) ≤ 7**

- **A · Incorrect** — The given bounds impose no ordering on the controls.
- **B · Incorrect** — The highest control can be an interior handle that the curve misses.
- **C · Incorrect** — A convex combination cannot exceed the largest input coordinate.
- **D · Correct** — Nonnegative weights summing to one keep the curve in the convex hull.

</details>

### Q118 · What is the control polygon of a Bézier segment?

- **A.** The line through both endpoints
- **B.** A polyline joining sampled curve points
- **C.** The polyline joining consecutive controls
- **D.** The smallest convex set containing the controls

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — The polyline joining consecutive controls**

- **A · Incorrect** — That is the endpoint chord line for distinct endpoints.
- **B · Incorrect** — That approximates the evaluated curve itself.
- **C · Correct** — Connect P₀ to P₁, then P₁ to P₂, and so on.
- **D · Incorrect** — That defines the convex hull, which can omit interior controls from its boundary.

</details>

### Q119 · A designer moves only P₂ of one cubic Bézier segment by a nonzero vector. Which parameter values change position?

- **A.** Only t = 2/3
- **B.** Every t strictly between 0 and 1
- **C.** Only t above 1/2
- **D.** Both endpoints and every interior t

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — Every t strictly between 0 and 1**

- **A · Incorrect** — The weight peaks there but remains positive elsewhere inside.
- **B · Correct** — The displacement is 3t²(1−t) times that vector, positive in weight throughout the interior.
- **C · Incorrect** — Even t = 1/4 gives a positive weight.
- **D · Incorrect** — The weight vanishes at the endpoints.

</details>

### Q120 · What happens if every control of a polynomial Bézier curve is rotated and translated by the same rigid transformation?

- **A.** Each curve point undergoes that transformation at the same t
- **B.** Only the endpoints transform
- **C.** The degree must increase
- **D.** The parameter must be reversed

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — Each curve point undergoes that transformation at the same t**

- **A · Correct** — Affine transformations commute with weighted sums whose weights total one.
- **B · Incorrect** — Every interior point is also computed from the transformed controls.
- **C · Incorrect** — Transforming coordinates leaves the basis unchanged.
- **D · Incorrect** — Reversal comes from reversing control order.

</details>

### Q121 · Controls P₀,…,Pₙ are listed in reverse order to build D from C. Which relation holds?

- **A.** D(t) = C(1−t)
- **B.** D(t) = −C(t)
- **C.** D(t) = C(−t)
- **D.** D(t) = C(t²)

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — D(t) = C(1−t)**

- **A · Correct** — Reversal exchanges the Bernstein weights indexed i and n−i.
- **B · Incorrect** — Negating coordinates reflects through the origin.
- **C · Incorrect** — At zero this would retain the original start.
- **D · Incorrect** — Squaring preserves both endpoint assignments.

</details>

### Q122 · A line crosses a planar Bézier control polygon transversely twice, missing all vertices. How many transverse crossings can the curve have at most?

- **A.** 1
- **B.** 3
- **C.** 2
- **D.** 0

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — 2**

- **A · Incorrect** — An arch can enter and then leave the same half-plane.
- **B · Incorrect** — Three exceeds the two control-polygon crossings.
- **C · Correct** — Variation diminution bounds crossings by those of the control polygon.
- **D · Incorrect** — A quadratic arch can cross a horizontal line twice.

</details>

### Q123 · For P₀ = (2,1) and P₁ = (10,5), what is the linear Bézier point at t = 1/4?

- **A.** (2,1)
- **B.** (8,4)
- **C.** (6,3)
- **D.** (4,2)

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — (4,2)**

- **A · Incorrect** — The starting point corresponds to t = 0.
- **B · Incorrect** — This is the endpoint difference and also the point at t = 3/4.
- **C · Incorrect** — This uses equal weights at t = 1/2.
- **D · Correct** — Add one quarter of (8,4) to (2,1).

</details>

### Q124 · A quadratic Bézier has controls (0,0), (2,6), (4,0). Find C(1/2).

- **A.** (2,0)
- **B.** (2,2)
- **C.** (2,3)
- **D.** (2,6)

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — (2,3)**

- **A · Incorrect** — This averages the endpoints alone.
- **B · Incorrect** — This gives all three controls equal weight.
- **C · Correct** — Weights (1/4,1/2,1/4) give x = 2 and y = 3.
- **D · Incorrect** — This picks the handle directly.

</details>

### Q125 · Which weights evaluate a cubic Bézier at t = 1/2 in control order?

- **A.** (1,1,1,1)/4
- **B.** (1,2,2,1)/6
- **C.** (1,3,3,1)/4
- **D.** (1,3,3,1)/8

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — (1,3,3,1)/8**

- **A · Incorrect** — Equal averaging ignores the larger middle coefficients.
- **B · Incorrect** — The middle binomial coefficients for degree 3 are both 3.
- **C · Incorrect** — This sums to 2 and doubles the result.
- **D · Correct** — Every power product contributes 1/8 before its binomial factor.

</details>

### Q126 · A cubic has y coordinates 0, 8, 4, 0. Moving only P₁ upward by 8 changes y(1/2) by how much?

- **A.** 8
- **B.** 3
- **C.** 4
- **D.** 7.5

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — 3**

- **A · Incorrect** — This applies the entire handle displacement.
- **B · Correct** — The P₁ weight is 3/8, so the increment is 8 × 3/8.
- **C · Incorrect** — A weight of 1/2 applies to the middle quadratic handle at this parameter.
- **D · Incorrect** — This is the new ordinate, including the original 4.5.

</details>

### Q127 · Which construction is the basis of de Casteljau evaluation?

- **A.** Repeatedly interpolate adjacent points at the same t
- **B.** Differentiate until a constant remains
- **C.** Solve a global least-squares fit
- **D.** Average just the two extreme controls

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — Repeatedly interpolate adjacent points at the same t**

- **A · Correct** — Each new row contains one fewer point until C(t) remains.
- **B · Incorrect** — Repeated derivatives lose the original position information.
- **C · Incorrect** — The controls are already known during evaluation.
- **D · Incorrect** — This loses all interior shape information.

</details>

### Q128 · How many pairwise linear interpolations does the full de Casteljau triangle use for one cubic point?

- **A.** 3
- **B.** 6
- **C.** 4
- **D.** 10

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — 6**

- **A · Incorrect** — This counts levels, or only the first row of blends.
- **B · Correct** — The successive rows need 3 + 2 + 1 blends.
- **C · Incorrect** — Four counts the input controls.
- **D · Incorrect** — Ten counts all triangle entries including the four inputs.

</details>

### Q129 · A cubic Bézier is subdivided exactly at t = 0.4 using de Casteljau. What results?

- **A.** A single quartic
- **B.** Two cubic representations sharing C(0.4)
- **C.** Four lines
- **D.** Two quadratics

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — Two cubic representations sharing C(0.4)**

- **A · Incorrect** — One degree elevation would produce this representation.
- **B · Correct** — The two triangle boundaries each provide four controls and share the final point.
- **C · Incorrect** — That would be a piecewise linear approximation.
- **D · Incorrect** — Subdivision preserves the representation degree.

</details>

### Q130 · For a cubic Bézier with P₀ = (1,2) and P₁ = (4,0), find C′(0).

- **A.** (12,0)
- **B.** (3,−2)
- **C.** (9,−6)
- **D.** (−9,6)

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — (9,−6)**

- **A · Incorrect** — This multiplies P₁ by 3 without subtracting P₀.
- **B · Incorrect** — This has the right direction but omits the degree factor.
- **C · Correct** — The start derivative is 3(P₁−P₀) = 3(3,−2).
- **D · Incorrect** — This reverses the first edge.

</details>

### Q131 · A quadratic Bézier ends with P₁ = (4,5), P₂ = (1,7). Find C′(1).

- **A.** (−6,4)
- **B.** (−9,6)
- **C.** (−3,2)
- **D.** (6,−4)

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — (−6,4)**

- **A · Correct** — Use 2(P₂−P₁) = 2(−3,2).
- **B · Incorrect** — The factor 3 is for cubics.
- **C · Incorrect** — This omits the factor 2.
- **D · Incorrect** — The edge direction is reversed.

</details>

### Q132 · A cubic Bézier starts with P₀ = P₁ and P₂ distinct from P₀. What must hold?

- **A.** No limiting tangent direction can exist
- **B.** C′(0) is zero
- **C.** C′(0) equals P₂−P₀
- **D.** The entire curve is constant

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — C′(0) is zero**

- **A · Incorrect** — The first nonzero higher derivative can give a limiting direction.
- **B · Correct** — The first control edge vanishes, so its triple vanishes too.
- **C · Incorrect** — The first derivative uses only the first two controls at zero.
- **D · Incorrect** — P₂ differs and produces a nonzero second derivative at the start.

</details>

### Q133 · For a quartic Bézier, which controls represent the derivative curve on the same unit interval?

- **A.** Three second differences scaled by 12
- **B.** Four vectors 4(Pᵢ₊₁−Pᵢ), i = 0,…,3
- **C.** Five original controls
- **D.** Four unscaled differences

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — Four vectors 4(Pᵢ₊₁−Pᵢ), i = 0,…,3**

- **A · Incorrect** — Those describe the second derivative.
- **B · Correct** — Differentiation lowers degree to 3 and scales each consecutive difference by 4.
- **C · Incorrect** — These describe positions of the quartic representation.
- **D · Incorrect** — This loses the degree multiplier.

</details>

### Q134 · A cubic Bézier starts with x controls 1, 3, 8. What is x″(0)?

- **A.** 3
- **B.** 30
- **C.** 6
- **D.** 18

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — 18**

- **A · Incorrect** — This is the unscaled second difference.
- **B · Incorrect** — This scales the last given first difference 8−3 by 6.
- **C · Incorrect** — This equals the initial first derivative 3(3−1).
- **D · Correct** — Use 3 × 2 × (8 − 2 × 3 + 1) = 18.

</details>

### Q135 · Two unit-interval cubic segments meet at P₃ = Q₀ = (4,2). If P₂ = (3,0), which Q₁ gives C¹ continuity?

- **A.** (5,4)
- **B.** (4,2)
- **C.** (3,0)
- **D.** (6,6)

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — (5,4)**

- **A · Correct** — Match Q₁−Q₀ to P₃−P₂ = (1,2).
- **B · Incorrect** — This gives a zero outgoing derivative.
- **C · Incorrect** — This sends the next segment backward.
- **D · Incorrect** — This doubles the speed while retaining tangent direction.

</details>

### Q136 · A quadratic ends at x = 5 after a handle at x = 2. A cubic starts at x = 5. On unit intervals, which first cubic handle x matches the x derivative?

- **A.** 3
- **B.** 7
- **C.** 8
- **D.** 11

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — 7**

- **A · Incorrect** — This reverses the required derivative.
- **B · Correct** — Solve 3(x−5) = 2(5−2) = 6.
- **C · Incorrect** — Equal handle offsets ignore the different degrees.
- **D · Incorrect** — This adds the full derivative without dividing by 3.

</details>

### Q137 · How many independently stored control positions define four cubic Bézier segments if only adjacent endpoints are shared and no other constraints apply?

- **A.** 16
- **B.** 10
- **C.** 12
- **D.** 13

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — 13**

- **A · Incorrect** — This stores the three joins twice.
- **B · Incorrect** — This would fit three such segments.
- **C · Incorrect** — This subtracts four joins, as for a closed loop.
- **D · Correct** — Start with four and add three per additional segment, giving 4 + 9.

</details>

### Q138 · Which operation gives an equivalent cubic representation of a quadratic Bézier without changing C(t)?

- **A.** Reverse the controls
- **B.** Append any fourth control
- **C.** Sample at four equally spaced t values and use those samples as controls
- **D.** Degree elevation

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — Degree elevation**

- **A · Incorrect** — This changes traversal while keeping the original degree.
- **B · Incorrect** — An arbitrary new endpoint generally changes the curve.
- **C · Incorrect** — Interior Bézier controls generally differ from curve samples.
- **D · Correct** — It computes four controls whose cubic blend reproduces the same polynomial.

</details>

### Q139 · A quadratic with scalar controls 0, 6, 9 is degree-elevated to a cubic. Which control list is correct?

- **A.** 0, 3, 7.5, 9
- **B.** 0, 6, 6, 9
- **C.** 0, 4, 7, 9
- **D.** 0, 3, 6, 9

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — 0, 4, 7, 9**

- **A · Incorrect** — These are edge midpoints and give the wrong endpoint speeds.
- **B · Incorrect** — Repeating the handle changes both endpoint speeds.
- **C · Correct** — Matching endpoint derivatives gives 0 + 2(6−0)/3 = 4 and 9 − 2(9−6)/3 = 7.
- **D · Incorrect** — These evenly spaced controls produce a linear parameterization.

</details>

### Q140 · Which representation can trace an exact quarter of a circle with three suitably chosen controls and positive weights?

- **A.** Ordinary polynomial quadratic Bézier
- **B.** Rational quadratic Bézier
- **C.** Linear Bézier
- **D.** Ordinary polynomial cubic Bézier

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — Rational quadratic Bézier**

- **A · Incorrect** — The unweighted parabola cannot coincide with a nonzero circular arc.
- **B · Correct** — For the unit arc use (1,0), (1,1), (0,1) with weights 1, √2/2, 1.
- **C · Incorrect** — Two endpoints joined linearly produce a chord.
- **D · Incorrect** — A cubic can approximate the arc, but polynomial x² + y² cannot stay constant for nonconstant real polynomial coordinates.

</details>

### Q141 · A rational Bézier curve has positive weights. What happens if every weight is multiplied by 5?

- **A.** C(t) stays unchanged
- **B.** The curve moves toward P₀
- **C.** Every coordinate becomes five times larger
- **D.** The degree rises by five

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — C(t) stays unchanged**

- **A · Correct** — The numerator and denominator both acquire the same factor 5.
- **B · Incorrect** — The relative influence of P₀ is unchanged.
- **C · Incorrect** — The denominator scales along with the numerator.
- **D · Incorrect** — Scaling weights adds no basis terms.

</details>

## B-spline curves

### Q142 · What does the B in B-spline stand for?

- **A.** Boundary
- **B.** Bézier
- **C.** Basis
- **D.** Bilinear

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — Basis**

- **A · Incorrect** — Boundary conditions can constrain splines but do not name this family.
- **B · Incorrect** — Bézier curves form a special case of B-splines.
- **C · Correct** — Basis splines supply the functions that blend control points.
- **D · Incorrect** — Bilinear interpolation uses two parameters and is linear in each.

</details>

### Q143 · Which data directly specify an ordinary nonrational B-spline curve in control-point form?

- **A.** Control points alone
- **B.** Degree and knots alone
- **C.** Control polygon and texture coordinates
- **D.** Control points, degree and knot vector

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — Control points, degree and knot vector**

- **A · Incorrect** — The same points can describe different degrees and knot distributions.
- **B · Incorrect** — These specify the basis but leave the geometric coefficients unknown.
- **C · Incorrect** — Texture coordinates do not specify the polynomial degree or knots.
- **D · Correct** — The degree and knots define the basis functions that weight the points.

</details>

### Q144 · A B-spline has order k = 5 under the convention k = p + 1. What is its degree p?

- **A.** 3
- **B.** 5
- **C.** 4
- **D.** 6

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — 4**

- **A · Incorrect** — A cubic has order four.
- **B · Incorrect** — This repeats the order itself.
- **C · Correct** — Subtract one from the order to get the quartic degree.
- **D · Incorrect** — Adding one converts degree to order in the opposite direction.

</details>

### Q145 · A designer needs 20 control points while keeping each polynomial piece cubic. Which representation directly allows this?

- **A.** One degree-19 Bézier segment with arbitrary controls
- **B.** One degree-one B-spline
- **C.** One ordinary cubic Bézier segment with 20 independent controls
- **D.** One cubic B-spline with a suitable knot vector

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — One cubic B-spline with a suitable knot vector**

- **A · Incorrect** — This fits the control count but generally gives a degree-19 polynomial.
- **B · Incorrect** — Its pieces are straight lines, so it cannot model general cubic pieces.
- **C · Incorrect** — A single cubic Bézier segment takes four controls.
- **D · Correct** — Knots distribute the controls over multiple cubic pieces.

</details>

### Q146 · Which sequence can be the full knot vector of a clamped quadratic B-spline with four controls?

- **A.** [0,0,0,0.4,1,1,1]
- **B.** [0,0,0.4,1,1]
- **C.** [0,0,0,0.4,0.6,1,1,1]
- **D.** [0,0,0,1,0.4,1,1]

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — [0,0,0,0.4,1,1,1]**

- **A · Correct** — There are seven ordered entries and each endpoint occurs three times.
- **B · Incorrect** — Five entries are too few and the ends have multiplicity two.
- **C · Incorrect** — Eight knots require five quadratic controls.
- **D · Incorrect** — The decrease from 1 to 0.4 violates knot ordering.

</details>

### Q147 · How many knot entries, counting repeats, does a cubic B-spline with eight control points need?

- **A.** 12
- **B.** 11
- **C.** 10
- **D.** 8

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — 12**

- **A · Correct** — The count is N + p + 1 = 8 + 3 + 1.
- **B · Incorrect** — Eleven is the last zero-based knot index.
- **C · Incorrect** — Ten entries with eight controls would give degree one.
- **D · Incorrect** — The knot count must exceed the control count by the order.

</details>

### Q148 · A B-spline of order four has 15 knot entries. How many control points does it have?

- **A.** 12
- **B.** 19
- **C.** 11
- **D.** 10

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — 11**

- **A · Incorrect** — This subtracts degree three instead of order four.
- **B · Incorrect** — Adding the order computes knots from controls, reversing the task.
- **C · Correct** — Subtract the order from the total knot count, giving 15 − 4.
- **D · Incorrect** — This treats four as the degree and subtracts five.

</details>

### Q149 · For controls P₀ through P₆ and degree two, what is the last index m of knots U₀ through Uₘ?

- **A.** 8
- **B.** 10
- **C.** 6
- **D.** 9

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — 9**

- **A · Incorrect** — Adding just the degree to n omits one interval.
- **B · Incorrect** — Ten is the number of entries, indexed from zero.
- **C · Incorrect** — This is the final control index, not the final knot index.
- **D · Correct** — The last indices obey m = n + p + 1 = 6 + 2 + 1.

</details>

### Q150 · A clamped cubic B-spline has nine controls and simple interior knots. How many nonzero parameter spans are in its domain?

- **A.** 5
- **B.** 9
- **C.** 6
- **D.** 8

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — 6**

- **A · Incorrect** — Five counts interior knots rather than intervals.
- **B · Incorrect** — The number of controls does not equal the number of cubic spans.
- **C · Correct** — Thirteen entries minus eight end entries leaves five interior knots and six spans.
- **D · Incorrect** — Eight counts edges in the control polygon.

</details>

### Q151 · How many positive-length spans does the clamped quadratic vector [0,0,0,1,1,3,4,4,4] define?

- **A.** 2
- **B.** 8
- **C.** 3
- **D.** 4

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — 3**

- **A · Incorrect** — Two counts the distinct interior values and misses one interval.
- **B · Incorrect** — Eight adjacent pairs include zero-length repeats.
- **C · Correct** — The intervals run from 0 to 1, 1 to 3 and 3 to 4.
- **D · Incorrect** — Four is the number of distinct knot values.

</details>

### Q152 · An unclamped quadratic has knots [0,1,2,3,4,5,6,7]. What is the standard base interval without extrapolation, including endpoint limits?

- **A.** [3,4]
- **B.** [0,7]
- **C.** [1,6]
- **D.** [2,5]

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — [2,5]**

- **A · Incorrect** — Trimming three entries per end uses the order in place of the degree.
- **B · Incorrect** — This includes outer regions where the full basis need not sum to one.
- **C · Incorrect** — Trimming one knot per end would suit degree one.
- **D · Correct** — With five controls and degree two, the base interval is [U₂,U₅].

</details>

### Q153 · What does clamping a degree-p curve with p + 1 identical knot entries at each end guarantee?

- **A.** It forms a closed loop.
- **B.** It passes through the first and last controls.
- **C.** Its endpoint derivatives vanish.
- **D.** It passes through every control.

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — It passes through the first and last controls.**

- **A · Incorrect** — The first and last controls may be different.
- **B · Correct** — At each end the corresponding endpoint basis has limiting weight one.
- **C · Incorrect** — Distinct adjacent controls generally give nonzero end tangents.
- **D · Incorrect** — Interior weights can still blend several controls.

</details>

### Q154 · For a clamped cubic with P₀ = (2,1) and P₁ = (5,5), which unit vector points along the initial forward tangent?

- **A.** (3,4)
- **B.** (4/5,−3/5)
- **C.** (−3/5,−4/5)
- **D.** (3/5,4/5)

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — (3/5,4/5)**

- **A · Incorrect** — It has the right direction but length five.
- **B · Incorrect** — Its dot product with the first edge is zero, so it is perpendicular.
- **C · Incorrect** — This follows the first edge backwards.
- **D · Correct** — The first edge is (3,4) and its length is five.

</details>

### Q155 · What distinguishes nonuniform knot spacing from uniform spacing when comparing positive-length spans?

- **A.** The knots must decrease somewhere.
- **B.** Control points must be equally spaced in space.
- **C.** The span widths may differ.
- **D.** The degree must change between spans.

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — The span widths may differ.**

- **A · Incorrect** — Nonuniform vectors still have to be nondecreasing.
- **B · Incorrect** — Knot spacing concerns parameter values, independent of control distances.
- **C · Correct** — For example, consecutive widths 1 and 2 give unequal parameter intervals.
- **D · Incorrect** — The same degree can be used with any valid spacing.

</details>

### Q156 · Which construction is appropriate for a smooth repeating cubic loop with matching derivatives at the seam?

- **A.** Spread interior knots evenly and leave ends unrelated.
- **B.** Only set the last control equal to the first on a clamped curve.
- **C.** Increase both endpoint multiplicities to four on an arbitrary cubic.
- **D.** Use a periodic knot pattern and wrap the control sequence consistently.

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — Use a periodic knot pattern and wrap the control sequence consistently.**

- **A · Incorrect** — Equal parameter spacing imposes no matching condition on endpoint geometry.
- **B · Incorrect** — This matches positions but leaves end tangents independent.
- **C · Incorrect** — Clamping alone allows unrelated endpoint positions.
- **D · Correct** — Repeating the basis pattern and controls continues the same polynomial structure across the seam.

</details>

### Q157 · At a parameter strictly inside a positive-length cubic span, what is the maximum number of nonzero basis functions?

- **A.** 3
- **B.** 5
- **C.** 2
- **D.** 4

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — 4**

- **A · Incorrect** — Three is the degree and is one below the maximum.
- **B · Incorrect** — Five overlapping functions require at least degree four.
- **C · Incorrect** — Two is the maximum for a linear span.
- **D · Correct** — Local support permits at most p + 1 = 4 overlapping basis functions.

</details>

### Q158 · For degree p = 2 and U₅ &lt; u &lt; U₆, which controls can contribute to C(u) on a valid interior span?

- **A.** P₂, P₃, P₄
- **B.** P₃, P₄, P₅
- **C.** P₄, P₅
- **D.** P₅, P₆, P₇

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — P₃, P₄, P₅**

- **A · Incorrect** — The basis for P₂ ends at U₅ and P₅ is missing.
- **B · Correct** — The active indices run from 5 − 2 through 5 inclusive.
- **C · Incorrect** — This drops the earliest active index, 3.
- **D · Incorrect** — The last two basis functions start after u.

</details>

### Q159 · With strictly increasing knots, which closed interval is the support of the cubic basis N₂,₃, including its boundary?

- **A.** [U₃,U₇]
- **B.** [U₂,U₆]
- **C.** [U₂,U₅]
- **D.** [U₂,U₃]

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — [U₂,U₆]**

- **A · Incorrect** — This shifts the starting basis index forward by one.
- **B · Correct** — The support ends at U indexed by i + p + 1 = 6.
- **C · Incorrect** — This covers only three spans and suits degree two.
- **D · Incorrect** — A single span is the support of a degree-zero basis.

</details>

### Q160 · At one parameter the active weights are 0.15, 0.35, 0.20 and w. Find w for an ordinary normalized cubic B-spline.

- **A.** −0.30
- **B.** 0.30
- **C.** 0.25
- **D.** 0.70

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — 0.30**

- **A · Incorrect** — Basis values are nonnegative and the total would be 0.40.
- **B · Correct** — Partition of unity leaves 1 − 0.70 = 0.30.
- **C · Incorrect** — Equal weights are unnecessary and this gives a total of 0.95.
- **D · Incorrect** — This is the subtotal already assigned.

</details>

### Q161 · At u, the basis weight of P₄ is 0.25. Only P₄ moves by (8,−4), with knots and degree fixed. How does C(u) move?

- **A.** (32,−16)
- **B.** (2,−1)
- **C.** (8,−4)
- **D.** (0,0)

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — (2,−1)**

- **A · Incorrect** — Dividing by the weight solves the inverse problem.
- **B · Correct** — The displacement is the basis weight times the control displacement.
- **C · Incorrect** — Full displacement would require weight one.
- **D · Incorrect** — Local control leaves a point fixed only when that control has zero influence here or its displacement is zero.

</details>

### Q162 · A single clamped quadratic B-spline span has control x-coordinates 2, 4 and 9 in order. Which x-coordinate is impossible on this span?

- **A.** 5
- **B.** 4
- **C.** 6
- **D.** 10

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — 10**

- **A · Incorrect** — The continuous curve starts at 2 and ends at 9, so it must reach 5.
- **B · Incorrect** — The curve crosses x = 4 even though it need not pass through the middle control itself.
- **C · Incorrect** — The endpoints straddle 6, so continuity guarantees a point at that x-coordinate.
- **D · Correct** — A convex combination cannot exceed the largest active coordinate, 9.

</details>

### Q163 · What is the highest parametric continuity guaranteed for arbitrary cubic B-spline controls at a simple interior knot?

- **A.** C⁰
- **B.** C¹
- **C.** C³
- **D.** C²

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — C²**

- **A · Incorrect** — Position continuity alone understates the guarantee.
- **B · Incorrect** — First derivatives match, but second derivatives also match.
- **C · Incorrect** — Third derivatives may jump across a simple cubic knot.
- **D · Correct** — Degree minus multiplicity gives 3 − 1 = 2.

</details>

### Q164 · A quartic B-spline has an interior knot of multiplicity three. Which derivative is the highest guaranteed to agree from both sides?

- **A.** Third
- **B.** First
- **C.** No derivative beyond position
- **D.** Second

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — First**

- **A · Incorrect** — A simple knot would guarantee C³.
- **B · Correct** — The guaranteed continuity is C^(4−3) = C¹.
- **C · Incorrect** — Multiplicity four would reduce the guarantee to C⁰.
- **D · Incorrect** — A double knot would guarantee C² for degree four.

</details>

### Q165 · For a cubic B-spline, which interior multiplicity allows a sharp corner while still guaranteeing positional continuity for arbitrary controls?

- **A.** 3
- **B.** 2
- **C.** 4
- **D.** 1

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — 3**

- **A · Correct** — Multiplicity equal to degree guarantees C⁰ but permits different tangent directions.
- **B · Incorrect** — A double cubic knot still guarantees a matching first derivative.
- **C · Incorrect** — Full order multiplicity can split the curve into disconnected pieces.
- **D · Incorrect** — A simple cubic knot guarantees two continuous derivatives.

</details>

### Q166 · What is the degree-zero Cox–de Boor basis Nᵢ,₀(u) for Uᵢ ≤ u &lt; Uᵢ₊₁ on a positive span away from the final endpoint?

- **A.** 1 divided by the span width
- **B.** 0
- **C.** u − Uᵢ
- **D.** 1

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — 1**

- **A · Incorrect** — This would normalize area, whereas the standard basis has unit height.
- **B · Incorrect** — Zero applies outside its own span.
- **C · Incorrect** — This varies linearly instead of staying constant.
- **D · Correct** — The base function is the indicator of its own half-open interval.

</details>

### Q167 · In the Cox–de Boor recurrence, repeated knots make one blending term's denominator zero. What is the usual convention?

- **A.** Discard the complete basis function.
- **B.** Replace the denominator by one.
- **C.** Remove every duplicate knot first.
- **D.** Set that term to zero and evaluate the remaining term normally.

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — Set that term to zero and evaluate the remaining term normally.**

- **A · Incorrect** — The second term may still contribute a nonzero value.
- **B · Incorrect** — This invents an arbitrary scale unrelated to the knot range.
- **C · Incorrect** — Removing repetitions changes the basis and its continuity constraints.
- **D · Correct** — A collapsed knot range gives no contribution from that term.

</details>

### Q168 · For consecutive knots Uᵢ = 0, Uᵢ₊₁ = 2 and Uᵢ₊₂ = 5, what is the linear basis Nᵢ,₁(3)?

- **A.** 3/2
- **B.** 1/3
- **C.** 2/5
- **D.** 2/3

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — 2/3**

- **A · Incorrect** — This extends the rising formula beyond its valid interval.
- **B · Incorrect** — This is the rising weight of the adjacent basis at 3.
- **C · Incorrect** — The denominator must be the descending interval width, not the full support width.
- **D · Correct** — On the descending interval the weight is (5 − 3)/(5 − 2).

</details>

### Q169 · Which algorithm directly evaluates a general B-spline point by repeatedly blending the local controls using knot-dependent factors?

- **A.** De Boor’s algorithm
- **B.** Thomas algorithm
- **C.** Standard de Casteljau algorithm on the entire control polygon
- **D.** Bresenham’s line algorithm

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — De Boor’s algorithm**

- **A · Correct** — It operates on the controls active in the selected span.
- **B · Incorrect** — It solves tridiagonal systems, useful when fitting some splines.
- **C · Incorrect** — This evaluates one Bézier polynomial and ignores general interior knots.
- **D · Incorrect** — It selects raster pixels along a line.

</details>

### Q170 · One valid shape-preserving knot insertion is performed on a degree-three B-spline with seven controls. What changes?

- **A.** Eight controls, degree three, necessarily a new shape
- **B.** Eight controls, degree three, identical curve
- **C.** Six controls, degree three, identical curve
- **D.** Seven controls, degree four, identical curve

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — Eight controls, degree three, identical curve**

- **A · Incorrect** — Proper insertion computes new coefficients to preserve every curve point.
- **B · Correct** — Updating local controls adds one coefficient and preserves the original function.
- **C · Incorrect** — A decrease in count corresponds to removal, which may not be exact.
- **D · Incorrect** — This changes degree instead of refining the existing basis at fixed degree.

</details>

### Q171 · Which knot vector makes a degree-three B-spline over [0,1] exactly one standard cubic Bézier segment with the same four controls?

- **A.** [0,0,0,0,1,1,1,1]
- **B.** [0,0,0,0,0.5,1,1,1,1]
- **C.** [0,0,0,1,1,1]
- **D.** [0,1,2,3,4,5,6,7]

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — [0,0,0,0,1,1,1,1]**

- **A · Correct** — With both ends fully clamped and no interior knots, the basis reduces to the cubic Bernstein basis.
- **B · Incorrect** — An interior knot creates two spans and requires a fifth control.
- **C · Incorrect** — This is the clamped single-segment vector for a quadratic with three controls.
- **D · Incorrect** — This uniform unclamped vector has base interval [3,4] and different endpoint blending.

</details>

## Mixed diagnostic

### Q172 · A ray hits a triangle with barycentric weights (0.2,0.3,0.5) in object space. UVs are (0,0), (1,0), (0,1). Which UV should be sampled?

- **A.** (1,1)
- **B.** (0.2,0.3)
- **C.** (0.5,0.3)
- **D.** (0.3,0.5)

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — (0.3,0.5)**

- **A · Incorrect** — Adding UVs without weights ignores the hit position.
- **B · Incorrect** — The first vertex has zero in both channels.
- **C · Incorrect** — This swaps the second and third vertex roles.
- **D · Correct** — Only the second vertex contributes u and only the third contributes v.

</details>

### Q173 · A mirror reflects a textured sign. At which point should the sign’s colour texture be looked up for that reflection?

- **A.** At the light source
- **B.** At the reflected ray’s hit on the sign
- **C.** At the mirror using only its own UVs
- **D.** At the eye

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — At the reflected ray’s hit on the sign**

- **A · Incorrect** — The light position determines illumination rather than the visible lettering.
- **B · Correct** — The sign has its own surface coordinates at that hit.
- **C · Incorrect** — Mirror UVs address its coating and do not generally identify the sign location.
- **D · Incorrect** — The eye has no surface coordinates on the sign.

</details>

### Q174 · A cubic Bézier curve is represented as a single clamped cubic B-spline with no interior knots. How many control points and knot entries are needed?

- **A.** 8 and 12
- **B.** 4 and 8
- **C.** 4 and 4
- **D.** 3 and 7

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — 4 and 8**

- **A · Incorrect** — Eight controls would require additional knot entries beyond the two clamped groups of four.
- **B · Correct** — Four controls plus degree three plus one give eight entries.
- **C · Incorrect** — This counts only one clamped end.
- **D · Incorrect** — Three controls cannot support a cubic span.

</details>

### Q175 · A moving camera travels along a smooth Bézier path. Equal parameter increments give visibly unequal travel distances. What should be sampled uniformly for constant speed?

- **A.** Accumulated arc length
- **B.** Texture coordinate v
- **C.** Recursion depth
- **D.** Control point index

<details>
<summary>Reveal answer and reasoning</summary>

**Answer A — Accumulated arc length**

- **A · Correct** — Equal distances per frame give equal average speeds over equal frame times.
- **B · Incorrect** — An unrelated surface coordinate cannot set camera speed.
- **C · Incorrect** — Bounce count affects light transport rather than motion.
- **D · Incorrect** — Indices describe the control net rather than actual distances on the path.

</details>

### Q176 · Two cubic Bézier pieces meet at x = 10. The incoming handle has x = 6. The first piece lasts 2 seconds and the next lasts 1 second, each with a linear time-to-parameter map. Which outgoing handle x preserves x velocity?

- **A.** 8
- **B.** 14
- **C.** 18
- **D.** 12

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — 12**

- **A · Incorrect** — This gives velocity −6 and reverses motion.
- **B · Incorrect** — Matching handle lengths ignores unequal durations and doubles velocity.
- **C · Incorrect** — This scales the outgoing edge in the opposite ratio.
- **D · Correct** — Incoming velocity is 3(10−6)/2 = 6. Solve 3(x−10)/1 = 6.

</details>

### Q177 · A patch has Sᵤ = (1,0,1) and Sᵥ = (0,1,1). Which vector can be normalized for its geometric normal?

- **A.** (1,1,2)
- **B.** (0,0,1)
- **C.** (−1,−1,1)
- **D.** (1,1,1)

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — (−1,−1,1)**

- **A · Incorrect** — This is the tangent sum and lies in the tangent plane.
- **B · Incorrect** — Both tangents have a nonzero z component.
- **C · Correct** — The cross product is perpendicular to both tangents.
- **D · Incorrect** — Its dot product with each tangent is 2.

</details>

### Q178 · A textured floor looks blurry at an oblique angle. The camera is stationary and primary rays already hit the correct positions. What directly targets elongated sampling footprints?

- **A.** More mirror bounces
- **B.** Higher spline continuity
- **C.** A larger ray origin offset
- **D.** Anisotropic texture filtering

<details>
<summary>Reveal answer and reasoning</summary>

**Answer D — Anisotropic texture filtering**

- **A · Incorrect** — Extra reflections do not change the floor lookup footprint.
- **B · Incorrect** — Smoother geometry does not correct the texture sampler.
- **C · Incorrect** — This targets self-intersections and may introduce gaps.
- **D · Correct** — It accounts for different sampling rates along different directions.

</details>

### Q179 · A rendering uses 100 primary rays. Each hits a reflective patch and launches one shadow ray and one reflection ray. Exactly 60 reflections hit matte objects and each such hit launches one shadow ray. What is the total?

- **A.** 260
- **B.** 300
- **C.** 360
- **D.** 400

<details>
<summary>Reveal answer and reasoning</summary>

**Answer C — 360**

- **A · Incorrect** — This omits one group of 100 rays.
- **B · Incorrect** — This stops before the 60 matte shadow tests.
- **C · Correct** — Count 100 primary, 100 first shadows, 100 reflections and 60 second shadows.
- **D · Incorrect** — This gives even the 40 misses a second shadow ray.

</details>

### Q180 · A designer needs an exact circular rim and wants to store it in a spline system. Which standard representation works without polygonal approximation?

- **A.** A finite chain of ordinary polynomial cubic Bézier arcs
- **B.** Rational quadratic B-spline arcs with suitable weights
- **C.** A finite degree-one polyline
- **D.** A high-resolution circular colour decal on a square

<details>
<summary>Reveal answer and reasoning</summary>

**Answer B — Rational quadratic B-spline arcs with suitable weights**

- **A · Incorrect** — These can closely approximate a circle but cannot represent a nonconstant exact circular arc.
- **B · Correct** — Homogeneous weights allow exact conics. Four quarter arcs can form the rim.
- **C · Incorrect** — Straight chords leave gaps from the circle between vertices.
- **D · Incorrect** — A colour image leaves the square’s geometric boundary unchanged.

</details>

## Answer key

Q001 A · Q002 C · Q003 B · Q004 C · Q005 D · Q006 C · Q007 A · Q008 C · Q009 B · Q010 C

Q011 A · Q012 C · Q013 B · Q014 A · Q015 D · Q016 D · Q017 A · Q018 A · Q019 A · Q020 B

Q021 D · Q022 C · Q023 A · Q024 B · Q025 C · Q026 C · Q027 A · Q028 C · Q029 C · Q030 C

Q031 A · Q032 A · Q033 A · Q034 D · Q035 C · Q036 A · Q037 D · Q038 A · Q039 D · Q040 C

Q041 D · Q042 C · Q043 B · Q044 D · Q045 D · Q046 C · Q047 A · Q048 A · Q049 D · Q050 B

Q051 C · Q052 B · Q053 D · Q054 C · Q055 B · Q056 C · Q057 D · Q058 B · Q059 C · Q060 A

Q061 D · Q062 B · Q063 C · Q064 A · Q065 B · Q066 C · Q067 C · Q068 A · Q069 B · Q070 D

Q071 A · Q072 C · Q073 A · Q074 D · Q075 A · Q076 A · Q077 D · Q078 C · Q079 D · Q080 A

Q081 A · Q082 A · Q083 B · Q084 B · Q085 C · Q086 D · Q087 B · Q088 C · Q089 B · Q090 B

Q091 B · Q092 D · Q093 A · Q094 D · Q095 A · Q096 A · Q097 A · Q098 A · Q099 D · Q100 B

Q101 C · Q102 A · Q103 D · Q104 A · Q105 C · Q106 B · Q107 C · Q108 B · Q109 D · Q110 C

Q111 B · Q112 B · Q113 C · Q114 B · Q115 B · Q116 B · Q117 D · Q118 C · Q119 B · Q120 A

Q121 A · Q122 C · Q123 D · Q124 C · Q125 D · Q126 B · Q127 A · Q128 B · Q129 B · Q130 C

Q131 A · Q132 B · Q133 B · Q134 D · Q135 A · Q136 B · Q137 D · Q138 D · Q139 C · Q140 B

Q141 A · Q142 C · Q143 D · Q144 C · Q145 D · Q146 A · Q147 A · Q148 C · Q149 D · Q150 C

Q151 C · Q152 D · Q153 B · Q154 D · Q155 C · Q156 D · Q157 D · Q158 B · Q159 B · Q160 B

Q161 B · Q162 D · Q163 D · Q164 B · Q165 A · Q166 D · Q167 D · Q168 D · Q169 A · Q170 B

Q171 A · Q172 D · Q173 B · Q174 B · Q175 A · Q176 D · Q177 C · Q178 D · Q179 C · Q180 B

## References

The past-paper table links the exam scan and the study priorities link the course plan. The following technical sources explain the methods behind the original questions.

- **Texture mapping** — [UT Austin lecture](https://www.cs.utexas.edu/~fussell/courses/cs384g-spring2017/lectures/Lecture6-Texture_Mapping.pdf) and [LearnOpenGL examples](https://learnopengl.com/Getting-started/Textures).
- **Rays** — [Princeton lecture on recursive tracing](https://www.cs.princeton.edu/courses/archive/fall23/cos426/cos426assets/static/lectures/Lecture-14.pdf#page=46) and [Ray Tracing in One Weekend](https://raytracing.github.io/books/RayTracingInOneWeekend.html).
- **Splines** — [Carnegie Mellon spline notes](https://graphics.cs.cmu.edu/nsp/course/15-464/Spring07/handouts/splines.pdf), [Berkeley continuity lecture](https://people.eecs.berkeley.edu/~sequin/CS184/LECT04/L24.htm) and [cubic interpolation](https://pythonnumericalmethods.studentorg.berkeley.edu/notebooks/chapter17.03-Cubic-Spline-Interpolation.html).
- **Surfaces** — Michigan Tech on [Bézier patches](https://pages.mtu.edu/~shene/COURSES/cs3621/NOTES/surface/bezier-properties.html) and [B-spline patches](https://pages.mtu.edu/~shene/COURSES/cs3621/NOTES/surface/bspline-properties.html).
- **Bézier** — Michigan Tech on [derivatives](https://pages.mtu.edu/~shene/COURSES/cs3621/NOTES/spline/Bezier/bezier-der.html), [de Casteljau evaluation](https://pages.mtu.edu/~shene/COURSES/cs3621/NOTES/spline/Bezier/de-casteljau.html) and [rational arcs](https://pages.mtu.edu/~shene/COURSES/cs3621/NOTES/spline/NURBS/RB-circles.html).
- **B-splines** — Michigan Tech on [basis functions](https://pages.mtu.edu/~shene/COURSES/cs3621/NOTES/spline/B-spline/bspline-basis.html), [curve properties](https://pages.mtu.edu/~shene/COURSES/cs3621/NOTES/spline/B-spline/bspline-curve-prop.html) and [knot insertion](https://pages.mtu.edu/~shene/COURSES/cs3621/NOTES/spline/B-spline/single-insertion.html).
