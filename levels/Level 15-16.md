## Level 15 → 16 <!-- {{{ -->

### 🎯 Goal
Submit the current password to port 30001 on `localhost` using SSL/TLS.

### 🧰 Commands
- `openssl s_client` : open an encrypted connection (`-connect host:port`)

### 🧭 Approach (no solution)
Opened a TLS connection to the local service, then sent this level's password through it.

### 🧱 Stuck on
Plain `nc` didn't work because the service expects encryption. Certificate details also filled the screen.

### 💡 Takeaway
> Match the client to the protocol. The `-quiet` option cuts the extra output and stops some input being read as commands.

---
<!-- }}} -->
