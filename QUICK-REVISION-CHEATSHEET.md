# ⚡ CSE304 Quick Revision Cheatsheet (Exam Se 1 Raat Pehle!)

> **Kaise use karein?** Jab poora syllabus padh chuke ho aur exam se pehle **15-20 minute** mein saare formulas, comparison tables, aur *confusing points* revise karne hon, tab ye file kholo!

---

## 🔥 Part 1: Top 8 "Confusing Points" (Jahan Exam Mein Log Phas Jaate Hain!)

### 1. Random Scan vs Raster Scan Display
| Feature | Random Scan (Vector) | Raster Scan |
| :--- | :--- | :--- |
| **Kaise draw hota hai?** | Electron beam sirf wahan jaati hai jahan line banani ho | Beam poori screen par left-to-right, top-to-bottom scan karti hai |
| **Memory mein kya store hota hai?** | Drawing commands (**Display List / Refresh Buffer**) | Har pixel ka color (**Frame Buffer / Bitmap**) |
| **Best for** | Smooth lines, CAD/wireframe (no staircase effect) | Realistic photos, shading, colors (games, TV) |
| **Jaggies / Staircase?** | Nahi aata | Aata hai (line tedhi ho toh) |

### 2. DDA vs Bresenham Line Drawing Algorithm
| Feature | DDA (Digital Differential Analyzer) | Bresenham's Algorithm |
| :--- | :--- | :--- |
| **Math Type** | Floating-point (`float` + `round()`) | **Pure Integer** addition/subtraction + bit-shift |
| **Speed** | Slow (float & rounding har step pe) | **Fast** (hardware friendly) |
| **Accuracy** | Rounding error accumulate (jama) ho sakta hai | Bilkul accurate (exact integer decision parameter $p_k$) |

### 3. Boundary Fill vs Flood Fill
| Feature | Boundary Fill | Flood Fill |
| :--- | :--- | :--- |
| **Kab use karte hain?** | Jab shape ki border **ek hi fixed color** ki ho | Jab shape ke andar/bahar **multiple colors** hon |
| **Check kya karta hai?** | `currentColor != boundaryColor && != fillColor` | `currentColor == oldInteriorColor` |

### 4. Sutherland-Hodgman vs Weiler-Atherton Polygon Clipping
| Feature | Sutherland-Hodgman | Weiler-Atherton |
| :--- | :--- | :--- |
| **Convex polygon** | Bilkul sahi kaam karta hai | Sahi kaam karta hai |
| **Concave polygon (dhasaa hua shape)** | **Fail / Extra unwanted lines** bana deta hai jab polygon 2 tukdon mein toot-ta hai | **Perfect!** Alag-alag loops mein sahi tod deta hai |
| **Approach** | 4 edges (L, R, B, T) se pipeline ki tarah pass karo | Clockwise/Counter-clockwise vertex list traverse karo |

### 5. Orthogonal vs Oblique vs Perspective Projection
| Type | Projectors Angle to View Plane | Foreshortening (Door jaane pe chhota hona) | Real-life Feel |
| :--- | :--- | :--- | :--- |
| **Orthogonal (Orthographic)** | **90° (Perpendicular)** | Nahi (parallel lines parallel rehti hain) | Engineering blueprint (Top/Front/Side view) |
| **Oblique (Cavalier / Cabinet)** | **Not 90° (Tirchha angle $\alpha$)** | Front face true size, depth edges at angle | Cavalier: full depth ($L=1$); Cabinet: half depth ($L=0.5$) |
| **Perspective** | **Converge at Center of Projection (COP)** | **Haan!** Door ki cheez chhoti dikhti hai | Hamari aankh / Camera photo |

### 6. Object-Space vs Image-Space Hidden Surface Detection
| Feature | Object-Space Method | Image-Space Method |
| :--- | :--- | :--- |
| **Kahan compare hota hai?** | 3D World/Object coordinates mein | Screen ke **har pixel** par |
| **Accuracy** | Infinite / Exact precision | Screen resolution par depend |
| **Examples** | **Back-face detection**, Painter's (hybrid) | **Z-Buffer (Depth buffer)**, **Scan-line**, **Warnock Area-Subdivision** |

### 7. Flat vs Gouraud vs Phong Shading
| Method | Kya Interpolate (average) hota hai? | Specular Highlight (Chamak) | Mach Band Effect | Speed |
| :--- | :--- | :--- | :--- | :--- |
| **Flat (Constant)** | Kuch nahi (poora polygon 1 color) | Kharab / Miss ho sakta hai | Bahut zyada | Sabse Fast |
| **Gouraud** | **Vertex Colors / Intensities** | Dull ya miss ho sakta hai center mein | Kam, par dikhta hai | Medium |
| **Phong** | **Surface Normals** ($\vec{N}$) har pixel pe | **Sharp & Realistic!** | Nahi ke barabar | Sabse Slow |

### 8. Bezier vs B-Spline Curves
| Feature | Bezier Curve | B-Spline Curve |
| :--- | :--- | :--- |
| **Control points & Degree** | Degree hamesha **$n = \text{points} - 1$** (4 points = cubic) | Degree $k-1$ **independent** hai control points se! |
| **Local Control?** | **Nahi (Global)** — 1 point hilaya toh poora curve badlega | **Haan (Local Control)** — sirf aas-paas ka hissa badlega |
| **Basis Function** | Bernstein Polynomial | Cox-de Boor + Knot Vector |

