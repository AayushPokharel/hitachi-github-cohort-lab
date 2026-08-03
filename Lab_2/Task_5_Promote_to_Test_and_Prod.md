# Task 5 – Promote to Test and Prod

## Outcome

By the end of this task:

- You deploy the same code to `test` and `prod` by choosing the environment at run time.
- You experience the `prod` approval gate.

Each environment gets its **own** state key and its **own** resource group
(`rg-heapp-<yourname>repo-test-eus`, `...-prod-eus`), so they never overwrite each other.

---

## Step 1 – Deploy Test

```bash
az pipelines run \
  --name "<Your-Name>-terraform" \
  --branch main \
  --parameters environment=test
```

Plan and Apply run automatically (test has no approval gate). Verify:

```bash
STUDENT=$(echo "<Your-Name>-repo" | tr '[:upper:]' '[:lower:]' | tr -cd 'a-z0-9' | cut -c1-12)
az group show --name "rg-heapp-${STUDENT}-test-eus" --query "properties.provisioningState" -o tsv
```

---

## Step 2 – Deploy Prod (waits for approval)

```bash
az pipelines run \
  --name "<Your-Name>-terraform" \
  --branch main \
  --parameters environment=prod
```

The **Plan** stage runs, then **Apply** pauses on the `heapp-prod` environment: *"Waiting for
approval."* Ask your instructor to approve.

> This is the point of environment gates — production never applies unattended.

---

## Step 3 – Confirm Prod

```bash
az group show --name "rg-heapp-${STUDENT}-prod-eus" --query "properties.provisioningState" -o tsv
```

---

## Checkpoint

- `test` deployed without a gate.
- `prod` waited for approval, then deployed.
- Three resource groups exist for you: `dev`, `test`, `prod`.
