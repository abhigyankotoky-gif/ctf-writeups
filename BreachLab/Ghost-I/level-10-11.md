# Odd Token Out — BreachLab Ghost Level 10 → 11
 
> **Platform:** BreachLab                                                       
> **Track:** Ghost                                                              
> **Level:** 10 → 11                                                                        
> **Challenge Name:** Odd Token Out                                                         
> **Category:** Text Processing / Log Analysis                                                              
> **Points:** 33 pts + 5 First Blood Bonus                                      
> **Date Completed:** 2026-12-13                                                    
 
---
 
## Challenge Description
 
> A dump of session tokens.                                                     
> Two collectors logged every token twice, except one, written during an outage.                                                                        
> Find the lone token. Not by eye.                                                              
 
**Goal:** Retrieve the password for ghost11                                             
**Connect:** `ssh ghost11@204.168.229.209 -p 2222`                                          
 
**Topics to read before:** `sort`, `uniq`
 
---
 
## Walkthrough
 
First, see what is actually in the home directory.
 
```bash
ls
```
 
```
session-tokens.log
```
 
One file. Let's look at what it holds.
 
```bash
cat session-tokens.log
```
 
This prints a long list of session tokens. The challenge says to find the odd one out *"not by eye"*, so scanning this list by hand is the wrong approach. It would be slow and easy to get wrong.
 
What we know from the description:
 
- Every token appears **twice**, because two collectors logged each one
- **One** token appears only **once**, because it was written during an outage
- That single token is the password
 
So the real task is: **find the one line that appears exactly once.**
 
`uniq` can do this with its `-u` flag, which prints only lines that are not repeated. But `uniq` has a catch: it only compares lines that are **next to each other**. In the log, the two copies of a token may be far apart, so `uniq` alone would not see them as duplicates.
 
The fix is to run `sort` first. Sorting puts identical lines side by side, and then `uniq -u` can compare them properly.
 
```bash
sort session-tokens.log | uniq -u
```
 
The `|` (pipe) sends the sorted output straight into `uniq -u`. Every token that appears twice is dropped, and the one token that appears once is printed. That token is the password for ghost11.
 
---
 
## Flag / Answer
 
```
ghost11 password: [stored locally]
```
 
---
 
## Concepts Used
 
| Concept | What It Is | Why It Mattered Here |
|---|---|---|
| `ls` | Lists files in the current directory | Showed the single file, `session-tokens.log` |
| `cat` | Prints a file's contents to the terminal | Let me see the format of the log before processing it |
| `sort` | Sorts lines of text so identical lines sit next to each other | Made the duplicate tokens adjacent, which `uniq` needs |
| `uniq` | Compares neighbouring lines and removes or filters repeats | Does the actual work of finding the token |
| `uniq -u` | Prints only lines that appear exactly once | Dropped every duplicated token and left only the lone one |
| Pipe `\|` | Sends the output of one command into the next | Connected `sort` and `uniq -u` in a single command |
 
---
 
## Mistakes / Dead Ends
 
- **I ran `cat` on the whole log file first.**
  - The challenge said to find the token *not by eye*, so printing the file was not useful.
  - It dumped a long list of tokens into the terminal and told me nothing I could act on.
  - **Better approach:** `wc -l session-tokens.log` to see how big the file is, or `head session-tokens.log` to see the format. Then go straight to `sort | uniq -u`.
 
---
 
## What I Learned
 
- **`uniq` only looks at neighbouring lines.** Without `sort` first, duplicates that are far apart are not detected, and the result is wrong.
- **`sort | uniq` is a standard pair.** Sorting first and then using `uniq` is the normal way to deal with duplicates in any text file.
- **`uniq -u` shows lines that appear once. `uniq -d` shows lines that appear more than once.** They are opposites, so pick the one that matches the question.
- **Describing the problem in plain words makes the tool obvious.** "Find the line that appears exactly once" maps directly to `uniq -u`.
- **Reading the file by eye does not scale.** The challenge said *not by eye* for a reason. A real log can have thousands of lines, so a command-line filter is the only reliable method.
- **Pipes let small tools work together.** Two simple commands joined with `|` solved the whole level, with no script needed.
 
---
 
## Resources That Helped
 
- [`man sort`](https://man7.org/linux/man-pages/man1/sort.1.html)
- [`man uniq`](https://man7.org/linux/man-pages/man1/uniq.1.html)
 