# Piece by Piece — BreachLab Ghost Level 19 → 20
 
> **Platform:** BreachLab                                                       
> **Track:** Ghost                                                              
> **Level:** 19 → 20                                                                        
> **Challenge Name:** Your First Script                                             
> **Category:** Bash Scripting / Service Automation                             
> **Points:** 60 pts + 8 First Blood Bonus                                      
> **Date Completed:** 2026-12-16                                                
 
---
 
## Challenge Description
 
> A service on port 30003 hands out the next credential one piece at a time, by index.                                                                      
> Don't fetch them by hand — write a loop to collect and reassemble.                        
 
**Goal:** Retrieve the password for ghost20                                     
**Connect:** `ssh ghost20@204.168.229.209 -p 2222`                                      
 
**Topics to read before:**
 
- [Bash Beginners Guide: the `for` command](https://tldp.org/LDP/Bash-Beginners-Guide/html/sect_09_01.html)
- [Advanced Bash-Scripting Guide: loops](https://tldp.org/LDP/abs/html/loops1.html)
- [`nc` manual page (OpenBSD)](https://man.openbsd.org/nc)
 
---
 
## Walkthrough
 
The description tells us what the service does and how we are expected to solve it:
 
- **"Hands out the next credential one piece at a time, by index"** — the service does not give the whole password at once. We ask for piece number 0, piece number 1, and so on, and each answer is a small part of the password.
- **"Don't fetch them by hand"** — doing this manually would take dozens of commands, and one typo would ruin the result. This is a job for automation.
- **"Write a loop to collect and reassemble"** — a loop repeats the same request with a different index each time, and we join the pieces together at the end.
 
So the plan has three steps: find out how to talk to the service, find out how many pieces there are, and write a loop that collects them all.
 
### Step 1: Find out how the service wants to be asked
 
The service listens on port 30003 on this machine. We connect with `nc` (netcat), which sends text to a port and prints the reply. First we send our current credential (the one for `ghost19`) with nothing else, just to see what happens:
 
```bash
printf "<ghost19_credential> \n" | nc localhost 30003
```
 
- `printf` — prints the text we give it, with `\n` meaning "press Enter at the end"
- `|` — a pipe, which sends that text into the next command
- `nc localhost 30003` — connects to port 30003 on this same machine (`localhost` is another name for `127.0.0.1`) and sends the text
 
The service does not give us a piece, but it tells us the format it expects:
 
```
Format: <password> <index|count> (index is 0-based; ask 'count' for how many pieces)
```
 
Reading this line carefully:
 
- Every request is the **password, then a space, then either an index or the word `count`**
- **The index is 0-based**, which means counting starts at 0, not 1. The first piece is index 0
- **Asking for `count`** tells us how many pieces there are
 
### Step 2: Ask how many pieces there are
 
We need to know where to stop the loop, so we ask for the count:
 
```bash
printf "<ghost19_credential> count\n" | nc localhost 30003
```
 
```
26
```
 
There are **26 pieces**. Because the index starts at 0, the pieces are numbered **0 to 25**. This is a common place for mistakes: a loop from 1 to 26 would miss the first piece and ask for one that doesn't exist.
 
### Step 3: Write the loop
 
Now we automate the request. The script asks for each index in turn, cleans up the answer, and adds it to a growing result:
 
```bash
pass="<ghost19_credential>"
result=""
for i in $(seq 0 25); do
    piece=$( (printf "$pass $i\n"; sleep 0.3) | nc localhost 30003 | tr -d '\n\r ')
    result="$result$piece"
done
echo "$result"
```
 
Going through it line by line:
 
- **`pass="<ghost19_credential>"`** — stores our credential in a variable, so we don't type it again in each request
- **`result=""`** — creates an empty string that will hold the finished password
- **`for i in $(seq 0 25); do`** — repeats the commands below once for each number from 0 to 25. `seq 0 25` prints those numbers, and `i` takes each value in turn
- **`printf "$pass $i\n"`** — builds the request in the format the service expects, for example `<credential> 7`
- **`sleep 0.3`** — waits a third of a second before the input ends. Without a pause, `nc` can close the connection before the service has had time to reply. This is my reading of why it is there
- **`( ... ; ... )`** — the round brackets group the `printf` and the `sleep` so that both feed into `nc`
- **`| nc localhost 30003`** — sends the request and prints the reply
- **`| tr -d '\n\r '`** — deletes any new lines, carriage returns, and spaces from the reply, so that each piece is just the text itself
- **`piece=$( ... )`** — saves the cleaned piece in a variable
- **`result="$result$piece"`** — adds the new piece to the end of the result
- **`done`** — marks the end of the loop
- **`echo "$result"`** — prints the full password, once all 26 pieces are collected
 
When it finishes, the script prints the password for `ghost20`.
 
### A cleaner version of the same script
 
The script above is what I ran, and it worked. It has two weak spots, and both are easy to fix:
 
- **The number `25` is typed in by hand.** If the service ever had a different number of pieces, the script would collect the wrong amount. Better to let the script ask the service for the count.
- **`printf "$pass $i\n"` puts the password inside the format text.** If the password contained a `%` character, `printf` would read it as a formatting code and the request would break. Using `printf '%s %s\n' "$pass" "$i"` treats the password and the index as plain values.
 
Here is the script with both fixes:
 
```bash
pass="<ghost19_credential>"
count=$(printf '%s count\n' "$pass" | nc localhost 30003 | tr -d '\n\r ')
result=""
for i in $(seq 0 $((count - 1))); do
    piece=$( (printf '%s %s\n' "$pass" "$i"; sleep 0.3) | nc localhost 30003 | tr -d '\n\r ')
    result="$result$piece"
done
echo "$result"
```
 
What changed:
 
- **`count=$( ... )`** — asks the service for the number of pieces and saves it, which is the same request as in Step 2, now done inside the script
- **`$((count - 1))`** — does the arithmetic. With 26 pieces, the last index is 25, so the loop runs from 0 to `count - 1`. This keeps the 0-based counting correct without typing a number
- **`printf '%s %s\n' "$pass" "$i"`** — builds the same request as before, in the safer way
 
The logic of the loop is the same, and it prints the same result. This cleaner version is not the one I ran on the BreachLab box. The first version had already solved the level.
 
---
 
## Flag / Answer
 
```
ghost20 credential: [stored locally]
```
 
---
 
## Concepts Used
 
| Concept | What It Is | Why It Mattered Here |
|---|---|---|
| `for` loop | Repeats a set of commands for each value in a list | The core of the level. It requested every piece without typing 26 commands |
| `seq` | Prints a sequence of numbers | Supplied the indexes 0 to 25 for the loop |
| 0-based index | Counting that starts at 0, not 1 | The service numbered pieces from 0, so 26 pieces meant indexes 0 to 25 |
| Variables (`pass`, `result`, `piece`, `i`) | Named places to store text | Held the credential, the growing result, each piece, and the loop counter |
| `printf` | Prints formatted text | Built each request in the exact format the service wanted |
| Pipe (`\|`) | Sends the output of one command into another | Connected `printf`, `nc`, and `tr` into one chain |
| `nc` (netcat) | A raw TCP client that sends and receives text | Talked to the service on port 30003 |
| `localhost` | A name for the machine you are on (same as `127.0.0.1`) | Let us reach the service from inside the box |
| `tr -d` | Deletes the listed characters from its input | Stripped new lines and spaces from each piece so they joined cleanly |
| Command substitution (`$( ... )`) | Runs a command and uses its output as a value | Saved each service reply into a variable |
| Arithmetic (`$(( ... ))`) | Calculates a number inside the shell | Turned the count (26) into the last index (25), so the loop needs no typed-in number |
| `sleep` | Pauses for a set time | Gave the service time to answer before `nc` closed the connection |
 
---
 
## What I Learned
 
- **A loop turns many manual steps into one command.** Fetching 26 pieces by hand would have been slow and easy to get wrong. The loop did it in a fraction of a second, and it would work the same for 260 pieces.
- **Ask the service before you write the script.** Sending a plain request first showed me the format, and asking for `count` told me how many times to loop. Writing the loop without those two answers would have been a guess.
- **0-based counting is a common source of mistakes.** With 26 pieces, the indexes run from 0 to 25. Writing `seq 1 26` instead would have missed the first piece and sent one request too many.
- **Clean up the output before joining it.** Without `tr -d`, each piece would have carried a new line, and the password would have come out split across lines. Small details in the output matter once you combine many results.
- **Build it in small steps.** I tested the request by hand first, then the count, and then put them in a loop. Each step was checked before the next one, so any problem would have been easy to find.
- **A hard-coded number is a weakness.** My first script only worked because I typed `25`. If the service changed the number of pieces, it would break. The cleaner version asks the service for the count and calculates the last index from it, which removes that risk.
- **Keep credentials out of your scripts.** The password sits in a variable in the script and in the shell history. That is fine for a challenge, but real scripts should read secrets from somewhere safer.
 
---
 
## Resources That Helped
 
- [Bash Beginners Guide: the `for` command](https://tldp.org/LDP/Bash-Beginners-Guide/html/sect_09_01.html)
- [Advanced Bash-Scripting Guide: loops](https://tldp.org/LDP/abs/html/loops1.html)
- [`nc` manual page (OpenBSD)](https://man.openbsd.org/nc)
- [`man seq`](https://man7.org/linux/man-pages/man1/seq.1.html)
- [`man tr`](https://man7.org/linux/man-pages/man1/tr.1.html)
 