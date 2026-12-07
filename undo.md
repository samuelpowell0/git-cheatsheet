# Undo Changes
- `git restore file.txt` – discard working changes
- `git reset HEAD file.txt` – unstage
- `git reset --soft HEAD~1` – undo last commit (keep changes)
- `git revert <hash>` – safe undo via new commit
