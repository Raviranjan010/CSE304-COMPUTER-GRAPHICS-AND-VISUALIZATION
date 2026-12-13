# ⭕ Unit II — Part 2: Mid-Point Circle & Ellipse Generating Algorithms

> **Pichle Topic Se Connection:** Pichle chapter mein humne dekha ki Bresenham ne floating-point calculations hata kar lines ko super-fast banaya. Ab agar humein Circle ($x^2 + y^2 = r^2$) banana ho aur hum `sqrt(r^2 - x^2)` ya `r*cos(θ)` use karein, toh CPU ki band baj jayegi kyunki `sqrt`, `sin`, `cos` bahut slow hote hain! Isiliye aaya **Mid-Point Circle Algorithm** aur usi ka bada bhai **Mid-Point Ellipse Algorithm**.

---

## Topic 1: Mid-Point Circle Generating Algorithm

### 🎯 Aasaan Definition
**Mid-Point Circle Algorithm** ek integer-based algorithm hai jo circle ke sirf **ek chhote se tukde (1/8th hissa — 1 Octant)** ke pixels calculate karta hai (ye check karke ki do candidate pixels ke **beech wala point (Mid-point)** circle ke andar hai ya bahar), aur baaki 7 hisse **8-Way Symmetry** se free mein copy kar leta hai!
*Real-life example:* Jaise ek gol rangoli ka sirf 1/8th hissa haath se banakar baaki 7 hisse mirror (sheeshe) ki tarah palat kar chhaap dena!

### 📖 Step-by-Step Explanation
1. **8-Way Symmetry ka Jaadu:**
   - Agar origin `(0, 0)` par circle ka ek point `(x, y)` mila, toh uske saath ye **7 aur points** free mein mil jaate hain:
     `(+x,+y), (-x,+y), (+x,-y), (-x,-y), (+y,+x), (-y,+x), (+y,-x), (-y,-x)`!
   - Hum sirf **Octant 2** mein chalte hain: `(0, r)` se start hokar tab tak jab tak **`x >= y`** ho jaye (kyunki $45^\circ$ par $x = y$ hota hai!).
2. **Mid-Point Logic:**
   - Maano hum `(x_k, y_k)` par hain. Agla $x$ toh $x_k + 1$ hoga, par $y$ ya toh **$y_k$** rahega ya **$y_k - 1$** (kyunki circle upar se neeche aa raha hai).
   - Hum in dono ke beech ka mid-point $(x_k + 1, y_k - 0.5)$ circle function $f(x, y) = x^2 + y^2 - r^2$ mein daalte hain:
     - Agar $p_k < 0$: Mid-point circle ke **andar** hai $\rightarrow$ upar wala pixel $(x_k + 1, y_k)$ zyada paas hai!
     - Agar $p_k \ge 0$: Mid-point circle ke **upar ya bahar** hai $\rightarrow$ neeche wala pixel $(x_k + 1, y_k - 1)$ zyada paas hai!
3. **Algorithm Formulas (Center `(0, 0)`, Radius `r`):**
   - Start: $(x_0, y_0) = (0, r)$
   - Initial decision parameter: **$p_0 = 1 - r$** *(exact $5/4 - r$ hota hai, integer $r$ ke liye $1-r$ lete hain)*
   - Jab tak $x < y$:
     - $x_{k+1} = x_k + 1$
     - **If $p_k < 0$:**
       - $y_{k+1} = y_k$ (same!)
       - **$p_{k+1} = p_k + 2x_{k+1} + 1$**
     - **If $p_k \ge 0$:**
       - $y_{k+1} = y_k - 1$ (kam hoga!)
       - **$p_{k+1} = p_k + 2x_{k+1} + 1 - 2y_{k+1}$**
     - Agar center `(xc, yc)` ho toh plot karte waqt har point mein `xc` aur `yc` add kar do: `(xc + x, yc + y)`, etc.!

**Chhota Numerical Example ($r = 10$):**
- Start `(0, 10)`, $p_0 = 1 - 10 = -9$.
- $k=0$: $p_0 = -9 < 0 \rightarrow$ `(1, 10)`, $p_1 = -9 + 2(1) + 1 = -6$.
- $k=1$: $p_1 = -6 < 0 \rightarrow$ `(2, 10)`, $p_2 = -6 + 2(2) + 1 = -1$.
- $k=2$: $p_2 = -1 < 0 \rightarrow$ `(3, 10)`, $p_3 = -1 + 2(3) + 1 = 6$.
- $k=3$: $p_3 = 6 \ge 0 \rightarrow$ `(4, 9)`, $p_4 = 6 + 2(4) + 1 - 2(9) = -3$. (Aur aise hi $x < y$ tak chalega!)

