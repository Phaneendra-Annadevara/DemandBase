# Git and GitHub Commands

A concise reference for creating a Git repository, connecting it to GitHub, and managing changes from the terminal or VS Code.

## 1. Create a project and initialize Git

```bash
mkdir my-project
cd my-project
git init
```

If the project folder already exists, open its terminal and run only:

```bash
git init
```

## 2. Stage and commit changes

Stage all changes:

```bash
git add .
```

Or stage one file:

```bash
git add <file-name>
```

Create a commit:

```bash
git commit -m "Describe your changes"
```

## 3. Connect the repository to GitHub

Create an empty repository on GitHub, then connect it to your local repository:

```bash
git branch -M main
git remote add origin https://github.com/<username>/<repository>.git
```

Verify the remote:

```bash
git remote -v
```

## 4. Push and pull changes

Push the main branch for the first time:

```bash
git push -u origin main
```

For later pushes:

```bash
git push
```

Download and integrate the latest remote changes:

```bash
git pull
```

## 5. Check repository status and history

Show changed, staged, and untracked files:

```bash
git status
```

View commit history:

```bash
git log
```

View a compact commit history:

```bash
git log --oneline
```

## 6. Undo changes carefully

Discard unstaged changes in a file:

```bash
git restore <file-name>
```

Reset the current branch and working tree to a specific commit:

```bash
git reset --hard <commit-hash>
```

**Warning:** `git reset --hard` permanently discards uncommitted changes and moves the current branch to the specified commit. Use it only when you are sure.

## 7. SSH authentication (optional)

Generate an SSH key:

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

Add the public key (usually `~/.ssh/id_ed25519.pub`) to your GitHub account under **Settings → SSH and GPG keys**.

To use SSH instead of HTTPS, set the remote URL:

```bash
git remote set-url origin git@github.com:<username>/<repository>.git
```

Test the SSH connection:

```bash
ssh -T git@github.com
```

## Notes

- Run Git commands from inside your project directory.
- Replace placeholders such as `<file-name>`, `<commit-hash>`, `<username>`, and `<repository>` with your actual values.
- Do not run `rm -rf .git` as a routine setup step. It deletes the local Git history and repository configuration.
- Run `git init` and `git remote add origin` only once per local repository.
- If an `origin` remote already exists, update it with `git remote set-url origin <repository-url>` instead of adding it again.
