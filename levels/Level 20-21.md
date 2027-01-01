## Level 20 → 21 <!-- {{{ -->

### 🎯 Goal
Use the setuid binary, which connects to a port on `localhost` and sends back the next password if it receives the current one.

### 🧰 Commands
- `nc -l` : listen on a port
- `&` / `jobs` / `fg` : manage background tasks
- `tmux` : use two terminal panes in one session

### 🧭 Approach (no solution)
Started my own listener ready to send this level's password, then ran the binary against that port.

### 🧱 Stuck on
The listener and the binary have to run at the same time, and the listener must start first.

### 💡 Takeaway
> A connection has two ends: one listens, the other connects.

---
<!-- }}} -->
