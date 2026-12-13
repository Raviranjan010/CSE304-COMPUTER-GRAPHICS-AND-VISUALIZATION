# 🧊 Unit IV — Part 1: 3D Geometric Transformations

> **Pichle Topic Se Connection:** Unit II aur III mein humne 2D flat shapes (X aur Y) ko move, rotate, aur clip kiya. Ab hum **3D duniya** mein kadam rakh rahe hain—jahan ek teesra axis **`Z` (Depth / Gehraai)** aa jaata hai! 3D transformations bilkul 2D jaisi hi hain, bas `3 × 3` matrix ki jagah **`4 × 4` Homogeneous Matrix** (`(x, y, z, 1)`) use hoti hai!

---

## Topic 1: 3D Translation, Rotation & Scaling

### 🎯 Aasaan Definition
Kisi 3D object (jaise cube, car, game character) ke 3D coordinates `(x, y, z)` ko `$4 \times 4$` homogeneous matrices se shift (**Translation**), ghoomana (**Rotation**), ya resize (**Scaling**) karna.
*Real-life example:*
- **Translation:** Drone ko aage-peeche (`Z`), left-right (`X`), upar-neeche (`Y`) udana.
- **Rotation:** Aeroplane ka **Pitch** (X-axis pe naak upar-neeche), **Yaw** (Y-axis pe left-right mudna), aur **Roll** (Z-axis pe pankh jhukana)!
- **Scaling:** 3D printer mein kisi model ko double size ka banana.

### 📖 Step-by-Step Explanation (4×4 Matrices — Right-Handed Coordinate System)

1. **3D Translation $T(t_x, t_y, t_z)$:**
   - $x' = x + t_x, \quad y' = y + t_y, \quad z' = z + t_z$.
   $$T = \begin{bmatrix} 1 & 0 & 0 & t_x \\ 0 & 1 & 0 & t_y \\ 0 & 0 & 1 & t_z \\ 0 & 0 & 0 & 1 \end{bmatrix}$$

2. **3D Scaling $S(s_x, s_y, s_z)$ (Origin ke around):**
   - $x' = x \cdot s_x, \quad y' = y \cdot s_y, \quad z' = z \cdot s_z$.
   $$S = \begin{bmatrix} s_x & 0 & 0 & 0 \\ 0 & s_y & 0 & 0 \\ 0 & 0 & s_z & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}$$

3. **3D Rotation (3 Axes: Z, X, Y — Dhyan Se Dekho!):**
   - **About Z-axis ($R_z(\theta)$):** Bilkul 2D rotation jaisi ($z$ unchanged):
     $$R_z(\theta) = \begin{bmatrix} \cos\theta & -\sin\theta & 0 & 0 \\ \sin\theta & \cos\theta & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}$$
   - **About X-axis ($R_x(\theta)$):** ($x$ unchanged; $y$ aur $z$ ghoomte hain):
     $$R_x(\theta) = \begin{bmatrix} 1 & 0 & 0 & 0 \\ 0 & \cos\theta & -\sin\theta & 0 \\ 0 & \sin\theta & \cos\theta & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}$$
   - **About Y-axis ($R_y(\theta)$) — ⚠️ EXAM TRAP (Sign Palat Jaata Hai!):**
     ($y$ unchanged; cyclic order `Z -> X -> Y` ki wajah se top-right mein **`+sin`** aur bottom-left mein **`-sin`** hota hai!):
     $$R_y(\theta) = \begin{bmatrix} \cos\theta & 0 & \mathbf{\sin\theta} & 0 \\ 0 & 1 & 0 & 0 \\ \mathbf{-\sin\theta} & 0 & \cos\theta & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}$$

### 🖼️ ASCII / Text Diagram: Right-Handed 3D Axes & Cyclic Rotation Rule
```text
        Y ^ (Up)
          |
          |         Cyclic Rule for Positive Rotation:
          +-----> X (Right)    X -> Y -> Z -> X
         /                     (Z-axis: X to Y)
        v                      (X-axis: Y to Z)
       Z (Towards Viewer)      (Y-axis: Z to X <-- Isliye sin ka sign ulta!)
```

