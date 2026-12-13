# 🧱 Unit VI — Part 1: Texture Mapping & Recursive Ray Tracing

> **Pichle Topic Se Connection:** Unit V mein humne objects par light aur smooth shading laga di. Par agar ek cube ko **eent ki deewar (brick wall)** ya ek sphere ko **Prithvi (Earth globe)** dikhana ho, toh kya hum lakho chhote polygons banayenge har eent ke liye? Nahi! Hum ek 2D photo (wallpaper) us 3D shape par chipka denge (**Texture Mapping**)! Aur agar humein sheeshe (mirror) aur kaanch ke andar **asli reflections, refractions aur sharp shadows** chahiye, toh hum chalayenge **Recursive Ray Tracing**!

---

## Topic 1: Texture Mapping

### 🎯 Aasaan Definition
**Texture Mapping** ka matlab hai kisi 2D image/pattern (jaise wood, brick, grass, world map) ko kisi 3D object ki surface par **wallpaper ya gift-wrap ki tarah chipkana**, taaki bina extra polygons banaye object super-detailed dikhe!
*Real-life example:* Ek plain white styrofoam ball par duniya ke nakhshe ka sticker chipka kar use **Globe** bana dena!

### 📖 Step-by-Step Explanation
1. **Texture Space & Texels:**
   - 2D Texture image ke coordinates ko **`(u, v)`** ya **`(s, t)`** kehte hain, jo hamesha normalized range **`[0, 1]`** mein hote hain!
   - Texture image ke har pixel ko **Texel (Texture Element)** kehte hain.
2. **Mapping Pipeline (2-Step Process):**
   - **Parameterization (`Object Space -> Texture Space`):** 3D vertex `(x, y, z)` ko 2D texture coordinate `(u, v)` assign karna (jaise `glTexCoord2f(u, v)`).
   - **Sampling (`Texture Space -> Screen Pixel`):** Jab polygon screen par rasterize hota hai, har pixel ke `(u, v)` par texture image se color utha kar laga dete hain!
3. **Common Problems & Solutions:**
   - **Magnification (Texture chhota, object bada):** Ek texel kayi screen pixels par fail jaata hai (blocky dikhta hai) $\rightarrow$ **Bilinear Interpolation** se smooth karte hain.
   - **Minification (Object bahut door/chhota, texture bada):** Shimmering / Moiré aliasing artifacts aate hain $\rightarrow$ **Mipmapping** use hoti hai (pehle se texture ke chhote-chhote half-size copies $64\times64, 32\times32, 16\times16\dots$ bana kar rakhna!).
4. **Special Types of Mapping (Exam mein aate hain!):**
   - **Bump Mapping:** Texture ke zariye **Surface Normals** ko thoda hilakar surface ko bina geometry badle **khurdura (bumpy — jaise santre ka chhilka ya pathar)** dikhana!
   - **Environment / Reflection Mapping:** Aas-paas ke poore scene ki photo ko shiny object (jaise chrome car) par reflect hote hue dikhana.
   - **Procedural Texture:** Photo store karne ke bajaye math function (noise/sin) se marble ya wood grain generate karna.

### 🖼️ ASCII / Text Diagram: UV Texture Mapping
```text
   2D TEXTURE (u,v)                    3D POLYGON (x,y,z)           SCREEN
  (0,1)-------(1,1)                     v3-------v4
   |  BRICK    |     --UV Mapping-->    /  BRICK  /    --Render--> [Brick Wall!]
  (0,0)-------(1,0)                   v1-------v2
```

### 📝 Exam-Style MCQs (Topic 1)

**Q1. Texture mapping mein texture aliasing (door ke objects par jhilmil/shimmering) rokne ke liye texture ke pre-filtered chhote versions store karne ki technique ko kya kehte hain?**
- A) Bump Mapping
- B) Mipmapping
- C) Back-face Culling
- D) Z-Buffering

