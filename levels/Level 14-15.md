## Level 14 → 15 <!-- {{{ -->

### 🎯 Goal
Get the next password by submitting the current level's password to port 30000 on `localhost`.

### 🧰 Commands
- `cat` : print a file's contents
- `nc` : open a raw connection to a host and port

### 🧭 Approach (no solution)
Read this level's password from the location given on the previous level's page, connected to the local service and sent it.

### 🧱 Stuck on
The service runs on the server itself, so I had to connect from inside my SSH session.

### 💡 Takeaway
> `localhost` means the machine you're currently on, and a port identifies one service on it.

---
<!-- }}} -->
