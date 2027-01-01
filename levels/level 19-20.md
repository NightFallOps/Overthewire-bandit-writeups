## Level 19 → 20 <!-- {{{ -->

### 🎯 Goal
Use the setuid binary in the home directory to read the next level's password.

### 🧰 Commands
- `ls -l` : show permissions and owners
- `id` : show which user you're acting as
- `cat` : print a file's contents

### 🧭 Approach (no solution)
Ran the program without arguments to learn its usage, then used it to read a file only `bandit20` can access.

### 🧱 Stuck on
Reading the password file directly gave "Permission denied".

### 💡 Takeaway
> An `s` in the owner's permissions means the program runs with the owner's privileges.

---
<!-- }}} -->
