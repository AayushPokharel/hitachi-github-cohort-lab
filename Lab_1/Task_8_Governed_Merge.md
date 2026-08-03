# Task 8 – Complete the Governed Merge

## Outcome

Merge the pull request once every policy is satisfied, and confirm the squashed history.

---

## Step 1 – Review the Merge Options

Click **Complete**. The only available merge type should be **Squash commit** (your merge-strategy
policy enforces this).

---

## Step 2 – Complete the Merge

Confirm **Squash commit**, optionally check **Delete `feature/...` after merging**, and click
**Complete merge**.

---

## Step 3 – Update Your Local `main`

```bash
git checkout main
git pull origin main
git log --oneline --graph
```

Expected — the feature branch collapsed into a single commit on `main`:

```
* <hash> Add initial repository documentation
* <hash> Add local security controls
* <hash> Initialize repository structure and build validation
```

---

## Checkpoint

- The PR is merged via squash.
- `main` history is linear.
- Your work item shows as completed/linked on the merged PR.

---

## What you built

A repository where `main` cannot be changed except through a reviewed, commented, work-item-linked,
build-validated, squash-merged pull request — with secrets blocked locally before they ever reach
Git. That is the governance baseline every later lab builds on.
