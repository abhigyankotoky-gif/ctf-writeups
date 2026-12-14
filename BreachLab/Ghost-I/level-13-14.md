# Credential Broker — BreachLab Ghost Level 13 → 14
 
> **Platform:** BreachLab                                                       
> **Track:** Ghost                                                  
> **Level:** 13 → 14                                                    
> **Challenge Name:** Credential Broker                                         
> **Category:** Network Service Interaction                             
> **Points:** 42 pts + 5 First Blood Bonus                                  
> **Date Completed:** 2026-12-14                                    
 
---
 
## Challenge Description
 
> A credential broker daemon on TCP 41310 trades                            
>the next token for your current one.Connect, read                  
>how it wants to be asked, and ask.No client lib.                                                                                           
 
**Goal:** Retrieve the password for ghost14                                 
**Connect:** `ssh ghost14@204.168.229.209 -p 2222`                                      
 
**Topics to read before:** `nc`, `curl`                                     
 
---
 
## Walkthrough
 
The description tells us most of what we need before we type anything:
 
- **A "daemon"** is a program that runs in the background and waits for connections. This one listens on **TCP port 41310**.
- **"Trades the next token for your current one"** means we hand it the credential we already have (for `ghost13`), and it gives back the next one (for `ghost14`).
- **"Read how it wants to be asked"** means the service tells us how to talk to it. We have to read its instructions and follow them exactly.
- **"No client lib"** means there is no special program for this. A plain network tool is enough.
 
So the plan is simple: connect to the port, read what it says, and answer in the format it wants. We use `nc` (netcat), which connects to a port and lets us read and type raw text:
 
```bash
nc -v 127.0.0.1 41310
```
 
- `nc` — the netcat tool
- `-v` — verbose mode. It prints extra information, such as whether the connection succeeded
- `127.0.0.1` — the **loopback address**. It always means "this same machine". We are logged in on the challenge box, so we connect to the service running on it
- `41310` — the port from the challenge description
 
The connection succeeds, and the service tells us what it wants. It asks for our current token, which is the credential for `ghost13`, in this format:
 
```
RETRIEVE <current_token>
```
 
The part in angle brackets is a placeholder. We type the real credential in its place, without the `<` and `>` characters:
 
```
RETRIEVE <ghost13_credential>
```
 
The service accepts it and replies with the credential for `ghost14`.
 
---
 
## Flag / Answer
 
```
ghost14 credential: [stored locally]
```
 
---
 
## Concepts Used
 
| Concept | What It Is | Why It Mattered Here |
|---|---|---|
| Daemon | A program that runs in the background and waits for requests | The credential broker. It listens on a port and answers anyone who asks in the right way |
| TCP port (41310) | A numbered channel on a machine that a service listens on | The address of the broker. Without the port number, there is nothing to connect to |
| `nc` (netcat) | A raw TCP client. It connects to a port and lets you send and read text directly | The only tool we needed. It let us read the service's instructions and reply by hand |
| `nc -v` | Verbose mode, which prints more detail about the connection | Confirmed that the connection to the port worked |
| `127.0.0.1` (loopback) | The address that always points back to the machine you are on | Let us reach the service from inside the box |
| Request format (`RETRIEVE <token>`) | The exact text pattern the service accepts | The service ignores anything that doesn't match. Reading it carefully was the whole challenge |
| `curl` | A tool for making web requests | Listed as a topic, but I did not need it here, since I only used `nc` |
 
---
 
## What I Learned
 
- **When a service tells you how to talk to it, read it first.** The broker gave its own instructions. Guessing at commands would have wasted time, since it only answers the exact format it asks for.
- **Placeholders are not part of the command.** `<current_token>` means "put your token here", and the angle brackets are not typed. Copying them literally is an easy mistake.
- **`nc` is enough for a simple text service.** It is basic, but it can do what a custom client would do. This follows from level 5→6, where `nc` was used to read a banner and answer a service by hand.
- **This is a small model of a real pattern.** Systems often trade one credential for another through a service like this. It is convenient, but anyone who holds a valid token can use it to get the next one, so one leaked token can lead to a chain of them. This connects to level 12→13, where a leaked key was enough to get access.
- **The token travels as plain text.** I typed it directly into the connection with no encryption. That is fine for a challenge, but a real broker would need an encrypted connection, or the token could be read on the way.
 
---
 
## Resources That Helped
 
- [`man nc`](https://man7.org/linux/man-pages/man1/nc.1.html)
- [`man curl`](https://curl.se/docs/manpage.html)
- [Loopback address (localhost)](https://en.wikipedia.org/wiki/Localhost)
 
