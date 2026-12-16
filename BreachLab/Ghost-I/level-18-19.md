# Wrong User — BreachLab Ghost Level 18 → 19
 
> **Platform:** BreachLab                                                               
> **Track:** Ghost                                                              
> **Level:** 18 → 19                                                                
> **Challenge Name:** Wrong User                                                        
> **Category:** File Permissions / SetUID Binaries                              
> **Points:** 57 pts + 8 First Blood Bonus                                      
> **Date Completed:** 2026-12-16                                                    
 
---
 
## Challenge Description
 
> Somewhere on this system, a program runs with another operative's privileges, not yours.                                                                       
> Find it, read its permission bits, and let it do the reading.                         
 
**Goal:** Retrieve the password for ghost19                                     
**Connect:** `ssh ghost19@204.168.229.209 -p 2222`                                  
 
**Topics to read before:** `find`, `chmod`                                      
 
---
 
## Walkthrough
 
The description describes the idea of the level in three steps:
 
- **"A program runs with another operative's privileges, not yours"** — on Linux, a program normally runs as the user who starts it. But a program can be set up to run as its **owner** instead, no matter who starts it. This is done with the **setuid bit** (set user ID).
- **"Find it, read its permission bits"** — we need to find programs with this bit set, then look at their permissions to see who owns them and who is allowed to run them.
- **"Let it do the reading"** — if the program runs as another user, it can read that user's files, even though we can't. We just have to run it.
 
### Step 1: Find programs with the setuid bit
 
```bash
find / -perm -4000 -type f 2>/dev/null
```
 
- `find /` — search the whole system, starting at the root directory
- `-perm -4000` — match files that have the setuid bit set. `4000` is the number for that bit, and the `-` in front means "at least these bits are set"
- `-type f` — only regular files, not folders
- `2>/dev/null` — throw away the error messages. Searching the whole system produces many `Permission denied` errors for folders we can't open, and this hides them so only the real results show
 
The result is a list of about eight files. Most of them are standard system programs, so the next step is to check them one at a time.
 
### Step 2: Check each file's permissions and owner
 
For each file in the list, we look at its permission bits and owner. The other files were all owned by `root`. These are standard system programs, and they are not what the description is about. It says the program runs with *another operative's* privileges, and `root` is not an operative. Only one file was owned by `ghost19`, so that is the one to look at:
 
```bash
ls -l /usr/local/bin/readback
```
 
One file stands out:
 
```
-rwsr-x--- 1 ghost19 ghost18 ... /usr/local/bin/readback
```
 
(The `...` stands for the size and date, which don't matter here.) Reading it from left to right:
 
- **`-`** — it is a regular file
- **`rws`** — the owner's permissions: read, write, and `s`. The `s` is where the owner's `x` (execute) would normally be. It means the file is executable **and** the setuid bit is set
- **`r-x`** — the group's permissions: read and execute, no write
- **`---`** — everyone else has no access
- **`ghost19`** — the owner of the file
- **`ghost18`** — the group that owns the file
 
So the program `/usr/local/bin/readback`:
 
- is owned by `ghost19` and has the setuid bit, so it **runs as `ghost19`**
- can be run by members of the group `ghost18`, which includes us
- cannot be run by anyone else
 
This is the program the description pointed to. It is the only one owned by `ghost19`, it runs as another user, and we are allowed to start it.
 
### Step 3: Run it
 
```bash
/usr/local/bin/readback
```
 
Because the program runs as `ghost19`, it can read `ghost19`'s password. It does the reading for us and prints the password for `ghost19`.
 
> **Optional shortcut:** checking each of the eight files one at a time works, but `find` can show the permissions and owners in the same step, using `-ls`:
> ```bash
> find / -perm -4000 -type f -ls 2>/dev/null
> ```
> It can also show only the files owned by the user we care about:
> ```bash
> find / -perm -4000 -user ghost19 -type f 2>/dev/null
> ```
> I did not use these in this level. I checked the files one by one, as described above.
 
---
 
## Flag / Answer
 
```
ghost19 credential: [stored locally]
```
 
---
 
## Concepts Used
 
| Concept | What It Is | Why It Mattered Here |
|---|---|---|
| Setuid bit | A permission that makes a program run as its **owner**, not as the user who starts it | The core idea. `readback` ran as `ghost19`, which let it read what we could not |
| Permission bits (`-rwsr-x---`) | The letters that show who can read, write, and execute a file | Told us the owner, the group, who could run the program, and that the setuid bit was set |
| The `s` in the owner's permissions | Shows the setuid bit, in the place of the owner's `x` | The sign that marked `readback` as the program to use |
| `find -perm -4000` | Finds files with the setuid bit set | Narrowed the whole system down to about eight files |
| `2>/dev/null` | Throws away error messages | Kept `Permission denied` noise out of the search results |
| `ls -l` | Lists a file with its permissions, owner, and group | Showed the permission bits and owner of each candidate |
| File owner and group | The user and group that a file belongs to | Showed that `ghost19` owned `readback` and that our group, `ghost18`, was allowed to run it |
| `chmod` | Changes a file's permissions. `chmod u+s file` sets the setuid bit | Listed as a topic. It is how a program like `readback` is set up. I did not need it to solve the level |
 
---
 
## What I Learned
 
- **A program's permissions can be higher than the user's.** The setuid bit lets a program run as its owner, so a normal user can do one specific job with someone else's access. This is how tools like `passwd` can change a protected file.
- **Reading the permission string is a skill.** The `s` in `-rwsr-x---` is easy to miss. Once I knew where to look, I could see in one line who owned the file, who could run it, and that it was setuid.
- **A search is useful only if the next step is clear.** `find` gave me about eight files. Checking the owner of each one removed the rest, because they were owned by `root`. Only `readback` was owned by `ghost19`, so the owner was the detail that separated it from the rest.
- **`2>/dev/null` makes a system-wide search readable.** Without it, the real results would be buried in `Permission denied` errors.
- **Setuid programs are a common weak point in real systems.** A program with this bit has to be written very carefully, because anything it can be made to do, it does with the owner's access. Here the program was made to print a secret, and that was the intended design. A badly written one could do much worse.
 
---
 
## Resources That Helped
 
- [`man find`](https://man7.org/linux/man-pages/man1/find.1.html)
- [`man chmod`](https://man7.org/linux/man-pages/man1/chmod.1.html)
- [`man credentials` (setuid and user IDs)](https://man7.org/linux/man-pages/man7/credentials.7.html)
 