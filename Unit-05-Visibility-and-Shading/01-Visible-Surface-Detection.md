# 👁️ Unit V — Part 1: Visible-Surface Detection (Hidden Surface Removal)

> **Pichle Topic Se Connection:** Pichli unit mein humne 3D objects ko 2D screen par project aur clip kiya. Par ek problem abhi bhi baaki hai! Agar ek 3D house ya cube aapke samne rakha hai, toh uske **peeche ki deewar** aapko nahi dikhni chahiye—kyunki aage wali deewar use chhupa leti hai! Agar computer sabhi faces draw kar de toh scene transparent ya ulta-pulta dikhega. Isiliye humein chahiye **Visible-Surface Detection (Hidden Surface Removal) Algorithms**!

---

## Topic 1: Classification of Visible-Surface Detection Algorithms

### 🎯 Aasaan Definition
Ye decide karne ke algorithms ki 3D scene mein camera ko **kaunse surfaces dikhenge** aur **kaunse doosre objects ke peeche chhup jayenge**, **Visible-Surface Detection** kehlaate hain.

### 📖 Step-by-Step Explanation (2 Main Categories)
1. **Object-Space Methods:**
   - Comparison **3D World/Object coordinates** mein hota hai (objects aur polygons ko aapas mein compare karte hain ki kaun kiske aage hai).
   - **Accuracy:** Exact / High precision (screen resolution pe depend nahi karta).
   - **Best for:** Wireframe / Line drawings, ya jab surfaces kam hon.
   - *Example:* **Back-Face Detection**.

2. **Image-Space Methods:**
   - Comparison **Screen ke har pixel** par hota hai (har pixel par dekhte hain ki wahan sabse paas kaunsa surface aa raha hai).
   - **Accuracy:** Screen resolution tak limited.
   - **Best for:** Complex shaded 3D games aur GPUs (Bahut fast aur simple!).
   - *Examples:* **Depth-Buffer (Z-Buffer)**, **Scan-Line Method**, **Area-Subdivision (Warnock's)**.

*(Note: Kuch algorithms jaise Depth-Sorting / Painter's Algorithm dono ka mix use karte hain.)*

### 🖼️ ASCII / Text Diagram: Classification Tree
```text
               [ Visible-Surface Detection ]
                 /                       \
   [Object-Space (3D Math)]        [Image-Space (Pixel-by-Pixel)]
             |                        /          |            \
    Back-Face Detection          Z-Buffer    Scan-Line    Area-Subdivision
                                                            (Warnock)
```

---

## Topic 2: Back-Face Detection (Object-Space Method)

### 🎯 Aasaan Definition
Ek band (closed) 3D solid object (jaise cube ya football) ke lagbhag **aadhe faces** hamesha **peeche ki taraf (camera se ulta)** muh kiye hote hain! **Back-Face Detection** bina Z-buffer ke un peeche wale faces ko turant hata deta hai!
*Real-life example:* Jab aap ek band box ke samne khade hote ho, toh box ke peeche wala hissa aapko kabhi nahi dikh sakta—toh use paint karne ki kya zaroorat!

### 📖 Step-by-Step Explanation (Math Logic)
- Maano ek polygon face ka outward **Surface Normal Vector** hai $\vec{N} = (A, B, C)$ aur camera se us face ki taraf (ya face se eye ki taraf) **View Vector** hai $\vec{V}$.
- Agar **$\vec{V}_{eye\_to\_face} \cdot \vec{N} > 0$** (yaani normal aur viewing direction ek hi taraf ja rahi hain — angle $< 90^\circ$), toh face **camera se door** dekh raha hai $\rightarrow$ **Back Face (Hidden — Discard karo!)**.
- *(Dhyan do: Agar $\vec{V}$ ko **face-to-eye** direction mein define karein, toh $\vec{V} \cdot \vec{N} < 0$ back face hoga! Seedha rule: Agar outward normal $\vec{N}$ ka dot product eye ki taraf wale vector se negative ho, yaani $\cos\theta < 0$, toh woh peeche dekh raha hai!)*
- **Plane Equation Form:** Agar eye point $(x_e, y_e, z_e)$ ke liye $Ax_e + By_e + Cz_e + D < 0$ ho (point plane ke andar/peeche ho), toh woh **Back Face** hai!
- **Sabse Badi Kami:** Ye sirf ek **single convex solid** par 100% kaam karta hai! Agar ek cube ke aage doosra cube rakha ho (overlapping objects) ya **concave** object ho, toh ye akela kaafi nahi hai—aage Z-buffer lagana padta hai! (Par ye 50% polygons pehle hi hata kar speed double kar deta hai!).

### 🖼️ ASCII / Text Diagram: Back-Face vs Front-Face Normals
```text
           [Eye / Camera]  ---View Direction (V_view)--->
                                     |
       Front Face:  N <-- [ Polygon ]|  (N aur V_view opposite => FRONT FACE, Visible!)
       Back Face:         [ Polygon ] --> N  (N aur V_view same dir => BACK FACE, Hidden!)
```

### 📝 Exam-Style MCQs (Topic 1 & 2)

**Q1. Agar ek closed convex cube ko Back-Face Detection se test kiya jaye, toh kitne percent faces aam taur par pehle hi stage par reject ho jaate hain?**
- A) 10%
- B) Lagbhag 50%
- C) 100%
- D) 0%

