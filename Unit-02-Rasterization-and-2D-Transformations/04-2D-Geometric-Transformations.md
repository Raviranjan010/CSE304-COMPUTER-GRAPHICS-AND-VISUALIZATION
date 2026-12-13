# 🔄 Unit II — Part 4: 2D Geometric Transformations

> **Pichle Topic Se Connection:** Ab tak humne static shapes (lines, circles, polygons) banaye aur unme rang bhara. Par animation ka asli maza tab hai jab woh car screen par aage badhe, pahiya ghoome, ya balloon phool kar bada ho jaye! Iske liye hum vertices ke coordinates ko math matrices se badalte hain—aur yahi kehlata hai **2D Geometric Transformations**.

---

## Topic 1: Basic 2D Geometric Transformations (Translation, Rotation, Scaling)

### 🎯 Aasaan Definition
Kisi object ke size, position, ya orientation (angle) ko math formulas lagakar badalne ko **Geometric Transformation** kehte hain.
*Real-life example:* Mobile gallery mein photo ko **ungli se khiskana (Translation)**, **ghoomana (Rotation)**, aur **pinch-zoom karna (Scaling)**!

### 📖 Step-by-Step Explanation
Maano hamara point $P(x, y)$ hai aur transform ke baad naya point $P'(x', y')$ banta hai:

1. **Translation (Khiskana — Rigid Body Move):**
   - Object ko bina ghoomaye ya size badle $(t_x, t_y)$ distance aage move karna:
     $$x' = x + t_x, \quad y' = y + t_y$$
   - *(Notice: Ye **addition** hai, multiplication nahi!)*

2. **Rotation (Ghoomana — Origin `(0,0)` ke around):**
   - Angle $\theta$ se rotate karna (Positive $\theta$ = **Counter-Clockwise / Anti-Clockwise**, Negative $\theta$ = Clockwise):
     $$x' = x \cos\theta - y \sin\theta$$
     $$y' = x \sin\theta + y \cos\theta$$

3. **Scaling (Bada ya Chhota Karna — Origin `(0,0)` ke around):**
   - Scaling factors $(s_x, s_y)$ se multiply karna:
     $$x' = x \cdot s_x, \quad y' = y \cdot s_y$$
   - Agar $s_x = s_y$ $\rightarrow$ **Uniform Scaling** (shape nahi bigadti, jaise square bada square banta hai).
   - Agar $s_x \ne s_y$ $\rightarrow$ **Differential Scaling** (shape khinch jaati hai, jaise square rectangle ban jaata hai).
   - Agar $s > 1$ $\rightarrow$ Bada (Enlarge); agar $0 < s < 1$ $\rightarrow$ Chhota (Shrink).

### 🖼️ ASCII / Text Diagram: 3 Basic Transformations
```text
   TRANSLATION               ROTATION                  SCALING
  [ ] ---> [ ]             [ ]  -->  / \             [ ]  --->  [   ]
  (Shift by tx, ty)        (Rotate by theta)         (Resize by sx, sy)
```

---

## Topic 2: Matrix Representations & Homogeneous Coordinates

### 🎯 Aasaan Definition
**Homogeneous Coordinates** ka matlab hai 2D point $(x, y)$ ko ek extra teesre coordinate ke saath 3D vector **$(x, y, 1)$** likhna (ya $(x_h, y_h, h)$ jahan $x = x_h/h, y = y_h/h$), taaki **Translation (addition)** aur **Rotation/Scaling (multiplication)** sabhi ko ek hi tarah ke **$3 \times 3$ Matrix Multiplication** mein badla ja sake!
*Real-life example:* Jaise alag-alag currencies (Rupees, Dollars, Euros) ko ek common currency (USD) mein convert kar lena taaki sabka hisab ek saath multiply karke ho sake!

### 📖 Step-by-Step Explanation
**Problem kya thi?** Normal 2D mein:
- Scaling/Rotation $2 \times 2$ matrix multiplication hai: $P' = M \cdot P$.
- Par Translation vector addition hai: $P' = P + T$.
- Jab hum 10 steps ek saath combine karna chahte hain, toh `+` aur `×` mixed hone se single matrix nahi ban paati thi!

**Solution (Homogeneous Coordinates):** Point $(x, y)$ ko $(x, y, 1)$ likho. Ab teeno transformations $3 \times 3$ matrices ban jaati hain:

1. **Translation Matrix $T(t_x, t_y)$:**
   $$\begin{bmatrix} x' \\ y' \\ 1 \end{bmatrix} = \begin{bmatrix} 1 & 0 & t_x \\ 0 & 1 & t_y \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} x \\ y \\ 1 \end{bmatrix}$$

