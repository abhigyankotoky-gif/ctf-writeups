# Ghost in the Machine — BreachLab Ghost Level 6 → 7
 
> **Platform:** BreachLab                                                       
> **Track:** Ghost                                                  
> **Level:** 6 → 7                                                      
> **Challenge Name:** Ghost in the Machine                                      
> **Category:** Environment Enumeration / Encoded Secrets               
> **Points:** 22 pts + 3 First Blood Bonus                                      
> **Date Completed:** 2026-12-10                                        
 
---
 
## Challenge Description
 
> After the breach, KAEL stopped writing secrets to disk.               
> He told himself the shell would forget them. It doesn't.          
 
**Goal:** Retrieve the password for ghost7
**Connect:** `ssh ghost6@204.168.229.209 -p 2222`
 
**Topics to read before:** `env`, `base64`, `config`
 
---
 
## Walkthrough
 
Same opening move as always — see what's actually here before assuming anything.
 
```bash
ls
```
 
```
(no output)
```
 
Nothing. The directory is empty. That fits the story: after the breach, KAEL stopped storing credentials in files, so there is nothing on disk to find.
 
If the secret isn't on disk, it has to be somewhere else. The challenge description gives the hint: *"He told himself the shell would forget them. It doesn't."* The shell is remembering something. The most obvious place a shell keeps data is its **environment variables**.
 
Let's list them:
 
```bash
env
```
 
This prints every environment variable set in the current session. Most of it is normal system noise (`PATH`, `HOME`, `USER`, `SHELL`, and so on). But a few values look out of place: long strings of random-looking letters and numbers, often ending in `=` or `==`. That padding is the classic sign of **base64 encoding**.
 
Several values looked base64-encoded. I started with `API_DIGEST` for a simple reason: it was the first encoded value on the list. There was no deeper logic behind the choice, I just worked from the top down. Let's decode it:
 
```bash
echo ${API_DIGEST} | base64 -d
```
 
The decoded output is the password for ghost7. No further steps needed.
 
Once I had the password, I stopped. I did not decode the other encoded values, since the goal was already met and checking them would not have changed the result. I don't know what they contain, so I can't say whether they were decoys or something else.
 
---
 
## Flag / Answer
 
```
ghost7 password: [stored locally]
```
 
---
 
## Concepts Used
 
| Concept | What It Is | Why It Mattered Here |
|---|---|---|
| `ls` | Lists files in the current directory | Came back empty, which told us the secret was not stored on disk and pushed us to look elsewhere |
| Environment variables | Named values the shell keeps in memory for the current session (and passes to programs it starts) | KAEL moved the secret out of files and into the shell's environment, so it was never "gone", just stored somewhere else |
| `env` | Prints all environment variables of the current session | The tool that exposed the full list, including the encoded values |
| `base64` / `base64 -d` | A way of writing data as plain text characters; `-d` reverses it | Hid the password from a quick glance, but gave no real protection. One decode command revealed it |
| Variable expansion (`${API_DIGEST}`) | Tells the shell to replace the variable name with its stored value | Let us pass the value straight into `base64 -d` through a pipe, without copying and pasting it |
| Config-style variable names | Names like `API_DIGEST` look like normal application settings | Helped the secret blend in with ordinary configuration, so it was easy to ignore |
 
---
 
## What I Learned
 
- **Moving a secret off the disk does not hide it.** KAEL's mistake was thinking that "no file" means "no trace". Environment variables live in memory, and anyone who gets a shell as that user can read them with one command.
- **Base64 is encoding, not encryption.** It has no key and no password. Anyone can reverse it instantly. It only changes how the data looks, it does not protect it. Seeing a base64 string should never feel like a locked door.
- **When the obvious place is empty, check the next place.** The empty `ls` was not a dead end, it was information. It confirmed the secret was somewhere else, and the challenge text pointed straight to the shell.
- **Read the challenge text carefully.** The line *"the shell would forget them. It doesn't."* was basically the solution written as a story. The same was true in the previous level: the description and README usually contain the direction.
- **A real-world note:** secrets in environment variables are a common habit (API keys, tokens, database passwords), and they can leak through process listings, crash logs, shell history, and debugging output. Real secret managers exist for this reason.
 
---
 
## Resources That Helped
 
- [`man env`](https://man7.org/linux/man-pages/man1/env.1.html)
- [`man base64`](https://man7.org/linux/man-pages/man1/base64.1.html)
- [`man environ` (environment variables)](https://man7.org/linux/man-pages/man7/environ.7.html)