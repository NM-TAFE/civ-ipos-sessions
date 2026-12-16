# IPOS Class Sessions

Class demos, activities and resources for the IPOS cluster at North Metropolitan TAFE.

Browse the sessions on the [class website](https://nm-tafe.github.io/civ-ipos-sessions/).

## What's in This Repository

| Folder                         | Contents                                        |
| ------------------------------ | ----------------------------------------------- |
| `week1` – `week15`             | Session outlines, in-class demos and activities |
| [`assessments`](assessments)   | Portfolio and final project guides              |
| [`org`](org)                   | Git onboarding guide and code style guide       |
| [`resources`](resources)       | Extra notebooks and helper scripts              |

Each semester has its own branch, named by year and semester (e.g. `2027S1`). Use the branch for **your** semester wherever you see `<BRANCH_NAME>` below.

---

## Keeping Your Branch Up to Date with the Original Repository

When you're working on a GitHub project from a **fork**, you need to make sure your branch stays updated with the latest changes from the original (upstream) repository.

Here's how to do that **without overwriting your own work**.

---

## Step 1: Fork the Repository

1. Go to the [class repository](https://github.com/NM-TAFE/civ-ipos-sessions).
2. Click **"Fork"** (top-right corner).
3. Clone **your fork** to your computer:

```bash
git clone https://github.com/YOUR_USERNAME/civ-ipos-sessions.git
cd civ-ipos-sessions
```

---

## Step 2: Set the Upstream Remote

The upstream is the **original repository** you forked from (e.g., your instructor's or the class repo).

```bash
git remote add upstream https://github.com/NM-TAFE/civ-ipos-sessions.git
```

You can check that both remotes are set correctly:

```bash
git remote -v
```

Expected output:

```
origin    https://github.com/YOUR_USERNAME/civ-ipos-sessions.git (fetch)
origin    https://github.com/YOUR_USERNAME/civ-ipos-sessions.git (push)
upstream  https://github.com/NM-TAFE/civ-ipos-sessions.git (fetch)
upstream  https://github.com/NM-TAFE/civ-ipos-sessions.git (push)
```

Then create your own working branch from your semester's branch:

```bash
git fetch upstream
git switch --no-track -c your-branch-name upstream/<BRANCH_NAME>
```

---

## Step 3: Pull Updates from Upstream

To get the latest changes from your **semester's branch** in the original repo into **your own branch**, follow either **merge** or **rebase** instructions below.

---

### Option 1: **Merge** `upstream/<BRANCH_NAME>` into your branch

This is safer and easier for beginners.

1. Switch to the branch you're working on:

   ```bash
   git switch your-branch-name
   ```

2. Fetch the latest changes from upstream:

   ```bash
   git fetch upstream
   ```

3. Merge those changes into your branch:

   ```bash
   git merge upstream/<BRANCH_NAME>
   ```

4. If you see conflicts, Git will guide you to resolve them. Open the conflicting files, fix them, then:

   ```bash
   git add <file>
   git commit
   ```

---

### Option 2: **Rebase** your branch onto `upstream/<BRANCH_NAME>`

This keeps your history cleaner, but should only be used **before pushing your branch** to GitHub.

1. Switch to your working branch:

   ```bash
   git switch your-branch-name
   ```

2. Fetch latest updates from upstream:

   ```bash
   git fetch upstream
   ```

3. Rebase your branch onto your semester's branch:

   ```bash
   git rebase upstream/<BRANCH_NAME>
   ```

4. If there are conflicts:

   - Fix them in the file(s)
   - Then run:

   ```bash
   git add <file>
   git rebase --continue
   ```

5. If you already pushed this branch to GitHub, you need to **force push**:

   ```bash
   git push --force-with-lease
   ```

---

## Merge vs Rebase – Which Should You Use?

| Merge                            | Rebase                                          |
| -------------------------------- | ----------------------------------------------- |
| Easier, especially for beginners | Cleaner commit history                          |
| Creates a merge commit           | Rewrites commit history                         |
| Keeps record of when you merged  | Avoids extra merge commits                      |
| Safe for shared branches         | Should only be done before pushing or with care |

---

## License

Code is licensed under the [MIT License](LICENSE).
