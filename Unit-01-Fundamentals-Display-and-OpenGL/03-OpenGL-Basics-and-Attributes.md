# 🧑‍💻 Unit I — Part 3: Introduction to Computer Graphics & OpenGL

> **Pichle Topic Se Connection:** Ab tak humne dekha ki monitor kaise pixels dikhata hai. Par har monitor aur graphics card alag company ka hota hai (NVIDIA, AMD, Intel). Agar aapko har hardware ke liye alag code likhna pade toh zindagi nikal jaye! Isiliye bana **OpenGL** — ek common bhasha jo har OS aur graphics card par chalti hai. Chalo iske coordinate frames, drawing functions, state variables, aur attributes ko ekdam aasaan bhasha mein samajhte hain!

---

## Topic 1: History, Intro to OpenGL & Coordinate Reference Frames

### 🎯 Aasaan Definition
- **OpenGL (Open Graphics Library):** Ek cross-platform **Software API (functions ka collection)** hai jo 2D aur 3D graphics banane ke liye CPU aur GPU ke beech bridge ka kaam karta hai. *(Ye koi programming language nahi hai, balki C/C++ mein use hone wali library hai!)*
- **Coordinate Reference Frame:** Ek map/graph system jisse hum batate hain ki koi point ya object kahan rakha hai (`(x, y)` ya `(x, y, z)`).

### 📖 Step-by-Step Explanation
1. **OpenGL Architecture (3 Libraries ka Combo):**
   - **GL (Core OpenGL):** Basic drawing (`glBegin`, `glVertex2i`, `glColor3f`) — har function `gl` se shuru hota hai.
   - **GLU (OpenGL Utility Library):** Thode ready-made helper functions (jaise camera set karna, 2D window set karna `gluOrtho2D`) — `glu` se shuru hota hai.
   - **GLUT (OpenGL Utility Toolkit):** Window kholne, keyboard/mouse events handle karne ke liye (`glutInit`, `glutCreateWindow`) — `glut` se shuru hota hai.
2. **OpenGL Function Naming Trick (Exam mein aata hai!):**
   - Format: `glFunctionName<Number><Type>[v]()`
   - Example: **`glVertex2i(x, y)`** $\rightarrow$ `2` arguments, `i` = integer.
   - Example: **`glVertex3f(x, y, z)`** $\rightarrow$ `3` arguments, `f` = float.
   - Example: **`glVertex2iv(arr)`** $\rightarrow$ `v` = vector/array pass kiya hai!
3. **Coordinate Reference Frames (Duniya se Screen Tak):**
   - **Modeling Coordinates (Local):** Ek car ke pahiye ka apna center `(0,0)`.
   - **World Coordinates (WC):** Poori game duniya jahan car, road, ped sab rakhe hain (Cartesian coordinates).
   - **Normalized Device Coordinates (NDC):** Screen-independent range `[-1, +1]` (OpenGL clip space).
   - **Device / Screen Coordinates:** Asli monitor ke pixels `(0,0)` se `(Width, Height)`.
4. **Specifying a 2-D World-Coordinate Reference Frame in OpenGL:**
   - OpenGL ko batane ke liye ki hamari 2D duniya kahan se kahan tak hai (`xmin` se `xmax`, `ymin` se `ymax`), hum **Projection Matrix** use karte hain:
   ```c
   glMatrixMode(GL_PROJECTION); // Bataya ki ab projection/window set kar rahe hain
   glLoadIdentity();            // Purani settings reset (identity matrix)
   gluOrtho2D(0.0, 200.0, 0.0, 150.0); // X: 0..200, Y: 0..150 ki 2D duniya
   ```

### 🖼️ ASCII / Text Diagram: OpenGL Libraries & 2D World Setup
```text
+-------------------------------------------------------+
|   Your C/C++ Program                                  |
|     |--> glut...()  : Window & Mouse/Keyboard (GLUT)  |
|     |--> glu...()   : Camera & gluOrtho2D (GLU)       |
|     |--> gl...()    : Drawing & Colors (Core GL)      |
+-------------------------+-----------------------------+
                          v
           [ GPU / Graphics Hardware ] ---> Screen
```

### 📝 Exam-Style MCQs (Topic 1)

**Q1. OpenGL mein 2D world-coordinate reference frame (clipping window) set karne ke liye kaunsa GLU function use hota hai?**
- A) `glViewport2D()`
- B) `gluOrtho2D(xmin, xmax, ymin, ymax)`
- C) `glutInitDisplayMode()`
- D) `glVertex2f()`

