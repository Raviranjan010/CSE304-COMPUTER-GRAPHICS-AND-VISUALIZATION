# 📏 Unit II — Part 1: Line Drawing Algorithms (DDA & Bresenham)

> **Pichle Topic Se Connection:** Unit I mein humne dekha ki Raster Scan screen chhote-chhote square pixels ka ek grid hoti hai, aur OpenGL mein hum sirf `glVertex2i(x1, y1)` aur `(x2, y2)` dete hain. Par asli graph paper par agar do points ke beech tedhi line kheenchini ho, toh aap kis-kis square box (pixel) ko color karoge? Kyunki pixel sirf **integers** (`1, 2, 3...`) hote hain, fractional (`2.34, 4.78`) nahi! Is problem ko solve karne ke liye aaye **Line Drawing Algorithms: DDA aur Bresenham**.

---

## Topic 1: DDA (Digital Differential Analyzer) Line Drawing Algorithm

### 🎯 Aasaan Definition
**DDA** ek simple line-drawing algorithm hai jo line ki **slope ($m$)** nikal kar har step par ek coordinate ko `1` se badhata hai aur doosre coordinate mein slope ($m$ ya $1/m$) jod kar `round()` karke pixel plot karta hai.
*Real-life example:* Jaise graph paper par har step par 1 dabba aage badhna aur height ko calculate karke sabse nazdeeki dabbe par dot lagana!

### 📖 Step-by-Step Explanation
Maano line $(x_1, y_1)$ se $(x_2, y_2)$ tak jaani hai:
1. **Step 1 (Differences nikalo):**
   $$\Delta x = x_2 - x_1, \quad \Delta y = y_2 - y_1$$
2. **Step 2 (Steps count decide karo):**
   - Jo bada difference ho, utne steps lagenge taaki line mein koi gap (toota hua pixel) na rahe!
   - `if (abs(dx) > abs(dy))` $\rightarrow$ `steps = abs(dx)` else `steps = abs(dy)`.
3. **Step 3 (Har step ka increment nikalo):**
   $$x_{inc} = \frac{\Delta x}{\text{steps}}, \quad y_{inc} = \frac{\Delta y}{\text{steps}}$$
   *(Simple words mein: Agar $|m| \le 1$ (gentle slope), toh $x$ har baar $+1$ hoga aur $y$ mein $+m$ judega. Agar $|m| > 1$ (steep slope), toh $y$ har baar $+1$ hoga aur $x$ mein $+1/m$ judega!)*
4. **Step 4 (Loop chalao aur Round karo):**
   - `x = x + x_inc`, `y = y + y_inc`
   - Plot pixel `(round(x), round(y))` (repeat `steps` baar).

**Chhota Example:** Line `(2, 2)` se `(6, 4)` tak:
- $\Delta x = 4$, $\Delta y = 2$ $\rightarrow$ `steps = 4`.
- $x_{inc} = 4/4 = 1$, $y_{inc} = 2/4 = 0.5$.
- Points: `(2, 2)` $\rightarrow$ `(3, 2.5) ~ (3, 3)` $\rightarrow$ `(4, 3.0)` $\rightarrow$ `(5, 3.5) ~ (5, 4)` $\rightarrow$ `(6, 4)`.

### 🖼️ ASCII / Text Diagram: DDA Pixel Selection
```text
y ^
4 |               [5,4] [6,4]
3 |         [3,3] [4,3]
2 |   [2,2]
1 |
  +----------------------------> x
      2     3     4     5     6
(Float values jaise 2.5 ko round karke integer pixel choose hota hai!)
```

### 💡 Shortcuts, Memory Tricks & "Important to Remember"
- **Fayda:** Samajhne aur code karne mein bahut aasaan; direct slope equation $y = mx + c$ par based hai.
- **Nuksan (Exam Point!):**
  1. **Floating-point arithmetic** (`float` addition) use hota hai jo CPU par slow hai.
  2. **`round()`** function har step par extra time leta hai.
  3. Lambi lines mein **rounding error accumulate** (jama) hokar line asli path se thoda bhatak sakti hai!

### 📝 Exam-Style MCQs (Topic 1)

**Q1. DDA algorithm mein agar slope $|m| > 1$ (steep line) ho aur left-to-right/bottom-to-top ja rahe hon, toh har step par kaise increment karte hain?**
- A) $x$ ko $1$ badhate hain aur $y$ ko $m$ badhate hain
- B) $y$ ko $1$ badhate hain aur $x$ ko $1/m$ badhate hain
- C) Dono $x$ aur $y$ ko $1$ badhate hain
- D) Sirf integer multiplication karte hain

