### Animation Descriptions and Corresponding `data-animate` Values


[Check the youtube playlist for tutorials.](https://www.youtube.com/watch?v=PssxfHxDdmY&list=PLEEetjPxkno-c1se45EUmt4jfIUE3yQ-f)



.

 
 
# Main `data-animate` Properties

| **Property**          | **Description**                                                                                          | **Example Value**        |
|-----------------------|----------------------------------------------------------------------------------------------------------|--------------------------|
| `style_start-*`       | Initial CSS styles applied before the animation starts. Replace `*` with the CSS property name. All JavaScript style CSS objects work (e.g., `fontSize`, `borderWidth`, `backgroundColor`). You can set these dynamically. If omitted, the element’s initial DOM state will be used as `style_start`. | `style_start-fontSize:20px`  |
| `style_end-*`         | Final CSS styles applied after the animation ends. Replace `*` with the CSS property name. Works with any valid JavaScript CSS style property. | `style_end-color:blue`   |
| `scroll:false`        | Disables scroll-based triggers, making the animation play only on manual or programmatic triggers.       | `scroll:false`           |
| `splittext`           | Splits the element’s text into characters wrapped in spans, enabling animations per character.            | `splittext:true`         |
| `start`               | Defines the start point of the scroll-triggered animation in ScrollTrigger format.                       | `start:'top 60%'`        |
| `end`                 | Defines the end point of the scroll-triggered animation in ScrollTrigger format.                         | `end:'bottom 40%'`       |
| `x`                   | Defines the horizontal translation distance in pixels. Positive values move right, negative move left.   | `x:100`                  |
| `y`                   | Defines the vertical translation distance in pixels. Positive values move down, negative move up.        | `y:-50`                  |
| `o`, `opacity`        | Specifies the opacity of the element. Values range from `0` (transparent) to `1` (fully visible).         | `o:0.5` or `opacity:0.8` |
| `s`, `scale`          | Sets the scale of the element. Values below `1` shrink the element, and values above `1` enlarge it.      | `s:1.5` or `scale:0.8`   |
| `r`, `rotate`         | Defines the rotation of the element in degrees. Positive values rotate clockwise, negative counterclockwise. | `r:90` or `rotate:-45`   |
| `duration`            | Duration of the animation in seconds.                                                                    | `duration:2s`            |
| `delay`               | Delay before the animation starts, in seconds.                                                           | `delay:0.5s`             |
| `stagger`             | Time delay between the animations of child elements when `splittext` is used.                            | `stagger:0.2`            |
| `scroll`              | Enables or disables scroll-triggered animation. Use `true` to enable scroll-based triggers.              | `scroll:true`            |
| `trigger`             | Specifies whether the animation is manually triggered (e.g., via a button or link).                     | `trigger:true`           |
| `scrub`               | Determines whether the animation is scrubbed (linked to the scroll progress). Can be `true`, `false`, or a number indicating scrub delay. | `scrub:true` or `scrub:1` |
| `pin`                 | Specifies whether the element is pinned during the animation.                                            | `pin:true`               |
| `markers`             | Enables or disables debugging markers for ScrollTrigger.                                                 | `markers:true`           |
| `toggleClass`         | A CSS class to toggle when the animation starts or ends.                                                 | `toggleClass:'active'`   |
| `pinSpacing`          | Controls spacing behavior when an element is pinned.                                                     | `pinSpacing:'margin'`    |

---

## Key Notes About `style_start` and `style_end`

1. **JavaScript Style Compatibility**:
   - Both `style_start` and `style_end` work seamlessly with any valid JavaScript CSS style object.
   - Examples include `fontSize`, `borderWidth`, `borderColor`, `backgroundColor`, and many more.
   - Check this [CSS Reference](https://www.w3schools.com/cssref/index.php) and [CodePen Example](https://codepen.io/sinanisler/pen/XJrzqoY) for a complete list of "most" supported styles. (I dont have time to test all so thats why most supported not all)

2. **Optional `style_start`**:
   - If `style_start` is not provided, the element’s current state in the DOM will automatically be used as the starting style.
   - This simplifies animations where you only need to define the final state (`style_end`).
   - **Personal Recommendation**: Many developers set all initial styles in the DOM (e.g., using CSS frameworks like Bricks) and only define the `style_end`. This approach is minimalistic and efficient.

---

# Separate Table for `data-trigger`

| **Property**          | **Description**                                                                                          | **Example Value**        |
|-----------------------|----------------------------------------------------------------------------------------------------------|--------------------------|
| `data-trigger`        | Specifies the CSS selector of the target element whose animation will be triggered on the trigger element's click event. | `data-trigger: '#myDiv'` |
| **Trigger Element Behavior** | When a `data-trigger` is defined, the trigger element listens for a `click` event. When clicked, it looks up the target element defined in the `data-trigger` value. If the target element has a GSAP animation instance, the animation will be played from the start (`play(0)`). |                      |
| **Target Element**    | The target element must have an animation instance created by the `data-animate` attribute for the trigger to work. |                      |




 


.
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

Here's the updated table and explanation with the additional information about `style_start` and `style_end`. This highlights the flexibility and optional nature of `style_start`, as well as the wide compatibility with CSS and JavaScript style properties.

---

### **Main `data-animate` Properties**

| **Property**          | **Description**                                                                                          | **Example Value**        |
|-----------------------|----------------------------------------------------------------------------------------------------------|--------------------------|
| `style_start-*`       | Initial CSS styles applied before the animation starts. Replace `*` with the CSS property name. All JavaScript style CSS objects work (e.g., `fontSize`, `borderWidth`, `backgroundColor`). You can set these dynamically. If omitted, the element’s initial DOM state will be used as `style_start`. | `style_start-fontSize:20px`  |
| `style_end-*`         | Final CSS styles applied after the animation ends. Replace `*` with the CSS property name. Works with any valid JavaScript CSS style property. | `style_end-color:blue`   |
| `scroll:false`        | Disables scroll-based triggers, making the animation play only on manual or programmatic triggers.       | `scroll:false`           |
| `splittext`           | Splits the element’s text into characters wrapped in spans, enabling animations per character.            | `splittext:true`         |
| `start`              | Defines the start point of the scroll-triggered animation in ScrollTrigger format.                       | `start:'top 60%'`       |
| `end`                | Defines the end point of the scroll-triggered animation in ScrollTrigger format.                         | `end:'bottom 40%'`      |
| `x`                  | Defines the horizontal translation distance in pixels. Positive values move right, negative move left.   | `x:100`                 |
| `y`                  | Defines the vertical translation distance in pixels. Positive values move down, negative move up.        | `y:-50`                 |
| `o`, `opacity`       | Specifies the opacity of the element. Values range from `0` (transparent) to `1` (fully visible).         | `o:0.5` or `opacity:0.8` |
| `s`, `scale`         | Sets the scale of the element. Values below `1` shrink the element, and values above `1` enlarge it.      | `s:1.5` or `scale:0.8`  |
| `r`, `rotate`        | Defines the rotation of the element in degrees. Positive values rotate clockwise, negative counterclockwise. | `r:90` or `rotate:-45`  |
| `duration`           | Duration of the animation in seconds.                                                                    | `duration:2s`           |
| `delay`              | Delay before the animation starts, in seconds.                                                           | `delay:0.5s`            |
| `stagger`            | Time delay between the animations of child elements when `splittext` is used.                            | `stagger:0.2`           |
| `scroll`             | Enables or disables scroll-triggered animation. Use `true` to enable scroll-based triggers.              | `scroll:true`           |
| `trigger`            | Specifies whether the animation is manually triggered (e.g., via a button or link).                     | `trigger:true`          |
| `scrub`              | Determines whether the animation is scrubbed (linked to the scroll progress). Can be `true`, `false`, or a number indicating scrub delay. | `scrub:true` or `scrub:1` |
| `pin`                | Specifies whether the element is pinned during the animation.                                            | `pin:true`              |
| `markers`            | Enables or disables debugging markers for ScrollTrigger.                                                 | `markers:true`          |
| `toggleClass`        | A CSS class to toggle when the animation starts or ends.                                                 | `toggleClass:'active'`  |
| `pinSpacing`         | Controls spacing behavior when an element is pinned.                                                     | `pinSpacing:'margin'`   |

---

### **Key Notes About `style_start` and `style_end`**

1. **JavaScript Style Compatibility**:
   - Both `style_start` and `style_end` work seamlessly with any valid JavaScript CSS style object.
   - Examples include `fontSize`, `borderWidth`, `borderColor`, `backgroundColor`, and many more.
   - Check this [[CSS Reference](https://www.w3schools.com/cssref/index.php)](https://www.w3schools.com/cssref/index.php) and [[CodePen Example](https://codepen.io/sinanisler/pen/XJrzqoY)](https://codepen.io/sinanisler/pen/XJrzqoY) for a complete list of supported styles.

2. **Optional `style_start`**:
   - If `style_start` is not provided, the element’s current state in the DOM will automatically be used as the starting style.
   - This simplifies animations where you only need to define the final state (`style_end`).
   - **Personal Recommendation**: Many developers set all initial styles in the DOM (e.g., using CSS frameworks like Bricks) and only define the `style_end`. This approach is minimalistic and efficient.

---

### **Separate Table for `data-trigger`**

| **Property**          | **Description**                                                                                          | **Example Value**        |
|-----------------------|----------------------------------------------------------------------------------------------------------|--------------------------|
| `data-trigger`        | Specifies the CSS selector of the target element whose animation will be triggered on the trigger element's click event. | `data-trigger: '#myDiv'` |
| **Trigger Element Behavior** | When a `data-trigger` is defined, the trigger element listens for a `click` event. When clicked, it looks up the target element defined in the `data-trigger` value. If the target element has a GSAP animation instance, the animation will be played from the start (`play(0)`). |                      |
| **Target Element**    | The target element must have an animation instance created by the `data-animate` attribute for the trigger to work. |                      |

---

### Example Workflow

#### **1. Using Only `style_end`**
```html
<div data-animate="style_end-opacity:1, duration:2">Fade In</div>
```
- The initial opacity will be taken from the DOM, and only the end state is defined.

#### **2. With `data-trigger`**
```html
<button data-trigger="#animatedDiv">Start Animation</button>
<div id="animatedDiv" data-animate="style_end-x:200, duration:2"></div>
```
- Clicking the button will trigger the animation for `#animatedDiv`.