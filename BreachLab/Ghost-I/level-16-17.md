# Config Drift — BreachLab Ghost Level 16 → 17
 
> **Platform:** BreachLab                                                       
> **Track:** Ghost                                                                      
> **Level:** 16 → 17                                                            
> **Challenge Name:** Config Drift                                              
> **Category:** File Comparison / Configuration Auditing                            
> **Points:** 51 pts + 8 First Blood Bonus                                          
> **Date Completed:** 2026-12-15                                                
 
---
 
## Challenge Description
 
> Two daily snapshots of a host's authorized creds.                             
> One line changed overnight — a planted backdoor.                                  
> Find the drift. Don't read by eye.                                                
 
**Goal:** Retrieve the password for ghost17                                         
**Connect:** `ssh ghost17@204.168.229.209 -p 2222`                                  
 
**Topics to read before:** `diff`, `comm`                                       
 
---
 
## Walkthrough
 
The description tells us what the task is and what not to do:
 
- **"Two daily snapshots"** — we have the same list of authorized credentials saved on two different days.
- **"One line changed overnight"** — everything is the same except one line. That line is the planted backdoor.
- **"Find the drift"** — "drift" means a configuration that has changed from its expected state. We are looking for exactly where it changed.
- **"Don't read by eye"** — comparing two long files by reading them is slow, and easy to get wrong, because one changed character can be missed. We should use a tool that compares them for us.
 
Same opening move as always , see what's actually here.
 
```bash
ls
```
 
```
audit-mon.txt   audit-tue.txt
```
 
Two files, one for Monday and one for Tuesday. The command made for comparing two files is `diff`. It reads both files and prints only the lines that are different:
 
```bash
diff audit-mon.txt audit-tue.txt
```
 
The order matters. The first file is the **older** snapshot, and the second is the **newer** one, so the output reads as "what changed from Monday to Tuesday".
 
```
42c42
< svc_0042:ede8866d29e6eec0fb98
---
> svc_0042:[REDACTED]
```
 
`diff` printed exactly one change, so there was nothing to sort through. Line 42 is different between the two files. The entry for the service account `svc_0042` changed overnight: it had one value on Monday and a different one on Tuesday. The new Tuesday value is the planted entry, and it holds the credential for `ghost17`.
 
### Reading `diff` output
 
The output of `diff` follows a set pattern. Here it is again, with what each part means:
 
- **`42c42`** — the header. It reads "line 42 in the first file was **c**hanged into line 42 in the second file"
- **`< svc_0042:ede8866d29e6eec0fb98`** — the `<` means this line comes from the **first** file (Monday). This is what the line said before
- **`---`** — a separator between the old version and the new one
- **`> svc_0042:[REDACTED]`** — the `>` means this line comes from the **second** file (Tuesday). This is what the line says now, and it is the planted entry
 
The order of the files matters. Putting the older file first makes the output read as "what changed from Monday to Tuesday". If the files were swapped, the `<` and `>` lines would swap too, and the meaning would flip.
 
### Another way: `comm`
 
The challenge lists `comm` as a topic too. It compares two files line by line and can show only the lines that appear in one file and not the other:
 
```bash
comm -13 audit-mon.txt audit-tue.txt
```
 
- `-1` — hide lines that appear only in the first file
- `-3` — hide lines that appear in both files
- What is left is the lines that appear **only in the second file**, which is the new line from Tuesday
 
One warning: `comm` only works correctly on **sorted** files. If the files are not sorted, the result can be wrong or incomplete. `diff` has no such limit, which is why it was the simpler choice here. I only used `diff` in this level.
 
---
 
## Flag / Answer
 
```
ghost17 credential: [stored locally]
```
 
---
 
## Concepts Used
 
| Concept | What It Is | Why It Mattered Here |
|---|---|---|
| Configuration drift | When a system's settings change from their expected state, often without anyone noticing | The core idea. One line changed overnight, and that change was the backdoor |
| Snapshot | A saved copy of something at one point in time | The two audit files let us compare Monday to Tuesday |
| `diff` | Compares two files and prints only the lines that differ | The tool that found the changed line, without reading either file by eye |
| `diff` output (`<`, `>`, `3c3`) | `<` is from the first file, `>` is from the second, and the header gives the line numbers | Told us which line was old and which was new |
| `comm` | Compares two **sorted** files and can show lines unique to one of them | An alternative to `diff` that was listed as a topic. I did not use it here |
| Backdoor | A hidden way to get access to a system | The planted line was an entry that gave access to the host. Finding it was the goal |
 
---
 
## What I Learned
 
- **Use a tool to compare, not your eyes.** The description said not to read by eye, and it was right. `diff` found the one changed line, line 42, in a single command. Finding it by reading would have meant checking every line of both files, and a single changed value is easy to miss.
- **The order of the files matters.** Putting the older file first makes the output read as "what changed", and the `>` lines show what was added. Reversing them flips the meaning.
- **A tiny change can be a serious one.** One line out of many was the backdoor. Spotting a change like that is why real systems compare saved snapshots, and it is the basis of auditing and integrity checks.
- **`comm` and `diff` solve similar problems in different ways.** `diff` works on any two files. `comm` is shorter for "what is only in the new file" but needs sorted input. Knowing both lets me pick the right one.
- **Snapshots only help if someone checks them.** The attacker's change showed up in the data, but it was only found because someone compared the two days. Without that comparison, the backdoor would stay hidden.
 
---
 
## Resources That Helped
 
- [`man diff`](https://man7.org/linux/man-pages/man1/diff.1.html)
- [`man comm`](https://man7.org/linux/man-pages/man1/comm.1.html)
- [GNU diffutils: Normal format](https://www.gnu.org/software/diffutils/manual/html_node/Normal.html)
 