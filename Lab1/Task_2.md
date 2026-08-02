# Task 2 – Configure Repository Governance

## Outcome

By the end of this task, pull requests targeting `main` will require:

- Two reviewers
- Resolved review comments
- Linked work item
- Squash merge only

---

## Step 0 – Configure Variables

Execute the following.

```bash
REPO_NAME="<Your-Name>-repo"

PROJECT="hitachi-training-s2"
ORG="https://dev.azure.com/startsmltrain"

REPO_ID=$(
az repos show \
    --repository $REPO_NAME \
    --project $PROJECT \
    --organization $ORG \
    --query id \
    --output tsv
)
```

Verify.

```bash
echo $REPO_ID
```

A GUID should be displayed.

---

## Step 1 – Configure Minimum Reviewers

Execute.

```bash
az repos policy approver-count create \
  --project $PROJECT \
  --repository-id $REPO_ID \
  --branch main \
  --minimum-approver-count 2 \
  --creator-vote-counts false \
  --allow-downvotes false \
  --reset-on-source-push true \
  --blocking true \
  --enabled true \
  --organization $ORG
```

Expected Output

```
JSON for Policy created successfully.
```

---

## Step 2 – Require Comment Resolution

Execute.

```bash
az repos policy comment-required create \
  --project $PROJECT \
  --repository-id $REPO_ID \
  --branch main \
  --blocking true \
  --enabled true \
  --organization $ORG
```

Expected Output

```
JSON for Policy created successfully.
```

---

## Step 3 – Require Work Item Linking

Execute.

```bash
az repos policy work-item-linking create \
  --project $PROJECT \
  --repository-id $REPO_ID \
  --branch main \
  --blocking true \
  --enabled true \
  --organization $ORG
```

Expected Output

```
JSON for Policy created successfully.
```

---

## Step 4 – Configure Merge Strategy

Execute.

```bash
az repos policy merge-strategy create \
  --project $PROJECT \
  --repository-id $REPO_ID \
  --branch main \
  --blocking true \
  --enabled true \
  --use-squash-merge true \
  --allow-no-fast-forward false \
  --allow-rebase false \
  --allow-rebase-merge false \
  --organization $ORG
```

Expected Output

```
JSON for Policy created successfully.
```
