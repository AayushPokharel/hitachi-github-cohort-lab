# Task 3 – Verify Repository Governance

## Outcome

Confirm that Azure DevOps reflects the policies configured through the Azure CLI.

---

## Step 1

Navigate to

```
Repos
→ Branches
→ main
→ Branch Policies
```

Verify the following policies are configured.

| Policy                     | Expected Configuration |
| -------------------------- | ---------------------- |
| Minimum Reviewers          | 2                      |
| Reset approvals after push | Enabled                |
| Creator vote counts        | Disabled               |
| Comment Resolution         | Enabled                |
| Work Item Linking          | Enabled                |
| Merge Strategy             | Squash only            |
