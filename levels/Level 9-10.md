## Level 9 → 10 <!-- {{{ -->

### 🎯 Goal
Find the password in `data.txt`, in one of the few human-readable strings, preceded by several `=` characters.

### 🧰 Commands
- `strings` : extract readable text from a file
- `grep` : filter lines by a pattern

### 🧭 Approach (no solution)
Pulled out only the readable text, then filtered it for the marker.

### 🧱 Stuck on
Searching the file directly only reported that a binary file matched, or printed unreadable characters.

### 💡 Takeaway
> Extract the text from binary data before searching it.

---
<!-- }}} -->
