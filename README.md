# CTF Writeups

Personal archive of CTF challenge writeups. Every entry includes full solution walkthrough, dead ends, and what I actually learned — not just the flag.

---

## Platforms

| Platform | Focus Area | Status |
|----------|-----------|--------|
| [OverTheWire — Bandit](./OverTheWire/Bandit/) | Linux, Shell, SSH | In Progress |
| [PicoCTF](./PicoCTF/) | Multi-category | In Progress |
| [BreachLab Ghost-I](./BreachLab/Ghost-I/) | Forensics, Access Control | In Progress |

---

## Repository Structure

```
ctf-writeups/
├── README.md
│
├── OverTheWire/
│   └── Bandit/
│       ├── README.md         ← Index + progress tracker
│       ├── level-00-01.md
│       └── ...
│
├── PicoCTF/
│   ├── README.md
│   ├── Cryptography/
│   ├── Web-Exploitation/
│   ├── Forensics/
│   ├── Reverse-Engineering/
│   ├── Binary-Exploitation/
│   └── General-Skills/
│
└── BreachLab/
    └── Ghost/
        ├── README.md
        ├── _TEMPLATE.md
        ├── level-00-01.md
        ├── level-01-02.md
        ├── level-02-03.md
        ├── level-03-04.md
        └── level-04-05.md
```

---

## Writeup Philosophy

Each writeup covers:
- What I observed and how I approached it
- Commands used, with explanations (not just dumps)
- Dead ends and wrong turns — the part most writeups skip
- What the challenge actually taught me

---

## Progress

### BreachLab — Ghost-I

| Level | Completed | Notes |
|-------|-----------|-------|
| 0 → 1 | ✅ | Passive recon, basic filesystem navigation |
| 1 → 2 | ✅ | Shell quoting — `-`, `--help`, and space-containing filenames |
| 2 → 3 | ✅ | Hidden dotfiles/directories — forensics-style enumeration past a normal `ls` |
| 3 → 4 | ✅ | Group-based access control — using `id` and `find -group` to locate files readable by an analysts group |
| 4 → 5 | ✅ | Usage of grep — using `grep` sift out the file with different format content in the logs |
| 5 → 6 | ✅ | Usage of nmap and nc — using `nmap` to sniff out open ports and `nc` to communicate with services running on those ports |
| 6 → 7 | ✅ | Usage of env and base64 - using `env` to find hidden base64 encoded credentials and decode them with `base64`|
| 7 → 8 | ✅ | Usage of hexdump and base64 encoding - using `xxd` and `base64` to get the original credential back from double layer encoding|
| 8 → 9 | ✅ | Sniffing out running processes and using `ps` and `/proc` to find the hidden credential|
| 9 → 10 | ✅ | Digging through a crashed program's core dump with `strings` and `grep` to pull out the leaked token |
| 10 → 11 | ✅ | Finding the one token that appears only once in a log full of duplicates using `sort` and `uniq -u` |
| 11 → 12 | ✅ | Peeling a three-layer bundle (tar, xz, gzip) one format at a time, using `file` to identify each layer before unpacking |
| 12 → 13 | ✅ | Logging in as ghost13 with a leaked private key found in a `loot` folder, using `ssh -i` and public-key authentication |
| 13 → 14 | ✅ | Trading the current credential for the next one by talking to a broker service on TCP port 41310 with `nc` |
| 14 → 15 | ✅ | Trading the current credential for the next one over an encrypted TLS connection on TCP port 41311 using `openssl s_client` |
| 15 → 16 | ✅ | Scanning a range of 501 ports with `nc -zv` to find the one open service, then reaching it over TLS with `openssl s_client` |
| 16 → 17 | ✅ | Comparing two daily snapshots of a host's authorized credentials with `diff` to find the one line that changed overnight |
| 17 → 18 | ✅ | Getting past an account with no shell by sending one-off commands straight through `ssh user@host command` |
| 18 → 19 | ✅ | Finding a setuid program owned by another user with `find -perm -4000`, then running it so it reads ghost19's credential for me |
| 19 → 20 | ✅ | Writing my first bash loop to collect 26 password pieces from a service on port 30003 by index, and joining them into the credential |
| 20 → 21 | ✅ | Finding a root cron job that briefly wrote a secret to a world-readable path, then catching it with a fast polling loop |
| 21 → 22 | ✅ | Finding a deploy key hardcoded in a tagged release candidate, still readable in git history with `git show` even after main was cleaned up |
| 22 | ✅ | Recovering three shards with three different techniques from the track, binary extraction, base64, and a setuid helper, and submitting them to the graduation gatekeeper |
---

## How I Use This

- **During a challenge:** I take rough notes in a scratch file
- **Right after solving:** I write the full writeup while it's fresh
- **For review:** I re-read old writeups before trying similar challenges elsewhere