---

## 🧮 Part 2: Saare Important Formulas (Ek Jagah!)

### Unit I: Frame Buffer Size
- $\text{Frame Buffer Size (bits)} = \text{Width} \times \text{Height} \times \text{bpp (bits per pixel)}$
- Bytes mein chahiye toh `8` se divide karo; KB ke liye `1024`, MB ke liye `1024 * 1024`.

### Unit II: Rasterization & 2D Transformations
- **DDA:** $m = \frac{\Delta y}{\Delta x}$. Agar $|m| \le 1$: $x_{k+1} = x_k + 1, y_{k+1} = y_k + m$. Agar $|m| > 1$: $y_{k+1} = y_k + 1, x_{k+1} = x_k + \frac{1}{m}$.
- **Bresenham ($0 < m < 1$):** $p_0 = 2\Delta y - \Delta x$.
  - If $p_k < 0$: $(x_k+1, y_k)$, $p_{k+1} = p_k + 2\Delta y$.
  - If $p_k \ge 0$: $(x_k+1, y_k+1)$, $p_{k+1} = p_k + 2\Delta y - 2\Delta x$.
- **Mid-point Circle:** $p_0 = 1 - r$.
  - If $p_k < 0$: $(x_k+1, y_k)$, $p_{k+1} = p_k + 2x_{k+1} + 1$.
  - If $p_k \ge 0$: $(x_k+1, y_k-1)$, $p_{k+1} = p_k + 2x_{k+1} + 1 - 2y_{k+1}$.
- **2D Homogeneous Matrices ($3 \times 3$):**
  - Translation: $\begin{bmatrix} 1 & 0 & t_x \\ 0 & 1 & t_y \\ 0 & 0 & 1 \end{bmatrix}$ | Scaling: $\begin{bmatrix} s_x & 0 & 0 \\ 0 & s_y & 0 \\ 0 & 0 & 1 \end{bmatrix}$ | Rotation (CCW): $\begin{bmatrix} \cos\theta & -\sin\theta & 0 \\ \sin\theta & \cos\theta & 0 \\ 0 & 0 & 1 \end{bmatrix}$
  - **Pivot Point Rotation:** $T(x_p, y_p) \cdot R(\theta) \cdot T(-x_p, -y_p)$ *(Yaad rakho: right se left apply hota hai!)*

### Unit III: 2D Viewing & Clipping
- **Window-to-Viewport:**
  $$x_v = x_{vmin} + \frac{x_w - x_{wmin}}{x_{wmax} - x_{wmin}}(x_{vmax} - x_{vmin})$$
  $$y_v = y_{vmin} + \frac{y_w - y_{wmin}}{y_{wmax} - y_{wmin}}(y_{vmax} - y_{vmin})$$
- **Cohen-Sutherland 4-Bit Outcode:** **`T B R L`** (Top, Bottom, Right, Left)
  - `code1 | code2 == 0000` $\rightarrow$ **Trivial Accept** (poori line andar)
  - `code1 & code2 != 0000` $\rightarrow$ **Trivial Reject** (poori line bahar)
  - Else $\rightarrow$ Clip aur repeat!

### Unit IV: 3D Transformations & Projections
- **3D Z-axis Rotation** bilkul 2D rotation jaisi hoti hai ($z$ unchanged).
- **Oblique Projection:** $x_p = x + L_1 \cos\phi \cdot z$, $y_p = y + L_1 \sin\phi \cdot z$.
  - **Cavalier:** $\alpha = 45^\circ, L_1 = 1$ (no foreshortening).
  - **Cabinet:** $\alpha = \arctan(2) \approx 63.4^\circ, L_1 = 0.5$ (more realistic).
- **Perspective Projection** (COP origin pe aur view plane $z=d$): $x_p = \frac{x \cdot d}{z}$, $y_p = \frac{y \cdot d}{z}$ (ya $x / (z/d)$).

### Unit V: Visibility & Illumination
- **Back-Face Test:** $\vec{V} \cdot \vec{N} > 0$ (ya $Ax+By+Cz+D < 0$ inside test depending on view dir) $\rightarrow$ agar view vector se surface normal $90^\circ$ se zyada angle banaye ($\vec{N} \cdot \vec{V}_{to\_eye} < 0$), toh face peeche hai (hidden).
- **Phong Illumination Equation:**
  $$I = I_a k_a + I_l \left[ k_d (\vec{N} \cdot \vec{L}) + k_s (\vec{R} \cdot \vec{V})^n \right]$$

### Unit VI: Curves
- **Bezier Curve:** $P(u) = \sum_{i=0}^{n} P_i \cdot B_{i,n}(u)$, jahan $B_{i,n}(u) = \binom{n}{i} u^i (1-u)^{n-i}$, $0 \le u \le 1$.
- **B-Spline Knots:** Total knots $= n + k + 1$ (jahan $n+1$ control points aur $k$ order hai).

---

*Har topic ko detail aur MCQs ke saath padhne ke liye Unit folders mein jao!*
