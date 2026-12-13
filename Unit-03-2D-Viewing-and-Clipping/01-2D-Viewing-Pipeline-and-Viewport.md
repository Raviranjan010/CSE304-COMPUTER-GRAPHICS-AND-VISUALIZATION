# 🪟 Unit III — Part 1: 2D Viewing Pipeline, Clipping Window & Viewport Transformation

> **Pichle Topic Se Connection:** Unit II mein humne 2D objects banaye aur unhe Transform (rotate, scale, move) kiya. Par socho, ek open-world game (jaise GTA) ka map bahut bada hota hai—par tumhare laptop ki screen toh chhoti si hai! Hum poori duniya mein se **kitna hissa** dekhna chahte hain aur use **screen ke kis dabbe mein** dikhana chahte hain, ye kaam karta hai **2D Viewing Pipeline**!

---

## Topic 1: 2D Viewing Pipeline & Clipping Window

### 🎯 Aasaan Definition
- **2D Viewing Pipeline:** Ek step-by-step rasta jo ek 2D scene ko **Modeling Coordinates (object ka apna ghar)** se lekar **Device Coordinates (asli monitor screen)** tak pahunchata hai.
- **Clipping Window (World Window):** World coordinates mein woh rectangular area jo hum **dekhna chahte hain** (*"Kya dikhana hai?"*).
- **Viewport:** Screen (display device) par woh rectangular area jahan woh scene **dikhaya jayega** (*"Kahan dikhana hai?"*).
*Real-life example:*
- Bahar ka poora pahad aur jungle **World** hai.
- Tumhare camera ka viewfinder jo scene ka ek hissa select karta hai, woh **Clipping Window** hai.
- Tumhare mobile phone ki screen par photo jis box mein dikhti hai, woh **Viewport** hai!

### 📖 Step-by-Step Explanation (5 Stages of 2D Viewing Pipeline)
1. **Modeling Coordinates (MC) $\rightarrow$ World Coordinates (WC):**
   - Har object (car, tree, house) apni local coordinates (MC) mein banta hai, aur phir 2D transformations se poori scene duniya (**WC**) mein apni-apni jagah rakh diya jaata hai.
2. **World Coordinates (WC) $\rightarrow$ Viewing Coordinates (VC):**
   - Camera / Viewing window ka apna frame set hota hai (agar window tedhi/rotated ho toh scene ko uske hisaab se align karte hain).
3. **Viewing Coordinates (VC) $\rightarrow$ Normalized Viewing Coordinates (NVC):**
   - Viewing window ko ek standard fixed size (jaise `[0, 1]` ya `[-1, +1]`) mein badal diya jaata hai taaki hardware (mobile, TV, monitor) se koi farak na pade!
   - *(Yahin par Window ke bahar ki cheezein **Clip** (kaat) di jaati hain!)*
4. **Normalized Viewing Coordinates (NVC) $\rightarrow$ Device Coordinates (DC):**
   - Ab us normalized `[0, 1]` box ko asli screen ke pixel box (**Viewport**) mein map karke display kar dete hain!

### 🖼️ ASCII / Text Diagram: 2D Viewing Pipeline
```text
[MC] --(Modeling Transform)--> [WC] --(Viewing Transform)--> [VC]
                                                               |
[DC (Screen)] <--(Viewport Map)-- [NVC (0..1 & Clip)] <--------+
```

---

## Topic 2: Normalization & Window-to-Viewport Transformation

### 🎯 Aasaan Definition
**Window-to-Viewport Transformation** ek simple proportion (unitary method / ratio) formula hai jo World Window ke kisi point $(x_w, y_w)$ ko Screen Viewport ke exact pixel $(x_v, y_v)$ par map karta hai.
*Real-life example:* Agar 100 marks ke exam mein tumhare 50 marks aaye (beech mein), toh 10-point scale par kitne honge? Bilkul beech mein = 5! Bas yahi proportion Window-to-Viewport karta hai!

### 📖 Step-by-Step Explanation (Formula & Numerical!)
Maano:
- **World Window:** $(x_{wmin}, y_{wmin})$ se $(x_{wmax}, y_{wmax})$
- **Viewport:** $(x_{vmin}, y_{vmin})$ se $(x_{vmax}, y_{vmax})$

Dono boxes mein relative position barabar honi chahiye:
$$\frac{x_v - x_{vmin}}{x_{vmax} - x_{vmin}} = \frac{x_w - x_{wmin}}{x_{wmax} - x_{wmin}}$$

Isse $x_v$ aur $y_v$ ka **Direct Exam Formula** milta hai:
$$x_v = x_{vmin} + (x_w - x_{wmin}) \cdot s_x, \quad \text{jahan } s_x = \frac{x_{vmax} - x_{vmin}}{x_{wmax} - x_{wmin}}$$
$$y_v = y_{vmin} + (y_w - y_{wmin}) \cdot s_y, \quad \text{jahan } s_y = \frac{y_{vmax} - y_{vmin}}{y_{wmax} - y_{wmin}}$$

**Chhota Numerical Example:**
- World Window: $x_w \in [10, 50], y_w \in [20, 60]$
- Viewport: $x_v \in [100, 300], y_v \in [100, 200]$
- Point $P(30, 40)$ ko viewport par map karo!
  - $s_x = \frac{300 - 100}{50 - 10} = \frac{200}{40} = 5$
  - $s_y = \frac{200 - 100}{60 - 20} = \frac{100}{40} = 2.5$
  - $x_v = 100 + (30 - 10) \times 5 = 100 + 100 = \mathbf{200}$
  - $y_v = 100 + (40 - 20) \times 2.5 = 100 + 50 = \mathbf{150}$
  - Answer: Viewport par point **`(200, 150)`** par dikhega!