> **✅ Sahi Option:** **B) Mipmapping**
> - **Kyun sahi hai:** *Mipmap* (Latin *multum in parvo* = "much in a small space") texture ke pre-computed downsampled copies (`1/2, 1/4, 1/8...` size) rakhta hai taaki door ke chhote objects par sahi resolution ka texture turant lag sake.
> - **Baaki galat kyun hain:**
>   - *A (Bump Mapping)* normals ko modify karke khurdura surface feel deta hai, minification aliasing nahi rokta.
>   - *C* aur *D* hidden surface removal algorithms hain.
> - **💡 Practice Hint:** Texture image ke ek element ko **Texel** kehte hain, aur normalized texture coordinates ko **`(u, v)`** ya **`(s, t)`** kehte hain (range `0` to `1`).

**Q2. Kaunsi technique 3D object ki asli geometry (vertices) badle bina uske surface normals ko hila kar khurdura (bumpy) 3D look deti hai?**
- A) Mipmapping
- B) Bump Mapping
- C) Flat Shading
- D) Gouraud Shading

> **✅ Sahi Option:** **B) Bump Mapping**
> - **Kyun sahi hai:** Bump map ek height/normal map se har pixel ka normal $\vec{N}$ thoda perturb (tedha) kar deta hai, jisse lighting mein dents aur bumps dikhne lagte hain jabki polygon bilkul flat hi rehta hai!
> - **Baaki galat kyun hain:** *A* texture scaling ke liye hai; *C* aur *D* polygon shading methods hain.
> - **💡 Practice Hint:** Remember: Bump mapping surface ke **silhouettes (kinare)** ko bumpy nahi banati kyunki asli geometry flat hi hoti hai!

---

## Topic 2: Ray Tracing (Recursive Ray Tracer)

### 🎯 Aasaan Definition
**Ray Tracing** ek ultra-realistic rendering technique hai jo **hamari aankh (Eye/Camera) se har pixel ke through ek ulta light ray (Primary Ray) chhodti hai**, dekhti hai ki woh kis object se takraati hai, aur phir wahan se **Shadow, Reflection, aur Refraction (transparency)** ke liye **recursively nayi rays** bhej kar exact pixel color nikalti hai!
*Real-life example:* Asli duniya mein Suraj se roshni object par gir kar hamari aankh mein aati hai—par laakhon rays bekaar idhar-udhar jaati hain! Computer ulta karta hai: sirf **wahi ray trace karta hai jo aankh ke pixel mein aayi hai** (Backward Ray Tracing)!

### 📖 Step-by-Step Explanation (Recursive Whitted Ray Tracer)
Har screen pixel ke liye:
1. **Primary (Eye / Viewing) Ray:**
   - Camera (COP) se pixel ke beech se scene mein ek ray bhejo.
   - Sabse pehle takraane wale closest object intersection point $P$ ko dhundho (ye automatically Hidden Surface Removal bhi kar deta hai!).
2. **Ab point $P$ se 3 tarah ki Secondary Rays nikalti hain:**
   - **Shadow Ray (Feelers):** $P$ se seedha har Light Source ki taraf ray bhejo. Agar raaste mein koi doosra object aa gaya, toh point $P$ **Shadow (chhaya)** mein hai!
   - **Reflected Ray:** Agar surface shiny/mirror hai, toh reflection direction $\vec{R}$ mein **recursively** ek aur ray bhejo aur dekho mirror mein kya dikh raha hai!
   - **Refracted (Transmitted) Ray:** Agar surface transparent (kaanch / paani) hai, toh **Snell's Law** se angle mod kar object ke **aar-paar** ek ray bhejo!
3. **Ray Tree & Stopping Condition (Recursion Kab Rukegi?):**
   - Har takkar par ray 2-3 nayi rays mein split hokar ek **Ray Tree** banati hai.
   - Recursion tab rukti hai jab:
     1. Ray kisi light/background mein chali jaye (kuch hit na kare), YA
     2. Maximum recursion depth (`max_depth`, e.g. 5 bounces) poori ho jaye, YA
     3. Contribution weight bahut kam ho jaye!
4. **Total Color at $P$:**
   $$I = I_{local\_phong} + k_r \cdot I_{reflected} + k_t \cdot I_{transmitted}$$