> **✅ Sahi Option:** **B) `gluOrtho2D(xmin, xmax, ymin, ymax)`**
> - **Kyun sahi hai:** `gluOrtho2D` ek orthographic 2D projection matrix banata hai jo `xmin..xmax` aur `ymin..ymax` ko screen ke viewport par map karta hai.
> - **Baaki galat kyun hain:**
>   - *A* jaisa koi function nahi (`glViewport` 4 args leta hai aur screen pixels set karta hai, world coords nahi).
>   - *C* display buffers (RGB/single/double) set karta hai.
>   - *D* ek point (vertex) specify karta hai.
> - **💡 Practice Hint:** Yaad rakho `gluOrtho2D` call karne se pehle `glMatrixMode(GL_PROJECTION)` aur `glLoadIdentity()` zaroor likhte hain!

**Q2. Function `glVertex3fv(v)` ke naam mein `3`, `f`, aur `v` ka kya matlab hai?**
- A) 3D integer value
- B) 3 coordinates, float type, vector (array) ke form mein
- C) 3 vertices, fast mode, vertical
- D) 3 lines, fill mode, view

> **✅ Sahi Option:** **B) 3 coordinates, float type, vector (array) ke form mein**
> - **Kyun sahi hai:** OpenGL naming standard mein `3` = dimensions (x,y,z), `f` = GLfloat, `v` = pointer/array (vector).
> - **Baaki galat kyun hain:** *A* mein integer (`i`) hota; *C* aur *D* banaye hue galat matlab hain.
> - **💡 Practice Hint:** `b`=byte, `s`=short, `i`=int, `f`=float, `d`=double, `ub`=unsigned byte!

---

## Topic 2: OpenGL Point, Line & Polygon Fill-Area Functions

### 🎯 Aasaan Definition
OpenGL mein har shape points (**Vertices**) se banti hai. Hum `glBegin(MODE)` aur `glEnd()` ke beech vertices likh kar batate hain ki un dots se **points, lines, ya bhare hue polygons** banane hain.

### 📖 Step-by-Step Explanation
1. **OpenGL Point Functions:**
   ```c
   glBegin(GL_POINTS);
       glVertex2i(50, 100);
       glVertex2i(75, 150);
   glEnd();
   ```
   - Har `glVertex` ek alag dot draw karta hai.

2. **OpenGL Line Functions (3 Modes — Bahut Important!):**
   - **`GL_LINES`:** Har 2 vertices ko jod kar **alag-alag (disconnected) lines** banata hai. Agar 4 points (P1, P2, P3, P4) hain toh lines hongi: `P1-P2` aur `P3-P4`. (Odd point chhoot jaata hai!)
   - **`GL_LINE_STRIP`:** Ek ke baad ek **connected polyline** banata hai (`P1-P2`, `P2-P3`, `P3-P4`), par close nahi karta.
   - **`GL_LINE_LOOP`:** `GL_LINE_STRIP` jaisa hi, bas last point ko first point (`P4-P1`) se jod kar **band (closed) shape** bana deta hai!

3. **OpenGL Polygon Fill-Area Functions:**
   - **`GL_POLYGON`:** Ek single convex filled polygon banata hai (`P1-P2-P3-P4-...-P1`).
   - **`GL_TRIANGLES`:** Har 3 vertices ka ek alag triangle (`(P1,P2,P3)`, `(P4,P5,P6)`).
   - **`GL_TRIANGLE_STRIP` / `GL_TRIANGLE_FAN`:** Connected triangles jo vertices share karte hain (memory bachti hai!).
   - **`GL_QUADS` / `GL_QUAD_STRIP`:** 4-sided filled shapes (rectangles/quadrilaterals).
   - **`glRecti(x1, y1, x2, y2)` (ya `glRectf`):** Seedha filled rectangle banane ka shortcut (bina `glBegin/glEnd` ke!).
   - *Rule:* OpenGL mein filled polygon **Convex** aur **Planar** (ek hi plane par) hona chahiye aur edges aapas mein cross na karein.

### 🖼️ ASCII / Text Diagram: Line Modes with 4 Vertices (P1, P2, P3, P4)
```text
   GL_LINES              GL_LINE_STRIP           GL_LINE_LOOP
  P1       P3             P1       P3             P1-------P3
   |       |              |      / |              |        |
   |       |              |     /  |              |        |
  P2       P4             P2---/   P4             P2-------P4
  (2 alag lines)          (Jud gayi, khuli)       (Poora band loop)
```

