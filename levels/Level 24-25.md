## Level 24 → 25 <!-- {{{ -->

### 🎯 Goal
A service on port 30002 returns the next password if given the current password and the correct 4-digit PIN.

### 🧰 Commands
- `for` : loop over a range of values
- `nc` : send data to a port
- `grep` : filter the responses (`-v` hides matching lines)

### 🧭 Approach (no solution)
Generated every possible attempt with a loop, sent them all through one connection and filtered out the failure messages.

### 🧱 Stuck on
Opening a new connection for each PIN was slow, and PINs need leading zeros.

### 💡 Takeaway
> Automate repetitive work, and reuse a connection where the service allows it.

---
<!-- }}} -->
