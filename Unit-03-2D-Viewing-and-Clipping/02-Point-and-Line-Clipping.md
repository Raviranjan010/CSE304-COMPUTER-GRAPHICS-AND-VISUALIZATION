# ✂️ Unit III — Part 2: Clipping Algorithms, 2D Point & Cohen-Sutherland Line Clipping

> **Pichle Topic Se Connection:** Pichle chapter mein humne **Clipping Window** define ki thi. Ab socho ek 500-meter lambi road hai, par aapki khidki (Clipping Window) mein sirf uska beech ka 10-meter hissa dikh raha hai. Agar computer poori 500-meter road ke pixels calculate kare aur phir bahar wale pheke, toh CPU waste hoga! Isliye window ke bahar ke hisson ko pehle hi kaat dene ko **Clipping** kehte hain.

---

## Topic 1: Clipping Algorithms Intro & 2D Point Clipping

### 🎯 Aasaan Definition
- **Clipping:** Kisi specified region (Clipping Window) ke **andar aane wale hisse ko rakhna** aur **bahar jaane wale hisse ko kaat kar hata dena**.
- **2D Point Clipping:** Check karna ki ek akela point $P(x, y)$ rectangular window ke andar hai ya bahar!
*Real-life example:* Jaise ek photo ko Instagram square frame mein crop karna—frame ke andar jo aaya woh save, bahar wala cut!

### 📖 Step-by-Step Explanation (2D Point Clipping)
Maano Clipping Window ki boundaries hain: $x_{wmin}, x_{wmax}, y_{wmin}, y_{wmax}$.
Point $P(x, y)$ sirf tabhi screen par plot hoga jab ye **chaaron conditions** ek saath TRUE hon:
$$x_{wmin} \le x \le x_{wmax} \quad \text{AND} \quad y_{wmin} \le y \le y_{wmax}$$
Agar inme se ek bhi condition fail hui, toh point ko discard (ignore) kar do!

### 📝 Exam-Style MCQs (Topic 1)

**Q1. Agar Clipping Window $(10, 10)$ se $(50, 50)$ tak hai, toh inme se kaunsa point clip (discard) ho jayega?**
- A) $(25, 30)$
- B) $(10, 50)$
- C) $(55, 25)$
- D) $(40, 40)$

> **✅ Sahi Option:** **C) $(55, 25)$**
> - **Kyun sahi hai:** Yahan $x = 55 > x_{wmax}(50)$ hai, isliye ye window ke right side se bahar hai aur clip ho jayega.
> - **Baaki galat kyun hain:** *A, B, D* sabhi mein $10 \le x \le 50$ aur $10 \le y \le 50$ true hai (boundary par points `10, 50` andar hi maane jaate hain!).
> - **💡 Practice Hint:** Boundary equality (`<=`) ke saath points visible maane jaate hain!

---

## Topic 2: Cohen-Sutherland 2D Line Clipping Algorithm

### 🎯 Aasaan Definition
**Cohen-Sutherland Algorithm** ek super-smart line clipping method hai jo poori 2D plane ko **9 regions** mein baant kar har endpoint ko ek **4-bit Region Code (Outcode)** deta hai, taaki bina bekaar math kiye turant pata chal jaye ki line **poori andar** hai, **poori bahar** hai, ya **kaatni** padegi!
*Real-life example:* Jaise ek tik-tak-toe (`#` hashtag) board ke beech wale box ko khidki maan lo, aur aas-paas ke 8 boxes ko address code de do!

### 📖 Step-by-Step Explanation

#### Step 1: 4-Bit Region Code (`T B R L`) Samjho!
Har endpoint $(x, y)$ ko 4 bits ka code milta hai — **`Bit4 Bit3 Bit2 Bit1 = T B R L`**:
- **Bit 4 (`T` — Top):** `1` if $y > y_{wmax}$, else `0`
- **Bit 3 (`B` — Bottom):** `1` if $y < y_{wmin}$, else `0`
- **Bit 2 (`R` — Right):** `1` if $x > x_{wmax}$, else `0`
- **Bit 1 (`L` — Left):** `1` if $x < x_{wmin}$, else `0`

*(Window ke andar har point ka code **`0000`** hota hai!)*

#### Step 2: 3 Cases Check Karo (Bitwise Logic!)
Line ke dono endpoints $P_1$ aur $P_2$ ke codes `code1` aur `code2` nikalo:
1. **Case 1 — Trivial Accept (Poori Line Andar Hai):**
   - Condition: **`(code1 | code2) == 0000`** *(yaani dono endpoints `0000` hain)*
   - Action: Seedha accept karo aur draw karo! Koi calculation nahi!
2. **Case 2 — Trivial Reject (Poori Line Bahar Hai):**
   - Condition: **`(code1 & code2) != 0000`** *(Bitwise AND non-zero aaya!)*
   - Matlab dono points window ke **ek hi side bahar** hain (jaise dono Top `1xxx` ya dono Left `xxx1` mein hain).
   - Action: Seedha reject (discard) karo!
3. **Case 3 — Clip & Repeat (Na Accept, Na Reject):**
   - Condition: `code1` ya `code2` mein se kam se kam ek non-zero hai aur `code1 & code2 == 0000`.
   - Action: Jo endpoint bahar hai (non-zero code), uski `1` bit wali boundary se **intersection point** nikalo, bahar wale hisse ko kaat kar naye point se replace karo, aur Step 1–2 repeat karo!

