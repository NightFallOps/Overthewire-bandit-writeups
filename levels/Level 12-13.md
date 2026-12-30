## Level 12 → 13 <!-- {{{ -->

### 🎯 Goal
Recover the password from `data.txt`, a hex dump of a file that has been compressed repeatedly.

### 🧰 Commands
- `mktemp -d` : make a temporary working directory
- `cp` / `mv` : copy and rename files
- `xxd -r` : turn a hex dump back into binary
- `file` : identify the current format
- `gzip -d` / `bzip2 -d` / `tar -xf` : unpack each layer

### 🧭 Approach (no solution)
Copied the file to a temporary directory, reversed the hex dump, then checked the type and unpacked one layer at a time until it was plain text.

### 🧱 Stuck on
The home directory isn't writable, and `gzip` rejects a file without a suffix it recognises.

### 💡 Takeaway
> Run `file` after every step, and trust its answer over the filename.

---
<!-- }}} -->
