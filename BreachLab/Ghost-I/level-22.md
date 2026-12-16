# Graduation — BreachLab Ghost Level 22 [CLASSIFIED]
 
> **Platform:** BreachLab                                                       
> **Track:** Ghost                                                              
> **Level:** 22 (Final)                                                         
> **Challenge Name:** Graduation                                                    
> **Category:** Capstone / Mixed Techniques                                         
> **Points:** 100 pts                                                           
> **Date Completed:** 2026-12-16                                                
 
---
 
## Challenge Description
 
> Twenty-two levels behind you.                                                 
> One classified file left on this machine, split into three shards, each guarded by a different technique from the track.                                  
>                                                                               
> Shard 1 — buried in a binary blob.                                            
> Shard 2 — encoded for transport.                                              
> Shard 3 — guarded by a SUID helper.                                               
>                                                                                   
> Recover all three. Hand them to the gatekeeper listening on TCP:31339.            
> Format (exact): `SHARD1:<val>|SHARD2:<val>|SHARD3:<val>`                      
 
**Goal:** Claim the Ghost Graduation Flag                                       
**Start:** `ls`, `cat BRIEFING`, then recover the shards                            
 
**Topics to read before:**
 
- [`man strings`](https://man7.org/linux/man-pages/man1/strings.1.html)
- [Setuid (Wikipedia)](https://en.wikipedia.org/wiki/Setuid)
- [`nc` manual page (OpenBSD)](https://man.openbsd.org/nc)
 
---
 
## Walkthrough
 
This is the final level, and it is a **capstone**: instead of one new technique, it asks for three, and each one is a method used somewhere earlier in the track. The description names them directly:
 
- **Shard 1** is "buried in a binary blob" — hidden inside a file of raw data, the same situation as the core dump in level 9→10.
- **Shard 2** is "encoded for transport" — turned into text for moving between systems, the same idea as the base64 and layered encodings in levels 7→8 and 11→12.
- **Shard 3** is "guarded by a SUID helper" — behind a setuid program, the same technique as level 18→19.
 
### Step 0: See what's here
 
```bash
ls
```
 
```
BRIEFING  relic.bin  scroll.b64
```
 
Three items: a briefing file, and one file for each of the first two shards, by the look of their names. Let's read the briefing first, since the level itself tells us to:
 
```bash
cat BRIEFING
```
 
```
GRADUATION — OPERATIVE BRIEFING
================================
 
Three shards are scattered across this machine.
Each requires a different technique from the 22 levels behind you.
 
Recover all three. Combine them. Submit to the gatekeeper.
 
Gatekeeper: TCP localhost:31339
Format (exact): SHARD1:<val>|SHARD2:<val>|SHARD3:<val>
 
KAEL, out.
```
 
This confirms the challenge description and gives the exact submission format and the gatekeeper's address. With that settled, we go after the three shards one at a time.
 
### Shard 1: buried in a binary blob
 
`relic.bin` is a file of raw, unlabeled data, the same kind of file as the core dump in level 9→10. The tool for pulling readable text out of a binary file is `strings`, and we already know the piece we want is called `SHARD1`:
 
```bash
strings relic.bin | grep SHARD1
```
 
This prints the line containing Shard 1.
 
### Shard 2: encoded for transport
 
The file `scroll.b64` has a `.b64` extension, which is the usual sign of base64-encoded content, the same encoding used in levels 7→8 and 11→12. Reading the file confirms it, since the usual sign of base64 is a trailing `=` or `==`:
 
```bash
cat scroll.b64
```
 
The content is a base64 string, so we decode it:
 
```bash
base64 -d scroll.b64
```
 
This prints Shard 2.
 
### Shard 3: guarded by a SUID helper
 
A setuid program runs as its owner, no matter who starts it, the same idea as level 18→19. We search for setuid programs, narrowing the search to ones that belong to our own group, so we don't have to check unrelated system binaries:
 
```bash
find / -perm -4000 -type f -group ghost22 2>/dev/null
```
 
- `-perm -4000` — only files with the setuid bit set
- `-type f` — only regular files
- `-group ghost22` — only files owned by our group, which removes most standard system programs from the list
- `2>/dev/null` — hides the `Permission denied` errors from folders we can't search
 
This returns one file:
 
```
/usr/local/bin/ghost-archivist
```
 
Checking what kind of file it is:
 
```bash
file /usr/local/bin/ghost-archivist
```
 
```
/usr/local/bin/ghost-archivist: setuid ELF 64-bit LSB executable, x86-64, version 1 (GNU/Linux), statically linked, BuildID[sha1]=e1dde22deba126bcc4c9057c9d4913808810ba1b, for GNU/Linux 3.2.0, stripped
```
 
`file` confirms it is a setuid executable. Since we are allowed to run it, we do:
 
```bash
/usr/local/bin/ghost-archivist
```
 
Running it prints Shard 3.
 
### Submit all three to the gatekeeper
 
With all three shards in hand, we connect to the gatekeeper service:
 
```bash
nc localhost 31339
```
 
```
Ghost Graduation Gatekeeper
===========================
 
Submit three shards in one line, pipe-separated, no spaces:
  SHARD1:<val>|SHARD2:<val>|SHARD3:<val>
```
 
It repeats the exact format from the briefing: all three shards on one line, separated by `|`, and no spaces anywhere. We type the line with our three real values in place of `<val>`:
 
```
SHARD1:<shard1_value>|SHARD2:<shard2_value>|SHARD3:<shard3_value>
```
 
The gatekeeper replies:
 
```
VERIFIED. All three shards accepted.
GRADUATION FLAG: [REDACTED]
```
 
That is the Ghost Graduation Flag. It closes out the Ghost-1 track at level 22.
 
---
 
## Flag / Answer
 
```
Ghost Graduation Flag: [stored locally]
```
 
---
 
## Concepts Used
 
| Concept | What It Is | Why It Mattered Here |
|---|---|---|
| Binary blob | A file of raw data with no fixed text format | `relic.bin` hid Shard 1 the same way the core dump in 9→10 hid a token |
| `strings` | Extracts readable text from a binary file | Pulled Shard 1 out of `relic.bin` without reading raw bytes |
| base64 encoding | A way of writing binary or arbitrary data as plain text | `scroll.b64` held Shard 2 in this form, the same as in 7→8 and 11→12 |
| `base64 -d` | Reverses base64 encoding back to the original data | Revealed Shard 2 |
| Setuid bit | Makes a program run as its owner, not the user who starts it | `ghost-archivist` used this to control who could retrieve Shard 3 |
| `find -perm -4000 -group` | Finds setuid files, narrowed to a specific group | Found the one relevant setuid program instead of every system binary |
| `file` | Identifies a file's real type by its contents | Confirmed `ghost-archivist` was a setuid executable before running it |
| Exact format strings | A fixed pattern a service requires its input to match | The gatekeeper needed the three shards combined in one precise line, with no extra spaces |
| `nc` (netcat) | A raw TCP client | Connected to the gatekeeper and submitted the combined answer |
 
---
 
## What I Learned
 
- **This level was a review, not a new lesson.** Each shard used a technique from earlier in the track: reading text out of a binary file, reversing an encoding, and using a setuid program. Recognizing each one by its description, without being told the exact command, was the real test.
- **Narrowing a search with what you already know saves time.** Adding `-group ghost22` to the setuid search meant not having to check standard system binaries one by one, since we already knew who the search was for.
- **Exact formats matter when a service enforces them.** The gatekeeper described its format twice, in the briefing and again when connected to, and said "no spaces". Getting the combination step right was as much a part of the challenge as finding the three pieces.
- **Finishing a track is its own kind of checkpoint.** Looking back, the levels built on each other constantly: `nc` from level 5→6 reappeared here, setuid from 18→19 reappeared here, and base64 and binary inspection came back from several levels. None of the skills were isolated; they were meant to be carried forward.
 
---
 
## Resources That Helped
 
- [`man strings`](https://man7.org/linux/man-pages/man1/strings.1.html)
- [Setuid (Wikipedia)](https://en.wikipedia.org/wiki/Setuid)
- [`man nc`](https://man7.org/linux/man-pages/man1/nc.1.html)
- [`man base64`](https://man7.org/linux/man-pages/man1/base64.1.html)
- [`man find`](https://man7.org/linux/man-pages/man1/find.1.html)
 