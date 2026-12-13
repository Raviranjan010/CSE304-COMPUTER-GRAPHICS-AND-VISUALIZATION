# 🎨 Unit II — Part 3: Fill Methods for Areas with Irregular Boundaries

> **Pichle Topic Se Connection:** Pichli files mein humne outlines banayi—lines, circles, ellipses. Par MS Paint mein jab aap **Bucket (Fill)** tool dabate ho ya game mein kisi mountain/character mein rang bharte ho, toh woh kaise hota hai? Khaas kar jab shape **irregular (tedha-medha)** ho! Iske liye hum padhte hain **Inside-Outside Tests**, **Scan-Line Polygon Fill**, **Boundary Fill**, aur **Flood Fill**.

---

## Topic 1: Inside-Outside Tests (Andar Hai Ya Bahar?)

### 🎯 Aasaan Definition
Kisi complex ya self-intersecting (aapas mein katne wale) polygon ke andar koi point $(x, y)$ hai ya bahar, ye check karne ke do tarike hain: **Odd-Even Rule** aur **Non-Zero Winding Number Rule**.
*Real-life example:* Jaise ek bhool-bhulaiya (maze) ke andar khade hokar bahar ki taraf ek seedhi line dekhna aur ginna ki kitni deewarein cross hui!

### 📖 Step-by-Step Explanation
1. **Odd-Even Rule (Parity Rule):**
   - Point $P$ se kisi bhi direction mein door (infinity tak) ek seedhi ray (line) kheencho.
   - Gino ki woh ray polygon ki kitni edges ko cross karti hai:
     - **Odd count (1, 3, 5...)** $\rightarrow$ Point **ANDAR (Inside)** hai!
     - **Even count (0, 2, 4...)** $\rightarrow$ Point **BAHAR (Outside)** hai!
   - *(Note: Agar ray kisi vertex se guzre toh dhyan rakhte hain ki dono edges ek side hain toh 2 gino, opposite side hain toh 1 gino.)*

2. **Non-Zero Winding Number Rule:**
   - Polygon ki edges ko ek direction (arrows) de do.
   - Point $P$ se ray kheencho: agar edge ray ko **right-to-left** kaate toh `+1`, **left-to-right** kaate toh `-1`.
   - Agar total sum (Winding Number) **$\ne 0$** hai $\rightarrow$ **ANDAR**; agar **$0$** hai $\rightarrow$ **BAHAR**.
   - **Fayda:** Star (★) jaisi self-intersecting shapes ke beech ka hissa Odd-Even mein khali (hole) dikhta hai, par Winding Number mein bhara hua dikhaya ja sakta hai!

### 🖼️ ASCII / Text Diagram: Odd-Even Rule
```text
    +-------------------+
    |   (P1)------->----+--->  Crossings = 1 (Odd)  => P1 is INSIDE
    |       +-----+     |
    |  (P2)-+-----+-->--+--->  Crossings = 3 (Odd)? Wait:
    +-------+-----+-----+      (Agar hole hai: P2 andar=3, hole ke andar=2 -> Outside!)
```

### 📝 Exam-Style MCQs (Topic 1)

**Q1. Odd-Even Rule ke hisaab se agar kisi point se nikli ray polygon edges ko 4 baar cross karti hai, toh woh point kahan hai?**
- A) Polygon ke andar (Inside)
- B) Polygon ke bahar (Outside)
- C) Polygon ke center par
- D) Hamesha boundary par

> **✅ Sahi Option:** **B) Polygon ke bahar (Outside)**
> - **Kyun sahi hai:** `4` ek **Even** number hai. Odd-Even rule mein Even crossings ka matlab point **Outside** hota hai!
> - **Baaki galat kyun hain:** *A* Odd count (1, 3, 5...) par hota hai; *C* aur *D* galat hain.
> - **💡 Practice Hint:** Ek aam rectangle ke andar se ray nikalo toh 1 baar cut karegi (Odd = Inside); bahar se nikalo toh 0 ya 2 baar cut karegi (Even = Outside).

---

## Topic 2: Scan-Line Polygon Fill Algorithm

### 🎯 Aasaan Definition
**Scan-Line Fill** kisi polygon ko **upar se neeche horizontal lines (scan lines)** ke zariye bharta hai—har scan line par left-to-right chalte hue jahan edge cross ho wahan color ON aur agli edge par color OFF kar deta hai!
*Real-life example:* Jaise ek printer kisi triangle ko ek-ek horizontal patti print karte hue upar se neeche poora rang deta hai!

