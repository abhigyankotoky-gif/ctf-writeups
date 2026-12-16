# No Shell for You — BreachLab Ghost Level 17 → 18
 
> **Platform:** BreachLab                                                       
> **Track:** Ghost                                                              
> **Level:** 17 → 18                                                            
> **Challenge Name:** No Shell for You                                                        
> **Category:** SSH Remote Command Execution                                    
> **Points:** 54 pts + 8 First Blood Bonus                                      
> **Date Completed:** 2026-12-16                                                    
 
---
 
## Challenge Description
 
> This is an automated relay account. It has no interactive shell                   
> but it still runs one-off commands sent over SSH.                                       
> Make it hand you the next operative's credentials without ever opening a prompt here.                                                                     
 
**Goal:** Retrieve the password for ghost18                                         
**Connect:** `ssh ghost18@204.168.229.209 -p 2222`                                  
 
```
Connection closed.                                                              
```
 
**Topics to read before:** `ssh`, `man`                                             
 
---
 
## Walkthrough
 
The description tells us two things about this account:
 
- **"No interactive shell"** — if we log in the normal way, we never get a prompt to type commands into. The connection closes straight away with a `Connection closed.` message.
- **"It still runs one-off commands sent over SSH"** — the account does not allow a shell, but it will still run a single command if we send one along with the connection.
 
So the plan is to skip the interactive login completely, and pass each command to the server as part of the `ssh` command itself.
 
I learned how to do this from the manual page, which is why `man` is one of the topics. Running `man ssh` shows that the command takes an optional command at the end, written in its usage line as `ssh [options] destination [command [argument ...]]`. If a command is given, SSH runs it on the remote machine instead of opening a shell. In practice the format is:
 
```
ssh user@host -p PORT command
```
 
SSH connects, runs that one command on the remote machine, prints the output on our screen, and closes. There is no prompt in between. This also matches the goal: *"without ever opening a prompt here"*.
 
### Step 1: See what is in the home directory
 
Same opening move as always, but this time `ls` is sent as part of the SSH command:
 
```bash
ssh ghost17@204.168.229.209 -p 2222 ls
```
 
SSH asks for the password for `ghost17`, which is the credential from the previous level. After we enter it, the command runs and prints one file:
 
```
handoff
```
 
### Step 2: Read the file
 
The name `handoff` fits the level's story about passing along the next operative's credentials. Let's read it the same way, with `cat` as the remote command:
 
```bash
ssh ghost17@204.168.229.209 -p 2222 cat handoff
```
 
SSH asks for the password again, because this is a new connection. The output is the password for `ghost18`.
 
> **Optional shortcut:** you can send several commands in one connection by putting them in quotes, for example `ssh ghost17@204.168.229.209 -p 2222 "ls; cat handoff"`. The quotes stop your own terminal from reading the `;` itself. This asks for the password only once. I did not use it in this level, because I did the two steps separately.
 
---
 
## Flag / Answer
 
```
ghost18 credential: [stored locally]
```
 
---
 
## Concepts Used
 
| Concept | What It Is | Why It Mattered Here |
|---|---|---|
| Interactive shell | A prompt where you type commands one after another | The account did not allow one. A normal login closed immediately |
| Remote command execution (`ssh user@host command`) | Sends one command over SSH, runs it on the server, and prints the output | The way around the missing shell. Each command was sent as part of the SSH call |
| `ls` | Lists files in the current directory | Found the single file, `handoff` |
| `cat` | Prints the contents of a file | Read `handoff`, which held the next credential |
| Authentication per connection | Each SSH connection asks for the password again | Explains why the password was requested for both `ls` and `cat` |
| `man` (manual pages) | The built-in documentation for a command | Where I learned that `ssh` accepts a command at the end. It also explained what that does |
| Relay account | An automated account used to pass data between systems | The setting of the level. It exists to hand over credentials without a person logging in |
 
---
 
## What I Learned
 
- **No shell does not mean no access.** The account blocked the interactive prompt, but it still ran any command we sent. A restriction that only blocks the prompt, and not the commands, protects very little.
- **SSH can run a command without logging in interactively.** Adding the command to the end of the `ssh` call is all it takes, and this is the same method automated systems use to run jobs on other machines.
- **The manual page had the answer.** I did not need a guide or a hint. `man ssh` described the exact format, and reading the usage line carefully was enough. When a level lists `man` as a topic, it is worth taking literally.
- **Each command is a separate connection.** The password is asked every time, since there is no session to stay logged into. This is the main inconvenience, and sending several commands together in quotes removes it.
- **Read the story for the next step.** The task was to get the next operative's credentials, and the one file in the directory was called `handoff`. Both pointed to the same place.
- **For a real system, the limit has to be on the commands.** To lock an account down properly, the server has to restrict which commands can run, not just whether a shell is available. Here nothing stopped `cat`, so reading a file was easy.
 
---
 
## Resources That Helped
 
- [`man ssh`](https://man7.org/linux/man-pages/man1/ssh.1.html) — where I learned the `ssh user@host command` format
- [`man cat`](https://man7.org/linux/man-pages/man1/cat.1.html)
- [OpenSSH: Executing a remote command](https://www.openssh.com/manual.html)
 