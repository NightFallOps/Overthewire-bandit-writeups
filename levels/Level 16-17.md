## Level 16 → 17 <!-- {{{ -->

### 🎯 Goal
Find the right port between 31000 and 32000 on `localhost`, then submit the current password over SSL/TLS to get the next credentials.

### 🧰 Commands
- `nmap` : scan for open ports (`-p` sets the range, `-sV` identifies services)
- `openssl s_client` : talk to a TLS service
- `chmod` : restrict a key file's permissions
- `ssh -i` : log in with a private key

### 🧭 Approach (no solution)
Scanned the range, narrowed it to the ports using TLS, and picked the one that didn't just echo my input. Saved the key it returned and used it to log in.

### 🧱 Stuck on
Several ports were open, and input starting with certain letters was treated as a command by `s_client`.

### 💡 Takeaway
> Scan before guessing, and use `-quiet` when sending data. Never put the returned key in your notes.

---
<!-- }}} -->
