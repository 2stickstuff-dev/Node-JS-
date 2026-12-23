# Module 3: Asynchronous Programming (Node.js)

Bhai, is module mein hum Node.js ke asynchronous programming concepts ko simple Hindi/Hinglish mein examples ke saath samjhenge.

> **Run karne ka tarika:** Har code example ko alag `.js` file mein save karke `node filename.js` command se run kar sakte ho. File-system examples ke liye pehle `demo.txt` file bana lo.

---

## 1. Synchronous vs Asynchronous

### A. Synchronous Programming

Synchronous ka matlab hai code ek-ek karke execute hota hai. Jab tak pehla task complete nahi hoga, tab tak next task execute nahi hoga.

**Real-life example:** Restaurant mein pehle ek customer ka order lena, uska khana banana aur serve karna; uske baad hi doosre customer ka order lena.

**Node.js example:**

```javascript
console.log("1. Start");
console.log("2. Cooking Food");
console.log("3. Serve Food");
console.log("4. End");
```

**Output:**

```text
1. Start
2. Cooking Food
3. Serve Food
4. End
```

### B. Asynchronous Programming

Asynchronous ka matlab hai koi task complete hone ka wait kiye bina JavaScript doosra kaam kar sakti hai. Task complete hone par uska callback ya Promise result handle karta hai.

**Real-life example:** Tumne restaurant mein food order kiya. Food ban raha hai, tab tak tum phone use karte ho. Food ready hone par tumhe serve kar diya jata hai.

**Node.js example:**

```javascript
console.log("1. Start");

setTimeout(() => {
    console.log("2. Food Ready");
}, 2000);

console.log("3. Other Work");
console.log("4. End");
```

**Output:**

```text
1. Start
3. Other Work
4. End
2. Food Ready
```

`setTimeout()` callback ko lagbhag 2 seconds baad schedule karta hai. Is dauran baaki synchronous code execute ho jata hai.

### Difference

| Synchronous | Asynchronous |
|---|---|
| Code aam taur par line-by-line chalta hai. | Task complete hone ka wait kiye bina aage ka code chal sakta hai. |
| Blocking operation aage ke code ko rok sakta hai. | Non-blocking operations Node.js mein useful hain. |
| Example: `readFileSync()` | Example: `readFile()` |

---

## 2. Callback Functions

Callback ek function hota hai jise doosre function mein argument ke roop mein pass kiya jata hai. Doosra function zarurat padne par callback ko execute karta hai.

### Simple example

```javascript
function greet(name, callback) {
    console.log("Hello " + name);
    callback();
}

function message() {
    console.log("Welcome to Node.js");
}

greet("Rahul", message);
```

**Output:**

```text
Hello Rahul
Welcome to Node.js
```

**Samjho:**
- `greet()` main function hai.
- `message` callback function hai.
- `message` ko `greet()` mein pass kiya gaya.
- `callback()` call karne par `message()` execute hua.

### Asynchronous callback example

```javascript
console.log("Start");

setTimeout(() => {
    console.log("Callback Executed");
}, 2000);

console.log("End");
```

**Output:**

```text
Start
End
Callback Executed
```

`setTimeout()` callback function ko baad mein execute karwata hai.

---

## 3. Callback Hell

Jab ek callback ke andar doosra callback aur uske andar teesra callback likha jata hai, code bahut nested aur difficult ho sakta hai. Isse **Callback Hell** ya **Pyramid of Doom** kehte hain.

**Example:** User find karo, uske orders find karo, payment check karo aur phir order complete message dikhao.

```javascript
function getUser(callback) {
    setTimeout(() => {
        console.log("User Found");
        callback();
    }, 1000);
}

function getOrders(callback) {
    setTimeout(() => {
        console.log("Orders Found");
        callback();
    }, 1000);
}

function checkPayment(callback) {
    setTimeout(() => {
        console.log("Payment Success");
        callback();
    }, 1000);
}

getUser(() => {
    getOrders(() => {
        checkPayment(() => {
            console.log("Order Completed");
        });
    });
});
```

**Output:**

```text
User Found
Orders Found
Payment Success
Order Completed
```

