# Task 4 – Make a Governed Infrastructure Change

## Outcome

By the end of this task:

- You change infrastructure through a reviewed PR.
- The merge auto-deploys dev.
- You prove the deploy is **idempotent** (running it again changes nothing).

---

## Step 1 – Branch and Make a Small Change

Add an owner tag to the dev environment.

```bash
git checkout main && git pull origin main
git checkout -b feature/tag-owner
```

Append to `infra/environments/dev.tfvars`:

```bash
cat >> infra/environments/dev.tfvars <<'TFVARS'

extra_tags = {
  owner = "<Your-Name>"
}
TFVARS
```

Validate locally:

```bash
terraform fmt infra/environments/dev.tfvars
terraform -chdir=infra init -backend=false -input=false
terraform -chdir=infra validate
```

---

## Step 2 – PR and Merge

```bash
git add infra/environments/dev.tfvars
git commit -m "Tag dev resources with owner"
git push --set-upstream origin feature/tag-owner
```

Open the PR, link a work item, get two approvals, and complete with **Squash commit**.

Because the change touches `infra/**`, the merge to `main` **automatically triggers** your Terraform
pipeline for dev. Watch it plan and apply.

---

## Step 3 – Confirm the Tag Landed

```bash
STUDENT=$(echo "<Your-Name>-repo" | tr '[:upper:]' '[:lower:]' | tr -cd 'a-z0-9' | cut -c1-12)
az group show --name "rg-heapp-${STUDENT}-dev-eus" --query "tags" -o json
```

---

## Step 4 – Prove Idempotency

Run the pipeline once more for dev:

```bash
az pipelines run --name "<Your-Name>-terraform" --branch main --parameters environment=dev
```

In the **Plan** log, the summary should read:

```
No changes. Your infrastructure matches the configuration.
```

If the second run is not a no-op, it is not finished — that is the rule.

---

## Checkpoint

- The change reached `main` through a reviewed PR.
- The merge auto-applied dev.
- A re-run reports **no changes**.
