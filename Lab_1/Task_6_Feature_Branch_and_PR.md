# Task 6 – Create a Feature Branch and Pull Request

## Outcome

By the end of this task you will:

- Create a feature branch
- Make a small change (hooks run automatically)
- Open your first pull request
- See build validation queue automatically

---

## Step 1 – Create a Feature Branch

```bash
git checkout main
git pull origin main
git checkout -b feature/repository-documentation
```

---

## Step 2 – Add a README

```bash
cat > README.md <<'MD'
# HEAPP Platform Repository

Shared platform components for the HEAPP engineering team.

## Structure

- Infrastructure
- Azure Pipelines
- Documentation
- Ansible
MD
```

---

## Step 3 – Commit (hooks run here)

```bash
git add README.md
git commit -m "Add initial repository documentation"
```

If a hook reformats a file, re-stage and commit again.

---

## Step 4 – Push the Branch

```bash
git push --set-upstream origin feature/repository-documentation
```

---

## Step 5 – Open the Pull Request

```
Repos → Pull requests → New pull request
```

| Field  | Value                                |
| ------ | ------------------------------------ |
| Source | feature/repository-documentation     |
| Target | main                                 |
| Title  | Add initial repository documentation |

Click **Create**.

---

## Checkpoint

- The PR exists, targeting `main`.
- Build validation queued automatically on the PR.
- **Do not merge yet.**