2. **Scaling Matrix $S(s_x, s_y)$:**
   $$\begin{bmatrix} x' \\ y' \\ 1 \end{bmatrix} = \begin{bmatrix} s_x & 0 & 0 \\ 0 & s_y & 0 \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} x \\ y \\ 1 \end{bmatrix}$$

3. **Rotation Matrix $R(\theta)$ (Counter-Clockwise):**
   $$\begin{bmatrix} x' \\ y' \\ 1 \end{bmatrix} = \begin{bmatrix} \cos\theta & -\sin\theta & 0 \\ \sin\theta & \cos\theta & 0 \\ 0 & 0 & 1 \end{bmatrix} \begin{bmatrix} x \\ y \\ 1 \end{bmatrix}$$

### 📝 Exam-Style MCQs (Topic 1 & 2)

**Q1. 2D Transformations mein Homogeneous Coordinates use karne ka sabse bada fayda kya hai?**
- A) Point ke coordinates double ho jaate hain
- B) Translation (addition) ko bhi $3 \times 3$ matrix multiplication mein badal kar saare transformations ko ek hi matrix mein combine kiya ja sakta hai
- C) Circle ko square mein badla ja sakta hai
- D) Pixels ki brightness badh jaati hai

> **✅ Sahi Option:** **B) Translation (addition) ko bhi $3 \times 3$ matrix multiplication mein badal kar saare transformations ko ek hi matrix mein combine kiya ja sakta hai**
> - **Kyun sahi hai:** Homogeneous form $(x, y, 1)$ se Translation, Rotation, aur Scaling sabhi $3 \times 3$ matrices ban jaati hain aur unhe aapas mein multiply karke ek single composite matrix banayi ja sakti hai.
> - **Baaki galat kyun hain:** *A, C, D* homogeneous coordinates ke kaam nahi hain.
> - **💡 Practice Hint:** Agar homogeneous point $(6, 9, 3)$ diya ho, toh asli 2D Cartesian point kya hoga? $(6/3, 9/3) = (2, 3)$!

**Q2. Agar $s_x = 2$ aur $s_y = 0.5$ se kisi square ko scale kiya jaye, toh ye kis tarah ki scaling hai?**
- A) Uniform Scaling
- B) Differential (Non-uniform) Scaling
- C) Rigid-body Translation
- D) Identity Transformation

> **✅ Sahi Option:** **B) Differential (Non-uniform) Scaling**
> - **Kyun sahi hai:** Kyunki $s_x \ne s_y$ ($2 \ne 0.5$), isliye square ki width double hogi par height aadhi ho jayegi (shape stretch hogi).
> - **Baaki galat kyun hain:** *A* mein $s_x = s_y$ hona chahiye; *C* mein size nahi badalta; *D* mein $s_x = s_y = 1$ hota hai.
> - **💡 Practice Hint:** Positive $\theta$ hamesha **Counter-Clockwise (Anti-Clockwise)** rotation deta hai!

---

## Topic 3: Inverse Transformations & 2D Composite Transformations

### 🎯 Aasaan Definition
- **Inverse Transformation ($M^{-1}$):** Jo kaam transformation ne kiya hai, use **ulta (undo)** karke object ko wapas purani jagah laana!
  *Real-life example:* `Ctrl + Z` (Undo)! Agar 5 kadam aage gaye, toh 5 kadam peeche aana inverse hai.
- **Composite Transformation:** Kayi saare transformations (jaise pehle translate, phir rotate, phir wapas translate) ko **aapas mein multiply karke ek single matrix** bana lena.

### 📖 Step-by-Step Explanation
1. **Inverse Transformations (Undo Formulas):**
   - **Inverse Translation:** $T^{-1}(t_x, t_y) = T(-t_x, -t_y)$ (bas sign badal do!).
   - **Inverse Rotation:** $R^{-1}(\theta) = R(-\theta) = R^T(\theta)$ (transpose kar do, kyunki $\cos(-\theta) = \cos\theta$ aur $\sin(-\theta) = -\sin\theta$!).
   - **Inverse Scaling:** $S^{-1}(s_x, s_y) = S\left(\frac{1}{s_x}, \frac{1}{s_y}\right)$ (divide/reciprocal kar do!).

2. **2D Composite Transformations (Sabse Important — Pivot & Fixed Point!):**
   - Maano aapko ek object ko origin `(0,0)` par nahi, balki **uske apne center / Pivot Point $(x_p, y_p)$** par ghoomana hai!
   - **3-Step Formula (Right-to-Left Multiply Hota Hai!):**
     1. Pehle Pivot point ko Origin `(0,0)` par laao: **$T(-x_p, -y_p)$**
     2. Ab Origin par $\theta$ angle se ghoomao: **$R(\theta)$**
     3. Ab wapas Pivot point par bhej do: **$T(x_p, y_p)$**
   - **Final Composite Matrix:**
     $$M = T(x_p, y_p) \cdot R(\theta) \cdot T(-x_p, -y_p)$$
   - **Fixed-Point Scaling** (kisi fixed point $(x_f, y_f)$ ke around scale karna):
     $$M = T(x_f, y_f) \cdot S(s_x, s_y) \cdot T(-x_f, -y_f)$$
   - **General Directional Scaling:** Agar $x/y$ axis ke bajaye kisi angle $\theta$ direction mein scale karna ho:
     $$M = R(-\theta) \cdot S(s_x, s_y) \cdot R(\theta)$$ *(ya $R^T \cdot S \cdot R$ depending on axis alignment!)*

