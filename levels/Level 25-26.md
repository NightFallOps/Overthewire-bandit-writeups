## Level 25 → 26 <!-- {{{ -->

### 🎯 Goal
Log in as `bandit26`, whose shell is not `/bin/bash`, and find a way to stay in.

### 🧰 Commands
- `ssh -i` : log in with a private key
- `cat /etc/passwd` : see each user's login shell
- `more` : the pager the login shell relies on
- `vim` : can be opened from inside the pager

### 🧭 Approach (no solution)
Checked what the login shell does, made the pager pause instead of exiting, then used it as a way into an editor and from there to a shell.

### 🧱 Stuck on
The connection closed right after showing a banner. The terminal's size turned out to matter.

### 💡 Takeaway
> Interactive programs can have escape features, so a restricted login is only as safe as the programs it runs.

---
<!-- }}} -->