> **✅ Sahi Option:** **B) Lagbhag 50%**
> - **Kyun sahi hai:** Kisi bhi closed convex 3D object ke aadhe faces camera ki taraf aur aadhe faces camera se peeche ki taraf hote hain, isliye ~50% faces turant discard ho jaate hain.
> - **Baaki galat kyun hain:** *A* bahut kam hai, *C* mein kuch dikhega hi nahi, *D* mein kuch reject nahi hoga.
> - **💡 Practice Hint:** Back-face detection **Object-Space** method hai; par overlapping objects ke liye humein Z-Buffer chahiye hota hai!

**Q2. Inme se kaunsa algorithm "Object-Space" method ki category mein aata hai?**
- A) Z-Buffer (Depth Buffer)
- B) Scan-Line Method
- C) Back-Face Detection
- D) Warnock's Area-Subdivision

> **✅ Sahi Option:** **C) Back-Face Detection**
> - **Kyun sahi hai:** Back-face detection har polygon ke 3D normal aur plane equation par kaam karta hai, pixel resolution par nahi.
> - **Baaki galat kyun hain:** *A, B, D* teeno screen pixels/areas par kaam karne wale **Image-Space** methods hain!
> - **💡 Practice Hint:** Trick: `Z-Buffer, Scan-Line, Warnock = Image Space (Z-S-W)`.

---

## Topic 3: Depth-Buffer (Z-Buffer) Method (Sabse Popular!)

### 🎯 Aasaan Definition
**Z-Buffer (Depth Buffer)** ek Image-Space algorithm hai jo har pixel `(x, y)` par sirf **sabse paas (smallest depth $z$)** wale object ka color **Frame Buffer** mein aur uski depth **Z-Buffer** mein save rakhta hai!
*Real-life example:* Jaise ek photo mein agar do log ek ke peeche ek khade hon, toh camera sirf **sabse aage wale insaan** ko hi capture karega!

### 📖 Step-by-Step Explanation
Isme **2 Buffers (2D Arrays)** use hote hain (screen resolution ke barabar):
1. **Frame Buffer `color[x][y]`:** Sabhi pixels ko **Background Color** se initialize karo.
2. **Depth Buffer `depth[x][y]`:** Sabhi pixels ko **Maximum Depth ($\infty$ ya $1.0$)** se initialize karo (assume viewing along $+Z$ or distance from camera; *Note: Hearn & Baker convention mein agar camera $-Z$ pe dekh raha hai toh $z_{max} = 0$ aur background $z = -\infty$ ya $0.0$ lete hain, jahan **bada $z$** camera ke zyada paas hota hai; jabki OpenGL NDC mein `[0, 1]` ya `[-1, +1]` mein **chhota $z$** paas hota hai! Exam mein simple rule yaad rakho: jo **camera ke zyada paas (closer)** ho woh jeet-ta hai!*).
3. **Har Polygon ke har pixel `(x, y)` ke liye:**
   - Uski depth `z` nikalo (incrementally: $z' = z - A/C$!).
   - Compare karo: **Kya naya `z` current `depth[x][y]` se camera ke zyada paas hai?**
   - Agar **HAAN:**
     - `depth[x][y] = z;` (Nayi depth save!)
     - `color[x][y] = polygon_color;` (Naya rang save!)
   - Agar **NAHI:** Ignore karo (woh peeche chhupa hua hai!).

**Fayde & Nuksan:**
- **Fayde:**
  1. Polygons ko **kisi bhi order** mein draw karo, result hamesha sahi aayega (sorting ki zaroorat nahi!).
  2. Intersecting (ek doosre ko kaatne wale) polygons ko bhi bilkul sahi handle karta hai!
  3. Hardware (GPU) mein banana bahut aasaan hai (aaj har GPU mein yahi chalta hai!).
- **Nuksan:**
  1. **Extra Memory** lagti hai (`depth` buffer store karne ke liye).
  2. **Transparent objects** mein dikkat aati hai (unhe sort karna padta hai).

### 🖼️ ASCII / Text Diagram: Z-Buffer Working at Pixel `(x, y)`
```text
  Polygon A (Red,  depth = 5.0) --> Closer!  |  Z-Buffer[x,y]: Inf -> 5.0 -> 3.0 (Final!)
  Polygon B (Blue, depth = 8.0) --> Farther! |  FrameBuf[x,y]: Bg  -> Red -> Green (Final!)
  Polygon C (Green,depth = 3.0) --> Closest! |  (Draw order kuch bhi ho, Green jeetega!)
```

### 📝 Exam-Style MCQs (Topic 3)

**Q1. Depth-Buffer (Z-Buffer) algorithm ki sabse badi khaasiyat kya hai?**
- A) Polygons ko depth ke hisaab se pehle sort karna zaroori hai
- B) Polygons ko kisi bhi random order mein process kiya ja sakta hai, aur intersecting surfaces bhi sahi dikhte hain
- C) Isme koi extra memory (buffer) nahi lagti
- D) Ye sirf 2D shapes ke liye kaam karta hai

