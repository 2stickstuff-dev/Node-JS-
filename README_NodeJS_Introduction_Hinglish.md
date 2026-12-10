# Module 1: Introduction to Node.js

# 1. What is Node.js?

सबसे पहले एक simple example लेते हैं।

जब आप किसी website पर login करते हैं, तो आप अपना username और password enter
करते हैं। Website का Frontend इस information को Backend पर भेजता है। Backend
उस data को process करता है, database में check करता है और फिर response वापस
भेजता है।

Backend development में JavaScript use करने के लिए हम **Node.js** का इस्तेमाल
कर सकते हैं।

### Definition

**Node.js is an open-source, server-side JavaScript runtime environment
that allows developers to run JavaScript code outside the web browser.**

आसान भाषा में, Node.js की मदद से हम JavaScript को सिर्फ browser में ही नहीं,
बल्कि अपने computer और server पर भी run कर सकते हैं।

### Definition को समझिए

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  Open Source                         इसका source code publicly available
                                      है।

  Server-Side                         JavaScript को server पर run करके
                                      backend tasks किए जा सकते हैं।

  JavaScript                          Node.js में JavaScript programming
                                      language use होती है।

  Runtime Environment                 ऐसा environment जो code को execute
                                      करने के लिए जरूरी facilities देता है।
  -----------------------------------------------------------------------

**Important:** Node.js कोई programming language नहीं है। JavaScript
language है और Node.js उसे browser के बाहर run करने का environment देता है।

------------------------------------------------------------------------

# 2. What is Open Source?

Open Source का मतलब है कि किसी software का source code publicly available
होता है। Developers उस code को देख सकते हैं, समझ सकते हैं और उसकी license
conditions के according contribute कर सकते हैं।

Node.js एक Open-Source project है।

### Open Source में Developer क्या कर सकता है?

**1. View -- Code देखना**

Developers Node.js का source code देख सकते हैं और समझ सकते हैं कि यह internally
कैसे work करता है।

**2. Modify -- Changes करना**

Developers project की license और contribution guidelines follow करते हुए
code में improvements या changes propose कर सकते हैं।

**3. Contribute -- Contribution देना**

दुनिया भर के developers Node.js को improve करने में contribute कर सकते हैं। जैसे
bugs report करना, documentation improve करना और code changes submit
करना।

### Simple Example

जैसे किसी book को पढ़कर हम उसकी information समझ सकते हैं, वैसे ही Open-Source
software का source code देखकर developer उसकी working समझ सकता है।

**Remember:** Open Source का मतलब यह नहीं कि software को बिना किसी rule के
change किया जा सकता है। उसकी license conditions follow करनी होती हैं।

------------------------------------------------------------------------

# 3. What is Cross-Platform?

Cross-Platform का मतलब है कि कोई software multiple Operating Systems पर
run कर सकता है।

Node.js इन major operating systems पर available है:

1.  **Windows** -- Microsoft का Operating System
2.  **macOS** -- Apple computers का Operating System
3.  **Linux** -- एक popular Open-Source Operating System family

### Example

मान लीजिए आपने Windows computer पर Node.js का एक JavaScript program
बनाया। सही setup और dependencies available होने पर आप उसी program को
macOS या Linux पर भी run कर सकते हैं।

इसका फायदा यह है कि developer किसी एक Operating System तक limited नहीं
रहता।

*Note: कुछ OS-specific features या dependencies के कारण code में changes करने
पड़ सकते हैं।*

------------------------------------------------------------------------

# 4. What is JavaScript Runtime Environment?

Runtime Environment वह environment होता है जहाँ JavaScript code execute
होता है और उसे run करने के लिए जरूरी facilities मिलती हैं।

JavaScript को समझने के लिए Browser और Node.js को compare करते हैं।

## 4.1 JavaScript in Browser

जब हम Chrome या Firefox में कोई website open करते हैं, तो JavaScript browser
के अंदर execute होती है।

इसका use mainly Frontend tasks के लिए होता है।

**Examples:** - Button click करने पर message show करना। - Form validation
करना। - Menu को open और close करना। - Webpage का content change करना।

## 4.2 JavaScript with Node.js

Node.js JavaScript को browser के बाहर run करने की facility देता है। इसका use
Backend और Server-Side applications बनाने में किया जाता है।

Node.js की मदद से JavaScript system और network से जुड़े कई tasks कर सकती है।

### Node.js के तीन important use cases

**1. File System**

Files को read, write और manage करना।

Example: किसी application में user की report को file में save करना।

**2. Network**

HTTP requests और network communication handle करना।

Example: Browser से आने वाली request को server पर receive करना।

**3. Database**

MongoDB और MySQL जैसे databases से connect करना।

Example: Registration form से student details लेकर database में save करना।