### 🖼️ ASCII / Text Diagram: 8-Way Symmetry & First Octant
```text
           y ^  (0, r)
             |  * * *
       (-x,y)| *     * (x,y)  <-- Sirf ye 45-degree arc (x=0 se x=y) calculate hota hai!
     (-y,x) *|         * (y,x)
   ----------+-----------> x
     (-y,-x)*|         * (y,-x)
       (-x,-y)*       * (x,-y)
             |  * * *
```

### 💡 Shortcuts, Memory Tricks & "Important to Remember"
- **Circle Symmetry:** **8-Way Symmetry** (kyunki $x=y$ par bhi mirror hota hai).
- **Stopping Condition:** **`x >= y`** (ya loop `while (x < y)`).
- **Desi Trick:** Line mein $y$ badhta hai (`0 -> m`), Circle mein $y$ **ghat-ta** hai (`r -> y-1`)! Isliye $p_k \ge 0$ par $y$ minus hota hai aur formula mein $-2y_{k+1}$ aata hai!

### 📝 Exam-Style MCQs (Topic 1)

**Q1. Mid-Point Circle Algorithm mein hum sirf kitna hissa directly calculate karte hain aur baaki kis property se milta hai?**
- A) 1/4th hissa, 4-way symmetry se
- B) 1/8th hissa (1 Octant), 8-way symmetry se
- C) Poora 360° circle ek saath
- D) 1/2 hissa, 2-way symmetry se

> **✅ Sahi Option:** **B) 1/8th hissa (1 Octant), 8-way symmetry se**
> - **Kyun sahi hai:** Circle X-axis, Y-axis, aur $x=y$ lines ke across symmetric hota hai, isliye sirf 1 octant ($45^\circ$) nikal kar baaki 7 octants mein coordinates swap/sign-change karke copy ho jaate hain.
> - **Baaki galat kyun hain:**
>   - *A (4-way symmetry)* **Ellipse** mein use hoti hai, Circle mein nahi!
>   - *C* aur *D* unnecessary calculations badha dete hain.
> - **💡 Practice Hint:** Agar pooche ki circle kis condition par stop hota hai, toh answer **`x >= y`** hoga!

**Q2. Radius $r = 8$ ke liye Mid-Point Circle Algorithm mein initial decision parameter $p_0$ kya hoga?**
- A) $7$
- B) $-7$
- C) $-8$
- D) $15$

> **✅ Sahi Option:** **B) $-7$**
> - **Kyun sahi hai:** Formula $p_0 = 1 - r = 1 - 8 = -7$.
> - **Baaki galat kyun hain:** *A* mein $r - 1$ kar diya ulta; *C* mein $1$ subtract nahi kiya; *D* galat formula hai.
> - **💡 Practice Hint:** Agar floating point mein exact $p_0$ pooche toh $5/4 - r = 1.25 - r$ hota hai!

---

## Topic 2: Mid-Point Ellipse Generating Algorithm

### 🎯 Aasaan Definition
**Ellipse** ek pichka (stretched) hua circle hota hai jiski horizontal radius ($r_x$) aur vertical radius ($r_y$) alag hoti hain. **Mid-Point Ellipse Algorithm** iske **1 Quadrant (1/4th hissa)** ko **2 Regions** mein baant kar draw karta hai aur baaki 3 hisse **4-Way Symmetry** se copy karta hai!
*Real-life example:* Jaise ek anda (egg) ya football stadium—ise 8 hisson mein nahi tod sakte kyunki width aur height barabar nahi hai; isliye sirf 4 tukde symmetric hote hain!

### 📖 Step-by-Step Explanation
1. **4-Way Symmetry (8-Way Nahi!):**
   - Ek point `(x, y)` se sirf 3 aur points milte hain: `(-x, y), (x, -y), (-x, -y)`. (`(y, x)` nahi le sakte kyunki $r_x \ne r_y$!).
2. **1st Quadrant ko 2 Regions mein kyun baanta?**
   - Ellipse ki equation: $f(x, y) = r_y^2 x^2 + r_x^2 y^2 - r_x^2 r_y^2 = 0$.
   - Shuruat `(0, r_y)` par slope flat hota hai ($|m| < 1$): isliye **Region 1** mein hum **$x$ ko $+1$** chalate hain aur decide karte hain $y$ same rahega ya $y-1$ hoga.
   - Jab slope $-1$ par pahunchta hai (i.e. **$2 r_y^2 x \ge 2 r_x^2 y$**), tab curve khada (steep, $|m| > 1$) ho jaata hai!
   - Ab **Region 2** mein hum **$y$ ko $-1$** chalate hain aur decide karte hain $x$ same rahega ya $x+1$ hoga, jab tak $y = 0$ na ho jaye!
