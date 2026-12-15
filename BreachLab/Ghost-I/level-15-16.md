# Ephemeral Port — BreachLab Ghost Level 15 → 16
 
> **Platform:** BreachLab                                                       
> **Track:** Ghost                                                              
> **Level:** 15 → 16                                                                    
> **Challenge Name:** Ephemeral Port                                                        
> **Category:** Port Scanning / Service Discovery                                       
> **Points:** 48 pts + 5 First Blood Bonus                                      
> **Date Completed:** 2026-12-15                                                
 
---
 
## Challenge Description
 
> An operator left one service on an ephemeral port in range 49000-49500.       
> It speaks TLS; the rest of the range is closed.                                       
> Scan, find it, greet it.                                                      
 
**Goal:** Retrieve the password for ghost16
**Connect:** `ssh ghost16@204.168.229.209 -p 2222`
 
**Topics to read before:** `man`, `nc`
 
---
 
## Walkthrough
 
This level has two parts: find the port, then talk to it. The description gives us the clues for both:
 
- **"An ephemeral port in range 49000-49500"** — an ephemeral port is a high-numbered, temporary port. We know the range, but not the exact number. That is 501 possible ports, which is too many to try by hand.
- **"The rest of the range is closed"** — only one port in the range has a service on it. Every other port will refuse the connection.
- **"It speaks TLS"** — once we find the service, plain `nc` will not work. We need `openssl s_client`, as in the previous level.
- **"Scan, find it, greet it"** — the order of the work: scan the range, find the open port, then connect to it.
 
### Part 1: Scan the range
 
We use `nc` to test every port in the range at once:
 
```bash
nc -zv 127.0.0.1 49000-49500
```
 
- `nc` — netcat
- `-z` — "zero-I/O" mode. It only checks whether a port is listening, and sends no data
- `-v` — verbose mode. It prints the result for each port, not just the successful ones
- `127.0.0.1` — the loopback address, meaning "this same machine"
- `49000-49500` — the range of ports to check
 
The output is a long list of `Connection refused` lines, one for each closed port. There is one exception: the line for port **49213** reports that the connection succeeded. That is the open port, and so the service we are looking for.
 
**Why `nc` and not `nmap`?** `nc` is the tool listed for this level, and it is enough for a single range on one machine. `nmap` would also work (for example `nmap -p 49000-49500 127.0.0.1`), and I used it in level 5→6. `nmap` is the better choice when you need more detail about each port, but here we only need to know which one is open.
 
**A cleaner way to read the result:** `nc` prints its scan results to the error stream, so you can't pipe them into `grep` directly. Redirecting the error stream into the normal output first fixes that, and `grep` then shows only the open port:
 
```bash
nc -zv 127.0.0.1 49000-49500 2>&1 | grep succeeded
```
 
- `2>&1` — sends the error stream into the normal output, so `grep` can see it
- `grep succeeded` — keeps only the lines that report a successful connection
 
This turns 501 lines into one, which is much easier to read than scrolling through the refusals.
 
### Part 2: Talk to the service
 
The description says the service uses TLS, so we connect with `openssl s_client`, the same tool as in the last level:
 
```bash
openssl s_client 127.0.0.1:49213
```
 
After the TLS handshake finishes, the service asks for the current level's credential, the one for `ghost15`. We give it, and it replies with the credential for `ghost16`.
 
---
 
## Flag / Answer
 
```
ghost16 credential: [stored locally]
```
 
---
 
## Concepts Used
 
| Concept | What It Is | Why It Mattered Here |
|---|---|---|
| Ephemeral port | A high-numbered port, normally used for temporary connections | The service sat on one of these. We knew the range, but not which port |
| Port scanning | Testing many ports to see which ones have a service listening | The only practical way to find one open port among 501 |
| `nc -z` | Checks if a port is open without sending any data | Made the scan fast and quiet |
| `nc -v` | Prints detailed results for each connection attempt | Showed the `Connection refused` results, and the one success |
| `2>&1` with `grep` | Sends the error stream into the normal output so it can be filtered | `nc` prints scan results to the error stream. This let `grep` keep only the open port |
| Connection refused | The result when nothing is listening on a port | Told us which ports to ignore. 500 of the 501 gave this |
| `openssl s_client` | A command-line TLS client | Needed because the service only speaks TLS, as in 14→15 |
| `man` | Shows the manual page for a command | Listed as a topic. It explains the `nc` flags used in the scan |
 
---
 
## What I Learned
 
- **When you know a range but not the exact port, scan it.** Trying 501 ports by hand would be slow. One command checked all of them and returned the answer in seconds.
- **A refusal is information.** Every `Connection refused` line told me a port was empty. The one line that was different was the only one that mattered.
- **The two tools from earlier levels combine.** `nc` found the port, and `openssl s_client` talked to it. Each level builds a skill that the next one uses.
- **Hiding a service on an unusual port is not real security.** The operator put it on a random port, hoping it would not be found. A scan found it in one command. This is the same idea as in the earlier levels: a secret that is only hard to find is not protected.
- **The description gave the full plan.** "Scan, find it, greet it" was the order of steps, and the mention of TLS told me which tool to use once the port was found.
 
---
 
## Resources That Helped
 
- [`man nc`](https://man7.org/linux/man-pages/man1/nc.1.html)
- [`man openssl-s_client`](https://docs.openssl.org/master/man1/openssl-s_client/)
- [Ephemeral port (Wikipedia)](https://en.wikipedia.org/wiki/Ephemeral_port)
 