> **✅ Sahi Option:** **B) $y$ ko $1$ badhate hain aur $x$ ko $1/m$ badhate hain**
> - **Kyun sahi hai:** Jab $|m| > 1$ hota hai toh $\Delta y > \Delta x$. Agar humne $x$ ko 1 badhaya toh $y$ ek saath 2-3 pixels kood jayega aur line mein **gaps (holes)** aa jayenge! Isliye bade axis ($y$) ko 1-1 step chalate hain aur $x$ mein $1/m$ jodte hain.
> - **Baaki galat kyun hain:**
>   - *A* $|m| \le 1$ ke liye hota hai.
>   - *C* sirf $45^\circ$ ($m=1$) line ke liye sahi hai, har steep line ke liye nahi.
>   - *D* Bresenham mein bhi nahi hota; DDA toh float division use karta hai.
> - **💡 Practice Hint:** Yaad rakho: `steps = max(|dx|, |dy|)` karne se automatically ye condition handle ho jaati hai!

**Q2. DDA algorithm ka sabse bada disadvantage (kami) kya hai?**
- A) Ye sirf horizontal lines draw kar sakta hai
- B) Isme floating-point addition aur `round()` ki wajah se speed slow hoti hai aur error jama hota hai
- C) Isme integer decision parameter $p_k$ use hota hai
- D) Ye circles draw karta hai

> **✅ Sahi Option:** **B) Isme floating-point addition aur `round()` ki wajah se speed slow hoti hai aur error jama hota hai**
> - **Kyun sahi hai:** Baar-baar `float` add aur round karne se hardware slow hota hai aur precision gir sakta hai.
> - **Baaki galat kyun hain:** *A* galat (ye kisi bhi slope ki line banata hai), *C* Bresenham ki quality hai, *D* galat hai.
> - **💡 Practice Hint:** Isi kami ko door karne ke liye **Bresenham's Algorithm** banaya gaya!

---

## Topic 2: Bresenham's Line Drawing Algorithm

### 🎯 Aasaan Definition
**Bresenham's Algorithm** ek super-fast line drawing algorithm hai jo **bina kisi float ya division ke, sirf pure integer addition, subtraction aur multiply-by-2** se decide karta hai ki agla pixel neeche wala hoga ya upar wala!
*Real-life example:* Jaise ek tezi se chalke aane wala builder bina calculator (decimal) ke sirf dimaag mein poore numbers (+, -) jod kar exact eent (brick) sahi jagah rakhta hai!

### 📖 Step-by-Step Explanation (For $0 < m < 1$, Left-to-Right)
Maano hum pixel $(x_k, y_k)$ par khade hain. Ab $x$ toh aage badh kar $x_k + 1$ hoga hi, par **$y$ ke paas sirf 2 options hain:**
- **Option 1 (Lower Pixel):** $(x_k + 1, y_k)$
- **Option 2 (Upper Pixel):** $(x_k + 1, y_k + 1)$

Bresenham ek integer **Decision Parameter ($p_k$)** nikalta hai jo check karta hai ki asli mathematical line dono pixels ke beech se **kis taraf zyada paas** hai:
1. **Step 1:** $\Delta x = x_2 - x_1$, $\Delta y = y_2 - y_1$ nikalo.
2. **Step 2 (Initial Decision Parameter):**
   $$p_0 = 2\Delta y - \Delta x$$
3. **Step 3 (Har step $k = 0, 1, \dots, \Delta x - 1$ par check karo):**
   - **Agar $p_k < 0$ hai:** Asli line neeche wale pixel ke zyada paas hai!
     - Agla pixel plot karo: **$(x_k + 1, y_k)$** ($y$ same!)
     - Agla $p_{k+1} = p_k + 2\Delta y$
   - **Agar $p_k \ge 0$ hai:** Asli line upar wale pixel ke zyada paas hai!
     - Agla pixel plot karo: **$(x_k + 1, y_k + 1)$** ($y$ badh gaya!)
     - Agla $p_{k+1} = p_k + 2\Delta y - 2\Delta x$

**Chhota Numerical Example:** Line `(9, 18)` se `(14, 22)` tak:
- $\Delta x = 14 - 9 = 5$, $\Delta y = 22 - 18 = 4$. (Notice $0 < 4/5 < 1$).
- $2\Delta y = 8$, $2\Delta y - 2\Delta x = 8 - 10 = -2$.
- Initial $p_0 = 2(4) - 5 = \mathbf{3}$.
- Loop:
  - Start: Plot `(9, 18)`.
  - $k=0, p_0 = 3 \ge 0$ $\rightarrow$ Plot **`(10, 19)`**, $p_1 = 3 + (-2) = 1$.
  - $k=1, p_1 = 1 \ge 0$ $\rightarrow$ Plot **`(11, 20)`**, $p_2 = 1 + (-2) = -1$.
  - $k=2, p_2 = -1 < 0$ $\rightarrow$ Plot **`(12, 20)`**, $p_3 = -1 + 8 = 7$.
  - $k=3, p_3 = 7 \ge 0$ $\rightarrow$ Plot **`(13, 21)`**, $p_4 = 7 + (-2) = 5$.
  - $k=4, p_4 = 5 \ge 0$ $\rightarrow$ Plot **`(14, 22)`**. Done! (Dekho ek bhi decimal nahi aaya!)