### 📝 Exam-Style MCQs (Topic 2)

**Q1. Agar aapne `glBegin(GL_LINES)` ke andar 5 vertices diye hain, toh screen par kitni lines draw hongi?**
- A) 5 lines
- B) 4 lines
- C) 2 lines (aur 5th vertex ignore ho jayega)
- D) 1 closed pentagon

> **✅ Sahi Option:** **C) 2 lines (aur 5th vertex ignore ho jayega)**
> - **Kyun sahi hai:** `GL_LINES` pairs mein kaam karta hai: `(V1,V2)` aur `(V3,V4)`. 5th vertex ke paas partner nahi hai toh woh ignore ho jaata hai.
> - **Baaki galat kyun hain:**
>   - *A* aur *B* (`GL_LINE_STRIP` mein 4 lines aur `GL_LINE_LOOP` mein 5 lines banti hain, `GL_LINES` mein nahi).
>   - *D* `GL_POLYGON` ya `GL_LINE_LOOP` se banta.
> - **💡 Practice Hint:** 5 vertices mein `GL_LINE_STRIP` = 4 segments, `GL_LINE_LOOP` = 5 segments, `GL_LINES` = 2 segments!

**Q2. Kaunsa OpenGL function bina `glBegin()` aur `glEnd()` ke seedha ek filled rectangle draw karta hai?**
- A) `glBegin(GL_QUADS)`
- B) `glRectf(x1, y1, x2, y2)`
- C) `glLineLoop()`
- D) `glBox2D()`

> **✅ Sahi Option:** **B) `glRectf(x1, y1, x2, y2)`**
> - **Kyun sahi hai:** `glRect*` ek standalone OpenGL function hai jo diagonal opposite corners `(x1,y1)` aur `(x2,y2)` lekar direct filled rectangle draw karta hai.
> - **Baaki galat kyun hain:** *A* ko `glBegin/glEnd` ke andar likhna zaroori hai; *C* aur *D* exist nahi karte.
> - **💡 Practice Hint:** Yaad rakho OpenGL polygons ko best aur fast render karne ke liye **Convex** hona zaroori hai (Concave polygon mein galat fill aa sakta hai).

---

## Topic 3: OpenGL Display Lists & State Variables

### 🎯 Aasaan Definition
- **Display List:** Ek pre-compiled (pehle se ready karke GPU memory mein save kiya hua) OpenGL commands ka packet, jise jab chahe ek single call se baar-baar draw kar sakte hain!
  *Real-life example:* Jaise WhatsApp pe ek lamba message baar-baar type karne ke bajaye **Copy-Paste** ya **Saved Template** rakh lena!
- **State Variables:** OpenGL ek **State Machine** ki tarah kaam karta hai. Jo settings tum ek baar ON/set kar dete ho (jaise Red color, line width = 5), woh tab tak waisi hi rehti hain jab tak tum unhe khud change na karo!
  *Real-life example:* Ghar ke light switch ki tarah—ek baar FAN ON kar diya, toh woh tab tak chalta rahega jab tak tum OFF na karo.

### 📖 Step-by-Step Explanation
1. **OpenGL Display Lists Kaise Use Karte Hain?**
   - Step 1: Ek unique ID lo: `GLuint listID = glGenLists(1);`
   - Step 2: List record karna shuru karo: `glNewList(listID, GL_COMPILE);` (ya `GL_COMPILE_AND_EXECUTE` agar saath-saath draw bhi karna ho).
   - Step 3: Saare drawing commands likho (`glBegin...glEnd`).
   - Step 4: Recording band karo: `glEndList();`
   - Step 5: Jab bhi screen par chahiye, bas call karo: `glCallList(listID);` — Super fast! (Useful for repeated trees, wheels, buildings).

2. **OpenGL State Variables Kaise Kaam Karte Hain?**
   - **Setting state:** `glColor3f(1, 0, 0);` (Ab se sab Red banega), `glPointSize(5.0);`, `glLineWidth(3.0);`.
   - **Enable/Disable features:** `glEnable(GL_LINE_STIPPLE);` / `glDisable(GL_LINE_STIPPLE);`.
   - **Querying (Check karna ki abhi kya state hai):** `glGetIntegerv(...)`, `glGetFloatv(...)`, `glIsEnabled(...)`.

