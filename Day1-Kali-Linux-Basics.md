# Day 1: Kali Linux Terminal Basics

**Date:** 14 December 2026
**Goal:** Learn the basic Linux commands needed for SOC Analyst work (navigating the file system, creating files, and handling them safely).
**Environment:** Kali Linux (own machine/VM), logged in as the normal user `kali` (not root).

---

## Why this matters for a SOC Analyst

Most servers an analyst investigates run Linux with no graphical interface. Finding your way around the terminal, reading files and handling them safely is the foundation for reading logs and investigating alerts.

---

## Commands practised

### 1. Finding my way around

| Command | What it does | Result on my machine |
|---|---|---|
| `whoami` | Shows the current user | `kali` |
| `pwd` | Prints the current folder (print working directory) | `/home/kali` |
| `ls` | Lists files and folders in the current location | Empty at first |
| `cd <folder>` | Moves into a folder | `cd practice` |
| `cd ..` | Moves up one level (parent folder) | `/home/kali/practice` to `/home/kali` |
| `cd ~` | Jumps straight to the home folder | `/home/kali` |

### 2. Creating and reading files

```bash
mkdir practice          # create a folder
cd practice
touch hello.txt         # create an empty file
echo "I am learning SOC" > hello.txt
cat hello.txt           # prints: I am learning SOC
```

### 3. Overwrite (`>`) vs append (`>>`)

```bash
echo "Line 1" > test.txt     # creates the file with Line 1
echo "Line 2" >> test.txt    # adds Line 2, keeps Line 1
cat test.txt                 # Line 1 / Line 2

echo "Line 3" > test.txt     # overwrites everything
cat test.txt                 # Line 3 only
```

| Symbol | Behaviour |
|---|---|
| `>` | **Overwrites** the file (old content is lost) |
| `>>` | **Appends** to the end (old content is kept) |

**SOC relevance:** log and evidence files must never be changed by accident. Using `>` on one could destroy evidence, so notes are added with `>>`.

### 4. Copy, move and delete

```bash
cp test.txt copy.txt       # copy: original stays, now 2 files
mv copy.txt renamed.txt    # move/rename: copy.txt no longer exists
rm renamed.txt             # delete permanently (no recycle bin)
```

| Command | Original file after running |
|---|---|
| `cp` | Still exists (two files) |
| `mv` | Old name is gone (one file, new name or location) |

---

## Mistakes I made and how I fixed them

### Mistake 1: "No such file or directory" when reading a file
- **What happened:** I got a `No such file or directory` error while appending to and reading `hello.txt`.
- **What I learned:** the shell can only find a file in the folder I am currently in. A **new terminal always starts in `/home/kali`**, not in `practice`, so files inside `practice` are not visible until I `cd practice`.
- **Fix:** run `pwd` and `ls` to check where I am and what is there, then `cd` into the correct folder and run the command again. Re-running the `>`/`>>` test with `test.txt` inside `/home/kali/practice` worked correctly.
- **Lesson:** when a command says a file is missing, run `pwd` and `ls` first, and read the error message, because it names what could not be found.

### Mistake 2: Wrong command for "move up one folder"
- **What I said:** `cd`
- **Correct:** `cd ..` (the two dots mean the parent folder). `cd` alone with no target takes you home.

### Mistake 3: Confusing `pwd` with the home folder path
- **What I said:** the home folder path is `pwd`
- **Correct:** `pwd` is the command that *shows* the path. My home folder path is `/home/kali`.

### Mistake 4: Small naming and path details
- Paths start with `/`: it is `/home/kali`, not `home/kali`. The first `/` is the root of the file system.
- File names must be exact. `renamed.txt` is not `rename.txt`, because Linux is case sensitive and spelling sensitive.
- `ls` lists files **and** folders, not only folders.

---

## Safety rules I am following

- Work as a normal user, and use `sudo` only when needed.
- Run `ls` and read the file name carefully before using `rm`.
- Do not use `rm -rf` until I fully understand it.
- Use `>>` to add to files, and `>` only when I really want to overwrite.
- Only practise on my own machine or a lab I am authorised to use.

---

## Quick self-test

1. Which command creates an empty file? `touch`
2. Which command moves up one folder? `cd ..`
3. What is the home folder path? `/home/kali`
4. What is the difference between `>` and `>>`? Overwrite vs append.
5. What is the difference between `cp` and `mv`? Copy keeps the original; move/rename does not.

---

## Next steps

- [ ] Mini challenge: create a `reports` folder, create `alert1.txt` containing `Suspicious login detected`, move it into `reports`, and read it from inside the folder
- [ ] Read real log files with `cat`, `head`, `tail` and `grep`
- [ ] Linux users and file permissions
- [ ] Linux networking commands (`ping`, `ss`) on my own machine