### 📖 Step-by-Step Explanation
1. Har horizontal scan line ($y$) ke liye check karo ki woh polygon ki kin-kin edges ko kaat rahi hai.
2. Un saare intersection $x$-coordinates ko **ascending order (left-to-right)** mein sort karo.
3. Pairs banao: `(x1 to x2)`, `(x3 to x4)`... aur in pairs ke beech ke saare pixels fill kar do!
4. **Speed badhane ke liye 2 Tables (Data Structures) use hoti hain:**
   - **Sorted Edge Table (ET):** Har scan line par shuru hone wali edges ko `y_min` ke hisaab se store karti hai (`y_max`, `x_of_ymin`, `1/m`).
   - **Active Edge Table (AET):** Sirf wahi edges rakhti hai jo **current scan line** ko kaat rahi hain. Har step par naya `x` calculate karne ke liye **Edge Coherence** use hota hai: $x_{k+1} = x_k + \frac{1}{m}$!
5. **Vertex Special Case (Bahut Important!):**
   - Agar scan line kisi vertex par mile:
     - Dono edges vertex ke **opposite side** (ek upar, ek neeche) hain $\rightarrow$ **1 intersection** gino (ya ek edge ko 1 pixel chhota kar do).
     - Dono edges **same side** (dono upar ya dono neeche, local min/max) hain $\rightarrow$ **2 intersections** gino (pair poora ho jayega!).

### 🖼️ ASCII / Text Diagram: Scan-Line Pair Filling
```text
Scan Line y:   -----[x1]#########fill#########[x2]-----[x3]###fill###[x4]----->
                     ON                      OFF       ON           OFF
                    (Pair 1: x1 to x2)                (Pair 2: x3 to x4)
```

### 📝 Exam-Style MCQs (Topic 2)

**Q1. Scan-Line Polygon Fill algorithm mein Active Edge Table (AET) agle scan line par edge ka naya $x$-coordinate bina slope formula dobara lagaye kaise nikalti hai?**
- A) $x_{k+1} = x_k + m$
- B) $x_{k+1} = x_k + \frac{1}{m}$
- C) $x_{k+1} = x_k \times y$
- D) $x_{k+1} = x_k - r$

> **✅ Sahi Option:** **B) $x_{k+1} = x_k + \frac{1}{m}$**
> - **Kyun sahi hai:** Kyunki scan line mein $y$ hamesha $+1$ badhta hai ($\Delta y = 1$), aur slope $m = \frac{\Delta y}{\Delta x} = \frac{1}{\Delta x}$, toh $\Delta x = \frac{1}{m}$!
> - **Baaki galat kyun hain:** *A* mein $+m$ tab hota jab $x$ $+1$ badhta; *C* aur *D* galat formulas hain.
> - **💡 Practice Hint:** Horizontal edges ($m = 0$, $1/m = \infty$) ko Edge Table mein ignore kar diya jaata hai!

**Q2. Scan line kisi vertex par takraye jahan dono edges upar ki taraf ja rahi hon (local minimum, jaise 'V' ka neeche wala kona), toh use kitne intersections ginna chahiye?**
- A) 0 intersections
- B) 1 intersection
- C) 2 intersections
- D) 3 intersections

> **✅ Sahi Option:** **C) 2 intersections**
> - **Kyun sahi hai:** 'V' ke bilkul neeche sirf 1 point hai; agar 2 intersections ginenge toh `(x, x)` ka pair ban ke wahi stop ho jayega aur bahar color nahi failega!
> - **Baaki galat kyun hain:** Agar *B (1 intersection)* gina toh ON toh hoga par OFF karne ke liye partner nahi milega aur poori screen right tak rang jayegi!
> - **💡 Practice Hint:** Same side edges = **2 intersections**; Opposite side edges (monotonic) = **1 intersection**.

---

## Topic 3: Boundary Fill & Flood Fill (Seed Fill Methods)

Jab shape ke edges math equations se nahi balki pehle se screen par pixel boundary ke roop mein bane hon (irregular shapes, jaise MS Paint mein haath se bana cloud), tab **Seed Fill** algorithms kaam aate hain!

### 🎯 Aasaan Definition
- **Boundary Fill:** Kisi shape ke andar ek **seed pixel** se start karke charon taraf rang failate jao **jab tak ek fixed boundary color na mil jaye**.
- **Flood Fill:** Kisi shape ke andar ek **purane interior color** ko replace karte jao naye color se (bina kisi single boundary color par depend kiye).
*Real-life example:*
- **Boundary Fill:** Ek kaali outline wali drawing mein laal rang bharna—kaali line dikhte hi ruk jaana!
- **Flood Fill:** Kisi green khet (jiske charon taraf kabhi neeli nadi, kabhi bhoori sadak hai) ko yellow karna—bas jahan-jahan green dikhe wahan yellow kar do!

