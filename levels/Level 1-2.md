## Level 1 → 2 <!-- {{{ -->

### 🎯 Goal
Read the password from a file named `-` in the home directory.

### 🧰 Commands
- `ls` : list files
- `cat` : print a file's contents

### 🧭 Approach (no solution)
Found the file, then told `cat` it was a path rather than a special argument.

### 🧱 Stuck on
Many commands treat `-` as standard input, so `cat` just waited for typing. `Ctrl+C` gets out.

### 💡 Takeaway
> Odd filenames need to be written so they can't be mistaken for options or input.

---
<!-- }}} -->