### Browser vs Node.js

  -----------------------------------------------------------------------
  Basis                   Browser JavaScript      Node.js
  ----------------------- ----------------------- -----------------------
  कहाँ run होती है?         Web Browser में           Browser के बाहर

  Main use                Frontend                Backend और Server-Side
                                                  tasks

  Examples                Button click, form      Server, files, network
                          validation              requests

  APIs                    Browser APIs            Node.js APIs और
                                                  JavaScript APIs
  -----------------------------------------------------------------------

**Important:** दोनों जगह JavaScript use होती है, लेकिन दोनों environments में
available APIs और facilities अलग हो सकती हैं।

------------------------------------------------------------------------

# 5. What is V8 JavaScript Engine?

V8 एक JavaScript Engine है जिसे Google ने develop किया है। Google Chrome में
JavaScript execute करने के लिए इसका use होता है। Node.js भी V8 Engine का
use करता है।

### V8 Engine का काम

जब हम JavaScript code लिखते हैं, तो computer को उस code को execute करना
होता है। V8 Engine JavaScript code को process और compile करके execute करता
है।

V8 में Just-In-Time (JIT) compilation जैसी techniques use होती हैं, जो
JavaScript execution को fast बनाने में help करती हैं।

### Example

``` javascript
console.log("Hello Students");
```

जब यह code Node.js में run होता है, तो Node.js runtime और V8 Engine मिलकर
इसे execute करने में role निभाते हैं।

**Remember:** - JavaScript = Programming Language - V8 = JavaScript
Engine - Node.js = JavaScript Runtime Environment

------------------------------------------------------------------------

# 6. What are Built-in APIs in Node.js?

API का full form **Application Programming Interface** है।

आसान भाषा में, API methods और facilities का ऐसा set है जिसकी मदद से हम किसी
system या software के साथ काम कर सकते हैं।

Node.js में कई Built-in Modules और APIs available होते हैं। इनकी मदद से common
tasks के लिए हर बार external package install करना जरूरी नहीं होता।

Slides में दिए गए दो examples:

## 6.1 File System -- `fs`

`fs` module का use files और directories के साथ काम करने के लिए होता है।

इसकी मदद से हम: - File read कर सकते हैं। - File में data write कर सकते हैं। -
File create कर सकते हैं। - File delete कर सकते हैं।

### Practical Example

``` javascript
const fs = require("fs");

fs.writeFileSync("message.txt", "Welcome to Node.js");

console.log("File created successfully");
```

**Explanation:** - `require("fs")` -- File System module को import करता
है। - `writeFileSync()` -- File में data write करता है। - `console.log()` --
Terminal पर message print करता है।

## 6.2 HTTP -- `http`

`http` module का use HTTP server create करने और requests तथा responses
handle करने के लिए किया जाता है।

### Practical Example

``` javascript
const http = require("http");

const server = http.createServer((req, res) => {
    res.end("Welcome to Node.js Server");
});

server.listen(3000, () => {
    console.log("Server is running on port 3000");
});
```

### Run और Test कैसे करें?

1.  Code को `server.js` नाम से save करें।
2.  Terminal में command run करें:

``` bash
node server.js
```

3.  Browser में यह URL open करें:

``` text
http://localhost:3000
```

आपको browser में यह message दिखाई देगा:

``` text
Welcome to Node.js Server
```

**Code को समझिए:** - `http` -- HTTP module import करता है। -
`createServer()` -- एक HTTP server create करता है। - `req` -- Client की
request की information देता है। - `res` -- Client को response send करने के
लिए use होता है। - `listen(3000)` -- Server को port 3000 पर start करता है।

------------------------------------------------------------------------

# 7. What is npm Ecosystem?

npm का full form **Node Package Manager** है।

Node.js projects में npm का use packages और project dependencies manage
करने के लिए किया जाता है।

### What is a Package?

Package reusable code होता है, जिसे developer अपने project में use कर सकता है।

Example: अगर हमें Node.js project में Express.js use करना है, तो npm से इसे
install कर सकते हैं।

``` bash
npm install express
```

### npm के Main Uses

1.  Packages और libraries install करना।
2.  Project dependencies manage करना।
3.  Package versions manage करना।
4.  `package.json` में project information और dependencies रखना।
5.  Project scripts run करना।

**Simple Example:** अगर हर developer को हर feature का पूरा code खुद लिखना
पड़े, तो development में काफी time लगेगा। npm packages reusable code provide
करते हैं, जिससे development आसान और faster होता है।

------------------------------------------------------------------------

# 8. Why Do We Need Node.js?

अब सवाल है कि JavaScript पहले से browser में run होती थी, तो Node.js की जरूरत
क्यों पड़ी?

एक major reason यह है कि JavaScript का use सिर्फ Frontend तक limited न रहे।
Node.js की मदद से JavaScript का use Backend Development में भी किया जा सकता
है।

