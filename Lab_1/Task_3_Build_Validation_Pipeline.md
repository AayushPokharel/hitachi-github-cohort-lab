# Task 3 – Create the Build Validation Pipeline

## Outcome

By the end of this task:

- A pipeline exists that lints your YAML.
- You have run it once successfully (confirming the build agent works).

> The pipeline YAML is already in `main` from Task 1, so creating the pipeline here does not push
> anything new.

---

## Step 1 – Create the Pipeline (points at the existing YAML)

```bash
az pipelines create \
  --name "<Your-Name>-build-validation" \
  --repository "<Your-Name>-repo" \
  --repository-type tfsgit \
  --branch main \
  --yml-path pipelines/build-validation.yml \
  --skip-first-run true
```

Expected: JSON describing the new pipeline, including an `id`.

---

## Step 2 – Run It Once

```bash
az pipelines run --name "<Your-Name>-build-validation" --branch main
```

Watch it in the browser under **Pipelines**. It must finish **green**.

> If it fails with *"No hosted parallelism has been purchased or granted"*, tell your instructor —
> that is an organization-level grant, not something you can fix in the repo.

---

## Checkpoint

- The pipeline `<Your-Name>-build-validation` exists.
- A manual run completed successfully.