#### Step 3: Intersection Formulas (Slope $m = \frac{y_2 - y_1}{x_2 - x_1}$):
- **Left ($x = x_{wmin}$) ya Right ($x = x_{wmax}$) boundary par:**
  $$y = y_1 + m (x_{boundary} - x_1)$$
- **Top ($y = y_{wmax}$) ya Bottom ($y = y_{wmin}$) boundary par:**
  $$x = x_1 + \frac{1}{m} (y_{boundary} - y_1)$$

**Chhota Example:**
- Window: $(0, 0)$ se $(10, 10)$.
- Line A: $P_1(-2, 12)$ aur $P_2(5, 15)$ $\rightarrow$ `code1` (`T=1, L=1`) = `1001`, `code2` (`T=1`) = `1000`.
  - Check AND: `1001 & 1000 = 1000 != 0000` $\rightarrow$ **Trivial Reject!** (Kyunki dono Top `y > 10` ke upar hain!)

### 🖼️ ASCII / Text Diagram: 9 Regions & TBRL Codes
```text
        x_wmin          x_wmax
   1001   |    1000       |   1010     (Top: y > y_wmax)
  --------+---------------+-------- y_wmax
   0001   |    0000       |   0010     (Inside Window = 0000)
          |  [ WINDOW ]   |
  --------+---------------+-------- y_wmin
   0101   |    0100       |   0110     (Bottom: y < y_wmin)
        (Left)         (Right)
```

### 💡 Shortcuts, Memory Tricks & "Confusing Points"
- **Desi Trick for Bits (`TBRL`):** **"Top Bottom Right Left"** — ya **"TaBLe"** (`T-B-R-L`)!
- **🔥 Sabse Bada Confusing Point (`AND` vs `OR`):**
  - **`OR == 0`** $\rightarrow$ **A**ccept (`OR` = **O**k, Andar!).
  - **`AND != 0`** $\rightarrow$ **R**eject!
  - **Catch:** Agar `code1 = 1000` (Top) aur `code2 = 0010` (Right), toh `code1 & code2 = 0000` aayega! Iska matlab ye nahi ki line accept ho gayi—woh **Case 3 (Clip)** mein jayegi (ho sakta hai diagonal line window ka kona kaat ke jaaye ya bahar se nikal jaaye!).

### 📝 Exam-Style MCQs (Topic 2)

**Q1. Cohen-Sutherland 2D line clipping mein agar ek line ke dono endpoints ke outcodes `1001` aur `0101` hain, toh is line ke saath kya hoga?**
- A) Trivially Accepted
- B) Trivially Rejected
- C) Clipping calculation karni padegi
- D) Line circle ban jayegi

> **✅ Sahi Option:** **B) Trivially Rejected**
> - **Kyun sahi hai:** Bitwise AND: `1001 & 0101 = 0001` (Left bit dono mein `1` hai!). Non-zero AND ka matlab dono endpoints window ke Left side (`x < x_wmin`) ke bahar hain, toh line kabhi window ko touch hi nahi karegi—Trivial Reject!
> - **Baaki galat kyun hain:**
>   - *A* tab hota jab dono `0000` hote (`OR == 0000`).
>   - *C* tab hota jab `AND == 0000` aata.
>   - *D* irrelevant hai.
> - **💡 Practice Hint:** Try karo: `code1 = 1000`, `code2 = 0010` par kya hoga? `AND = 0000`, `OR = 1010 != 0` $\rightarrow$ Case 3 (Intersection check karna padega)!

**Q2. Standard TBRL (Top, Bottom, Right, Left) convention mein ek point jo window ke Top-Right corner ke bahar ho ($x > x_{wmax}$ aur $y > y_{wmax}$), uska 4-bit region code kya hoga?**
- A) `0011`
- B) `1010`
- C) `0101`
- D) `1100`

> **✅ Sahi Option:** **B) `1010`**
> - **Kyun sahi hai:** `T=1` (kyunki $y > y_{wmax}$), `B=0`, `R=1` (kyunki $x > x_{wmax}$), `L=0` $\rightarrow$ `1010`.
> - **Baaki galat kyun hain:** *A* (`0011` = R aur L dono, jo impossible hai), *C* (`0101` = Bottom-Left), *D* (`1100` = Top aur Bottom dono, jo impossible hai).
> - **💡 Practice Hint:** Kabhi bhi `T` aur `B` ek saath `1` nahi ho sakte, aur na hi `R` aur `L` ek saath `1` ho sakte hain!

---

> **➡️ Agle Topic Ki Ore:** Lines ko kaatna toh aa gaya! Par agar ek **poora bhara hua Polygon (triangle, star, hexagon)** window ke bahar nikal raha ho aur hum use har edge par line clipping se kaatein, toh woh polygon khula (open) reh jayega aur color bahar leak ho jayega! Humein toh kaatne ke baad bhi ek **band (closed) polygon** chahiye! Iske liye hum padhenge **Sutherland-Hodgman** aur **Weiler-Atherton** Polygon Clipping: [03-Polygon-Clipping-Algorithms.md](./03-Polygon-Clipping-Algorithms.md).
