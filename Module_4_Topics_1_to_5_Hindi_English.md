# Module 4: Node.js Modules 
---

# 0. Node.js Project Create Kaise Karein?

Sabse pehle VS Code open karo aur terminal mein ye commands run karo:

```bash
mkdir node-module-project
cd node-module-project
code .
```

Ab check karo ki Node.js aur NPM installed hain ya nahi:

```bash
node -v
npm -v
```

Agar dono commands version show karti hain, toh setup ready hai.

---

# 1. What Are Modules? (Modules Kya Hote Hain?)

**Module ka matlab hota hai apne code ko chhoti-chhoti separate files mein divide karna, taaki code reusable aur easy to manage rahe.**

Maan lo tum ek application bana rahe ho. Usmein alag-alag kaam hain:

- User management
- Product management
- Payment handling
- Calculations

Agar tum saara code ek hi file mein likhoge, toh file bahut badi ho jayegi aur code ko samajhna ya maintain karna difficult hoga.

Isliye hum alag-alag files banate hain. Har file ek specific kaam handle karti hai. Inhi files ko modules kehte hain.

### Example project structure

```text
node-module-project/
├── index.js
├── user.js
├── product.js
└── calculation.js
```

- `index.js` — main file, jahan se program start hoga.
- `user.js` — user se related code.
- `product.js` — product se related code.
- `calculation.js` — calculations ka code.

### Practical Example

**Step 1:** `user.js` naam ki file banao:

```javascript
function getUser() {
    return "Mohit Sharma";
}

module.exports = getUser;
```

**Step 2:** `index.js` file banao:

```javascript
const getUser = require("./user");

console.log(getUser());
```

**Step 3:** Terminal mein run karo:

```bash
node index.js
```

**Output:**

```text
Mohit Sharma
```

### Yahan kya hua?

1. `user.js` file mein humne `getUser()` function banaya.
2. `module.exports` se function ko doosri file ke liye export kiya.
3. `require("./user")` se `index.js` mein function import kiya.
4. `getUser()` call karke output print kar diya.

**Real-life example:** Jaise ek bade software project mein login, payment aur user profile ka code alag-alag files mein rakhte hain. Isse code clean aur reusable rehta hai.

---

# 2. CommonJS Modules

**CommonJS Node.js ka traditional module system hai.** Ismein ek file se doosri file mein code share karne ke liye mainly do cheezein use hoti hain:

- `require()` — doosri file ya module ko import/load karne ke liye.
- `module.exports` — apni file ka code doosri files ke liye export karne ke liye.

### Project structure

```text
node-module-project/
├── index.js
└── math.js
```

### Step 1: `math.js` file banao

```javascript
function add(a, b) {
    return a + b;
}

function subtract(a, b) {
    return a - b;
}

module.exports = {
    add,
    subtract
};
```

Yahan humne do functions banaye:

- `add()` — do numbers ko add karega.
- `subtract()` — ek number mein se doosra number minus karega.

`module.exports` ke through dono functions export kar diye.

### Step 2: `index.js` file banao

```javascript
const math = require("./math");

console.log(math.add(10, 20));

console.log(math.subtract(20, 5));
```

### Step 3: Project run karo

```bash
node index.js
```

**Output:**

```text
30
15
```

### Code ko samjho

```javascript
const math = require("./math");
```

Is line se humne `math.js` file ko import kiya.

```javascript
math.add(10, 20);
```

Isse `add()` function call hua.

```javascript
math.subtract(20, 5);
```

Isse `subtract()` function call hua.

**Important:** Node.js mein `.js` files normally CommonJS hoti hain jab nearest `package.json` mein `"type": "module"` set nahi hota.

---

# 3. ES Modules (ESM)

**ES Modules JavaScript ka modern module system hai.** Ismein code import aur export karne ke liye `import` aur `export` keywords use hote hain.

CommonJS mein:

```javascript
const math = require("./math");
```

ES Modules mein:

```javascript
import math from "./math.js";
```

Dono ka purpose doosri file ka code use karna hai, lekin syntax alag hai.

## ES Modules enable kaise karein?

Apne project ki `package.json` file mein ye property add karo:

```json
{
    "type": "module"
}
```

Ab project structure aisa hoga:

```text
node-module-project/
├── package.json
├── index.js
└── math.js
```

### Step 1: `math.js` file banao

```javascript
export function add(a, b) {
    return a + b;
}

export function multiply(a, b) {
    return a * b;
}
```

Yahan `export` keyword se humne dono functions ko doosri files ke liye available kar diya.

### Step 2: `index.js` file banao

```javascript
import { add, multiply } from "./math.js";

console.log(add(10, 20));

console.log(multiply(5, 4));
```

### Step 3: Project run karo

```bash
node index.js
```

**Output:**

```text
30
20
```

### Important baat

ES Modules mein local file import karte waqt `.js` extension likhna important hai:

```javascript
import { add } from "./math.js";
```

**Yaad rakho:**

- CommonJS mein `require()` aur `module.exports` use hote hain.
- ES Modules mein `import` aur `export` use hote hain.

---

# 4. `require()` and `module.exports`

Ye CommonJS ke do important concepts hain. Inko achhe se samajhna zaroori hai.

## A. `require()` kya hota hai?

`require()` ka use kisi doosri file ya package ko current file mein load karne ke liye hota hai.

Example:

