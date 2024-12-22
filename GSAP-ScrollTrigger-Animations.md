### Animation Descriptions and Corresponding `data-animate` Values

---

### Example 1: **Basic Slide and Fade Animation**
- **What Happens**: The element slides from `(100px, 50px)` to its original position while fading in from 50% opacity to 100%.
- **Data Value**:
  ```plaintext
  x:100, y:50, o:0.5, start:top 90%, end:bottom 10%, scrub:true, markers:true
  ```

---

### Example 2: **Text Splitting with Staggered Fade-in**
- **What Happens**: The text is split into individual characters, which animate one by one with a staggered delay, sliding up 50px and fading in.
- **Data Value**:
  ```plaintext
  splittext:true, stagger:0.1, y:50, o:0, start:top 75%, end:bottom 25%
  ```

---

### Example 3: **Pinning an Element**
- **What Happens**: The section stays fixed (pinned) at the top of the viewport for 500px of scroll distance, creating a sticky effect. Debugging markers are also displayed.
- **Data Value**:
  ```plaintext
  pin:true, markers:true, start:top top, end:+=500
  ```

---

### Example 4: **Custom Rotation on Scroll**
- **What Happens**: The element rotates 360 degrees around the X-axis as the user scrolls. Smooth scrubbing is enabled for a gradual effect.
- **Data Value**:
  ```plaintext
  r:360, axis:X, start:top 80%, end:bottom 20%, scrub:true
  ```

---

### Example 5: **Custom Start and End Styles**
- **What Happens**: The element starts with 0 opacity and is scaled down to 50%. As the user scrolls, it fades to full opacity and scales back to its original size.
- **Data Value**:
  ```plaintext
  style_start-opacity:0, style_start-transform:scale(0.5), style_end-opacity:1, style_end-transform:scale(1), start:top 75%, end:bottom 25%
  ```

---

### Example 6: **Split Text with Rotation**
- **What Happens**: The text is split into characters, and each character rotates 180 degrees around the Y-axis while fading in. A staggered animation is applied for a sequential effect.
- **Data Value**:
  ```plaintext
  splittext:true, stagger:0.2, r:180, axis:Y, o:0, start:top 80%, end:bottom 20%, scrub:true
  ```

---

### Example 7: **Full Body Scroll Animation**
- **What Happens**: The entire page acts as the trigger. The element slides down 100px and fades in from 0 opacity to full opacity. Debugging markers are displayed.
- **Data Value**:
  ```plaintext
  trigger:body, x:0, y:100, o:0, start:top top, end:bottom bottom, scrub:true, markers:true
  ```

---

### Example 8: **Staggered Scale and Fade-in**
- **What Happens**: The text is split into characters, which fade in and scale up from 50% size to their original size. The animation occurs with a staggered delay for each character.
- **Data Value**:
  ```plaintext
  splittext:true, stagger:0.1, o:0, s:0.5, style_end-opacity:1, style_end-scale:1, start:top 90%, end:bottom 10%
  ```

---

### Example 9: **Horizontal Slide**
- **What Happens**: The element slides in horizontally from the left (-100px) to its original position as the user scrolls.
- **Data Value**:
  ```plaintext
  x:-100, start:top 75%, end:bottom 25%, scrub:true
  ```

---

### Example 10: **Pinning with a Toggle Class**
- **What Happens**: The element is pinned during scrolling, and a CSS class (`active`) is toggled when the animation starts. Debugging markers are displayed to help visualize the animation trigger points.
- **Data Value**:
  ```plaintext
  pin:true, toggleClass:active, markers:true, start:top top, end:+=400
  ```

---

These descriptions explain the behavior of each animation and how the `data-animate` values control the effects. You can adapt or combine these configurations to create unique animations!