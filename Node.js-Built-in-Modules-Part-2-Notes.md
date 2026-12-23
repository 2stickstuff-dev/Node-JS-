# Node.js Built-in Modules – Notes (Hindi + English)

## Topics
1. URL Module
2. Events Module
3. EventEmitter
4. Buffer
5. Streams
6. Crypto Module
7. Readline Module

---

## 1. URL Module

**URL** ka full form **Uniform Resource Locator** hai. Node.js ka `node:url` module URL ko parse (parts mein todna), create aur modify karne ke liye use hota hai.

Example URL:

```text
https://www.example.com:8080/products?id=101&name=mobile
```

Iske parts:
- `https:` – protocol
- `www.example.com` – hostname
- `8080` – port
- `/products` – pathname
- `id=101&name=mobile` – query parameters

### Example: URL parse karna

```javascript
import { URL } from "node:url";

const myURL = new URL(
  "https://example.com/products?id=101&name=mobile"
);

console.log("Protocol:", myURL.protocol);
console.log("Hostname:", myURL.hostname);
console.log("Pathname:", myURL.pathname);
console.log("ID:", myURL.searchParams.get("id"));
console.log("Name:", myURL.searchParams.get("name"));
```

Output:

```text
Protocol: https:
Hostname: example.com
Pathname: /products
ID: 101
Name: mobile
```

### Query parameters add karna

```javascript
import { URL } from "node:url";

const myURL = new URL("https://example.com");

myURL.searchParams.set("name", "Rahul");
myURL.searchParams.set("age", "22");

console.log(myURL.href);
```

Output:

```text
https://example.com/?name=Rahul&age=22
```

**Important properties/methods:**

| Property / Method | Work |
|---|---|
| `protocol` | Protocol batata hai |
| `hostname` | Hostname deta hai |
| `port` | Port number deta hai |
| `pathname` | URL ka path deta hai |
| `href` | Complete URL deta hai |
| `searchParams.get()` | Query parameter read karta hai |
| `searchParams.set()` | Query parameter add/update karta hai |

**Real-life use:** API routes, search filters, product IDs aur web links ko handle karna.

---

## 2. Events Module

Node.js ka `node:events` module event-driven programming ke liye use hota hai.

**Event** ka matlab hai koi action ya occurrence, jaise:
- User login karna
- File upload complete hona
- Payment successful hona
- Button click hona

Jab event hota hai, to uske response mein listener ka code run ho sakta hai.

### Example

```javascript
import { EventEmitter } from "node:events";

const event = new EventEmitter();

event.on("welcome", () => {
  console.log("Welcome to Node.js!");
});

event.emit("welcome");
```

Output:

```text
Welcome to Node.js!
```

Explanation:
- `EventEmitter` – events handle karne wali class.
- `event.on()` – event listener register karta hai.
- `event.emit()` – event trigger karta hai.

**Note:** `Events Module` module ka naam hai; `EventEmitter` us module ki commonly used class hai.

---

## 3. EventEmitter

`EventEmitter` custom events create, listen aur trigger karne ke liye use hota hai.

### Example: Student Registration

```javascript
import { EventEmitter } from "node:events";

const student = new EventEmitter();

// Event listener
student.on("register", (name) => {
  console.log(name + " registered successfully!");
});

// Event trigger
student.emit("register", "Rahul");
student.emit("register", "Amit");
```

Output:

```text
Rahul registered successfully!
Amit registered successfully!
```

### Important EventEmitter methods

| Method | Work |
|---|---|
| `on(event, listener)` | Listener register karta hai |
| `emit(event, ...args)` | Event trigger karta hai aur arguments pass karta hai |
| `once(event, listener)` | Listener ko sirf pehli baar chalata hai |
| `off(event, listener)` | Specific listener remove karta hai |
| `removeAllListeners(event)` | Event ke listeners remove karta hai |

### `once()` example

```javascript
import { EventEmitter } from "node:events";

const event = new EventEmitter();

event.once("hello", () => {
  console.log("Hello Student!");
});

event.emit("hello");
event.emit("hello");
```

Output:

```text
Hello Student!
```

Listener sirf ek baar execute hota hai.

**Real-life use:** Notifications, payment events, registration workflows aur background tasks.

---

## 4. Buffer

`Buffer` Node.js mein raw binary data ko memory mein handle karne ke liye use hota hai.

Simple words mein: text ke alawa images, audio, video aur files ka data bhi bytes ke form mein handle hota hai. Buffer aise binary data ke saath kaam karne mein help karta hai.

