# Publish to GitHub

## Current local state

- local repository path:
  `<local-export-repo>`
- branch:
  `main`
- configured remote:
  `https://github.com/canxia-hub/openclaw-memory-bridge-oss.git`

## Publishing note

This file is kept only as a reusable publication note.

It intentionally avoids embedding:
- local absolute paths
- local usernames
- machine-specific directory names
- secrets or tokens

## Generic push flow

### Option A: create the repository in GitHub UI
Create an empty repository:

- owner: `canxia-hub`
- name: `openclaw-memory-bridge-oss`
- visibility: your choice
- initialize with README: **No**
- add .gitignore: **No**
- add license: **No**

Then run:

```powershell
git -C <local-export-repo> push -u origin main
```

### Option B: create with GitHub CLI

```powershell
gh repo create canxia-hub/openclaw-memory-bridge-oss --public --source <local-export-repo> --remote origin --push
```

## Verify after publish

```powershell
git -C <local-export-repo> remote -v
git -C <local-export-repo> status
git -C <local-export-repo> log -1 --oneline
```