> **✅ Sahi Option:** **B) Polygons ko kisi bhi random order mein process kiya ja sakta hai, aur intersecting surfaces bhi sahi dikhte hain**
> - **Kyun sahi hai:** Har pixel par current sabse paas wali depth save rehti hai, toh chahe aage wala polygon pehle aaye ya baad mein, hamesha closest pixel hi screen par dikhega.
> - **Baaki galat kyun hain:**
>   - *A* Painter's (Depth-sorting) algorithm mein zaroori hota hai, Z-buffer mein nahi!
>   - *C* galat kyunki Z-buffer ko ek poori depth array ki extra memory chahiye hoti hai.
>   - *D* galat (ye 3D visibility ke liye hai).
> - **💡 Practice Hint:** Agar ek screen $1000 \times 1000$ ki hai aur depth 24-bit (3 bytes) hai, toh Z-Buffer ko kitni memory chahiye? $1000 \times 1000 \times 3 \text{ bytes} \approx 3 \text{ MB}$!

---

## Topic 4: Scan-Line Method & Area-Subdivision (Warnock's) Method

### 🎯 Aasaan Definition
- **Scan-Line Method:** Z-buffer ki tarah poori screen ke liye memory waste kiye bina, **ek baar mein sirf EK horizontal scan line** ke saare overlapping polygons ko check karke pixels color karta hai!
- **Area-Subdivision (Warnock's Algorithm):** Screen ko **4 barabar chhote squares (Quadrants)** mein baant-ta jaata hai ("Divide and Conquer") jab tak har chhote square ke andar scene itna simple na ho jaye ki ek nazar mein draw ho sake!
*Real-life example:*
- **Scan-Line:** Ek patli scale (ruler) ko upar se neeche sarkaate hue ek-ek line par dekhna ki abhi kaunsa page upar hai.
- **Warnock (Area-Subdivision):** Kisi bade jigsaw puzzle ya map ko 4 hisson mein baantna—jis hisse mein sirf neela aasman hai usko ek click mein neela bhar do, aur jahan bheed/complexity hai sirf us box ko aur 4 chhote tukdon mein baanto!

### 📖 Step-by-Step Explanation

#### 1. Scan-Line Method (Multi-Polygon Extension of Scan-Line Fill)
- Isme **2 Tables** aur **Flag Bits** hoti hain:
  - **Edge Table (ET) / Active Edge Table (AET):** Saare polygons ki edges rakhti hai.
  - **Polygon Table (PT):** Har polygon ka plane equation ($A, B, C, D$), color, aur ek **IN/OUT Flag** (`0` = bahar, `1` = andar) rakhti hai!
- **Kaam kaise karta hai?**
  - Jaise hi scan line kisi polygon ki left edge cross karti hai, uska Flag `ON (1)` ho jaata hai.
  - Agar **ek hi polygon** ka flag ON hai $\rightarrow$ seedha uska color fill kar do!
  - Agar **2 ya zyada polygons** ka flag ON hai (overlap!) $\rightarrow$ sirf unki depth `z` compare karo aur sabse paas wale ka color fill karo (jab tak agli edge na aaye!).
- **Fayda:** Poori screen ka Z-buffer nahi chahiye (sirf 1 scan line ka kaam!).

#### 2. Area-Subdivision Method (Warnock's Algorithm)
Har rectangular area (window) ke liye polygon aur area ke beech **4 relations** check hote hain:
1. **Surrounding Polygon:** Polygon poore area ko poori tarah dhak (cover) raha hai.
2. **Overlapping (Intersecting) Polygon:** Polygon area ke border ko kaat raha hai (aadha andar, aadha bahar).
3. **Inside (Contained) Polygon:** Poora polygon area ke andar hai.
4. **Outside (Disjoint) Polygon:** Polygon area ke bilkul bahar hai.

**Kab rukna hai (4 Base Cases — Seedha Fill Karo, Divide Mat Karo!):**
- **Case 1:** Sabhi polygons **Outside** hain $\rightarrow$ Area ko **Background color** se bhar do!
- **Case 2:** Sirf **1 Inside** ya **1 Overlapping** polygon hai $\rightarrow$ Background bharo aur us ek polygon ko draw kar do!
- **Case 3:** Ek **Surrounding** polygon hai jo baaki sabhi polygons se **aage (closest)** hai $\rightarrow$ Poore area ko us **Surrounding polygon ke color** se bhar do!
- **Case 4:** Area chhota hote-hote **1 single pixel** ke barabar ho gaya hai $\rightarrow$ Us pixel par sabse paas wale polygon ka color bhar do!
- *(Agar inme se koi case nahi mila, toh area ko **4 quadrants** mein divide karo aur repeat karo!)*

### 🖼️ ASCII / Text Diagram: Warnock's 4 Polygon Relationships & Quadtree Split
```text
   +---------+    +---------+    +---------+    +---------+
   | ####### |    |   +--+  |    |   +-----+----+         |
   | ####### |    |   |##|  |    |   |#####|    |         |  [Outside]
   +---------+    +---------+    +---------+    +---------+  (Bahar)
   Surrounding     Inside        Overlapping      Outside
   (Poora cover)  (Andar)       (Border cut)

   Divide & Conquer:
   +--------+--------+
   |  Done  | Split! |  <-- Jahan simple hai wahan Done;
   |  (Bg)  | +--+--+|      Jahan complex hai wahan 4 quadrants!
   +--------+--------+
```

### 💡 Shortcuts, Memory Tricks & "Confusing Points"
- **🔥 Scan-Line vs Z-Buffer:**
  - **Z-Buffer:** Har pixel par kaam karta hai, **zyada memory** leta hai, par **sabse simple aur GPU-friendly** hai.
  - **Scan-Line:** Ek baar mein ek row par kaam karta hai, **kam memory** leta hai, **Flag bits + Active Edge List** use karta hai, par **overlapping polygons par depth check** karta hai.
- **Warnock's Data Structure:** Area ko 4-4 hisson mein baantna ek **Quadtree** banata hai!

### 📝 Exam-Style MCQs (Topic 4)

**Q1. Warnock's Area-Subdivision algorithm mein agar ek rectangular area ke andar ek "Surrounding Polygon" maujood hai aur koi doosra polygon usse aage nahi hai, toh algorithm kya karega?**
- A) Area ko aur 4 quadrants mein divide karega
- B) Poore area ko background color se bhar dega
- C) Poore area ko bina aur divide kiye us Surrounding Polygon ke color se bhar dega
- D) Back-face culling start kar dega

