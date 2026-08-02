# Task 5 – Configure Build Validation

## Outcome

By the end of this task:

- Every pull request will automatically trigger validation.
- Invalid YAML will block merging.
- Terraform validation will run before code reaches `main`.

---

## Step 1 – Create the Pipeline Directory

```bash
mkdir -p pipelines
```

Create the pipeline.

```bash
touch pipelines/build-validation.yml
```

---

## Step 2 – Create the Validation Pipeline

Paste the following YAML.

```yaml
trigger: none

pr:
  branches:
    include:
      - main

pool:
  vmImage: ubuntu-latest

steps:

- checkout: self

- script: |
    python -m pip install --upgrade pip
    pip install yamllint
  displayName: Install Dependencies

- script: |
    yamllint .
  displayName: YAML Validation

- script: |
    terraform fmt -check -recursive
  displayName: Terraform Formatting

- script: |
    terraform init -backend=false infra/envs/dev
  displayName: Terraform Init

- script: |
    terraform validate infra/envs/dev
  displayName: Terraform Validation
```

Save the file.

---

## Step 3 – Commit the Pipeline

```bash
git add .

git commit -m "Add build validation pipeline"

git push
```

---

## Step 4 – Create the Azure Pipeline

Navigate to

```
Pipelines

New Pipeline

Azure Repos Git

Existing Azure Pipelines YAML

pipelines/build-validation.yml
```

Click

```
Save and Run
```

Allow the pipeline to complete.

---

## Step 5 – Configure Branch Policy

Navigate to

```
Repos

Branches

main

Branch Policies
```

Locate

```
Build Validation
```

Click

```
Add Build Policy
```

Configure the following.

| Setting             | Value            |
| ------------------- | ---------------- |
| Pipeline            | build-validation |
| Required            | Yes              |
| Queue Automatically | Enabled          |
| Build Expiration    | Immediately      |

Save the policy.

---

## Step 6 – Verify Build Validation

Create a feature branch.

```bash
git checkout -b feature/build-validation-test
```

Modify any file.

```bash
echo "# Test" >> README.md
```

Commit.

```bash
git add .

git commit -m "Trigger build validation"

git push --set-upstream origin feature/build-validation-test
```

Open a pull request.

Confirm that Azure DevOps automatically queues the validation pipeline.

Wait until the build completes successfully.
