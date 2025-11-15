# Git worktree guide

Git worktrees let you keep **multiple branches checked out at the same time**, each in its own folder, **without duplicating the repository**. 

Ideal when you want to work in parallel with one or more AI agents in the same repository.

---

## 🚀 1. Create a Worktree

Assume your main repository is:

   ~/projects/app/   → branch: main

Create an additional worktree for another branch (e.g., `agent`):
```bash
cd ~/projects/app
git worktree add ../app-agent agent
```

Result:
```bash
~/projects/app        → main (You)
~/projects/app-agent  → agent (AI agent)
```

If the agent branch does not exist yet:
```bash
git checkout -b agent
git worktree add ../app-agent agent
```
⸻

🔧 2. Working with Each Worktree

Inside main:
```bash
cd ~/projects/app
git pull
git commit -m "feat: my feature"
git push
```

Inside agent:
```bash
cd ~/projects/app-agent
git pull
git commit -m "feat: experimental AI agent change"
git push
```
Each folder behaves like a normal checkout, but both share the same .git database.

⸻

📋 3. Useful Commands

List all worktrees
```bash
git worktree list
```
Add another worktree for a new feature
```bash
git worktree add ../app-login feature/login
```
Remove a worktree
```bash
git worktree remove ../app-agent
git worktree prune
```

⸻

⚠️ 4. Important Warnings

❗ You cannot check out the same branch in two worktrees

If main is active in ~/projects/app/, you cannot check out main in another worktree.

❗ Do not delete a worktree folder manually

Never do:
```bash
rm -rf ~/projects/app-agent
```
Use:
```bash
git worktree remove ../app-agent
```
❗ Worktrees contain a .git file, not a folder

It’s a pointer to the main repository. Don’t modify it manually.
