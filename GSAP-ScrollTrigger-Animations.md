### Animation Descriptions and Corresponding `data-animate` Values





.


Attribute Key | Description
-- | --
style_start-* | CSS styles to apply at the start of the animation (e.g., style_start-opacity:0).
style_end-* | CSS styles to apply at the end of the animation (e.g., style_end-opacity:1).
. |  Not just [native css](https://www.w3schools.com/cssref/index.php) but all the [javascript style css objects](https://codepen.io/sinanisler/pen/XJrzqoY)  should work fine with style_start and style_end I made some test all the basics ones I tested worked. Like; fontSize, borderWidth, borderColor, backgroundColor ...etc
. | and you dont have to use style_start if you dont want to you just use the style_end and initial state of your dom will be your style_start automaticly. Personaly I do this most of the time I set all the starting css styles with bricks and only animate to style_end thats it.
. | .
scroll | ScrollTrigger is enabled by default but can be disabled with **scroll:false**. Plays the animation once.
x, y | Initial position offset for animation (e.g., x:100, y:-50).
o or opacity | Initial opacity value (e.g., o:0.5 or opacity:0.5).
s or scale | Initial scale value (e.g., s:0.8).
r or rotate | Rotation value in degrees (e.g., r:360).
style_start-backgroundPosition | Can be used for background position start and end.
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



> [!CAUTION]  
> **IT SHOULD BE CLEAR ALREADY BUT JUST IN CASE ::: DO NOT ENABLE GSAP SETTING IF YOU ALREADY HAVE ANOTHER GSAP or ANIMATION PLUGIN INSTALLED !**



Here are **examples** that showcase all features of the animation library:

###  **Using `style_start-*` and `style_end-*`**
```html
style_start-opacity:0, style_end-opacity:1, duration:2s
```
Fades in the element by animating its opacity from 0 to 1 over 2 seconds.

---

###  **Disabling ScrollTrigger with `scroll:false`**
```html
x:100, opacity:0.5, scroll:false, duration:1.5s
```
Plays the animation once without scroll interaction, sliding and fading the element.

---

###  **Position Offset with `x` and `y`**
```html
x:50, y:-50, duration:1s
```
Slides the element diagonally by offsetting 50px right and 50px up.

---

###  **Opacity Animation with `o` or `opacity`**
```html
o:0, opacity:1, duration:3s
```
Starts at 0 opacity and animates to fully visible over 3 seconds.

---

###  **Scale Animation with `s`**
```html
s:0.5, duration:2s
```
The element scales from half its size to full size in 2 seconds.

---

### **Rotation Animation with `r`**
```html
r:180, duration:2s
```
Rotates the element 180° over 2 seconds.

---

###  **Custom Rotation Axis with `axis`**
```html
r:90, axis:X, duration:2s
```
Flips the element along the X-axis by 90°.

---

###  **Custom `duration` and `delay`**
```html
duration:1.5s, delay:0.5s, x:-100
```
Delays the slide animation by 0.5 seconds and runs for 1.5 seconds.

---

###  **Split Text with `splittext`**
```html
splittext:true, duration:2s, stagger:0.1
```
Splits text into characters and animates each one with a 0.1s stagger.

---

###  **Using `trigger`, `start`, and `end`**
```html
trigger:.section, start:top 75%, end:bottom 25%, x:100, duration:1.5s
```
Starts when `.section` reaches 75% of the viewport and ends at 25%.

---

###  **Scroll Scrubbing with `scrub`**
```html
x:100, scrub:true, duration:5s
```
Smoothly animates the element 100px horizontally as you scroll.

---

###  **Pinning with `pin`**
```html
pin:true, duration:2s, x:200
```
Pins the element in place while animating it 200px to the right.

---

### **Showing Debug Markers with `markers`**
```html
x:100, markers:true, duration:2s
```
Displays ScrollTrigger debug markers.

---

###  **Toggle CSS Class with `toggleClass`**
```html
toggleClass:highlight, x:50, duration:1s
```
Adds the `highlight` class to the element during the animation.

---

###  **Adjusting `pinSpacing`**
```html
pin:true, pinSpacing:false, duration:1s
```
Pins the element without adding additional spacing to its layout.

---

###  **Rebuild Animation on Refresh with `invalidateOnRefresh`**
```html
invalidateOnRefresh:true, x:-100, duration:2s
```
Rebuilds the animation on resize or page refresh for responsiveness.

---

###  **Immediate Render with `immediateRender`**
```html
immediateRender:true, x:50, duration:1.5s
```
Ensures the animation starts rendering immediately upon definition.

---

###  **Using `startTime` for Timelines**
```html
x:100, duration:1s, startTime:0.5s; opacity:0, duration:1s, startTime:1s
```
Sequences animations with precise start times for a timeline effect.

---

### **Combining Multiple Features**
```html
style_start-opacity:0, style_end-opacity:1, splittext:true, stagger:0.2, duration:2s
```
Fades in text split into characters, staggering each with a 0.2s delay.

---

### **Full Timeline with `;`**
```html
x:100, duration:1s; opacity:0, duration:1s; s:1.5, duration:2s; r:360, duration:3s
```
Creates a complete timeline animation that moves, fades, scales, and rotates the element in sequence.

---

