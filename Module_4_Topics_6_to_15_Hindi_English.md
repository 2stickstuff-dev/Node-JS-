+++++# Module 4: Node.js Modules & NPM (Topics 6–15)
## Hindi + English Notes with Practical Examples

> Examples use CommonJS (`require`). If your project uses `"type": "module"`, use ES module `import` syntax instead.

## 6. Built-in Modules

Built-in Modules woh modules hain jo Node.js ke saath already available hote hain. Inhe separately install nahi karna padta.

| Module | Use |
|---|---|
| `fs` | Files create, read, update, delete |
| `path` | File/folder paths manage |
| `os` | Operating system information |
| `http` | HTTP server create |
| `url` | URLs parse/manage |
| `crypto` | Hashing and cryptographic operations |
| `events` | Custom events handle |

### `fs` module

```js
const fs = require("fs");

// Create/write file
fs.writeFileSync("message.txt", "Hello Node.js!");

// Read file
const data = fs.readFileSync("message.txt", "utf8");
console.log(data);
```

Run: `node index.js`

Output: `Hello Node.js!`

`writeFileSync()` file write karta hai; `readFileSync()` file read karta hai. `Sync` ka matlab synchronous hai: operation complete hone tak next line wait karti hai.

Asynchronous version:

```js
const fs = require("fs");

fs.readFile("message.txt", "utf8", (error, data) => {
    if (error) {
        console.log("Error:", error.message);
        return;
    }
    console.log("File data:", data);
});

console.log("This line can run before file reading finishes.");
```

### `path` module

```js
const path = require("path");

const filePath = "D:/projects/node/index.js";

console.log(path.basename(filePath)); // index.js
console.log(path.dirname(filePath));  // D:/projects/node
console.log(path.extname(filePath));   // .js
console.log(path.resolve("index.js")); // Absolute path
```

### `os` module

```js
const os = require("os");

console.log("Platform:", os.platform());
console.log("Architecture:", os.arch());
console.log("Free memory:", os.freemem());
console.log("Total memory:", os.totalmem());
console.log("Home directory:", os.homedir());
```

Output system ke according change hoga.

### `http` module

```js
const http = require("http");

const server = http.createServer((req, res) => {
    res.writeHead(200, { "Content-Type": "text/plain" });
    res.end("Welcome to Node.js Server!");
});

server.listen(3000, () => {
    console.log("Server running at http://localhost:3000");
});
```

Run `node index.js`, then browser mein `http://localhost:3000` open karo.

### `events` module

```js
const EventEmitter = require("events");
const eventEmitter = new EventEmitter();

eventEmitter.on("greet", (name) => {
    console.log(`Hello, ${name}!`);
});

eventEmitter.emit("greet", "Rahul");
```

Output: `Hello, Rahul!`

`on()` listener register karta hai aur `emit()` event trigger karta hai.

---

## 7. What is NPM?

**NPM = Node Package Manager.**

NPM ek package manager hai jo Node.js projects mein external libraries/packages install, update aur manage karne ke kaam aata hai.

Example: Date formatting ke liye khud utility likhne ke bajay `dayjs` package use kar sakte ho.

NPM ke uses:
1. Packages install karna.
2. Dependencies manage karna.
3. Packages update/uninstall karna.
4. Project scripts run karna.
5. Packages publish karna.

Version check:

```bash
node -v
npm -v
```

---

## 8. Installing Packages

### Step 1: Project create karo

```bash
mkdir npm-demo
cd npm-demo
```

### Step 2: NPM initialize karo

```bash
npm init -y
```

Ye `package.json` create karta hai.
  
### Step 3: Package install karo

```bash
npm install dayjs
```

### Step 4: Package use karo

`index.js`:

```js
const dayjs = require("dayjs");

const today = dayjs();
console.log("Today:", today.format("DD-MM-YYYY"));
console.log("Time:", today.format("hh:mm A"));
```

Run `node index.js`. Date/time current system time ke according aayega.

