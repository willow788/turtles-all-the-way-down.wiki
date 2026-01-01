# 🎨 Color Customization Guide

Master the art of color in your spiral creations!

## 🌈 Understanding Color Formats

### Hex Color Codes

Format: `#RRGGBB`
- **RR**: Red (00-FF)
- **GG**: Green (00-FF)
- **BB**: Blue (00-FF)

**Examples:**
- `#FF0000` - Pure Red
- `#00FF00` - Pure Green
- `#0000FF` - Pure Blue
- `#FFFFFF` - White
- `#000000` - Black

### Named Colors

Python Turtle supports 140+ color names:

```python
t.color("red")
turtle.bgcolor("lightblue")
```

**Popular names:**
`red`, `blue`, `green`, `yellow`, `purple`, `orange`, `pink`, `cyan`, `magenta`, `lime`, `navy`, `teal`, `gold`, `coral`, `crimson`

## 🎨 Curated Color Palettes

### 🌊 Ocean Depths

```python
colors = [
    "#001f3f",  # Navy
    "#0074D9",  # Blue
    "#7FDBFF",  # Aqua
    "#39CCCC",  # Teal
    "#3D9970",  # Olive
    "#2ECC40",  # Green
    "#01FF70"   # Lime
]
```

### 🌅 Sunset Dream

```python
colors = [
    "#FF4136",  # Red
    "#FF851B",  # Orange
    "#FFDC00",  # Yellow
    "#FF6B9D",  # Pink
    "#C44569",  # Dark Pink
    "#F8B500",  # Amber
    "#FFA07A"   # Light Salmon
]
```

### 🌸 Cherry Blossom

```python
colors = [
    "#FFB7C5",  # Pink
    "#FFE4E1",  # Misty Rose
    "#FFC0CB",  # Light Pink
    "#FF69B4",  # Hot Pink
    "#FF1493",  # Deep Pink
    "#DB7093",  # Pale Violet Red
    "#C71585"   # Medium Violet Red
]
```

### 🌲 Forest

```python
colors = [
    "#0B6623",  # Forest Green
    "#228B22",  # Green
    "#32CD32",  # Lime Green
    "#90EE90",  # Light Green
    "#98FB98",  # Pale Green
    "#00FF00",  # Lime
    "#7FFF00"   # Chartreuse
]
```

### 🔥 Fire & Flame

```python
colors = [
    "#8B0000",  # Dark Red
    "#B22222",  # Fire Brick
    "#DC143C",  # Crimson
    "#FF0000",  # Red
    "#FF4500",  # Orange Red
    "#FF6347",  # Tomato
    "#FF7F50"   # Coral
]
```

### 🌌 Galaxy

```python
colors = [
    "#0F0326",  # Deep Space
    "#2E1A47",  # Purple Shadow
    "#4A148C",  # Deep Purple
    "#7B1FA2",  # Purple
    "#9C27B0",  # Violet
    "#BA68C8",  # Light Purple
    "#E1BEE7"   # Pale Purple
]
```

### ❄️ Frozen

```python
colors = [
    "#E0F7FA",  # Light Cyan
    "#B2EBF2",  # Pale Cyan
    "#80DEEA",  # Sky Blue
    "#4DD0E1",  # Cyan
    "#26C6DA",  # Dark Cyan
    "#00BCD4",  # Turquoise
    "#00ACC1"   # Deep Cyan
]
```

### 🍂 Autumn Leaves

```python
colors = [
    "#8B4513",  # Saddle Brown
    "#A0522D",  # Sienna
    "#D2691E",  # Chocolate
    "#CD853F",  # Peru
    "#DEB887",  # Burlywood
    "#F4A460",  # Sandy Brown
    "#DAA520"   # Goldenrod
]
```

### 🌙 Moonlight

```python
colors = [
    "#191970",  # Midnight Blue
    "#000080",  # Navy
    "#00008B",  # Dark Blue
    "#0000CD",  # Medium Blue
    "#4169E1",  # Royal Blue
    "#6495ED",  # Cornflower Blue
    "#87CEEB"   # Sky Blue
]
```

### 🍭 Candy Shop

```python
colors = [
    "#FF69B4",  # Hot Pink
    "#FFB6C1",  # Light Pink
    "#FF1493",  # Deep Pink
    "#FF00FF",  # Magenta
    "#DA70D6",  # Orchid
    "#EE82EE",  # Violet
    "#DDA0DD"   # Plum
]
```

## 🎨 Creating Custom Palettes

### Use Online Tools

