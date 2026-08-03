# Task 3 – Deploy Dev and Verify Your Isolation

## Outcome

By the end of this task:

- Your infrastructure is deployed into **your own** resource group.
- You understand why nothing collides with your classmates.

You configure **nothing** for isolation — the pipeline derives your student id from your repo name
(`<Your-Name>-repo` → `<yourname>repo`) and uses it for the state key and resource names.

---

## Step 1 – Run the Pipeline for Dev

```bash
az pipelines run \
  --name "<Your-Name>-terraform" \
  --branch main \
  --parameters environment=dev
```

Open **Pipelines** in the browser and watch the two stages:

```
Plan  →  Apply
```

The **Plan** stage prints your derived id: `Student id: <yourname>repo`. The **Apply** stage runs
automatically for dev (no approval).

---

## Step 2 – Confirm Your Resource Group Exists

```bash
STUDENT=$(echo "<Your-Name>-repo" | tr '[:upper:]' '[:lower:]' | tr -cd 'a-z0-9' | cut -c1-12)
az group show --name "rg-heapp-${STUDENT}-dev-eus" \
  --query "{name:name, location:location, state:properties.provisioningState}" -o table
```

---

## Step 3 – List What You Deployed

```bash
az resource list \
  --resource-group "rg-heapp-${STUDENT}-dev-eus" \
  --query "[].{name:name, type:type}" -o table
```

You should see a VNet, two NICs, two NSGs, a Linux VM, a Windows VM, a storage account, a key vault,
a public IP, and the private endpoint.

---

## Step 4 – Read the Pipeline Outputs

In the **Apply** stage log, find the Terraform `Outputs:` block. Note:

- `linux_vm_public_ip`
- `storage_account_name`  (globally unique — starts with `st<yourname>dev...`)
- `key_vault_uri`

---

## Step 5 – See That Your State Is Isolated

Everyone shares one storage account for state, but each of you owns a separate **key**:

```
container: tfstate
your key : heapp-<yourname>repo-dev.tfstate
```

That per-key separation, plus your own resource group, is what guarantees no collisions.

---

## Checkpoint

- `rg-heapp-<yourname>repo-dev-eus` exists and is `Succeeded`.
- Your resources are listed under it.
- You can name your unique state key.
