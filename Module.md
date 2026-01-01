# Node.js Module System - Complete Guide

## 📚 What Are Modules?

Modules are reusable blocks of code in Node.js that can be imported and used across your application. Every `.js` file in a Node.js project is treated as a separate module by default, helping you organize code into separate files and encapsulate functionality.

### Key Principle: File = Module

- Every `.js` file gets its own scope
- Variables and functions declared in one file are **private** unless explicitly exported
- Prevents global namespace pollution (unlike browsers where scripts can overwrite each other)

---

## 🔄 How Modules Work

```javascript
// Everything you declare is private by default
const myVar = 42;

// Export what you want to share
module.exports = { myVar };

// Import from another module
const module = require('./path');
```

### Module Loading Process

1. **Resolve** the module path
2. **Check** if module is in `require.cache`
   - If yes → return cached exports (module runs only once)
   - If no → execute the module code
3. **Cache** the `module.exports` in `require.cache` object

---

## 📊 Node.js vs Browser Module Comparison

| Feature | Node.js | Browser (ESM) | Browser (Classic Script) |
|---------|---------|---------------|--------------------------|
| **Scope** | Each file = module | Each file = module | Global |
| **Import/Export** | `require`/`module.exports` or `import`/`export` | `import`/`export` | Not supported |
| **Globals** | Private by default | Private by default | Added to `window` |

---

## 🎯 Types of Modules

### 1️⃣ Core Modules (Built-in)

Built-in with Node.js — no installation needed. Code exists in the node executable file.

**Examples:** `fs`, `http`, `path`, `os`, `url`, `crypto`

### 2️⃣ External Modules (Third-party)

Created by the community and installed via npm. Stored in `node_modules` folder.

**Examples:** `express`, `lodash`, `mongoose`, `axios`

### 3️⃣ User-defined Modules (Local)

Modules you create in your project. Stored as local `.js` (CJS) or `.mjs` (ESM) files.

- Can be CommonJS or ES Module
- Must use relative path (`./` or `../`) when importing
- **Examples:** `math.js`, `utils.js`

---

## ⚙️ Module Systems: CommonJS vs ES Modules

### CommonJS (CJS)

**Used in:** Node.js (default before ES Modules)

```javascript
// Export
module.exports = { add, subtract };

// Import
const math = require('./math');
```

**Characteristics:**
- Synchronous loading (modules load immediately)
- Each file has private scope
- Requires a bundler (like Webpack) for browser use
- File extension not required

### ES Modules (ESM)

**Used in:** Modern JavaScript (Node.js ≥ v12, modern browsers)

```javascript
// Export
export const pi = 3.14;
export function add(a, b) { return a + b; }

// Import
import { pi, add } from './math.js';
```

**Characteristics:**
- Asynchronous loading (supports dynamic imports)
- Works in Node.js and browsers natively
- Top-level variables are module-scoped
- File extension **required**
- `import` statements are hoisted
- `await` can be used at top level
- Strict mode enabled by default
- Loaded in another thread

### How to Use ESM in Node.js

**Option 1:** Use `.mjs` file extension
```bash
node app.mjs
```

**Option 2:** Add to `package.json`
```json
{ "type": "module" }
```

**Option 3:** Use `.cjs` for CommonJS in ESM project
```json
// package.json with "type": "module"
// Use file.cjs for CommonJS modules
```

### Interoperability

**Import CommonJS in ESM:** ✅ Works
```javascript
// math.cjs (CommonJS)
module.exports = { add: (a, b) => a + b };

// app.mjs (ESM)
import math from './math.cjs';
console.log(math.add(2, 3)); // 5
```

**Import ESM in CommonJS:** ❌ Requires workaround
`require()` doesn't support ESM directly

---

## 📊 CommonJS vs ES Modules Comparison

| Feature | CommonJS | ES Modules |
|---------|----------|-----------|
| **Import** | `require()` | `import` |
| **Export** | `module.exports` / `exports` | `export` / `export default` |
| **Loading** | Synchronous | Asynchronous |
| **Scope** | Wrapped in function | Native module scope |
| **Globals** | `__filename`, `__dirname`, `module` | `import.meta.url` |
| **Caching** | `require.cache` | Internal cache (live bindings) |
| **Browser Support** | No (needs bundler) | Yes (native) |
| **File Extension** | Optional | Required |
| **Export Limit** | Single value only | Multiple values allowed |
| **Strict Mode** | Not by default | Enabled by default |

---

## 🔌 Understanding module.exports and exports

```javascript
// By default
module.exports = {}

// exports is an alias
exports === module.exports // true

// Internally
let exports = module.exports;
```

**⚠️ Important:** Only assign to `module.exports`, not `exports` if you want to export something custom.

```javascript
// ✅ Correct
module.exports = { add: (a, b) => a + b };

// ❌ Wrong (won't work)
exports = { add: (a, b) => a + b };
```

---

## 🔍 Advanced Module Concepts

### The Module Wrapper Function

When Node.js runs a file, it doesn't execute it directly. Instead, it wraps your code:

```javascript
(function (exports, require, module, __filename, __dirname) {
  // Your file code goes here
})();
```

**Node.js automatically injects 5 arguments:**

| Argument | Purpose |
|----------|---------|
| `exports` | Shortcut to export things |
| `require` | Function to import other modules |
| `module` | Metadata about the current module |
| `__filename` | Absolute path of the current file |
| `__dirname` | Absolute path of the current directory |

### import.meta

A special object available in ES Modules that provides metadata about the current module. ESM equivalent of `__filename` and `__dirname`.

```javascript
console.log(import.meta.url); // file:// URL of current module
```

