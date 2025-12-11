# Pull Request (PR) Workflow Guide — Using Forks

This document explains the correct process for raising a Pull Request (PR) when contributing to this repository.  
We follow a **fork-based workflow** to ensure safety, proper review, and clean version control.

---

## 1. Fork the Repository

1. Open the original repository on GitHub.  
2. Click **Fork** (top-right corner).  
3. A copy of the repo will be created under your GitHub account.

> Do not push changes directly to the upstream repository.

---

## 2. Clone Your Fork

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
```

---

## 3. Add Upstream Remote

```bash
git remote add upstream https://github.com/original-org/<repo-name>.git
git remote -v
```

Expected output:

origin   https://github.com/<your-username>/<repo-name>.git  
upstream https://github.com/original-org/<repo-name>.git  

---

## 4. Sync Your Main Branch

```bash
git checkout main
git pull origin main
git fetch upstream
git merge upstream/main
```

---

## 5. Create a Feature Branch

```bash
git checkout -b feature/<feature-name>
```

---

## 6. Implement Your Changes

```bash
git add .
git commit -m "Added <feature-name>"
```

---

## 7. Push Your Branch to Your Fork

```bash
git push origin feature/<feature-name>
```

---

## 8. Create a Pull Request (PR)

Go to your fork → **Compare & Pull Request**

PR settings:

Base repository: original-org/repo-name  
Base branch: dev  
Head repository: your-username/repo-name  
Compare branch: feature/<feature-name>  

---

## 9. PR Title & Description

Title example:

Added CI/CD pipeline workflow

Description example:

This PR adds a GitHub Actions workflow for serverless deployment.  
Please review and merge into the dev branch.

---

## 10. Submit the PR

The team reviews and merges into `dev`.

---

## 11. Keep Your Fork Updated

```bash
git checkout main
git fetch upstream
git merge upstream/main
git push origin main
```

---

## Workflow Summary

Fork → Clone → Add Upstream → Sync Main →  
Create Feature Branch → Commit → Push → Open PR (to dev)