```javascript
const fs = require("fs");
```

Yahan `fs` Node.js ka built-in module hai.

Apni file ko bhi import kar sakte ho:

```javascript
const calculator = require("./calculator");
```

Matlab `calculator.js` file ka exported code current file mein use kar sakte hain.

## B. `module.exports` kya hota hai?

`module.exports` ka use apni file se function, object ya kisi value ko doosri file ke liye available karne mein hota hai.

### Example 1: Ek function export karna

`calculator.js` file banao:

```javascript
function multiply(a, b) {
    return a * b;
}

module.exports = multiply;
```

Ab `index.js` file banao:

```javascript
const multiply = require("./calculator");

const result = multiply(10, 5);

console.log(result);
```

**Output:**

```text
50
```

### Example 2: Multiple functions export karna

`calculator.js`:

```javascript
function add(a, b) {
    return a + b;
}

function divide(a, b) {
    return a / b;
}

module.exports = {
    add: add,
    divide: divide
};
```

`index.js`:

```javascript
const calculator = require("./calculator");

console.log(calculator.add(10, 5));

console.log(calculator.divide(10, 2));
```

**Output:**

```text
15
5
```

### Short syntax

Jab object ki property ka naam aur function ka naam same ho, toh short syntax likh sakte hain:

```javascript
module.exports = {
    add,
    divide
};
```

### Quick Revision

| Method | Kaam |
|---|---|
| `require()` | Module ko import/load karta hai |
| `module.exports` | Apni file ka code export karta hai |

**Simple example:** `calculator.js` se function export karo aur `index.js` mein import karke use karo.

---

# 5. `import` and `export`

ES Modules mein ek file se doosri file mein code share karne ke liye `import` aur `export` use hote hain.

Export karne ke do common methods hain:

1. Named Export
2. Default Export

## A. Named Export

**Named Export mein ek file se multiple variables aur functions export kar sakte hain.**

`user.js` file banao:

```javascript
export const name = "Mohit";

export const age = 25;

export function getUser() {
    return "User details";
}
```

`index.js` file banao:

```javascript
import { name, age, getUser } from "./user.js";

console.log(name);

console.log(age);

console.log(getUser());
```

**Output:**

```text
Mohit
25
User details
```

### Explanation

- `export` keyword se variables aur functions doosri files ke liye available hote hain.
- `import` keyword se un values ko doosri file mein use karte hain.
- Named import mein `{ }` curly braces lagate hain.
- Imported name exported name se match hona chahiye, jab tak alias use na karo.

## B. Default Export

**Default Export ka use kisi file se ek main value ya function export karne ke liye hota hai.** Ek file mein sirf ek default export ho sakta hai.

`user.js`:

```javascript
function getUser() {
    return {
        name: "Mohit",
        age: 25,
        city: "Jaipur"
    };
}

export default getUser;
```

`index.js`:

```javascript
import getUser from "./user.js";

console.log(getUser());
```

**Output:**

```text
{
  name: 'Mohit',
  age: 25,
  city: 'Jaipur'
}
```

### Named Export vs Default Export

| Named Export | Default Export |
|---|---|
| Ek file mein multiple named exports ho sakte hain. | Ek file mein ek default export ho sakta hai. |
| Import karte waqt `{ }` use hote hain. | Import karte waqt `{ }` use nahi hote. |
| Imported name match hona chahiye, ya alias use karo. | Import karte waqt apni pasand ka local name rakh sakte ho. |

### Example: Import with Alias

Kabhi-kabhi imported variable ka naam change karna ho, toh alias use kar sakte ho.

`user.js`:

```javascript
export const userName = "Mohit";
```

`index.js`:

```javascript
import { userName as name } from "./user.js";

console.log(name);
```

**Output:**

```text
Mohit
```

---

# Practice Tasks (Topics 1–5)

Ab ye tasks khud try karo:

- [ ] Node.js ka ek project create karo.
- [ ] `user.js` file banao aur user ka name export karo.
- [ ] `index.js` mein user ka name import karo.
- [ ] `calculator.js` banao aur add, subtract, multiply, divide functions likho.
- [ ] CommonJS se multiple functions export karo.
- [ ] `require()` se un functions ko import karo.
- [ ] ES Modules use karke ek separate project banao.
- [ ] Named Export aur Default Export ki practice karo.

# Practice Questions

1. Node.js mein Module kya hota hai?
2. Code ko modules mein divide kyun karte hain?
3. CommonJS kya hai?
4. `require()` ka kya use hai?
5. `module.exports` kya karta hai?
6. ES Modules kya hote hain?
7. CommonJS aur ES Modules mein kya difference hai?
8. Named Export kya hota hai?
9. Default Export kya hota hai?
10. Named Export aur Default Export mein kya difference hai?

---

# Important Note

Practice karte waqt CommonJS aur ES Modules ke examples ko alag configuration mein run karo:

- **CommonJS:** `.cjs` extension use kar sakte ho, ya `.js` file use karo jab nearest `package.json` mein `"type": "module"` na ho.
- **ES Modules:** `package.json` mein `"type": "module"` add karo, ya `.mjs` extension use karo.

Bina module configuration samjhe `require()` aur `import` ko ek hi example mein mix mat karo.

**Next Topic:** Topic 6 — Built-in Modules (`fs`, `path`, `os`, `http`, aur `events`).
