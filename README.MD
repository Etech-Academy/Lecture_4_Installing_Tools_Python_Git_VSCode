# Lecture 4: Installing Tools - Python, Git, VS Code

## Overview
This lecture covers setting up your development environment with three essential tools:
- **Python**: Programming language for AI and general development
- **Git**: Version control system to track code changes
- **VS Code**: Code editor/IDE for writing and running code

---

## Installation Commands by Operating System

### **Python Installation**

#### Windows
```bash
# Download from python.org and run installer
# ✓ Check "Add Python to PATH" during installation

# Verify installation
python --version
# or
python3 --version
```

#### macOS
```bash
# Using Homebrew (recommended)
brew install python3

# Or download from python.org

# Verify installation
python3 --version
```

#### Linux (Ubuntu/Debian)
```bash
# Update package list
sudo apt update

# Install Python
sudo apt install python3 python3-pip

# Verify installation
python3 --version
```

#### Linux (Fedora/RHEL)
```bash
# Install Python
sudo dnf install python3 python3-pip

# Verify installation
python3 --version
```

---

### **Git Installation**

#### Windows
```bash
# Download from git-scm.com and run installer

# Configure Git (after installation)
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Verify installation
git --version
```

#### macOS
```bash
# Using Homebrew
brew install git

# Or install Xcode Command Line Tools
xcode-select --install

# Configure Git
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Verify installation
git --version
```

#### Linux (Ubuntu/Debian)
```bash
# Install Git
sudo apt update
sudo apt install git

# Configure Git
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Verify installation
git --version
```

#### Linux (Fedora/RHEL)
```bash
# Install Git
sudo dnf install git

# Configure Git
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Verify installation
git --version
```

---

### **VS Code Installation**

#### Windows
```bash
# Download from code.visualstudio.com and run installer
# ✓ Check "Add to PATH" during installation

# Launch from command line (after installation)
code .
```

#### macOS
```bash
# Using Homebrew
brew install --cask visual-studio-code

# Or download from code.visualstudio.com

# Launch from command line
code .
```

#### Linux (Ubuntu/Debian)
```bash
# Download .deb package from code.visualstudio.com
# Or use snap
sudo snap install --classic code

# Or use apt repository
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > packages.microsoft.gpg
sudo install -o root -g root -m 644 packages.microsoft.gpg /etc/apt/trusted.gpg.d/
sudo sh -c 'echo "deb [arch=amd64] https://packages.microsoft.com/repos/code stable main" > /etc/apt/sources.list.d/vscode.list'
sudo apt update
sudo apt install code

# Launch
code .
```

#### Linux (Fedora/RHEL)
```bash
# Import Microsoft GPG key
sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc

# Add repository
sudo sh -c 'echo -e "[code]\nname=Visual Studio Code\nbaseurl=https://packages.microsoft.com/yumrepos/vscode\nenabled=1\ngpgcheck=1\ngpgkey=https://packages.microsoft.com/keys/microsoft.asc" > /etc/yum.repos.d/vscode.repo'

# Install
sudo dnf install code

# Launch
code .
```

---

## VS Code Setup

### Install Python Extension
```bash
# Open VS Code
# Press Ctrl+Shift+X (Windows/Linux) or Cmd+Shift+X (macOS)
# Search for "Python" by Microsoft
# Click Install
```

### VS Code Interface Components
- **Explorer**: File navigation (left sidebar)
- **Terminal**: Integrated command line (View > Terminal or Ctrl+`)
- **Extensions**: Add functionality (Ctrl+Shift+X)

---

## First Test Run

### Create Your First Python Script

```bash
# Create project folder
mkdir my_first_project
cd my_first_project

# Create Python file
# Windows
type nul > hello.py

# macOS/Linux
touch hello.py

# Open in VS Code
code .
```

### Write Your First Program

```python
# In hello.py
print('Hello, AI & SI world!')
```

### Run Your Script

```bash
# In terminal
python hello.py
# or
python3 hello.py

# Or use VS Code: Right-click in editor > "Run Python File in Terminal"
```

---

## Essential Git Commands (Preview)

```bash
# Initialize a repository
git init

# Check status
git status

# Add files to staging
git add .

# Commit changes
git commit -m "Your message"

# View commit history
git log
```

---

## Homework Assignment

- [ ] Install Python, Git, and VS Code on your machine
- [ ] Verify all installations with `--version` commands
- [ ] Configure Git with your name and email
- [ ] Create a project folder
- [ ] Write and run your first Python script
- [ ] Install the Python extension in VS Code

---

## Useful Resources

- **Python**: https://www.python.org/downloads/
- **Git**: https://git-scm.com/downloads
- **VS Code**: https://code.visualstudio.com/
- **VS Code Shortcuts**: https://code.visualstudio.com/shortcuts/keyboard-shortcuts-windows.pdf
- **YouTube**: Search "Install Python, Git & VS Code for Beginners"

---

## Development Workflow

```
Write Code (VS Code) → Save → Run (Python) → Track Changes (Git)
```

**Next Lecture**: Python Basics - variables, data types, and control flow

---

## Troubleshooting

### Python not recognized
- **Windows**: Ensure "Add Python to PATH" was checked during installation
- **macOS/Linux**: Use `python3` instead of `python`

### Git not recognized
- Restart your terminal after installation
- Check PATH settings

### VS Code command not working
- Restart terminal after installation
- On macOS: Open VS Code, press Cmd+Shift+P, type "shell command", select "Install 'code' command in PATH"

---

## Quick Verification Script

Run this to check all installations:

```bash
python --version && git --version && code --version
```

or

```bash
python3 --version && git --version && code --version
```