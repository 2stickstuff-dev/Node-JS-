# Node.js Student Management System -- Complete Line-by-Line Explanation

Bhai, is lesson mein hum Student Management System ko basic se
samjhenge. Is project mein hum Node.js ke built-in modules, JSON file
handling, functions, arrays aur user input ka use karte hain.

## 1. Student Management System kya hai?

Ye ek terminal-based Node.js application hai jisme hum students ka data
manage kar sakte hain.

Features:

1.  Add Student
2.  View Students
3.  Search Student
4.  Delete Student
5.  Exit

Students ka data `data/students.json` file mein save hota hai.

## 2. Modules import karna

``` javascript
const fs = require("fs");
const path = require("path");
const readline = require("readline");
```

### `fs` module

-   `fs` ka full form File System hai.
-   `require("fs")` Node.js ka built-in File System module import karta
    hai.
-   Iska use files aur folders create, read, update aur delete karne ke
    liye hota hai.

Example:

``` javascript
fs.writeFileSync("hello.txt", "Hello World");
```

Ye `hello.txt` file create karke usmein `Hello World` likhega.

### `path` module

-   `path` file aur folder ke paths ko manage karta hai.
-   `path.join()` alag-alag path parts ko safely combine karta hai.
-   Windows, Linux aur macOS ke path separators ko automatically handle
    karta hai.

Example:

``` javascript
const result = path.join("folder", "images", "photo.jpg");
console.log(result);
```

### `readline` module

-   `readline` terminal se user ka input lene ke kaam aata hai.
-   Isse hum user se naam, age aur menu option pooch sakte hain.

Example:

``` javascript
const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});

rl.question("Enter your name: ", (name) => {
    console.log("Hello", name);
    rl.close();
});
```

## 3. Data folder aur JSON file ka path

``` javascript
const dataDirectory = path.join(__dirname, "data");
const filePath = path.join(dataDirectory, "students.json");
```

### `__dirname`

`__dirname` current JavaScript file ke folder ka absolute path deta hai
(CommonJS environment mein).

### `dataDirectory`

``` javascript
const dataDirectory = path.join(__dirname, "data");
```

Current project folder ke andar `data` folder ka path banata hai.

### `filePath`

``` javascript
const filePath = path.join(dataDirectory, "students.json");
```

`data` folder ke andar `students.json` file ka complete path banata hai.

Project structure:

``` text
student-management/
├── app.js
└── data/
    └── students.json
```

-   `dataDirectory` folder ka path hai.
-   `filePath` JSON file ka path hai.

## 4. Folder exist karta hai ya nahi?

``` javascript
if (!fs.existsSync(dataDirectory)) {
    fs.mkdirSync(dataDirectory, { recursive: true });
}
```

### `fs.existsSync()`

Check karta hai ki diya gaya file ya folder exist karta hai ya nahi.

-   Exist karta hai: `true`
-   Exist nahi karta: `false`

### `!` operator

`!` ka matlab NOT hai. Ye boolean result ko ulta kar deta hai.

Isliye:

``` javascript
!fs.existsSync(dataDirectory)
```

ka matlab hai: agar data folder exist nahi karta.

### `fs.mkdirSync()`

Folder create karta hai.

``` javascript
fs.mkdirSync(dataDirectory, { recursive: true });
```

-   `mkdirSync()` folder banata hai.
-   `dataDirectory` folder ka path hai.
-   `recursive: true` zarurat padne par parent folders bhi create kar
    sakta hai.

## 5. JSON file create karna

``` javascript
if (!fs.existsSync(filePath)) {
    fs.writeFileSync(filePath, "[]");
}
```

Pehle check hota hai ki `students.json` file exist karti hai ya nahi.

Agar file nahi hai, to:

``` javascript
fs.writeFileSync(filePath, "[]");
```

-   `writeFileSync()` file mein data write karta hai.
-   `"[]"` ek empty JSON array hai.
-   Empty array ka matlab abhi koi student save nahi hai.

Example `students.json`:

``` json
[]
```

Student add hone ke baad file kuch aisi ho sakti hai:

``` json
[
  {
    "id": 101,
    "name": "Rahul",
    "age": 22
  }
]
```

## 6. Readline interface create karna

``` javascript
const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});
```

-   `readline.createInterface()` terminal input/output interface banata
    hai.
-   `process.stdin` keyboard se user ka input receive karta hai.
-   `process.stdout` terminal par output show karta hai.
-   `rl` is interface ko store karta hai.

