## Level 13 → 14 <!-- {{{ -->

### 🎯 Goal
Use the private SSH key in the home directory to log in as `bandit14`.

### 🧰 Commands
- `scp` : copy files over SSH (`-P` sets the port)
- `chmod` : change file permissions
- `ssh` : log in (`-i` selects a private key)

### 🧭 Approach (no solution)
Copied the key to my own machine, restricted who could read it, then used it to log in as the next user.

### 🧱 Stuck on
SSH refuses a private key that other users can read.

### 💡 Takeaway
> A private key is as sensitive as a password. Never commit it to a repository.

---
<!-- }}} -->
