# Git & GitHub - Lab 1

## Live demo
[Open site](https://YOUR_USERNAME.github.io/YOUR_REPO/)

## Files
- `index.html`: the page
- `style.css`: the styling
- `.gitignore`: files Git must not track

## 1. `git revert` vs `git reset --hard HEAD~1`

| | `git revert <commit>` | `git reset --hard HEAD~1` |
|---|---|---|
| What it does | Adds a new commit that undoes an old one | Moves the branch back one commit |
| History | Kept | Last commit removed from the branch |
| Uncommitted changes to tracked files | Not discarded | Lost |
| After the commit is pushed | Safe | Needs a force push, can affect teammates |

```bash
git revert HEAD             # undo the last commit with a new commit
git reset --hard HEAD~1     # delete the last commit
```

If you chain them (`git revert HEAD && git reset --hard HEAD~1`), the reset
removes the revert commit that was just created, so you end up where you started.

## 2. Roll back to a specific commit

First find the commit ID:

```bash
git log --oneline
```

### Local (not pushed yet)

```bash
git reset --soft  <commit>   # keep later changes staged
git reset --mixed <commit>   # keep later changes, unstaged (default)
git reset --hard  <commit>   # discard later changes
```

### Remote (already pushed)

Safe way, keeps history:

```bash
git revert --no-edit <commit>..HEAD   # undoes every commit AFTER <commit>
git push origin main
```

If there are merge commits in that range, use this instead:

```bash
git restore --source=<commit> --staged --worktree .
git commit -m "revert: restore project to <commit>"
git push origin main
```

Rewriting history (only if nobody else depends on those commits):

```bash
git reset --hard <commit>
git push --force-with-lease origin main
```

If you reset by mistake, `git reflog` shows the old commit IDs.

## 3. SSH keys

An SSH key is a pair of files used to prove who you are:

- **Private key** (`id_ed25519`): stays on your computer. Never share or upload it.
- **Public key** (`id_ed25519.pub`): added to your GitHub account.

### Create and use it

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"   # press Enter for the default path
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub                            # copy the whole line
```

On GitHub: **Settings > SSH and GPG keys > New SSH key**, paste, and save.

```bash
ssh -T git@github.com                                             # test
git remote set-url origin git@github.com:YOUR_USERNAME/YOUR_REPO.git   # use SSH
```