### Example 1: Buffer create karna

```javascript
const buffer = Buffer.from("Hello Node.js");

console.log(buffer);
```

Output (hexadecimal bytes):

```text
<Buffer 48 65 6c 6c 6f 20 4e 6f 64 65 2e 6a 73>
```

### Example 2: Buffer ko string mein convert karna

```javascript
const buffer = Buffer.from("Hello Node.js");

console.log(buffer.toString());
```

Output:

```text
Hello Node.js
```

### Example 3: Buffer length

```javascript
const buffer = Buffer.from("Hello");

console.log(buffer.length);
```

Output:

```text
5
```

`Hello` ASCII/UTF-8 mein 5 bytes leta hai.

### Example 4: Fixed-size Buffer

```javascript
const buffer = Buffer.alloc(5);

console.log(buffer);
```

Output:

```text
<Buffer 00 00 00 00 00>
```

`Buffer.alloc(5)` 5 bytes ka zero-filled Buffer banata hai.

**Useful methods:**

| Method | Work |
|---|---|
| `Buffer.from(data)` | Existing data se Buffer banata hai |
| `Buffer.alloc(size)` | Safe zero-filled Buffer banata hai |
| `buffer.toString()` | Buffer ko text mein convert karta hai |
| `buffer.length` | Buffer ka byte size batata hai |

**Real-life use:** File handling, image upload, network communication aur binary data processing.

---

## 5. Streams

Streams large data ko ek saath memory mein load karne ke bajaye chhote-chhote parts, yani **chunks**, mein process karte hain.

Example: Agar ek large video file read karni hai, to stream uska data chunks mein read kar sakta hai. Isse memory ka efficient use hota hai.

### Streams ke 4 types

| Type | Work |
|---|---|
| Readable | Data read karta hai |
| Writable | Data write karta hai |
| Duplex | Data read aur write dono karta hai |
| Transform | Data read karke transform/modify karta hai aur output deta hai |

### Example 1: Readable Stream

Pehle `hello.txt` file banao aur ismein likho:

```text
Hello Node.js Streams!
Learning Node.js is fun.
```

Ab `stream.js` file mein:

```javascript
import fs from "node:fs";

const readStream = fs.createReadStream("hello.txt", {
  encoding: "utf8"
});

readStream.on("data", (chunk) => {
  console.log("Received Chunk:");
  console.log(chunk);
});

readStream.on("end", () => {
  console.log("File Reading Completed!");
});

readStream.on("error", (error) => {
  console.error("Error:", error.message);
});
```

Possible output:

```text
Received Chunk:
Hello Node.js Streams!
Learning Node.js is fun.

File Reading Completed!
```

Explanation:
- `createReadStream()` – file read karne ke liye readable stream banata hai.
- `data` event – jab chunk milta hai tab fire hota hai.
- `chunk` – data ka ek part.
- `end` event – jab reading complete ho jaati hai tab fire hota hai.
- `error` event – reading mein error aaye to handle karta hai.

### Example 2: Write Stream

```javascript
import fs from "node:fs";

const writeStream = fs.createWriteStream("output.txt");

writeStream.write("Hello Student!\n");
writeStream.write("Learning Node.js Streams.");

writeStream.end();
```

Isse `output.txt` file mein text write hoga.

**Important:** `write()` data stream mein bhejta hai. `end()` batata hai ki ab aur data nahi bhejna hai aur stream finish ho sakti hai.

**Real-life use:** Video streaming, file upload/download aur large file processing.

---

## 6. Crypto Module

Node.js ka `node:crypto` module cryptographic operations ke liye use hota hai, jaise hashing, secure random values, encryption/decryption aur digital signatures.

### Example 1: SHA-256 hash

```javascript
import crypto from "node:crypto";

const text = "hello123";

const hash = crypto
  .createHash("sha256")
  .update(text)
  .digest("hex");

console.log(hash);
```

SHA-256 ka output 64 hexadecimal characters ka hash hota hai.

Explanation:
- `createHash("sha256")` – SHA-256 hash algorithm select karta hai.
- `update(text)` – hash karne wala data deta hai.
- `digest("hex")` – final hash ko hexadecimal string mein deta hai.

**Hashing one-way process hai:** hash se original text ko normally reverse karke recover nahi kar sakte.

### Example 2: Secure random integer

```javascript
import crypto from "node:crypto";

const randomNumber = crypto.randomInt(1000, 9999);

console.log(randomNumber);
```

Output example:

```text
5832
```

