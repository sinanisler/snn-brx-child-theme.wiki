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





Here are **examples** that showcase all features of the animation library:

### 1. **Using `style_start-*` and `style_end-*`**
```html
<div data-animate="style_start-opacity:0, style_end-opacity:1, duration:2s">Fade In</div>
```
Fades in the element by animating its opacity from 0 to 1 over 2 seconds.

---

### 2. **Disabling ScrollTrigger with `scroll:false`**
```html
<div data-animate="x:100, opacity:0.5, scroll:false, duration:1.5s">Slide and Fade</div>
```
Plays the animation once without scroll interaction, sliding and fading the element.

---

### 3. **Position Offset with `x` and `y`**
```html
<div data-animate="x:50, y:-50, duration:1s">Diagonal Slide</div>
```
Slides the element diagonally by offsetting 50px right and 50px up.

---

### 4. **Opacity Animation with `o` or `opacity`**
```html
<div data-animate="o:0, opacity:1, duration:3s">Opacity Change</div>
```
Starts at 0 opacity and animates to fully visible over 3 seconds.

---

### 5. **Scale Animation with `s`**
```html
<div data-animate="s:0.5, duration:2s">Scale Up</div>
```
The element scales from half its size to full size in 2 seconds.

---

### 6. **Rotation Animation with `r`**
```html
<div data-animate="r:180, duration:2s">Rotate</div>
```
Rotates the element 180° over 2 seconds.

---

### 7. **Custom Rotation Axis with `axis`**
```html
<div data-animate="r:90, axis:X, duration:2s">Flip</div>
```
Flips the element along the X-axis by 90°.

---

### 8. **Custom `duration` and `delay`**
```html
<div data-animate="duration:1.5s, delay:0.5s, x:-100">Delayed Slide</div>
```
Delays the slide animation by 0.5 seconds and runs for 1.5 seconds.

---

### 9. **Split Text with `splittext`**
```html
<div data-animate="splittext:true, duration:2s, stagger:0.1">Animate Text</div>
```
Splits text into characters and animates each one with a 0.1s stagger.

---

### 10. **Using `trigger`, `start`, and `end`**
```html
<div data-animate="trigger:.section, start:top 75%, end:bottom 25%, x:100, duration:1.5s">Custom Trigger</div>
```
Starts when `.section` reaches 75% of the viewport and ends at 25%.

---

### 11. **Scroll Scrubbing with `scrub`**
```html
<div data-animate="x:100, scrub:true, duration:5s">Scrubbing</div>
```
Smoothly animates the element 100px horizontally as you scroll.

---

### 12. **Pinning with `pin`**
```html
<div data-animate="pin:true, duration:2s, x:200">Pinned Animation</div>
```
Pins the element in place while animating it 200px to the right.

---

### 13. **Showing Debug Markers with `markers`**
```html
<div data-animate="x:100, markers:true, duration:2s">Debug Markers</div>
```
Displays ScrollTrigger debug markers.

---

### 14. **Toggle CSS Class with `toggleClass`**
```html
<div data-animate="toggleClass:highlight, x:50, duration:1s">Toggle Class</div>
```
Adds the `highlight` class to the element during the animation.

---

### 15. **Adjusting `pinSpacing`**
```html
<div data-animate="pin:true, pinSpacing:false, duration:1s">No Pin Spacing</div>
```
Pins the element without adding additional spacing to its layout.

---

### 16. **Rebuild Animation on Refresh with `invalidateOnRefresh`**
```html
<div data-animate="invalidateOnRefresh:true, x:-100, duration:2s">Responsive Animation</div>
```
Rebuilds the animation on resize or page refresh for responsiveness.

---

### 17. **Immediate Render with `immediateRender`**
```html
<div data-animate="immediateRender:true, x:50, duration:1.5s">Immediate Start</div>
```
Ensures the animation starts rendering immediately upon definition.

---

### 18. **Using `startTime` for Timelines**
```html
<div data-animate="x:100, duration:1s, startTime:0.5s; opacity:0, duration:1s, startTime:1s">Timeline Control</div>
```
Sequences animations with precise start times for a timeline effect.

---

### 19. **Combining Multiple Features**
```html
<div data-animate="style_start-opacity:0, style_end-opacity:1, splittext:true, stagger:0.2, duration:2s">Complex Text</div>
```
Fades in text split into characters, staggering each with a 0.2s delay.

---

### 20. **Full Timeline with `;`**
```html
<div data-animate="x:100, duration:1s; opacity:0, duration:1s; s:1.5, duration:2s; r:360, duration:3s">Advanced Timeline</div>
```
Creates a complete timeline animation that moves, fades, scales, and rotates the element in sequence.

---