### 🖼️ ASCII / Text Diagram: Bresenham's 2-Choice Decision
```text
          +---------+---------+
  y_k + 1 |         |  (U)    | <-- Agar p_k >= 0 (Choose Upper)
          |         |   /     |
          |         |  / Asli |
          |         | / Line  |
  y_k     |  (x_k,  |/ (L)    | <-- Agar p_k < 0  (Choose Lower)
          |   y_k)  +---------+
          +---------+---------+
              x_k     x_k + 1
```

### 💡 Shortcuts, Memory Tricks & "Confusing Points"
- **🔥 DDA vs Bresenham Comparison (Exam Mein Pakka Aata Hai!):**
| Point | DDA Algorithm | Bresenham's Algorithm |
| :--- | :--- | :--- |
| **Calculation** | Floating-point (`+`, `/`, `round()`) | **Pure Integer** (`+`, `-`, left-shift `<< 1` for $\times 2$) |
| **Speed** | Slow | **Bahut Fast (Hardware/Chip friendly)** |
| **Accuracy** | Drift / error jama ho sakta hai | **High accuracy** (exact closest pixel) |
| **Cost** | Zyada (FPU chahiye) | Kam (simple integer ALU kaafi hai) |

- **Formula Yaad Rakhne Ki Desi Trick:**
  - $p_0 = 2\Delta y - \Delta x$ (yaad rakho: **$2y - x$**).
  - Jab $p_k < 0$ (minus mein hai), toh usme sirf **positive cheez ($+2\Delta y$)** jodo taaki upar aaye!
  - Jab $p_k \ge 0$ (pehle se bada hai), toh **$+2\Delta y - 2\Delta x$** jodo (jo negative hota hai jab $\Delta x > \Delta y$)!

### 📝 Exam-Style MCQs (Topic 2)

**Q1. Bresenham's line algorithm ($0 < m < 1$) mein agar decision parameter $p_k < 0$ ho, toh agla pixel aur agla decision parameter $p_{k+1}$ kya hoga?**
- A) $(x_k + 1, y_k + 1)$ aur $p_{k+1} = p_k + 2\Delta y - 2\Delta x$
- B) $(x_k + 1, y_k)$ aur $p_{k+1} = p_k + 2\Delta y$
- C) $(x_k, y_k + 1)$ aur $p_{k+1} = p_k + 2\Delta x$
- D) $(x_k + 1, y_k)$ aur $p_{k+1} = p_k - 2\Delta y$

> **✅ Sahi Option:** **B) $(x_k + 1, y_k)$ aur $p_{k+1} = p_k + 2\Delta y$**
> - **Kyun sahi hai:** $p_k < 0$ ka matlab asli line neeche wale pixel ke paas hai, isliye $y_k$ nahi badhta (same rehta hai), aur $p_{k+1}$ mein sirf $2\Delta y$ add hota hai.
> - **Baaki galat kyun hain:**
>   - *A* tab hota hai jab $p_k \ge 0$ ho.
>   - *C* steep slope ($m > 1$) jaisa hai aur formula galat hai.
>   - *D* mein sign galat hai (`-` ke bajaye `+` hoga).
> - **💡 Practice Hint:** Khud solve karke dekho: Line `(0, 0)` se `(5, 2)` ke liye $p_0$ kya aayega? ($2(2) - 5 = -1$).

**Q2. Bresenham's algorithm DDA se zyada fast kyun hota hai?**
- A) Kyunki Bresenham kam pixels plot karta hai
- B) Kyunki Bresenham sirf integer addition, subtraction aur bit-shifting (`×2`) use karta hai
- C) Kyunki Bresenham sirf vertical lines banata hai
- D) Kyunki Bresenham `round()` aur `float` division use karta hai

> **✅ Sahi Option:** **B) Kyunki Bresenham sirf integer addition, subtraction aur bit-shifting (`×2`) use karta hai**
> - **Kyun sahi hai:** Integers par `+`, `-`, aur `×2` (left shift) karna CPU/GPU par floating-point division aur rounding se kayi guna fast hota hai.
> - **Baaki galat kyun hain:**
>   - *A* galat (pixels dono mein $\Delta x$ jitne hi plot hote hain).
>   - *C* galat (ye kisi bhi slope ki line bana sakta hai).
>   - *D* toh DDA karta hai, Bresenham nahi!
> - **💡 Practice Hint:** Agar $|m| > 1$ ke liye Bresenham pooche toh bas formula mein $\Delta x$ aur $\Delta y$ ki jagah swap kar dete hain ($p_0 = 2\Delta x - \Delta y$)!

---

> **➡️ Agle Topic Ki Ore:** Seedhi lines banana toh aa gaya! Par duniya sirf seedhi lines se nahi banti—wheels, clocks, planets, aur buttons banane ke liye **Circles** aur **Ellipses** bhi chahiye! Chalo dekhte hain ki bina `sin()` aur `cos()` ya `sqrt()` use kiye fast circles aur ellipses kaise bante hain: [02-Circle-and-Ellipse-Algorithms.md](./02-Circle-and-Ellipse-Algorithms.md).