Har execution par number alag ho sakta hai. `randomInt(min, max)` mein maximum value exclusive hoti hai, isliye upar wala example 1000 se 9998 tak value de sakta hai.

### Example 3: Random token

```javascript
import crypto from "node:crypto";

const token = crypto.randomBytes(16).toString("hex");

console.log(token);
```

Ye 16 random bytes ko hexadecimal string mein convert karta hai (32 hex characters).

**Security note:**
- Passwords ko plain text mein store mat karo.
- Password storage ke liye Argon2id, scrypt ya bcrypt jaise password-hashing algorithms use karo.
- SHA-256 alone password storage ke liye suitable nahi hai.
- Secret keys aur tokens ko source code mein hardcode mat karo.

**Real-life use:** Secure tokens, OTP generation, hashing, encryption aur digital signatures.

---

## 7. Readline Module

Node.js ka `node:readline` module terminal/command line se user input read karne ke liye use hota hai.

Example: Program user se name, age ya email pooch sakta hai.

### Example 1: User ka naam lena

```javascript
import readline from "node:readline";

const rl = readline.createInterface({
  input: process.stdin,
  output: process.stdout
});

rl.question("What is your name? ", (name) => {
  console.log("Hello " + name);
  rl.close();
});
```

Terminal example:

```text
What is your name? Rahul
Hello Rahul
```

Explanation:

| Code | Meaning |
|---|---|
| `import readline` | Readline module import karta hai |
| `createInterface()` | Input/output interface banata hai |
| `process.stdin` | Terminal se input leta hai |
| `process.stdout` | Terminal par output show karta hai |
| `question()` | User se question poochta hai |
| `(name)` | User ka entered answer |
| `close()` | Readline interface close karta hai |

### Example 2: Simple Calculator (Addition)

```javascript
import readline from "node:readline";

const rl = readline.createInterface({
  input: process.stdin,
  output: process.stdout
});

rl.question("Enter first number: ", (num1) => {
  rl.question("Enter second number: ", (num2) => {
    const result = Number(num1) + Number(num2);

    console.log("Addition:", result);
    rl.close();
  });
});
```

Output:

```text
Enter first number: 10
Enter second number: 20
Addition: 30
```

**Important:** Readline se input string ke form mein milta hai. Addition ke liye `Number()` se numeric conversion kiya gaya hai.

**Real-life use:** CLI applications, terminal-based tools, interactive scripts aur small command-line projects.

---

## Quick Revision

| Topic | Main Work |
|---|---|
| URL | URL ko parse aur manage karna |
| Events | Event-driven actions handle karna |
| EventEmitter | Custom events listen aur trigger karna |
| Buffer | Binary data handle karna |
| Streams | Data ko chunks mein process karna |
| Crypto | Hashing aur cryptographic operations |
| Readline | Terminal se user input lena |

---

## Practice Questions

1. URL ka full form kya hai?
2. URL mein query parameter read karne ke liye kya use hota hai?
3. `event.on()` aur `event.emit()` mein kya difference hai?
4. `once()` method ka kya kaam hai?
5. Buffer kya hota hai?
6. `Buffer.from()` aur `Buffer.alloc()` mein kya difference hai?
7. Streams ka use kyun karte hain?
8. Streams ke four types ke naam likho.
9. Readable Stream mein `data` aur `end` events kab fire hote hain?
10. Crypto module ka use kya hai?
11. Hashing aur encryption mein kya difference hai?
12. Readline module mein `process.stdin` ka kya role hai?

## Mini Practical Tasks

1. URL create karo aur `name`, `age` query parameters add karo.
2. EventEmitter se `login` event create karo aur username print karo.
3. `once()` ka use karke event ko sirf ek baar execute karao.
4. Buffer se apna naam convert karke wapas string mein print karo.
5. Readable Stream se ek text file read karo.
6. Writable Stream se `output.txt` file banao.
7. Crypto module se random token generate karo.
8. Readline se user ka naam aur age lekar terminal par print karo.

---

## How to Run These Examples

Agar tum ES Modules (`import`) syntax use kar rahe ho, to `package.json` mein ye setting honi chahiye:

```json
{
  "type": "module"
}
```

Ya files ko `.mjs` extension ke saath save kar sakte ho.

Terminal mein run karo:

```bash
node filename.js
```

Example:

```bash
node url.js
node events.js
node buffer.js
node stream.js
node crypto.js
node readline.js
```

**Learning Tip:** Har example ko khud type karo, run karo aur output observe karo. Sirf copy-paste karne ke bajaye code mein values change karke experiment karo.
