# Task 6 – Create a Feature Branch

## Outcome

By the end of this task you will:

- Create a feature branch using GitHub Flow.
- Make a small change.
- Publish the branch.
- Open your first Pull Request.

---

## Step 1 – Create a Feature Branch

Create a new feature branch.

```bash
git checkout -b feature/repository-documentation
```

Verify your current branch.

```bash
git branch
```

Expected Output

```
* feature/repository-documentation
  main
```

---

## Step 2 – Create a README

Create a README file.

```bash
nano README.md
```

Add the following.

```markdown
# HEAPP Platform Repository

This repository contains the shared platform components used by the HEAPP engineering team.

## Repository Structure

- Infrastructure
- Azure Pipelines
- Documentation
- Ansible
```

Save the file.

---

## Step 3 – Commit Your Changes

```bash
git add README.md

git commit -m "Add initial repository documentation"
```

---

## Step 4 – Push the Feature Branch

```bash
git push --set-upstream origin feature/repository-documentation
```

---

## Step 5 – Create a Pull Request

Navigate to

```
Repos
→ Pull Requests
→ New Pull Request
```

Configure:

| Field  | Value                                |
| ------ | ------------------------------------ |
| Source | feature/repository-documentation     |
| Target | main                                 |
| Title  | Add initial repository documentation |

Click

```
Create
```

---

## Checkpoint

Verify the following.

- Feature branch exists.
- Pull Request created successfully.
- Target branch is `main`.

Do not merge the Pull Request.

