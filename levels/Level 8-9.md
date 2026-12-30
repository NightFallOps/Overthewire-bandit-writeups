## Level 8 → 9 <!-- {{{ -->

### 🎯 Goal
Find the password in `data.txt`, on the only line that occurs exactly once.

### 🧰 Commands
- `sort` : put lines in order
- `uniq` : filter or count repeated lines (`-u` keeps unrepeated ones)

### 🧭 Approach (no solution)
Grouped identical lines together first, then filtered out every line that had a duplicate.

### 🧱 Stuck on
`uniq` only compares neighbouring lines, so it didn't work on the unsorted file.

### 💡 Takeaway
> Sort before using `uniq`, and connect the two with a pipe (`|`).

---
<!-- }}} -->
