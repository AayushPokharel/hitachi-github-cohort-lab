# Task 7 – Configure Build Validation

## Outcome

By the end of this task:

- A Pull Request automatically starts a validation build.
- Failed validation prevents merging.
- Successful validation satisfies one merge requirement.

---

## Step 1 – Create the Pipeline

Create a new file.

```bash
mkdir -p pipelines

touch pipelines/build-validation.yml
```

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
  displayName: Validate YAML

- script: |
    echo "Build validation successful."
  displayName: Validation Complete
```

Commit the pipeline.

```bash
git add .

git commit -m "Add build validation pipeline"

git push
```

---

## Step 2 – Create an Azure Pipeline

Navigate to

```
Pipelines

New Pipeline
```

Select

```
Azure Repos Git
```

Choose your repository.

Select

```
Existing Azure Pipelines YAML
```

Browse to

```
pipelines/build-validation.yml
```

Click

```
Save and Run
```

Wait for the pipeline to complete successfully.

---

## Step 3 – Enable Build Validation

Navigate to

```
Repos
→ Branches
→ main
→ Branch Policies
```

Locate

```
Build Validation
```

Click

```
+ Add Build Policy
```

Configure:

| Setting             | Value            |
| ------------------- | ---------------- |
| Pipeline            | build-validation |
| Required            | Yes              |
| Queue Automatically | Enabled          |
| Build Expiration    | Immediately      |

Save.

---

## Step 4 – Update the Pull Request

Return to your Pull Request.

Azure DevOps should automatically queue a validation build.

Wait for the build to finish.

---

## Checkpoint

Verify the following.

- Build Validation policy exists.
- Validation build started automatically.
- Build completed successfully.
- Pull Request now shows one completed policy.
