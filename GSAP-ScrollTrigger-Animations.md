Here are the `data-animate` attribute values for various animations:

---

### Example 1: Basic Animation
```plaintext
x:100, y:50, o:0.5, start:top 90%, end:bottom 10%, scrub:true, markers:true
```

---

### Example 2: Text Splitting with Stagger
```plaintext
splittext:true, stagger:0.1, y:50, o:0, start:top 75%, end:bottom 25%
```

---

### Example 3: Pinning an Element
```plaintext
pin:true, markers:true, start:top top, end:+=500
```

---

### Example 4: Custom Rotation
```plaintext
r:360, axis:X, start:top 80%, end:bottom 20%, scrub:true
```

---

### Example 5: Custom Start and End Styles
```plaintext
style_start-opacity:0, style_start-transform:scale(0.5), style_end-opacity:1, style_end-transform:scale(1), start:top 75%, end:bottom 25%
```

---

### Example 6: Combined Animation with Split Text and Rotation
```plaintext
splittext:true, stagger:0.2, r:180, axis:Y, o:0, start:top 80%, end:bottom 20%, scrub:true
```

---

### Example 7: Body Trigger with Markers
```plaintext
trigger:body, x:0, y:100, o:0, start:top top, end:bottom bottom, scrub:true, markers:true
```

---

### Example 8: Staggered Fade-in with Scaling
```plaintext
splittext:true, stagger:0.1, o:0, s:0.5, style_end-opacity:1, style_end-scale:1, start:top 90%, end:bottom 10%
```

---

### Example 9: Horizontal Slide
```plaintext
x:-100, start:top 75%, end:bottom 25%, scrub:true
```

---

### Example 10: Custom Pin and Toggle Class
```plaintext
pin:true, toggleClass:active, markers:true, start:top top, end:+=400
```

Feel free to mix and match these data attributes for the desired animation effect!