# 🎥 Unit IV — Part 2: 3D Viewing Pipeline & Projection Transformations

> **Pichle Topic Se Connection:** Pichli file mein humne 3D objects ko World space mein sajaya. Par aapke monitor par sirf `X` aur `Y` pixels hain, `Z` depth nahi hai! Ab hum ek **Virtual Camera** lagayenge, decide karenge ki camera kis taraf dekh raha hai (**3D Viewing Pipeline**), aur phir 3D duniya ko flat 2D parde par **Project** karenge (kabhi blueprint ki tarah **Orthogonal/Oblique**, toh kabhi asli aankh ki tarah **Perspective**)!

---

## Topic 1: 3D Viewing Pipeline & Camera (UVN) Coordinate System

### 🎯 Aasaan Definition
**3D Viewing Pipeline** ek step-by-step process hai jo 3D objects ko **World Coordinates** se guzaar kar ek **2D View Plane** par project karta hai aur **3D Clipping** karke monitor ke **2D Viewport** par dikhata hai!
*Real-life example:* Jaise ek film director shooting karta hai: pehle set lagata hai (World), phir camera ki position aur angle set karta hai (Viewing/UVN), phir camera lens se 3D scene 2D film reel par capture hota hai (Projection), aur finally theatre ki screen par chalta hai (Viewport)!

### 📖 Step-by-Step Explanation
1. **Pipeline Stages:**
   - **MC $\rightarrow$ WC:** Objects ko World mein rakho (Modeling Transformation).
   - **WC $\rightarrow$ VC (Viewing Coordinates):** Camera ki jagah (**View Reference Point — VRP**), dekhne ki direction (**View Plane Normal — $\vec{N}$**), aur camera seedha hai ya tedha (**View-Up Vector — $\vec{V}$**) set karke ek naya **`(u, v, n)` camera coordinate system** banate hain!
   - **VC $\rightarrow$ Projection Coordinates:** 3D ko Parallel ya Perspective tarike se project karte hain.
   - **Projection $\rightarrow$ Normalized View Volume & 3D Clipping:** View volume ke bahar ke 3D objects ko kaat dete hain.
   - **Normalized $\rightarrow$ Viewport / Device Coordinates:** 2D screen par draw karte hain (hidden surface removal ke saath!).

### 🖼️ ASCII / Text Diagram: 3D Viewing Pipeline
```text
[MC] --> [WC] --> [VC (u,v,n Camera)] --> [Projection (Parallel/Persp)] --> [Clip & Normalize] --> [2D Viewport]
```

---

## Topic 2: Projection Transformations (Parallel vs Perspective Overview)

### 🎯 Aasaan Definition
**Projection** ka matlab hai **3D coordinates `(x, y, z)` ko 2D plane `(x_p, y_p)` par flatten (chhapna)**, jahan object ke har point se **Projectors (light rays)** nikal kar View Plane se takraati hain!

### 📖 Two Main Families of Projection
1. **Parallel Projection:** Projectors aapas mein **parallel** hoti hain (Center of Projection **Infinity** par hota hai).
   - **Size distance ke saath chhota nahi hota!** (Exact measurements aur parallel lines preserve rehti hain—Architecture/CAD ke liye best).
   - Types: **Orthogonal (Orthographic & Axonometric)** aur **Oblique (Cavalier & Cabinet)**.
2. **Perspective Projection:** Saari projectors ek single point par milti hain jise **Center of Projection (COP)** ya Eye kehte hain (finite distance par).
   - **Foreshortening hoti hai:** Door ki cheezein **chhoti** dikhti hain aur parallel lines ek **Vanishing Point** par milti nazar aati hain—bilkul hamari aankh ya DSLR camera jaisa realistic look!

---

## Topic 3: Orthogonal Projections (Orthographic & Axonometric)

### 🎯 Aasaan Definition
**Orthogonal Projection** ek aisi parallel projection hai jisme projectors View Plane ke saath bilkul **$90^\circ$ (Perpendicular)** angle banati hain!
*Real-life example:* Jaise kisi ghar ka **Front View, Top View, aur Side View** blueprint naksha—bilkul seedhe samne se dekha gaya, koi depth distortion nahi!

### 📖 Step-by-Step Explanation
1. **Multiview Orthographic Projection:**
   - Jab View Plane kisi ek principal axis ke perpendicular ho: **Front View** (XY plane, $z$ drop kar do: $(x, y, z) \rightarrow (x, y)$), **Top View** (XZ plane), **Side View** (YZ plane).
   - *Kami:* Ek view mein sirf 2 dimensions dikhte hain, 3D feel nahi aati!
2. **Axonometric Orthographic Projection:**
   - Projectors ab bhi View Plane ke $90^\circ$ hain, par **Object (ya View Plane) tilted** hota hai taaki ek hi photo mein object ke **teeno faces (Front, Top, Side)** ek saath dikh sakein!
   - **Isometric Projection** (Sabse famous!): View plane teeno X, Y, Z axes se **barabar angle** banata hai (axes aapas mein $120^\circ$ par dikhte hain, equal foreshortening!).