### 🖼️ ASCII / Text Diagram: Recursive Ray Tracing & Ray Tree
```text
                         [Light Source]
                          ^
                   (Shadow Ray)
                        /
[Eye] --Primary Ray--> (P1) --Reflected Ray--> (P2 Mirror) --> ...
                        \
                  (Refracted Ray)
                          v
                      (P3 Glass) --> ...
```

### 💡 Shortcuts, Memory Tricks & "Confusing Points"
- **🔥 Ray Tracing vs Z-Buffer/Rasterization:**
  - **Z-Buffer / Phong Shading:** Sirf **Local Illumination** karta hai (ek object doosre object par mirror reflection ya glass bending nahi dikha sakta easily). Bahut Fast (Real-time Games)!
  - **Recursive Ray Tracing:** **Global Illumination** effects deta hai (Accurate Mirrors, Glass Refraction, Crisp Shadows, Hidden surface removal sab ek saath!). Bahut **Slow** (Movies/CGI mein zyada use, ya modern RTX GPUs mein).
- **3 Secondary Rays Yaad Rakhne Ki Trick (`S-R-T`):** **S**hadow, **R**eflected, **T**ransmitted (Refracted)!

### 📝 Exam-Style MCQs (Topic 2)

**Q1. Standard Computer Graphics mein Ray Tracing "Backward" (Eye se Scene ki taraf) kyun ki jaati hai, Light Source se Eye ki taraf kyun nahi?**
- A) Kyunki light rays peeche jaati hain
- B) Kyunki light source se nikalne wali zyadaatar rays kabhi camera/eye tak pahunchti hi nahi, jisse calculation waste hoti hai
- C) Kyunki backward ray tracing mein shadows nahi banti
- D) Kyunki Snell's law sirf backward kaam karta hai

> **✅ Sahi Option:** **B) Kyunki light source se nikalne wali zyadaatar rays kabhi camera/eye tak pahunchti hi nahi, jisse calculation waste hoti hai**
> - **Kyun sahi hai:** Ek bulb se karodon rays nikalti hain par unme se kuch hi pixels tak aati hain; isliye Eye se har pixel par ray chhodna hazaaron guna efficient hai!
> - **Baaki galat kyun hain:** *A* physically galat hai; *C* galat (shadow rays se crisp shadows banti hain); *D* galat hai.
> - **💡 Practice Hint:** Eye se pixel ke through chhodi gayi pehli ray ko **Primary Ray** kehte hain!

**Q2. Recursive Ray Tracing mein jab ek ray kisi point $P$ par hit hoti hai, toh wahan se nikalne wali 3 secondary rays kaunsi hoti hain?**
- A) Primary, Secondary, Tertiary
- B) Shadow ray, Reflected ray, aur Transmitted (Refracted) ray
- C) DDA ray, Bresenham ray, aur Mid-point ray
- D) Ambient, Diffuse, aur Gouraud ray

> **✅ Sahi Option:** **B) Shadow ray, Reflected ray, aur Transmitted (Refracted) ray**
> - **Kyun sahi hai:** Shadow ray check karti hai ki light pahunch rahi hai ya nahi; Reflected ray mirror bounces ke liye aur Transmitted ray glass/water refraction ke liye recursively trace hoti hain.
> - **Baaki galat kyun hain:** *A, C, D* ray tracing ki secondary ray types nahi hain.
> - **💡 Practice Hint:** Recursion ko infinite hone se rokne ke liye **Max Recursion Depth** (ya minimum intensity threshold) set ki jaati hai!

---

> **➡️ Agle Topic Ki Ore:** Ab chalte hain syllabus ke bilkul **last aur super-important topic** par: **Curves aur Surfaces**! Socho ek smooth sports car ka design ya cartoon character ka chehra—kya unhe sirf straight lines se banana accha lagega? Nahi! Unhe smooth **Splines, Bezier Curves, aur B-Spline Curves** se banate hain! Chalo padhte hain [02-Splines-Bezier-and-B-Splines.md](./02-Splines-Bezier-and-B-Splines.md)!
