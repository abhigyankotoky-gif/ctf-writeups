# In the Shadows — BreachLab Ghost Level 2 → 3
 
> **Platform:** BreachLab                                           
> **Track:** Ghost                                                 
> **Level:** 2 → 3                                                 
> **Challenge Name:** In the Shadows                                  
> **Category:** Forensics / Hidden-File Enumeration                     
> **Points:** 14 pts + 3 First Blood Bonus                          
> **Date Completed:** 2026-12-07                                   

 
---
 
## Challenge Description
 
> KAEL compartmentalized everything.                                
> The investigation folder has reports — but not what you need.       
> He kept active leads somewhere else.                             
> Somewhere less obvious.                                          
 
**Goal:** Retrieve the password for ghost3
**Connect:** `ssh ghost2@204.168.229.209 -p 2222`
 
**Topics to read before:** `ls`, `cat`, `find`
 
---
 
## Walkthrough
 
Same opening ritual as every level: figure out where we are before doing anything else.
 
```bash
pwd
```
 
```
/home/ghost2
```
 
We're in `ghost2`'s home directory. A quick `ls` shows a single entry:
 
```bash
ls
```
 
```
investigation
```
 
One folder, clearly meant to be the starting point. Let's move in and see what's there:
 
```bash
cd investigation
ls
```
 
```
report.txt   summary.txt
```
 
Two plain text files , nothing hidden yet, nothing that looks like a credential. Let's read both, starting with the report:
 
```bash
cat report.txt
```
 
```
INCIDENT REPORT - Q1 2026
Status: Classified
Prepared by: KAEL
 
Summary: Unauthorized access detected on Segment.
Response: Ongoing — Active leads compartmentalized. Full details filed separately.
```
 
That last line is doing a lot of work: KAEL is telling us, in-character, that the real evidence isn't in this file , it's somewhere else, deliberately split off. Let's check the second file for a pointer to where:
 
```bash
cat summary.txt
```
 
```
OPERATIONAL SUMMARY
===================
Operation: Ghost Watch
Status: Active
 
All active files have been compartmentalized and moved to a separate location.
This document contains no credentials.
```
 
Both files confirm the same thing from two angles: whatever we need isn't sitting in plain sight in this directory. That's a dead end on the visible surface , which is exactly the cue to stop trusting `ls` at face value and check for hidden files.
 
```bash
ls -la
```
 
Run from `/home/ghost2`, this turns up the usual hidden system/config files (`.bashrc`, `.profile`, and similar) — nothing credential-shaped. So the hiding spot isn't at the home directory level; it's more likely nested inside the folder KAEL already pointed us toward. Let's go back into `investigation` and check there specifically:
 
```bash
cd investigation
ls -la
```
 
This time it pays off , a hidden directory shows up that a bare `ls` had been quietly filtering out:
 
```
.leads
```
 
```bash
cd .leads
ls -la
```
 
```
.source_alpha   .source_beta   .source_omega
```
 
Three more hidden files, all dotfiles, all sitting one level deeper than anyone would casually look. (In hindsight, `find . -name ".*"` run from `investigation` would have surfaced `.leads` and all three source files in one shot, instead of manually `cd`-ing and re-running `ls -la` at each level , worth remembering for next time a hiding spot might be more than one level deep.)
 
Let's read them in order:
 
```bash
cat .source_alpha
```
 
```
7a4e91c63d2f
```
 
```bash
cat .source_beta
```
 
```
bb50d8e4a11c
```
 
```bash
cat .source_omega
```
 
This one gives us the password for Ghost3.
 
---
 
## Flag / Answer
 
```
ghost3 password: [stored locally]
```
 
---
 
## Concepts Used
 
| Concept | What It Is | Why It Mattered Here |
|---|---|---|
| `pwd` | Prints the current working directory | Standard first move — confirmed we were in `ghost2`'s home before exploring |
| `ls` | Lists visible files and directories | Showed the `investigation` folder, then its two plain-text files — deliberately unremarkable |
| `cat` | Displays file contents | Read both decoy files and all three real credential fragments |
| Dotfiles (leading `.`) | Unix convention where any file or folder starting with `.` is hidden from a bare `ls` | The entire hiding mechanism for `.leads` and the three `.source_*` files |
| `ls -la` | Lists all entries including hidden ones, in long format | The actual tool that broke the dead end open — had to be run inside `investigation`, not just at home |
| Directory-level hiding | Hidden content isn't always at the top level — it can be nested inside an otherwise-ordinary-looking folder | Checking `ls -la` at `/home/ghost2` wasn't enough; the real hiding spot was one level deeper |
| Narrative-as-clue | In-fiction text (the report/summary) doubling as a literal hint about where to look next | Both decoy files explicitly told us the real data was "compartmentalized" elsewhere |
| `find` | Recursively searches a directory tree by name, type, or other filters | Not used here, but `find . -name ".*"` would have found every hidden file/folder in one pass instead of manually re-running `ls -la` at each level — a faster approach if the hiding went deeper than one level |
 
---
 
## What I Learned
 
This level wasn't about a clever command , it was about what a *normal-looking* directory can be concealing. `ls` isn't lying when it shows you two text files and nothing else; it's just not showing you everything. The dot-prefix convention exists for legitimate reasons (keeping config files out of your way), but it's exactly as useful for hiding a toolkit as it is for hiding a `.bashrc`.
 
The real lesson is where I almost stopped: running `ls -la` once at the home directory and finding nothing useful felt like a dead end, but it only ruled out *that* location, not the whole box. The hidden folder was nested inside the directory the narrative had already pointed me to , so the fix wasn't a new command, it was re-checking the same command in the right place. That's the forensics instinct in miniature: a clean `ls` at the top level tells you nothing about what's hidden two directories down, and attackers count on investigators stopping at the first clean-looking listing.
 
---
 
## Resources That Helped
 
- [`man ls`](https://man7.org/linux/man-pages/man1/ls.1.html)
- [`man find`](https://man7.org/linux/man-pages/man1/find.1.html)
- [Unix dotfile convention overview](https://en.wikipedia.org/wiki/Hidden_file_and_hidden_directory)
 
