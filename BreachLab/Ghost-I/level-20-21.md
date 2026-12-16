# Cron Discovery — BreachLab Ghost Level 20 → 21
 
> **Platform:** BreachLab                                                       
> **Track:** Ghost                                                              
> **Level:** 20 → 21                                                                        
> **Challenge Name:** Cron Discovery                                                            
> **Category:** Scheduled Tasks / Race Condition                                        
> **Points:** 63 pts + 8 First Blood Bonus                                      
> **Date Completed:** 2026-12-16                                                
 
---
 
## Challenge Description
 
> Something runs on a schedule as root. Find what.                                  
> Find where it writes. Find what it reads.                                     
> Scheduled tasks live in specific corners in /etc.                                     
 
**Goal:** Retrieve the password for ghost21                                         
**Connect:** `ssh ghost21@204.168.229.209 -p 2222`                                          
 
**Topics to read before:**
 
- [`cron` manual page](https://man7.org/linux/man-pages/man8/cron.8.html)
- [`crontab` file format](https://man7.org/linux/man-pages/man5/crontab.5.html)
- [GTFOBins: crontab](https://gtfobins.org/gtfobins/crontab/)
 
---
 
## Walkthrough
 
The description gives the task as three steps, in order:
 
- **"Something runs on a schedule as root. Find what."** — **cron** is the Linux service that runs commands on a schedule. We need to find the scheduled job that runs as `root`.
- **"Find where it writes. Find what it reads."** — once we find the job, we read what it does: what file it reads from, and what file it writes to.
- **"Scheduled tasks live in specific corners in /etc."** — this points us to where cron jobs are stored, instead of searching the whole system.
 
### Step 1: Find the scheduled job
 
Cron jobs that apply to the whole system, rather than to one user, are commonly stored under `/etc/cron.d`. We look there for files owned by `root`:
 
```bash
find /etc/cron.d -user root
```
 
- `find /etc/cron.d` — search only inside this folder, since that is one of the "specific corners" the description points to
- `-user root` — only show files owned by the user `root`
 
This returns one file:
 
```
/etc/cron.d/ghost-level20
```
 
Let's read it:
 
```bash
cat /etc/cron.d/ghost-level20
```
 
```
* * * * * root /opt/ghost-cron/job.sh
```
 
This is a crontab line. The five stars are the schedule (in this case, "every minute"), `root` is the user the job runs as, and `/opt/ghost-cron/job.sh` is the script that gets run.
 
### Step 2: Read the script
 
```bash
cat /opt/ghost-cron/job.sh
```
 
```bash
#!/bin/bash
cat /etc/ghost-cron-secret > /var/tmp/ghost-cron-output 2>/dev/null
sleep 2
rm -f /var/tmp/ghost-cron-output
```
 
Reading it line by line:
 
- It reads a file we are not allowed to read directly, `/etc/ghost-cron-secret`, and copies its contents into `/var/tmp/ghost-cron-output`
- `/var/tmp` is a folder that any user can read from, so for as long as that output file exists, we can read it too
- `sleep 2` pauses for **2 seconds**, so the file stays there briefly
- `rm -f` then deletes the file, closing the window
 
So every minute, this script copies the secret into a place we can read, leaves it there for 2 seconds, and removes it. This is a **race condition**: a short window where something that should stay protected is briefly exposed, and the only way in is to be checking at the right moment.
 
### Step 3: Catch the file while it exists
 
Since the job runs once a minute and the file only lasts 2 seconds, checking by hand would mean watching a clock and guessing. Instead, we write a loop that checks constantly, so it catches the file the instant it appears:
 
```bash
while true; do
    if cat /var/tmp/ghost-cron-output 2>/dev/null; then
        break
    fi
    sleep 0.05
done
```
 
Going through it:
 
- **`while true; do ... done`** — repeats the loop forever, until something inside it stops it
- **`cat /var/tmp/ghost-cron-output 2>/dev/null`** — tries to read the file. `2>/dev/null` hides the error message for every time the file doesn't exist yet
- **`if ... ; then break; fi`** — `cat` succeeds only when the file exists and can be read. When that happens, its contents are printed, and `break` ends the loop
- **`sleep 0.05`** — waits a twentieth of a second before trying again, so the loop doesn't run as fast as the machine allows
 
I ran this loop once and left it running. Because it checks every 0.05 seconds, it was far faster than the once-a-minute cron job, so it was always ready for the next run. After about 10 seconds, the cron job ran, the file appeared, the loop caught it on one of its checks, and the password for `ghost21` appeared on my screen.
 
---
 
## Flag / Answer
 
```
ghost21 credential: [stored locally]
```
 
---
 
## Concepts Used
 
| Concept | What It Is | Why It Mattered Here |
|---|---|---|
| cron | A Linux service that runs commands on a fixed schedule | Ran the script every minute as `root`, which is why the file kept reappearing |
| `/etc/cron.d` | A folder for system-wide cron jobs, each in its own file | Found the job without searching the entire system |
| Crontab line (`* * * * * root ...`) | The format cron uses: schedule, user, then command | Told us the job ran every minute, as `root`, and which script it ran |
| `find -user` | Filters `find` results by file owner | Picked out only the cron files owned by `root` |
| Race condition | A short window where timing, not permission, decides whether an action succeeds | The whole vulnerability. The secret was briefly in a readable place, and only timing stood in the way |
| World-readable path (`/var/tmp`) | A location any user can read from | Meant that for 2 seconds, anyone could read what the script wrote there |
| `while true` loop | Repeats forever until stopped from inside | Kept checking for the file far faster than a human could |
| `sleep` (inside a loop) | Pauses between checks | Slowed the loop down slightly, instead of hammering the file system nonstop |
 
---
 
## What I Learned
 
- **A secret is only as protected as its weakest moment.** `/etc/ghost-cron-secret` itself may have been locked down, but the script copied it into a readable folder, even briefly. A protection that holds almost all the time still fails if there is any window where it doesn't.
- **Find the job before trying to exploit it.** Reading the crontab file and the script told me exactly what it did and how long the file would exist. Writing the catching loop without reading the script first would have been a guess about timing.
- **A race condition turns timing into the attack.** Nothing here needed a password or a trick. The only requirement was to be checking constantly enough to be present during a 2-second window that repeats every minute.
- **A fast loop beats a slow human.** Watching a clock and running `cat` by hand would have meant trying to time a 2-second window by eye. A loop checking every 0.05 seconds does not need to guess.
- **`/etc/cron.d` is worth checking early.** When a level or a real system hints at scheduled tasks, this folder is one of the first places to look, since it is where system-wide jobs are usually declared.
- **Not every listed topic applies to every level.** I checked the GTFOBins entry for `crontab`, since it was listed as a topic, but it covers abusing `crontab` command privileges, which was not the issue here. The vulnerability in this level was the race condition in the script's timing, not a privilege escalation through the `crontab` command itself.
 
---
 
## Resources That Helped
 
- [`man cron`](https://man7.org/linux/man-pages/man8/cron.8.html)
- [`man crontab` (file format)](https://man7.org/linux/man-pages/man5/crontab.5.html)
- [GTFOBins: crontab](https://gtfobins.org/gtfobins/crontab/)
- [`man find`](https://man7.org/linux/man-pages/man1/find.1.html)
 