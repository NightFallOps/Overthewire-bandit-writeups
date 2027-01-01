## Level 22 → 23 <!-- {{{ -->

### 🎯 Goal
A cron job runs a script as `bandit23`. Read the script and work out where it puts the password.

### 🧰 Commands
- `cat` : read the cron entry and the script
- `whoami` : show the current username
- `md5sum` : compute a hash of some input
- `cut` : keep selected fields from a line

### 🧭 Approach (no solution)
Traced how the script builds the output filename, then reproduced that step with the value it would have when run by the cron job.

### 🧱 Stuck on
Running the script myself used my own username, so it pointed to the wrong file.

### 💡 Takeaway
> Check who a script runs as, because variables can differ between users.

---
<!-- }}} -->
