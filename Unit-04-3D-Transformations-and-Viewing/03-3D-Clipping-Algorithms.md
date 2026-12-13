# 📦 Unit IV — Part 3: 3D Clipping Algorithms

> **Pichle Topic Se Connection:** Pichli file mein humne dekha ki 3D Camera ke samne ek **3D View Volume** hota hai—Orthogonal mein ek **3D Rectangular Box** aur Perspective mein ek **3D View Frustum**. Jo objects camera ke peeche hain, ya bahut zyada door hain, ya left/right/top/bottom ke bahar hain, unhe 2D screen par laane se pehle hi 3D mein **Clip** karna zaroori hai! Chalo dekhte hain kaise 2D clipping algorithms 3D mein upgrade hote hain.

---

## Topic 1: 3D Clipping & View Volume Boundaries

### 🎯 Aasaan Definition
**3D Clipping** ka matlab hai 3D viewing volume ke **6 planes (Left, Right, Bottom, Top, Near/Front, Far/Back)** ke bahar aane wale points, lines, aur polygons ko kaat kar hata dena!
*Real-life example:* Jaise ek aquarium (kaanch ka 3D box) ke andar ki machhliyaan hi tumhe dikhni chahiye—agar koi cheez aquarium ki left, right, top, bottom, aage (near) ya peeche (far) deewar ke bahar hai, toh woh scene se cut ho jaati hai!

### 📖 Step-by-Step Explanation

#### 1. Canonical View Volume (Normalization Ka Fayda!)
- Perspective **Frustum** tirchha (slanted) hota hai, uski equations par seedhe clipping karna mushkil hota hai.
- Isliye pehle hum View Frustum ko transform karke ek **Canonical View Volume (Seedha Cube `[-1, +1] × [-1, +1] × [-1, +1]` ya `[0, 1]`)** mein badal dete hain!
- Ab Orthogonal ho ya Perspective, **dono par ek hi simple 6-plane box clipping** lag jaati hai!

#### 2. 3D Cohen-Sutherland Algorithm (6-Bit Region Code!)
- 2D mein 4 boundaries thin (`TBRL` = 4 bits).
- 3D mein **6 boundaries** hain, isliye har endpoint $(x, y, z)$ ko **6-Bit Region Code** milta hai: **`F N T B R L`** *(ya Back/Front, Top/Bottom, Right/Left)*:
  - **Bit 6 (`F` — Far / Back):** `1` if $z < z_{min}$ (ya behind Far plane)
  - **Bit 5 (`N` — Near / Front):** `1` if $z > z_{max}$ (ya in front of Near plane)
  - **Bit 4 (`T` — Top):** `1` if $y > y_{max}$
  - **Bit 3 (`B` — Bottom):** `1` if $y < y_{min}$
  - **Bit 2 (`R` — Right):** `1` if $x > x_{max}$
  - **Bit 1 (`L` — Left):** `1` if $x < x_{min}$
- **Bilkul wahi 3 Rules (bas 6 bits pe!):**
  1. **`(code1 | code2) == 000000`** $\rightarrow$ **Trivial Accept** (poori 3D line cube ke andar hai!).
  2. **`(code1 & code2) != 000000`** $\rightarrow$ **Trivial Reject** (dono endpoints kisi ek hi plane ke bahar hain!).
  3. **Else** $\rightarrow$ Parametric line equation use karke boundary plane se intersection nikalo aur clip karo!
- **3D Parametric Line Equations ($0 \le u \le 1$):**
  $$x = x_1 + u(x_2 - x_1), \quad y = y_1 + u(y_2 - y_1), \quad z = z_1 + u(z_2 - z_1)$$
  *(Maano Right plane $x = x_{max}$ pe clip karna hai, toh $u = \frac{x_{max} - x_1}{x_2 - x_1}$ nikal kar $y$ aur $z$ mein put kar do!)*

#### 3. 3D Liang-Barsky Line Clipping (Fast Parametric Method!)
- Cohen-Sutherland mein baar-baar intersection nikalna padta hai. **Liang-Barsky** seedha parametric inequalities ($0 \le u \le 1$) use karke **6 planes** ke liye $u_1$ (maximum entering value) aur $u_2$ (minimum exiting value) nikalta hai:
  - Agar $u_1 > u_2$ $\rightarrow$ Line poori bahar (**Reject**).
  - Agar $u_1 \le u_2$ $\rightarrow$ Clipped endpoints seedha $u_1$ aur $u_2$ par mil jaate hain! (Faster than Cohen-Sutherland!)

#### 4. Homogeneous Coordinate Clipping (Perspective Divide Se Pehle!)
- **Super Important Concept:** Perspective projection mein $(x, y, z, w)$ par $w$ se divide karne se pehle hi **4D Homogeneous Clipping** kar leni chahiye (`-w <= x <= w`, `-w <= y <= w`, `-w <= z <= w`)! Kyun? Kyunki agar koi point camera ke peeche ($z = 0$ ya $w \le 0$) hua, toh divide by zero ya sign flip hokar object ulta screen par aa jayega!

