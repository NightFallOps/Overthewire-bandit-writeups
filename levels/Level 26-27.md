## Level 26 → 27 <!-- {{{ -->

### 🎯 Goal
Get a working shell as `bandit26`, then retrieve the password for `bandit27`.

### 🧰 Commands
- `more` / `vim` : the way out of the restricted login
- `ls -l` : find files and check their permissions
- `cat` : print a file's contents

### 🧭 Approach (no solution)
Used the same pager-to-editor route to start a proper shell, then found a setuid program in the home directory and used it to read what `bandit27` can access.

### 🧱 Stuck on
Vim's default shell was still the restricted one, so I had to change its `shell` setting first.

### 💡 Takeaway
> Combine earlier skills: escape the restricted program, then check for setuid binaries.

---
<!-- }}} -->
