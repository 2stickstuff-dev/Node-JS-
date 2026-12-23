# Module 5: Node.js Core Modules

## Introduction

Node.js Core Modules are built-in modules provided by Node.js. You do
not need to install them separately.

You can import a core module using `require()`.

``` js
const fs = require('fs');
```

This module covers four important core modules:

1.  File System (`fs`)
2.  Path (`path`)
3.  Operating System (`os`)
4.  HTTP (`http`)

------------------------------------------------------------------------

## 1. File System (`fs`) Module

**Meaning:** `fs` stands for File System. It is used to work with files
and folders.

Common tasks: - Create or write files - Read files - Add data to files -
Rename files - Delete files

### Create or write a file

``` js
const fs = require('fs');

fs.writeFileSync('demo.txt', 'Hello Node.js');
```

This creates `demo.txt` and writes `Hello Node.js` into it.

### Read a file

``` js
const fs = require('fs');

const data = fs.readFileSync('demo.txt', 'utf8');
console.log(data);
```

**Output:**

``` text
Hello Node.js
```

### Important `fs` methods

  Method               Purpose
  -------------------- ---------------------------
  `writeFileSync()`    Create or write to a file
  `readFileSync()`     Read a file
  `appendFileSync()`   Add data to a file
  `unlinkSync()`       Delete a file
  `renameSync()`       Rename a file

> Note: Methods ending in `Sync` run synchronously, meaning Node.js
> waits for the operation to finish before moving on.

------------------------------------------------------------------------

## 2. Path Module

**Meaning:** The `path` module helps you work with file and folder
paths. It handles differences between operating systems.

### Example: Join paths

``` js
const path = require('path');

const filePath = path.join('folder', 'demo.txt');
console.log(filePath);
```

**Typical output on Windows:** `folder\\demo.txt`\
**Typical output on Linux/macOS:** `folder/demo.txt`

### Example: Get the file name and extension

``` js
const path = require('path');

console.log(path.basename('/home/demo.txt'));
console.log(path.extname('/home/demo.txt'));
```

**Output:**

``` text
demo.txt
.txt
```

### Important `path` methods

  -----------------------------------------------------------------------
  Method                              Purpose
  ----------------------------------- -----------------------------------
  `path.join()`                       Joins path segments

  `path.basename()`                   Returns the final part of a path,
                                      usually the file name

  `path.dirname()`                    Returns the directory portion

  `path.extname()`                    Returns the file extension

  `path.resolve()`                    Creates an absolute path
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 3. OS Module

**Meaning:** The `os` module provides information about the computer's
operating system and hardware.

It can provide: - Operating system platform - CPU architecture and
details - Computer hostname - Free memory - Total memory

### Example

``` js
const os = require('os');

console.log(os.platform());
console.log(os.arch());
console.log(os.hostname());
console.log(os.freemem());
console.log(os.totalmem());
```

The output depends on the computer running the program.

### Important `os` methods

  Method            Purpose
  ----------------- ---------------------------------------
  `os.platform()`   Returns the operating system platform
  `os.arch()`       Returns the CPU architecture
  `os.hostname()`   Returns the computer's hostname
  `os.freemem()`    Returns available memory in bytes
  `os.totalmem()`   Returns total system memory in bytes
  `os.cpus()`       Returns information about CPU cores

------------------------------------------------------------------------

## 4. HTTP Module

**Meaning:** HTTP stands for Hypertext Transfer Protocol. Node.js
provides the `http` module to create web servers and handle HTTP
requests and responses.

### Example: Create a basic server

``` js
const http = require('http');

const server = http.createServer((req, res) => {
    res.write('Hello World');
    res.end();
});

server.listen(3000, () => {
    console.log('Server started on port 3000');
});
```

### How to run it

1.  Save the code in a file named `server.js`.
2.  Open a terminal in that folder.
3.  Run `node server.js`.
4.  Open `http://localhost:3000` in your browser.

**Browser output:**

``` text
Hello World
```

### Important HTTP methods

  Method                  Purpose
  ----------------------- -------------------------------
  `http.createServer()`   Creates an HTTP server
  `server.listen()`       Starts listening for requests
  `res.write()`           Writes response data
  `res.end()`             Ends the response

------------------------------------------------------------------------

## Quick Comparison

  Module   Main use
  -------- -----------------------------------------------
  `fs`     Create, read, update, and delete files
  `path`   Work with file and folder paths
  `os`     Get operating system and hardware information
  `http`   Create a web server and handle requests

------------------------------------------------------------------------

## Practice Quiz

1.  What is the main use of the `fs` module?
    -   A. Create a server
    -   B. Manage files
    -   C. Check CPU details
2.  What does `path.basename()` return?
    -   A. The final part of a path, usually the file name
    -   B. The file size
    -   C. The operating system
3.  What does `os.platform()` provide?
    -   A. A way to delete files
    -   B. Operating system platform information
    -   C. A way to start a server
4.  What is the `http` module used for?
    -   A. Reading files
    -   B. Checking computer memory
    -   C. Creating HTTP servers

### Answer Key

1.  B --- Manage files
2.  A --- The final part of a path, usually the file name
3.  B --- Operating system platform information
4.  C --- Creating HTTP servers

------------------------------------------------------------------------

## Summary

-   **FS:** Works with files.
-   **Path:** Works with file and folder paths.
-   **OS:** Provides system information.
-   **HTTP:** Helps create web servers.

Practice each code example in Node.js to understand how these core
modules work.
