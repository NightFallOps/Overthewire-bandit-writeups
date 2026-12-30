## Level 2 → 3 <!-- {{{ -->

### 🎯 Goal
Read the password from a file with an awkward name in the home directory.

### 🧰 Commands
- `ls` : list files
- `cat` : print a file's contents

### 🧭 Approach (no solution)
Made sure the shell saw the name as one argument, and `cat` didn't see it as an option.

### 🧱 Stuck on
Spaces split a name into several arguments, and leading dashes look like options.

### 💡 Takeaway
> Quote or escape spaces, and give a path when a name starts with `-`. `Tab` completion helps with escaping.

---
<!-- }}} -->
