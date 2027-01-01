## Level 23 → 24 <!-- {{{ -->

### 🎯 Goal
A cron job runs scripts as `bandit24`. Read how it works, then write a script that gets the next password.

### 🧰 Commands
- `cat` : read the cron entry and its script
- `mktemp -d` : make a temporary working directory
- `vim` : write the script
- `chmod` : set execute and write permissions
- `cp` : put the script where the job looks for it

### 🧭 Approach (no solution)
Wrote a small script that saves the password somewhere I can read, placed it in the watched directory and waited for the job to run.

### 🧱 Stuck on
Permissions: `bandit24` had to be able to run my script and write to my output directory.

### 💡 Takeaway
> Keep a copy of your script, because the job deletes it after running. Start it with a shebang (`#!/bin/bash`).

---
<!-- }}} -->
