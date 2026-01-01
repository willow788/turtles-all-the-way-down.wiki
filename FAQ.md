# ❓ Frequently Asked Questions (FAQ)

Quick answers to common questions about Turtles All The Way Down.

## 🚀 Getting Started

### Q: Do I need to install any packages? 

**A:** No!  The project uses only Python's built-in `turtle` module. Just Python 3.6+ is required.

### Q: Which Python version should I use?

**A:** Python 3.6 or higher.  Check with `python --version`

### Q: Why is my turtle window not appearing?

**A:** This usually means Tkinter isn't installed. See the [Installation Guide](Installation-Guide) troubleshooting section.

### Q: Can I run this on Repl.it or online IDEs?

**A:** Some online IDEs support turtle graphics, but results vary. Local installation is recommended for best experience.

## 🎨 Customization

### Q: How do I change the colors?

**A:** Modify the `colors` list on line 16 of `main.py`. See [Color Customization](Color-Customization) for palettes.

```python
colors = ["#FF0000", "#00FF00", "#0000FF"]  # Red, Green, Blue
```

### Q: How do I make the spiral bigger/smaller?

**A:** Change the iteration count in the loop: 

```python
for i in range(400):  # Bigger spiral
for i in range(100):  # Smaller spiral
```

### Q: How do I change the shape of the pattern?

**A:** Adjust the rotation angle: 

```python
t.left(90)   # More geometric
t.left(137.5)  # More organic/natural
t.left(15)   # Very loose spiral
```

### Q: Can I use more than 7 colors?

**A:** Absolutely! Add more colors and update the modulo: 

```python
colors = ["#color1", "#color2", "#color3", "#color4", "#color5"]
t.color(colors[i % 5])  # Change to match your color count
```

## ⚡ Performance

### Q: Why is the drawing so fast I can't see it?

**A:** The speed is set to maximum (`0`). To slow it down: 

```python
t.speed(5)  # Medium speed (1-10, or 0 for fastest)
```

### Q: Why does it take so long to draw? 

**A:** You might have set a slow speed or too many iterations. Set `t.speed(0)` for fastest rendering.

### Q: Can I make it draw faster?

**A:** `speed(0)` is already the fastest.  You can reduce iterations or simplify patterns.

## 💾 Saving & Sharing

### Q: How do I save my spiral as an image?

**A:** Method 1: Take a screenshot
Method 2: Add before `turtle.done()`:

```python
ts = turtle.getscreen()
ts.getcanvas().postscript(file="spiral.eps")
```

Then convert EPS to PNG using an online converter.

### Q: Can I export as PNG directly?

**A:** Not built-in, but you can use screenshots or install `Pillow`:

```bash
pip install pillow
```

Then use with additional code to capture the screen. 

### Q: How do I share my creation?

**A:** Take a screenshot and share on social media, or open an issue with the "Gallery" tag on GitHub! 

## 🐛 Troubleshooting

### Q:  I get "ModuleNotFoundError: No module named 'turtle'"

**A:** Turtle should be built-in.  This might mean:
- Python wasn't installed properly
- Tkinter is missing (install `python3-tk` on Linux)

### Q: The window closes immediately

**A:** Make sure you have `turtle. done()` at the end of your script. 

### Q: Colors aren't showing correctly

**A:** Check your color format: 
- Hex colors: `"#FF0000"` (with quotes and #)
- Named colors: `"red"` (with quotes)

### Q: I get "TclError"

**A:** This is usually a Tkinter issue.  Reinstall Python with Tkinter support, or install `python3-tk` on Linux.

### Q: My pattern looks different than expected

**A:** Check: 
- Are you using the right angle in `t.left()`?
- Did you modify the radius in `t.circle()`?
- Is your color array being accessed correctly?

## 📱 Platform-Specific

### Q: Does this work on Mac? 

**A:** Yes! Python 3.6+ with Tkinter (usually pre-installed on Mac).

### Q: Does this work on Windows?

**A:** Yes! Install Python from python.org.

### Q: Does this work on Linux?

**A:** Yes! You might need to install Tkinter:

```bash
sudo apt-get install python3-tk  # Ubuntu/Debian
```

### Q: Can I run this on Raspberry Pi?

**A:** Yes!  Same as Linux installation.

## 🔧 Code Questions

### Q: What does `i % 7` mean?

**A:** It's the modulo operator. Returns the remainder when `i` is divided by 7, cycling colors 0-6.

### Q:  Why use 59 degrees?

**A:** It creates an aesthetically pleasing, non-repeating pattern. It's similar to the golden angle (~137.5°) found in nature.

### Q: What's the difference between `t.left()` and `t.right()`?

**A:** 
- `t.left(angle)` - Turns counter-clockwise
- `t.right(angle)` - Turns clockwise

### Q: Can I use negative values in `t.circle()`?

**A:** Yes!  Negative radius draws the circle in the opposite direction.

### Q: What are `math` and `cmath` imports for?

**A:** They're available for future extensions. Currently not used in the basic version.

## 🎯 Advanced

### Q: Can I create animations?

**A:** Yes! Use `t.clear()` or `t.reset()` in loops with delays: 

```python
import time

while True:
    # draw pattern
    time.sleep(1)
    t.clear()
    # draw new pattern
```

### Q: Can I use multiple turtles? 

**A:** Yes! 

```python
t1 = turtle.Turtle()
t2 = turtle.Turtle()

# Both can draw simultaneously
```

### Q: How do I make interactive controls?

**A:** Use turtle's event listeners:

```python
def change_color():
    t.color("red")

turtle.onkey(change_color, "r")
turtle.listen()
```

### Q: Can I add user input?

**A:** Yes! 

```python
num_circles = int(turtle.textinput("Input", "How many circles?"))
angle = float(turtle.numinput("Angle", "Enter rotation angle:", 59))
```

## 📚 Learning

### Q: I'm new to Python.  Is this a good project to start with?

**A:** Yes! It's beginner-friendly and provides visual feedback.

### Q: Where can I learn more about Turtle graphics?

**A:** 
- [Official Python Turtle Docs](https://docs.python.org/3/library/turtle. html)
- [Understanding the Code](Understanding-the-Code) wiki page
- Practice with [Pattern Variations](Pattern-Variations)

### Q: What should I learn next?

**A:** Try:
- Adding user input
- Creating animations
- Exploring other Python libraries (Pygame, Matplotlib)
- Building a GUI

## 🤝 Contributing

### Q: Can I contribute to this project?

**A:** Absolutely! See the [Contributing](Contributing) page. 

### Q: I found a bug.  What should I do?

**A:** [Open an issue](https://github.com/willow788/turtles-all-the-way-down/issues) with: 
- Description of the bug
- Steps to reproduce
- Your Python version
- Your operating system

### Q: Can I suggest features?

**A:** Yes! Open an issue with the "enhancement" label.

### Q: Can I add my pattern to the gallery?

**A:** Yes! Open an issue with the "Gallery" tag and include a screenshot.

## 📜 Legal

### Q: What license is this under?

**A:** Check the LICENSE file in the repository.  (Consider adding an MIT or similar license)

### Q: Can I use this for my school project?

**A:** Yes!  Attribution appreciated but not required.

### Q: Can I use this commercially?

**A:** Depends on the license. If MIT licensed, yes with attribution. 

---

## 💭 Still Have Questions?

- 📖 Check the other [wiki pages](Home)
- 🐛 [Open an issue](https://github.com/willow788/turtles-all-the-way-down/issues)
- 📧 Contact the maintainer

---

*Last updated: January 1, 2026*