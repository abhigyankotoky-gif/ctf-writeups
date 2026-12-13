# Something's Running — BreachLab Ghost Level 8 → 9
 
> **Platform:** BreachLab                                                       
> **Track:** Ghost                                                              
> **Level:** 8 → 9                                                              
> **Challenge Name:** Something's Running                                                           
> **Category:** Process Enumeration / Linux Internals                                   
> **Points:** 26 pts + 3 First Blood Bonus                                      
> **Date Completed:** 2026-12-13                                                
 
---
 
## Challenge Description
 
> He cleaned the files. Wiped the logs.                                                     
> Removed every argument from his processes.                                                    
> But /proc remembers what the shell forgets.                                                       
 
**Goal:** Retrieve the password for ghost9                                      
**Connect:** `ssh ghost8@204.168.229.209 -p 2222`
 
**Topics to read before:** `ps`, `/proc`
 
---
 
## Walkthrough
 
This time the description tells us where the secret is *not*: not in files, not in logs, and not in the command-line arguments of running programs. What is left is something that is still running. So the first job is to see which processes exist.
 
```bash
ps -u ghost8
```
 
`ps` lists running processes, and `-u ghost8` limits the list to processes owned by our user. (A common alternative is `ps aux | grep ghost8`, but that also prints the `grep` command itself as an extra line. `ps -u` avoids that.)
 
The result is a short list of processes owned by `ghost8`. The machine also runs processes owned by `root`, but those are not useful to us. We are a normal user, and the system will not let us read another user's private process data, especially root's. The processes owned by `ghost8` are the ones we can actually inspect.
 
Normally, a quick way to leak a secret is through a process's command-line arguments, and `ps` shows those. The description says KAEL removed them, so `ps` alone will not show a credential. We need another place to look.
 
That place is `/proc`. Reading the documentation for it explains the idea: `/proc` is a virtual directory that the kernel fills in with live information about every running process. Each process gets its own folder named after its process ID (PID), and one file inside it, `environ`, holds the **environment variables** the process was started with.
 
So for any process we own, we can read its environment with:
 
```bash
tr '\0' '\n' < /proc/[PID]/environ
```
 
Replace `[PID]` with the real process ID from the `ps` output.
 
The `tr` part matters. The variables inside `environ` are separated by invisible null characters, not new lines, so plain `cat` can print everything joined together on one line. `tr '\0' '\n'` swaps each null character for a new line, so every variable appears on its own line and is easy to read.
 
- **First `ghost8` process:** nothing that looks like a credential.
- **Second `ghost8` process:** the `ANALYST_KEY` variable contains the password for ghost9.
 
---
 
## Flag / Answer
 
```
ghost9 password: [stored locally]
```
 
---
 
## Concepts Used
 
| Concept | What It Is | Why It Mattered Here |
|---|---|---|
| `ps -u` | Lists running processes owned by a given user, with their PIDs | Gave us the PIDs of the processes we were allowed to look at, without extra noise |
| Process ID (PID) | A unique number the system gives to each running process | The number needed to find the right folder inside `/proc` |
| `/proc` | A virtual directory where the kernel exposes live information about running processes | The place where the secret was still visible, even after KAEL removed it from arguments, files, and logs |
| `/proc/[PID]/environ` | A file listing the environment variables a process was started with | Held `ANALYST_KEY`, which contained the password |
| `tr` | Replaces one character with another | Turned the invisible null separators in `environ` into new lines so the variables could be read |
| File permissions on `/proc` | A process's private data is readable only by its owner (and root) | Explains why we could read our own processes and not root's |
 
---
 
## What I Learned
 
- **Hiding a secret from one place does not remove it from all places.** KAEL cleaned the files, wiped the logs, and removed the process arguments, but he left the secret in the process's environment. A secret has to be protected everywhere it can be read, not just in the obvious spots.
- **`/proc` is a live record, not a stored file.** The kernel builds it as it is read, so there is nothing to "clean up" afterwards. As long as the process runs, its environment can be read by anyone with the right permission.
- **Process arguments and process environment are two separate places.** `ps` shows arguments. The environment needs `/proc`. This is the same idea as level 6→7, where the secret was in the shell's environment instead of in a file. Environment variables keep coming up as a hiding place, and now I check them in more than one way.
- **Permissions decided where I could look.** I only got results from processes owned by my own user. That is the correct behavior, and it also means that if an attacker gets access as a user, every secret that user's processes hold is exposed.
- **Readable output matters.** Raw `environ` data is hard to read because of the null separators. Using `tr` to fix the format is a small step, but it makes the secret much easier to spot.
 
---
 
## Resources That Helped
 
- [`man ps`](https://man7.org/linux/man-pages/man1/ps.1.html)
- [`man proc`](https://man7.org/linux/man-pages/man5/proc.5.html)
- [`man tr`](https://man7.org/linux/man-pages/man1/tr.1.html)
- [`man environ` (environment variables)](https://man7.org/linux/man-pages/man7/environ.7.html)
 