### 🖼️ ASCII / Text Diagram: Pivot Point Rotation (3 Steps)
```text
  (xp,yp) [Obj]   --1. T(-xp,-yp)-->  [Obj] at (0,0)  --2. R(theta)-->  [Rotated] at (0,0)
                                                                                |
                                                                         3. T(xp,yp)
                                                                                v
                                                                   [Rotated Obj] at (xp,yp)
```

### 💡 Shortcuts, Memory Tricks & "Confusing Points"
- **🔥 Sabse Badi Galti (Order Matters!):**
  - Matrix multiplication **Commutative nahi hota** ($A \cdot B \ne B \cdot A$)!
  - Agar tum pehle Rotate karke phir Translate karo, ya pehle Translate karke phir Rotate karo—**dono ka result alag aayega!**
  - **Column Vector Convention (`P' = M * P`):** Jo step **sabse pehle** lagana hai, woh point $P$ ke **sabse paas (Right side)** likha jaata hai!

### 📝 Exam-Style MCQs (Topic 3)

**Q1. Kisi object ko uske Pivot Point $(x_p, y_p)$ ke around $\theta$ angle se rotate karne ka sahi matrix multiplication order kya hai (Column vector $P' = M \cdot P$ ke liye)?**
- A) $T(-x_p, -y_p) \cdot R(\theta) \cdot T(x_p, y_p)$
- B) $T(x_p, y_p) \cdot R(\theta) \cdot T(-x_p, -y_p)$
- C) $R(\theta) \cdot T(x_p, y_p) \cdot T(-x_p, -y_p)$
- D) $T(x_p, y_p) \cdot T(-x_p, -y_p) \cdot R(\theta)$

> **✅ Sahi Option:** **B) $T(x_p, y_p) \cdot R(\theta) \cdot T(-x_p, -y_p)$**
> - **Kyun sahi hai:** Column vector $P$ right side mein multiply hota hai, toh sabse pehle $T(-x_p, -y_p)$ lagkar point origin par aayega, phir $R(\theta)$ se ghoomega, aur end mein $T(x_p, y_p)$ se wapas pivot par jayega!
> - **Baaki galat kyun hain:**
>   - *A* mein pehle $+x_p$ add ho jayega (origin se aur door chala jayega!).
>   - *C* aur *D* mein $T(x_p,y_p) \cdot T(-x_p,-y_p) = I$ (cancel) ho jaata hai, toh bas origin ke around rotation bachega!
> - **💡 Practice Hint:** Hamesha right-to-left padho: `P' = Last * Middle * First * P`!

**Q2. Rotation matrix $R(\theta)$ ka inverse $R^{-1}(\theta)$ kiske barabar hota hai?**
- A) $R(\theta)$ ke transpose $R^T(\theta)$ aur $R(-\theta)$ ke
- B) $-R(\theta)$ ke
- C) $S(1/\theta, 1/\theta)$ ke
- D) $T(-\theta, -\theta)$ ke

> **✅ Sahi Option:** **A) $R(\theta)$ ke transpose $R^T(\theta)$ aur $R(-\theta)$ ke**
> - **Kyun sahi hai:** Rotation matrix ek orthogonal matrix hoti hai, isliye iska inverse nikalne ke liye bas iska Transpose kar do ya $\theta$ ko $-\theta$ se replace kar do!
> - **Baaki galat kyun hain:** *B* mein $\cos\theta$ ka sign bhi ulta ho jayega jo galat hai ($\cos(-\theta) = \cos\theta$); *C* aur *D* scaling aur translation hain.
> - **💡 Practice Hint:** Inverse scaling mein reciprocal (`1/sx, 1/sy`) hota hai, negative sign nahi!

---

## Topic 4: Other 2D Transformations (Reflection & Shear)

### 🎯 Aasaan Definition
- **Reflection (Mirror Image):** Kisi line ya axis ke across object ki **bilkul ulti sheeshe (mirror) jaisi photo** banana!
- **Shear (Tirchha Karna):** Object ke ek taraf ko pakad kar doosri taraf se **dhakka dekar tedha kar dena** (jaise taash ki gaddi ko upar se dhakka dekar slanted banana!).

