# Task 8 – Trigger Policy Failures

## Outcome

Observe how Azure DevOps prevents changes from reaching `main` when repository policies have not been satisfied.

---

## Step 1 – Attempt to Merge

Without making any additional changes, click

```
Complete
```

Observe the result.

The merge should be blocked.

---

## Step 2 – Review Policy Status

Locate the **Policies** section.

Record the status of each policy.

| Policy             | Status |
| ------------------ | ------ |
| Build Validation   |        |
| Minimum Reviewers  |        |
| Work Item Linking  |        |
| Comment Resolution |        |

---

## Step 3 – Satisfy Minimum Reviewers

Ask two classmates to review your Pull Request.

Each reviewer should approve the Pull Request.

Observe the policy update.

---

## Step 4 – Create an Unresolved Comment

Using another account, add a review comment.

Example:

```
Please improve the repository description.
```

Attempt to merge again.

Observe the result.

The merge should remain blocked.

Resolve the comment.

Observe the policy update.

---

## Step 5 – Link a Work Item

Create a Task in Azure Boards.

Navigate to

```
Boards
→ Work Items
→ New Task
```

Title

```
Initialize Platform Repository
```

Return to the Pull Request.

Click

```
Linked Work Items
```

Associate the task.

Observe the policy update.

---

## Checkpoint

Verify every policy now displays a green checkmark.

Your Pull Request should now satisfy:

- Build Validation
- Two Reviewers
- Work Item Linking
- Comment Resolution

Do not merge yet.