## 8.1 Single Language for Full Stack Development

Full Stack Development में developer Frontend और Backend दोनों पर काम करता
है।

Node.js की मदद से JavaScript का use दोनों sides पर किया जा सकता है।

इससे एक project में एक ही programming language use करना आसान हो जाता है।

### Example: MERN Stack

MERN Stack एक popular technology stack है।

  Technology   Work
  ------------ --------------------------------
  MongoDB      Database
  Express.js   Backend Web Framework
  React.js     Frontend User Interface
  Node.js      JavaScript Runtime Environment

### Real-Life Example: Student Management System

मान लीजिए हमें एक Student Management System बनाना है:

-   **React.js:** Student Registration Form बनाएगा।
-   **Node.js + Express.js:** Backend requests handle करेंगे।
-   **MongoDB:** Student का data store करेगा।

इस तरह पूरे application में JavaScript का use किया जा सकता है।

## 8.2 High Performance

Node.js V8 Engine का use करता है। इसका asynchronous और non-blocking I/O
model multiple I/O-based operations को efficiently manage करने में help
करता है।

इससे Node.js उन applications के लिए useful हो सकता है जहाँ एक साथ बहुत सारी
requests आती हैं।

Example: एक website पर एक ही समय में कई users requests send कर रहे हों, तो
Node.js का event-driven model इन requests को manage करने में help करता है।

**Note:** Performance application के code, database, server resources और
architecture पर भी depend करती है। Node.js हर situation में सबसे fast
technology नहीं है।

## 8.3 Event-Driven Architecture

Event का मतलब है application में होने वाली कोई घटना।

Examples: - User ने button click किया। - Server को HTTP request मिली। -
File reading complete हुई। - Database से response मिला।

Event-Driven Architecture में program events के according related
operations execute करता है।

### Real-Life Example: Restaurant

मान लीजिए restaurant में waiter customer का order लेता है। Order kitchen में
भेजने के बाद वह दूसरे customers के orders भी ले सकता है। खाना ready होने पर वह
पहले customer को serve कर देता है।

इसी तरह Node.js I/O operations के दौरान हर operation के complete होने तक
execution को रोकने के बजाय दूसरे tasks manage कर सकता है।

## 8.4 Non-Blocking I/O

I/O का full form Input/Output है।

File read करना, file write करना और network request करना I/O operations के
examples हैं।

**Blocking I/O:** किसी operation के complete होने तक execution flow को
wait करना पड़ सकता है।

**Non-Blocking I/O:** I/O operation start करने के बाद program दूसरे tasks
perform कर सकता है। Operation complete होने पर उसका result callback,
Promise या दूसरे asynchronous mechanism से handle किया जाता है।

### Simple Example

मान लीजिए आप एक file read कर रहे हैं:

-   Blocking approach में आगे का काम file operation complete होने तक wait कर
    सकता है।
-   Non-Blocking approach में file read operation start करके program दूसरे
    tasks perform कर सकता है। File read होने के बाद result handle किया जाता
    है।

Node.js का non-blocking I/O model server applications के लिए useful है।

## 8.5 Scalable for Modern Applications

Scalability का मतलब है application की capacity को बढ़ाना ताकि users या
workload बढ़ने पर भी system को manage किया जा सके।

Node.js का use इन applications में किया जा सकता है:

-   Real-Time Chat Applications
-   Streaming Platforms
-   Online Games
-   APIs और Web Applications

------------------------------------------------------------------------

# 9. Where is Node.js Used?

Presentation में कुछ popular companies के examples दिए गए हैं:

  Company    Slides में बताया गया Use
  ---------- ------------------------------------------------------
  Netflix    Faster streaming experience
  LinkedIn   Large amount of data handle करना
  PayPal     Secure transactions और scalability
  Uber       Driver और rider के बीच real-time data synchronization
  Trello     Real-time boards में asynchronous updates

इन examples से समझ सकते हैं कि Node.js का use छोटे projects के साथ-साथ बड़े
applications के backend और services में भी किया जाता है।

------------------------------------------------------------------------

# 10. Is Node.js a Language or a Framework?

यह एक important Interview Question है।

**Node.js न तो Programming Language है और न ही Framework। यह एक
JavaScript Runtime Environment है।**

इन technologies के बीच difference समझिए:

  -----------------------------------------------------------------------
  Name                    Type                    Main Work
  ----------------------- ----------------------- -----------------------
  JavaScript              Programming Language    Code और application
                                                  logic लिखना

  Node.js                 Runtime Environment     Browser के बाहर
                                                  JavaScript execute करना

  Express.js              Web Framework           Node.js पर web servers
                                                  और APIs बनाना आसान करना

  React.js                JavaScript Library      User Interface बनाना
  -----------------------------------------------------------------------