### module.loaded

Tells you if a module is fully executed.

- `false` while the module is still running
- `true` after execution completes

```javascript
// Check if other modules are loaded
const isLoaded = require.cache[modulePath].loaded;
```

### module.paths

Array of directory paths Node.js searches when calling `require('someModule')`.

```javascript
[
  '/Users/ayush/project/node_modules',
  '/Users/ayush/node_modules',
  '/Users/node_modules',
  '/node_modules'
]
```

**Note:** Only used for non-relative and non-core modules. Relative paths (like `./math.js`) skip this search.

### module.isPreloading()

Detects if a file was loaded with Node.js's `--require` (`-r`) flag.

```bash
node -r ./init.js app.js
```

Useful for setting up globals, enabling transpilers, or initializing logging before the main app runs.

---

## 📦 Packages and package.json

### What is a Package?

A package is a collection of one or more modules bundled together, usually containing a `package.json` file.

**Example Structure:**
```
my-utils/
├── package.json
├── index.js
├── math.js
└── string.js
```

**Example package.json:**
```json
{
  "name": "my-utils",
  "version": "1.0.0",
  "main": "index.js"
}
```

### Module vs Package

- **Relative path** (`./math.js`, `../sum`) → Acts as a **module**
- **Folder name** or **package name** → Acts as a **package/library**

When you give a package name, Node.js:
1. First checks core modules
2. Then checks `node_modules` folder

### Installing and Publishing Packages

```bash
npm init                    # Initialize a Node.js project
npm login                   # Login to npm
npm publish                 # Publish your package to npm
```

### key package.json Fields

```json
{
  "dependencies": {
    "express": "^4.19.0"    // Packages needed to run
  },
  "devDependencies": {
    "nodemon": "^3.0.0"     // Packages for development only
  }
}
```

### npm Scripts

Shortcuts for commands defined in `package.json`. Special scripts (`start`, `test`, `restart`, `stop`) don't need the `run` keyword.

```bash
npm start           # Instead of: npm run start
npm test            # Instead of: npm run test
npm run custom      # Custom scripts require "run"
```

### Watching File Changes

```bash
node --watch app.js     # Auto-re-executes on file changes
```

---

## 📋 package-lock.json

Automatically generated by npm when you install or update dependencies.

**Why it matters:**
- Locks the **exact version** installed
- Ensures all nested packages use the same versions on every machine
- Without it, different versions could be installed on different machines

---

## 🔢 Semantic Versioning (SemVer)

Version format: **MAJOR.MINOR.PATCH** (e.g., `1.4.2`)

### Version Parts Explained

| Part | Name | Meaning | Example |
|------|------|---------|---------|
| `1` | **MAJOR** | Breaking changes (incompatible API) | `1.0.0` → `2.0.0` |
| `4` | **MINOR** | New features (backward-compatible) | `1.4.0` → `1.5.0` |
| `2` | **PATCH** | Bug fixes (backward-compatible) | `1.4.2` → `1.4.3` |

### Version Range Symbols

| Symbol | Meaning | Example | Allowed Versions |
|--------|---------|---------|------------------|
| `^` | Minor and patch updates | `^1.2.3` | `>=1.2.3 <2.0.0` |
| `~` | Patch updates only | `~1.2.3` | `>=1.2.3 <1.3.0` |
| None | Exact version | `1.2.3` | `1.2.3` only |
| `*` | Any version | `*` | All versions |
| `>=`, `<=`, `<`, `>` | Comparison | `>=1.2.0` | 1.2.0 and above |

---

## 🖥️ CLI vs Library Packages

### CLI (Command Line Interface) Package

An npm package you run directly from the terminal — provides executable commands.

```bash
npm install -g package-name
package-name [options]
```

### Library Package

Meant to be imported and used in code, not run in the terminal.

```javascript
const library = require('library-name');
library.function();
```

### npx

Searches for and executes any file (not just JavaScript). Can run CLI packages without installing globally.

```bash
npx create-react-app my-app
```

---

## #️⃣ Shebang (#!)

A special line at the start of an executable script that tells the OS which interpreter to use.

**Works on:** Unix-like systems (Linux, macOS) only

**Format:**
```bash
#!/path/to/interpreter
```

**Examples:**

| Language | Shebang | Interpreter |
|----------|---------|-------------|
| Bash | `#!/bin/bash` | Bash shell |
| Python | `#!/usr/bin/env python3` | Python 3 |
| Node.js | `#!/usr/bin/env node` | Node.js |
| Perl | `#!/usr/bin/perl` | Perl |

**Usage:**
```bash
#!/usr/bin/env node
console.log('This runs directly as a command!');
```

Make it executable:
```bash
chmod +x script.js
./script.js
```

---

## 📚 Quick Reference

### Create a Module
```javascript
// math.js
export const add = (a, b) => a + b;
export const subtract = (a, b) => a - b;
```

### Use a Module
```javascript
// app.js
import { add, subtract } from './math.js';
console.log(add(5, 3));  // 8
```

### Cache Behavior
```javascript
// Module executes only once
// Subsequent requires return cached version
const module1 = require('./data');
const module2 = require('./data'); // Same reference as module1
module1 === module2; // true
```

---

## 💡 Best Practices

1. **Use ESM** in new projects for better browser compatibility
2. **Organize code** into logical modules
3. **Use relative paths** for local modules (`./` or `../`)
4. **Lock versions** with `package-lock.json`
5. **Separate** dependencies from devDependencies
6. **Use `^`** for dependencies to allow minor updates
7. **Use `~`** for more stable versions
8. **Add shebang** to CLI packages for better UX