3. **Formulas Summary:**
   - **Region 1:** Start `(0, r_y)`.
     - $p_{1,0} = r_y^2 - r_x^2 r_y + \frac{1}{4} r_x^2$
     - Check while $2 r_y^2 x < 2 r_x^2 y$:
       - If $p_{1,k} < 0$: $(x+1, y)$, $p_{1,k+1} = p_{1,k} + 2r_y^2 x_{k+1} + r_y^2$
       - If $p_{1,k} \ge 0$: $(x+1, y-1)$, $p_{1,k+1} = p_{1,k} + 2r_y^2 x_{k+1} - 2r_x^2 y_{k+1} + r_y^2$
   - **Region 2:** Region 1 ke last point $(x_0, y_0)$ se start, jab tak $y > 0$:
     - $p_{2,0} = r_y^2 (x_0 + 0.5)^2 + r_x^2 (y_0 - 1)^2 - r_x^2 r_y^2$
     - If $p_{2,k} > 0$: $(x, y-1)$, $p_{2,k+1} = p_{2,k} - 2r_x^2 y_{k+1} + r_x^2$
     - If $p_{2,k} \le 0$: $(x+1, y-1)$, $p_{2,k+1} = p_{2,k} + 2r_y^2 x_{k+1} - 2r_x^2 y_{k+1} + r_x^2$

### 🖼️ ASCII / Text Diagram: Ellipse Regions & 4-Way Symmetry
```text
           y ^  (0, r_y)
             |    * * *  <-- Region 1 (x badhao, |slope| < 1)
             |           *  <-- Boundary: 2*ry^2*x == 2*rx^2*y (slope = -1)
             |             * <-- Region 2 (y ghatao, |slope| > 1)
   ----------+---------------*---> x (r_x, 0)
             |             *
```

### 💡 Shortcuts, Memory Tricks & "Confusing Points"
- **🔥 Circle vs Ellipse (Sabse Common MCQ Trap!):**
| Feature | Mid-Point Circle | Mid-Point Ellipse |
| :--- | :--- | :--- |
| **Symmetry** | **8-Way** (Octants) | **4-Way** (Quadrants) |
| **Regions in 1st Quadrant** | Sirf **1 Region** (1 octant) | **2 Regions** (Region 1 & Region 2) |
| **Switching Condition** | `x >= y` par STOP | `2*ry^2*x >= 2*rx^2*y` par Region 1 $\rightarrow$ Region 2 |

### 📝 Exam-Style MCQs (Topic 2)

**Q1. Mid-Point Ellipse Algorithm mein 1st Quadrant ko 2 regions (Region 1 aur Region 2) mein kis condition par divide kiya jaata hai?**
- A) Jab $x = y$ ho
- B) Jab curve ki slope $-1$ ho jaye (yaani $2 r_y^2 x = 2 r_x^2 y$)
- C) Jab $r_x = r_y$ ho
- D) Jab $y = r_y / 2$ ho

> **✅ Sahi Option:** **B) Jab curve ki slope $-1$ ho jaye (yaani $2 r_y^2 x = 2 r_x^2 y$)**
> - **Kyun sahi hai:** Region 1 mein $|slope| < 1$ hota hai toh hum $x$ step karte hain; jaise hi slope $-1$ ko cross karta hai ($|slope| > 1$), humein $y$ step karna padta hai taaki pixels mein gap na aaye!
> - **Baaki galat kyun hain:**
>   - *A ($x=y$)* Circle ke octant ke liye hota hai, ellipse ke liye nahi.
>   - *C ($r_x = r_y$)* toh circle ban jayega!
>   - *D* aisi koi fixed condition nahi hai.
> - **💡 Practice Hint:** Ellipse mein agar $r_x = r_y = r$ put kar do, toh woh automatically circle ki equation ban jaati hai!

**Q2. Ellipse draw karne ke liye kaunsi symmetry use hoti hai?**
- A) 2-way symmetry
- B) 4-way symmetry
- C) 8-way symmetry
- D) 16-way symmetry

> **✅ Sahi Option:** **B) 4-way symmetry**
> - **Kyun sahi hai:** Ellipse sirf X-axis aur Y-axis ke along symmetric hota hai (`(±x, ±y)`), $x=y$ line ke along nahi kyunki $r_x \ne r_y$.
> - **Baaki galat kyun hain:** *A* kam hai, *C (8-way)* sirf circle ke liye hoti hai, *D* exist nahi karti.
> - **💡 Practice Hint:** Question dhyan se padhna ki Circle poocha hai ya Ellipse!

---

> **➡️ Agle Topic Ki Ore:** Ab humein Lines, Circles, aur Ellipses ki **outlines (borders)** draw karni aa gayin. Par agar kisi teda-meda (irregular) shape ya polygon ke **andar color bharna (fill karna)** ho, toh computer ko kaise pata chalega ki kaunsa pixel shape ke **andar** hai aur kaunsa **bahar**? Chalo dekhte hain [03-Polygon-Area-Fill-Methods.md](./03-Polygon-Area-Fill-Methods.md)!
