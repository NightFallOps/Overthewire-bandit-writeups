## Level 4 → 5 <!-- {{{ -->

### 🎯 Goal
Find the only human-readable file in the `inhere` directory.

### 🧰 Commands
- `cd` : change directory
- `ls` : list files
- `file` : identify what kind of data a file holds
- `cat` : print a file's contents
- `reset` : restore a garbled terminal

### 🧭 Approach (no solution)
Checked the type of every file by using the following command "file ./*".

### 🧱 Stuck on
The filenames start with `-`, and printing binary data can mess up the terminal.

### 💡 Takeaway
> Check a file's type before reading it. A wildcard with a `./` prefix handles many awkward names.

---
<!-- }}} -->
