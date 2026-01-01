# 🖥️ Terminal & Bash Command Guide

## 📌 Why Learn Terminal?

- **Server Access**: We need to learn terminal to access and manage servers
- **Deployment**: Apps are deployed on Linux servers
- **Remote Access**: Servers are accessed through Bash terminal
- **Installation**: Bash comes pre-installed with Git

---

## 🎯 Understanding CLI (Command Line Interface)

### What is CLI?

**CLI** stands for **Command Line Interface**

A CLI tool is a program that you run and control using text commands instead of graphical interfaces (no buttons, menus, or icons).

### How CLI Works

1. You type commands into a **shell** (inside a terminal)
2. The CLI tool executes those commands
3. The shell passes your command to the OS
4. The OS executes the tool and provides access to files, processes, or networks based on permissions

### Key Benefits

- ✅ Manage servers via SSH using only CLI tools
- ✅ No graphical interface needed
- ✅ Direct communication with the OS
- ✅ Very powerful for system administration

**Example**: `ssh user@server` → Connect to a remote machine

---

## 🪟 What is a Terminal?

A **terminal** is a program or window that lets you interact with your computer using text commands.

### Important Points

- Terminals **don't execute commands** themselves
- They provide a space to type commands
- They **host a shell** inside them
- A **shell** is the program that interprets commands and interacts with the OS

### Terminal Examples

| Operating System | Terminal Applications |
|-----------------|----------------------|
| **macOS** | Terminal.app, iTerm2 |
| **Linux** | GNOME Terminal, Konsole |
| **Windows** | Command Prompt, Windows Terminal, PowerShell |

> 💡 Think of a terminal like a window or interface for typing commands.

---

## 🐚 Bash Scripting

**Bash** is a scripting language used in Unix/Linux environments.

- Files with `.sh` extension are Bash script files
- You can execute programs written in these files

---

## 📝 Essential Bash Commands

### Basic Navigation & Information

| Command | Description |
|---------|-------------|
| `echo` | Print text to the terminal |
| `pwd` | **P**rint **W**orking **D**irectory (shows current location) |
| `whoami` | Displays the current user |
| `cd` | **C**hange **D**irectory (navigate between folders) |
| `cd ../` | Move one folder up |
| `cd test.sh` | Move into test.sh directory |

### Understanding Directory Symbols

- `..` → One level up (parent directory)
- `.` → Current directory (single dot)

---

### 📂 Listing Files & Directories

**`ls` Command** (Full form: **list**)

Used to list the contents of a directory (files and folders).

```bash
ls        # List files and folders
ls -a     # Show hidden files (files starting with .)
```

---

### ➕ Creating Files & Directories

| Command | Description |
|---------|-------------|
| `touch filename` | Create a new file |
| `mkdir dirname` | Create a new directory |

---

### 📋 File Operations

#### Copying Files
```bash
cp ../serve.mjs src    # Copy file from parent dir to src folder
```

#### Moving Files
```bash
mv ../serve.mjs src    # Move (cut & paste) file to src folder
```

#### Deleting Files & Folders
```bash
rm app.js          # Delete a file
rm -r src          # Delete folder and its contents recursively
rmdir src          # Delete an empty folder only
```

---

### 📖 Viewing & Editing Files

#### View File Contents
```bash
cat app.js         # Display file contents in terminal
```

#### Edit Files with Text Editors

##### Nano Editor
```bash
nano app.js        # Open file in Nano editor (beginner-friendly)
```

##### Vim Editor
```bash
vim app.js         # Open file in Vim editor (advanced)
```

---

## ⚙️ Vim Editor Commands

Vim is a powerful but complex text editor. Here are essential commands:

| Command | Description |
|---------|-------------|
| `Esc` | Exit from Insert mode |
| `:w` | **W**rite (save) changes |
| `:q` | **Q**uit the editor |
| `:q!` | Force quit without saving |
| `:wq` | Save and quit |

> 💡 **Tip**: Press `i` to enter Insert mode and start typing.

---

## 🎨 Customizing Your Shell

### The Prompt

A **prompt** is the text or symbol displayed by the shell indicating it's ready to accept commands.

**Example**: `user@machine:~$`

### Customizing the Prompt

You can change the prompt string using the `PS1` variable:

```bash
PS1="MyPrompt> "    # Changes your prompt to "MyPrompt>"
```

---

## 🔄 Shell Initialization

### `.bashrc` File

Every time you open a Bash shell, it automatically runs the **`.bashrc`** file.

- Located in your home directory (`~/.bashrc`)
- Used to set up environment variables, aliases, and custom configurations
- Great for personalizing your shell experience

**Example**: Add aliases to `.bashrc`
```bash
alias ll='ls -la'         # Create shortcut for ls -la
alias gs='git status'     # Create shortcut for git status
```

---

## 📚 Quick Reference Summary

| Category | Commands |
|----------|----------|
| **Navigation** | `cd`, `pwd`, `ls` |
| **File Creation** | `touch`, `mkdir` |
| **File Operations** | `cp`, `mv`, `rm`, `rmdir` |
| **View/Edit** | `cat`, `nano`, `vim` |
| **System Info** | `whoami`, `echo` |

---

## 🎓 Best Practices

1. ✅ Always double-check before using `rm -r` (permanent deletion)
2. ✅ Use `ls -a` to see hidden configuration files
3. ✅ Practice Vim commands in a test file first
4. ✅ Customize `.bashrc` for better productivity
5. ✅ Learn SSH for remote server management

---

*Happy Learning! 🚀*