Useful commands:

```bash
npm install express
npm install nodemon --save-dev
npm uninstall dayjs
npm install
```
    
Pehla command normal dependency install karta hai; doosra development dependency; teesra package remove karta hai; `npm install` project dependencies install karta hai.

---

## 9. What is `package.json`?

`package.json` Node.js project ki main configuration/manifest file hoti hai. Ismein project name, version, scripts aur dependencies ki information hoti hai.

Create:

```bash
npm init -y
```

Example:

```json
{
  "name": "student-app",
  "version": "1.0.0",
  "description": "My first Node.js project",
  "main": "index.js",
  "scripts": {
    "start": "node index.js"
  },
  "keywords": ["node", "javascript"],
  "author": "Developer",
  "license": "ISC",
  "dependencies": {
    "dayjs": "^1.11.13"
  }
}
```

Important fields:
- `name`: Project/package name.
- `version`: Project version.
- `description`: Short description.
- `main`: Package entry point (mainly when another project consumes it).
- `scripts`: Reusable commands.
- `dependencies`: Runtime packages.
- `devDependencies`: Development tools.
- `license`: Project license.

`package.json` dependency version ranges batata hai; exact resolved dependency tree `package-lock.json` record karta hai.

---

## 10. What is `package-lock.json`?

`package-lock.json` NPM ke installed dependency tree ki exact resolved versions aur metadata lock karta hai. Package install karne par NPM generally is file ko create/update karta hai.

Example (simplified):

```json
{
  "name": "student-app",
  "lockfileVersion": 3,
  "requires": true,
  "packages": {
    "": {
      "name": "student-app",
      "version": "1.0.0",
      "dependencies": {
        "dayjs": "^1.11.13"
      }
    }
  }
}
```

Actual lockfile mein aur package details hoti hain.

| `package.json` | `package-lock.json` |
|---|---|
| Project config aur dependency ranges | Exact resolved dependency tree |
| Scripts define karta hai | Scripts store nahi karta |
| Project requirements batata hai | Reproducible installs mein help karta hai |

Normally `package-lock.json` ko Git mein commit karo, taaki team/deployment environment consistent dependencies install kar sake.

---

## 11. NPM Scripts

NPM scripts `package.json` ke `scripts` section mein defined commands hain.

Example:

```json
{
  "scripts": {
    "start": "node index.js",
    "dev": "nodemon index.js",
    "test": "node test.js"
  }
}
```

Run:

```bash
npm start
npm run dev
npm test
```

Custom scripts jaise `dev` ke liye `npm run dev` use hota hai. Kuch standard names jaise `start` aur `test` ko `npm` ke saath directly run kar sakte ho.

Example `index.js`:

```js
console.log("My Node.js application is running!");
```

`package.json` mein `"start": "node index.js"` hone par `npm start` ye file run karega.

---

## 12. Managing Dependencies

Dependencies woh external packages hain jin par project depend karta hai.

### `dependencies`

Application run karne ke liye required packages:

```bash
npm install express
```

### `devDependencies`

Development, testing ya code-quality tools:

```bash
npm install nodemon --save-dev
```

### Useful commands

```bash
npm list
npm list --depth=0
npm outdated
npm update
npm uninstall express
npm install
npm ci
```

- `npm list`: Installed package tree show karta hai.
- `npm list --depth=0`: Top-level packages show karta hai.
- `npm outdated`: Outdated packages check karta hai.
- `npm update`: Allowed version ranges ke andar packages update karta hai.
- `npm uninstall`: Package remove karta hai.
- `npm install`: Project dependencies install karta hai.
- `npm ci`: Lockfile ke exact dependency tree ka clean install karta hai. Valid `package-lock.json` required hota hai; existing `node_modules` replace hota hai.

| `dependencies` | `devDependencies` |
|---|---|
| Runtime packages | Development tools |
| Production app ko run karne mein use | Development/build/test mein use |
| Example: Express | Example: Nodemon |