### 🖼️ ASCII / Text Diagram: Display List Workflow
```text
[1. glGenLists(1)] -> ID=101
[2. glNewList(101, GL_COMPILE)] -> [Draw Car Commands] -> [3. glEndList()]
                                                                |
                                            (Saved in GPU memory!)
[Frame 1..1000] ---> Call glCallList(101) ---> Car turant draw! (No re-parsing!)
```

### 📝 Exam-Style MCQs (Topic 3)

**Q1. Agar tum ek complex 3D ped (tree) ko forest mein 500 baar alag-alag jagah draw karna chahte ho, toh performance badhane ke liye OpenGL ka kaunsa feature best hai?**
- A) `GL_POINTS`
- B) OpenGL Display Lists (`glNewList` / `glCallList`)
- C) `glGetFloatv`
- D) `gluOrtho2D`

> **✅ Sahi Option:** **B) OpenGL Display Lists (`glNewList` / `glCallList`)**
> - **Kyun sahi hai:** Display list commands ko ek baar compile karke cache kar leti hai, jisse `glCallList()` ke zariye 500 baar draw karna bahut fast ho jaata hai.
> - **Baaki galat kyun hain:** *A* sirf dots draw karta hai, *C* state variable ki value padhta hai, aur *D* 2D projection window set karta hai.
> - **💡 Practice Hint:** `GL_COMPILE` sirf save karta hai; `GL_COMPILE_AND_EXECUTE` save karne ke saath-saath pehli baar draw bhi karta hai.

**Q2. Agar aapne `glColor3f(1.0, 0.0, 0.0)` likh kar ek triangle banaya, aur phir bina `glColor` badle ek square banaya, toh square kis rang ka hoga?**
- A) Default White
- B) Black
- C) Red (kyunki color ek OpenGL State Variable hai)
- D) Error aayega

> **✅ Sahi Option:** **C) Red (kyunki color ek OpenGL State Variable hai)**
> - **Kyun sahi hai:** OpenGL ek state machine hai; current color state tab tak Red rahegi jab tak naya `glColor*` call na ho.
> - **Baaki galat kyun hain:** *A, B, D* galat hain kyunki state reset nahi hoti har shape ke baad.
> - **💡 Practice Hint:** kisi feature ki current state jaanne ke liye `glGetBooleanv`, `glGetIntegerv`, `glGetFloatv` use hote hain.

---

## Topic 4: Color & Grayscale, OpenGL Color Functions

### 🎯 Aasaan Definition
- **Color (RGB/RGBA):** Har color ko Red, Green, Blue (aur transparency ke liye Alpha `A`) ke mixture se dikhana.
- **Grayscale:** Sirf Black se White ke beech ke gray shades dikhana—jahan **$R = G = B$** hota hai!
  *Real-life example:* Color photo = RGB; Purani Black & White movie = Grayscale!

### 📖 Step-by-Step Explanation
1. **RGB Mode vs Color-Index Mode:**
   - **RGB / RGBA Mode (Modern & Standard):** Har pixel seedha apna R, G, B (0.0 se 1.0, ya 0 se 255) store karta hai. `Alpha (A)` = opacity (`1.0` matlab solid, `0.0` matlab poori tarah transparent).
   - **Color-Index Mode (Purana, Kam Memory):** Frame buffer mein poora RGB nahi, sirf ek chhota index number (`0, 1, 2...`) store hota hai jo ek **Color Lookup Table (CLUT / Palette)** se asli color uthata hai.
2. **Grayscale Logic:**
   - `glColor3f(0.0, 0.0, 0.0)` $\rightarrow$ **Black**
   - `glColor3f(0.5, 0.5, 0.5)` $\rightarrow$ **Medium Gray**
   - `glColor3f(1.0, 1.0, 1.0)` $\rightarrow$ **White**
3. **Important OpenGL Color Functions:**
   - **`glColor3f(R, G, B)`:** Drawing color set karta hai (range `0.0` to `1.0`).
   - **`glColor3ub(R, G, B)`:** Unsigned byte mein color (range `0` to `255`).
   - **`glColor4f(R, G, B, A)`:** Transparency (Alpha) ke saath color.
   - **`glClearColor(R, G, B, A)`:** Background color set karta hai (sirf set karta hai!).
   - **`glClear(GL_COLOR_BUFFER_BIT)`:** Asli mein screen ko `glClearColor` wale rang se saaf (fill) karta hai!