**Callback Hell ki problems:**
- Code samajhna aur maintain karna difficult ho sakta hai.
- Nested callbacks badhte jaate hain.
- Error handling complicated ho sakti hai.

Promises aur `async/await` se asynchronous code ko zyada readable banaya ja sakta hai.

---

## 4. Promises

Promise JavaScript ka object hai jo future mein complete hone wale asynchronous task ka result represent karta hai.

Promise ki 3 states hoti hain:

1. **Pending:** Promise abhi complete nahi hua.
2. **Fulfilled:** Promise successfully complete ho gaya.
3. **Rejected:** Promise fail ho gaya.

### Promise example

```javascript
const myPromise = new Promise((resolve, reject) => {
    let payment = true;

    if (payment) {
        resolve("Payment Successful");
    } else {
        reject("Payment Failed");
    }
});

myPromise
    .then((result) => {
        console.log(result);
    })
    .catch((error) => {
        console.log(error);
    });
```

**Output (jab `payment = true` ho):**

```text
Payment Successful
```

**Samjho:**
- `new Promise()` Promise create karta hai.
- `resolve()` success result deta hai.
- `reject()` failure reason deta hai.
- `.then()` fulfilled result handle karta hai.
- `.catch()` rejection handle karta hai.

---

## 5. Promise Chaining

Jab ek Promise ke result ke basis par agla asynchronous task chalaya jata hai, aur `.then()` ko chain kiya jata hai, use Promise Chaining kehte hain.

```javascript
function getUser() {
    return Promise.resolve("Rahul");
}

function getOrders(user) {
    return Promise.resolve(user + " Orders Found");
}

function getPayment(order) {
    return Promise.resolve(order + " - Payment Success");
}

getUser()
    .then((user) => {
        console.log(user);
        return getOrders(user);
    })
    .then((order) => {
        console.log(order);
        return getPayment(order);
    })
    .then((payment) => {
        console.log(payment);
    })
    .catch((error) => {
        console.log(error);
    });
```

**Output:**

```text
Rahul
Rahul Orders Found
Rahul Orders Found - Payment Success
```

**Samjho:**
- First `.then()` ko user milta hai.
- `return getOrders(user)` agla Promise return karta hai.
- Next `.then()` us Promise ka result receive karta hai.
- Aage bhi isi tarah chaining hoti hai.
- Chain mein kisi Promise ke reject hone par `.catch()` error handle kar sakta hai.

---

## 6. Async and Await

`async/await` Promises ko handle karne ka readable tarika hai. Isse asynchronous code padhna aasaan hota hai.

- `async`: Function ko asynchronous banata hai. Async function hamesha Promise return karta hai.
- `await`: Promise settle hone tak us async function ke aage ke code ko pause karta hai.

**Example:**

```javascript
function getData() {
    return new Promise((resolve) => {
        setTimeout(() => {
            resolve("Data Received Successfully");
        }, 2000);
    });
}

async function showData() {
    console.log("Start");

    const result = await getData();

    console.log(result);
    console.log("End");
}

showData();
```

**Output:**

```text
Start
Data Received Successfully
End
```

**Samjho:**
1. `getData()` Promise return karta hai.
2. `showData()` ek async function hai.
3. `await getData()` Promise ke settle hone ka wait karta hai.
4. Fulfilled value `result` mein milti hai.
5. Uske baad next line execute hoti hai.

> Important: `await` poore Node.js event loop ko block nahi karta. Sirf us async function ka execution pause hota hai.

---

## 7. Try-Catch

`try-catch` JavaScript mein errors handle karne ke liye use hota hai.

- `try`: Is block mein woh code likhte hain jahan error aa sakta hai.
- `catch`: Agar `try` mein error throw hota hai, toh `catch` usse handle karta hai.

**Example:**

```javascript
try {
    console.log("Program Started");

    throw new Error("Something went wrong");

    console.log("This line will not run");
} catch (error) {
    console.log("Error:", error.message);
}

console.log("Program Continue");
```

**Output:**

```text
Program Started
Error: Something went wrong
Program Continue
```

**Samjho:**
- `throw new Error()` error generate karta hai.
- Control `catch` block mein chala jata hai.
- `error.message` se error ka message milta hai.
- `catch` ke baad program aage continue karta hai.

