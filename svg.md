---
recall: header
---

# make a basic rectangle in an svg

```xml
<svg
  width="300"
  height="300"
>
  <rect
    x="0"
    y="0"
    width="200"
    height="200"
  />
</svg>
```

# viewBox
```xml
    viewBox="0 0 300 300"
```

The viewBox attribute takes four numbers, but really, we can think of it as two pairs of two numbers.
The first two numbers allow us to change which part of the SVG we’re viewing. The second two values allow us to specify the width and height of the viewable area.