`rl.question()` user se sawal poochta hai:

``` javascript
rl.question("Enter your name: ", (name) => {
    console.log("Hello", name);
});
```

User ka answer `name` parameter mein milta hai.

## 7. `getStudents()` function

``` javascript
function getStudents() {
    try {
        return JSON.parse(fs.readFileSync(filePath, "utf8"));
    } catch (error) {
        console.log("Could not read student data:", error.message);
        return [];
    }
}
```

Is function ka kaam JSON file se students ka data read karke JavaScript
array mein return karna hai.

### `function getStudents()`

`getStudents` naam ka function define karta hai.

### `try`

Aise code ko rakhta hai jisme error aa sakta hai. Agar error aaye, to
control `catch` mein chala jata hai.

### `fs.readFileSync(filePath, "utf8")`

-   `readFileSync()` file read karta hai.
-   `filePath` batata hai kaunsi file read karni hai.
-   `"utf8"` file ko text encoding ke saath read karta hai.

File ka content pehle string ke roop mein milta hai.

### `JSON.parse()`

JSON string ko JavaScript object ya array mein convert karta hai.

``` javascript
const data = '[{"name":"Rahul","age":22}]';
const result = JSON.parse(data);

console.log(result[0].name);
```

Output:

``` text
Rahul
```

### `return`

Function se result caller ko wapas bhejta hai.

### `catch (error)`

Agar file read nahi hui ya JSON invalid hua, to error handle hota hai.

-   `error.message` error ka message deta hai.
-   `return []` empty array return karta hai.

Simple meaning: file se students read karo; error aaye to empty array
return karo.

## 8. `saveStudents()` function

``` javascript
function saveStudents(students) {
    fs.writeFileSync(filePath, JSON.stringify(students, null, 2));
}
```

Is function ka kaam students ka data JSON file mein save karna hai.

### `students` parameter

Function ko students ka array receive hota hai.

### `JSON.stringify(students, null, 2)`

JavaScript array/object ko JSON string mein convert karta hai.

-   First argument: convert karne wala data.
-   Second argument `null`: custom replacer use nahi karna.
-   Third argument `2`: JSON ko 2 spaces ki indentation ke saath
    readable banana.

### `fs.writeFileSync()`

Converted JSON string ko `students.json` file mein write karta hai.

Important difference:

  Function             Kaam
  -------------------- --------------------------------
  `JSON.parse()`       JSON string → JavaScript value
  `JSON.stringify()`   JavaScript value → JSON string
  `readFileSync()`     File se data read
  `writeFileSync()`    File mein data write

## 9. `addStudent()` function

``` javascript
function addStudent() {
    rl.question("Enter student name: ", (name) => {
        rl.question("Enter student age: ", (ageInput) => {
            const age = Number(ageInput);
```

### `function addStudent()`

Naya student add karne ka function.

### Pehla `rl.question()`

User se student ka naam poochta hai. User ka jawab `name` mein aata hai.

### Doosra `rl.question()`

User se age poochta hai. Jawab `ageInput` mein aata hai.

Readline input ko string ke roop mein deta hai, isliye `"22"` string
hota hai.

### `Number(ageInput)`

String ko number mein convert karta hai:

``` javascript
Number("22"); // 22
```

## 10. Input validation

``` javascript
if (!name.trim() || !Number.isInteger(age) || age <= 0) {
    console.log("Enter a valid name and positive whole-number age.");
    return showMenu();
}
```

Ye invalid name aur age ko save hone se rokta hai.

### `name.trim()`

String ke start aur end ke extra spaces remove karta hai.

``` javascript
"   Rahul   ".trim(); // "Rahul"
"    ".trim();        // ""
```

`!name.trim()` check karta hai ki name empty to nahi hai.

### `Number.isInteger(age)`

Check karta hai ki age whole number hai ya nahi.

  Value    Result
  -------- ---------
  `20`     `true`
  `22`     `true`
  `20.5`   `false`
  `NaN`    `false`

### `age <= 0`

Check karta hai ki age zero ya negative to nahi hai.

### `||` operator

`||` ka matlab OR hai. Koi bhi ek condition true hui to poora `if` true
ho jayega.

### `return showMenu()`

Menu dobara show karta hai aur current function execution se return
karta hai.

## 11. Existing students ka data lena

``` javascript
const students = getStudents();
```

