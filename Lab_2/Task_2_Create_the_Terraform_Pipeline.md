# Task 2 – Create the Terraform Pipeline

## Outcome

A pipeline named `<Your-Name>-terraform` exists, pointing at `pipelines/terraform.yml`.

---

## Step 1 – Create the Pipeline

The YAML is already on `main` from Task 1, so this only registers the definition.

```bash
az pipelines create \
  --name "<Your-Name>-terraform" \
  --repository "<Your-Name>-repo" \
  --repository-type tfsgit \
  --branch main \
  --yml-path pipelines/terraform.yml \
  --skip-first-run true
```

Expected: JSON describing the pipeline, including an `id`.

---

## Step 2 – Confirm It Is Registered

```bash
az pipelines show --name "<Your-Name>-terraform" --query "{name:name, id:id}" -o table
```

> Do **not** run it yet. You deploy in the next task.

---

## Checkpoint

- The `<Your-Name>-terraform` pipeline exists and is linked to `pipelines/terraform.yml`.
