# 🌀 Pattern Variations

Explore different spiral patterns and geometric designs!

## 🎨 Basic Pattern Modifications

### Variation 1: Tight Spiral

```python
for i in range(200):
    t.color(colors[i % 7])
    t.circle(i)
    t.left(90)  # 90° creates tighter pattern
```

**Result:** More compact, geometric spiral

### Variation 2: Loose Spiral

```python
for i in range(200):
    t.color(colors[i % 7])
    t.circle(i)
    t.left(15)  # Small angle = loose spiral
```

**Result:** Wider, more open pattern

### Variation 3: Flower Pattern

```python
for i in range(200):
    t.color(colors[i % 7])
    t.circle(i)
    t.left(137. 5)  # Golden angle
```

**Result:** Natural flower-like pattern

### Variation 4: Square Spiral

```python
for i in range(200):
    t.color(colors[i % 7])
    t.forward(i * 2)  # Use forward instead of circle
    t.left(90)
```

**Result:** Square-based spiral

## 🔄 Advanced Patterns

### Double Spiral

```python
for i in range(100):
    t.color(colors[i % 7])
    t.circle(i)
    t.left(59)
    
    # Mirror spiral
    t.color(colors[(i + 3) % 7])
    t.circle(-i)  # Negative radius for opposite direction
    t.left(59)
```

### Petal Pattern

```python
for i in range(36):
    t.color(colors[i % 7])
    t.circle(100)
    t.left(10)
```

### Star Burst

```python
for i in range(200):
    t.color(colors[i % 7])
    t.forward(i)
    t.backward(i)
    t.left(59)
```

### Hexagonal Spiral

```python
for i in range(200):
    t.color(colors[i % 7])
    for _ in range(6):  # Hexagon has 6 sides
        t. forward(i)
        t.left(60)
    t.left(10)  # Rotate for spiral effect
```

### Rainbow Circle

```python
for i in range(360):
    t.color(colors[i % 7])
    t.circle(100)
    t.left(1)  # 1° rotation creates full circle
```

### Zigzag Spiral

```python
for i in range(200):
    t.color(colors[i % 7])
    if i % 2 == 0:
        t.circle(i)
        t.left(59)
    else:
        t.circle(-i)
        t.right(59)
```

### Gradient Circles

```python
for i in range(50):
    t.color(colors[i % 7])
    t.penup()
    t.goto(0, -i * 10)
    t.pendown()
    t.circle(200 - i * 4)
```

### Spiral of Squares

```python
for i in range(100):
    t.color(colors[i % 7])
    for _ in range(4):
        t.forward(i * 2)
        t.left(90)
    t.left(10)
```

## 🎯 Size & Scale Variations

### Micro Spiral

```python
for i in range(500):
    t.color(colors[i % 7])
    t.circle(i * 0.5)  # Half size
    t.left(59)
```

### Macro Spiral

```python
for i in range(100):
    t.color(colors[i % 7])
    t.circle(i * 3)  # Triple size
    t.left(59)
```

### Exponential Growth

```python
import math

for i in range(100):
    t.color(colors[i % 7])
    t.circle(math.pow(1.1, i))  # Exponential radius
    t.left(59)
```

## 🌊 Wave Patterns

### Sine Wave Spiral

```python
import math

for i in range(200):
    t.color(colors[i % 7])
    radius = 50 + 50 * math.sin(i / 10)
    t.circle(radius)
    t.left(59)
```

### Pulse Pattern

```python
for i in range(200):
    t.color(colors[i % 7])
    if i % 20 < 10:
        t.circle(i)
    else:
        t.circle(i * 0.5)
    t.left(59)
```

## 🎨 Multi-Layer Patterns

### Concentric Circles

```python
for layer in range(5):
    t.penup()
    t.goto(0, -50 * layer)
    t.pendown()
    
    for i in range(50):
        t.color(colors[i % 7])
        t.circle(50 + layer * 50)
        t.left(7. 2)
```

