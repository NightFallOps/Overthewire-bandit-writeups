## Level 0 → 1 <!-- {{{ -->

### 🎯 Goal
Log in over SSH and find the password for the next level stored in a file called readme located in the home directory.

### 🧰 Commands
- `ssh` : connect to a remote machine (`-p` sets the port)
- `ls` : list files
- `cat readme` : print a file's contents

### 🧭 Approach (no solution)
Connected as bandit0, listed the home directory, then read the file I found.

### 🧱 Stuck on
SSH uses port 2220, not the default 22.

### 💡 Takeaway
> Look around with `ls` before doing anything else.

---
<!-- }}} -->
