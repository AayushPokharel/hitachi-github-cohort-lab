# Task 4 – Configure Repository Governance

## Outcome

By the end of this task, pull requests targeting `main` will require:

- Two reviewers (you cannot approve your own PR)
- Resolved review comments
- A linked work item
- Squash merge only
- A passing build validation run

> After this task, direct `git push` to `main` is rejected. Everything goes through pull requests.

---

## Step 0 – Resolve Your Repository ID

```bash
REPO="<Your-Name>-repo"
REPO_ID=$(az repos show --repository "$REPO" --query id -o tsv)
echo "$REPO_ID"
```

A GUID should print.

---

## Step 1 – Minimum Reviewers

```bash
az repos policy approver-count create \
  --repository-id "$REPO_ID" --branch main \
  --minimum-approver-count 2 \
  --creator-vote-counts false \
  --allow-downvotes false \
  --reset-on-source-push true \
  --blocking true --enabled true
```

---

## Step 2 – Require Comment Resolution

```bash
az repos policy comment-required create \
  --repository-id "$REPO_ID" --branch main \
  --blocking true --enabled true
```

---

## Step 3 – Require Work Item Linking

```bash
az repos policy work-item-linking create \
  --repository-id "$REPO_ID" --branch main \
  --blocking true --enabled true
```

---

## Step 4 – Enforce Squash-Only Merges

```bash
az repos policy merge-strategy create \
  --repository-id "$REPO_ID" --branch main \
  --allow-squash true \
  --allow-no-fast-forward false \
  --allow-rebase false \
  --allow-rebase-merge false \
  --blocking true --enabled true
```

---

## Step 5 – Require Build Validation

```bash
PIPELINE_ID=$(az pipelines show --name "<Your-Name>-build-validation" --query id -o tsv)

az repos policy build create \
  --repository-id "$REPO_ID" --branch main \
  --build-definition-id "$PIPELINE_ID" \
  --display-name "Build validation" \
  --manual-queue-only false \
  --queue-on-source-update-only true \
  --valid-duration 0 \
  --blocking true --enabled true
```

(`--valid-duration 0` means the build result never expires on its own — the reference's
"Build Expiration: Immediately" equivalent.)

---

## Checkpoint

Each command returned a success payload. Verify in the UI in the next task.