### 🖼️ ASCII / Text Diagram: Window-to-Viewport Mapping
```text
    WORLD WINDOW                           VIEWPORT (Screen)
  (xwmax,ywmax)                         (xvmax,yvmax)
    +---------+                           +---------------+
    |    *    |  --(Scale sx, sy & Shift)->|       *       |
    | (xw,yw) |                           |    (xv,yv)    |
    +---------+                           +---------------+
  (xwmin,ywmin)                         (xvmin,yvmin)
```

### 💡 Shortcuts, Memory Tricks & "Confusing Points"
- **🔥 Confusing Point (Window vs Viewport):**
  - **Window** decides **WHAT** is seen (World Coordinates mein hota hai).
  - **Viewport** decides **WHERE** it is displayed (Screen/Device Coordinates mein hota hai).
- **Zooming Effect:** Agar tum Viewport same rakho aur **Clipping Window ko chhota** kar do, toh object screen par **Zoom In (bada)** dikhega! Agar Window ko **bada** kar do, toh object **Zoom Out (chhota)** dikhega!
- **Aspect Ratio:** Agar $s_x = s_y$, toh image bina pichke/khinche (distortion-free) dikhegi.

### 📝 Exam-Style MCQs (Topic 1 & 2)

**Q1. Agar aapko screen par ek hi scene ko "Zoom In" karke dikhana ho (viewport ka size badle bina), toh Clipping Window ke saath kya karna hoga?**
- A) Clipping window ka size bada karna hoga
- B) Clipping window ka size chhota karna hoga
- C) Viewport ko delete karna hoga
- D) Normalization skip karni hogi

> **✅ Sahi Option:** **B) Clipping window ka size chhota karna hoga**
> - **Kyun sahi hai:** Jab chhoti si world window ko poore viewport par stretch karke dikhate hain, toh cheezein badi (Zoomed In) dikhti hain!
> - **Baaki galat kyun hain:**
>   - *A* karne se poora bada area chhote viewport mein dab jayega (**Zoom Out** hoga).
>   - *C* aur *D* viewing pipeline tod denge.
> - **💡 Practice Hint:** Yaad rakho: `Chhoti Window = Zoom In`, `Badi Window = Zoom Out`!

**Q2. 2D Viewing Pipeline ka sahi sequence (order) kaunsa hai?**
- A) DC $\rightarrow$ NVC $\rightarrow$ VC $\rightarrow$ WC $\rightarrow$ MC
- B) MC $\rightarrow$ WC $\rightarrow$ VC $\rightarrow$ NVC $\rightarrow$ DC
- C) WC $\rightarrow$ MC $\rightarrow$ DC $\rightarrow$ NVC $\rightarrow$ VC
- D) MC $\rightarrow$ VC $\rightarrow$ DC $\rightarrow$ WC $\rightarrow$ NVC

> **✅ Sahi Option:** **B) MC $\rightarrow$ WC $\rightarrow$ VC $\rightarrow$ NVC $\rightarrow$ DC**
> - **Kyun sahi hai:** Pehle object apni jagah (MC) se duniya (WC) mein aata hai, phir camera view (VC) mein, phir `[0,1]` normalize (NVC) hota hai, aur finally screen pixels (DC) par dikhta hai.
> - **Baaki galat kyun hain:** *A* bilkul ulta order hai; *C* aur *D* steps ko mix kar dete hain.
> - **💡 Practice Hint:** Trick: **"Meri World View Nayi Duniya"** (`M -> W -> V -> N -> D`).

**Q3. World Window $[0, 10] \times [0, 10]$ aur Viewport $[0, 100] \times [0, 200]$ ho, toh kya screen par square object distortion-free (square hi) dikhega?**
- A) Haan, kyunki dono 0 se start hote hain
- B) Nahi, kyunki $s_x = 10$ aur $s_y = 20$ ($s_x \ne s_y$) hone se vertical stretch ho jayega
- C) Haan, kyunki OpenGL auto-fix karta hai
- D) Nahi, kyunki world window chhoti hai

> **✅ Sahi Option:** **B) Nahi, kyunki $s_x = 10$ aur $s_y = 20$ ($s_x \ne s_y$) hone se vertical stretch ho jayega**
> - **Kyun sahi hai:** Bina distortion ke image dikhne ke liye Window aur Viewport ka **Aspect Ratio** (aur isliye $s_x$ aur $s_y$) barabar hona chahiye!
> - **Baaki galat kyun hain:** *A* aur *C* galat hain; *D* size chhota-bada hone se distortion nahi hota, ratio alag hone se hota hai.
> - **💡 Practice Hint:** Khud calculate karo: Agar World $[0, 100] \times [0, 100]$ aur Viewport $[50, 250] \times [50, 250]$ ho, toh point $(50, 50)$ viewport mein kahan jayega? (`(150, 150)`!).

---

> **➡️ Agle Topic Ki Ore:** Humne Window aur Viewport banana seekh liya. Par jo lines ya objects is Clipping Window ke **bahar** nikal rahe hain, unhe screen par draw karke time aur memory waste kyun karein? Unhe boundary par **kaat (Clip)** kar hatana zaroori hai! Chalo padhte hain [02-Point-and-Line-Clipping.md](./02-Point-and-Line-Clipping.md).
