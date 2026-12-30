# 🏴 OverTheWire: Bandit Notes

My notes from the [Bandit wargame](https://overthewire.org/wargames/bandit/). No passwords or keys, but topics and notes may hint at solutions.

All notes are in "Levels" Folder.

## 📚 Basics and files

| Level   | Topic                       | Done |
|---------|-----------------------------|------|
| 0 → 1   | Reading files               | ⬜ |
| 1 → 2   | Dashed filenames            | ⬜ |
| 2 → 3   | Spaces in filenames         | ⬜ |
| 3 → 4   | Hidden files                | ⬜ |
| 4 → 5   | File types                  | ⬜ |
| 5 → 6   | Finding by file properties  | ⬜ |
| 6 → 7   | Finding by owner and group  | ⬜ |

## 🔤 Text and data

| Level   | Topic                       | Done |
|---------|-----------------------------|------|
| 7 → 8   | Searching text              | ⬜ |
| 8 → 9   | Sorting and unique lines    | ⬜ |
| 9 → 10  | Strings in binary data      | ⬜ |
| 10 → 11 | Base64                      | ⬜ |
| 11 → 12 | Letter rotation             | ⬜ |
| 12 → 13 | Hex dumps and compression   | ⬜ |

## 🌐 SSH and networking

| Level   | Topic                       | Done |
|---------|-----------------------------|------|
| 13 → 14 | SSH keys                    | ⬜ |
| 14 → 15 | Talking to a port           | ⬜ |
| 15 → 16 | SSL/TLS connections         | ⬜ |
| 16 → 17 | Port scanning               | ⬜ |
| 17 → 18 | Comparing files             | ⬜ |
| 18 → 19 | Remote commands over SSH    | ⬜ |

## ⚙️ Permissions and automation

| Level   | Topic                       | Done |
|---------|-----------------------------|------|
| 19 → 20 | Setuid programs             | ⬜ |
| 20 → 21 | Local network listeners     | ⬜ |
| 21 → 22 | Cron jobs                   | ⬜ |
| 22 → 23 | Reading shell scripts       | ⬜ |
| 23 → 24 | Writing shell scripts       | ⬜ |
| 24 → 25 | Automating repeated guesses | ⬜ |
| 25 → 26 | Unusual login shells        | ⬜ |
| 26 → 27 | Shell escape and setuid     | ⬜ |

## 🌿 Git and shell escapes

| Level   | Topic                       | Done |
|---------|-----------------------------|------|
| 27 → 28 | Cloning a repository        | ⬜ |
| 28 → 29 | Commit history              | ⬜ |
| 29 → 30 | Branches                    | ⬜ |
| 30 → 31 | Tags                        | ⬜ |
| 31 → 32 | Committing and pushing      | ⬜ |
| 32 → 33 | Restricted shells           | ⬜ |
| 33 → 34 | Final level                 | ⬜ |

## 📝 What I've learned
### Basics and files
- **Filenames can be tricky:** Linux treats leading dashes (`-`) as flags and spaces as argument separators. Use `./` (like `cat ./-`), quotes (`" "`), or escaping with `\` to handle them.
- **Hidden files:** Files starting with `.` don't appear in a plain `ls`—use `ls -la` to reveal them.
- **File types:** `file` inspects the actual data inside a file (e.g., `ASCII text` vs. binary `data`) so you don't dump unreadable characters to your terminal.
- **Finding files by properties:** `find` lets you search recursively by size (`-size`), owner (`-user`), group (`-group`), and permissions (like `! -executable`), while `2>/dev/null` hides cluttering permission-denied errors.

### Text and data
- **Searching and filtering text:** `grep` pulls matching lines out of large files, and piping (`|`) lets you chain commands together.
- **Sorting and deduplicating:** `sort` orders lines alphabetically, which lets `uniq -u` isolate lines that only appear once.
- **Extracting readable text:** `strings` pulls human-readable ASCII text straight out of binary files.
- **Encoding and obfuscation:** `base64 -d` decodes Base64 data, and `tr` translates or rotates characters (like ROT13).
- **Hex dumps and compression:** `xxd -r` reverses a hex dump back into a binary file, and checking the output of `file` tells you whether to decompress with `gzip`, `bzip2`, or `tar`—often repeatedly.

### SSH and networking
- **Key-based authentication:** `ssh -i <keyfile>` authenticates using a private SSH key instead of a password (make sure key permissions are restricted with `chmod 600` if needed).
- **Talking to ports:** `nc` (netcat) connects directly to raw TCP services, while `openssl s_client -connect` handles encrypted SSL/TLS connections.
- **Port scanning and diffing:** `nmap` discovers open ports and running services, and `diff` compares two files line by line to spot what changed.
- **Remote commands over SSH:** Passing a command at the end of an `ssh` call executes it on the remote host without needing an interactive shell (useful when `.bashrc` logs you out immediately).

### Permissions and automation
- **Setuid binaries:** Executables with the setuid bit run with the permissions of the file's owner rather than the user running them.
- **Local network listeners:** Tools like `nc -l` can spin up a temporary local listener to receive data from a connecting service.
- **Cron jobs:** Scheduled tasks live in `/etc/cron.d/` and run automatically on a timer—reading the scripts they execute often reveals misconfigurations or exposed paths.
- **Shell scripting and brute-forcing:** Writing short Bash loops allows you to automate repetitive tasks like testing a range of PINs or inputs.
- **Unusual shells and escapes:** Interactive pagers and editors (like `more` or `vim`) can spawn a full shell if you know the right escape commands (such as `:set shell=/bin/bash` and `:shell` in Vim).

### Git and shell escapes
- **Git fundamentals:** `git clone` pulls a repository locally, `git log` / `git show` inspect commit history for removed secrets, `git branch -a` lists hidden branches, and `git tag` lists tagged commits.
- **Pushing changes:** `git add`, `git commit`, and `git push` submit changes back to a remote repository (sometimes hitting pre-receive hooks that require specific files or messages).
- **Restricted shells:** When a shell restricts commands or uppercases your input, built-in variables like `$0` can spawn a standard shell without using letters.

