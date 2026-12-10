# Lost in Transmission — BreachLab Ghost Level 7 → 8
 
> **Platform:** BreachLab                                               
> **Track:** Ghost                                                      
> **Level:** 7 → 8                                                  
> **Challenge Name:** Lost in Transmission                                      
> **Category:** Data Decoding / Layered Encoding                                        
> **Points:** 24 pts + 3 First Blood Bonus                              
> **Date Completed:** 2026-12-10                                                
    
---
 
## Challenge Description
 
> KAEL said one layer was never enough.                                     
> Nothing he sent was ever just one thing.                                          
> The transmission file isn't what it looks like.                                           
 
**Goal:** Retrieve the password for ghost8                          
**Connect:** `ssh ghost7@204.168.229.209 -p 2222`                           
 
**Topics to read before:** `xxd`, `base64`
 
---
 
## Walkthrough
 
Same opening move as always — see what's actually here before assuming anything.
 
```bash
ls
```
 
```
transmission.dat
```
 
One file. The description says it "isn't what it looks like", so let's look at what's inside:
 
```bash
cat transmission.dat
```
 
The output is not readable text. It is a **hexdump**: rows of hexadecimal numbers (`0-9` and `a-f`), the way `xxd` displays raw bytes. That is the first layer.
 
The challenge text gives a clue about what comes next: *"Nothing he sent was ever just one thing."* and *"one layer was never enough."* So the hexdump is probably not the final answer. It is probably wrapping something else.
 
`xxd` can also run in reverse. The `-r` flag turns a hexdump back into the original bytes:
 
```bash
xxd -r transmission.dat
```
 
The result is a string of letters and numbers, often ending in `=` or `==`. That is the sign of **base64 encoding**. That is the second layer.
 
I did not save the output of the previous command to a file. Instead of doing that, I passed it straight into the base64 decoder using a pipe (`|`):
 
```bash
xxd -r transmission.dat | base64 -d
```
 
This peels off both layers in one command: hex first, then base64. The output is the password for ghost8.
 
---
 
## Flag / Answer
 
```
ghost8 password: [stored locally]
```
 
---
 
## Concepts Used
 
| Concept | What It Is | Why It Mattered Here |
|---|---|---|
| `ls` / `cat` | List and read files | Found `transmission.dat` and showed that its contents were a hexdump, not readable text |
| Hexdump | A way of showing raw bytes as hexadecimal numbers | The outer layer. It made the file look like meaningless numbers |
| `xxd` / `xxd -r` | Creates a hexdump; with `-r`, turns a hexdump back into the original bytes | Removed the first layer and gave us the base64 text |
| `base64` / `base64 -d` | A way of writing data as plain text characters; `-d` reverses it | Removed the second layer and revealed the password |
| Pipes (`\|`) | Send the output of one command straight into another command | Let us decode both layers in one line, without creating a temporary file |
| Layered encoding | Wrapping data in more than one encoding, one on top of another | The core idea of the level. Each layer on its own looks different, and each one needs a different tool to remove |
 
---
 
## What I Learned
 
- **Decode one layer at a time, and look at the result each time.** After `xxd -r`, the output looked like base64, and that told me what to do next. Running the whole chain blindly would have worked here only because I already knew the answer.
- **The challenge text told me the structure.** *"One layer was never enough"* said there was more than one step before I touched the file. Reading the description carefully saved time, just like in the previous levels.
- **Recognizing the format is the real skill.** Hex looks like only `0-9` and `a-f`. Base64 looks like mixed upper and lower case letters and numbers, often ending in `=`. Once you can tell them apart by sight, you know which tool to reach for.
- **Pipes save effort.** Passing output directly into the next command avoids making extra files, and it keeps the steps in one readable line.
- **Encoding is not encryption.** Hex and base64 have no key. Stacking them makes a message look more confusing, but it adds almost no protection, because each layer can be reversed with a standard tool. This is the same point as in level 6→7, and it shows up again here.
 
---
 
## Resources That Helped
 
- [`man xxd`](https://man7.org/linux/man-pages/man1/xxd.1.html)
- [`man base64`](https://man7.org/linux/man-pages/man1/base64.1.html)
- [Pipelines in the shell](https://www.gnu.org/software/bash/manual/html_node/Pipelines.html)
 
