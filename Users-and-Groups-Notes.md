# Linux Users and Groups

**Dates:** 26 to 27 December 2026
**Environment:** Kali Linux (own machine/VM), logged in as `kali`
**Why it matters for VAPT:** group membership decides what an account can do. Being in the `sudo` group means admin power, and wrongly configured users and groups are a common weakness. A tester must know what a normal setup looks like first.

---

## Key ideas

- A **user** is one account on the system. It can be a person or a program (for example `www-data` or `sshd`).
- A **group** is a collection of users, so the same access can be given to many accounts at once. A group can have many members, one member, or none.
- Users are listed in `/etc/passwd`. Groups are listed in `/etc/group`.

---

## Commands practised

### 1. Looking at users and groups

```bash
id                   # my uid, gid and groups
id alice             # the same for another user
groups alice         # the groups a user belongs to
tail -3 /etc/group   # last 3 lines of the groups file
grep alice /etc/passwd
grep team1 /etc/group
getent group team1   # like grep, but also asks other sources (for example company login servers)
```

Example from my machine:

```
$ id alice
uid=1003(alice) gid=1003(alice) groups=1003(alice),100(users),1005(team1)
```

### 2. Creating users: `adduser` vs `useradd`

```bash
sudo adduser alice    # friendly: creates home folder, asks for a password, sets bash
sudo useradd nova     # low-level: creates only the bare account
```

| | `adduser` | `useradd` |
|---|---|---|
| Home folder | Created | Not created by default |
| Password | Asks for one | None set |
| Shell | `/bin/bash` | `/bin/sh` |
| Easier for beginners | Yes | No |

Both need `sudo`. I checked the difference with `ls /home` and by comparing the users' lines in `/etc/passwd`.

### 3. Creating a group and managing members

```bash
sudo groupadd team1               # create a group
sudo usermod -aG team1 nova       # add nova to team1 (keeps her other groups)
sudo gpasswd -d nova team1        # remove nova from team1 only
```

### 4. `usermod -aG` vs `usermod -G`

| Command | Result |
|---|---|
| `usermod -aG team1 nova` | **Adds** `team1` and keeps her other groups |
| `usermod -G team1 nova` | **Replaces** her whole group list with only `team1` |

`a` stands for append. Forgetting `-a` could remove someone from `sudo` and take away their admin access.

---

## Mistakes I made and how I fixed them

| Mistake | What happened | Fix |
|---|---|---|
| Wrong file path with `tail` | `tail -5 /kali/student.txt` gave `No such file or directory` | A path starting with `/` begins at the top of the system. My home folder is `/home/kali`, so the path should be `/home/kali/student.txt` or just `student.txt` from my home folder |
| `useradd alice` | `user 'alice' already exists` | Not a mistake. The user was already created earlier with `adduser`. I checked with `id alice` |
| Used `userdel bob` to remove bob from a group | It deleted the **whole account**, not only the group membership | `sudo gpasswd -d bob team1` removes someone from one group. `userdel` deletes the account |
| Test showed no difference with `-aG` and `-G` | `nova` was only in `team1`, so replacing the list with `team1` looked the same | Add a second group first (for example `users`), then compare the two outputs |

---

## Key lessons

1. **Group membership is access.** `-a` in `usermod -aG` is essential.
2. **`userdel` and `gpasswd -d` do very different things.** Deleting an account when I only meant to change access is a costly mistake.
3. **Check the evidence.** `id`, `groups` and `grep ... /etc/group` show exactly what happened.
4. **A path starting with `/` starts at the top of the system.**

---

## Safety rules I followed

- Use throwaway users for practice, and delete them afterwards.
- Never test `usermod -G` (without `-a`) on my own admin account.
- Read the user name carefully before using `userdel`.
- Only practise on my own machine or authorised labs.