### 📖 Step-by-Step Explanation
1. **Reflection Matrices ($3 \times 3$):**
   - **X-axis ke across ($y \rightarrow -y$):** $\begin{bmatrix} 1 & 0 & 0 \\ 0 & -1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$
   - **Y-axis ke across ($x \rightarrow -x$):** $\begin{bmatrix} -1 & 0 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$
   - **Origin `(0,0)` ke across ($x \rightarrow -x, y \rightarrow -y$):** $\begin{bmatrix} -1 & 0 & 0 \\ 0 & -1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$ *(Ye $180^\circ$ rotation ke barabar hota hai!)*
   - **Line $y = x$ ke across ($x$ aur $y$ swap!):** $\begin{bmatrix} 0 & 1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}$

2. **Shear Matrices ($3 \times 3$):**
   - **X-direction Shear ($sh_x$):** $x' = x + sh_x \cdot y$, $y' = y$ (jinka $y$ zyada hai woh zyada shift honge!).
     $$\begin{bmatrix} 1 & sh_x & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$$
   - **Y-direction Shear ($sh_y$):** $x' = x$, $y' = y + sh_y \cdot x$.
     $$\begin{bmatrix} 1 & 0 & 0 \\ sh_y & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$$

### 🖼️ ASCII / Text Diagram: Reflection & Shear
```text
   REFLECTION (about Y-axis)          X-SHEAR (sh_x > 0)
      +---+   |   +---+              +-------+       /-------/
      | F |   |   | ꟻ |              |       |  --> /       /
      +---+   |   +---+              +-------+     +-------+ (Base fixed, top shifted!)
```

### 💡 Shortcuts & "Important to Remember"
- **Rigid-Body Transformation:** Sirf **Translation, Rotation, aur Reflection** mein object ka size aur shape change nahi hota (angles & lengths preserved). Scaling aur Shear shape/size badal dete hain!
- **Affine Transformation:** Koi bhi transformation jo Translation, Rotation, Scaling, Reflection, Shear se bane—isme **parallel lines hamesha parallel rehti hain**!

### 📝 Exam-Style MCQs (Topic 4)

**Q1. Agar kisi 2D point $(x, y)$ ko Origin `(0, 0)` ke across reflect kiya jaye, toh woh kis angle ke rotation ke bilkul barabar hota hai?**
- A) $90^\circ$ rotation
- B) $180^\circ$ rotation
- C) $270^\circ$ rotation
- D) $360^\circ$ rotation

> **✅ Sahi Option:** **B) $180^\circ$ rotation**
> - **Kyun sahi hai:** Origin reflection mein $(x, y) \rightarrow (-x, -y)$ hota hai. Aur $R(180^\circ)$ mein $\cos(180^\circ) = -1, \sin(180^\circ) = 0$ rakho toh bhi $(-x, -y)$ hi milta hai!
> - **Baaki galat kyun hain:** *A* mein $(-y, x)$ milta hai; *C* mein $(y, -x)$ milta hai; *D* mein wahi $(x, y)$ milta hai.
> - **💡 Practice Hint:** Line $y = x$ ke across reflection mein $(x, y) \rightarrow (y, x)$ hota hai; aur $y = -x$ ke across $(-y, -x)$ hota hai!

**Q2. Square ko horizontal X-direction mein shear karne ($sh_x = 2$) se woh kis shape mein badal jayega?**
- A) Circle
- B) Parallelogram (Samantar chaturbhuj)
- C) Triangle
- D) Point

> **✅ Sahi Option:** **B) Parallelogram (Samantar chaturbhuj)**
> - **Kyun sahi hai:** Shear ek affine transformation hai jo parallel lines ko parallel rakhta hai, bas $90^\circ$ ke angles ko tedha kar deta hai—isliye square/rectangle ek parallelogram ban jaata hai.
> - **Baaki galat kyun hain:** *A, C, D* straight parallel edges ko maintain nahi karte.
> - **💡 Practice Hint:** X-shear mein $y$-coordinate nahi badalta ($y'=y$); Y-shear mein $x$-coordinate nahi badalta ($x'=x$).

---

> **🎉 Unit II Complete!** Humne rasterization (DDA, Bresenham, Circle, Ellipse, Area Fills) aur saare 2D Geometric Transformations jeet liye!
>
> **➡️ Agle Unit Ki Ore (Unit III):** Maan lo tumne ek poora 2D city map bana diya (buildings, roads, cars). Par user ke monitor par sirf ek **chhota sa hissa (Window)** hi dikhana hai, aur jo cheezein us window ke bahar hain unhe **kaat (Clip)** kar hatana hai! Chalo chalte hain [Unit III — Part 1: 2D Viewing Pipeline & Viewport](../Unit-03-2D-Viewing-and-Clipping/01-2D-Viewing-Pipeline-and-Viewport.md).
