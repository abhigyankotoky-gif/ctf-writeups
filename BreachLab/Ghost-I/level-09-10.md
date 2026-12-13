# Core Dump — BreachLab Ghost Level 9 → 10
 
> **Platform:** BreachLab                                                                     
> **Track:** Ghost                                                                      
> **Level:** 9 → 10                                                                         
> **Challenge Name:** Core Dump                                                             
> **Category:** Memory Forensics / Core Dump Analysis                                       
> **Points:** 30 pts + 3 First Blood Bonus                                      
> **Date Completed:** 2026-12-13                                                    
 
---
 
## Challenge Description
 
> An agent process crashed and left a core dump.                                            
> Secrets that were live in memory hit the disk verbatim.                                       
> Pull the token — don't read raw bytes.                                        
 
**Goal:** Retrieve the password for ghost10                                             
**Connect:** `ssh ghost10@204.168.229.209 -p 2222`                                   
 
**Topics to read before:** `strings`, `file`, `grep`
 
---
 
## Walkthrough
 
Same opening move as always — see what's actually here before assuming anything.
 
```bash
ls
```
 
```
ghost-agent.core
```
 
One file. A **core dump** is a snapshot of a program's memory, saved to disk when the program crashes. Anything the program was holding in memory at that moment, including secrets, can end up inside it. Let's check what kind of file this is:
 
```bash
file ghost-agent.core
```
 
```
ghost-agent.core: data
```
 
`file` could not identify a known format, so it reports generic `data`. That means there is no readable structure to open it with, and no point in treating it like a normal text file.
 
The description says *"don't read raw bytes"*, so printing the file with `cat` is the wrong move. It would dump binary characters into the terminal and bury anything useful. The tool for this is `strings`, which pulls out only the parts of a binary file that look like readable text, one line at a time.
 
The description also tells us what to look for: the **token**. So the plan is to run `strings` on the file and filter the output with `grep`:
 
```bash
strings ghost-agent.core | grep token
```
 
This returned nothing. The reason is that `grep` is **case-sensitive**: `token` in lowercase does not match `TOKEN` in uppercase. Environment variables and configuration keys are very often written in capitals, so the same search in uppercase is worth trying:
 
```bash
strings ghost-agent.core | grep TOKEN
```
 
This time there is a match: a line in the form `AGENT_TOKEN=<ghost10_password>`. That value is the password for ghost10.
 
A cleaner way to avoid guessing the case is the `-i` flag, which makes `grep` ignore case:
 
```bash
strings ghost-agent.core | grep -i token
```
 
It would have found the same line on the first try.
 
---
 
## Flag / Answer
 
```
ghost10 password: [stored locally]
```
 
---
 
## Concepts Used
 
| Concept | What It Is | Why It Mattered Here |
|---|---|---|
| Core dump | A snapshot of a program's memory, saved to disk when the program crashes | The whole challenge. The crash wrote the agent's live secrets to a file that anyone with access could read |
| `ls` | Lists files in the current directory | Showed the single file, `ghost-agent.core` |
| `file` | Identifies a file's type by looking at its contents | Reported `data`, which told us the file was not plain text and had to be handled with a tool made for binary files |
| `strings` | Extracts readable text from a binary file | Turned unreadable memory into lines that could be searched |
| `grep` | Filters lines that match a pattern | Cut thousands of lines down to the one that held the token |
| Case sensitivity | `grep` treats `token` and `TOKEN` as different words by default | Explains why the first search found nothing and the second one worked |
| `grep -i` | Makes `grep` ignore upper and lower case | The faster way to search when you don't know how the name is written |
 
---
 
## What I Learned
 
- **Secrets that live in memory do not stay in memory once a program crashes.** The agent held its token in memory while it ran, and the crash wrote that memory to disk exactly as it was, with no protection. The same token KAEL kept off normal files ended up in a plain file anyway.
- **This is the same pattern as the earlier levels.** Hiding a secret in one place does not help if the system copies it to another.
- **Raw binary data is only unreadable until you use the right tool.** `strings` turned an unreadable file into searchable text in one command.
- **My first search failed only because of case.** The word `token` was right, but `grep` is case-sensitive and the variable name was written in capitals. When a search finds nothing, check the spelling and the case first, and `grep -i` solves that straight away.
- **The description said exactly what to do.** It said to find the token and not to read raw bytes. Reading it carefully told me which tools to use before I opened the file.
 
---
 
## Resources That Helped
 
- [`man strings`](https://man7.org/linux/man-pages/man1/strings.1.html)
- [`man file`](https://man7.org/linux/man-pages/man1/file.1.html)
- [`man grep`](https://man7.org/linux/man-pages/man1/grep.1.html)
- [`man core` (core dump files)](https://man7.org/linux/man-pages/man5/core.5.html)
 