3. **Orthogonal Viewing Volume:** Ek rectangular dabba (**Rectangular Parallelepiped**).

---

## Topic 4: Oblique Parallel Projections (Cavalier vs Cabinet)

### 🎯 Aasaan Definition
**Oblique Projection** mein projectors aapas mein toh parallel hoti hain, par View Plane par **$90^\circ$ par nahi**, balki kisi **tirchhe angle ($\alpha \ne 90^\circ$)** par takraati hain!
*Real-life example:* Jab aap notebook par ek cube banate ho: pehle ek seedha front square banaya, aur phir uske konon se $45^\circ$ par tirchhi lines peeche kheench kar doosra square jod diya!

### 📖 Step-by-Step Explanation & Formulas
Maano front face View Plane (`z = 0`) par hai. Point `(x, y, z)` ka projection `(x_p, y_p)` hoga:
$$x_p = x + L_1 \cdot z \cdot \cos\phi, \quad y_p = y + L_1 \cdot z \cdot \sin\phi$$
jahan $L_1 = \cot\alpha$ depth scaling factor hai aur $\phi$ screen par angle hai. Iske **2 super-famous types** hain:

1. **Cavalier Projection:**
   - Angle $\alpha = \mathbf{45^\circ}$, isliye **$L_1 = \cot(45^\circ) = 1$**.
   - Matlab depth (`Z`) wali edges **poori true length (100%)** ki dikhti hain!
   - *Problem:* Aankhon ko lagta hai ki object thoda zyada lamba/khincha hua hai.
2. **Cabinet Projection:**
   - Angle $\alpha = \arctan(2) \approx \mathbf{63.4^\circ}$, isliye **$L_1 = \cot(63.4^\circ) = 0.5$**.
   - Matlab depth (`Z`) wali edges **aadhi (50% length)** kar di jaati hain!
   - *Fayda:* Dekhne mein **zyada natural aur realistic** lagta hai (furniture/cabinet drawings mein use hota hai!).

### 🖼️ ASCII / Text Diagram: Orthogonal vs Cavalier vs Cabinet
```text
   ORTHOGONAL (Front)        CAVALIER (L1 = 1)           CABINET (L1 = 0.5)
      +-------+                +-------+                  +-------+
      |       |               /       /|                 /       /|
      |       |              +-------+ |                +-------+ |
      +-------+              |       | +                |       | +
  (Depth nahi dikhti)        |       |/                 +-------+/
                             +-------+  (Lambi depth)   (Chhoti realistic depth)
```

---

## Topic 5: Perspective Projections

### 🎯 Aasaan Definition
**Perspective Projection** mein saari projectors ek single **Center of Projection (COP)** (hamari aankh) par jaakar milti hain, jisse **door ki cheezein chhoti** aur **paas ki cheezein badi** dikhti hain!
*Real-life example:* Railway ki patri (tracks) par khade hokar door dekho—dono parallel patriyaan aage jaakar ek point par milti hui lagti hain (**Vanishing Point**)!

### 📖 Step-by-Step Explanation
1. **Simple Formula (COP origin `(0,0,0)` par, View Plane `z = d` par):**
   - Similar triangles se:
     $$x_p = \frac{x \cdot d}{z} = \frac{x}{z/d}, \quad y_p = \frac{y \cdot d}{z} = \frac{y}{z/d}$$
   - Dekho! **`z` denominator mein hai**—isliye jaise-jaise depth ($z$) badhegi, $x_p$ aur $y_p$ **chhote** hote jayenge (**Perspective Foreshortening**)!
   - Homogeneous matrix mein $z$-divide lane ke liye last row mein $[0 \quad 0 \quad 1/d \quad 0]$ rakhte hain aur baad mein $w$-component se divide (**Perspective Divide**) karte hain!
2. **Vanishing Points (1-Point, 2-Point, 3-Point Perspective):**
   - Parallel lines jo view plane ke parallel **nahi** hain, woh ek point par milti lagti hain jise **Vanishing Point** kehte hain.
   - **1-Point Perspective:** View plane sirf **1 axis** (usually Z) ko cut karta hai $\rightarrow$ 1 vanishing point (jaise railway track/corridor).
   - **2-Point Perspective:** View plane **2 axes** ko cut karta hai $\rightarrow$ 2 vanishing points (building ka corner view).
   - **3-Point Perspective:** View plane **teeno axes** ko cut karta hai $\rightarrow$ 3 vanishing points (ooche sky-scraper ko neeche ya upar se dekhna).
3. **Perspective Viewing Volume:** Ek kati hui pyramid jise **View Frustum** kehte hain!

### 🖼️ ASCII / Text Diagram: Parallel vs Perspective Projection
```text
   PARALLEL PROJECTION                     PERSPECTIVE PROJECTION
   -----------------> [View]               \
   -----------------> [Plane]               +---> [View Plane] ---> (COP / Eye)
   ----------------->                       /
   (Rays Parallel, COP at Infinity)        (Rays Converge at COP, Frustum Volume)
```

