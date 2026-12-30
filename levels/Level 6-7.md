## Level 6 → 7 <!-- {{{ -->

### 🎯 Goal
Find a file somewhere on the server that is owned by user `bandit7`, owned by group `bandit6`, and 33 bytes in size.

### 🧰 Commands
- `find` : search by owner, group and size
- `cat` : print a file's contents

### 🧭 Approach (no solution)
Searched from the top of the filesystem using all three properties, and filtered out the error messages.

### 🧱 Stuck on
"Permission denied" messages buried the one useful result.

### 💡 Takeaway
> Start at `/` to search everywhere, and redirect errors with `2>/dev/null`.

---
<!-- }}} -->