### 📝 Exam-Style MCQs (Topic 4)

**Q1. OpenGL mein agar aapko background color set karke screen saaf karni ho, toh kaunse do functions ka pair use hoga?**
- A) `glColor3f()` aur `glEnd()`
- B) `glClearColor()` aur `glClear(GL_COLOR_BUFFER_BIT)`
- C) `glIndexi()` aur `glFlush()`
- D) `glPointSize()` aur `glClear()`

> **✅ Sahi Option:** **B) `glClearColor()` aur `glClear(GL_COLOR_BUFFER_BIT)`**
> - **Kyun sahi hai:** `glClearColor` sirf state variable mein background rang save karta hai, aur `glClear(GL_COLOR_BUFFER_BIT)` screen ke color buffer ko us rang se fill/clear karta hai.
> - **Baaki galat kyun hain:**
>   - *A* drawing color set karta hai, background nahi.
>   - *C* Color-Index mode ka function hai.
>   - *D* point ka size badalta hai.
> - **💡 Practice Hint:** `glColor3f(0.7, 0.7, 0.7)` kya banayega? Kyunki $R=G=B$, ye **Light Gray** shade banayega!

**Q2. `glColor4f(1.0, 0.0, 0.0, 0.5)` mein chautha argument `0.5` kya darshata hai?**
- A) Brightness
- B) Alpha (Opacity / Transparency — 50% transparent)
- C) Line Width
- D) Z-coordinate

> **✅ Sahi Option:** **B) Alpha (Opacity / Transparency — 50% transparent)**
> - **Kyun sahi hai:** RGBA mein A ka matlab Alpha hota hai (`0.0` = invisible, `1.0` = completely solid/opaque).
> - **Baaki galat kyun hain:** *A, C, D* alpha ke meanings nahi hain.
> - **💡 Practice Hint:** Blending/transparency dekhne ke liye `glEnable(GL_BLEND)` karna padta hai.

---

## Topic 5: Point, Line & Character Attributes (aur unke OpenGL Functions)

### 🎯 Aasaan Definition
**Attribute** kisi primitive (Point, Line, ya Text) ke **dikhne ka style** hota hai—jaise dot kitna mota hai, line dashed hai ya solid, aur text ka font/size kya hai.
*Real-life example:* Jaise MS Word mein "Text" likhna primitive hai, par usko **Bold, Red, Size 20, Dashed Underline** banana uske **Attributes** hain!

### 📖 Step-by-Step Explanation

1. **Point Attributes & OpenGL Functions:**
   - Main attributes: **Color** aur **Size** (diameter in pixels).
   - **`glPointSize(GLfloat size);`** — Default size `1.0` hota hai. Example: `glPointSize(5.0);` se mota 5×5 pixel dot banega. *(Note: `glBegin` se pehle call karna hota hai!)*

2. **Line Attributes & OpenGL Functions:**
   - Main attributes: **Type** (Solid, Dashed, Dotted), **Width** (motai), **Cap/Join** (corners), **Color**.
   - **`glLineWidth(GLfloat width);`** — Line ki motai (default `1.0`).
   - **Line Stipple (Dashed/Dotted lines):**
     1. Pehle ON karo: `glEnable(GL_LINE_STIPPLE);`
     2. Pattern set karo: `glLineStipple(GLint factor, GLushort pattern);`
        - `pattern`: 16-bit hex number (e.g., `0x00FF` matlab 8 bits OFF, 8 bits ON $\rightarrow$ dashed line!).
        - `factor`: Har bit kitni baar repeat hogi (multiplier, default `1`).
     3. Kaam hone par OFF karo: `glDisable(GL_LINE_STIPPLE);`

3. **Character (Text) Attributes & OpenGL Functions:**
   - Text dikhane ke do tareeke hain:
     - **Bitmap Font (Raster):** Fast, fixed pixel size (zoom karne pe phat sakta hai). Function: `glutBitmapCharacter(font, ch)` (jaise `GLUT_BITMAP_TIMES_ROMAN_24`). Position set karne ke liye **`glRasterPos2i(x, y)`** use hota hai!
     - **Stroke Font (Vector / Polyline):** Lines aur curves se bana text—bina phate kitna bhi rotate aur zoom kar sakte hain! Function: `glutStrokeCharacter(font, ch)` (jaise `GLUT_STROKE_ROMAN`).
   - Attributes: Font style, Size, Color, Orientation (upright/slanted), Spacing.

