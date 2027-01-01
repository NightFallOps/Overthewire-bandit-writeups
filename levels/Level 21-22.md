## Level 21 → 22 <!-- {{{ -->

### 🎯 Goal
A program runs automatically through `cron`. Check its configuration in `/etc/cron.d/` and work out what it does.

### 🧰 Commands
- `ls` : list files
- `cat` : read the cron entry and the script

### 🧭 Approach (no solution)
Found the relevant cron job, followed it to the script it runs, and read where that script writes its output.

### 🧱 Stuck on
The cron entry only points to a script, so I had to open that too.

### 💡 Takeaway
> Follow the chain: schedule, then script, then the files it touches.

---
<!-- }}} -->
