# CSE343 – Section 1: Git & GitHub

**Student:** Mahmoud Mohamed Abdelsadek – 2400669

Lab task: create a text file inside a cloned repository and push it to GitHub.

## Commands used

```bash
git config --global user.name "Mahmoud Mohamed Abdelsadek"
git config --global user.email "your.email@example.com"
ssh-keygen -t ed25519
cat ~/.ssh/id_ed25519.pub
git clone git@github.com:Mahmoud-Elghopashy444/cse343-lab01-git-basics.git
cd cse343-lab01-git-basics
git status
git add .
git commit -m "Add hello.txt"
git push origin main
```

| Command | What it does |
|---|---|
| `git status` | Shows new, modified and staged files |
| `git add .` | Stages every change in the project |
| `git commit -m "..."` | Saves the staged changes as a snapshot with a message |
| `git push origin main` | Uploads the commits on `main` to GitHub |
