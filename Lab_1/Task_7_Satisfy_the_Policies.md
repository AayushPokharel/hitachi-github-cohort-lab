# Task 7 – Satisfy the Policies

## Outcome

Watch Azure DevOps block the merge until every policy is green, then satisfy each one.

---

## Step 1 – Try to Merge (it will be blocked)

On your PR, click **Complete**. It is blocked. Record the status of each policy:

| Policy             | Status |
| ------------------ | ------ |
| Build Validation   |        |
| Minimum Reviewers  |        |
| Comment Resolution |        |
| Work Item Linking  |        |

---

## Step 2 – Satisfy Build Validation

Wait for the queued validation build to finish **green**. If it is not running, use
**Queue** on the PR checks.

---

## Step 3 – Satisfy Minimum Reviewers

Ask **two** classmates to open your PR and click **Approve**. You cannot approve your own PR
(creator vote is disabled). Watch the reviewer policy turn green.

---

## Step 4 – Satisfy Comment Resolution

Have a classmate add a comment on the PR, for example:

```
Please expand the repository description.
```

Try **Complete** again — still blocked. **Resolve** the comment and watch the policy clear.

---

## Step 5 – Link a Work Item

Create a task:

```
Boards → Work items → New → Task
Title: Initialize Platform Repository
```

On the PR, use **Linked work items** and associate the task. Watch the policy clear.

---

## Checkpoint

Every policy shows a green check:

- Build Validation
- Two Reviewers
- Comment Resolution
- Work Item Linking

**Do not merge yet** — that is the next task.
