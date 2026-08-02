# Task 9 – Complete the Governed Merge

## Outcome

Successfully merge a Pull Request after satisfying every repository policy.

---

## Step 1 – Review Merge Strategy

Click

```
Complete Pull Request
```

Observe the available merge options.

Only

```
Squash Commit
```

should be available.

---

## Step 2 – Complete the Merge

Click

```
Complete Merge
```

Wait for Azure DevOps to complete the operation.

---

## Step 3 – Update Your Local Repository

Switch back to `main`.

```bash
git checkout main
```

Pull the latest changes.

```bash
git pull origin main
```

Display the commit history.

```bash
git log --oneline --graph
```

Expected Output

```
* 3a9d5f2 Add initial repository documentation
* 1d4e4c0 Initialize repository structure
```

Notice that the feature branch history has been squashed into a single commit.
