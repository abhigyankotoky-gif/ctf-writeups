# The Listener — BreachLab Ghost Level 5 → 6
 
> **Platform:** BreachLab                                           
> **Track:** Ghost                                                          
> **Level:** 5 → 6                                                          
> **Challenge Name:** The Listener                                      
> **Category:** Network Enumeration / Service Interaction               
> **Points:** 20 pts + 3 First Blood Bonus                                      
> **Date Completed:** 2026-12-09
 
---
 
## Challenge Description
 
> KAEL stopped trusting files after the incident.                   
> He ran a service instead. Said if it's not on disk, it can't be found.                                                                
> He forgot about the ports.                                                            
 
**Goal:** Retrieve the password for ghost6
**Connect:** `ssh ghost6@204.168.229.209 -p 2222`
 
**Topics to read before:** `nc`, `nmap`
 
---
 
## Walkthrough
 
Same opening move as always — see what's actually here before assuming anything.
 
```bash
ls
```
 
```
README
```
 
Just one file this time. Let's read it:
 
```bash
cat README
```
 
```
ANALYST WORKSTATION — KAEL
Last active: 2026-03-28 02:47 UTC
Status: Abandoned
 
I left a service running on this box. Used to be my back channel —
two ports, one tells you how to talk, the other answers if you say
the right word.
 
I locked down `ss` and `netstat` weeks ago. Don't bother. The kernel
won't help you here. You'll have to knock on doors yourself.
 
`nc` and `curl` are still on the box. That's all you need.
 
Find the listener. Read what it tells you. Then answer it correctly.
 
— KAEL
```
 
KAEL is doing two things here: telling us the normal enumeration tools (`ss`, `netstat`) are deliberately disabled, and pointing us at the only two he left available — `nc` and `curl`. But before we can talk to anything, we need to know *which* ports are actually listening. That means reaching for the one tool not mentioned in the README at all:
 
```bash
nmap -p- localhost
```
 
Scanning every port against localhost returns a list of open ports and their guessed services. Most of them are just base system noise, but two stand out as having recognizable, named services attached: **30003** and **30100**. Since the README told us there are exactly two ports in play — one that "tells you how to talk" and one that "answers if you say the right word" — these two are almost certainly our targets.
 
Let's listen to the first one:
 
```bash
nc -v 127.0.0.1 30003
```
 
Connecting succeeds, but the port says nothing back — no banner, no prompt, nothing to act on. That rules it out as the informational channel, at least for now. Let's check the second port instead:
 
```bash
nc -v 127.0.0.1 30100
```
 
```
Connection to 127.0.0.1 30100 port [tcp/*] succeeded!
 
GHOST PROTOCOL — CHANNEL A
==========================
 
This channel is informational only.
 
Authentication token: GHOST
Secure channel: port 30101
 
Send the token to receive your credential.
```
 
This is the port that "tells you how to talk" — it hands us an authentication token (`GHOST`) and tells us exactly where to use it: a separate secure channel on port 30101. That matches the README's second clue precisely — this is the port that "answers if you say the right word."
 
```bash
nc -v 127.0.0.1 30101
```
 
Connecting here opens the secure channel. Sending the token we were just given —
 
```
GHOST
```
 
— is the "right word" the README promised would get an answer. The service responds with the password for Ghost6.
 
---
 
## Flag / Answer
 
```
ghost6 password: [stored locally]
```
 
---
 
## Concepts Used
 
| Concept | What It Is | Why It Mattered Here |
|---|---|---|
| `ls` / `cat` | List and read files | Found and read the single `README` file, which framed the entire challenge as network-based rather than filesystem-based |
| Disabled enumeration tools (`ss`, `netstat`) | Standard utilities for listing active network connections and listening sockets | KAEL explicitly disabled these, forcing a different enumeration approach instead of the usual "just list open sockets" shortcut |
| `nmap -p- localhost` | Scans every port (1–65535) on the local machine | The actual replacement for `ss`/`netstat` — discovered which ports were open and worth investigating, since the service wasn't visible any other way |
| `nc` (netcat) | A raw TCP/UDP client — connects to a port and lets you send/receive data directly | The core tool for this level: used to probe each candidate port, read the banner, and manually complete the token exchange |
| Service banners | Text a service sends immediately on connection, before any input | Port 30100's banner is what revealed the token and pointed to the next port — the whole solution path came from reading it carefully |
| Two-port protocol design | One port for information/instructions, a second for the authenticated action | Mirrors real back-channel/C2 design — a low-noise "control" channel and a separate channel that only responds to the correct credential |
 
---
 
## What I Learned
 
This level flips the earlier ones on their head: instead of reading quietly-hidden files, the "file" is a live service, and the only way to read it is to talk to it. KAEL disabling `ss` and `netstat` wasn't just flavor text — it meant the usual "list what's listening" shortcut was gone, and the only way back in was `nmap`, which doesn't ask the kernel's socket table nicely, it actually probes every port from the outside.
 
The bigger lesson is in how the two ports worked together. Port 30100 wasn't the goal — it was the *instructions*. It handed over a token and pointed at a second port, and the real credential only came out once that token was replayed back to the right place. That's a small-scale version of how real backdoors and command-and-control channels are often built: one channel for discovery/handshake, a separate one that only responds correctly once you prove you read the first one. Skipping straight to probing every port blindly with random input wouldn't have worked — the banner on 30100 was the actual key, and `nc` was just the way to go read it.
 
---
 
## Resources That Helped
 
- [`man nc`](https://man7.org/linux/man-pages/man1/nc.1.html)
- [`man nmap`](https://nmap.org/book/man.html)
- [TCP port scanning basics](https://nmap.org/book/man-port-scanning-basics.html)
 