### Easy Way to Remember

JavaScript में हम code लिखते हैं। Node.js उस code को browser के बाहर run करने
का environment देता है। Express.js backend web development आसान करता है और
React.js frontend interface बनाने में help करता है।

------------------------------------------------------------------------

# 11. Topics Covered in This Lesson

Slides के sequence के according इस lesson में ये topics cover किए गए हैं:

1.  Introduction to Node.js
2.  Definition of Node.js
3.  Open Source
4.  View, Modify and Contribute
5.  Cross-Platform
6.  Windows, macOS and Linux
7.  JavaScript Runtime Environment
8.  JavaScript in Browser
9.  JavaScript with Node.js
10. File System, Network and Database
11. V8 JavaScript Engine
12. Built-in APIs
13. `fs` and `http` Modules
14. npm Ecosystem
15. Why Do We Need Node.js?
16. Single Language for Full Stack Development
17. MERN Stack
18. High Performance
19. Event-Driven Architecture
20. Non-Blocking I/O
21. Scalable Modern Applications
22. Where is Node.js Used?
23. Netflix, LinkedIn, PayPal, Uber and Trello Examples
24. Is Node.js a Language or a Framework?

------------------------------------------------------------------------

# 12. Quick Revision -- Important Questions & Answers

### Q1. What is Node.js?

**Answer:** Node.js is an open-source JavaScript Runtime Environment
that allows us to execute JavaScript code outside the browser.

### Q2. Is Node.js a Programming Language?

**Answer:** No. Node.js is a Runtime Environment. JavaScript is the
programming language.

### Q3. What is Open Source?

**Answer:** Open Source means the software source code is publicly
available and developers can use, study and contribute according to its
license.

### Q4. Which Operating Systems support Node.js?

**Answer:** Windows, macOS and Linux.

### Q5. What is V8 Engine?

**Answer:** V8 is a JavaScript Engine developed by Google. It is used by
Chrome and Node.js to execute JavaScript.

### Q6. What is npm?

**Answer:** npm stands for Node Package Manager. It is used to install
and manage project packages and dependencies.

### Q7. What is the use of the `fs` module?

**Answer:** It is used to work with files and directories, such as
reading and writing files.

### Q8. What is the use of the `http` module?

**Answer:** It is used to create HTTP servers and handle requests and
responses.

### Q9. What is the full form of MERN?

**Answer:** MongoDB, Express.js, React.js and Node.js.

### Q10. What is Non-Blocking I/O?

**Answer:** In Non-Blocking I/O, the program does not need to stop and
wait for an I/O operation to complete. It can manage other tasks while
that operation is in progress.

------------------------------------------------------------------------

# 13. Student Practice Assignment

## Section A -- Short Answer Questions

1.  Define Node.js.
2.  What is Open Source?
3.  Explain Cross-Platform.
4.  What is a Runtime Environment?
5.  What is the role of V8 Engine?
6.  Write the full form of npm.
7.  What are Built-in APIs?
8.  What is the use of the `fs` module?
9.  What is the use of the `http` module?
10. Differentiate between JavaScript and Node.js.

## Section B -- Descriptive Questions

1.  Explain the main features of Node.js.
2.  Differentiate between Browser JavaScript and Node.js.
3.  Explain View, Modify and Contribute in Open Source.
4.  Explain the role of V8 Engine in Node.js.
5.  Explain all components of MERN Stack.
6.  What is Event-Driven Architecture? Explain with an example.
7.  Explain Non-Blocking I/O with an example.
8.  Explain the uses of Node.js in modern applications.

## Section C -- Practical Tasks

1.  Write a JavaScript program using `console.log()`.
2.  Create a text file using the `fs` module.
3.  Read the content of a text file using the `fs` module.
4.  Create a basic HTTP server using the `http` module.
5.  Run the server on port 3000.
6.  Open `http://localhost:3000` in your browser and test the response.

------------------------------------------------------------------------

# 14. Chapter Summary

इस lesson में हमने सीखा कि JavaScript सिर्फ browser में ही नहीं, बल्कि Node.js
की मदद से server पर भी run की जा सकती है।

Node.js एक Open-Source और Cross-Platform JavaScript Runtime Environment
है। यह V8 Engine का use करता है और File System, HTTP तथा Network से जुड़े
tasks के लिए built-in facilities provide करता है।

npm की मदद से developers project packages और dependencies manage कर सकते
हैं। Node.js का use Full Stack Development, APIs, real-time applications
और scalable backend systems में किया जाता है।

**Next Lesson:** History and Features of Node.js, और Node.js vs
JavaScript।

------------------------------------------------------------------------

**Course:** Node.js Beginner Module\
**Lesson 01:** Introduction to Node.js\
**Prepared for:** Classroom Teaching, Practical Learning and Student
Revision