---

## 13. Nodemon

**Nodemon** development utility hai jo project files mein changes detect karke Node.js application ko automatically restart karta hai.

Without Nodemon: code change → server stop → server restart manually.

With Nodemon: file save karte hi server restart.

### Install

```bash
npm install nodemon --save-dev
```

### `index.js`

```js
const http = require("http");

const server = http.createServer((req, res) => {
    res.end("Hello from Nodemon!");
});

server.listen(3000, () => {
    console.log("Server running on port 3000");
});
```

### `package.json`

```json
{
  "scripts": {
    "start": "node index.js",
    "dev": "nodemon index.js"
  }
}
```

Run:

```bash
npm run dev
```

Ab `index.js` edit karke save karo; Nodemon automatically restart karega. Nodemon mainly local development ke liye hai.

---

## 14. Final Practical Project: Student Management System

Is project mein hum `fs`, `path`, `readline`, JSON file storage, NPM scripts aur Nodemon use karenge.

### Features

1. Student add.
2. All students view.
3. Student search.
4. Student delete.
5. Data JSON file mein persist.
6. NPM scripts aur Nodemon.

### Step 1: Project setup

```bash
mkdir student-management
cd student-management
npm init -y
npm install nodemon --save-dev
```

### Step 2: Structure

```text
student-management/
├── data/
│   └── students.json
├── index.js
├── package.json
└── package-lock.json
```

`data/students.json` mein initially `[]` likho.

### Step 3: `index.js`

```js
const fs = require("fs");
const path = require("path");
const readline = require("readline");

const dataDirectory = path.join(__dirname, "data");
const filePath = path.join(dataDirectory, "students.json");

if (!fs.existsSync(dataDirectory)) {
    fs.mkdirSync(dataDirectory, { recursive: true });
}

if (!fs.existsSync(filePath)) {
    fs.writeFileSync(filePath, "[]");
}

const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});

function getStudents() {
    try {
        return JSON.parse(fs.readFileSync(filePath, "utf8"));
    } catch (error) {
        console.log("Could not read student data:", error.message);
        return [];
    }
}

function saveStudents(students) {
    fs.writeFileSync(filePath, JSON.stringify(students, null, 2));
}

function addStudent() {
    rl.question("Enter student name: ", (name) => {
        rl.question("Enter student age: ", (ageInput) => {
            const age = Number(ageInput);

            if (!name.trim() || !Number.isInteger(age) || age <= 0) {
                console.log("Enter a valid name and positive whole-number age.");
                return showMenu();
            }

            const students = getStudents();

            students.push({
                id: Date.now(),
                name: name.trim(),
                age
            });

            saveStudents(students);
            console.log("Student added successfully!");
            showMenu();
        });
    });
}

function viewStudents() {
    const students = getStudents();

    if (students.length === 0) {
        console.log("No students found.");
    } else {
        console.log("\\nStudent List:");
        students.forEach((student) => {
            console.log(
                `ID: ${student.id} | Name: ${student.name} | Age: ${student.age}`
            );
        });
    }

    showMenu();
}

function searchStudent() {
    rl.question("Enter student name to search: ", (name) => {
        const student = getStudents().find(
            (item) => item.name.toLowerCase() === name.trim().toLowerCase()
        );

        console.log(student ? student : "Student not found.");
        showMenu();
    });
}

function deleteStudent() {
    rl.question("Enter student ID to delete: ", (idInput) => {
        const id = Number(idInput);
        const students = getStudents();
        const filtered = students.filter((student) => student.id !== id);

        if (filtered.length === students.length) {
            console.log("Student ID not found.");
        } else {
            saveStudents(filtered);
            console.log("Student deleted successfully!");
        }

        showMenu();
    });
}

function showMenu() {
    console.log(`
