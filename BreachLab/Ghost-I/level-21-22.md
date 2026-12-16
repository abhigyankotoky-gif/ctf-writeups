# Secrets in History — BreachLab Ghost Level 21 → 22
 
> **Platform:** BreachLab                                                               
> **Track:** Ghost                                                                      
> **Level:** 21 → 22                                                                
> **Challenge Name:** Secrets in History                                                    
> **Category:** Git Internals / Credential Leakage                                          
> **Points:** 66 pts + 8 First Blood Bonus                                                      
> **Date Completed:** 2026-12-16                                                
    
---
 
## Challenge Description
    
> A deploy repo pulled off an internal server.                                          
> Main is clean now. But a tagged release candidate                                     
> still carries the deploy key it once hardcoded.                                                             
 
**Goal:** Retrieve the password for ghost22                                     
**Connect:** `ssh ghost22@204.168.229.209 -p 2222`                                  
 
**Topics to read before:**
 
- Git (general)
- [`git log`](https://git-scm.com/docs/git-log)
- [`git tag`](https://git-scm.com/docs/git-tag)
- [`git reflog`](https://git-scm.com/docs/git-reflog)
- [GitHub: About secret scanning](https://docs.github.com/en/code-security/secret-scanning/about-secret-scanning)
 
---
 
## Walkthrough
 
The description tells us where to look and where not to look:
 
- **"Main is clean now"** — the current, latest version of the code has had the secret removed. Looking only at the files as they are today will not find it.
- **"A tagged release candidate still carries the deploy key"** — a **tag** in git is a fixed label pointing at one specific point in the project's history. Even though the secret is gone from the latest code, it still exists inside this older, tagged version.
- **"It once hardcoded"** — the key used to be written directly into a file, instead of being kept outside the code. Removing it from the latest version does not remove it from the history, because git keeps every past version.
 
### Step 1: Look at what we have
 
```bash
ls
```
 
```
repo
```
 
```bash
cd repo
ls -lha
```
 
```
total 48K
drwxr-xr-x 1 ghost21 ghost21 4.0K Dec 16 08:00 .
drwx------ 1 ghost21 ghost21 4.0K Dec 16 08:07 ..
-rw-r--r-- 1 ghost21 ghost21   76 Jun 22 13:41 .env.example
drwxr-xr-x 1 ghost21 ghost21 4.0K Dec 16 08:07 .git
-rw-r--r-- 1 ghost21 ghost21   11 Jun 22 13:41 .gitignore
-rw-r--r-- 1 ghost21 ghost21  135 Jun 22 13:41 README.md
```
 
So the repo has a normal git project layout: a `.git` folder (the actual history), a `.gitignore` (which is likely what keeps the real `.env` out of the repo), `.env.example`, and `README.md`. There is no `.env` file sitting here, which matches the README saying it is untracked.
 
Let's start with the README, since that is usually where a project explains itself:
 
```bash
cat README.md
```
 
```
# Ghost Deploy
 
Config lives in .env (untracked; see .env.example)
Releases are tagged - `git tag -l`. RC builds are never shipped.
```
 
This tells us two useful things:
 
- Real configuration lives in a `.env` file, which git does not track (so it should never appear in the project's history)
- Releases are marked with git tags, and we can list them with `git tag -l`. It also tells us that release candidate (RC) builds are never shipped
 
That last point is the key hint. "Never shipped" means RC builds don't go through the same release process as a real version, so whatever happened in that commit never had to pass the checks that would normally catch a mistake like a hardcoded key. Something that is kept clean on purpose (`main`) and something that is explicitly described as never going out the door are not held to the same standard, and the RC tag was the obvious place where a shortcut might have been taken and left behind.
 
### Step 2: Find the tagged release
 
```bash
git tag -l
```
 
```
v1.4.0-rc1
```
 
One tag: an RC build. This matches the description exactly, since it names a "tagged release candidate".
 
### Step 3: Check the template for the real config
 
```bash
cat ./.env.example
```
 
```
# Ghost Deploy Config (template)
GHOST_DEPLOY_KEY=__SET_IN_CI__
REGION=eu-1
```
 
This is only a template, so the real key should never be here. It shows `__SET_IN_CI__`, which means the value is normally filled in by the deployment pipeline, not written in the repo. This also tells us the exact name of the variable we are looking for: `GHOST_DEPLOY_KEY`.
 
### Step 4: Look inside the tagged release
 
The README told us RC builds are never shipped, which is why I expected the tag to still hold something it shouldn't.
 
At this point there were two ways to look at the tagged commit: `git show v1.4.0-rc1`, which shows one specific commit in full, or `git log -p`, which walks through a range of commits with their changes. Since `git tag -l` had already given us exactly one tag, and we only needed to look at that single point in history rather than a whole range of commits, `git show` was the more direct tool for the job. We look at the full contents of that point in history with it:
 
```bash
git show v1.4.0-rc1
```
 
```
tag v1.4.0-rc1
Tagger: KAEL <kael@ghost>
Date:   Mon Jun 22 13:41:54 2026 +0000
 
release candidate 1.4.0-rc1 (do not ship)
 
commit 3e1c99f798f87e9d860eecbd474b72bd079f7a4d (tag: v1.4.0-rc1)
Author: KAEL <kael@ghost>
Date:   Mon Jun 22 13:41:54 2026 +0000
 
    rc: hardcode deploy key so CI can ship 1.4.0
 
diff --git a/.env b/.env
new file mode 100644
index 0000000..773f8dd
--- /dev/null
+++ b/.env
@@ -0,0 +1,3 @@
+GHOST_DEPLOY_KEY=[REDACTED]
+REGION=eu-1
+DEBUG=true
```
 
This command shows the commit that the tag points to: who made it, when, and exactly what changed. The tag message itself says "do not ship", and the commit message says "hardcode deploy key so CI can ship 1.4.0", which confirms exactly what the README's hint pointed to. The diff shows a `.env` file was added in this one commit, something that should never happen given the README says `.env` is meant to be untracked, and it contains a real value for `GHOST_DEPLOY_KEY` instead of the `__SET_IN_CI__` placeholder. That value is the password for `ghost22`.
 
---
 
## Flag / Answer
 
```
ghost22 credential: [stored locally]
```
 
---
 
## Concepts Used
 
| Concept | What It Is | Why It Mattered Here |
|---|---|---|
| Git history | Every past version of a project, kept even after files change or are removed | The secret was gone from the current code, but still existed in an old, tagged commit |
| Git tag | A fixed label pointing at one specific commit, usually used to mark a release | Pointed us straight at the one version of the code that still had the key |
| `git tag -l` | Lists all tags in the repository | Found the single tagged release, `v1.4.0-rc1` |
| `git show <tag>` | Shows the full commit a tag points to, including the exact changes it made | Revealed the file contents at that point in history, including the hardcoded key |
| `.env` file | A file for configuration, usually kept out of version control | Showed where the real key was supposed to live, separate from the code |
| `.env.example` | A template version of `.env`, safe to commit since it has no real secrets | Gave us the variable name (`GHOST_DEPLOY_KEY`) to look for in the tagged commit |
| Hardcoded secret | A password or key typed directly into source code, instead of kept outside it | The core problem. Once committed, a hardcoded secret stays in history even after it is removed from later code |
 
---
 
## What I Learned
 
- **Deleting a secret from the latest code does not delete it from history.** Git keeps every version a project has ever had, so "main is clean now" was never the whole story. The key was still reachable through the tag.
- **Tags are a direct route into old history.** Instead of searching through every past commit, `git tag -l` pointed straight at the one version worth checking.
- **Read the project's own documentation first.** The README told me where the real config was supposed to live, and that releases were tracked with tags. That saved time compared to guessing where to look.
- **A template file can reveal what to search for.** `.env.example` had no real secret, but the variable name `GHOST_DEPLOY_KEY` told me exactly what to look for once I was inside the tagged commit.
- **`git reflog` wasn't needed here.** It is for finding commits that are no longer reachable from any branch or tag, such as something removed after a reset or a force-push. Our secret was still reachable through a tag that `git tag -l` found directly, so there was no "lost" history to recover.
- **This is why secret scanning exists.** Services like GitHub's secret scanning (listed as a topic for this level) exist because this exact mistake, a key committed and then "removed" later, happens often in real repositories. Once a secret is pushed, the only fully safe fix is to treat it as leaked and replace it, not just delete it from the latest commit.
 
---
 
## Resources That Helped
 
- [`git log`](https://git-scm.com/docs/git-log)
- [`git tag`](https://git-scm.com/docs/git-tag)
- [`git reflog`](https://git-scm.com/docs/git-reflog)
- [`git show`](https://git-scm.com/docs/git-show)
- [GitHub: About secret scanning](https://docs.github.com/en/code-security/secret-scanning/about-secret-scanning)
 