### 💡 Shortcuts, Memory Tricks & "Confusing Points"
- **🔥 Sabse Important Comparison Table:**
| Type | COP Distance | Projectors Angle | True Size / Parallelism? | View Volume Shape |
| :--- | :--- | :--- | :--- | :--- |
| **Orthogonal** | Infinity | $90^\circ$ to View Plane | **Haan** (Exact measurements) | Rectangular Box |
| **Oblique** | Infinity | $\ne 90^\circ$ (45°/63.4°) | Front face true size; parallel preserved | Slanted Box (Parallelepiped) |
| **Perspective** | Finite | Converge at COP | **Nahi!** (Foreshortening, Vanishing points) | **Frustum** (Truncated Pyramid) |

- **Desi Trick (Cavalier vs Cabinet):**
  - **Cavalier** mein **'L'** hai $\rightarrow$ **Lamba / Full** depth ($L_1 = 1$, $45^\circ$).
  - **Cabinet** matlab **Aadha dabba** $\rightarrow$ **Half** depth ($L_1 = 0.5$, $63.4^\circ$).

### 📝 Exam-Style MCQs (Topics 1–5)

**Q1. Oblique Projection mein agar depth wali edges ki length asli length ki aadhi ($L_1 = 0.5$) rakhi jaye aur projectors view plane se $\approx 63.4^\circ$ par hon, toh ye kaunsi projection hai?**
- A) Cavalier Projection
- B) Cabinet Projection
- C) Isometric Projection
- D) Perspective Projection

> **✅ Sahi Option:** **B) Cabinet Projection**
> - **Kyun sahi hai:** Cabinet projection mein depth foreshortening factor $L_1 = 0.5$ ($\alpha = \arctan(2) \approx 63.4^\circ$) hota hai taaki object zyada natural dikhe.
> - **Baaki galat kyun hain:**
>   - *A (Cavalier)* mein $L_1 = 1$ aur $\alpha = 45^\circ$ hota hai (full depth).
>   - *C (Isometric)* ek orthogonal projection hai (oblique nahi).
>   - *D (Perspective)* mein rays ek COP point par milti hain, parallel nahi hotin.
> - **💡 Practice Hint:** Agar pooche "$L_1 = 1$ aur $\alpha = 45^\circ$ kis oblique projection mein hota hai?", toh **Cavalier** tick karna!

**Q2. Perspective Projection mein agar View Plane teenon coordinate axes (X, Y, Z) ko intersect karta hai, toh kitne Vanishing Points banenge?**
- A) 1 Vanishing Point
- B) 2 Vanishing Points
- C) 3 Vanishing Points
- D) 0 Vanishing Points

> **✅ Sahi Option:** **C) 3 Vanishing Points**
> - **Kyun sahi hai:** Har woh principal axis jise view plane cut karta hai, uske parallel lines ek principal vanishing point banati hain—teeno axes cut hue toh **3 Vanishing Points**!
> - **Baaki galat kyun hain:** *A* tab hota jab sirf 1 axis cut ho; *B* jab 2 axes cut hon; *D* parallel projection mein hota hai.
> - **💡 Practice Hint:** Perspective projection ka viewing volume **View Frustum** hota hai, jabki Orthogonal ka **Rectangular Box**!

**Q3. Inme se kis projection mein "Parallel lines hamesha parallel rehti hain" aur "Door jaane par object chhota nahi hota"?**
- A) Perspective Projection
- B) Parallel Projection (Orthogonal aur Oblique)
- C) 3-Point Vanishing Projection
- D) Eye-Ray Projection

> **✅ Sahi Option:** **B) Parallel Projection (Orthogonal aur Oblique)**
> - **Kyun sahi hai:** Parallel projection mein COP infinity par hota hai, isliye projectors parallel rehti hain aur na toh foreshortening hoti hai aur na parallel lines aapas mein milti hain.
> - **Baaki galat kyun hain:** *A* aur *C* mein lines vanishing points par milti hain aur door ki cheezein chhoti hoti hain; *D* koi standard projection type nahi hai.
> - **💡 Practice Hint:** Engineering CAD blueprints ke liye hamesha **Orthographic (Parallel)** projection use hoti hai, aur realistic 3D games ke liye **Perspective**!

---

> **➡️ Agle Topic Ki Ore:** 2D mein toh humne sirf ek rectangle window ke bahar ki cheezein kaati thin (Unit III). Par 3D mein hamara Camera ek **3D Box ya 3D View Frustum** dekh raha hota hai—jisme Left, Right, Top, Bottom ke saath-saath **Near (Paas)** aur **Far (Door)** ki deewarein bhi hoti hain! Chalo dekhte hain **3D Clipping Algorithms** [03-3D-Clipping-Algorithms.md](./03-3D-Clipping-Algorithms.md) mein!
