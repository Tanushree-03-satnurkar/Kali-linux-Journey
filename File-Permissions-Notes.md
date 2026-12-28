# Linux File Permissions

**Environment:** Kali Linux (own machine/VM), logged in as `kali`
**Why it matters for VAPT:** files that anyone can change, or scripts with the wrong permissions, are a classic weakness. A tester must read permissions quickly and know what a safe setup looks like.

---

## Key ideas

Every file and folder has rules for three kinds of people and three kinds of actions.

| People | Meaning |
|---|---|
| Owner (u) | The user who owns the file |
| Group (g) | Users in the file's group |
| Others (o) | Everyone else |

| Action | Letter | Number |
|---|---|---|
| Read | `r` | 4 |
| Write | `w` | 2 |
| Execute (run a file, or enter a folder) | `x` | 1 |

### Reading the permission string

```
-rw-r--r-- 1 kali kali 11 secret.txt
```

- The first character is the type: `-` is a file, `d` is a folder.
- The next nine characters are three groups of three: owner, group, others.

### The 3-line method for numbers

Write owner, group and others separately, add 4, 2 and 1 for each, then join **three digits**.

| Permission | Owner | Group | Others | Number |
|---|---|---|---|---|
| `rwxr-x---` | `rwx` = 7 | `r-x` = 5 | `---` = 0 | **750** |
| `rw-r-----` | `rw-` = 6 | `r--` = 4 | `---` = 0 | **640** |
| `rwxr-xr-x` | `rwx` = 7 | `r-x` = 5 | `r-x` = 5 | **755** |
| `rwx------` | `rwx` = 7 | `---` = 0 | `---` = 0 | **700** |
| `rw-r--r--` | `rw-` = 6 | `r--` = 4 | `r--` = 4 | **644** |

A missing digit changes the meaning completely, so `64` is not the same as `640`.

---

## Commands practised

### Changing permissions with numbers

```bash
chmod 600 secret.txt    # owner read/write only
chmod 644 secret.txt    # owner read/write, others read
chmod 400 secret.txt    # read only, even for the owner
echo "more" >> secret.txt   # Permission denied
```

### Changing permissions with letters

```bash
chmod o-r secret.txt        # remove read from others
chmod g+w secret.txt        # add write for the group
chmod u=rwx,g=r,o= file     # set exact permissions
```

`+` adds, `-` removes and `=` sets exactly.

### Making a script run

```bash
echo 'echo Hello from my script' > hello.sh
./hello.sh              # zsh: permission denied
ls -l hello.sh          # -rw-r--r--  (no x anywhere)
chmod +x hello.sh
./hello.sh              # Hello from my script
```

A new file has no `x` permission, so Linux refuses to run it as a program. `./` means "the file in the current folder".

| What I typed | Error | Meaning |
|---|---|---|
| `./hello.sh` (before `chmod +x`) | `Permission denied` | The file exists but has no `x` permission |
| `hello.sh` | `command not found` | Linux does not look in the current folder unless I use `./` |

### Folders

For a folder, `x` means "allowed to go into it". With `000` I cannot even list it. A private folder is usually `700`.

---

## Practice task: a private diary folder

Goal:
- `notes.txt`: owner read/write, group read, others nothing (`640`)
- `backup.sh`: owner read/write/run, group read/run, others nothing (`750`)
- `diary` folder: only the owner can enter and change it (`700`)

```bash
mkdir diary
echo "my private notes" > notes.txt
echo 'echo backup done' > backup.sh
mv notes.txt backup.sh diary/
chmod 700 diary
chmod 640 diary/notes.txt
chmod 750 diary/backup.sh
ls -ld diary          # drwx------
ls -l diary           # -rwxr-x---  backup.sh / -rw-r-----  notes.txt
./diary/backup.sh     # backup done
```

---

## Mistakes I made and how I fixed them

| Mistake | What happened | Fix |
|---|---|---|
| `rwxr-x---` as `450` | The first digit 4 means read only, but the owner has `rwx` | Split into owner, group and others: `7`, `5`, `0` = `750` |
| "Owner read/write, others read" as `604` | The group got nothing (middle `0`) | The group needs read too: `644` |
| `rw-r-----` as `64` | I left out the last digit | Always three digits: `640` |
| `./hello.sh` gave `Permission denied` | No `x` permission on a new file | `chmod +x hello.sh` |
| Created the files next to `diary` instead of inside it | `ls -l diary` showed `total 0`, and `cd ~/diary` failed | Move them in with `mv notes.txt backup.sh diary/` |
| Ran `./diary/backup` | `no such file or directory`: I left off `.sh` | Check the exact file name |
| Changed the script to `701` to fix a typo | `701` gives the group nothing and others execute: the opposite of what I wanted | Read the error first. The correct setting is `chmod 750` |

---

## Key lessons

1. **Use the 3-line method** and always write **three digits**.
2. **Read the error message before changing anything.** `no such file or directory` is a name problem, and `permission denied` is a permissions problem.
3. **`chmod 777` is a bad habit.** It lets everyone read, change and run the file.
4. **Check the evidence** with `ls -l` (a file) and `ls -ld` (a folder itself).
5. **Security works in layers.** A private folder helps, but each file inside should also have correct permissions.

---

## Safety rules I follow

- Never use `chmod 777`.
- Give only the permissions that are needed.
- Read the error before changing permissions.
- Only practise on my own machine or authorised labs.
