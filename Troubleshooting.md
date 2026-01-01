# 🔧 Troubleshooting Guide

Solutions to common problems and errors.

## 🚨 Installation Issues

### Python Not Found

**Error:**
```
'python' is not recognized as an internal or external command
```

**Solutions:**

**Windows:**
1. Download Python from [python.org](https://python.org)
2. Run installer and CHECK "Add Python to PATH"
3. Restart terminal/command prompt

**Mac:**
```bash
# Install via Homebrew
brew install python3
```

**Linux:**
```bash
# Ubuntu/Debian
sudo apt-get update
sudo apt-get install python3

# Fedora
sudo dnf install python3
```

### Tkinter Not Found

**Error:**
```
ModuleNotFoundError: No module named '_tkinter'
```

**Solutions:**

**Ubuntu/Debian:**
```bash
sudo apt-get install python3-tk
```

**Fedora:**
```bash
sudo dnf install python3-tkinter
```

**Mac:**
- Reinstall Python from python.org (includes Tkinter)
- Or: `brew install python-tk`

**Windows:**
- Reinstall Python and ensure "tcl/tk and IDLE" is checked

### Permission Denied

**Error:**
```
PermissionError: [Errno 13] Permission denied
```

**Solutions:**

**Linux/Mac:**
```bash
chmod +x "Spirals Code/main.py"
```

Or run without execute permission:
```bash
python3 main.py
```

**Windows:**
- Right-click → Properties → Security
- Ensure you have Read & Execute permissions

## 🖼️ Display Issues

### Window Not Appearing

**Symptoms:** Script runs but no window shows

**Solutions:**

1. **Check for `turtle.done()`:**
```python
# Add at the end of your script
turtle.done()
```

2. **Test Tkinter:**
```bash
python3 -m tkinter
```
If a window appears, Tkinter works. If not, reinstall. 

3. **Check display (Linux):**
```bash
echo $DISPLAY
# Should output something like : 0 or :1
```

If blank: 
```bash
export DISPLAY=:0
```

4. **Remote/SSH issues:**
Enable X11 forwarding:
```bash
ssh -X user@host
```

### Window Closes Immediately

**Cause:** Missing `turtle.done()`

**Solution:**
```python
# At the end of main.py
turtle.done()  # Keeps window open
```

### Blank/Black Window

**Causes:**
- Turtle is drawing outside visible area
- Background and pen colors match
- Speed too fast to see

**Solutions:**

1. **Reset position:**
```python
t.penup()
t.goto(0, 0)
t.pendown()
```

2. **Check colors:**
```python
# Make sure background != pen color
turtle.bgcolor("black")
t.color("white")  # Visible on black
```

3. **Slow down:**
```python
t.speed(5)  # Instead of 0
```

### Pattern Cut Off

**Cause:** Pattern too large for window

**Solution:**
```python
# Increase window size
turtle.setup(width=1000, height=1000)

# Or decrease pattern size
for i in range(100):  # Instead of 200
    t.circle(i * 0.5)  # Scale down
```

## 🎨 Color Issues

### Colors Not Showing

**Error:** All one color or wrong colors

**Solutions:**

1. **Check color format:**
```python
# CORRECT
colors = ["#FF0000", "#00FF00"]  # Quotes and # symbol

# WRONG
colors = [#FF0000, #00FF00]  # Missing quotes
colors = ["FF0000"]  # Missing #
```

2. **Check color assignment:**
```python
# CORRECT
t.color(colors[i % 7])

# WRONG
t.color(colors[i])  # May exceed array bounds
```

3. **Verify background contrast:**
```python
# If background is white, white pen won't show
turtle.bgcolor("black")
t.color("#FFFFFF")  # White on black = visible
```

### Invalid Color Error

**Error:**
```
TurtleGraphicsError: bad color string:  colorname
```

**Solution:**

Use valid hex codes or color names:
```python
# VALID
t.color("#FF0000")
t.color("red")
t.color("#ff0000")  # Lowercase OK

# INVALID
t.color("##FF0000")  # Double #
t.color("redd")  # Typo
t.color("FF0000")  # Missing #
```

## ⚡ Performance Issues

### Very Slow Drawing

**Causes:**
- Speed not set to 0
- Too many iterations
- Slow computer

**Solutions:**

1. **Max speed:**
```python
t.speed(0)  # Fastest
```

2. **Reduce iterations:**
```python
for i in range(100):  # Instead of 200 or 400
```

3. **Disable tracer (advanced):**
```python
turtle.tracer(0, 0)  # Disable animation
# ...  drawing code ...
turtle.update()  # Update once at end
```

### Script Hangs/Freezes

**Causes:**
- Infinite loop
- Too many iterations
- System overload

**Solutions:**

1. **Check for infinite loops:**
```python
# Make sure loop has end condition
for i in range(200):  # NOT:  while True: 
```

2. **Force quit:**
- **Windows:** Ctrl + C in terminal
- **Mac:** Cmd + C in terminal
- **Linux:** Ctrl + C in terminal

3. **Reduce complexity:**
```python
# Simplify pattern
for i in range(50):  # Start small
```

## 🐛 Code Errors

### IndentationError

**Error:**
```
IndentationError: expected an indented block
```

**Cause:** Python requires consistent indentation

**Solution:**
```python
# CORRECT
for i in range(200):
    t.color(colors[i % 7])  # Indented with 4 spaces
    t.circle(i)

# WRONG
for i in range(200):
t.color(colors[i % 7])  # Not indented
```

Use 4 spaces or 1 tab consistently.

### IndexError:  list index out of range

**Error:**
```
IndexError: list index out of range
```

**Cause:** Accessing color outside array

**Solution:**
```python
# If you have 5 colors
colors = ["#c1", "#c2", "#c3", "#c4", "#c5"]

# WRONG
t.color(colors[i % 7])  # Will try to access index 6

# CORRECT
t.color(colors[i % 5])  # Matches array length
# OR better: 
t.color(colors[i % len(colors)])  # Auto-adjusts
```

### SyntaxError

**Error:**
```
SyntaxError: invalid syntax
```

**Common causes:**

1. **Missing quotes:**
```python
t.color("#FF0000")  # CORRECT
t.color(#FF0000)    # WRONG
```

2. **Missing parentheses:**
```python
t.circle(i)  # CORRECT
t.circle i   # WRONG
```

3. **Wrong Python version:**
```bash
python --version  # Check version
python3 main.py   # Use python3 if needed
```

### NameError:  name 'turtle' is not defined

**Cause:** Missing import

**Solution:**
```python
# Add at top of file
import turtle
from turtle import *
```

## 💾 File Issues

### FileNotFoundError

**Error:**
```
FileNotFoundError: [Errno 2] No such file or directory: 'main.py'
```

**Solution:**

1. **Check current directory:**
```bash
pwd  # Linux/Mac
cd   # Windows

ls   # Linux/Mac - list files
dir  # Windows - list files
```

2. **Navigate to correct directory:**
```bash
cd "Spirals Code"
python main.py
```

3. **Use full path:**
```bash
python "/full/path/to/Spirals Code/main.py"
```

### Can't Save Output

**Error:** PostScript won't save

**Solution:**

1. **Check write permissions:**
```bash
# Linux/Mac
ls -l  # Check permissions
chmod +w .   # Add write permission
```

2. **Specify full path:**
```python
ts. getcanvas().postscript(file="/full/path/spiral.eps")
```

3. **Alternative - Screenshot:**
- Windows: Win + Shift + S
- Mac: Cmd + Shift + 4
- Linux: PrintScreen

## 🖥️ Platform-Specific Issues

### macOS:  "Python quit unexpectedly"

**Cause:** Tkinter/Tcl version conflict

**Solution:**

1. Reinstall Python from python.org (not Homebrew)
2. Or use: 
```bash
brew install python-tk@3.9
```

### Windows: "MSVCP140.dll missing"

**Cause:** Missing Visual C++ Redistributable

**Solution:**

Download and install:  [Microsoft Visual C++ Redistributable](https://aka.ms/vs/17/release/vc_redist.x64.exe)

### Linux: "X11 connection rejected"

**Cause:** Display server issues

**Solution:**
```bash
xhost +local: 
export DISPLAY=:0
```

## 📱 Online IDE Issues

### Repl.it / Online IDE Turtle Not Working

**Issues:**
- Limited turtle support
- Display issues
- Performance problems

**Solutions:**

1. **Use local installation** (recommended)
2. **Try Trinket. io** (better turtle support)
3. **Use screenshot method** for output

## 🔍 Debugging Tips

### General Debugging Process

1. **Read the error message:**
   - Last line usually has the error type
   - Line number shows where error occurred

2. **Check basics:**
   - Python version (`python --version`)
   - File location (`pwd` or `cd`)
   - Correct directory

3. **Isolate the problem:**
   ```python
   # Test minimal version
   import turtle
   t = turtle.Turtle()
   t.circle(100)
   turtle.done()
   ```

4. **Add print statements:**
   ```python
   for i in range(10):  # Start with small number
       print(f"Iteration {i}")  # Debug output
       t.circle(i)
   ```

5. **Check online:**
   - Search error message
   - Check Python turtle documentation
   - Visit Stack Overflow

## 🆘 Getting Help

### Before Asking for Help

Gather this information:

1. **Python version:**
```bash
python --version
```

2. **Operating system:**
- Windows 10/11
- macOS version
- Linux distribution

3. **Full error message:**
Copy entire error from terminal

4. **Code you're running:**
Share your modified code if different from original

### Where to Get Help

1. **Project issues:**
[Open an issue](https://github.com/willow788/turtles-all-the-way-down/issues)

2. **General Python help:**
- [Python Discord](https://pythondiscord.com/)
- [r/learnpython](https://reddit.com/r/learnpython)
- [Stack Overflow](https://stackoverflow.com/questions/tagged/python-turtle)

3. **Check the wiki:**
- [FAQ](FAQ)
- [Installation Guide](Installation-Guide)
- [Understanding the Code](Understanding-the-Code)

---

*Still stuck? [Open an issue](https://github.com/willow788/turtles-all-the-way-down/issues) with your problem description!*