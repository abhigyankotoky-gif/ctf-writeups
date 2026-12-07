# Access Denied — BreachLab Ghost Level 3 → 4

> **Platform:** BreachLab                                          
> **Track:** Ghost                                                  
> **Level:** 3 → 4                                                 
> **Challenge Name:** Access Denied                                
> **Category:** Forensics / Access Control & Group Permissions           
> **Points:** 16 pts + 3 First Blood Bonus                           
> **Date Completed:** 2026-12-08

---

## Challenge Description

> KAEL structured his storage by access level.                     
> Not everything is readable by everyone.                          
> Know who you are. Know what you can reach.                           

**Goal:** Retrieve the password for ghost4
**Connect:** `ssh ghost4@204.168.229.209 -p 2222`

**Topics to read before:** `id`, `find`, `chmod`

---

## Walkthrough

Start by checking what's in the home directory, including hidden files:

```bash
ls -la
```

Besides the system files, there's one file of interest:

```
map.txt
```

```bash
cat map.txt
```

```
KAEL'S STORAGE LAYOUT
=====================
Recovered from workstation. Partially redacted.
/var/intel/public/ - world readable
/var/intel/ops/ - restricted
/var/intel/archive - root only
Access follows the group scheme. The kernel will tell you what you are, if you ask it.
-KAEL
```

This gives us a map of the directories and who can access them. The key hint is that access follows the **group scheme**, so group membership matters more than the user ID. To see our groups, we ask the kernel:

```bash
id
```

```
uid=5003(ghost3) gid=5003(ghost3) groups=5003(ghost3),5010(analysts),5024(ghost-players)
```

Our primary group is `5003`, and we also belong to `5010` (analysts) and `5024` (ghost-players). Next, we search each directory for files owned by each group, starting with our primary group:

```bash
find /var/intel/public -group 5003
find /var/intel/ops -group 5003
find /var/intel/archive -group 5003
```

The first two return nothing, and `archive` returns `Permission denied` because it's root only. Next, we try the analysts group:

```bash
find /var/intel/public -group 5010
find /var/intel/ops -group 5010
find /var/intel/archive -group 5010
```

`public` returns nothing, `archive` is still root only, but `/var/intel/ops` returns two files:

```
/var/intel/ops/operative_list.txt
/var/intel/ops/access_codes.dat
```

Opening the operative list first:

```bash
cat /var/intel/ops/operative_list.txt
```

```
INDEX OF ACTIVE OPERATIONS
Classification: Analyst Only

See access_codes.dat for current credentials
```

The file points directly to `access_codes.dat`, so we read it:

```bash
cat /var/intel/ops/access_codes.dat
```

This gives us the password for ghost4.

---

## Flag / Answer

```
ghost4 password: [stored locally]
```

---

## Concepts Used

| Concept | What It Is | Why It Mattered Here |
|---|---|---|
| `ls -la` | Lists all entries, including hidden ones, in long format | Confirmed `map.txt` was the only non-system file in the home directory |
| `cat` | Displays file contents | Read the storage map, the operative list, and the credentials file |
| `id` | Prints the user ID, primary group, and supplementary groups | Revealed group `5010` (analysts), which was the key to the restricted directory |
| Unix group permissions | Access is granted based on group membership, not just the user | KAEL's note said "access follows the group scheme," which pointed to group-based searching |
| `find -group` | Searches a directory tree for files owned by a specific group | Located the two files in `/var/intel/ops` that belonged to the analysts group |
| Permission denied as information | An error can show that a location exists but is restricted | The `archive` directory was root only, so it was ruled out and not worth more effort |

---

## What I Learned

This level was about thinking in terms of identity and access rather than just file names. Running `id` showed that my user was not the only thing that determined access. My group memberships were what mattered. KAEL's hint pointed toward the group-based approach, so I searched by group instead of by user.

The other lesson was that `Permission denied` is useful information. It tells you a location exists and is locked down, which means it's worth checking whether another group you belong to has access. Each denied directory narrowed the search until only the analysts group path was left.

---

## Resources That Helped

- [`man id`](https://man7.org/linux/man-pages/man1/id.1.html)
- [`man find`](https://man7.org/linux/man-pages/man1/find.1.html)
- [`man chmod`](https://man7.org/linux/man-pages/man1/chmod.1.html)
- [Unix file permissions overview](https://en.wikipedia.org/wiki/File-system_permissions)