### 📖 Step-by-Step Explanation
1. **4-Connected vs 8-Connected Approach:**
   - **4-Connected:** Seed pixel ke sirf **4 neighbors** check karo: Top, Bottom, Left, Right.
     - *Kami:* Agar boundary diagonal patli ho toh ye wahan nahi pahunch paata (chhote konon mein rang chhoot sakta hai).
   - **8-Connected:** 4 sides + **4 diagonals** (Top-Left, Top-Right, Bottom-Left, Bottom-Right) check karo.
     - *Savdhani:* Agar boundary sirf 1-pixel patli diagonal ho, toh 8-connected rang boundary ke paar leak ho sakta hai!
2. **Boundary Fill Logic:**
   ```c
   void boundaryFill4(int x, int y, int fillColor, int boundaryColor) {
       int current = getPixel(x, y);
       if (current != boundaryColor && current != fillColor) {
           setPixel(x, y, fillColor);
           boundaryFill4(x+1, y, ...); boundaryFill4(x-1, y, ...);
           boundaryFill4(x, y+1, ...); boundaryFill4(x, y-1, ...);
       }
   }
   ```
3. **Flood Fill Logic:**
   ```c
   void floodFill4(int x, int y, int fillColor, int oldColor) {
       if (getPixel(x, y) == oldColor) {
           setPixel(x, y, fillColor);
           // call 4 neighbors...
       }
   }
   ```

### 🖼️ ASCII / Text Diagram: 4-Connected vs 8-Connected
```text
   4-CONNECTED               8-CONNECTED
       [N]                 [NW]  [N]  [NE]
        |                    \    |    /
  [W]--[P]--[E]             [W]--[P]--[E]
        |                    /    |    \
       [S]                 [SW]  [S]  [SE]
```

### 💡 Shortcuts, Memory Tricks & "Confusing Points"
- **🔥 Boundary Fill vs Flood Fill:**
  - **Boundary Fill:** Ek **single uniform boundary color** hona zaroori hai (`!= boundary && != fill`).
  - **Flood Fill:** Boundary multi-colored ho sakti hai; ye sirf **andar ka old color** check karta hai (`== oldColor`).
- **Recursive Problem:** Deep recursion se **Stack Overflow** ho sakta hai bada area fill karte waqt, isliye practical systems mein **Scan-Line Seed Fill** (explicit stack) use hota hai!

### 📝 Exam-Style MCQs (Topic 3)

**Q1. Agar kisi irregular area ki border alag-alag rangon (multi-colored boundary) se bani hai, par andar ka poora area white hai aur aapko use blue karna hai, toh kaunsa algorithm use karoge?**
- A) Boundary Fill Algorithm
- B) Flood Fill Algorithm
- C) Mid-Point Circle Algorithm
- D) Bresenham Algorithm

> **✅ Sahi Option:** **B) Flood Fill Algorithm**
> - **Kyun sahi hai:** Flood fill boundary ke rang ki parwah nahi karta; woh bas `oldColor` (white) dekhta hai aur jahan-jahan white milta hai wahan blue fill karta jaata hai.
> - **Baaki galat kyun hain:**
>   - *A (Boundary Fill)* ko sirf ek single fixed `boundaryColor` chahiye; multi-color border par woh ruk nahi payega aur poori screen leak ho jayegi!
>   - *C* aur *D* sirf outlines banate hain, fill nahi karte.
> - **💡 Practice Hint:** Boundary Fill mein do conditions check hoti hain: `!= boundaryColor` AND `!= fillColor` (taaki infinite loop na lage!).

**Q2. 4-connected aur 8-connected fill mein kya mukhya farak hai?**
- A) 4-connected sirf horizontal pixels fill karta hai
- B) 8-connected 4 sides ke saath-saath 4 diagonal neighbors ko bhi check karta hai
- C) 4-connected mein stack overflow kabhi nahi hota
- D) 8-connected sirf circles mein chalta hai

> **✅ Sahi Option:** **B) 8-connected 4 sides ke saath-saath 4 diagonal neighbors ko bhi check karta hai**
> - **Kyun sahi hai:** 4-connected sirf Up/Down/Left/Right check karta hai; 8-connected diagonally connected pockets ko bhi bhar deta hai.
> - **Baaki galat kyun hain:** *A* (vertical bhi karta hai), *C* (recursive 4-connected mein bhi stack overflow hota hai), *D* (har shape pe chalta hai).
> - **💡 Practice Hint:** Agar diagonal 1-pixel boundary ho toh 4-connected safe rehta hai kyunki 8-connected diagonal corner se bahar leak kar sakta hai!

---

> **➡️ Agle Topic Ki Ore:** Shapes banana aur rang bharna dono seekh liya! Par video games aur animations mein shapes ek jagah chipke nahi rehte—wo **chalte hain (Translate), ghoomte hain (Rotate), aur bade-chhote hote hain (Scale)**! Chalo seekhte hain **2D Geometric Transformations** [04-2D-Geometric-Transformations.md](./04-2D-Geometric-Transformations.md) mein!
