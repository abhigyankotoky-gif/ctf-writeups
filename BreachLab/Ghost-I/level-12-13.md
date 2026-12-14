# Harvested Key — BreachLab Ghost Level 12 → 13
 
> **Platform:** BreachLab                                           
> **Track:** Ghost                                                  
> **Level:** 12 → 13                                                                
> **Challenge Name:** Harvested Key                                                         
> **Category:** SSH Key Authentication                                          
> **Points:** 39 pts + 5 First Blood Bonus                                      
> **Date Completed:** 2026-12-14                                        
 
---
 
## Challenge Description
 
> No password for the next account — a private key pulled off a jump host instead.                                                         
> ghost13 still trusts it.                                              
> Learn SSH key auth, and use it.                                           
 
**Goal:** Log in as ghost13 using the key                               
**Connect:** `ssh -i <key> ghost13@204.168.229.209 -p 2222`             
 
**Topics to read before:** `ssh`, `ssh-keygen`, public-key authentication                                                       
 
---
 
## Walkthrough
 
This level is different from the earlier ones. There is no password to find. Instead, the challenge says a private key was taken from a jump host, and the `ghost13` account still trusts it. So the job is to find the key and use it to log in.
 
Same opening move as always , see what's actually here before assuming anything.
 
```bash
ls
```
 
```
loot
```
 
A folder named `loot`. Let's go inside and look:
 
```bash
cd loot
ls
```
 
```
NOTES.txt  id_ed25519  id_ed25519.pub
```
 
Three files:
 
- **`id_ed25519`** - the **private key**. This is the secret half of an SSH key pair.
- **`id_ed25519.pub`** - the **public key**. This is the shareable half. The `.pub` ending is the usual sign.
- **`NOTES.txt`** - a notes file. Let's read it first:
 
```bash
cat NOTES.txt
```
 
```
Pulled from jump-01:/home/svc-deploy/.ssh/ during the Sept op.
No passphrase set. ghost13 still trusts this key.
```
 
The notes tell us three things:
 
- **Where the key came from:** the `.ssh` folder of the `svc-deploy` account on a jump host called `jump-01`.
- **No passphrase:** the key has no extra protection, so we can use it as it is.
- **`ghost13` still trusts it:** this confirms what the challenge description said. The private key is all we need.
 
### How the login works
 
SSH key login uses a **key pair**: two files that belong together.
 
- The **public key** is placed on the server, in the account's list of allowed keys.
- The **private key** stays with the user. When you connect, SSH uses it to prove you own the matching public key. The private key itself is never sent over the network.
 
The server holds the public key for `ghost13`, and we now hold the private key. That is enough to log in without a password.
 
We tell `ssh` which key to use with the `-i` flag (the "identity file"):
 
```bash
ssh -i id_ed25519 ghost13@204.168.229.209 -p 2222
```
 
- `-i id_ed25519` — use this private key
- `ghost13@204.168.229.209` — log in as `ghost13` on this server
- `-p 2222` — connect on port 2222
 
This works, and we are logged in as `ghost13`.
 
> **If it fails:** SSH refuses to use a private key that other users on the machine can read. If you get a warning that the key's permissions are "too open", run `chmod 600 id_ed25519` and try again.
 
Now that we are inside the account, the credential for `ghost13` should be somewhere in the home directory. Let's look:
 
```bash
ls
```
 
```
flag
```
 
```bash
cat flag
```
 
The file contains the credential for `ghost13`.
 
---
 
## Flag / Answer
 
```
ghost13 credential: [stored locally]
```
 
---
 
## Concepts Used
 
| Concept | What It Is | Why It Mattered Here |
|---|---|---|
| `ls` / `cd` / `cat` | List, move into, and read files and folders | Found the `loot` folder, then read `NOTES.txt` and the `flag` file |
| Public-key authentication | A login method that uses a key pair instead of a password | The core idea of the level. `ghost13` has no password to find, only a trusted key |
| Private key (`id_ed25519`) | The secret half of an SSH key pair, which proves who you are | The only thing we needed to log in. Whoever holds it can act as that account |
| Public key (`id_ed25519.pub`) | The shareable half of a key pair, which the server stores | Safe to share. It cannot be used to log in by itself |
| `ed25519` | A modern type of SSH key | The key type used here. It shows in the file names |
| `ssh -i` | Tells `ssh` which private key file to log in with | Let us use the found key instead of typing a password |
| Key file permissions (`chmod 600`) | A rule that a private key must be readable only by its owner | SSH refuses keys that are too open, so this is the usual fix if the login is rejected |
| `ssh-keygen` | The tool that creates SSH key pairs | Listed as a topic for this level. It is how keys like this one are made in the first place |
 
---
 
## What I Learned
 
- **A private key works like a password.** Whoever holds the file can log in as that account, with no other proof. The key was pulled off a jump host, and that was enough to get into `ghost13`.
- **A key that the server still trusts stays dangerous.** The notes said `ghost13` *still* trusts this key, which means nobody removed it after the key leaked. In real systems, a leaked key has to be removed from the server's list of allowed keys, otherwise it keeps working.
- **The private key is never sent.** SSH uses it to prove ownership of the matching public key, so the secret stays on your machine. This is the reason key login is usually safer than typing a password.
- **Public and private keys have different jobs.** The `.pub` file can be shared. The file without `.pub` must stay secret. Mixing them up is the main mistake to avoid.
- **A passphrase would have helped.** A private key can be protected with a passphrase, so a stolen copy is useless without it. The notes say this key had none, so the copy taken from the jump host worked straight away.
- **Reading the notes first pays off.** `NOTES.txt` confirmed which account the key worked for before I tried it.
 
---
 
## Resources That Helped
 
- [`man ssh`](https://man7.org/linux/man-pages/man1/ssh.1.html)
- [`man ssh-keygen`](https://man7.org/linux/man-pages/man1/ssh-keygen.1.html)
- [`man sshd` (authorized keys)](https://man7.org/linux/man-pages/man8/sshd.8.html)
 
