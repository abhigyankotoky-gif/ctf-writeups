# Unwrap the Stage — BreachLab Ghost Level 11 → 12
 
> **Platform:** BreachLab                                           
> **Track:** Ghost                                                      
> **Level:** 11 → 12                                                    
> **Challenge Name:** Unwrap the Stage                                      
> **Category:** Archive Extraction / Layered Compression                        
> **Points:** 36 pts + 5 First Blood Bonus                                  
> **Date Completed:** 2026-12-14                                    
 
---
 
## Challenge Description
 
> A staging bundle, wrapped three layers deep to slip past naive DLP.                                                                   
> Each layer is a different format.                                             
> Identify first, unpack second. Keep going.                                    
 
**Goal:** Retrieve the password for ghost12                                     
**Connect:** `ssh ghost11@204.168.229.209 -p 2222`                          
 
**Topics to read before:** `file`, `tar`, `gzip`, `xz`                      
 
---
 
## Walkthrough
 
The description gives the whole method in one line: *"Identify first, unpack second."* There are three layers, each in a different format, so at every step we check what the file really is before we choose a tool to open it.
 
Same opening move as always , see what's actually here.
 
```bash
ls
```
 
```
stage.bin
```
 
One file. The name `.bin` says nothing useful about its contents, so I ran `file` on `stage.bin` to find out its type:
 
```bash
file stage.bin
```
 
```
stage.bin: POSIX tar archive (GNU)
```
 
### Layer 1: tar
 
`file` says it is a **tar archive**. A tar archive bundles several files into one, without compressing them. We unpack it with `tar`:
 
```bash
tar --extract --file stage.bin
```
 
(The short form is `tar -xf stage.bin`. It does the same thing.)
 
This creates one new file:
 
```
payload.txt.gz.xz
```
 
The name hints at two more layers (`.xz`, then `.gz`), so I could have guessed the tools and moved on. I still ran `file` at this stage and at the next one, just to be sure, because a file name is only a label and can be wrong. The rule of this level is to confirm the type first:
 
```bash
file payload.txt.gz.xz
```
 
```
payload.txt.gz.xz: XZ compressed data, checksum CRC64
```
 
### Layer 2: xz
 
`file` confirms it is **xz-compressed**. We decompress it:
 
```bash
xz --decompress payload.txt.gz.xz
```
 
(The short form is `xz -d`.) By default, `xz` replaces the original file with the decompressed one, so the `.xz` file is gone and we are left with:
 
```
payload.txt.gz
```
 
Again, check before unpacking:
 
```bash
file payload.txt.gz
```
 
```
payload.txt.gz: gzip compressed data, was payload.txt, last modified: Mon Jun 22 13:41:48 2026, from UNIX
```
 
### Layer 3: gzip
 
This one is **gzip-compressed**. This time `file` gives extra detail: gzip stores the original file name (`payload.txt`) inside the compressed file, so it shows what we should end up with once we unpack it. We decompress it:
 
```bash
gzip -d payload.txt.gz
```
 
Like `xz`, `gzip` replaces the original file. What remains is:
 
```
payload.txt
```
 
No extra extension is left, so this should be plain text. Let's read it:
 
```bash
cat payload.txt
```
 
The file contains the password for ghost12.
 
---
 
## Flag / Answer
 
```
ghost12 password: [stored locally]
```
 
---
 
## Concepts Used
 
| Concept | What It Is | Why It Mattered Here |
|---|---|---|
| `file` | Identifies a file's real type by reading its contents, not its name | The key tool of the level. It told us which format each layer was in before we picked a tool |
| tar archive | A single file that bundles several files together, without compression | The outer layer (`stage.bin`). Its `.bin` name gave no hint of what it was |
| `tar --extract` (`-xf`) | Unpacks a tar archive | Removed layer 1 and produced `payload.txt.gz.xz` |
| xz compression | A compression format that makes files smaller | Layer 2. `file` confirmed it before we ran `xz --decompress` |
| gzip compression | A common compression format that makes files smaller | Layer 3. Unpacked with `gzip -d` to reveal plain text |
| Layered packaging | Wrapping data in several formats, one inside another | The core idea. Each layer needs a different tool, and none of them works unless you know the format first |
| DLP (Data Loss Prevention) | Security systems that scan data leaving a network for sensitive content | The challenge says the layers were meant to slip past a "naive" one, which only checks the surface of a file |
 
---
 
## What I Learned
 
- **Identify first, unpack second.** The `file` command costs nothing and removes the guessing. Running the wrong tool on the wrong format only gives errors, so checking each time saves more time than it takes.
- **File names can help, but they can lie.** Here the names `.gz.xz` matched the real formats, but the outer file was called `stage.bin`, which told us nothing. A name is a label someone chose, while `file` reads what is actually inside.
- **Layers are peeled one at a time, in order.** The outermost format has to be removed first, so the order we unpacked (tar, then xz, then gzip) is the reverse of how the bundle was built.
- **`xz` and `gzip` replace the original file by default.** After decompressing, the compressed file is gone. If you want to keep a copy, add `-k` (for example `xz -dk` or `gzip -dk`).
- **Wrapping is not protection.** Stacking formats can fool a simple scanner that only looks at the outside of a file, which is the idea behind the challenge. It does not hide anything from someone who unpacks it, because every layer here is reversed with a standard tool and needs no key. This is the same lesson as level 7→8.
 
---
 
## Resources That Helped
 
- [`man file`](https://man7.org/linux/man-pages/man1/file.1.html)
- [`man tar`](https://man7.org/linux/man-pages/man1/tar.1.html)
- [`man gzip`](https://man7.org/linux/man-pages/man1/gzip.1.html)
- [`man xz`](https://man7.org/linux/man-pages/man1/xz.1.html)
 