### 🖼️ ASCII / Text Diagram: Line Stipple Pattern (`0x00FF`, factor=1)
```text
Hex:    0      0      F      F
Bits: 0000   0000   1111   1111   (Right-to-left / LSB first read hota hai!)
Line: ____   ____   ----   ----   (8 pixels ON, 8 pixels OFF -> Dashed Line)
```

### 💡 Shortcuts, Memory Tricks & "Confusing Points"
- **Bitmap Font vs Stroke Font:**
  - **Bitmap (`glutBitmapCharacter`):** Fast, pixel grid par fixed size, `glRasterPos*` se place hota hai, rotate/scale nahi hota easily.
  - **Stroke (`glutStrokeCharacter`):** Lines se bana hai, rotate/scale/zoom bilkul smooth hota hai (transformations apply hote hain).
- **Important Rule:** `glPointSize()` aur `glLineWidth()` ko kabhi bhi `glBegin()` aur `glEnd()` ke **andar nahi**, hamesha **bahar (pehle)** likhte hain!

### 📝 Exam-Style MCQs (Topic 5)

**Q1. OpenGL mein dashed ya dotted line banane ke liye kaunsa function aur enable flag use hota hai?**
- A) `glEnable(GL_LINE_DASH)` aur `glDashLine()`
- B) `glEnable(GL_LINE_STIPPLE)` aur `glLineStipple(factor, pattern)`
- C) `glPointSize()` aur `glLineWidth()`
- D) `glLinePattern()` aur `glBegin(GL_DASH)`

> **✅ Sahi Option:** **B) `glEnable(GL_LINE_STIPPLE)` aur `glLineStipple(factor, pattern)`**
> - **Kyun sahi hai:** OpenGL mein line patterns ko **Line Stippling** kehte hain; iske liye `GL_LINE_STIPPLE` enable karke 16-bit pattern dena hota hai.
> - **Baaki galat kyun hain:**
>   - *A* aur *D* mein banaye hue nakli functions hain jo OpenGL mein exist nahi karte.
>   - *C* sirf point aur line ki thickness (motai) badalta hai, pattern nahi.
> - **💡 Practice Hint:** `pattern = 0xAAAA` (binary `10101010...`) kis tarah ki line banayega? **Dotted line** (1 ON, 1 OFF)!

**Q2. Agar aapko text ko rotate aur zoom (scale) karna hai bina phate (jaggies ke), toh kaunsa GLUT character function use karoge?**
- A) `glutBitmapCharacter()`
- B) `glutStrokeCharacter()`
- C) `glRasterPos2i()`
- D) `glPointSize()`

> **✅ Sahi Option:** **B) `glutStrokeCharacter()`**
> - **Kyun sahi hai:** Stroke characters line segments (geometry) se bante hain, isliye unpar 2D/3D rotation aur scaling smoothly kaam karti hai.
> - **Baaki galat kyun hain:**
>   - *A (`glutBitmapCharacter`)* pixel bitmap hota hai, isko transform (rotate) nahi kar sakte aur scale karne pe pixelate ho jaata hai.
>   - *C* sirf bitmap text ki starting position set karta hai.
>   - *D* points ke liye hai.
> - **💡 Practice Hint:** Bitmap text se pehle hamesha `glRasterPos2f(x, y)` likhna padta hai taaki OpenGL ko pata chale screen par text kahan start karna hai.

---

> **🎉 Unit I Complete!** Mubarak ho! Humne Computer Graphics ki buniyaad, Display Hardware (VDU, Raster vs Random, Frame Buffer), aur OpenGL ke saare basics aur attributes complete kar liye!
>
> **➡️ Agle Unit Ki Ore (Unit II):** Ab hum OpenGL ke parde ke peeche jhaankenge! Jab hum likhte hain `glBegin(GL_LINES)`, toh computer andar hi andar kaise decide karta hai ki **kaunse exact pixels ON karne hain** (DDA, Bresenham, Circle, Ellipse, Polygon Fill), aur phir shapes ko **move, rotate, aur bada-chhota** kaise karta hai! Chalo chalte hain [Unit II — Part 1: DDA & Bresenham Line Drawing](../Unit-02-Rasterization-and-2D-Transformations/01-Line-Drawing-DDA-and-Bresenham.md).