### 💡 Shortcuts, Memory Tricks & "Confusing Points"
- **🔥 Sabse Bada Exam Trap (`R_y(theta)` ka `-sin` kahan hota hai?):**
  - `R_z` aur `R_x` mein `-\sin\theta` **upar-right** hota hai aur `+\sin\theta` **neeche-left**.
  - Par **`R_y(\theta)`** mein `+\sin\theta` **upar-right** `(row 1, col 3)` aur `-\sin\theta` **neeche-left** `(row 3, col 1)` hota hai! Kyun? Kyunki right-hand rule mein `Z` ko `X` ki taraf ghoomane ko positive $Y$-rotation kehte hain!

### 📝 Exam-Style MCQs (Topic 1)

**Q1. 3D Homogeneous Coordinates mein kisi point ko represent karne aur transformations karne ke liye matrix ka size kya hota hai?**
- A) $2 \times 2$
- B) $3 \times 3$
- C) $4 \times 4$
- D) $3 \times 4$

> **✅ Sahi Option:** **C) $4 \times 4$**
> - **Kyun sahi hai:** 3D point `(x, y, z)` ko homogeneous form `(x, y, z, 1)` mein likha jaata hai (4 elements), isliye transformation matrix `$4 \times 4$` hoti hai.
> - **Baaki galat kyun hain:** *B ($3 \times 3$)* 2D homogeneous coordinates ke liye hoti hai (ya 3D without translation); *A* aur *D* invalid hain.
> - **💡 Practice Hint:** 2D = $3 \times 3$ matrix; 3D = $4 \times 4$ matrix!

**Q2. 3D Y-axis ke around $\theta$ angle se positive (counter-clockwise) rotation ki matrix mein $(row=1, col=3)$ aur $(row=3, col=1)$ par kya values hoti hain?**
- A) $-\sin\theta$ aur $+\sin\theta$
- B) $+\sin\theta$ aur $-\sin\theta$
- C) $\cos\theta$ aur $-\cos\theta$
- D) $0$ aur $1$

> **✅ Sahi Option:** **B) $+\sin\theta$ aur $-\sin\theta$**
> - **Kyun sahi hai:** Cyclic order `Z -> X -> Y` ke hisaab se Y-axis rotation `Z` ko `X` ki taraf modta hai, isliye $x' = x\cos\theta + z\sin\theta$ aur $z' = -x\sin\theta + z\cos\theta$ hota hai!
> - **Baaki galat kyun hain:** *A* pattern `R_x` aur `R_z` mein hota hai, `R_y` mein nahi! *C* aur *D* galat hain.
> - **💡 Practice Hint:** Yaad rakho: **"Y wala Ulta hai!"** (`R_y` mein `+sin` upar, `-sin` neeche).

---

## Topic 2: Composite 3D & Other 3D Transformations (Reflection & Shear)

### 🎯 Aasaan Definition
- **Composite 3D Transformation:** Kayi 3D matrices ko multiply karke ek single `$4 \times 4$` matrix banana—jaise **Fixed-Point 3D Scaling** ya **Arbitrary Axis ke around 3D Rotation**!
- **3D Reflection:** Kisi 2D plane (`XY`, `YZ`, ya `XZ`) ke across object ka mirror image banana.
- **3D Shear:** Kisi axis ko base maankar doosre axes ke along object ko tedha (slant) karna.

### 📖 Step-by-Step Explanation

1. **Composite 3D Transformations:**
   - **3D Fixed-Point Scaling** (point $(x_f, y_f, z_f)$ ke around):
     $$M = T(x_f, y_f, z_f) \cdot S(s_x, s_y, s_z) \cdot T(-x_f, -y_f, -z_f)$$
   - **3D Rotation About an Arbitrary Axis ($P_1$ se $P_2$ tak):** *(7-Step Pipeline — Exam mein steps poochte hain!)*
     1. Axis ke base point $P_1$ ko origin par **Translate** karo: $T(-x_1, -y_1, -z_1)$.
     2. Axis ko **Rotate** karke **Z-axis** ke saath align karo: pehle X-axis ke around $\alpha$ rotate karke XZ plane mein laao ($R_x(\alpha)$), phir Y-axis ke around $\beta$ rotate karke Z-axis pe laao ($R_y(\beta)$).
     3. Ab Z-axis ke around apni desired angle $\theta$ se **Rotate** karo: $R_z(\theta)$.
     4. Saare alignment aur translation steps ko **Inverse** karke wapas bhej do: $T(P_1) \cdot R_x(-\alpha) \cdot R_y(-\beta) \cdot R_z(\theta) \cdot R_y(\beta) \cdot R_x(\alpha) \cdot T(-P_1)$!
     *(Note: Yahan order dhyan se right-to-left: Pehle $T(-P_1) \rightarrow R_x(\alpha) \rightarrow R_y(\beta) \rightarrow R_z(\theta) \rightarrow R_y(-\beta) \rightarrow R_x(-\alpha) \rightarrow T(P_1)$.)*