> **✅ Sahi Option:** **C) Poore area ko bina aur divide kiye us Surrounding Polygon ke color se bhar dega**
> - **Kyun sahi hai:** Agar ek polygon poore box ko dhak raha hai aur sabse aage hai, toh peeche kuch bhi nahi dikh sakta—toh divide karne ki zaroorat hi nahi!
> - **Baaki galat kyun hain:** *A* unnecessary work hoga; *B* tab hota jab sab polygons Outside hon; *D* alag algorithm hai.
> - **💡 Practice Hint:** Warnock's ke 4 polygon types yaad rakho: **S-O-I-O** (*Surrounding, Overlapping, Inside, Outside*).

**Q2. Scan-Line hidden surface removal algorithm mein ye track karne ke liye ki scan line abhi kis-kis polygon ke andar hai, Polygon Table mein kya use hota hai?**
- A) Z-Buffer array
- B) IN / OUT Flag bits (boolean flags)
- C) Quadtree pointers
- D) Bernstein polynomials

> **✅ Sahi Option:** **B) IN / OUT Flag bits (boolean flags)**
> - **Kyun sahi hai:** Har polygon ke liye ek ON/OFF (IN/OUT) flag hota hai jo edge cross karne par toggle hota hai, batane ke liye ki current span par kaunse polygons active hain.
> - **Baaki galat kyun hain:** *A* Z-buffer mein hota hai; *C* Warnock's mein; *D* Bezier curves (Unit VI) mein!
> - **💡 Practice Hint:** Scan-line method **Image-space coherence** (aaju-baaju ke pixels ek hi surface par hote hain) ka fayda uthata hai!

---

> **➡️ Agle Topic Ki Ore:** Chhupe hue faces toh hata diye, par abhi hamare objects bilkul flat plastic ke khilonon jaise lag rahe hain! Unhe asli 3D look dene ke liye humein scene mein **Light Sources (Suraj, Bulb, Torch)** lagane honge, calculate karna hoga ki **surface par kitni roshni aur chamak padegi (Illumination Models)**, aur phir poore polygons par **smooth shading (Flat, Gouraud, Phong)** karni hogi! Chalo chalte hain [02-Lighting-Illumination-and-Shading.md](./02-Lighting-Illumination-and-Shading.md).
