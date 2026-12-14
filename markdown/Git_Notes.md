# Git Notes - Expanded Edition

> **Git Architecture, Branching, Rebase, Reflog Recovery, Worktrees & Workflows**  
> Source PDF: [`Git_Notes_Expanded.pdf`](../Git_Notes_Expanded.pdf) · **Pages:** 42 · **Keywords:** Git, Version Control, Rebase, Cherry-Pick, Reflog, Bisect, Worktree, GitHub Flow, Hooks

## Table of Contents

- [Page 1 — What Is Git & Snapshot Model](#page-1--what-is-git--snapshot-model)
- [Page 2 — Install & Global Configuration](#page-2--install--global-configuration)
- [Page 3 — The 3 Areas Architecture](#page-3--the-3-areas-architecture)
- [Page 4 — Init, Clone, Status, Add & Commit](#page-4--init-clone-status-add--commit)
- [Page 5 — Reading History, Switch & Restore](#page-5--reading-history-switch--restore)
- [Page 6 — .gitignore Rules & Stop Tracking](#page-6--gitignore-rules--stop-tracking)
- [Page 7 — Git Interactive Hunk Staging](#page-7--git-interactive-hunk-staging)
- [Page 8 — Git Inspecting Diffs](#page-8--git-inspecting-diffs)
- [Page 9 — Git Branches & HEAD Pointer](#page-9--git-branches--head-pointer)
- [Page 10 — Git Merging Strategies](#page-10--git-merging-strategies)
- [Page 11 — Git Resolving Merge Conflicts](#page-11--git-resolving-merge-conflicts)
- [Page 12 — Git Remotes: Fetch vs Pull](#page-12--git-remotes-fetch-vs-pull)
- [Page 13 — Git Pushing Safely](#page-13--git-pushing-safely)
- [Page 14 — Git Fork & Upstream Workflow](#page-14--git-fork--upstream-workflow)
- [Page 15 — Git Undo Decision Matrix](#page-15--git-undo-decision-matrix)
- [Page 16 — Git Reset: Soft, Mixed & Hard](#page-16--git-reset-soft-mixed--hard)
- [Page 17 — Git Revert: Public History Undo](#page-17--git-revert-public-history-undo)
- [Page 18 — Git Reflog: Time Machine](#page-18--git-reflog-time-machine)
- [Page 19 — Git Stash Mastery](#page-19--git-stash-mastery)
- [Page 20 — Git Cherry-Pick Selective Commits](#page-20--git-cherry-pick-selective-commits)
- [Page 21 — Git Rebase & --onto Diagrams](#page-21--git-rebase----onto-diagrams)
- [Page 22 — Git Interactive Rebase](#page-22--git-interactive-rebase)
- [Page 23 — Git Bisect: Bug Search](#page-23--git-bisect-bug-search)
- [Page 24 — Git Blame & Pickaxe Search](#page-24--git-blame--pickaxe-search)
- [Page 25 — Git Worktree Parallel Branches](#page-25--git-worktree-parallel-branches)
- [Page 26 — Git Tags & Releases](#page-26--git-tags--releases)
- [Page 27 — Git Conventional Commits & Hygiene](#page-27--git-conventional-commits--hygiene)
- [Page 28 — Git Client & CI Hooks](#page-28--git-client--ci-hooks)
- [Page 29 — Git Cleanup, Shallow & Sparse](#page-29--git-cleanup-shallow--sparse)
- [Page 30 — Git Submodules, Subtrees & Monorepo](#page-30--git-submodules-subtrees--monorepo)
- [Page 31 — Git Internals: Objects & DAG](#page-31--git-internals-objects--dag)
- [Page 32 — Git Merge vs Rebase vs Squash](#page-32--git-merge-vs-rebase-vs-squash)
- [Page 33 — Git Team Branching Workflows](#page-33--git-team-branching-workflows)
- [Page 34 — Git LFS & Purging Secrets](#page-34--git-lfs--purging-secrets)
- [Page 35 — Git SSH/GPG Commit Signing](#page-35--git-sshgpg-commit-signing)
- [Page 36 — Git Power Aliases & Tools](#page-36--git-power-aliases--tools)
- [Page 37 — Git Fixing Detached HEAD](#page-37--git-fixing-detached-head)
- [Page 38 — Git Rebase Conflicts & --abort](#page-38--git-rebase-conflicts----abort)
- [Page 39 — Git Line Endings & .gitattributes](#page-39--git-line-endings--gitattributes)
- [Page 40 — Git PR Review & CI Hygiene](#page-40--git-pr-review--ci-hygiene)
- [Page 41 — Git Top 10 Disasters Playbook](#page-41--git-top-10-disasters-playbook)
- [Page 42 — Git Pro Mastery Checklist](#page-42--git-pro-mastery-checklist)

---

## Page 1 — What Is Git & Snapshot Model

*Distributed Version Control, Content Addressing & Why Snapshots Beat File Deltas*

### 1. Git Stores Project Snapshots, Not Just Line Deltas

Git is a **distributed version control system (DVCS)** created to track source code history reliably at high speed. Every commit captures a **full snapshot** of your repository tree; unchanged files link directly to existing compressed objects rather than storing duplicate copies.

```mermaid
flowchart LR
    subgraph Delta["Delta VCS (SVN / CVS): Stores file diffs per version"]
        D1["v1: A, B, C"] --> D2["v2: +delta(A)"] --> D3["v3: +delta(C)"] --> D4["Slow server diff replay"]
    end
    subgraph Snap["Git Snapshot Model: Full tree snapshot per commit"]
        G1["Commit C1 — A1, B1, C1"] --> G2["Commit C2 — A2, (B1), (C1)"] --> G3["Commit C3 — (A2), (B1), C2"] --> G4["Instant local branching!"]
    end
```

### 2. Distributed vs Centralized VCS

Every developer clone holds the **entire repository history** locally, eliminating single-point bottlenecks.

| Feature | Centralized (SVN) | Distributed (Git) |
|---|---|---|
| Offline commits | No (needs server) | Yes (full local repo) |
| Branch speed | Server copy (slow) | 41-byte pointer (instant) |
| History safety | Single server risk | Every clone is a backup |
| Data integrity | Path-based | Cryptographic SHA hash |

### 3. Core Guarantees of Git

- **Content-addressed integrity:** Every file, folder, and commit is hashed (SHA-1 or SHA-256) so silent corruption is impossible.
- **Append-only history DAG:** Existing commits are immutable; edits create new commits with updated hashes.
- **Local speed:** `git log`, `git diff`, `git blame`, and branching run in milliseconds offline.
- **Non-linear workflows:** Supports thousands of parallel feature branches and safe merges.

### 4. Essential Git Vocabulary Map

| Term | Meaning in Practice |
|---|---|
| Repository | Project folder plus hidden .git/ database |
| Working Tree | Checked-out files you edit on disk |
| Staging Index | Draft area holding changes for next commit |
| Commit | Immutable snapshot with author, msg, parent |
| Branch / HEAD | Movable commit pointer; HEAD = current view |
| Remote | Named URL bookmark (default: origin) |

### 5. Key Points & Common Myths

- ✅ Git is a local database first; network is only needed to sync remotes.
- ✅ Almost every local Git action is recoverable via `git reflog` for 90 days.
- ❌ Git is NOT a cloud host; remotes are just peers you push to.
- ❌ Git does NOT track empty directories, only files and symlinks.

> [!NOTE]
> Master the **3 Areas** and **commit pointers** early: every advanced Git command becomes predictable.

---

## Page 2 — Install & Global Configuration

*Modern Git 2.4x+ Defaults, Identity, Editors, Config Precedence & Conditional Profiles*

### 1. Installing & Verifying Git

**Install & Check Version:**

```bash
# Windows / macOS / Debian-Ubuntu
winget install Git.Git
brew install git
sudo apt install git
git --version
```

**Output:**

```text
git version 2.47.1
```

Use `git help <verb>` or `git <verb> -h` anytime for offline docs and flag summaries.

### 2. Config Scopes & Precedence

```mermaid
flowchart TB
    L0["4. --worktree (Per linked worktree, highest)"]
    L0 --> L1["3. --local (.git/config, per repo)"]
    L1 --> L2["2. --global (~/.gitconfig, per user)"]
    L2 --> L3["1. --system (/etc/gitconfig, machine-wide)"]
```

**Inspect Where Each Setting Comes From:**

```bash
git config --list --show-origin
git config --get user.email
```

### 3. Recommended Modern Global Setup (~/.gitconfig)

**Essential One-Time Identity & Safe Defaults:**

```bash
git config --global user.name "Alex Rivera"
git config --global user.email "alex@example.com"
git config --global init.defaultBranch main
git config --global core.editor "code --wait"
git config --global pull.ff only          # Prevent accidental merge commits on pull
git config --global fetch.prune true      # Clean stale remote-tracking branches
git config --global push.autoSetupRemote true  # Auto-link upstream on first push
git config --global diff.algorithm histogram   # Cleaner function-level diffs
```

### 4. Work vs Personal Email (includeIf)

Automatically switch commit email by directory so work commits never leak your personal address.

**~/.gitconfig conditional include:**

```bash
[includeIf "gitdir:~/work/"]
  path = ~/.gitconfig-work
# Inside ~/.gitconfig-work:
[user]
  email = alex@company.com
```

### 5. Config Pitfalls & Best Practices

- ✅ Set `init.defaultBranch main` to align with modern hosts.
- ✅ Pass `--wait` to GUI editors like VS Code (`code --wait`).
- ✅ Use `git config --global -e` to inspect `.gitconfig` directly.
- ❌ Never commit without `user.name` and `user.email` set.
- ❌ Avoid global `core.autocrlf` surprises; pair with `.gitattributes`.

---

## Page 3 — The 3 Areas Architecture

*Understanding Working Tree, Staging Index, Local Repository & Remote Sync Flows*

### 1. Data Flow Across Git's Three Local Areas (+ Remote)

```mermaid
flowchart LR
    W["Working Tree — Files on Disk"] -->|git add| S["Staging Index — .git/index"]
    S -->|git commit| L["Local Repo — .git/objects (DAG)"]
    L -->|git push| R["Remote Repo — origin / upstream"]
    R -->|git fetch / pull| L
    S -->|restore --staged| W
    L -->|git reset --mixed| S
    L -->|git switch / git restore| W
```

### 2. Why the Staging Index Exists

Most VCS tools commit straight from disk. Git puts a **Staging Area** **(Index)** in between so you can craft clean, logical commits even when your working tree has unrelated edits.

- **Split messy work:** Stage bug fix files first, commit, then stage refactoring files.
- **Inspect before locking:** Run `git diff --staged` to audit the exact snapshot before `git commit`.
- **Binary speed:** `.git/index` caches file timestamps and object hashes so `git status` finishes instantly.

### 3. The 4 File Lifecycle States

```mermaid
flowchart LR
    N0["Untracked — (New file)"] --> N1["Staged — (git add)"]
    N1 --> N2["Unmodified — (git commit)"]
    N2 --> N3["Modified — (Disk edit)"]
```

- **Untracked:** Exists on disk, unknown to Git until `git add`.
- **Staged:** Snapshot written to `.git/objects` and queued in `.git/index`.
- **Unmodified:** Working file matches both Index and `HEAD` commit.
- **Modified:** Changed on disk after last stage/commit; needs `git add` again!

### 4. Area Transition Command Map

| Move Between Areas | Modern Command |
|---|---|
| Working -> Staging | git add `<path>` (or -p) |
| Staging -> Local Repo | git commit -m "msg" |
| Staging -> Working (unstage) | git restore --staged `<path>` |
| Index -> Working (discard!) | git restore `<path>` |
| Local Repo -> Remote | git push origin `<branch>` |
| Remote -> Local Tracking | git fetch origin |

### 5. Critical Mental Model Rules

- ✅ Editing a file AFTER `git add` creates BOTH a staged and an unstaged version.
- ✅ Always run `git status` when unsure which area holds your change.
- ❌ Do NOT run `git restore <file>` unless you want to erase disk edits.
- ❌ Do NOT assume `.git/index` is empty after commit; it mirrors `HEAD`.

> [!NOTE]
> Think of `git add` as **add snapshot to next commit**, not just 'track new file'.

---

## Page 4 — Init, Clone, Status, Add & Commit

*Creating Repositories, Reading Short Status Codes & Building Clean Local Commits*

### 1. Starting or Cloning a Repository

**Create New or Clone Existing:**

```bash
git init -b main my-app      # New repo on branch main
git clone git@github.com:org/app.git
git clone https://host/org/app.git dir-name
```

`git init` creates a hidden `.git/` folder; deleting `.git/` completely removes version control without touching project files.

### 2. Reading git status & Short Codes

**Compact Two-Column Status:**

```bash
git status -sb
```

**Output:**

```text
## main...origin/main
M  src/auth.ts
M src/auth.ts
A  docs/api.md
?? temp.txt
```

Col 1 = **Staging** vs `HEAD`; Col 2 = **Working Tree** vs Staging. `??` = untracked, `M` = modified, `A` = added, `D` = deleted, `R` = renamed.

### 3. The Everyday Add -> Status -> Commit Loop

**Terminal — bash: staging & committing cleanly:**

```bash
$ git add src/auth.ts docs/api.md
$ git status -s
M  src/auth.ts
A  docs/api.md
$ git commit -m "feat(auth): validate JWT expiry"
[main 7c2e19a] feat(auth): validate JWT expiry
2 files changed, 28 insertions(+), 4 deletions(-)
```

### 4. Commit Flags You Actually Need

| Command | Behavior |
|---|---|
| git commit | Opens configured editor for subject + body |
| git commit -m "msg" | Inline single-line commit message |
| git commit -am "msg" | Stages tracked edits only (skips untracked!) |
| git commit --amend | Replaces LAST local commit (msg or staged files) |
| git commit --amend --no-edit | Adds staged fix to last commit, keeps message |

### 5. Beginner Staging & Commit Pitfalls

- ❌ Blindly running `git add .` often commits `.env`, debug logs, or scratch files.
- ❌ Never `--amend` a commit already pushed to a shared branch.
- ❌ Don't rely on `commit -a` for newly created files; it ignores untracked files.
- ✅ Prefer explicit `git add <file>` or `git add -p` interactive staging.
- ✅ Keep commit subject lines clear, specific, and under 50-72 characters.

---

## Page 5 — Reading History, Switch & Restore

*Visualizing Commit Graphs, Inspecting Snapshots & Using Modern Git 2.23+ Navigation*

### 1. Visualizing History with git log --graph

**Compact Branch Graph & Custom Formatting:**

```bash
git log --oneline --graph --decorate --all -n 6
# Custom format with relative date and author:
git log --pretty=format:"%h %ad | %s [%an]" --date=short -n 4
```

**Output:**

```text
*   8a3d10f (HEAD -> main) Merge branch 'feat/cache'
|\
| * 4f11c2b (feat/cache) feat: add Redis TTL helper
* | 9b02e41 fix: guard null user id
|/
* 3d90a12 docs: update setup guide
```

### 2. Inspecting Commits & Past Files (git show)

**Inspect Any Commit or File Revision:**

```bash
git show HEAD            # Msg + diff of latest commit
git show 4f11c2b --stat  # Changed files summary only
git show HEAD~2:app.py   # Read file from 2 commits ago
git show main:config.yml > old.yml
```

`git show <rev>:<path>` extracts any historical file version without switching branches.

### 3. Filtering History Fast

| Filter Flag | Finds Commits Matching... |
|---|---|
| --author="Sam" | Author name or email pattern |
| --since="2 weeks ago" | Time window (--until also works) |
| --grep="timeout" | Keyword inside commit message |
| --follow -- file.py | History of file across renames |
| main..feat | Commits in feat not yet in main |

### 4. Modern git switch & git restore

Git 2.23 split overloaded `checkout` into two safe, clear commands:

**Branches (switch) vs Files (restore):**

```bash
git switch main            # Switch branch safely
git switch -c feat/pay     # Create & switch
git switch -               # Jump to previous branch
git restore app.py         # Discard working edit
git restore --staged app.py # Unstage file safely
```

### 5. Navigation Safety & Pro Tips

- ✅ `git switch` refuses to discard conflicting uncommitted edits.
- ✅ `git switch -` toggles back to your previous branch instantly.
- ✅ `git log -p -n 2` shows full patches for the last 2 commits.

> [!NOTE]
> Still see `git checkout` in older guides? Prefer `switch` for branches and `restore` for files so you never erase edits by mistake.

---

## Page 6 — .gitignore Rules & Stop Tracking

*Pattern Syntax, Hierarchy, Debugging Ignored Files & Untracking Committed Secrets*

### 1. .gitignore Pattern Syntax & Scope

| Pattern | Matches... |
|---|---|
| *.log | Any .log file in any directory |
| /build/ | Only root build/ directory (leading /) |
| dist/ | Any dist/ directory anywhere |
| docs/nested/a.pdf | Double-star glob matches nested subfolders |
| !.env.example | Negation: DO NOT ignore this file |

**Scope hierarchy:** `.gitignore` (shared in repo) -> `.git/info/exclude` (local private) -> `core.excludesFile` (global OS/IDE).

### 2. Clean Production .gitignore Template

**Project .gitignore:**

```bash
# Dependencies & build outputs
node_modules/
__pycache__/
dist/
*.pyc
# Secrets (keep example template tracked!)
.env
.env.local
!.env.example
# OS & editor noise
.DS_Store
Thumbs.db
```

### 3. How to Stop Tracking an Already-Committed File

**Crucial rule:** Adding a path to `.gitignore` ONLY ignores **untracked** files. If a file was already committed earlier, Git keeps tracking it until you remove it from the Staging Index with `--cached`.

**Untrack Without Deleting From Disk:**

```bash
echo ".env" >> .gitignore
git rm --cached .env           # Removes from Git Index, keeps local disk file!
git commit -m "chore: stop tracking .env"
```

**Output:**

```text
rm '.env'   (local .env file stays intact on disk)
```

### 4. Debugging Ignore Rules & Private Excludes

**Find Exactly Which Rule Ignored a File:**

```bash
git check-ignore -v build/app.js
```

**Output:**

```text
.gitignore:4:build/    build/app.js
```

**Private Local Exclude & Global Ignore:**

```bash
# Machine-only ignore (never pushed):
echo "scratch.sql" >> .git/info/exclude
# Global personal ignore across all repos:
git config --global core.excludesFile ~/.gitignore_global
# List currently ignored files in tree:
git status --ignored -s
```

### 5. Tracking Pitfalls & Key Points

- ❌ Never run `git rm .env` without `--cached` or you delete your local copy too.
- ❌ Note: `git rm --cached` removes the file from future commits, NOT past history (see P34 for secret purging).
- ❌ Negation `!file` cannot re-include a file inside an ignored parent directory.
- ✅ Put OS/editor noise (`.DS_Store`, `.idea/`) in global ignore.
- ✅ Use `git check-ignore -v <path>` before editing rules blindly.
- ✅ Keep `.env.example` tracked using `!.env.example`.

---

## Page 7 — Git Interactive Hunk Staging

*Craft Surgical Atomic Commits with git add -p & git restore -p*

> [!TIP]
> Use 's' to split large hunks and 'e' to hand- edit exact diff lines!

### 1. Splitting Mixed Edits with git add -p

When one file has both a bug fix and debug logs, use **patch mode** (`-p`) to stage ONLY the bug fix lines.

**Terminal — git add -p src/api.py:**

```bash
@@ -12,4 +12,6 @@ def fetch_user(uid):
-    print('DEBUG:', uid)
+    if not uid:
+        raise ValueError('missing uid')
    return db.find(uid)
(1/2) Stage this hunk [y,n,q,a,d,s,e,?]? s
```

After staging only clean hunks, verify with `git diff --staged` before committing.

### 2. Patch Prompt Keys

| Key | Action |
|---|---|
| y | Stage this hunk |
| n | Skip this hunk |
| s | Split into smaller hunks |
| e | Manually edit diff lines |
| d | Skip rest of this file |
| a | Stage this + all remaining |
| q | Quit patch mode now |

> [!NOTE]
> Need to stage a brand-new file in `-p` mode? Run `git add -N newfile` (intent-to-add) first!

### 3. Partial Unstage & Discard

**Unstage or Discard by Hunk:**

```bash
# Unstage specific hunks only:
git restore -p --staged api.py
# Discard specific unstaged hunks:
git restore -p api.py
# Commit selected hunks directly:
git commit -p
```

### 4. Safe Manual Hunk Editing (e) & Interactive Menu

When `s` (split) cannot separate adjacent changed lines, press `e` to open the hunk in your editor:

- To **exclude** a `+` line from staging: delete the `+` line completely.
- To **exclude** a `-` deletion: replace the leading `-` with a space .
- Never alter `@@` headers unless you recalculate line counts; Git warns and aborts safely if invalid.
- Run `git add -i` for the classic multi-file interactive menu (status, update, revert, patch).

### 5. Pro Tip

> [!NOTE]
> Run tests against your **staged** snapshot by stashing unstaged noise first: `git stash push --` `keep-index`!

### 6. Common Mistakes

- ❌ Confusing `restore -p` (erases working edits!) with `restore -p --staged`.
- ❌ Leaving `print`/`console.log` inside a staged hunk.

### 7. Key Points

- ✅ `git add -p` keeps PRs focused and reviewable.
- ✅ `git add -N` enables `-p` on untracked files.
- ✅ Always inspect `git diff --staged` after editing.

---

## Page 8 — Git Inspecting Diffs

*Compare Working Tree, Staging Index, Commits & Pull Request Branches Precisely*

> [!TIP]
> Use 'git diff main...feat' (3 dots) to view only changes made on feat!

### 1. Everyday Diff Commands

**Compare Areas & Branches:**

```bash
git diff             # Work vs Index
git diff --staged    # Index vs HEAD
git diff HEAD        # Work vs HEAD
git diff main..feat  # Tip vs tip
git diff main...feat # Base vs feat
git diff v2.3 v2.4   # Between tags
```

Triple-dot `A...B` shows ONLY what `B` changed since branching from `A` (matches Pull Request diffs even when `main` advances).

### 2. Reading Unified Diffs

**Unified Patch Format:**

```bash
--- a/app.py
+++ b/app.py
@@ -14,3 +14,4 @@ def run():
  port = 8000
-  debug = True
+  debug = False
+  workers = 4
```

`@@ -14,3 +14,4 @@` means old file line 14 (3 lines) -> new file line 14 (4 lines). Context lines start with a space.

### 3. Stat, Word Diff & Algorithms

| Flag | Output |
|---|---|
| --stat | File change bar graph |
| --name-status | Added/Modified/Deleted |
| --word-diff | Inline word changes |
| --check | Flags whitespace errors |
| --color-moved | Highlights moved code |
| -U10 | Show 10 context lines |

Set `diff.algorithm = histogram` in config for cleaner function diffs.

### 4. Pro Tip

> [!NOTE]
> Scope any diff to a folder or file after `--`: `git` `diff --staged -- src/auth/`.

### 5. Common Mistakes

- ❌ Running bare `git diff` after `git add` and wondering why output is empty.
- ❌ Using `main..feat` instead of `main...feat` when `main` moved ahead.

### 6. Key Points

- ✅ `--staged` and `--cached` are exact synonyms.
- ✅ `git diff HEAD` combines staged + unstaged edits.
- ✅ `--stat` gives instant PR scope sense.

---

## Page 9 — Git Branches & HEAD Pointer

*How Branches Work Internally as 41-Byte SHA Pointers & Clean Branch Management*

> [!TIP]
> Branches cost 41 bytes of disk space: branch early, branch often!

### 1. What a Git Branch Really Is Under the Hood

```mermaid
flowchart LR
    HEAD --> F["feat/auth"] --> C4["C4 (9f3a21c)"] --> C2
    C1 --> C2 --> C3 --> M["main"]
```

Unlike SVN folder copies, a Git branch is just a **41-byte text file** inside `.git/refs/heads/` storing a 40-char commit SHA. Creating a branch only writes that tiny file; `HEAD` points to the active branch name.

### 2. Inspecting Raw Refs

**Read HEAD & Branch Pointers:**

```bash
cat .git/HEAD
git show-ref --heads
git branch -vv
```

**Output:**

```text
ref: refs/heads/feat/auth
9f3a21c refs/heads/feat/auth
* feat/auth 9f3a21c [origin/feat]
```

`git branch -vv` displays commit SHAs and upstream tracking status.

### 3. Creating & Switching

**Branch Lifecycle:**

```bash
# Create & switch (modern):
git switch -c feat/oauth
# Branch from commit or tag:
git switch -c hotfix v2.4.0
# Rename current branch:
git branch -m feat/auth-v2
# Move branch pointer to HEAD:
git branch -f feat/other HEAD
```

### 4. Listing & Safe Deletion

**Audit & Delete Branches:**

```bash
git branch -a          # All local+rem
git branch --merged    # Safe to del
git branch --no-merged # Unmerged!
git branch -d feat/old # Safe delete
git branch -D feat/exp # Force del
```

`-d` refuses to delete unmerged commits; `-D` deletes unconditionally.

### 5. Team Naming Conventions

| Prefix | Purpose |
|---|---|
| feat/ | New user-facing feature |
| fix/ | Bug fix or defect patch |
| hotfix/ | Urgent production fix |
| chore/ | Deps, CI, tooling updates |
| docs/ | Docs and README updates |

Example: `feat/ENG-412-oauth-pkce`.

### 6. Pro Tip

> [!NOTE]
> Set `branch.sort -committerdate` in `.gitconfig` so `git branch` lists your most recent branches at the top!

### 7. Common Mistakes

- ❌ Using `git branch -D` before checking `--merged` status.
- ❌ Putting spaces or trailing dots in branch names.

### 8. Key Points

- ✅ `HEAD` normally holds `ref: refs/heads/<branch>`.
- ✅ `git branch -d` protects unmerged work.
- ✅ `git branch -a` shows both local and remote refs.

---

## Page 10 — Git Merging Strategies

*Fast-Forward Pointer Slides vs 3-Way Merge Commits, --no-ff & --squash*

> [!TIP]
> Always run git merge while standing ON the receiving target branch!

### 1. Fast-Forward vs --no-ff

**Merge Modes on Target Branch:**

```bash
git switch main
git merge --ff-only feat/ui
git merge --no-ff feat/ui
```

**Output:**

```text
Updating 4b19e02..9f3a21c
Fast-forward
(or: Merge made by 'ort' strategy)
```

`--no-ff` preserves feature grouping so you can inspect or revert an entire feature cleanly.

### 2. How 3-Way Merge Works (+ Squash Merge)

When `main` moved forward after your branch forked, Git finds the **nearest common ancestor** (`git merge-base` `main feat`) and compares three snapshots: **Base**, **Ours (**`HEAD`**)**, and **Theirs (**`feat`**)** using the modern `ort` strategy.

| Option | Graph Result | Best When... |
|---|---|---|
| Fast-forward | Linear line, no merge commit | Small clean branch, main unchanged |
| 3-Way (--no-ff) | Diamond with 2-parent merge M | Preserving feature boundaries & PR context |
| git merge --squash | Stages combined diff on main (1 parent) | Feature has noisy WIP commits to fold |

**Squash Merge Followed by Clean Commit:**

```bash
git merge --squash feat/wip-cleanup && git commit -m "feat: add CSV export"
```

### 3. Pro Tip

> [!NOTE]
> Want to preview a merge without touching `HEAD`? Inspect `git merge-base main feat` and `git diff` `main...feat`.

### 4. Common Mistakes

- ❌ Merging with dirty uncommitted files in the working tree.
- ❌ Thinking `--squash` deletes the source branch automatically (you still `branch -D` after).

### 5. Key Points

- ✅ FF only moves a branch pointer forward.
- ✅ 3-way merge uses `merge-base` + both branch tips.
- ✅ `--ff-only` rejects unexpected history divergence.

---

## Page 11 — Git Resolving Merge Conflicts

*Reading Conflict Markers, zdiff3 Context, Choosing Sides & Safe Abort*

> [!TIP]
> Enable merge.conflictStyle = zdiff3 so you also see the original base code!

### 1. Anatomy of Conflict Markers (with zdiff3)

**Inside Conflicted File (merge.conflictStyle = zdiff3):**

```bash
<<<<<<< HEAD (ours: current branch)
TIMEOUT_MS = 5000
||||||| merged common ancestors (original base!)
TIMEOUT_MS = 3000
=======
TIMEOUT_MS = 8000
>>>>>>> feat/retry (theirs: incoming branch)
```

Edit the file to keep the desired final lines (often combining both edits) and **delete every marker line** (`<<<<<<<`, `|||||||`, `=======`, `>>>>>>>`).

### 2. Conflict Workflow

```mermaid
flowchart LR
    N0["CONFLICT — in file"] --> N1["Edit + Remove"]
    N1 --> N2["git add + commit"]
```

**Finish or Abort:**

```bash
git status
# edit conflicted files
git add config.py
git commit --no-edit
# Or bail out cleanly:
git merge --abort
```

### 3. Enable zdiff3 Globally

**One-Time Pro Setting:**

```bash
git config --global \
  merge.conflictStyle zdiff3
```

Default `merge` style hides the common ancestor. `zdiff3` shows what BOTH sides changed relative to base!

### 4. Taking One Entire Side

**Whole-File Override:**

```bash
# Keep current branch version:
git checkout --ours file.json
# Take incoming branch version:
git checkout --theirs file.json
git add file.json
```

Great for lockfiles (`package-lock.json`), then re-run install!

### 5. Verify Before Committing

1. Run `git diff --check` to catch leftover conflict markers or trailing spaces.
2. Run your test suite! Compilable code can still fail logic when combining edits.
3. Check `git status` shows zero `both modified` (`UU`) files.

### 6. Pro Tip

> [!NOTE]
> In `git merge -X ours`, `-X` is a merge strategy option ONLY for conflicted hunks; `--ours` checks out the whole file.

### 7. Common Mistakes

- ❌ Staging a file while `<<<<<<<` markers are still inside it.
- ❌ Blinding picking `--ours` on generated lockfiles without regenerating.

### 8. Key Points

- ✅ `git add <file>` marks a conflict as resolved.
- ✅ `git merge --abort` safely restores pre-merge state.
- ✅ `git diff --check` catches forgotten markers.

---

## Page 12 — Git Remotes: Fetch vs Pull

*How origin/main Tracking Refs Work & Safe Pull Workflows (--ff-only / --rebase)*

> [!TIP]
> fetch downloads commits safely without touching your working files!

### 1. Remote-Tracking Branches (origin/main)

```mermaid
flowchart LR
    N0["Remote Server — (origin main)"] --> N1["git fetch — (Downloads)"]
    N1 --> N2["Local Cache — (origin/main)"]
    N2 --> N3["merge / rebase — (Updates main)"]
```

`origin/main` is a **local read-only bookmark** showing where `main` stood on the server during your last `fetch` or `push`. You cannot commit directly onto `origin/main`.

### 2. Managing Remotes

**Remote Inspection & URLs:**

```bash
git remote -v
git remote show origin
git remote add origin <url>
git remote set-url origin \
  git@github.com:org/app.git
git fetch --prune
```

`--prune` deletes stale `origin/*` refs deleted on server; `remote show` prints tracking details.

### 3. Inspect Before Merging

**Safe Fetch -> Review -> Sync:**

```bash
git fetch origin
git log HEAD..origin/main \
  --oneline
git diff HEAD..origin/main
git merge --ff-only origin/main
```

Also try `git pull --rebase --autostash` when updating with local edits.

### 4. git fetch vs git pull (--ff-only & --rebase)

| Command | What It Runs | Safety / Graph Result |
|---|---|---|
| git fetch origin | Downloads objects + updates origin/* | 100% safe; zero edits to local branches |
| git pull (default) | fetch + merge (fails if diverged in 2.27+) | Prompts you to pick ff-only, merge, or rebase |
| git pull --ff-only | fetch + fast-forward ONLY | Safest pull; aborts cleanly if local diverged |
| git pull --rebase | fetch + replays local commits on top | Keeps local branch linear without noisy merge |

Set `git config --global pull.ff only` and `fetch.prune true` so `git pull` never creates surprise merge commits.

### 5. Pro Tip

> [!NOTE]
> Run `git branch -vv` to see ahead/behind counts (`[ahead 2, behind 1]`) after `git fetch`!

### 6. Common Mistakes

- ❌ Assuming `git status` sees new server commits without running `git fetch` first.
- ❌ Pulling into a dirty working tree without `--` `autostash`.

### 7. Key Points

- ✅ `git fetch` is always safe and non-destructive.
- ✅ `git pull --ff-only` prevents unexpected merges.
- ✅ Enable `fetch.prune true` globally.

---

## Page 13 — Git Pushing Safely

*Upstream Tracking, push.autoSetupRemote & --force-with-lease vs --force*

> [!TIP]
> Never run bare --force! Always prefer --force- with-lease --force-if- includes.

### 1. Pushing Branches & Upstream Tracking

**First Push, Regular Push & Remote Cleanup:**

```bash
# Classic first push (sets tracking upstream -u):
git push -u origin feat/billing
# Modern Git 2.37+ config (auto-links upstream on plain 'git push'!):
git config --global push.autoSetupRemote true
# Delete a merged remote branch cleanly:
git push origin --delete feat/billing
```

### 2. Push Config Defaults

| Setting | Recommended |
|---|---|
| push.default | simple (default) |
| push.autoSetupRemote | true (2.37+) |
| push.followTags | true (signed/ann) |

`simple` pushes only the current branch to its upstream.

### 3. Why --force (-f) Is Dangerous

After you rebase a feature branch, Git rejects normal `git push` because history diverged (`non-` `fast-forward`). `git push --force` **blindly overwrites** the remote branch. If a teammate pushed a commit 10 seconds earlier, `--force` wipes their work silently!

### 4. --force-with-lease & --force-if-includes

**Safe Force Push After Local Rebase:**

```bash
git push --force-with-lease --force-if-includes origin feat/ui
```

**Output:**

```text
! [rejected] feat/ui -> feat/ui (stale info)
  (Aborted safely because teammate pushed new commits!)
```

- `--force-with-lease`**:** Checks that the remote branch SHA still matches your local `origin/feat/ui` cache before overwriting.
- `--force-if-includes`**:** (Git 2.30+) Also verifies that the remote tip was actually integrated locally (guards against background auto-fetch!).

### 5. Pro Tip

> [!NOTE]
> Create a Git alias `pushf = push --force-with-` `lease --force-if-includes` so you never type raw `--force`!

### 6. Common Mistakes

- ❌ Force-pushing shared `main` or `release/*` branches (enable server branch protection!).
- ❌ Running `git fetch` right before `--force-with-` `lease` without inspecting new commits.

### 7. Key Points

- ✅ `push.autoSetupRemote true` eliminates `-u` boilerplate.
- ✅ `--force-with-lease` fails safely on unseen server commits.
- ✅ Only rewrite/force-push your own feature branches.

---

## Page 14 — Git Fork & Upstream Workflow

*Contributing to Open-Source Repos: Upstream Syncing, Rebasing & Clean PRs*

> [!TIP]
> Never commit directly to your fork's main branch; keep main an exact mirror of upstream!

### 1. 1. Setup Fork & Upstream

**Clone Fork & Link Org Repo:**

```bash
# 1. Clone YOUR fork (origin):
git clone git@github.com:you/p.git
cd p
# 2. Add original repo:
git remote add upstream \
  https://github.com/org/p.git
git remote -v
```

Verify `origin` points to your fork and `upstream` points to the maintainer org.

### 2. 2. Sync main With Upstream

**Fast-Forward Fork main:**

```bash
git fetch upstream --prune
git switch main
git merge --ff-only \
  upstream/main
git push origin main
```

Keeping local `main` untouched lets `--ff-only` succeed cleanly every time with zero merge noise.

### 3. 3. Build & Rebase PR Branch

**Branch From Fresh Upstream:**

```bash
git switch -c fix/typos \
  upstream/main
# ...commit fix...
git push -u origin fix/typos
# Later, update PR branch:
git fetch upstream
git rebase upstream/main
git push --force-with-lease
```

After PR merges upstream, delete `fix/typos` locally & on `origin`.

### 4. Pro Tip

> [!NOTE]
> Disable accidental pushes to `upstream`: `git remote` `set-url --push upstream DISABLE`!

### 5. Common Mistakes

- ❌ Opening a PR from your fork's `main` branch (blocks future PRs cleanly).
- ❌ Merging `upstream/main` back and forth repeatedly instead of rebasing PR branch.

### 6. Key Points

- ✅ `origin` = your writable fork; `upstream` = source repo.
- ✅ Always create PR branches from `upstream/main`.
- ✅ Sync fork `main` via `--ff-only`.

---

## Page 15 — Git Undo Decision Matrix

*Choosing Between git restore, git revert, git reset & git reflog Every Time*

> [!TIP]
> Already pushed to a shared branch? Use git revert, NEVER git reset!

### 1. git restore (Files Only)

- Operates on **file paths**, never moves branch pointers.
- `--staged` touches Index only; without it, overwrites Working Tree!

**Restore Examples:**

```bash
git restore --staged app.py
git restore --source=HEAD~2 \
  app.py
```

### 2. git reset (Move Pointer)

- Rewinds **current branch pointer** backward in history.
- Rewrites local SHAs -> **private/unpushed** branches only!

**Reset Examples:**

```bash
git reset --soft HEAD~1
git reset HEAD~1    # --mixed
git reset --hard HEAD~1
```

### 3. git revert (Public Undo)

- Creates a **brand-new commit** applying the inverse diff.
- Preserves existing history so teammates pull cleanly.

**Revert Examples:**

```bash
git revert 8f31c2a
git revert -m 1 <merge-sha>
```

### 4. Pro Tip

> [!NOTE]
> Before any scary undo, run `git branch backup-wip`! A 41-byte bookmark lets you experiment fearlessly.

### 5. Common Mistakes

- ❌ Running `git restore .` before committing when you meant `restore --staged .`.
- ❌ Using `git reset` on shared `main` instead of `git` `revert`.

### 6. Key Points

- ✅ `restore` = files; `reset` = local branch; `revert` = public history.
- ✅ `git revert` is always safe on shared branches.
- ✅ Committed snapshots live in `reflog` for 90 days.

---

## Page 16 — Git Reset: Soft, Mixed & Hard

*Exact Effects of --soft, --mixed & --hard Across Branch, Staging Index & Disk*

> [!TIP]
> --soft and --mixed keep your file edits safe; ONLY --hard erases disk work!

### 1. --soft (Re-Craft Commit)

**Squash Last 3 Local Commits:**

```bash
git reset --soft HEAD~3
git status -s
git commit -m "feat: clean API"
```

**Output:**

```text
M  auth.py  (all edits staged!)
```

Moves branch back; **Index + Disk untouched**. Fastest way to combine local commits.

### 2. --mixed (Default Mode)

**Undo Commit & Re-Stage Pieces:**

```bash
git reset HEAD~1
git status -s
git add -p && git commit
```

**Output:**

```text
M auth.py  (unstaged on disk!)
```

Moves branch + **clears Staging Index**, leaving edits safe on disk to re-stage selectively.

### 3. --hard (Destructive Wipe)

**Discard Local Commits & Edits:**

```bash
git reset --hard HEAD~1
git fetch origin
git reset --hard origin/main
```

**Output:**

```text
HEAD is now at 4b19e02 ...
```

**Warning:** Uncommitted disk edits are NOT in reflog!

### 4. Pro Tip

> [!NOTE]
> Run `git stash push -u -m "safety"` before `git` `reset --hard` so even uncommitted files stay recoverable!

### 5. Common Mistakes

- ❌ Using `reset --hard` when you only wanted to uncommit (`--soft`) or unstage (`--mixed`).
- ❌ Forgetting `reset --hard` ignores untracked files (use `git clean` for those).

### 6. Key Points

- ✅ Default `git reset <rev>` is `--mixed`.
- ✅ `--soft` preserves Staging Index + Working Tree.
- ✅ Always prefer `git restore --staged <file>` for single files.

---

## Page 17 — Git Revert: Public History Undo

*Safely Undoing Pushed Commits, Ranges & Merge Commits (-m 1) Without Rewriting History*

> [!TIP]
> git revert appends a reverse commit instead of erasing past commits!

### 1. How git revert Undoes Shared Commits Safely

```mermaid
flowchart LR
    N0["C1 — (Good)"] --> N1["C2 — (Buggy!)"]
    N1 --> N2["C3 — (Other work)"]
    N2 --> N3["C4: Revert C2 — (Inverse patch)"]
```

**Revert One Commit or a Range:**

```bash
git revert 8f31c2a              # Opens editor for revert message
git revert --no-edit 8f31c2a    # Auto-commits "Revert '...'"
git revert -n C2..C4            # Stage multiple reverses, 1 commit
```

### 2. Revert Flags

| Flag | Meaning |
|---|---|
| --no-edit | Accept default message |
| -n / --no-commit | Stage only, batch edits |
| -m 1 | Pick parent 1 for merge |
| --abort | Cancel conflicted revert |
| --continue | Finish after conflict fix |

### 3. Reverting a Merge Commit (-m)

**Specify Mainline Parent:**

```bash
# Inspect parents first:
git show --no-patch a91d04e
# Merge: 1122aa (main) 8899bb
git revert -m 1 a91d04e
```

A merge has 2 parents; `-m 1` tells Git parent 1 (`main`) is the baseline to keep.

### 4. The 'Revert a Merge, Then Re-Merge' Trap

Suppose you merged `feat/pay` into `main`, discovered a bug, and ran `git revert -m 1 <merge-sha>`. Later you fix `feat/pay` and merge it into `main` again -- **and old** `feat/pay` **files disappear or fail to apply!**

1. **Why:** Those original commits are ALREADY ancestors of `main`; Git sees only the new fix commit, while your revert commit still cancels the original feature.
2. **Solution:** Before re-merging `feat/pay`, **revert the revert commit** on `main` (or rebase `feat/pay` onto `main` cleanly with new commit SHAs).

### 5. Pro Tip

> [!NOTE]
> When reverting a range with `-n`, pass newest-to- oldest or `git revert -n old..new` (Git applies reverses cleanly in reverse order).

### 6. Common Mistakes

- ❌ Running `git revert <merge>` without `-m 1` (Git refuses with `is a merge`).
- ❌ Picking `-m 2` accidentally and reverting all of `main` instead of the PR!

### 7. Key Points

- ✅ `git revert` is 100% safe for shared `main`.
- ✅ Always check `Merge: P1 P2` before `-m 1`.
- ✅ Use `-n` to fold several reverts into one commit.

---

## Page 18 — Git Reflog: Time Machine

*Recovering Lost Commits, Deleted Branches & Botched Rebases with git reflog*

> [!TIP]
> If you committed it, git reflog can almost always bring it back!

### 1. What Is the Reflog? (.git/logs/HEAD)

Every time `HEAD` or a branch pointer moves (commit, reset, rebase, switch, amend, merge), Git appends an entry to a **private local log** stored for 90 days.

**Terminal — git reflog -n 6:**

```bash
4a91c02 (HEAD -> main) HEAD@{0}: reset: moving to HEAD~2
8f3e210 HEAD@{1}: commit: feat: finish webhook signature
d17b904 HEAD@{2}: commit: feat: add retry backoff
2c09a11 HEAD@{3}: checkout: moving from feat/ui to main
```

### 2. Reflog Rules & Timeouts

- **Local only:** Never pushed to remotes or shared.
- **Reachable expiry:** 90 days (`gc.reflogExpire`).
- **Unreachable expiry:** 30 days (`gc.reflogExpireUnreachable`).
- Time queries work too: `main@{yesterday}` or `HEAD@{2.hours.ago}`!

### 3. Rescue After reset --hard

**Jump Back Before the Reset:**

```bash
git reflog
# Find SHA before reset: 8f3e210
git show 8f3e210 --stat
# Safely inspect on new branch:
git switch -c rescue 8f3e210
# Or restore main pointer:
git reset --hard HEAD@{1}
```

### 4. Rescue Deleted Branch / Rebase

**Recover Deleted or Rebased:**

```bash
# Recreate force-deleted branch:
git reflog | grep feat/pay
git branch feat/pay <last-sha>
# Undo a messy completed rebase:
git reset --hard ORIG_HEAD
# Or inspect branch log:
git reflog show feat/ui
```

### 5. Rescue Staged Uncommitted Blobs

Never committed, ONLY ran `git add` before `reset` `--hard`? The file blob still sits dangling in `.git/` `objects`!

**Dangling Blob Rescue:**

```bash
git fsck --lost-found
ls .git/lost-found/other/
git show <blob-sha> > saved.py
```

### 6. Pro Tip

> [!NOTE]
> Note that `HEAD@{1}` shifts by +1 every time you run a reset or switch! Grab the explicit commit SHA first.

### 7. Common Mistakes

- ❌ Running `git gc --prune=now` right after losing commits (deletes unreachable objects!).
- ❌ Expecting `reflog` to save brand-new untracked files you never `git add`-ed.

### 8. Key Points

- ✅ `git reflog` tracks every local `HEAD` movement.
- ✅ Use `git switch -c rescue <sha>` before overwriting `main`.
- ✅ `ORIG_HEAD` saves pre-merge/pre-rebase tip.

---

## Page 19 — Git Stash Mastery

*Shelving Work-in-Progress Cleanly with push -m, -u, -p, apply, pop & branch*

> [!TIP]
> Always name stashes with -m "context" so you remember what each shelf holds!

### 1. Saving & Inspecting Stashes (Modern Syntax)

**Create Descriptive Stashes:**

```bash
git stash push -m "wip: auth middleware"     # Tracked modified files only
git stash push -u -m "wip: new helper"       # -u includes untracked files!
git stash push -p -m "wip: split logging"    # -p interactive hunk stash
git stash push -S -m "only staged edits"     # -S / --staged only (Git 2.35+)
git stash push -m "api only" -- src/api/     # Limit stash to specific path
```

### 2. Listing & Previewing

**Check Before Restoring:**

```bash
git stash list
git stash show -p stash@{0}
```

**Output:**

```text
stash@{0}: On main: wip: auth
stash@{1}: On feat: old test
```

Use `-u` with `show` (`git stash show -u -p`) to preview untracked stashed files.

### 3. apply vs pop vs branch

| Command | Behavior |
|---|---|
| stash apply | Restores & KEEPS stash entry |
| stash pop | Restores & DROPS if no conflict |
| stash branch `<br>` | Creates branch at original base |

**Safest Restore on Conflict:**

```bash
git stash branch feat/from-wip
# Applies cleanly & drops stash!
```

### 4. Dropping & Cleaning Stashes

**Remove Specific Stashes:**

```bash
# Drop one entry by index:
git stash drop stash@{1}
# Danger: wipes ALL stashes:
git stash clear
```

Notice: `stash pop` preserves the stash automatically if restoring triggers merge conflicts.

### 5. Stash vs WIP Commit vs Worktree

- **Quick 2-min switch:** `git stash push -u -m` `"..."`.
- **Overnight / complex WIP:** Make a real `git` `commit -m "wip"` on your branch (amend/reset later) so it stays obvious in `git log`!
- **Urgent prod hotfix:** Use `git worktree add` (P25) so nothing gets disturbed at all!

### 6. Pro Tip

> [!NOTE]
> Test ONLY your staged files right before commit using `git stash push --keep-index -u` -> run tests -> `git stash pop`!

### 7. Common Mistakes

- ❌ Forgetting `-u` when stashing newly created files (they remain untracked on disk!).
- ❌ Using `-a` (`--all`) carelessly; it stashes ignored `.env` and `node_modules`!

### 8. Key Points

- ✅ `git stash push -u -m "..."` is the safest daily syntax.
- ✅ `git stash branch` resolves stale stash conflicts cleanly.
- ✅ Prefer `apply` if you might need the stash twice.

---

## Page 20 — Git Cherry-Pick Selective Commits

*Copying Specific Bugfixes or Patches Across Branches Without Merging Unrelated Work*

> [!TIP]
> Always pass -x when backporting to release branches for an audit trail!

### 1. Copying Targeted Commits Between Branches

```mermaid
flowchart LR
    N0["feat/ui — Commit B (Fix!)"] --> N1["git switch — release/v2"]
    N1 --> N2["cherry-pick — -x B"]
    N2 --> N3["New Commit B' — (New SHA!)"]
```

`git cherry-pick` takes the diff of an existing commit and applies it as a **brand-new commit** on your current branch -- ideal for urgent hotfix backports when you cannot merge the whole feature branch.

### 2. Cherry-Pick Flags

| Flag | Behavior |
|---|---|
| -x | Appends source SHA to msg |
| -n | Stage patch without commit |
| -e | Edit commit message |
| -m 1 | Pick mainline for merge |
| --abort | Cancel on conflict |
| --continue | Finish after resolving |

### 3. Single Commits, Ranges & Conflict Handling

**Common Cherry-Pick Workflows:**

```bash
git switch release/v2.4
# Copy single hotfix with source SHA note:
git cherry-pick -x 7d2a91f
# Copy multiple individual commits:
git cherry-pick 7d2a91f 9e11c04
# Copy inclusive range (A^..B includes A through B):
git cherry-pick A^..B
# If conflict happens: edit file, git add, then:
git cherry-pick --continue     # or: git cherry-pick --abort
```

### 4. Patch-ID & Duplicates

Because cherry-pick creates a **new SHA** (`B'`), `git` `log` shows two commits with the same change.

**Spot Already-Picked Commits:**

```bash
git log --cherry-pick \
  --oneline main...release/v2
# '=' same patch, '+' unique
```

### 5. Pro Tip

> [!NOTE]
> Use `git cherry-pick -n <sha>` to pull changes into staging, tweak them, or combine two commits into one!

### 6. Common Mistakes

- ❌ Writing `A..B` expecting `A` to be included (`A..B` excludes `A` -> use `A^..B`).
- ❌ Overusing cherry-pick instead of merging when branches need regular syncing.

### 7. Key Points

- ✅ Cherry-pick creates a new commit with a new SHA.
- ✅ `-x` links backports to original commits clearly.
- ✅ `git cherry -v` shows which commits still need picking.

---

## Page 21 — Git Rebase & --onto Diagrams

*Linear Branch Updates, Transplanting Sub-Branches & Stacked PRs (--update-refs)*

> [!TIP]
> Golden Rule: NEVER rebase commits already pushed to a shared branch!

### 1. Standard Rebase Workflow

**Keep Feature Branch Fresh:**

```bash
git fetch origin
git switch feat/search
git rebase origin/main
# Push rewritten feature:
git push --force-with-lease
```

Replays each local commit cleanly on top of `origin/` `main` so PRs stay linear and merge conflict-free.

### 2. 3-Arg git rebase --onto

**Transplant Sub-Branch:**

```bash
# Syntax: --onto NEW OLD BRANCH
git rebase --onto \
  main featA featB
# Drop commits D..E in middle:
git rebase --onto C E feat
```

When `featB` was branched off `featA` (or `featA` was squash-merged), `--onto` moves ONLY `featB`'s own commits onto `main`!

### 3. Stacked PRs: --update-refs

**Git 2.38+ Stacked Branches:**

```bash
git switch pr-part-2
git rebase --update-refs main
# Enable permanently:
git config --global \
  rebase.updateRefs true
```

Automatically updates intermediate branch pointers (`pr-part-1`) during one rebase -- no manual `branch -` `f` needed!

### 4. Pro Tip

> [!NOTE]
> Run `git rebase --autostash main` to automatically stash and re-apply dirty working edits around a rebase!

### 5. Common Mistakes

- ❌ Rebasing `main` onto a feature branch or rebasing public commits teammates depend on.
- ❌ Getting `OLD` and `NEW` reversed in `--onto` (`NEW` comes first!).

### 6. Key Points

- ✅ Rebase rewrites history with brand-new commit SHAs.
- ✅ `--onto` cleanly rescues branches off squash-merged parents.
- ✅ `rebase.updateRefs true` makes stacked PRs effortless.

---

## Page 22 — Git Interactive Rebase

*Polishing Local Commits Before PR Review: squash, fixup, reword, drop & autosquash*

> [!TIP]
> Run git rebase -i main to clean ONLY your unmerged feature commits!

### 1. Rewriting Local History with git rebase -i

Interactive rebase opens your editor with commits listed **oldest-to-newest** (top to bottom) so you can reorder, fold, rename, split, or drop noisy WIP commits.

**git rebase -i HEAD~4 (Editor Todo List):**

```bash
pick 1a2b3c4 feat: add login endpoint
fixup 5e6f7a8 wip: fix lint typo     # Folds into 1a2b3c4, drops msg
reword 9c8d7e6 feat: add session db  # Pauses to edit commit message
drop 4f5a6b7 debug: print tokens     # Deletes commit completely
```

### 2. Rebase Action Commands

| Verb | Key | Effect |
|---|---|---|
| pick | p | Keep commit as-is |
| reword | r | Keep diff, edit msg |
| edit | e | Pause to amend/split |
| squash | s | Fold up + edit msgs |
| fixup | f | Fold up + discard msg |
| drop | d | Remove commit |
| exec | x | Run shell/test cmd |

### 3. --autosquash & git commit --fixup (Pro Workflow)

**Mark Fixes While Coding, Fold Automatically Later:**

```bash
# Found a typo in commit 1a2b3c4? Tag the fix directly:
git commit --fixup 1a2b3c4
# Before opening PR, auto-reorder & fold all fixup! commits:
git rebase -i --autosquash main
# Enable autosquash forever + verify every commit compiles:
git config --global rebase.autoSquash true
git rebase -i -x "pytest -q" main
```

### 4. Splitting One Big Commit

1. Mark commit as `edit` (`e`) in `rebase -i`.
2. Run `git reset HEAD~1` (unstages edits to disk).
3. Stage & commit part 1 (`git add -p`), then part 2.
4. Finish with `git rebase --continue`.

### 5. Pro Tip

> [!NOTE]
> `git rebase -i --root` even lets you edit or squash the very first root commit of a repository!

### 6. Common Mistakes

- ❌ Deleting all lines and saving in editor thinking it aborts (an empty file DROPS every commit! Quit with error or `--abort`).
- ❌ Interactive rebasing commits already merged to `main`.

### 7. Key Points

- ✅ `fixup` merges diff into previous commit cleanly.
- ✅ `--autosquash` + `--fixup` saves manual sorting.
- ✅ `-x "npm test"` ensures every commit stays green.

---

## Page 23 — Git Bisect: Bug Search

*Pinpoint the Exact Regression Commit in O(log2 N) Steps Manual or Automated*

> [!TIP]
> Always finish with git bisect reset to return HEAD to your branch!

### 1. Binary Search Across Commit History

```mermaid
flowchart LR
    N0["bisect start — bad + good"] --> N1["Git tests — midpoint"]
    N1 --> N2["Mark good — or bad"]
    N2 --> N3["First bad — commit!"]
```

**Terminal — manual bisect session:**

```bash
$ git bisect start
$ git bisect bad                  # HEAD is broken
$ git bisect good v2.3.0          # v2.3.0 worked!
Bisecting: 512 revisions left to test (~9 steps)
# ...test midpoint, then mark:
$ git bisect good                 # or: git bisect bad
$ git bisect reset                # Return to normal branch!
```

### 2. O(log2 N) Speed

| Commits | Max Tests |
|---|---|
| 100 | ~7 steps |
| 1,000 | ~10 steps |
| 10,000 | ~14 steps |
| 1,000,000 | ~20 steps |

You can also pass `good` and `bad` up front: `git bisect` `start HEAD v2.3.0`.

### 3. Hands-Free Debugging with git bisect run

**Let a Test Script Find the Bug Automatically:**

```bash
git bisect start HEAD v2.3.0
git bisect run pytest tests/test_checkout.py
```

**Output:**

```text
8d1c40a9f2 is the first bad commit
Author: ...
  refactor(cart): cache discount rate
```

**Exit code contract:** `0` = good; `1..127` (except `125`) = bad; `125` = skip untestable commit (e.g., broken build). Any other code aborts.

### 4. Skipping & Replaying

**Handle Broken Builds:**

```bash
# Skip commit that won't compile:
git bisect skip
# Narrow to specific folder:
git bisect start -- src/auth/
# Save or replay log:
git bisect log > bisect.log
git bisect replay bisect.log
```

### 5. Pro Tip

> [!NOTE]
> Use `git bisect terms --term-old=fast --term-` `new=slow` when hunting a performance regression instead of a crash!

### 6. Common Mistakes

- ❌ Forgetting `git bisect reset` and leaving the repo in detached bisect HEAD.
- ❌ Leaving the test file modified (untracked test scripts stay clean; tracked ones block checkout).

### 7. Key Points

- ✅ Binary search finds 1 bad commit in ~10 steps per 1,000 commits.
- ✅ `git bisect run <cmd>` fully automates reproduction.
- ✅ Exit `125` skips unbuildable commits cleanly.

---

## Page 24 — Git Blame & Pickaxe Search

*Code Archaeology with -w, -C, -L Line History & Pickaxe -S / -G Diff Search*

> [!TIP]
> Use git blame to understand WHY code exists, not to point fingers!

### 1. Smart Line Attribution with git blame

**Ignore Whitespace & Track Moved/Copied Code:**

```bash
git blame -w -M -C -L 40,44 src/auth.py
```

**Output:**

```text
7c2e19a1 (Alex 2025-11-04 40) def verify(token):
9b02e410 (Sam  2026-01-18 41)   if not token:
9b02e410 (Sam  2026-01-18 42)     return False
```

| Flag | What It Does |
|---|---|
| -w | Ignore indentation / whitespace-only edits |
| -M | Detect lines moved within the same file |
| -C | Detect lines copied/moved from other files |
| -L 40,60 | Annotate only lines 40 through 60 |

### 2. Track Function Evolution

**Full History of One Function:**

```bash
# Every commit touching fn:
git log -L :verify:src/auth.py
# Or line range over time:
git log -L 40,65:src/auth.py
```

`git log -L` traces a function across edits even as line numbers shift!

### 3. Pickaxe Search: Finding When Code Was Added or Deleted (-S vs -G)

**Search Across Full Commit Diff History:**

```bash
# -S finds commits where occurrence COUNT of string changed (added/removed):
git log -S "MAX_RETRIES" -p
# -G finds commits whose diff patch matches a regex (even if count unchanged):
git log -G "timeout\s*=\s*[0-9]+" --oneline
# Search deleted file history:
git log --all --full-history -- "**/legacy_auth.py"
```

### 4. Ignore Formatter Noise

Hide mass Prettier/Black commits from `git blame` using a tracked ignore file:

**.git-blame-ignore-revs:**

```bash
# Prettier reformat
4a91c028f3e210d17b904...
# Repo config:
git config blame.ignoreRevsFile \
  .git-blame-ignore-revs
```

### 5. Pro Tip

> [!NOTE]
> Want the commit BEFORE a line was overwritten? Run `git blame <sha>~1 -- file.py` to peel back layers!

### 6. Common Mistakes

- ❌ Running plain `git blame` without `-w` and blaming a re-indenter instead of the author.
- ❌ Using `--grep` (searches commit messages) when you meant `-S` (searches code diffs).

### 7. Key Points

- ✅ `-w -M -C` reveals true code origins past formatting.
- ✅ `git log -S` finds when a symbol appeared or vanished.
- ✅ `.git-blame-ignore-revs` keeps blame useful after formatters.

---

## Page 25 — Git Worktree Parallel Branches

*Check Out Multiple Branches Simultaneously Without Stashing or Re-Cloning*

> [!TIP]
> Use git worktree add for urgent hotfixes and long-running PR reviews!

### 1. Creating & Listing Worktrees

**Add Sibling Checkout Folders:**

```bash
# New branch from main in sibling:
git worktree add ../app-hotfix \
  -b fix/prod main
# Existing branch:
git worktree add ../app-pr pr-142
# Inspect active worktrees:
git worktree list
```

Pro teams often clone with `git clone --bare <url>` `.bare` so every branch sits in its own clean peer directory.

### 2. Why Worktree Beats Stash

- **Zero context switching:** Keep IDE, dev server, and `node_modules` intact in your main folder.
- **Parallel builds & tests:** Run long test suite in `../` `app-pr` while coding in `../app`.
- **Instant sync:** Commits made in one worktree are visible in all others immediately.
- **Clean isolation:** No forgotten stashes or accidentally committed debug flags.

### 3. Moving, Locking & Pruning

**Worktree Lifecycle Maintenance:**

```bash
# Move worktree to new path:
git worktree move ../app-pr ../pr
# Cleanly remove linked folder:
git worktree remove ../app-hotfix
# If folder was deleted manually:
git worktree prune
# Lock on removable drive:
git worktree lock ../app-ext
```

### 4. Pro Tip

> [!NOTE]
> Need to inspect `main` quickly while `main` is checked out elsewhere? Use `git worktree add --detach` `../tmp main`!

### 5. Common Mistakes

- ❌ Putting a worktree folder INSIDE the tracked repository (always use sibling `../` or bare-repo layouts).
- ❌ Trying to check out the exact same branch in two worktrees at once (Git locks it for safety!).

### 6. Key Points

- ✅ Worktrees share 1 `.git/` database (saves disk & fetches).
- ✅ Each worktree has its own Working Tree, Index & `HEAD`.
- ✅ One branch can be checked out in at most 1 worktree.

---

## Page 26 — Git Tags & Releases

*Annotated vs Lightweight Tags, Semantic Versioning & Safe Tag Publishing*

> [!TIP]
> Always use annotated tags (-a -m) for releases; skip plain git push --tags!

### 1. Annotated vs Lightweight Tags

| Property | Annotated Tag (-a) | Lightweight Tag |
|---|---|---|
| Git object type | Full tag object in .git/objects | Just a ref pointer in .git/refs/tags/ |
| Stores metadata? | Yes: tagger, date, message, GPG/SSH sig | No: points straight to commit SHA |
| git describe default | Recognized cleanly for release versions | Ignored unless --tags passed |
| Recommended for | Public releases (v1.4.0, v2.0.0) | Private temporary local bookmarks |

**Create & Inspect Annotated Release Tag:**

```bash
git tag -a v2.4.0 -m "Release v2.4.0: WebSocket pooling"
git show v2.4.0
```

### 2. Semantic Versioning (SemVer)

Release format: `vMAJOR.MINOR.PATCH`

- **MAJOR:** Breaking API changes (`v3.0.0`).
- **MINOR:** Backward-compatible features (`v2.5.0`).
- **PATCH:** Backward-compatible bugfixes (`v2.4.1`).
- **Pre-release:** `v2.5.0-rc.1`.

### 3. Listing, Pushing & Describing Tags

**Publish Specific Release Tags Safely:**

```bash
git tag -l "v2.4.*" --sort=-v:refname
git push origin v2.4.0          # Push ONLY this tag
git push --follow-tags          # Push commits + reachable annotated tags
git describe --tags --always    # Human-readable build version
```

**Output:**

```text
v2.4.0-3-g9f3a21c   (3 commits past v2.4.0 at SHA 9f3a21c)
```

### 4. Deleting & Fixing Tags

**Remove Wrong Tag:**

```bash
# Delete locally:
git tag -d v2.4.0
# Delete from remote:
git push origin --delete \
  tag v2.4.0
# Check out tag (detached):
git switch --detach v2.4.0
```

### 5. Pro Tip

> [!NOTE]
> Set `git config --global tag.sort -v:refname` so `v2.10.0` sorts cleanly above `v2.2.0` instead of ASCII order!

### 6. Common Mistakes

- ❌ Running `git push --tags` blindly (pushes private local scratch tags too -- use `--follow-tags`).
- ❌ Moving an already-published tag SHA (breaks cached CI/package checksums; bump patch instead).

### 7. Key Points

- ✅ Annotated tags (`-a`) support release notes & signing.
- ✅ `--follow-tags` pushes only reachable annotated tags.
- ✅ `git describe` gives clean version strings for builds.

---

## Page 27 — Git Conventional Commits & Hygiene

*Structured Commit Messages, Atomic Commits & Automated Changelog / SemVer Generation*

> [!TIP]
> Write commit subjects in imperative mood: 'Add feature', not 'Added feature'!

### 1. Conventional Commits Specification v1.0

**Standard Message Structure:**

```bash
<type>[optional (<scope>)][!]: <imperative description <= 50 chars>
[optional body explaining WHY the change is needed, wrapped at 72 chars]
[optional footer(s): BREAKING CHANGE: ..., Closes #412]
```

**Real-World Examples:**

```bash
feat(auth)!: require PKCE for public OAuth clients
Legacy implicit flow tokens leaked via browser history.
BREAKING CHANGE: implicit grant endpoint removed; migrate to /oauth/pkce.
Refs: #891
```

### 2. Commit Type -> SemVer

| Type | SemVer | Purpose |
|---|---|---|
| feat | MINOR | New user feature |
| fix | PATCH | Bug fix |
| ! / BREAKING | MAJOR | Breaking API change |
| refactor | - | Code cleanup only |
| perf | PATCH | Speed improvement |
| docs / test | - | Docs or tests |
| chore / ci | - | Build / CI config |

### 3. The 5 Rules of Atomic Commits

1. **One logical concern** per commit (easy to revert or bisect).
2. **Repo builds & passes tests** at every single commit.
3. **Subject <= 50 chars**, capitalized or lower-case consistently, no trailing period.
4. **Imperative verb:** completes "If applied, this commit will ___".
5. **Body explains WHY**, because `git diff` already shows WHAT.

### 4. PR & Branch Commit Hygiene

- **Separate refactors from behavior changes:** Rename/move files in commit 1, implement new logic in commit 2 so reviewers see real diffs clearly.
- **Keep PRs small (< 300-400 lines):** Studies show defect detection drops sharply on huge 1,500-line PRs.
- **Never commit generated clutter or commented-out dead code:** Git already remembers deleted code forever!
- **Link issues cleanly in footers:** `Fixes #123` or `Closes #456` auto-closes tickets on merge.

### 5. Pro Tip

> [!NOTE]
> Set `git config --global commit.template` `~/.gitmessage.txt` to pre-fill your commit checklist template!

### 6. Common Mistakes

- ❌ Writing vague commit messages like `fix`, `wip`, `updates`, or `addressed comments`.
- ❌ Mixing a giant formatter pass with a subtle logic bugfix in one commit.

### 7. Key Points

- ✅ Conventional Commits automate changelogs & SemVer.
- ✅ Atomic commits make `git bisect` and `revert` painless.
- ✅ Use body text for motivation, constraints & trade-offs.

---

## Page 28 — Git Client & CI Hooks

*Automating Linting, Secret Checks & Commitlint with Husky, Lefthook & lint-staged*

> [!TIP]
> Client hooks speed feedback, but CI MUST re-verify because --no- verify skips local hooks!

### 1. Git Hook Lifecycle & Execution Flow

```mermaid
flowchart LR
    N0["git commit — (Triggered)"] --> N1["pre-commit — (lint-staged)"]
    N1 --> N2["commit-msg — (commitlint)"]
    N2 --> N3["Commit OK! — (pre-push tests)"]
```

Hooks live in `.git/hooks/` as executable scripts (exit `0` = allow, non-zero = block). Because `.git/` is never committed, teams use **Lefthook**, **Husky**, or **pre-commit** to version-control hooks in the repo!

### 2. Key Client & Server Hooks

| Hook | Runs When... |
|---|---|
| pre-commit | Before commit msg edit |
| commit-msg | Validates commit text |
| pre-push | Before upload to remote |
| post-merge | After pull/merge finishes |
| pre-receive | Server rejects bad push |

### 3. Lefthook (Fast YAML Hooks)

**lefthook.yml (Polyglot & Parallel):**

```bash
pre-commit:
  parallel: true
  commands:
    lint:
      glob: "*.{ts,tsx}"
      run: npx eslint {staged_files}
commit-msg:
  commands:
    msg:
      run: npx commitlint --edit {1}
```

### 4. Husky + lint-staged & core.hooksPath

**package.json (Husky v9 + lint-staged on Staged Files Only):**

```json
{
  "scripts": { "prepare": "husky" },
  "lint-staged": {
    "*.{ts,js}": ["eslint --fix", "prettier --write"],
    "*.py": ["ruff check --fix"]
  }
}
```

Zero dependencies needed for simple scripts: track `.githooks/` in repo and run `git config core.hooksPath` `.githooks`!

### 5. Pro Tip

> [!NOTE]
> Keep `pre-commit` under **2-3 seconds** by scanning ONLY `{staged_files}`; run full integration suites in `pre-push` or CI!

### 6. Common Mistakes

- ❌ Relying solely on client hooks for security (anyone can pass `git commit --no-verify`).
- ❌ Linting the whole repo on `pre-commit` instead of only staged files.

### 7. Key Points

- ✅ Track hooks in repo via Lefthook, Husky, or `.githooks/`.
- ✅ Run `lint-staged` so formatting stays fast and scoped.
- ✅ Mirror every hook check inside required CI pipelines.

---

## Page 29 — Git Cleanup, Shallow & Sparse

*Safely Deleting Untracked Files (clean -nd) & Scaling Huge Repos with Partial/Sparse Clones*

> [!TIP]
> ALWAYS run git clean - nd (dry-run) before git clean -fd!

### 1. Cleaning Untracked Files Safely with git clean

`git reset --hard` leaves untracked files behind. Use `git clean` to wipe stray untracked artifacts -- **always** **preview with** `-n` **first** because deleted untracked files are NOT in Git!

**Dry-Run First, Then Clean:**

```bash
git clean -nd              # Step 1: Preview files & dirs (-n dry-run, -d dirs)
git clean -fd              # Step 2: Delete untracked files & dirs (-f force)
git clean -fdx             # CAUTION: also deletes ignored files (.env, build/!)
```

**Output:**

```text
Would remove temp_dump.json
Would remove scratch_logs/
```

### 2. clean Flags Matrix

| Flag | Meaning |
|---|---|
| -n | Dry-run preview (safe) |
| -f | Force delete (required) |
| -d | Include untracked dirs |
| -x | Also delete ignored files! |
| -X | Delete ONLY ignored files |
| -i | Interactive menu |

### 3. Shallow & Blobless Partial Clones for Huge Repos

| Clone Strategy | Command | Best Use Case |
|---|---|---|
| Shallow clone | git clone --depth 1 `<url>` | Fast disposable CI builds (no history needed) |
| Blobless partial | git clone --filter=blob:none `<url>` | Full commit history, fetches file blobs lazily! |
| Treeless partial | git clone --filter=tree:0 `<url>` | Ultra-tiny CI/bot clones |

`--filter=blob:none` gives instant `git log` / `git blame` speed on 10GB+ monorepos while downloading only checked-out file versions.

### 4. Sparse Checkout & Maintenance

**Checkout Only 1 Monorepo Folder:**

```bash
git clone --filter=blob:none \
  --no-checkout <url> repo
cd repo
git sparse-checkout set \
  --cone services/payments
git checkout main
git maintenance start
```

`maintenance start` runs background prefetch & gc!

### 5. Pro Tip

> [!NOTE]
> Use `git clean -fdX` (uppercase `X`) to wipe ONLY ignored build caches (`dist/`, `target/`) without touching your untracked notes!

### 6. Common Mistakes

- ❌ Running `git clean -fdx` and accidentally deleting `.env` secrets or IDE configs!
- ❌ Using `--depth 1` for active dev work (breaks `blame`, `bisect`, and some merges).

### 7. Key Points

- ✅ Always preview `git clean -nd` before `-fd`.
- ✅ `--filter=blob:none` shrinks huge clones dramatically.
- ✅ `sparse-checkout --cone` restricts checked-out dirs.

---

## Page 30 — Git Submodules, Subtrees & Monorepo

*Choosing the Right Architecture for Shared Code Across Projects & Teams*

> [!TIP]
> Prefer versioned packages or a monorepo before reaching for git submodules!

### 1. Working With Submodules

**Essential Submodule Commands:**

```bash
# Add submodule:
git submodule add <url> vendor/x
# Clone repo + all submodules:
git clone --recurse-submodules \
  <url>
# Update & inspect diff:
git submodule update --init
git diff --submodule=log
```

### 2. Working With Subtrees

**Squashed Subtree Sync:**

```bash
# Add prefix folder cleanly:
git subtree add --prefix=libs/ui \
  <url> main --squash
# Pull & push upstream changes:
git subtree pull --prefix=libs/ui \
  <url> main --squash
git subtree push --prefix=libs/ui \
  <url> feat/ui-fix
```

### 3. Monorepo Scale Toolkit

- **CI path filters:** Only build/test services touched by PR paths.
- `CODEOWNERS`**:** Require domain team review per directory.
- **Sparse checkout + partial clone:** Keep developer `status` fast at 100k+ files.
- **Merge queues:** Prevent broken `main` when PR velocity is high.

### 4. Pro Tip

> [!NOTE]
> Set `git config --global submodule.recurse true` so `git switch` and `git pull` keep submodules synced automatically!

### 5. Common Mistakes

- ❌ Editing inside a submodule while in detached HEAD and forgetting to push the submodule BEFORE pushing parent!
- ❌ Picking monorepo without affected-path CI caching.

### 6. Key Points

- ✅ Submodules pin an exact external commit SHA via `.gitmodules`.
- ✅ Subtrees embed code directly for frictionless clones.
- ✅ Monorepos enable atomic multi-service refactoring.

---

## Page 31 — Git Internals: Objects & DAG

*How Blobs, Trees, Commits, Packfiles & Content-Addressed Hashing Power .git/*

> [!TIP]
> Inspect any object inside .git/objects with git cat-file -p `<sha>`!

### 1. The 4 Immutable Object Types

| Type | Stores |
|---|---|
| blob | Raw file bytes (no name!) |
| tree | Dir entries + modes + SHAs |
| commit | Root tree, parent(s), msg |
| tag | Signed annotated tag ref |

Identical file contents anywhere in history share ONE deduplicated blob!

### 2. Plumbing Commands (cat-file)

**Peek Inside .git/objects:**

```bash
git rev-parse HEAD
git cat-file -t HEAD
git cat-file -p HEAD
git ls-tree HEAD
```

**Output:**

```text
commit
tree 9b42c1...
parent 4d2c91...
100644 blob b1c2... README.md
```

Also hash any raw text manually: `echo 'hi' | git` `hash-object --stdin`.

### 3. Packfiles & Git Maintenance

- New objects start as zlib-compressed **loose files** in `.git/objects/ab/cdef...`.
- `git gc` / `git repack` bundles loose objects into delta-compressed `.pack` + `.idx` files.
- **Commit-graph** cache speeds `git log --graph` by 5-10x on huge repos!
- `git verify-pack -v` inspects delta chains inside packfiles.

### 4. Pro Tip

> [!NOTE]
> Notice `blob` objects store ZERO filename metadata -- renaming a file reuses the exact same blob SHA with a new `tree` entry!

### 5. Common Mistakes

- ❌ Editing files inside `.git/objects/` manually (corrupts SHA integrity checks!).
- ❌ Deleting `.git/` thinking it's a build cache (destroys local history & stashes).

### 6. Key Points

- ✅ Git is a content-addressed Merkle DAG.
- ✅ Commits link backward to parent commit(s) and 1 root `tree`.
- ✅ `git cat-file -p` reveals any object's true contents.

---

## Page 32 — Git Merge vs Rebase vs Squash

*Choosing the Right PR Integration Strategy for Clean History, Bisect & Audits*

> [!TIP]
> Squash messy PRs into 1 atomic commit, or rebase clean PRs for linear history!

### 1. Merge Commit (--no-ff)

```mermaid
flowchart LR
    N0["PR Commits"] --> N1["Merge M"]
    N1 --> N2["main"]
```

- Never rewrites commit SHAs.
- Easy to revert an entire PR (`git revert -m 1 M`).
- Use `git log --first-parent` for clean PR-level `main` history.

**Inspect & Merge:**

```bash
git merge --no-ff feat/api
git log --first-parent -n 5
```

### 2. Squash & Merge

```mermaid
flowchart LR
    N0["5 WIPs"] --> N1["1 Clean PR"]
    N1 --> N2["main"]
```

- Eliminates `fix typo` / `wip` noise from `main` forever.
- Delete source branch right after squash (don't reuse it!).
- Pair with PR title linted as Conventional Commit!

**CLI Equivalent:**

```bash
git merge --squash feat/api
git commit -m "feat: add API"
```

### 3. Rebase & Merge

```mermaid
flowchart LR
    N0["Rebase"] --> N1["FF Slide"]
    N1 --> N2["main"]
```

- Keeps zero merge commits and clean per-step blame/bisect.
- Requires clean local commits (`rebase -i` before PR!).
- Stacked branches need `--onto` if rewritten.

**CLI Equivalent:**

```bash
git switch feat && git rebase main
git switch main
git merge --ff-only feat
```

### 4. Pro Tip

> [!NOTE]
> Golden combo: **Rebase locally** during feature work, then **Squash** or `--no-ff` **Merge** on PR approval!

### 5. Common Mistakes

- ❌ Keeping a branch alive AFTER squash-merging it into `main` (future merges conflict!).
- ❌ Using `--no-ff` on huge multi-person repos without `--first-parent` log filters.

### 6. Key Points

- ✅ Squash = 1 PR -> 1 commit on `main`.
- ✅ Rebase = linear history + granular commits.
- ✅ `--no-ff` = preserves full feature branch topology.

---

## Page 33 — Git Team Branching Workflows

*Comparing GitHub Flow, Trunk-Based Development & GitFlow for Modern CI/CD*

> [!TIP]
> Default to GitHub Flow or Trunk-Based unless you ship versioned installables!

### 1. GitHub Flow (Most Popular)

```mermaid
flowchart LR
    N0["main"] --> N1["feat PR"]
    N1 --> N2["CI + Review"]
    N2 --> N3["Deploy"]
```

- `main` is ALWAYS green and deployable.
- Every change uses a branch + PR + CI checks.
- Simple mental model with near-zero merge overhead.

**Typical Cycle:**

```bash
git switch -c feat/cart main
# commit -> push -> PR -> tag
git tag -a v1.8.2 -m "deploy"
```

### 2. Trunk-Based Development

```mermaid
flowchart LR
    N0["Tiny PR"] --> N1["CI Gate"]
    N1 --> N2["main"]
    N2 --> N3["Flag On"]
```

- Eliminates painful long-lived merge conflicts.
- Hide unfinished work behind **feature flags** & abstraction.
- Release branches cut ONLY if stabilizing v2.x.

**Fast Branch Lifetime (< 1 day):**

```bash
git switch -c fix/rate main
# small atomic PR -> CI green
# merge same day behind flag
```

### 3. GitFlow (Scheduled Releases)

```mermaid
flowchart LR
    N0["feat"] --> N1["develop"]
    N1 --> N2["release"]
    N2 --> N3["main+tag"]
```

- Supports multiple shipped client versions simultaneously.
- Hotfixes must merge back to BOTH `main` and `develop`.
- Overkill for continuous SaaS delivery.

**Release & Hotfix Cut:**

```bash
git switch -c release/2.4 develop
git switch -c hotfix/2.4.1 main
# merge hotfix -> main & develop
```

### 4. Pro Tip

> [!NOTE]
> Need environment separation (staging vs prod) in GitHub Flow? Deploy from `main` to staging -> promote immutable artifact/tag to prod!

### 5. Common Mistakes

- ❌ Using long-lived `dev`/`qa`/`staging` branches you merge between (causes constant drift & conflict hell!).
- ❌ Picking heavy GitFlow for a single-version web API.

### 6. Key Points

- ✅ Shorter branch lifespans = fewer merge conflicts.
- ✅ Trunk-Based relies on strong automated CI + feature flags.
- ✅ Keep `main` protected and always deployable.

---

## Page 34 — Git LFS & Purging Secrets

*Handling Large Binaries with Git LFS & Scrubbing Leaked Keys via git filter-repo*

> [!TIP]
> If you leak an API key in Git, ROTATE/ REVOKE the secret FIRST before rewriting history!

### 1. Tracking Large Binaries Cleanly with Git LFS

Git stores every version of every file forever. Committing 200MB assets directly bloats every clone permanently. **Git LFS** replaces large binaries in Git with tiny 130-byte text pointers stored via `.gitattributes`.

**Setup & Track Large Asset Extensions:**

```bash
git lfs install                 # Once per user account
git lfs track "*.psd"           # Writes rule to .gitattributes
git lfs track "*.onnx"
git add .gitattributes model.onnx
git commit -m "chore: track ONNX weights in LFS"
```

### 2. Good LFS Candidates

| Asset Type | Pattern |
|---|---|
| ML Weights | *.onnx / .pt |
| Design Files | *.psd / .fig |
| Audio/Video | *.mp4 / .wav |
| Archives | *.zip / .tar.gz |
| 3D Models | *.fbx / .glb |

Always commit `.gitattributes` with LFS rules!

### 3. Purging Leaked Secrets with git filter-repo

`git rm` only removes a secret from future commits -- the key remains visible in old commits! Use `git filter-` `repo` (replaces deprecated `filter-branch` and BFG) on a fresh mirror clone:

**Remove Leaked File or Replace Secret String Across All History:**

```bash
# 1. Clone a fresh mirror first:
git clone --mirror git@github.com:org/app.git
cd app.git
# 2a. Erase an entire file (.env) from ALL commits:
git filter-repo --path .env --invert-paths
# 2b. Or redact specific secret tokens inside files:
# expressions.txt contains: sk_live_12345==>REDACTED_KEY
git filter-repo --replace-text expressions.txt
# 3. Force push rewritten mirror & warn team to re-clone:
git push --force --all
```

### 4. Incident Response Steps

1. **REVOKE & ROTATE** the leaked key immediately (assume bots already scraped it!).
2. Purge file/string using `git filter-repo`.
3. Force-push all branches & tags; contact host support to clear PR caches.
4. Enable pre-commit & server **secret scanning** (gitleaks / push protection).

### 5. Pro Tip

> [!NOTE]
> Use `git filter-repo --analyze` to discover which huge forgotten files are bloating your `.git/` repo size!

### 6. Common Mistakes

- ❌ Thinking `git commit --amend` or `git rm` removes a secret after it was pushed.
- ❌ Using slow, error-prone `git filter-branch` instead of `git filter-repo`.

### 7. Key Points

- ✅ Git LFS keeps large binary history out of `.git/` `objects`.
- ✅ Committed secrets MUST be rotated + purged via `filter-repo`.
- ✅ Teammates must fresh-clone after a repo-wide history purge.

---

## Page 35 — Git SSH/GPG Commit Signing

*Cryptographic Commit & Tag Verification, SSH Keys (Git 2.34+) & Verified Badges*

> [!TIP]
> Use modern SSH signing (gpg.format ssh) with your existing Ed25519 key!

### 1. Why Cryptographic Signing Matters

Anyone can run `git config user.email "cto@company.com"` and forge commits under someone else's name! Signing commits and tags with your **private SSH or GPG key** proves authorship and earns the green **Verified** badge on Git hosting platforms.

| Method | Setup Effort | Key Expiry / Renewal | Recommended For |
|---|---|---|---|
| SSH Signing (Git 2.34+) | Very easy (reuses SSH key!) | No GPG keyring headaches | Most individual devs & modern teams |
| GPG Signing (OpenPGP) | Medium (gpg-agent + pinentry) | Supports subkeys & web of trust | Strict compliance / Debian / legacy PKI |
| Hardware YubiKey | Medium (sk-ed25519 / GPG) | Private key never leaves hardware | High-security production maintainers |

### 2. Verify Locally

**Check Commit Signatures:**

```bash
git log --show-signature -n 1
git verify-commit HEAD
git verify-tag v2.4.0
```

**Output:**

```text
Good "git" signature for
  alex@company.com with ED25519
```

### 3. Modern SSH Commit & Tag Signing Setup (Git 2.34+)

**Configure ~/.gitconfig for SSH Signing in 4 Commands:**

```bash
# 1. Generate an Ed25519 key if you don't have one:
ssh-keygen -t ed25519 -C "alex@company.com"
# 2. Configure Git to sign every commit and tag automatically:
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
git config --global tag.gpgSign true
```

Upload that `.pub` key to your Git host under **Signing Keys** (separate from Authentication Keys on GitHub!).

### 4. Local allowed_signers File

For `git log --show-signature` to verify SSH commits locally, map emails to public keys:

**~/.ssh/allowed_signers:**

```bash
alex@co.com ssh-ed25519 AAAA...
git config --global \
  gpg.ssh.allowedSignersFile \
  ~/.ssh/allowed_signers
```

### 5. Pro Tip

> [!NOTE]
> Enable **Require signed commits** in branch protection on `main` for supply-chain security!

### 6. Common Mistakes

- ❌ Adding an SSH key only as an Authentication key on GitHub (must ALSO add as a **Signing Key**!).
- ❌ Mismatched `user.email` vs key email causing `Unverified` badge.

### 7. Key Points

- ✅ `gpg.format ssh` removes all GPG agent setup pain.
- ✅ `commit.gpgsign true` signs commits automatically.
- ✅ `git log --show-signature` audits signed history.

---

## Page 36 — Git Power Aliases & Tools

*High-ROI .gitconfig Aliases, git rerere Conflict Memory, delta Pager & lazygit TUI*

> [!TIP]
> Enable rerere.enabled true so Git remembers how you solved recurring conflicts!

### 1. High-ROI ~/.gitconfig Aliases

**Add Under [alias] in ~/.gitconfig:**

```bash
[alias]
  st = status -sb
  sw = switch
  br = branch --sort=-committerdate
  lg = log --oneline --graph --decorate -n 20
  unstage = restore --staged --
  oops = commit --amend --no-edit
  pushf = push --force-with-lease --force-if-includes
  # Delete local branches whose remote tracking branch is gone:
  gone = "!git fetch -p && git branch -vv | awk '/: gone]/{print $1}' \
    | xargs -r git branch -D"
```

### 2. git rerere Magic

**Reuse Recorded Resolution** records every conflict you solve and auto-applies that exact fix if the same conflict repeats during long rebases!

**Enable Globally:**

```bash
git config --global \
  rerere.enabled true
# Always inspect auto-fixed:
git diff
```

### 3. delta: Pro Diff Pager

`delta` upgrades `git diff`, `show`, and `blame` with syntax highlighting, line numbers, and side-by-side layout.

**~/.gitconfig pager setup:**

```bash
[core]
  pager = delta
[delta]
  side-by-side = true
  line-numbers = true
```

### 4. Essential Ecosystem Tools & Modern Git Config Gems

| Tool / Setting | What It Gives You |
|---|---|
| lazygit (Terminal TUI) | Visual hunk staging, interactive rebase, reflog & branch tree in terminal |
| gh (GitHub CLI) | Create/checkout/watch PRs, issues & Actions straight from shell |
| help.autocorrect prompt | Asks confirmation on typo commands (e.g. 'git statsu' -> status) |
| column.ui auto | Multi-column compact display for git branch / git tag |
| transfer.fsckObjects true | Validates SHA integrity of fetched/received objects |

### 5. Pro Tip

> [!NOTE]
> Need to forget a wrong `rerere` resolution? Run `git` `rerere forget <path>` to clear cached resolution for that file!

### 6. Common Mistakes

- ❌ Aliasing `push --force` instead of `--force-with-` `lease --force-if-includes`.
- ❌ Blindly committing a `rerere` auto-resolution without running `git diff` + tests first.

### 7. Key Points

- ✅ `rerere.enabled true` saves huge time on repeat rebase conflicts.
- ✅ `delta` makes diff reading effortless and catches bugs.
- ✅ `lazygit` accelerates interactive staging and rebasing.

---

## Page 37 — Git Fixing Detached HEAD

*Understanding Detached HEAD State & Rescuing Commits in Every Scenario*

> [!TIP]
> Before leaving a detached HEAD with new commits, run git switch -c `<branch>`!

### 1. Attached vs Detached HEAD State

```mermaid
flowchart LR
    subgraph Attached["Attached HEAD (Normal)"]
        AH["HEAD"] --> AM["main"] --> AC3["C3"]
    end
    subgraph Detached["Detached HEAD (No Branch!) — Save via switch -c"]
        DH["HEAD"] --> DC4["C4"]
        DC3["C3"] --> DC4
    end
```

Normally `HEAD` points to a **branch name** (`main`), which moves forward when you commit. In **detached HEAD**, `HEAD` points straight to a raw **commit SHA** (e.g., after `git checkout v2.4.0`, `git switch --detach HEAD~3`, or checking out `origin/main`).

### 2. Spotting Detached HEAD

**Terminal — git status & switch warning:**

```bash
$ git status -sb
## HEAD (no branch)
$ git switch main
Warning: you are leaving 2
commits behind, not connected
to any of your branches:
  a1b2c3d feat: test cache
```

Git even prints the exact SHA to rescue!

### 3. Case 1: No New Commits

You only inspected an old tag or commit and made **zero new commits**.

**Simply Switch Back:**

```bash
git switch main
# Or return to prior branch:
git switch -
# Or detach safely on purpose:
git switch --detach v2.4.0
```

### 4. Case 2: Keep New Commits!

You made commits `C4, C5` while detached and want to keep them cleanly!

**Attach a New Branch Right Here:**

```bash
git switch -c feat/saved-work
# Now HEAD -> feat/saved-work
# C4, C5 are permanently safe!
# Or fast-forward main to HEAD:
git branch -f main HEAD
```

### 5. Case 3: Already Switched Away!

Switched back to `main` and Git warned `leaving 2` `commits behind`? Rescue via reflog:

**Reflog Rescue:**

```bash
git reflog -n 5
# Grab orphaned SHA (a1b2c3d):
git switch -c rescue a1b2c3d
# Or inspect orphaned graph:
git log --oneline a1b2c3d -n 4
```

### 6. Pro Tip

> [!NOTE]
> Want to attach detached commits onto an existing branch `main`? Create `tmp` (`switch -c tmp`), then `switch main` and `merge tmp`!

### 7. Common Mistakes

- ❌ Ignoring the `detached HEAD` banner and working for days without attaching a branch.
- ❌ Trying `git checkout origin/main` expecting a local branch (use `git switch main`!).

### 8. Key Points

- ✅ Detached HEAD is normal during `bisect` or tag inspection.
- ✅ `git switch -c <name>` immediately saves detached commits.
- ✅ `git reflog` recovers orphaned commits left behind.

---

## Page 38 — Git Rebase Conflicts & --abort

*Why Rebase Conflicts Flip --ours/--theirs, Step-by-Step Recovery & Safety Nets*

> [!TIP]
> In a rebase conflict, NEVER run git commit; run git add then git rebase --continue!

### 1. Why --ours and --theirs Flip During Rebase!

During `git rebase main`, Git first checks out `main` (temporarily detached!), then replays each of your feature commits on top. That flips what `HEAD` (`--ours`) and incoming (`--theirs`) mean!

| Side Flag | During git merge main | During git rebase main |
|---|---|---|
| --ours (HEAD) | YOUR feature branch | **UPSTREAM main branch!** |
| --theirs | Incoming main branch | **YOUR replayed feature commit!** |

### 2. Rebase Conflict Loop

```mermaid
flowchart LR
    N0["Conflict — Pause"] --> N1["Fix + git add"]
    N1 --> N2["rebase --continue"]
```

Because commits replay one-by-one, you may resolve 1-2 commits sequentially before finishing.

### 3. Step-by-Step Rebase Conflict Recovery

**Resolve Cleanly Without Losing Commits:**

```bash
# 1. Check which files conflicted and which commit is replaying:
git status
# 2. Edit conflicted files (remove <<<<<<<, |||||||, =======, >>>>>>> markers)
git diff --check
# 3. Stage resolved files (do NOT run git commit!):
git add src/app.py
# 4. Advance rebase to next commit:
git rebase --continue
```

### 4. --abort, --skip & ORIG_HEAD

**Escape Hatches:**

```bash
# Cancel entire rebase safely:
git rebase --abort
# Drop empty/redundant commit:
git rebase --skip
# Undo EVEN AFTER rebase finished:
git reset --hard ORIG_HEAD
```

### 5. Pro Tip

> [!NOTE]
> If a long feature branch has 15 tiny commits that conflict repeatedly with `main`, **squash your** **branch first** (`rebase -i`) -> only 1 conflict pass!

### 6. Common Mistakes

- ❌ Running `git rebase --skip` on real code conflicts (silently DROPS your commit!).
- ❌ Using `--ours` in rebase thinking it keeps your feature code.

### 7. Key Points

- ✅ `git rebase --abort` restores exact pre-rebase state.
- ✅ In rebase: `ours` = target base; `theirs` = your commit.
- ✅ `ORIG_HEAD` saves pre-rebase tip even after finish.

---

## Page 39 — Git Line Endings & .gitattributes

*Stopping CRLF vs LF Phantom Diffs Across Windows, macOS & Linux with .gitattributes*

> [!TIP]
> Never rely on local core.autocrlf alone; commit a .gitattributes file in the repo!

### 1. Why Line Endings Break Diffs & Scripts

Windows uses `CRLF` (`\r\n`), while Linux/macOS use `LF` (`\n`). Without repo rules, saving a file can flip every single line in `git diff`, or check out `LF` scripts with `CRLF` that fail inside Docker (`env: bash\r: No such file`)!

| Setting | On Checkout | On Commit | Best Platform |
|---|---|---|---|
| core.autocrlf = true | Converts LF -> CRLF | Converts CRLF -> LF | Windows (if no .gitattributes) |
| core.autocrlf = input | Leaves untouched | Converts CRLF -> LF | macOS / Linux |
| core.autocrlf = false | Leaves untouched | Leaves untouched | When .gitattributes handles all |

### 2. Priority Hierarchy

1. `.gitattributes` rules in repo (**highest, shared** **by team**).
2. `core.eol` local setting.
3. `core.autocrlf` fallback. Committing `.gitattributes` guarantees every contributor & CI runner gets identical line endings.

### 3. Production .gitattributes Standard Template

**Commit .gitattributes at Repo Root:**

```bash
# Default: normalize text files to LF inside repo
* text=auto eol=lf
# Force LF on shell scripts, Dockerfiles & CI configs
*.sh text eol=lf
Dockerfile text eol=lf
# Force CRLF on Windows batch/PowerShell scripts if needed
*.bat text eol=crlf
# Explicitly mark binary files so Git NEVER corrupts bytes
*.png binary
*.pdf binary
# Collapse noisy lockfiles in PR diffs
package-lock.json linguist-generated=true
```

### 4. Fix an Existing Messy Repo

**Renormalize Once Cleanly:**

```bash
# 1. Commit .gitattributes first
# 2. Ensure clean working tree
git add --renormalize .
git status
git commit -m \
  "chore: normalize line endings"
```

Add that commit SHA to `.git-blame-ignore-revs`!

### 5. Pro Tip

> [!NOTE]
> Pair `.gitattributes` with an `.editorconfig` file so editors format `end_of_line = lf` while typing!

### 6. Common Mistakes

- ❌ Letting Windows `autocrlf=true` convert `.sh` scripts to `CRLF` when mounted into Linux Docker containers.
- ❌ Forgetting `binary` on custom binary formats (`.bin`, `.dat`) and corrupting them.

### 7. Key Points

- ✅ `.gitattributes` overrides inconsistent local `autocrlf`.
- ✅ `git add --renormalize .` cleans legacy line endings safely.
- ✅ `linguist-generated=true` hides lockfile noise in PRs.

---

## Page 40 — Git PR Review & CI Hygiene

*Authoring Fast-Review PRs, CODEOWNERS, Protected Branches & gh CLI Automation*

> [!TIP]
> Always self-review your full PR diff with git diff main...HEAD before requesting review!

### 1. Authoring High-Signal Pull Requests

- **Small, single-purpose scope:** Aim for < 300 changed lines; split huge tasks into sequential stacked PRs.
- **Write a helpful PR description:** Summarize **what changed**, **why this design**, **how tested**, plus screenshots for UI.
- **Self-review first:** Run `git diff main...HEAD` locally to catch leftover debug logs, dead imports, or missing tests.
- **Draft PRs early:** Open a Draft PR to trigger CI and share architecture early without wasting reviewer time.

### 2. CODEOWNERS File

**.github/CODEOWNERS:**

```bash
*              @core-team
/docs/         @docs-writers
/src/billing/  @payments-eng
*.sql          @dba-reviewers
```

Auto-assigns domain reviewers and enforces ownership gates.

### 3. CI Status Gates, Merge Queues & gh CLI

**Fast PR Lifecycle From Terminal (gh CLI):**

```bash
gh pr create --fill --draft           # Open draft PR from commits
gh pr checks --watch                  # Live-stream CI build/test results
gh pr checkout 142                    # Test a teammate's PR locally
gh pr merge --squash --delete-branch  # Merge & clean branch automatically
```

Configure branch rules on `main`: require PR approval, passing CI checks, up-to-date branch (`merge queue`), and linear history!

### 4. Clean Review Etiquette

- ✅ Distinguish blocking issues (`[blocker]`) from optional polish (`[nit]`).
- ✅ Add new fix commits during active review so reviewers can inspect incremental diffs!
- ✅ Squash fixup commits only right before final merge.

### 5. Pro Tip

> [!NOTE]
> Enable **Merge Queue** on active repos so CI tests the combined `main + PR` state right before landing!

### 6. Common Mistakes

- ❌ Force-pushing a rebase mid-review (breaks reviewer's incremental diff view!).
- ❌ Bypassing required CI gates with admin overrides.

### 7. Key Points

- ✅ Self-reviewing `main...HEAD` catches 80% of silly mistakes.
- ✅ `CODEOWNERS` + required CI protects `main` quality.
- ✅ Keep review feedback specific, kind, and actionable.

---

## Page 41 — Git Top 10 Disasters Playbook

*Calm, Exact Step-by-Step Recovery Commands for Every Classic Git Emergency*

> [!TIP]
> Step 0 in ANY Git panic: STOP, take a breath, and run git branch backup!

### 1. Golden Recovery Rule

> [!NOTE]
> Make a quick backup ref (`git branch emergency-` `bak`) BEFORE running any recovery command so you can't make things worse!

### 2. Panic Anti-Patterns

- ❌ Deleting the local repo folder and re-cloning when stuck (loses `reflog` & stashes!).
- ❌ Running `git reset --hard` or `git clean -fdx` in panic before checking `git status`.

### 3. Recovery Checklist

- ✅ Check `git status` to see active merge/rebase/ bisect mode.
- ✅ Use `--abort` to exit any in-progress operation.
- ✅ Inspect `git reflog` for any committed snapshot.

---

## Page 42 — Git Pro Mastery Checklist

*Complete Competency Roadmap & Modern Production ~/.gitconfig Starter Profile*

> [!TIP]
> Bookmark this page: copy the Modern .gitconfig profile on every new dev machine!

### 1. 8 Pillars of Modern Git Mastery

- **1. 3 Areas:** Work/Index/Repo
- **2. Hunk Stage:** add -p / restore
- **3. Safe Sync:** fetch / ff-only
- **4. Rewriting:** rebase -i / --onto
- **5. Time Travel:** reflog / bisect
- **6. Parallelism:** worktree / stash
- **7. Internals:** DAG / cat-file
- **8. Security:** SSH Sign / filter

### 2. Daily 7-Command Core

1. `git status -sb` (inspect state)
2. `git switch -c <branch>` (isolate)
3. `git add -p` (atomic hunks)
4. `git diff --staged` (audit)
5. `git commit` (save snapshot)
6. `git fetch --prune` (sync safely)
7. `git log --oneline --graph`

### 3. Local & History Craft

- ✅ Prefer `switch` and `restore` over `checkout`.
- ✅ Stage atomic hunks with `git add -p`.
- ✅ Clean WIP commits with `rebase -i --autosquash`.
- ✅ Write imperative Conventional Commits.

### 4. Collaboration & Safety

- ✅ Use `git revert` on shared branches, never `reset`.
- ✅ Push rewritten PRs only with `--force-with-lease`.
- ✅ Commit `.gitattributes` + `.gitignore` templates.
- ✅ Enforce lint & secret scans in CI, not just hooks.

### 5. Power Tools & Recovery

- ✅ Use `git worktree` instead of messy stashes.
- ✅ Hunt regressions via `git bisect run` & `log -S`.
- ✅ Sign commits/tags via SSH Ed25519 keys.
- ✅ Rescue any committed loss via `git reflog`.

### 6. Production ~/.gitconfig Profile (Core, Sync & Rebase)

**Valid Copy-Pasteable ~/.gitconfig (Part 1):**

```bash
[user]
  name = Your Name
  email = you@example.com
[init]
  defaultBranch = main
[core]
  editor = code --wait
  excludesFile = ~/.gitignore_global
[pull]
  ff = only
[fetch]
  prune = true
[push]
  autoSetupRemote = true
  followTags = true
[merge]
  conflictStyle = zdiff3
[diff]
  algorithm = histogram
  colorMoved = default
[help]
  autocorrect = prompt
[status]
  submoduleSummary = true
```

### 7. Rebase, Signing & Sort

**~/.gitconfig (Part 2):**

```bash
[rebase]
  autoSquash = true
  autoStash = true
  updateRefs = true
[rerere]
  enabled = true
[branch]
  sort = -committerdate
[tag]
  sort = -v:refname
[column]
  ui = auto
[gpg]
  format = ssh
[user]
  signingkey = ~/.ssh/id_ed25519.pub
[commit]
  gpgsign = true
[tag]
  gpgSign = true
```

---
