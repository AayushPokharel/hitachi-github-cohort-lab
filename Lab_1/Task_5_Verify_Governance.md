# Task 5 – Verify Repository Governance

## Outcome

Confirm that Azure DevOps reflects every policy you configured.

---

## Step 1 – Open Branch Policies

```
Repos → Branches → main → (⋯) → Branch policies
```

---

## Step 2 – Confirm Each Policy

| Policy                       | Expected                 |
| ---------------------------- | ------------------------ |
| Require a minimum number of reviewers | 2               |
| Reset approvals after push   | Enabled                  |
| Allow requestors to approve  | Disabled                 |
| Check for comment resolution | Enabled                  |
| Check for linked work items  | Enabled (Required)       |
| Limit merge types            | Squash only              |
| Build Validation             | `<Your-Name>-build-validation`, Required |

---

## Step 3 – Prove `main` Is Locked

```bash
echo "direct edit" >> README.md 2>/dev/null || echo "test" > proof.txt
git add -A
git commit -m "Attempt direct push"
git push origin main
```

The push must be **rejected** with a message like:

```
TF402455: Pushes to this branch are not permitted; you must use a pull request.
```

Undo the local commit so your working tree is clean:

```bash
git reset --hard origin/main
```

---

## Checkpoint

- All six policies show as configured.
- A direct push to `main` was rejected.
