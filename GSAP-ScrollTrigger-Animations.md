### Animation Descriptions and Corresponding `data-animate` Values






Attribute Key | Description
-- | --
style_start-* | CSS styles to apply at the start of the animation (e.g., style_start-opacity:0).
style_end-* | CSS styles to apply at the end of the animation (e.g., style_end-opacity:1).
scroll | ScrollTrigger is enabled by default but can be disabled with scroll:false. Plays the animation once.
x, y | Initial position offset for animation (e.g., x:100, y:-50).
o or opacity | Initial opacity value (e.g., o:0.5 or opacity:0.5).
s or scale | Initial scale value (e.g., s:0.8).
r or rotate | Rotation value in degrees (e.g., r:360).
axis | Rotation axis (X, Y, Z). Defaults to Z.
duration | Animation duration in seconds (e.g., duration:1.5s).
delay | Delay before the animation starts, in seconds (e.g., delay:0.5s).
splittext | Splits text into individual characters for animation (e.g., splittext:true or splittext:false).
stagger | Delay between animations of each character in splittext mode (e.g., stagger:0.2).
trigger | Element to trigger the animation. Specify body or an element selector (e.g., trigger:.myElement).
start | ScrollTrigger start position (e.g., start:top 80%).
end | ScrollTrigger end position (e.g., end:bottom 20%).
scrub | Scroll scrub behavior. Use true for smooth scrubbing or a duration value (e.g., scrub:true or scrub:1).
pin | Pin the element during the scroll. Use true to enable or specify a selector (e.g., pin:true or pin:#myElement).
markers | Show ScrollTrigger markers for debugging (e.g., markers:true).
toggleClass | CSS class to toggle during the animation (e.g., toggleClass:active).
pinSpacing | Defines pin spacing behavior. Options are margin, padding, or false (e.g., pinSpacing:false).
invalidateOnRefresh | Rebuilds the animation on refresh or resize. Automatically applied when scroll is enabled.
immediateRender | If true, animation starts rendering immediately when defined. Automatically applied when scroll is enabled.
startTime | Defines the start time for timeline animations when using multiple animations in a timeline.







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

### Example 2.1: **Text Splitting with Staggered Fade-in**

- Another stagger example animation starts a bit early. You dont want the animation to start late with stagger/splittext together that will only create problems and while finetuning your animation always use markers:true to see where aniamtion starts and ends.

```plaintext
splittext:true, stagger:0.1, y:50, o:0, start:top 80%, end:bottom 80%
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


---

### Example 11: **Scaling and Opacity Transition**
- **What Happens**: The element starts completely transparent and scaled down to 25%. It gradually scales up to full size and full opacity as you scroll.
- **Data Value**:
  ```plaintext
  style_start-opacity:0, style_start-transform:scale(0.25), style_end-opacity:1, style_end-transform:scale(1), start:top 80%, end:bottom 20%, scrub:true
  ```

---

### Example 12: **Color Transition**
- **What Happens**: The background color transitions from red to blue as the user scrolls.
- **Data Value**:
  ```plaintext
  style_start-background-color:red, style_end-background-color:blue, start:top 90%, end:bottom 10%, scrub:true
  ```

---

### Example 13: **Font Size and Letter Spacing Animation**
- **What Happens**: The text starts with a small font size and tight letter spacing. It grows in size and spreads out the letters during the scroll.
- **Data Value**:
  ```plaintext
  style_start-font-size:12px, style_start-letter-spacing:-2px, style_end-font-size:24px, style_end-letter-spacing:2px, start:top 75%, end:bottom 25%, scrub:true
  ```

---

### Example 14: **Border Radius Morphing**
- **What Happens**: The element starts with sharp corners (`0px` border radius) and morphs into a circular shape (`50%` border radius).
- **Data Value**:
  ```plaintext
  style_start-border-radius:0px, style_end-border-radius:50%, start:top 80%, end:bottom 20%, scrub:true
  ```

---

### Example 15: **3D Transformations**
- **What Happens**: The element starts rotated along the X-axis and slightly scaled down. It rotates back to its normal position and scales up to full size.
- **Data Value**:
  ```plaintext
  style_start-transform:rotateX(-45deg) scale(0.8), style_end-transform:rotateX(0deg) scale(1), start:top 85%, end:bottom 15%, scrub:true
  ```

---

### Example 16: **Opacity and Blur Effect**
- **What Happens**: The element fades in while becoming sharper (from `blur(10px)` to `blur(0px)`).
- **Data Value**:
  ```plaintext
  style_start-opacity:0, style_start-filter:blur(10px), style_end-opacity:1, style_end-filter:blur(0px), start:top 90%, end:bottom 10%, scrub:true
  ```

---

### Example 17: **Combination of Multiple Properties**
- **What Happens**: The element starts semi-transparent, scaled down, and rotated. It transitions to full opacity, full size, and its original rotation.
- **Data Value**:
  ```plaintext
  style_start-opacity:0.5, style_start-transform:scale(0.5) rotate(-15deg), style_end-opacity:1, style_end-transform:scale(1) rotate(0deg), start:top 80%, end:bottom 20%, scrub:true
  ```

---

### Example 18: **Height Expansion**
- **What Happens**: The element starts with a height of 0px and expands to its full height during scrolling.
- **Data Value**:
  ```plaintext
  style_start-height:0px, style_end-height:100%, start:top 85%, end:bottom 15%, scrub:true
  ```

---

### Example 19: **Skew Effect**
- **What Happens**: The element starts skewed and gradually corrects itself to a normal position.
- **Data Value**:
  ```plaintext
  style_start-transform:skew(10deg, 10deg), style_end-transform:skew(0deg, 0deg), start:top 75%, end:bottom 25%, scrub:true
  ```

---

### Example 20: **Multiple Text Animations**
- **What Happens**: Text is split into characters, and each character animates with a fade-in, scaling up, and color transition (from gray to black) with a staggered delay.
- **Data Value**:
  ```plaintext
  splittext:true, stagger:0.15, style_start-color:gray, style_start-transform:scale(0.5), style_end-color:black, style_end-transform:scale(1), o:0, start:top 85%, end:bottom 15%, scrub:true
  ```

---

### Example 21: **Shadow Effect Animation**
- **What Happens**: The box shadow of the element grows darker and more pronounced as you scroll.
- **Data Value**:
  ```plaintext
  style_start-box-shadow:0px 0px 0px rgba(0,0,0,0), style_end-box-shadow:10px 10px 20px rgba(0,0,0,0.5), start:top 80%, end:bottom 20%, scrub:true
  ```

---

### Example 22: **Width Expansion**
- **What Happens**: The element grows horizontally from `0%` to `100%` width.
- **Data Value**:
  ```plaintext
  style_start-width:0%, style_end-width:100%, start:top 75%, end:bottom 25%, scrub:true
  ```

---

### Example 24: **Rotation and Scaling Combination**
- **What Happens**: The element rotates 360 degrees while scaling up from 50% to 100%.
- **Data Value**:
  ```plaintext
  style_start-transform:rotate(0deg) scale(0.5), style_end-transform:rotate(360deg) scale(1), start:top 80%, end:bottom 20%, scrub:true
  ```

---

### Example 25: **Sequential Color Animation**
- **What Happens**: Text characters fade in sequentially while changing color from blue to black.
- **Data Value**:
  ```plaintext
  splittext:true, stagger:0.1, style_start-color:blue, style_end-color:black, start:top 85%, end:bottom 15%, scrub:true
  ```

---

### Example 26: **Vertical Flip Effect**
- **What Happens**: The element flips vertically from an upside-down position to its original state.
- **Data Value**:
  ```plaintext
  style_start-transform:rotateX(180deg), style_end-transform:rotateX(0deg), start:top 75%, end:bottom 25%, scrub:true
  ```

---

### Example 27: **Opacity and Grayscale Transition**
- **What Happens**: The element starts as grayscale and fades into full color.
- **Data Value**:
  ```plaintext
  style_start-filter:grayscale(100%), style_end-filter:grayscale(0%), start:top 90%, end:bottom 10%, scrub:true
  ```

---

### Example 28: **Parallax Scrolling**
- **What Happens**: The element moves slower than the scroll speed, creating a parallax effect.
- **Data Value**:
  ```plaintext
  x:0, y:50, style_start-transform:translateY(0px), style_end-transform:translateY(-100px), start:top 90%, end:bottom 10%, scrub:true
  ```

---

### Example 29: **Background Image Zoom**
- **What Happens**: The background image zooms in as the user scrolls.
- **Data Value**:
  ```plaintext
  style_start-background-size:100%, style_end-background-size:120%, start:top 85%, end:bottom 15%, scrub:true
  ```

---

### Example 30: **Multi-Axis Rotation**
- **What Happens**: The element rotates along both the X and Y axes during scrolling.
- **Data Value**:
  ```plaintext
  style_start-transform:rotateX(0deg) rotateY(0deg), style_end-transform:rotateX(360deg) rotateY(360deg), start:top 80%, end:bottom 20%, scrub:true
  ```

---

