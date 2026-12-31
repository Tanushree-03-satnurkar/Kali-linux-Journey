# Linux Processes and File Ownership

**Environment:** Kali Linux (own machine/VM), logged in as `kali`
**Why it matters for VAPT:** processes show what is running on a system and who runs it, and file ownership decides which permission rules apply to whom. A tester checks both to understand how a system is set up and where it is weak.

---

# Part 1: File ownership

## Key ideas

- Every file has **one owner** and **one group**.
- In `ls -l`, the first name is the owner and the second is the group:

```
-rw-rw-r-- 1 kali kali 0 owned.txt
              |    |
              |    group
              owner
```

- Linux decides which permissions apply to me in this order, and stops at the first match:
  1. Am I the **owner**? Then the owner permissions apply.
  2. Am I in the file's **group**? Then the group permissions apply.
  3. Otherwise I am **others**.

## Commands practised

```bash
touch owned.txt
ls -l owned.txt            # -rw-rw-r-- 1 kali kali
id alice                   # check that the user exists
sudo chown alice owned.txt # change the owner (needs sudo)
ls -l owned.txt            # -rw-rw-r-- 1 alice kali
echo "test" >> owned.txt   # worked
```

| Command | What it does |
|---|---|
| `sudo chown alice file` | Change the owner |
| `sudo chgrp users file` | Change the group |
| `sudo chown alice:alice file` | Change owner and group together (no spaces around `:`) |

## What I learned

I expected `Permission denied` after changing the owner to `alice`, but the write **worked**. The reason: I was no longer the owner, but I was in the file's group (`kali`), and the group had `rw-`, so the group rule applied. Changing only the owner did not remove my access.

To lock myself out, the group must change too, so that I fall under "others", which only has read.

---

# Part 2: Processes

## Key ideas

- A **process** is a program that is running.
- A **PID** is the number that identifies a process.
- `sleep` does nothing but wait. I used it as a **safe, harmless practice process** that stays running long enough to find and stop.
- `&` at the end of a command runs it in the **background**, so the terminal stays free.

## Commands practised

```bash
sleep 600 &            # start a background process that waits 10 minutes
jobs                   # list my background jobs
jobs -l                # same, but shows the PID
pgrep sleep            # print the PID of a process by name
ps aux | grep "sleep 600"   # search all processes
kill 6414              # stop the process with that PID (use the real number)
kill %1                # stop job number 1
```

| Command | What it does |
|---|---|
| `ps` | Shows my processes |
| `ps aux` | Shows every process on the system, with the user who runs it |
| `jobs -l` | Shows my background jobs and their PIDs |
| `pgrep name` | Prints the PID of matching processes |
| `kill PID` | Asks the process to stop politely |
| `kill -9 PID` | Forces it to stop (only if the polite version fails) |

**The full cycle:** `sleep` creates a process, `ps` or `jobs -l` finds it, `kill` stops it, and `jobs` confirms it is gone.

## Why a tester cares about processes

A process running as `root` has full power. If it has a weakness or is badly set up, taking it over means taking over the whole system. Good setups follow **least privilege**: every program gets only the power it needs.

---

## Mistakes I made and how I fixed them

| Mistake | What happened | Fix |
|---|---|---|
| `kill PID` and `kill pid` | `kill: illegal pid`. I typed the placeholder word instead of a number | Find the real number first with `jobs -l` or `pgrep`, then `kill 6414` |
| `kill 6414` failed | `no such process`. The `sleep 300` had already finished by itself after 5 minutes | Use a longer sleep (`sleep 600 &`) and kill it sooner |
| `ps aux \| grep "sleep 300"` showed two lines | The second line was the `grep` command matching itself | Ignore it, or use `pgrep sleep` |
| Expected `Permission denied` after `chown alice` | The write worked because I was still in the file's group | Change the group too, so I fall under "others" |
| Thought `sleep` checks how the system works | `sleep` only waits. The commands that look at the system are `ps`, `top` and `jobs` | `sleep` creates, `ps` finds, `kill` stops |
| Ran `chmod`/`ls` from the wrong folder (`~` instead of `~/practice`) | `No such file or directory` | Read the prompt first. The part in brackets is my current folder |

---

## Key lessons

1. **Read the error before acting.** `illegal pid` means I typed a placeholder, `no such process` means it already ended, and `no such file or directory` is a wrong name or folder.
2. **Replace placeholders with real values.** `PID`, `filename` and `username` are not literal words.
3. **Ownership and permissions work together.** Linux checks owner, then group, then others.
4. **Root processes matter.** They have full power, so they matter most to a tester.
5. **Practise only on my own processes.** Never kill a process I don't recognise.

---

## Safety rules I follow

- Only kill processes I started myself.
- Use `kill -9` only when a polite `kill` fails.
- Change owners only on my own practice files.
- Only practise on my own machine or authorised labs.
