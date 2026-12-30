## Level 11 → 12 <!-- {{{ -->

### 🎯 Goal
Find the password in `data.txt`, where all letters have been rotated by 13 positions (ROT13).

### 🧰 Commands
- `cat` : print a file's contents
- `tr` : translate one set of characters into another

### 🧭 Approach (no solution)
Mapped each letter back 13 places, handling uppercase and lowercase, and left everything else unchanged.

### 🧱 Stuck on
`tr` reads from standard input, so the file has to be piped or redirected into it.

### 💡 Takeaway
> Rotating by 13 twice gets you back to the original, so the same operation encodes and decodes.

---
<!-- }}} -->
