# Node.js OS Module – Line by Line Explanation

Bhai, is lesson mein hum Node.js ke built-in `os` module ko samjhenge. Is module ki help se hum apne computer aur operating system ki information nikal sakte hain.

## 1. `os` module kya hai?

```javascript
const os = require("os");
```

- `os` ka full form **Operating System** hai.
- `require("os")` Node.js ke built-in OS module ko load karta hai.
- `const os` mein hum imported module ko store karte hain.
- Is module se computer ka platform, architecture, RAM, hostname, CPU aur user information mil sakti hai.
- Is module ko install karne ki zarurat nahi hoti, kyunki ye Node.js ke saath built-in aata hai.

## 2. `os.platform()`

```javascript
console.log("Platform:", os.platform());
```

**Kaam:** Computer ka operating system platform batata hai.

Example output:

```text
Platform: win32
```

Common values:

| Output | Meaning |
|---|---|
| `win32` | Windows |
| `linux` | Linux |
| `darwin` | macOS |

**Important:** `win32` ka matlab ye nahi ki Windows 32-bit hai. 64-bit Windows par bhi Node.js `win32` return kar sakta hai.

## 3. `os.arch()`

```javascript
console.log("Architecture:", os.arch());
```

**Kaam:** Node.js process ki CPU architecture batata hai.

Example output:

```text
Architecture: x64
```

Common values:

| Output | Meaning |
|---|---|
| `x64` | 64-bit x86 architecture |
| `arm64` | 64-bit ARM architecture |
| `ia32` | 32-bit x86 architecture |

**Samjho:** Ye batata hai ki Node.js kis architecture ke liye run ho raha hai.

## 4. `os.freemem()`

```javascript
console.log("Free Memory:", os.freemem());
```

**Kaam:** System ki available/free memory batata hai.

Example output:

```text
Free Memory: 4294967296
```

Ye value **bytes** mein hoti hai. Isliye ise MB ya GB mein convert kar sakte hain.

### Bytes ko MB mein convert karna

```javascript
console.log(
    "Free Memory:",
    (os.freemem() / (1024 * 1024)).toFixed(2),
    "MB"
);
```

### Bytes ko GB mein convert karna

```javascript
console.log(
    "Free Memory:",
    (os.freemem() / (1024 ** 3)).toFixed(2),
    "GB"
);
```

**Samjho:** Ye system ki currently available memory batata hai. Is value mein system ke hisaab se changes hote rehte hain.

## 5. `os.totalmem()`

```javascript
console.log("Total Memory:", os.totalmem());
```

**Kaam:** System ki total physical RAM batata hai.

Example output:

```text
Total Memory: 17179869184
```

Ye value bhi bytes mein hoti hai.

### GB mein convert karna

```javascript
console.log(
    "Total Memory:",
    (os.totalmem() / (1024 ** 3)).toFixed(2),
    "GB"
);
```

Example output:

```text
Total Memory: 16.00 GB
```

**Samjho:** Agar computer mein approximately 16 GB RAM hai, toh output lagbhag `16.00 GB` aa sakta hai.

## 6. `os.hostname()`

```javascript
console.log("Computer Name:", os.hostname());
```

**Kaam:** Computer ka hostname ya network par use hone wala system name return karta hai.

Example output:

```text
Computer Name: DESKTOP-ABC123
```

Windows mein computer name dekhne ke liye:

1. Settings open karo.
2. System par jao.
3. About open karo.
4. Device name check karo.

## 7. Complete practical project

Ab in sab methods ko ek Node.js project mein use karte hain.

### Step 1: Project folder banao

Terminal / CMD mein commands run karo:

```bash
mkdir os-practice
cd os-practice
```

### Step 2: JavaScript file banao

```text
os-practice/
└── system.js
```

### Step 3: `system.js` mein code likho

```javascript
const os = require("os");

// 1. Operating System Platform
console.log("Platform:", os.platform());

// 2. System Architecture
console.log("Architecture:", os.arch());

// 3. Free RAM in GB
console.log(
    "Free Memory:",
    (os.freemem() / (1024 ** 3)).toFixed(2),
    "GB"
);

// 4. Total RAM in GB
console.log(
    "Total Memory:",
    (os.totalmem() / (1024 ** 3)).toFixed(2),
    "GB"
);

// 5. Computer Name
console.log("Computer Name:", os.hostname());
```

### Step 4: Project run karo

```bash
node system.js
```

Example output:

```text
Platform: win32
Architecture: x64
Free Memory: 5.24 GB
Total Memory: 16.00 GB
Computer Name: DESKTOP-ABC123
```

**Note:** Free memory aur computer name ka output har computer par alag ho sakta hai.

## 8. Useful extra OS methods

OS module mein kuch aur useful methods bhi hain:

### `os.cpus()`

CPU / processor ke cores aur unki information return karta hai.

```javascript
console.log(os.cpus());
```

### `os.homedir()`

Current user ki home directory ka path return karta hai.

```javascript
console.log(os.homedir());
```

Example:

```text
C:\Users\YourName
```

### `os.uptime()`

System kitne seconds se running hai, ye batata hai.

```javascript
console.log("System Uptime:", os.uptime(), "seconds");
```

### `os.userInfo()`

Current logged-in user ki information return karta hai.

```javascript
console.log(os.userInfo());
```

### `os.tmpdir()`

Operating system ki temporary files wali directory ka path return karta hai.

```javascript
console.log(os.tmpdir());
```

## 9. Practice Questions

Khud code likhkar in questions ko solve karo:

1. `os.cpus()` ka use karke processor ki information print karo.
2. `os.homedir()` se home directory print karo.
3. `os.uptime()` se system kitne seconds se running hai, print karo.
4. `os.userInfo()` se current user ki information print karo.
5. Free RAM ko GB ki jagah MB mein print karo.
6. `os.tmpdir()` se temporary directory ka path print karo.
7. Total RAM aur free RAM dono GB mein print karo.

## 10. Quick Revision

| Method | Kya information deta hai? |
|---|---|
| `os.platform()` | Operating system platform |
| `os.arch()` | Node.js process architecture |
| `os.freemem()` | Available/free memory (bytes) |
| `os.totalmem()` | Total physical memory (bytes) |
| `os.hostname()` | Computer hostname |
| `os.cpus()` | CPU cores ki information |
| `os.homedir()` | User home directory |
| `os.uptime()` | System running time (seconds) |
| `os.userInfo()` | Current user ki information |
| `os.tmpdir()` | Temporary directory path |

**Yaad rakho:** `os` module ka use system aur computer ki information retrieve karne ke liye hota hai. Ye Node.js ka built-in module hai, isliye ise alag se install nahi karna padta.
