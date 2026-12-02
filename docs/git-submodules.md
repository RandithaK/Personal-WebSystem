# Git Submodules Reference

Quick reference for working with submodules inside `Personal-WebSystem`.

## How Submodules Work
A submodule embeds an independent Git repository inside a subdirectory of this parent repository. The parent repository tracks:
1. `.gitmodules` — maps the local path (e.g., `services/auth-service`) to its remote GitHub URL.
2. **Gitlink (commit pointer)** — pins the exact commit hash of the submodule expected by the parent repo.

---

## Core Workflows

### 1. Add a New Submodule
```bash
git submodule add <repo-url> <local-path>
# Example:
git submodule add https://github.com/RandithaK/auth-service.git services/auth-service
git commit -m "Add auth-service submodule"
```

### 2. Clone `Personal-WebSystem` Including All Submodules
```bash
git clone --recurse-submodules https://github.com/RandithaK/Personal-WebSystem.git
```
If already cloned without `--recurse-submodules`:
```bash
git submodule update --init --recursive
```

### 3. Pull Parent Repo Updates + Sync Submodules
```bash
git pull --recurse-submodules
# or:
git submodule update --init --recursive
```

### 4. Fetch Latest Upstream Commits From Submodule Remotes
```bash
git submodule update --remote
git add <submodule-path>
git commit -m "Bump submodule pointer to latest"
```

### 5. Edit & Push Code Inside a Submodule
Submodules check out in a **detached `HEAD`** state by default. Always switch to a branch before committing:
```bash
cd services/auth-service
git checkout main

# ... make changes ...
git add .
git commit -m "Implement refresh token rotation"
git push origin main          # Step 1: Push the submodule repo FIRST

cd ../..
git add services/auth-service # Step 2: Record the new commit hash in parent repo
git commit -m "Update auth-service submodule"
git push origin main          # Step 3: Push the parent repo
```

### 6. Remove a Submodule
```bash
git submodule deinit -f <submodule-path>
git rm -f <submodule-path>
rm -rf .git/modules/<submodule-path>
git commit -m "Remove submodule"
```

---

## Common Gotchas
- **Push order matters:** Always push commits inside the submodule *before* pushing the parent repo—otherwise the parent repo points to a commit hash that doesn't exist on GitHub yet.
- **Detached `HEAD`:** Run `git checkout main` (or a feature branch) inside a submodule before making commits.
- **Private submodules in CI/CD:** Automated builds cloning private submodules need credentials (SSH deploy keys or a fine-grained Personal Access Token) with access to both the parent and submodule repos.
