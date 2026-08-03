# Task 6 – Tear Down

## Outcome

Release the cloud resources you created so the shared subscription is not billed overnight.

---

## Step 1 – Confirm What You Own

```bash
STUDENT=$(echo "<Your-Name>-repo" | tr '[:upper:]' '[:lower:]' | tr -cd 'a-z0-9' | cut -c1-12)
az group list --query "[?starts_with(name,'rg-heapp-${STUDENT}-')].name" -o table
```

---

## Step 2 – Tear Down

**If your instructor has granted you Azure CLI access to the subscription**, delete your groups:

```bash
for ENV in dev test prod; do
  az group delete --name "rg-heapp-${STUDENT}-${ENV}-eus" --yes --no-wait
done
```

---

## Checkpoint

- Your `rg-heapp-<yourname>repo-*` groups are deleting or already gone

---

## What you built across this lab

A single push, through a reviewed pull request, plans and applies real Azure infrastructure into a
resource group that is uniquely yours — with your own state, your own names, and a human gate in
front of production — all on one shared subscription that dozens of you use at once without ever
colliding.