### Nested Spirals

```python
for offset in range(0, 200, 50):
    for i in range(offset, offset + 50):
        t.color(colors[i % 7])
        t.circle(i)
        t.left(59)
```

## 🔀 Directional Patterns

### Clockwise & Counter-Clockwise

```python
for i in range(100):
    t.color(colors[i % 7])
    t.circle(i)
    
    if i % 2 == 0:
        t.left(59)
    else:
        t.right(59)
```

### Spiral Inward

```python
for i in range(200, 0, -1):  # Count backwards
    t.color(colors[i % 7])
    t.circle(i)
    t.left(59)
```

## 🎭 Symmetrical Patterns

### 4-Way Symmetry

```python
for rotation in range(4):
    t.setheading(rotation * 90)
    for i in range(100):
        t.color(colors[i % 7])
        t.circle(i)
        t.left(59)
```

### 8-Way Symmetry

```python
for rotation in range(8):
    t.penup()
    t.goto(0, 0)
    t.setheading(rotation * 45)
    t.pendown()
    
    for i in range(50):
        t.color(colors[i % 7])
        t.circle(i)
        t.left(59)
```

## 🌟 Special Effects

### Dotted Spiral

```python
for i in range(200):
    t.color(colors[i % 7])
    if i % 5 == 0:
        t.pendown()
    else:
        t.penup()
    t.circle(i)
    t.left(59)
```

### Thick to Thin

```python
for i in range(200):
    t.color(colors[i % 7])
    t.pensize(10 - (i // 20))  # Gradually thinner
    t.circle(i)
    t.left(59)
```

### Speed Variation

```python
for i in range(200):
    t.color(colors[i % 7])
    t.speed(i % 11)  # Speed changes 0-10
    t.circle(i)
    t.left(59)
```

## 📐 Geometric Patterns

### Pentagon Spiral

```python
for i in range(100):
    t.color(colors[i % 7])
    for _ in range(5):
        t.forward(i)
        t.left(72)
    t.left(10)
```

### Octagon Spiral

```python
for i in range(100):
    t.color(colors[i % 7])
    for _ in range(8):
        t.forward(i)
        t.left(45)
    t.left(5)
```

### Triangle Spiral

```python
for i in range(150):
    t.color(colors[i % 7])
    for _ in range(3):
        t.forward(i)
        t.left(120)
    t.left(10)
```

## 🎨 Complete Pattern Examples

### Cosmic Spiral

```python
from turtle import *
import turtle
import math

t = turtle.Turtle()
t.speed(0)
turtle.bgcolor("#0d1117")
t.pensize(2)

colors = ["#58a6ff", "#79c0ff", "#a5d6ff", "#d2a8ff", "#eba0ac", "#fab387", "#f9e2af"]

for i in range(300):
    t.color(colors[i % 7])
    t.circle(i)
    t.left(137.5)
    t.pensize(1 + i // 100)

turtle.done()
```

### Kaleidoscope

```python
from turtle import *
import turtle

t = turtle.Turtle()
t.speed(0)
turtle.bgcolor("black")

colors = ["red", "orange", "yellow", "green", "blue", "indigo", "violet"]

for rotation in range(12):
    t.penup()
    t.goto(0, 0)
    t.setheading(rotation * 30)
    t.pendown()
    
    for i in range(50):
        t.color(colors[i % 7])
        t.circle(i * 2)
        t.left(59)

turtle.done()
```

## 🎯 Pattern Combination Tips

1. **Layer different angles** - Create complex overlays
2. **Mix shapes** - Combine circles, squares, triangles
3. **Vary pen sizes** - Add depth
4. **Use multiple turtles** - Draw simultaneously
5. **Experiment with negative values** - Reverse directions

## 📚 Next Steps

- **[Advanced Techniques](Advanced-Techniques)** - Push boundaries further
- **[Color Customization](Color-Customization)** - Perfect your palette

---

Share your patterns! Tag them with "pattern-showcase" in issues! 