---

## 8. Handling Asynchronous Errors

Asynchronous operations mein errors handle karne ke liye Promises ke saath `.catch()` aur `async/await` ke saath `try-catch` use kar sakte hain.

### Example 1: Promise ke saath error handling

```javascript
function checkPayment() {
    return new Promise((resolve, reject) => {
        let payment = false;

        if (payment) {
            resolve("Payment Successful");
        } else {
            reject(new Error("Payment Failed"));
        }
    });
}

checkPayment()
    .then((result) => {
        console.log(result);
    })
    .catch((error) => {
        console.log(error.message);
    });
```

**Output:**

```text
Payment Failed
```

### Example 2: Async/Await ke saath error handling

```javascript
function getData() {
    return new Promise((resolve, reject) => {
        reject(new Error("Server Error"));
    });
}

async function fetchData() {
    try {
        const result = await getData();
        console.log(result);
    } catch (error) {
        console.log("Error:", error.message);
    }
}

fetchData();
```

**Output:**

```text
Error: Server Error
```

**Samjho:**
- `getData()` rejected Promise return karta hai.
- `await` rejection ko error ki tarah throw karta hai.
- `catch` us error ko handle karta hai.

---

# Bonus: Node.js File System ke saath Practical Examples

Node.js mein file read karne ke liye built-in `fs` module use hota hai. Neeche diye gaye examples ke liye project folder mein `demo.txt` file bana lo aur usmein kuch text likh do.

### 1. Synchronous File Reading

```javascript
const fs = require("fs");

try {
    const data = fs.readFileSync("demo.txt", "utf8");
    console.log(data);
    console.log("Program End");
} catch (error) {
    console.log("Error:", error.message);
}
```

File read hone tak aage ka synchronous code wait karta hai.

### 2. Asynchronous File Reading with Callback

```javascript
const fs = require("fs");

fs.readFile("demo.txt", "utf8", (error, data) => {
    if (error) {
        console.log("Error:", error.message);
    } else {
        console.log(data);
    }
});

console.log("Program End");
```

File read hone ka wait kiye bina `Program End` print ho sakta hai.

### 3. Async/Await ke saath File Reading

```javascript
const fs = require("fs/promises");

async function readFile() {
    try {
        const data = await fs.readFile("demo.txt", "utf8");
        console.log(data);
    } catch (error) {
        console.log("Error:", error.message);
    }
}

readFile();
console.log("Program End");
```

`fs/promises` Promise-based file-system APIs deta hai. `await` sirf `readFile()` ke async function ko pause karta hai, poore Node.js ko nahi.

---

# Quick Revision

| Topic | Meaning | Important Syntax |
|---|---|---|
| Synchronous | Blocking, ek task ke baad doosra | `readFileSync()` |
| Asynchronous | Non-blocking operation | `readFile()` |
| Callback | Function ko argument ke roop mein pass karna | `callback()` |
| Callback Hell | Bahut zyada nested callbacks | Nested functions |
| Promise | Future result represent karna | `new Promise()` |
| Promise Chaining | Promise results ko sequence mein handle karna | `.then()` |
| Async/Await | Promise-based code ko readable banana | `async`, `await` |
| Try-Catch | Synchronous errors handle karna | `try`, `catch` |
| Async Error Handling | Async operation ke errors handle karna | `.catch()`, `try-catch` |

---

# Practice Questions (Homework)

In questions ko khud code karke practice karo:

1. Synchronous aur Asynchronous execution ke examples banao.
2. Callback function se do numbers ka addition perform karo.
3. Teen nested callbacks ka example banao.
4. Promise se payment success/failure check karo.
5. Promise chaining se user, order aur payment ka flow banao.
6. Async/Await se 2-second delay wala example banao.
7. `try-catch` se invalid JSON parse error handle karo.
8. `fs/promises` se file read karo aur error handle karo.

## Learning Order

In topics ko isi order mein practice karo:

**Callback → Callback Hell → Promise → Promise Chaining → Async/Await → Try-Catch → Async Error Handling**

Ye concepts Node.js backend development mein bahut important hain.
