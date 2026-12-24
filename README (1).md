# Kali Linux Practice Notes

Notes from the Kali Linux tasks I have performed while learning VAPT (Vulnerability Assessment and Penetration Testing), including the mistakes I made and how I fixed them.

> All practice is done on my own machine or in labs I am authorised to use.

---

## Tasks performed

### 1. Terminal basics: finding my way around

```bash
whoami      # shows the current user: kali
pwd         # shows the current folder: /home/kali
ls          # lists files and folders
cd practice # moves into a folder
cd ..       # moves up one level
cd ~        # jumps to the home folder
```

### 2. Creating and reading files

```bash
mkdir practice
cd practice
touch hello.txt
echo "I am learning Kali Linux" > hello.txt
cat hello.txt
```

### 3. Overwrite (`>`) vs append (`>>`)

```bash
echo "Line 1" > test.txt     # creates the file with Line 1
echo "Line 2" >> test.txt    # adds Line 2, keeps Line 1
echo "Line 3" > test.txt     # overwrites everything: only Line 3 remains
```

`>` destroys the old content. `>>` adds to the end.

### 4. Copy, move and delete

```bash
cp test.txt copy.txt       # both files exist
mv copy.txt renamed.txt    # copy.txt is gone, renamed.txt exists
rm renamed.txt             # deleted permanently, no recycle bin
```

### 5. Working with folders and paths

```bash
mkdir reports
touch note1.txt
echo "my first note" > note1.txt
cat reports/note1.txt                 # path from my current folder
cat /home/kali/reports/note1.txt      # full path, works from anywhere
```

| Where the file is | What to type |
|---|---|
| In my current folder | `cat notes.txt` |
| In a folder inside my current folder | `cat reports/note1.txt` |
| Anywhere else | `cat /home/kali/reports/note1.txt` |

### 6. Reading and searching files

```bash
head -5 file.txt        # first 5 lines
tail -5 file.txt        # last 5 lines
less file.txt           # read page by page (q to quit, /word to search)
grep "word" file.txt    # show lines containing the word
grep -i "word" file.txt # ignore upper/lower case
grep -c "word" file.txt # count matching lines
```

`grep` printing nothing with no error means it searched and found no match. It is not a failure.

### 7. Chaining commands

| Symbol | Meaning |
|---|---|
| `&&` | Run the next command only if the previous one succeeded (safer) |
| `;` | Run the next command no matter what |

---

## Mistakes I made and how I fixed them

| Error or problem | Cause | Fix |
|---|---|---|
| `No such file or directory` | I was in the wrong folder; a new terminal starts in `/home/kali` | Check `pwd` and `ls`, then `cd` to the right folder or use the path |
| `mv: cannot move ... Not a directory` | I was already inside `reports`, so there was no `reports` folder to move into | Read the prompt before using `mv` |
| `cd..: command not found` | Missing space | `cd ..` |
| `cat: reports: Is a directory` | `cat` reads files, not folders | `cat reports/note1.txt` |
| `cat` and `head` printed nothing | The file was empty (created with `touch`) | Check with `ls -l` (size `0`) and add text with `echo ... >>` |
| `grep: note1.txt: No such file or directory` | The file was in `reports`, not in my current folder | `grep "word" reports/note1.txt` |
| Used `cd` to go up one folder | `cd` alone goes home | `cd ..` goes up one level |

---

## Safety rules I follow

- Work as a normal user and use `sudo` only when needed.
- Run `ls` and read the name carefully before `rm`.
- Do not use `rm -rf` until I fully understand it.
- Use `>>` to add to files and `>` only when I really mean to overwrite.
- Only practise on my own machine or authorised labs.
