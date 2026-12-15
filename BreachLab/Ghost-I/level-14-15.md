# TLS Only — BreachLab Ghost Level 14 → 15
 
> **Platform:** BreachLab                                                           
> **Track:** Ghost                                                                        
> **Level:** 14 → 15                                                            
> **Challenge Name:** TLS Only                                                  
> **Category:** Network Service Interaction / Encrypted Connections             
> **Points:** 45 pts + 5 First Blood Bonus                                      
> **Date Completed:** 2026-12-15                                                            
 
---
 
## Challenge Description
 
> Same trade as the broker, but this control endpoint (TCP 41311) only speaks TLS.                                                                              
> Plain netcat won't work.                                                          
> Find a CLI that speaks TLS, greet it.                                                 
 
**Goal:** Retrieve the password for ghost15                                             
**Connect:** `ssh ghost15@204.168.229.209 -p 2222`                                  
 
**Topics to read before:** `openssl`, `openssl s_client`                                    
 
---
 
## Walkthrough
 
The description tells us this level is the same idea as the last one. We trade our current token for the next one, using a service on a port. The difference is in how we have to talk to it:
 
- **"Same trade as the broker"** — we give the current credential (for `ghost14`) and get the next one back (for `ghost15`).
- **"Only speaks TLS"** — the service expects an encrypted connection. TLS (Transport Layer Security) is the same technology that protects HTTPS websites. Before any data is sent, the two sides run a **handshake** to agree on how to encrypt the connection.
- **"Plain netcat won't work"** — `nc` sends raw text and starts talking straight away. A TLS service expects the handshake first, so it won't understand plain text and the connection fails.
- **"Find a CLI that speaks TLS"** — we need a command-line tool that can do the handshake for us. That tool is `openssl s_client`, a client that is part of the OpenSSL toolkit.
 
So the plan is the same as in 13→14, but with a different tool. We connect to port 41311 using `openssl s_client`:
 
```bash
openssl s_client 127.0.0.1:41311
```
 
- `openssl s_client` — OpenSSL's TLS client. It does the handshake and then works like `nc`: you read the service's messages and type your replies
- `127.0.0.1` — the loopback address, meaning "this same machine". We are logged in on the challenge box, so we connect to the service running on it
- `41311` — the port from the challenge description
 
(The older and more common way to write the same command is `openssl s_client -connect 127.0.0.1:41311`, with `-connect` before the address. Both work.)
 
The command prints a lot of information first. This is the handshake: details about the server's certificate and the encryption that was agreed on. It looks like noise, but it shows that the TLS connection was set up successfully.
 
After the handshake, the service asks for our current token, as the broker in the last level did. We give it the credential for `ghost14`, and it replies with the credential for `ghost15`.
 
---
 
## Flag / Answer
 
```
ghost15 credential: [stored locally]
```
 
---
 
## Concepts Used
 
| Concept | What It Is | Why It Mattered Here |
|---|---|---|
| TLS (Transport Layer Security) | An encryption layer for network connections. It starts with a handshake before any data is sent | The service only accepts connections that start with this handshake. Plain text is refused |
| TLS handshake | The first exchange where client and server agree on encryption | Explains why `nc` fails. It never performs this step |
| `openssl s_client` | A command-line TLS client from the OpenSSL toolkit | The only tool we needed. It does the handshake, then lets us type and read like `nc` |
| `127.0.0.1` (loopback) | The address that always points back to the machine you are on | Let us reach the service from inside the box |
| Server certificate | The identity document a TLS server shows during the handshake | Printed at the start of the `s_client` output. It was not needed to solve the level |
| Request/response service | A service that waits for a message in a set format, then replies | Same idea as the broker in 13→14. The service decides the format, and we follow it |
 
---
 
## What I Learned
 
- **The protocol decides the tool.** The service was the same as in 13→14, but this one required TLS, and that made `nc` unusable. When a plain connection fails, ask what the service expects before trying again.
- **`openssl s_client` is `nc` with encryption.** After the handshake, I used it the same way: read the message, type the reply. Once I knew that, the level was the same as the last one.
- **The handshake output is not the problem.** The long block of certificate details looks like an error, but it is only the connection being set up. Reading it calmly showed that the connection worked.
- **This builds on the previous level.** In 13→14, the token went over the network as plain text. Here the same trade happens over TLS, so the token is encrypted while it travels. That is how a real service should handle credentials.
- **Encryption is not the same as proof of identity.** The connection was encrypted, but I did nothing to check that the server was the real one. In a real situation, checking the certificate is the step that stops someone from pretending to be the server.
 
---
 
## Resources That Helped
 
- [`man openssl-s_client`](https://docs.openssl.org/master/man1/openssl-s_client/)
- [`man openssl`](https://docs.openssl.org/master/man1/openssl/)
- [What is TLS? (Cloudflare Learning)](https://www.cloudflare.com/learning/ssl/transport-layer-security-tls/)
 