`getStudents()` function call hota hai aur JSON file ke existing
students `students` variable mein aa jaate hain.

## 12. `push()` method se student add karna

``` javascript
students.push({
    id: Date.now(),
    name: name.trim(),
    age
});
```

`push()` array ke end mein naya element add karta hai.

### `id: Date.now()`

`Date.now()` current timestamp milliseconds mein deta hai. Isse ID
banayi ja rahi hai. Dhyan rahe, bahut tezi se multiple records banne par
timestamp duplicate ho sakta hai; production app mein proper unique ID
generator behtar hai.

### `name: name.trim()`

Clean kiya hua student name object mein save hota hai.

### `age`

Object property shorthand hai. `age` likhna `age: age` ke barabar hai.

Example:

``` javascript
const students = [];

students.push({
    id: 101,
    name: "Rahul",
    age: 22
});
```

## 13. Student save karna

``` javascript
saveStudents(students);
console.log("Student added successfully!");
showMenu();
```

-   `saveStudents(students)`: updated array JSON file mein save karta
    hai.
-   `console.log()`: success message print karta hai.
-   `showMenu()`: main menu dobara show karta hai.

Add student ka flow:

1.  Name input.
2.  Age input.
3.  Validation.
4.  Existing students read.
5.  `push()` se student add.
6.  JSON file mein save.
7.  Main menu show.

## 14. `viewStudents()` function

``` javascript
function viewStudents() {
    const students = getStudents();

    if (students.length === 0) {
        console.log("No students found.");
    } else {
        console.log("\nStudent List:");
        students.forEach((student) => {
            console.log(
                `ID: ${student.id} | Name: ${student.name} | Age: ${student.age}`
            );
        });
    }

    showMenu();
}
```

### `students.length`

Array mein total elements ki count deta hai.

-   `students.length === 0`: array empty hai.
-   Otherwise: students available hain.

### `forEach()`

Array ke har element par callback function execute karta hai.

``` javascript
const students = [
    { name: "Rahul", age: 22 },
    { name: "Amit", age: 24 }
];

students.forEach((student) => {
    console.log(student.name);
});
```

Output:

``` text
Rahul
Amit
```

### Template literals

Backticks ke andar `${}` se variable ki value string mein insert kar
sakte hain.

``` javascript
`Name: ${student.name}`
```

### `\n`

New line character hai.

## 15. `searchStudent()` function

``` javascript
function searchStudent() {
    rl.question("Enter student name to search: ", (name) => {
        const student = getStudents().find(
            (item) => item.name.toLowerCase() === name.trim().toLowerCase()
        );

        console.log(student ? student : "Student not found.");
        showMenu();
    });
}
```

### `find()`

Array mein pehla element return karta hai jo condition pass kare. Match
na mile to `undefined` return hota hai.

``` javascript
const students = [
    { name: "Rahul", age: 22 },
    { name: "Amit", age: 24 }
];

const result = students.find((item) => item.name === "Amit");
console.log(result);
```

### `toLowerCase()`

Text ko lowercase karta hai.

``` javascript
"RAHUL".toLowerCase(); // "rahul"
```

Isse `RAHUL`, `Rahul` aur `rahul` ko case-insensitive tarike se compare
kar sakte hain.

### `trim()`

User ke input ke start/end ke extra spaces hata deta hai.

### Ternary operator

``` javascript
console.log(student ? student : "Student not found.");
```

Structure:

``` javascript
condition ? trueValue : falseValue
```

Student mila to student object print hoga, nahi mila to
`Student not found.` print hoga.

## 16. `deleteStudent()` function

``` javascript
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
```

### ID input

`rl.question()` ID string ke roop mein leta hai.

``` javascript
const id = Number(idInput);
```

String ko number mein convert karta hai.

### `getStudents()`

Existing students ka array read karta hai.

### `filter()`

``` javascript
const filtered = students.filter((student) => student.id !== id);
```

`filter()` condition pass karne wale elements ka naya array banata hai.

`!==` ka matlab strict not equal hai.

Example:

``` javascript
const numbers = [10, 20, 30, 40];
const result = numbers.filter((number) => number !== 20);

console.log(result);
```

Output:

``` text
[10, 30, 40]
```

Yahan 20 remove ho gaya.

### Student mila ya nahi?

``` javascript
if (filtered.length === students.length)
```

Agar filtered array aur original array ki length same hai, to koi
student remove nahi hua.

