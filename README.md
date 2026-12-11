# Git Lab Programs

Author: srush24100

## 1. Setting Up and Basic Commands
```bash
mkdir your_project_directory
cd your_project_directory
git init
touch your_new_file.txt
git add your_new_file.txt
git add .
git commit -m "Initial commit - adding a new file"
```

## 2. Creating and Managing Branches
```bash
git branch feature-branch
git checkout -b feature-branch
git checkout master
git merge feature-branch
git add .
git commit -m "Merge feature-branch into master"
git branch -d feature-branch
```

## 3. Stash Changes
```bash
git stash save "Your stash message"
git checkout your-desired-branch
git stash apply
git stash apply stash@{1}
git stash drop
git stash drop stash@{1}
git stash pop
```

## 4. Clone a Remote Repository
```bash
git clone https://github.com/srush24100/your-repo.git
```

## 5. Fetch and Rebase
```bash
git fetch
git rebase origin/your-branch
git rebase -i origin/your-branch
git rebase --continue
git rebase --abort
git push origin your-branch --force
```

## 6. Merge with Custom Message
```bash
git merge feature-branch -m "Your custom commit message"
git merge --continue
git merge feature-branch --no-ff -e
```

## 7. Lightweight Tag
```bash
git tag v1.0 <commit_hash>
git tag v1.0 HEAD
git push origin v1.0
```

## 8. Cherry-pick a Range of Commits
```bash
git cherry-pick <start-commit>^..<end-commit>
git cherry-pick A^..B
git cherry-pick --continue
git cherry-pick --abort
```

## 9. View Commit Details
```bash
git show <commit-id>
git show abc123
git log -n 1 --pretty=format:"%h - %an, %ar : %s" <commit-id>
```

## 10. Commits by Author and Date
```bash
git log --author="JohnDoe" --since="2023-01-01" --until="2023-12-31"
```

## 11. Last Five Commits
```bash
git log -n 5
git log -5 --oneline
```

## 12. Undo a Commit
```bash
git revert abc123
git reset --hard abc123
```
