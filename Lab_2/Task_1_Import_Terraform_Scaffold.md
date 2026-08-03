# Task 1 – Import the Terraform Scaffold

## Outcome

By the end of this task:

- The real Terraform code and the deploy pipeline are in your repo.
- The code passes `terraform fmt` and `terraform validate` locally.

---

## Step 0 – Get the Scaffold

```bash
cd <Your-Name>-repo
ls ../heapp-platform/infra      # sanity check: you should see *.tf files
```



## Step 1 – Validate Locally (no Azure access needed)

Format, then validate with the backend disabled.

```bash
terraform fmt -recursive infra
terraform -chdir=infra init -backend=false -input=false
terraform -chdir=infra validate
```

Expected:

```
Success! The configuration is valid.
```

If `fmt` changed any files, that is fine — they are staged in the next step.

---

## Checkpoint

- `infra/*.tf`, `infra/environments/*.tfvars`, `pipelines/terraform.yml`, and
  `pipelines/templates/` are on `main`.