**Color Palette Generators:**
- [Coolors. co](https://coolors.co/) - Generate random palettes
- [Adobe Color](https://color.adobe.com/) - Professional color wheel
- [ColorHunt](https://colorhunt.co/) - Curated palettes
- [Paletton](https://paletton.com/) - Advanced color schemes

### Color Theory Basics

#### Complementary Colors
Opposite on color wheel - high contrast

```python
colors = ["#FF0000", "#00FF00"]  # Red & Green
colors = ["#0000FF", "#FFFF00"]  # Blue & Yellow
```

#### Analogous Colors
Adjacent on color wheel - harmonious

```python
colors = ["#FF0000", "#FF7F00", "#FFFF00"]  # Red, Orange, Yellow
```

#### Triadic Colors
Evenly spaced on color wheel - vibrant

```python
colors = ["#FF0000", "#00FF00", "#0000FF"]  # Red, Green, Blue
```

#### Monochromatic
Shades of single color - sophisticated

```python
colors = ["#000080", "#0000CD", "#4169E1", "#6495ED", "#87CEEB"]  # Blues
```

## 🔧 Advanced Color Techniques

### Gradient Palettes

Create smooth transitions:

```python
colors = [
    "#FF0000",  # Red
    "#FF4000",
    "#FF8000",
    "#FFC000",
    "#FFFF00",  # Yellow
    "#C0FF00",
    "#80FF00",
    "#40FF00",
    "#00FF00"   # Green
]
```

### Random Colors

Add unpredictability:

```python
import random

colors = []
for _ in range(7):
    r = random.randint(0, 255)
    g = random.randint(0, 255)
    b = random.randint(0, 255)
    colors.append(f"#{r:02x}{g:02x}{b:02x}")
```

### Conditional Colors

Change colors based on iteration:

```python
for i in range(200):
    if i < 50:
        t.color("#FF0000")  # Red for first 50
    elif i < 100:
        t.color("#00FF00")  # Green for next 50
    elif i < 150:
        t.color("#0000FF")  # Blue for next 50
    else:
        t.color("#FFFF00")  # Yellow for last 50
    
    t.circle(i)
    t.left(59)
```

## 🎨 Background Color Combinations

Match background to your palette:

### Dark Backgrounds

```python
turtle.bgcolor("#000000")  # Black - makes colors pop
turtle.bgcolor("#0d1117")  # GitHub Dark
turtle.bgcolor("#1a1a2e")  # Dark Blue-Grey
turtle.bgcolor("#2C3E50")  # Midnight
```

### Light Backgrounds

```python
turtle.bgcolor("#FFFFFF")  # White - clean look
turtle.bgcolor("#F5F5F5")  # Off-White
turtle.bgcolor("#ECF0F1")  # Light Grey
turtle.bgcolor("#FFF8DC")  # Cornsilk - warm
```

### Colored Backgrounds

```python
turtle.bgcolor("#1E3A8A")  # Deep Blue
turtle.bgcolor("#4A5568")  # Slate Grey
turtle.bgcolor("#2D3748")  # Charcoal
```

## 📊 Color Palette Testing

### Quick Test Template

```python
from turtle import *
import turtle

t = turtle.Turtle()
t.speed(0)

# Test your palette here
colors = ["#color1", "#color2", "#color3"]  # Your colors
turtle.bgcolor("#000000")  # Your background

t.pensize(2)

for i in range(200):
    t.color(colors[i % len(colors)])  # Auto-adjusts to palette size
    t.circle(i)
    t.left(59)

turtle.done()
```

## 🎯 Color Best Practices

### ✅ Do's

- ✅ Use 5-10 colors for variety
- ✅ Ensure contrast with background
- ✅ Test palette before final render
- ✅ Consider color blindness (avoid red/green only)
- ✅ Save successful palettes for reuse

### ❌ Don'ts

- ❌ Don't use too many similar shades
- ❌ Don't mix warm and cool randomly
- ❌ Don't ignore background contrast
- ❌ Don't use unreadable combinations

## 🎨 Seasonal Palettes

### Spring 🌸
```python
colors = ["#FFB7C5", "#98D8C8", "#F7DC6F", "#BB8FCE", "#85C1E2"]
```

### Summer ☀️
```python
colors = ["#FF6B6B", "#4ECDC4", "#FFE66D", "#95E1D3", "#F38181"]
```

### Fall 🍂
```python
colors = ["#D4A574", "#CD853F", "#8B4513", "#A0522D", "#DEB887"]
```

### Winter ❄️
```python
colors = ["#E8F8F5", "#AED6F1", "#5DADE2", "#3498DB", "#2874A6"]
```

## 🔗 Resources

- [HTML Color Codes](https://htmlcolorcodes.com/)
- [Color Hex](https://www.color-hex.com/)
- [Web Gradients](https://webgradients.com/)

---

**Next:** [Pattern Variations](Pattern-Variations) - Apply your color knowledge to different patterns!