Otherwise updated array save hota hai:

``` javascript
saveStudents(filtered);
```

## 17. `showMenu()` function

``` javascript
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
```

### Multiline string

Backticks (`` ` ``) se multiline string likh sakte hain.

### `rl.question()`

User se menu option leta hai. `choice` mein user ka input string ke roop
mein aata hai.

### `switch`

User ki choice ke according code execute karta hai.

  Choice   Action
  -------- -------------------
  `"1"`    `addStudent()`
  `"2"`    `viewStudents()`
  `"3"`    `searchStudent()`
  `"4"`    `deleteStudent()`
  `"5"`    `rl.close()`
  Other    Invalid option

### `default`

Jab koi `case` match nahi karta, tab `default` execute hota hai.

### `rl.close()`

Readline interface close karta hai, jisse terminal input session end ho
jata hai.

## 18. Last line -- Application start

``` javascript
showMenu();
```

Ye `showMenu()` function ko call karta hai. Isliye application run hote
hi menu show hota hai.

Agar ye line nahi hogi, to functions define ho jayenge, lekin menu
automatically start nahi hoga.

## 19. Complete application flow

1.  Application start hoti hai.
2.  Data folder exist karta hai ya nahi, check hota hai.
3.  Zarurat ho to folder create hota hai.
4.  JSON file check hoti hai; missing ho to empty array ke saath create
    hoti hai.
5.  Readline interface create hota hai.
6.  Main menu show hota hai.
7.  User Add, View, Search, Delete ya Exit choose karta hai.
8.  Operation complete hone par menu dobara show hota hai.
9.  Exit choose karne par readline interface close hota hai.

## 20. Important methods aur functions -- Quick Revision

  Method / Function              Kaam
  ------------------------------ ------------------------------------------
  `require()`                    Module import karna
  `path.join()`                  Paths combine karna
  `fs.existsSync()`              File/folder existence check
  `fs.mkdirSync()`               Folder create karna
  `fs.readFileSync()`            File read karna
  `fs.writeFileSync()`           File write karna
  `readline.createInterface()`   Terminal input/output interface
  `rl.question()`                User se input lena
  `JSON.parse()`                 JSON string ko JavaScript value banana
  `JSON.stringify()`             JavaScript value ko JSON string banana
  `Number()`                     Value ko number mein convert karna
  `Number.isInteger()`           Integer check karna
  `trim()`                       Start/end spaces remove karna
  `push()`                       Array mein element add karna
  `forEach()`                    Array ke har element par kaam karna
  `find()`                       Pehla matching element find karna
  `filter()`                     Condition ke basis par naya array banana
  `toLowerCase()`                Text lowercase karna
  `Date.now()`                   Current timestamp dena
  `rl.close()`                   Readline interface close karna

## 21. Practice -- Khud run karke dekho

Project folder mein `app.js` file banao aur code paste karo.

Terminal mein run karo:

``` bash
node app.js
```

Practice steps:

1.  Ek student add karo.
2.  Dusra student add karo.
3.  View Students se dono students dekho.
4.  Ek student ko naam se search karo.
5.  Galat naam search karke dekho.
6.  Ek student ki ID se delete karo.
7.  Dobara View Students chalao.
8.  Application exit karo.
9.  `data/students.json` open karke saved data dekho.

## 22. Practice Questions

1.  `fs` module ka kya kaam hai?
2.  `path.join()` kyu use karte hain?
3.  `__dirname` kya return karta hai?
4.  `readline` module ka use kya hai?
5.  `process.stdin` aur `process.stdout` kya karte hain?
6.  `JSON.parse()` aur `JSON.stringify()` mein kya difference hai?
7.  `try...catch` kyu use karte hain?
8.  `push()` aur `filter()` mein kya difference hai?
9.  `find()` kya return karta hai jab match nahi milta?
10. `Number.isInteger()` kya check karta hai?
11. `trim()` kya karta hai?
12. `rl.close()` kyu use hota hai?

## 23. Next practical task

Is project mein **Update Student** feature add karo:

-   User se student ID lo.
-   ID ke basis par student find karo.
-   Naya name aur age input lo.
-   Input validate karo.
-   Student ka record update karo.
-   Updated array ko JSON file mein save karo.

**Learning tip:** Code ko sirf copy mat karo. Har feature ko khud run
karo aur `students.json` mein changes observe karo. Isse Node.js File
System, JSON aur array methods practically samajh aayenge.