### 🖼️ ASCII / Text Diagram: 6 Planes of 3D Clipping Volume
```text
           +------------------+  (Top)
          /|                 /|
         / |     (Far)      / |
        +------------------+  |
  (Left)|  |       *       |  | (Right)
        |  +---------------+--+
        | /     (Near)     | /
        |/                 |/
        +------------------+ (Bottom)
     (6 Planes => 6-Bit Outcode = 27 Regions in 3D Space!)
```

### 💡 Shortcuts, Memory Tricks & "Important to Remember"
- **2D vs 3D Cohen-Sutherland:**
  - 2D: 4 boundaries $\rightarrow$ **4-bit code** $\rightarrow$ Space divided into $3^2 = \mathbf{9}$ regions.
  - 3D: 6 boundaries $\rightarrow$ **6-bit code** $\rightarrow$ Space divided into $3^3 = \mathbf{27}$ regions!
- **Canonical View Volume:** Har projection ko ek unit cube mein normalize karne se ek hi 3D clipper dono (Orthogonal aur Perspective) ke liye kaam aa jaata hai!

### 📝 Exam-Style MCQs (Topic 1)

**Q1. 3D Cohen-Sutherland line clipping algorithm mein har endpoint ko kitne bits ka region code (outcode) diya jaata hai aur ye 3D space ko kitne regions mein baant-ta hai?**
- A) 4-bit code, 9 regions
- B) 6-bit code, 27 regions
- C) 8-bit code, 64 regions
- D) 3-bit code, 8 regions

> **✅ Sahi Option:** **B) 6-bit code, 27 regions**
> - **Kyun sahi hai:** 3D view volume ki 6 clipping planes (Left, Right, Bottom, Top, Near, Far) hoti hain, isliye **6 bits** use hoti hain; aur har axis 3 hisson mein bat-ta hai ($3 \times 3 \times 3 = \mathbf{27}$ regions)!
> - **Baaki galat kyun hain:**
>   - *A* 2D Cohen-Sutherland ke liye hota hai ($3 \times 3 = 9$ regions).
>   - *C* aur *D* galat counts hain.
> - **💡 Practice Hint:** Agar `code1 = 100001` aur `code2 = 000001` ho, toh `code1 & code2 = 000001 != 0` $\rightarrow$ **Trivial Reject**!

**Q2. Perspective projection mein clipping ko "Perspective Divide (`x/w, y/w, z/w`)" karne se PEHLE Homogeneous Coordinates mein kyun kiya jaata hai?**
- A) Taaki colors bright ho jayein
- B) Taaki camera ke peeche ya `w = 0` wale points se division-by-zero aur ulte/galat projection ki problem na aaye
- C) Taaki 6-bit code 4-bit ban jaye
- D) Taaki wireframe solid ban jaye

> **✅ Sahi Option:** **B) Taaki camera ke peeche ya `w = 0` wale points se division-by-zero aur ulte/galat projection ki problem na aaye**
> - **Kyun sahi hai:** Camera ke peeche wale points ka $w$ zero ya negative ho sakta hai; divide karne se pehle `-w <= x,y,z <= w` par clip karne se woh safely kat jaate hain!
> - **Baaki galat kyun hain:** *A, C, D* perspective divide ke reason nahi hain.
> - **💡 Practice Hint:** 3D Clipping mein **Liang-Barsky** Cohen-Sutherland se fast mana jaata hai kyunki woh parametric $u \in [0, 1]$ par ek hi baar bounds nikalta hai!

**Q3. 3D Liang-Barsky line clipping mein agar entering parameter $u_1 > u_2$ (exiting parameter) aa jaye, toh iska kya matlab hai?**
- A) Poori line view volume ke andar hai
- B) Line poori tarah view volume ke bahar hai (Reject)
- C) Line sirf near plane ko kaat-ti hai
- D) Line curved ban jayegi

> **✅ Sahi Option:** **B) Line poori tarah view volume ke bahar hai (Reject)**
> - **Kyun sahi hai:** Valid clipped segment $[u_1, u_2]$ tabhi exist karta hai jab $u_1 \le u_2$ ho; agar $u_1 > u_2$ ho toh koi common overlapping hissa view volume mein nahi hai!
> - **Baaki galat kyun hain:** *A* tab hota jab $u_1 = 0$ aur $u_2 = 1$; *C* aur *D* galat hain.
> - **💡 Practice Hint:** Yaad rakho: `u1 = max(0, entering u's)`, `u2 = min(1, exiting u's)`. Valid segment tabhi jab `u1 <= u2`!

---

> **🎉 Unit IV Complete!** Ab hamare paas 3D transformations, projections (Orthogonal, Oblique, Perspective), aur 3D clipping sab kuch aa gaya!
>
> **➡️ Agle Unit Ki Ore (Unit V):** Socho ek 3D room mein table ke peeche ek chair rakhi hai. Abhi tak agar hum dono ko draw karein, toh ho sakta hai chair table ke upar draw ho jaye (galat dikhe)! Iske alawa abhi objects sirf flat lines/shapes hain—unme **asli roshni (Lighting)** aur **chamak-dhamak (Shading)** nahi hai! Chalo dekhte hain ki computer **chhupe hue surfaces ko kaise hatata hai (Hidden Surface Removal)** aur **Lights & Shading kaise lagata hai**: [Unit V — Part 1: Visible-Surface Detection Algorithms](../Unit-05-Visibility-and-Shading/01-Visible-Surface-Detection.md).
