# 📦 Installation Guide

This guide will help you install and set up Turtles All The Way Down on your system.

## 🖥️ System Requirements

### Minimum Requirements
- **Python**:  3.6 or higher
- **Operating System**: Windows, macOS, or Linux
- **Display**: Any screen capable of running Python GUI applications
- **RAM**: 512 MB minimum

### Recommended
- **Python**: 3.9 or higher
- **RAM**: 1 GB or more for smoother rendering

## 🔧 Installation Methods

### Method 1: Clone from GitHub (Recommended)

```bash
# Clone the repository
git clone https://github.com/willow788/turtles-all-the-way-down.git

# Navigate to the project directory
cd turtles-all-the-way-down

# Verify Python installation
python --version
```

### Method 2: Download ZIP

1. Visit [https://github.com/willow788/turtles-all-the-way-down](https://github.com/willow788/turtles-all-the-way-down)
2. Click the green **Code** button
3. Select **Download ZIP**
4. Extract the ZIP file to your preferred location

### Method 3: GitHub CLI

```bash
# Using GitHub CLI
gh repo clone willow788/turtles-all-the-way-down

# Navigate to the project
cd turtles-all-the-way-down
```

## ✅ Verifying Installation

### Check Python Installation

```bash
python --version
# or
python3 --version
```

You should see output like:  `Python 3.x.x`

### Test the Turtle Module

```bash
python -c "import turtle; print('Turtle module is ready!')"
```

If successful, you'll see:  `Turtle module is ready!`

## 🚀 Running Your First Spiral

```bash
# Navigate to the Spirals Code directory
cd "Spirals Code"

# Run the main script
python main.py
```

A window should appear displaying your colorful spiral! 

## 🐛 Troubleshooting Installation

### Issue:  "python: command not found"

**Solution**: Python is not installed or not in your PATH. 

- **Windows**: Download from [python.org](https://www.python.org/downloads/)
- **macOS**: Install via Homebrew: `brew install python3`
- **Linux**: `sudo apt-get install python3` (Ubuntu/Debian)

### Issue:  Turtle window doesn't appear

**Solution**: Tkinter might not be installed.

```bash
# Ubuntu/Debian
sudo apt-get install python3-tk

# macOS (usually pre-installed)
# If not, reinstall Python from python.org

# Windows (usually included)
# Reinstall Python and ensure "tcl/tk" is selected
```

### Issue: Permission denied

**Solution**: Use appropriate permissions or install in user directory.

```bash
# Linux/macOS
chmod +x "Spirals Code/main.py"
```

## 🔄 Updating the Project

### If installed via Git: 

```bash
cd turtles-all-the-way-down
git pull origin main
```

### If downloaded as ZIP:

Re-download the latest version from GitHub.

## 🗑️ Uninstallation

Simply delete the project directory: 

```bash
# Navigate to parent directory
cd ..

# Remove the project
rm -rf turtles-all-the-way-down
```

## ⏭️ Next Steps

Now that you've installed the project, check out: 
- **[Quick Start Tutorial](Quick-Start-Tutorial)** - Create your first custom spiral
- **[Understanding the Code](Understanding-the-Code)** - Learn how it works

---

Need help? [Open an issue](https://github.com/willow788/turtles-all-the-way-down/issues) on GitHub! 