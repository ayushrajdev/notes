# Operating Systems & Process Management - Complete Guide

## Table of Contents
- [Operating System Fundamentals](#operating-system-fundamentals)
- [CPU Architecture](#cpu-architecture)
- [Processes & Threads](#processes--threads)
- [Browser Architecture](#browser-architecture)
- [Environment Variables](#environment-variables)
- [WSL & Virtual Machines](#wsl--virtual-machines)
- [Linux Fundamentals](#linux-fundamentals)
- [File Systems & Paths](#file-systems--paths)
- [File Permissions](#file-permissions)
- [Executable Files](#executable-files)
- [Commands & PATH](#commands--path)
- [Node.js Process API](#nodejs-process-api)

---

## Operating System Fundamentals

### Why Do We Need an Operating System?

#### 1. Resource Management
- Hardware resources (CPU, RAM, I/O devices, storage) are limited
- The OS manages and allocates them efficiently so multiple programs can run without conflict
- **Example**: You can listen to music while browsing the web because the OS schedules CPU time for both tasks

#### 2. Ease of Use
- Without an OS, users would need to write low-level machine instructions to interact with hardware
- The OS provides a user interface (CLI or GUI) for easy command execution
- **Example**: Instead of writing assembly code to read a file, you just double-click it

> **Summary**: Without an OS, you'd have to manually control every part of the hardware for every task. The OS makes computers usable, secure, efficient, and user-friendly.

### What is a Kernel?
A Kernel is the core part of an Operating System that:
- Allocates memory, CPU, and disk to applications
- Enables applications to communicate with hardware
- Manages system resources

> The OS is software that manages the CPU, RAM, and disk for other software, deciding how much resources are allocated to which programs.

---

## CPU Architecture

### Types of CPUs
- **Single-core CPU** – Can execute one task at a time
- **Multi-core CPU** – Modern CPUs (dual-core, quad-core, octa-core, etc.) have multiple cores, allowing true multitasking
- **GPUs** – Specialized processors designed for graphics and parallel computations

**Key Formulas**:
- Number of cores = Number of processes that can run simultaneously
- CPU Usage per core: If CPU has 12 logical cores → one core = 100/12 = 8.33% of total CPU

---

## Processes & Threads

### Programs vs Processes

| Concept | Definition | Nature |
|---------|------------|--------|
| **Program** | The code or instructions | Static |
| **Process** | The program while it's running | Dynamic |

### Process Characteristics
- When a process starts, the OS assigns it a unique **Process ID (PID)**
- A process can start sub-processes (e.g., Node.js can spawn child Node.js processes)
- In Node.js: `console.log(process)` shows current process information
- Node.js server runs as a process with the server OS environment

### Spawning Processes vs Threads

#### Process Spawning
- Creates a new sub-process with its own memory, CPU, and resources
- **Slower** due to resource allocation
- Child processes are independent

#### Thread Spawning
- Creates a thread within a process
- **Faster** and more efficient
- Shares parent process resources and memory
- Threads have their own **Thread ID (TID)**

### Context Switching

Context switching allows a single-core machine to run multiple processes by rapidly switching between them.

#### Types of Context Switching
1. **Process Context Switching** – Switching between different processes
2. **Thread Context Switching** – Switching between threads of same process (lighter and faster)

When multiple apps are opened:
1. Each creates its own process
2. OS switches processes between CPU cores
3. All apps run concurrently through time-sharing

---

## Threads

### What is a Thread?
A thread is the smallest unit of execution within a process.

### Thread Characteristics
- Lightweight process that runs independently
- Shares process resources (memory, files) with other threads
- Each thread has its own **Thread ID**
- Executed on CPU cores with context switching

### Main Thread
- By default, every process creates a single thread called the **main thread**
- When we say "process is executed", we mean the main thread is running on a CPU core

### Concurrency vs Parallelism

| Concept | Definition | Implementation |
|---------|------------|----------------|
| **Concurrency** | Multiple threads execute on one core through time-slicing | Single core switches between threads |
| **Parallelism** | Multiple threads execute simultaneously on multiple cores | Each thread runs on different core without blocking |

---

## Browser Architecture

A browser (Chrome, Firefox, Edge) is a **multi-process application**.

### Chrome's Multi-Process Architecture
- Each tab is usually a separate process
- Inside each tab's process, there are multiple threads
- V8 engine runs in the main thread and executes JavaScript
- Other tasks (I/O, timers, rendering) run on different threads
- **JS itself runs single-threaded on the main thread**

### Example: 3 Chrome Tabs

Each tab has its own:
- **V8 engine instance**
- **Memory heap & garbage collector**
- **Event loop** tied to that V8 instance
- **Isolated memory** (can't access other tabs' JS objects or DOM)
- **Web APIs, queues, and event loop** (completely isolated)

**Benefits**:
- If one tab crashes (infinite loop), others remain functional
- Memory isolation prevents interference
- Better security and stability

---

## Environment Variables

Environment variables are key-value pairs stored in the OS environment that define configuration values and settings for processes. They act like global variables for the entire OS session.

### Types of Environment Variables

1. **System variables** – Available system-wide
2. **User-specific variables** – Available for a specific user
3. **Process-specific variables** – Available only to a specific process

### Environment Variable Inheritance

- Every process creates its own environment variables
- Child processes inherit parent process environment variables
- **Values passed by value**: Changes in child don't affect parent

### Setting Environment Variables

#### Bash (Linux/Mac/WSL)

```bash
# Temporary (current session only)
export PORT=5500

# Permanent (add to .bashrc)
echo 'export PORT=5500' >> ~/.bashrc
# Note: .bashrc is executed first when opening new terminal
```

#### Windows PowerShell

```powershell
# User-specific variable
setx myvar "hello"

# System variable (requires administrator)
setx system_node_variable "value" /M
```

#### From Bash Terminal (Windows)

```bash
# Run PowerShell command from bash
powershell -Command "setx system_node_variable 'wowow' /M"
```

> **Note**: Bash terminal is made for Unix OS. Use PowerShell commands with `powershell -Command` prefix.

#### From Node.js

```javascript
const {exec} = require("child_process")
exec('powershell -Command "setx system_node_variable \'wowow\' /M"')
```

### dotenv Package

A small Node.js package that loads environment variables from a `.env` file into `process.env`.

**Purpose**: Store secrets, API keys, and database URLs without hardcoding them in source code.

```javascript
require('dotenv').config();
console.log(process.env.API_KEY);
```

### Node.js Process Environment

The Node.js `process` object contains all environment variables:
- System variables
- User-specific variables
- Process-specific variables

Access them via: `process.env.VARIABLE_NAME`

---

## WSL & Virtual Machines

### WSL (Windows Subsystem for Linux)

WSL is a feature in Windows 10/11 that lets you run a Linux environment directly on Windows without needing a virtual machine or dual boot.

**Key Features**:
- Run Linux natively on Windows
- Access Linux commands, tools, and environments
- No VM overhead

### WSL File System

Linux file system is very different from Windows:
- Files and folders created in: `/home/username/`
- Windows drives mounted under `/mnt`:
  - `C:\` → `/mnt/c/`
  - `D:\` → `/mnt/d/`

#### Navigating Between Systems

```bash
# Navigate to Windows files from WSL
cd /mnt/c/Users/YourName/Documents

# WSL root is not C:\ but a virtual Linux filesystem
cd /  # Linux root directory
```

#### Default Directories

| Shell Type | Default Directory |
|------------|-------------------|
| Windows Command Prompt/PowerShell | `C:\Users\YourName>` |
| Ubuntu Shell (WSL) | `/home/username` |

### Creating Linux File System in WSL

When you install a Linux distribution (Ubuntu) on WSL:
1. It creates a Linux file system inside Windows
2. Root folder `/` is a virtual Linux filesystem (not `C:\`)
3. You can access Windows files from WSL through `/mnt`

---

## Virtual Machines (VMs)

A Virtual Machine is a software-based computer that runs inside another physical computer. It behaves like a real computer with its own CPU, memory, storage, and OS.

### VM Terminology

| Term | Definition |
|------|------------|
| **Host** | The physical computer running the VM |
| **Guest** | The VM itself |
| **Hypervisor** | VM software that runs on host OS or directly on hardware |

### Key Components

- **Virtual RAM** – Memory allocated from host system
- **Virtual Storage** – Virtual hard disk (file stored on host)
- **Virtual Network** – Simulates network connections
- **Guest OS** – Operating system installed inside VM (Linux, Windows, etc.)

### How VMs Work

1. Install VM software on host OS (Windows, macOS, Linux)
2. Create new virtual machine
3. Install Linux distribution (Ubuntu, Fedora, Debian) on it
4. Linux VM runs in a window like a normal application

> A VM is a "computer inside a computer" that runs an OS and applications in a virtual environment.

**Benefit**: Fully functional Linux OS inside another operating system without dual-booting.

---

## Linux Fundamentals

### What is Linux?

Linux is an open-source operating system **kernel**.

- The **kernel** manages hardware, memory, and processes
- Linux itself is just the kernel
- Combined with software and tools, it becomes a Linux OS

### Analogy

- **Linux kernel** = Engine of a car 🚗
- **Linux distribution** = Complete car with seats, wheels, dashboard

> The engine makes it work, but you need the whole car to drive comfortably.

### Linux Distributions

A Linux distribution is a complete operating system built on top of the Linux kernel.

**Popular Examples**:
- Ubuntu
- Fedora
- Debian
- Arch Linux
- CentOS

---

## File Systems & Paths

### Absolute Path

The full path from the root of the file system.

**Windows**: Starts with drive letter
```
C:\Users\Ayush\Documents\file.txt
```

**Linux**: Starts with `/` (root directory)
```
/home/ayush/Documents/file.txt
```

### Relative Path

The path relative to your current working directory (CWD).

**Windows**: `Documents\file.txt`
**Linux**: `Documents/file.txt`

### Path Separators

- **Windows**: Uses backslash `\`
- **Linux**: Uses forward slash `/`

> **Note**: In programming on Windows, use `\\` because `\` is an escape character.

### Server File Systems

On servers, **Linux path system is used** (forward slashes).

---

## File Types in Linux

When listing files with `ls -l`, the first character indicates type:

| Symbol | Type | Description |
|--------|------|-------------|
| `l` | Symbolic link | Points to a file or folder |
| `-` | Regular file | Normal file |
| `d` | Directory | Folder |

### Symbolic Links

Symbolic links are shortcuts that point to another file or folder location.

```bash
# Create symbolic link
ln -s /path/to/original /path/to/link
```

---

## File Permissions

### Writing to Files (Bash)

```bash
# Overwrite file (creates if doesn't exist)
echo "Hello World" > file.txt

# Append to file
echo "Another line" >> file.txt
```

### Types of File Permissions

1. **Read (r)** – View file contents or list directory
2. **Write (w)** – Modify file or create/delete files in directory
3. **Execute (x)** – Run file as program or enter directory

**Windows**: Read and execute are combined
**Linux**: All three are separate

### Permission Groups

File permissions consist of **10 characters**:

```
drwxr-xr--
│└┬┘└┬┘└┬┘
│ │  │  └─── Others permissions
│ │  └────── Group permissions
│ └───────── Owner (user) permissions
└─────────── File type (d=directory, -=file, l=link)
```

Example breakdown:
```
-rwxr-xr--  1 ayush staff 1234 Oct 2 file.sh
│└┬┘└┬┘└┬┘
│ │  │  └─── Others: read only (r--)
│ │  └────── Group: read + execute (r-x)
│ └───────── Owner: read + write + execute (rwx)
└─────────── Regular file (-)
```

### Directory Permissions

In Linux, everything is a file, even directories.

For directories:
- **r (read)** → List directory contents (`ls`)
- **w (write)** → Create or delete files inside
- **x (execute)** → Enter directory (`cd`) and access files

> An "executable directory" has the `x` permission set, allowing you to enter it.

### Changing Permissions

#### Symbolic Method

```bash
chmod u+x file.sh    # Add execute for owner (user)
chmod g-w file.sh    # Remove write from group
chmod o=r file.sh    # Set others to read-only
chmod +x file.sh     # Add execute for all (user, group, others)
chmod -x src/        # Remove execute from directory (can't cd into it)
```

#### Numeric (Octal) Method

Each permission has a numeric value:

| Permission | Value |
|------------|-------|
| `r` (read) | 4 |
| `w` (write) | 2 |
| `x` (execute) | 1 |
| `-` (none) | 0 |

**User Categories**:
- Owner (u) → first digit
- Group (g) → second digit
- Others (o) → third digit

**Common Permission Examples**:

| Permission | Owner | Group | Others | Octal |
|------------|-------|-------|--------|-------|
| `rw-r--r--` | rw- (6) | r-- (4) | r-- (4) | **644** |
| `rwxr-xr-x` | rwx (7) | r-x (5) | r-x (5) | **755** |
| `rwx------` | rwx (7) | --- (0) | --- (0) | **700** |
| `rw-rw-r--` | rw- (6) | rw- (6) | r-- (4) | **664** |

```bash
chmod 755 file.sh   # Owner: rwx, Group: r-x, Others: r-x
chmod 644 file.txt  # Owner: rw-, Group: r--, Others: r--
chmod 700 secret.sh # Owner: rwx, Group: ---, Others: ---
```

### Default File Permissions in Linux

When you create a new file in Linux:
- It is **readable and writable**
- It is **NOT executable** by default

You must explicitly add execute permission:
```bash
chmod +x script.sh
```

### Git and File Permissions

Git tracks the executable bit for files.

| Permission | Tracked by Git? |
|------------|-----------------|
| Read/Write (`r/w`) | ❌ No |
| Execute (`x`) | ✅ **Yes** (Git only tracks executable bit) |
| Ownership/Groups/Timestamps | ❌ No |

**How it works**:
- If a file is executable (`chmod +x file.sh`) and committed, Git remembers it
- When someone clones the repo, Git sets the executable bit
- If executable bit is removed (`chmod -x`), Git sees it as a change
- Git doesn't track differences like `644` vs `600` (read/write permissions)

### Windows File Permissions

- In Windows, newly created files/folders have **all permissions** (read, write, execute) for user, group, and others
- From Linux environment (WSL), you can **only change write permissions** of Windows files

---

## Executable Files

### What is an Executable File?

An executable file contains instructions a computer can directly run or execute, instead of just storing data.

**Characteristics**:
- Contains machine code (binary) or script instructions
- OS can run them directly
- They "do something" rather than just "store something"

### Types of Executable Files

#### 1. Binary Executables

- Compiled from languages like C, C++, Rust
- Directly executed by the CPU
- Contains binary machine code
- **Examples**: `notepad.exe`, `ls` in Linux

#### 2. Script Executables

- Contain human-readable code
- Require an interpreter (Python, Bash, Perl)
- **Examples**: `script.py`, `install.sh`

**Important**: In Windows, all text files can be executable. Script files need appropriate interpreters.

### Script File Extensions

| OS | Script Extension |
|----|------------------|
| Bash (Linux/Mac) | `.sh` |
| PowerShell (Windows) | `.bat` or `.ps1` |

---

## Commands & PATH

### Types of Commands

#### 1. Internal (Built-in) Commands
- Part of the shell itself
- No separate executable file needed
- **Faster** (shell executes directly)
- **Examples**: `cd`, `echo`, `pwd`

#### 2. External Commands
- Separate executable files
- Stored in directories like `/bin`, `/usr/bin`, `/usr/local/bin`
- Shell finds them using `PATH` variable
- **Examples**: `ls`, `grep`, `node`

#### 3. Aliases
- Custom shortcuts for commands
- Defined in shell config files (`~/.bashrc`)

```bash
alias ll='ls -l'   # 'll' will run 'ls -l'
```

#### 4. Shell Functions
- User-defined functions in shell
- Run in the shell process

```bash
greet() {
    echo "Hello, $1!"
}
greet Ayush   # Output: Hello, Ayush!
```

#### 5. Scripts
- Files containing series of commands
- Can be shell scripts (`.sh`), Python scripts, etc.
- Must have execute permission (`chmod +x script.sh`)

```bash
./backup.sh   # Run shell script
```

### Checking Command Type

```bash
# Show command type
type pwd
# Output: pwd is a shell builtin

type ls
# Output: ls is aliased to `ls -F --color=auto --show-control-chars'

# Show path of executable
which node
# Output: /usr/local/bin/node
```

### Command Priority Order

When you type a command, Bash checks in this order:

1. **Alias** – Checks if command matches any alias
2. **Functions** – Checks for shell functions
3. **Built-ins** – Checks for built-in shell commands
4. **Hash Table** – Checks cached executable paths
5. **Executable Files** – Searches `PATH` directories

---

## Understanding PATH Variable

### What is PATH?

`PATH` is an environment variable that tells the shell where to look for executable files.

**Without PATH**: You'd need to type full path to every program.

### How PATH Works

```bash
# View PATH
echo $PATH
# Example output:
# /usr/local/bin:/usr/bin:/bin:/usr/local/sbin:/usr/sbin:/sbin
```

**Process**:
1. You type: `ls`
2. Shell checks if `ls` is a built-in command
3. If not, searches directories in `PATH` (in order)
4. Runs first matching executable found

### Command Search Flow

```
You type command
       │
       ▼
Shell receives command
       │
       ▼
Is it built-in? ──► Yes → Execute directly
       │
      No
       ▼
Search PATH directories (in order):
       │
       ▼
/usr/local/bin → Found? ──► Yes → Execute
       │
      No
       ▼
/usr/bin → Found? ──► Yes → Execute
       │
      No
       ▼
/bin → Found? ──► Yes → Execute
       │
      No
       ▼
Error: command not found
```

### Hash Table Optimization

The shell maintains a **hash table** of commands for faster execution.

**How it works**:
1. First time you type `ls`: Shell searches `PATH` and finds `/bin/ls`
2. Shell caches path in hash table
3. Next time you type `ls`: Shell uses cached path (faster!)

---

## bin Directories

### What is bin?

`bin` stands for **binary**. It contains:
- Binary executables (compiled programs)
- Scripts that can run as commands

### Common bin Directories

#### `/bin`
- Essential commands for system boot and basic operations
- **Examples**: `ls`, `cp`, `mv`, `bash`
- Must be available even if other parts aren't mounted

#### `/usr/bin`
- Most user-level programs and applications
- **Examples**: `python`, `git`, `vim`

#### `/sbin` and `/usr/sbin`
- System binaries (admin tools for root users)
- **Examples**: `ifconfig`, `shutdown`, `iptables`

#### `/usr/local/bin`
- Programs installed manually by user/admin
- Takes priority over `/usr/bin` if listed first in `PATH`

### Program bin Directories

Applications like Node.js, MongoDB, MySQL have their own `bin` folders:
- `/usr/local/nodejs/bin/` → Contains `node`, `npm`
- `/usr/local/mongodb/bin/` → Contains `mongosh`
- `/usr/local/mysql/bin/` → Contains `mysql`

**Commands** like `node`, `mongosh`, `mysql` are executable files that run when you type them in terminal.

> These executable files are checked in the system's `PATH` variable.

---

## Node.js Process API

The Node.js `process` object provides information and control over the current Node.js process.

### Accessing Process Properties

```javascript
// Command-line arguments
process.argv;

// Environment variables
process.env;

// Current process ID
process.pid;

// Parent process ID
process.ppid;

// Operating system platform
process.platform;

// Node.js version
process.version;

// Node.js and dependencies versions
process.versions;

// Processor architecture
process.arch;
```

### Using Process Methods

```javascript
// Current working directory
process.cwd();

// Change working directory
process.chdir("/tmp");

// Memory usage
process.memoryUsage();

// Process uptime (seconds)
process.uptime();

// Exit process
process.exit(0);

// Kill process
process.kill(process.pid);

// Emit custom warning
process.emitWarning("This is a custom warning message!", {
  code: "MY_WARNING_CODE",
  detail: "This is some additional warning detail.",
});
```

### Interacting with Streams

```javascript
// Write to stdout
process.stdout.write("Hello, stdout!\n");

// Write to stderr
process.stderr.write("Hello, stderr!\n");

// Read from stdin
process.stdin.on("data", (data) => {
  console.log("Received:", data.toString());
});
```

### Event Loop Integration

```javascript
// Execute on next tick of event loop
process.nextTick(() => {
  console.log("This runs on next tick");
});
```

### Event Listeners

```javascript
// Exit event
process.on("exit", (code) => {
  console.log(`Process exiting with code: ${code}`);
});

// Warning event
process.on("warning", (warning) => {
  console.warn(warning.name);
  console.warn(warning.message);
  console.warn(warning.stack);
});

// Uncaught exception
process.on("uncaughtException", (err) => {
  console.error("Uncaught Exception:", err);
});

// Unhandled promise rejection
process.on("unhandledRejection", (reason, promise) => {
  console.error("Unhandled Rejection at:", promise, "reason:", reason);
});
```

---

## Quick Reference

### Essential Linux Commands

```bash
ls -l              # List files with details
pwd                # Print working directory
cd /path/to/dir    # Change directory
chmod +x file.sh   # Make file executable
echo "text" > file # Write to file (overwrite)
echo "text" >> file # Append to file
which command      # Show command path
type command       # Show command type
```

### Essential Node.js Process Commands

```javascript
console.log(process.cwd());      // Current directory
console.log(process.env.PATH);   // PATH variable
console.log(process.platform);   // OS platform
console.log(process.pid);        // Process ID
```

### Permission Quick Reference

```bash
chmod 755 file.sh   # rwxr-xr-x (common for scripts)
chmod 644 file.txt  # rw-r--r-- (common for files)
chmod 700 secret    # rwx------ (private file)
chmod u+x file      # Add execute for owner
chmod -x file       # Remove execute for all
```
