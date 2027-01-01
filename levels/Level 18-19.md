## Level 18 → 19 <!-- {{{ -->

### 🎯 Goal
Read the password from `readme` in the home directory, even though `.bashrc` logs you out on login.

### 🧰 Commands
- `ssh` : can run a single command on the remote machine
- `cat` : print a file's contents

### 🧭 Approach (no solution)
Asked SSH to run a command to read the file instead of opening an interactive shell.

### 🧱 Stuck on
Every normal login closed immediately with `Byebye!`.

### 💡 Takeaway
> SSH doesn't have to open a shell session: anything placed after the destination runs as a remote command.

---
<!-- }}} -->
