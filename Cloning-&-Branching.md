## Prerequisites
- Python 3.x
- pip

## Steps

```bash
git clone https://github.com/willfriel1028/uri_baseball
cd uri_baseball
pip install -r requirements.txt
```

## Branching

Go to the main branch (if not already)

```bash
git checkout main
```

Confirm that main is up to date

```bash
git pull origin main
```

Create your own local branch

```bash
git branch <branch-name>
```

> **Note:** Branch name is up to the developer. However, branches should be deleted when stale.

Switch to your local branch

```bash
git checkout <branch-name>
```

Stage changes to your local branch (do this when you make changes, this will stage modified files to save your work)

```bash
git add .
```

Commit your changes with a commit message (the commit message should have a general description of changes/updates)

```bash
git commit -m "<message>"
```

Push changes to the remote branch 

```bash
git push origin <branch-name>
```

**If you have an in-progress feature branch that is not ready to be closed or pull-requested, you should periodically update it with the latest changes from the main branch. Follow these steps whenever you pause work on a ticket and want to resume your work:**

Switch to the main branch and pull down the latest remote changes

```bash
git checkout main
git pull origin main
```

Switch back to your working feature branch

```bash
git checkout <branch-name>
```

Merge the updated main branch into your feature branch

```bash
git merge main
```

Once your work is completed, you may merge your Pull Request (PR) to main.