===== STUDENT MANAGEMENT SYSTEM =====
1. Add Student
2. View Students
3. Search Student
4. Delete Student
5. Exit
`);

    rl.question("Choose an option: ", (choice) => {
        switch (choice) {
            case "1": return addStudent();
            case "2": return viewStudents();
            case "3": return searchStudent();
            case "4": return deleteStudent();
            case "5":
                console.log("Thank you!");
                return rl.close();
            default:
                console.log("Invalid option.");
                return showMenu();
        }
    });
}

showMenu();
```

### Step 4: Add scripts to `package.json`

Existing `package.json` ke `scripts` section ko update karo:

```json
"scripts": {
    "start": "node index.js",
    "dev": "nodemon index.js"
}
```

### Step 5: Run project

Normal:

```bash
npm start
```

Development with auto-restart:

```bash
npm run dev
```

### Sample interaction

```text
===== STUDENT MANAGEMENT SYSTEM =====
1. Add Student
2. View Students
3. Search Student
4. Delete Student
5. Exit

Choose an option: 1
Enter student name: Rahul
Enter student age: 21
Student added successfully!
```

Student JSON file mein save ho jayega. ID timestamp se banti hai, isliye actual ID har run mein different hogi.

### Concepts used

| Concept | Project use |
|---|---|
| `fs` | JSON file read/write |
| `path` | File paths |
| `readline` | Terminal input |
| NPM | Nodemon install |
| `package.json` | Configuration/scripts |
| `devDependencies` | Nodemon |
| JSON | Student records |

Ye beginner practice project hai. Production system ke liye database, authentication, robust validation, logging, backups aur stronger error handling add karni hogi.

---

## 15. Practice Questions

### A. Theory

1. Built-in Modules kya hote hain?
2. `fs` module ka use kya hai?
3. `path` module kyun use karte hain?
4. `os` module se kaunsi information milti hai?
5. HTTP module ka use kya hai?
6. NPM ka full form kya hai?
7. NPM aur Node.js mein kya difference hai?
8. `npm init -y` kya karta hai?
9. `package.json` kya hoti hai?
10. `package-lock.json` ka purpose kya hai?
11. `dependencies` aur `devDependencies` mein difference kya hai?
12. NPM scripts kya hote hain?
13. `npm install` aur `npm ci` mein kya difference hai?
14. Nodemon kya hai?
15. Nodemon ko development dependency ke roop mein kyun install karte hain?

### B. Practical Coding Tasks

1. `fs` se `notes.txt` create karo aur apna naam write karo.
2. `fs` se file ka content read karo.
3. `path` se file name, directory aur extension print karo.
4. `os` se platform, architecture aur free memory print karo.
5. HTTP module se port `4000` par server banao.
6. NPM initialize karke `dayjs` install karo.
7. `package.json` mein `start` script banao.
8. Nodemon install karke `dev` script configure karo.
9. JSON file mein 3 students ka data save karo.
10. Student Management System mein Update Student feature add karo.

### C. Mini Challenge

Student Management System upgrade karo:

- Update student feature.
- Duplicate student name validation.
- Total student count.
- Search by ID.
- Better error handling.
- JSON file mein permanent data storage.

### D. Quick Revision Commands

| Command | Purpose |
|---|---|
| `node -v` | Node version check |
| `npm -v` | NPM version check |
| `npm init -y` | Initialize project |
| `npm install express` | Install package |
| `npm install nodemon --save-dev` | Install dev package |
| `npm uninstall express` | Remove package |
| `npm list --depth=0` | Top-level packages |
| `npm outdated` | Check outdated packages |
| `npm update` | Update allowed versions |
| `npm start` | Run start script |
| `npm run dev` | Run development script |
| `npm ci` | Clean lockfile-based install |

---

## Module 4 Complete!

Ab tumne Modules, CommonJS, ES Modules, Built-in Modules, NPM, packages, package files, scripts, dependency management aur Nodemon cover kar liya hai.

**Next step:** Student Management System ko khud build karo. Code copy karne ke baad har function samjho aur mini challenge complete karo.