2. **3D Reflection (Across Coordinate Planes):**
   - **XY-plane ke across:** $x, y$ same, **$z \rightarrow -z$** (matrix diagonal: `[1, 1, -1, 1]`).
   - **YZ-plane ke across:** $y, z$ same, **$x \rightarrow -x$** (matrix diagonal: `[-1, 1, 1, 1]`).
   - **XZ-plane ke across:** $x, z$ same, **$y \rightarrow -y$** (matrix diagonal: `[1, -1, 1, 1]`).

3. **3D Shearing:**
   - **Z-axis Shear (relative to Z):** $x' = x + sh_x \cdot z$, $y' = y + sh_y \cdot z$, $z' = z$.
     $$SH_z = \begin{bmatrix} 1 & 0 & sh_x & 0 \\ 0 & 1 & sh_y & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix}$$

### 🖼️ ASCII / Text Diagram: Arbitrary Axis Rotation Idea
```text
[Arbitrary Axis] --1. Translate to Origin--> --2. Align to Z-axis (Rx, Ry)--> --3. Rotate Rz(theta)-->
                                                                                          |
[Back to Original Place] <--5. Inverse Translate-- <--4. Inverse Align (Ry^-1, Rx^-1)-----+
```

### 📝 Exam-Style MCQs (Topic 2)

**Q1. Agar kisi 3D point $(3, 4, 5)$ ko `XY-plane` ke across reflect kiya jaye, toh naya coordinate kya hoga?**
- A) $(-3, -4, 5)$
- B) $(3, 4, -5)$
- C) $(-3, 4, 5)$
- D) $(3, -4, -5)$

> **✅ Sahi Option:** **B) $(3, 4, -5)$**
> - **Kyun sahi hai:** XY-plane par $x$ aur $y$ same rehte hain, sirf uske perpendicular axis yaani **$z$ ka sign palat kar $-z$** ho jaata hai!
> - **Baaki galat kyun hain:** *A* mein Z-axis ke across rotation ($180^\circ$) ho gaya; *C* YZ-plane reflection hai; *D* X-axis $180^\circ$ rotation hai.
> - **💡 Practice Hint:** Trick: Plane ke naam mein jo axis **GAYAB** hai (`XY` mein `Z` gayab hai), bas usi ka sign `-` kar do!

**Q2. 3D mein kisi arbitrary axis ke around $\theta$ angle se rotate karne ke liye total kitne basic transformation matrices multiply hoti hain?**
- A) 3 matrices
- B) 5 matrices
- C) 7 matrices
- D) 2 matrices

> **✅ Sahi Option:** **C) 7 matrices**
> - **Kyun sahi hai:** 3 steps align karne ke ($T, R_x, R_y$), 1 main rotation ($R_z(\theta)$), aur 3 steps wapas undo karne ke ($R_y^{-1}, R_x^{-1}, T^{-1}$) $\rightarrow$ Total **7 matrices**!
> - **Baaki galat kyun hain:** *A (3)* 2D pivot rotation mein hoti hain; *B* aur *D* poora 3D arbitrary alignment complete nahi kar paate.
> - **💡 Practice Hint:** 2D Pivot Rotation = **3 matrices**; 3D Arbitrary Axis Rotation = **7 matrices**!

---

> **➡️ Agle Topic Ki Ore:** 3D objects ko space mein move aur rotate karna toh aa gaya. Par hamari aankh aur laptop screen dono **2D flat** hain! Toh ek 3D cube ya room ko flat 2D screen par kaise utaarein (**Project** karein)? Chalo seekhte hain **3D Viewing Pipeline aur Projections (Orthogonal, Oblique, Perspective)** [02-3D-Viewing-Pipeline-and-Projections.md](./02-3D-Viewing-Pipeline-and-Projections.md) mein!
