# Lab 1 – Build a Governed Repository

**Estimated Duration:** 90 Minutes

**Difficulty:** Intermediate

---

# Objective

By the end of this lab, you will be able to:

- Create an enterprise-ready Azure Repos repository
- Configure repository governance
- Enforce branch protection policies
- Understand how Azure DevOps evaluates pull request policies
- Verify repository governance before onboarding additional developers

---

# Scenario

You are the first Platform Engineer at **HEAPP**.

The organization has recently adopted Azure DevOps. Nothing is protected, and developers can push directly to `main`. Before additional engineers join the team, you must establish repository governance that every future project will inherit.

Throughout this lab, you will configure repository protections using the Azure DevOps CLI and verify the results in the Azure DevOps web portal.

---

# Repository Structure

By the end of this lab your repository should look similar to the following.

```text
<Your-Name>-repo
├── ansible
├── docs
│   └── adr
├── infra
│   ├── envs
│   │   ├── dev
│   │   └── prod
│   └── modules
├── pipelines
│   └── templates
├── .pre-commit-config.yaml
└── README.md
```

---

# Task 1 – Create the Repository

## Outcome

By the end of this task you will have:

- Created an Azure Repos repository
- Configured SSH authentication
- Cloned the repository
- Created the enterprise directory structure
- Published the initial commit

---

## Step 0 – Install the Azure DevOps CLI Extension

Install the Azure DevOps extension.

```bash
az extension add --name azure-devops
```

Verify the extension has been installed.

```bash
az extension list --output table
```

Expected Output

```
Name
--------------
azure-devops
```

---

## Step 1 – Create the Repository

Create your repository.

Replace `<Your-Name>` with your assigned repository name.

```bash
az repos create \
  --name "<Your-Name>-repo" \
  --project "hitachi-training-s2" \
  --organization "https://dev.azure.com/startsmltrain"
```

Expected Output

```json
{
    "defaultBranch": "refs/heads/main",
    "name": "<Your-Name>-repo",
    ...
}
```

---

## Step 2 – Generate an SSH Key

Generate a dedicated SSH key for this training.

When prompted for a passphrase, press **Enter** twice.

```bash
ssh-keygen \
    -t rsa \
    -b 4096 \
    -C "<Your-Azure-Email>" \
    -f ~/.ssh/hitachi_training-<Your-Name>
```

Verify the key pair was created.

```bash
ls ~/.ssh
```

You should see:

```
hitachi_training-<Your-Name>
hitachi_training-<Your-Name>.pub
```

---

## Step 3 – Upload the Public Key

Display the public key.

```bash
cat ~/.ssh/hitachi_training-<Your-Name>.pub
```

Copy the entire output.

Navigate to

```
Azure DevOps
User Settings
SSH Public Keys
New Key
```

Paste the public key.

Click **Add**.

---

## Step 4 – Configure SSH

Open your SSH configuration.

```bash
nano ~/.ssh/config
```

Add the following.

```text
Host ssh.dev.azure.com
    IdentityFile ~/.ssh/hitachi_training-<Your-Name>
    IdentitiesOnly yes
```

Save the file.

---

## Step 5 – Clone the Repository

Clone the repository.

```bash
git clone git@ssh.dev.azure.com:v3/startsmltrain/hitachi-training-s2/<Your-Name>-repo

cd <Your-Name>-repo
```

Verify the configured remote.

```bash
git remote -v
```

Expected Output

```
origin  git@ssh.dev.azure.com:...
```

---

## Step 6 – Create the Enterprise Repository Structure

Execute the following.

```bash
for dir in \
infra/modules \
infra/envs/dev \
infra/envs/prod \
pipelines/templates \
ansible \
docs/adr
do
    mkdir -p "$dir"
    touch "$dir/.gitkeep"
done
```

Verify.

```bash
tree
```

Expected Output

```text
.
├── ansible
├── docs
│   └── adr
├── infra
│   ├── envs
│   │   ├── dev
│   │   └── prod
│   └── modules
└── pipelines
    └── templates
```

---

## Step 7 – Publish the Initial Commit

Stage the repository.

```bash
git add .
```

Commit.

```bash
git commit -m "Initialize repository structure"
```

Push.

```bash
git push origin main
```

---

# Checkpoint

Before continuing verify the following.

- Repository exists in Azure DevOps
- SSH authentication works
- Repository has been cloned successfully
- Repository structure matches the diagram
- Initial commit exists on `main`

---

# Task 2 – Configure Repository Governance

## Outcome

By the end of this task, pull requests targeting `main` will require:

- Two reviewers
- Resolved review comments
- Linked work item
- Squash merge only

---

## Step 0 – Configure Variables

Execute the following.

```bash
REPO_NAME="<Your-Name>-repo"

PROJECT="hitachi-training-s2"
ORG="https://dev.azure.com/startsmltrain"

REPO_ID=$(
az repos show \
    --repository $REPO_NAME \
    --project $PROJECT \
    --organization $ORG \
    --query id \
    --output tsv
)
```

Verify.

```bash
echo $REPO_ID
```

A GUID should be displayed.

---

## Step 1 – Configure Minimum Reviewers

Execute.

```bash
az repos policy approver-count create \
  --project $PROJECT \
  --repository-id $REPO_ID \
  --branch main \
  --minimum-approver-count 2 \
  --creator-vote-counts false \
  --allow-downvotes false \
  --reset-on-source-push true \
  --blocking true \
  --enabled true \
  --organization $ORG
```

Expected Output

```
JSON for Policy created successfully.
```

---

## Step 2 – Require Comment Resolution

Execute.

```bash
az repos policy comment-required create \
  --project $PROJECT \
  --repository-id $REPO_ID \
  --branch main \
  --blocking true \
  --enabled true \
  --organization $ORG
```

Expected Output

```
JSON for Policy created successfully.
```

---

## Step 3 – Require Work Item Linking

Execute.

```bash
az repos policy work-item-linking create \
  --project $PROJECT \
  --repository-id $REPO_ID \
  --branch main \
  --blocking true \
  --enabled true \
  --organization $ORG
```

Expected Output

```
JSON for Policy created successfully.
```

---

## Step 4 – Configure Merge Strategy

Execute.

```bash
az repos policy merge-strategy create \
  --project $PROJECT \
  --repository-id $REPO_ID \
  --branch main \
  --blocking true \
  --enabled true \
  --use-squash-merge true \
  --allow-no-fast-forward false \
  --allow-rebase false \
  --allow-rebase-merge false \
  --organization $ORG
```

Expected Output

```
JSON for Policy created successfully.
```

---

# Task 3 – Verify Repository Governance

## Outcome

Confirm that Azure DevOps reflects the policies configured through the Azure CLI.

---

## Step 1

Navigate to

```
Repos
→ Branches
→ main
→ Branch Policies
```

Verify the following policies are configured.

| Policy                     | Expected Configuration |
| -------------------------- | ---------------------- |
| Minimum Reviewers          | 2                      |
| Reset approvals after push | Enabled                |
| Creator vote counts        | Disabled               |
| Comment Resolution         | Enabled                |
| Work Item Linking          | Enabled                |
| Merge Strategy             | Squash only            |

---

# Task 4 – Configure Local Security Controls

## Outcome

By the end of this task:

- Every commit will be checked locally.
- Secrets will be detected before they enter Git history.
- YAML syntax will be validated.
- Terraform formatting and validation will run automatically.

---

## Step 0 - Create the Python Virtual Environment


Create and Activate the virtual environment.
```
python3 -m venv .venv
source .venv/bin/activate
```

## Step 1 – Install Required Packages

Install the required Python packages.

```bash
pip install \
pre-commit \
detect-secrets \
yamllint
```

Verify.

```bash
pre-commit --version

detect-secrets --version

yamllint --version
```

---

## Step 2 – Create the pre-commit Configuration

Create the configuration file.

```bash
touch .pre-commit-config.yaml
```

Open the file.

```bash
nano .pre-commit-config.yaml
```

Paste the following configuration.

```yaml
repos:

- repo: https://github.com/pre-commit/pre-commit-hooks
  rev: v4.6.0
  hooks:
    - id: check-merge-conflict
    - id: end-of-file-fixer
    - id: trailing-whitespace
    - id: check-yaml
      args:
        - --allow-multiple-documents

- repo: https://github.com/Yelp/detect-secrets
  rev: v1.5.0
  hooks:
    - id: detect-secrets
      args:
        - --baseline
        - .secrets.baseline

- repo: https://github.com/antonbabenko/pre-commit-terraform
  rev: v1.99.0
  hooks:
    - id: terraform_fmt
    - id: terraform_validate
```

Save the file.

---

## Step 3 – Generate the Secret Baseline

Generate the baseline.

```bash
detect-secrets scan > .secrets.baseline
```

---

## Step 4 – Install the Git Hooks

```bash
pre-commit install
```

Expected output.

```
pre-commit installed at .git/hooks/pre-commit
```

---

## Step 5 – Validate the Repository

Run every hook.

```bash
pre-commit run --all-files
```

Expected output.

```
check-yaml........................Passed

detect-secrets....................Passed

terraform_fmt.....................Passed
```

---

## Step 6 – Verify Secret Detection

Create a temporary file.

```bash
nano secrets.txt
```

Paste the following fake AWS credentials.

```text
AWS_ACCESS_KEY_ID=AKIAIOSFODNN7EXAMPLE

AWS_SECRET_ACCESS_KEY=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
```

Attempt to commit.

```bash
git add secrets.txt

git commit -m "Testing secret detection"
```

The commit should fail.

Example output.

```
Detect Secrets................................Failed
```

Delete the file.

```bash
rm secrets.txt
```

Reset Git.

```bash
git restore --staged .
```

---

## Checkpoint

Confirm the following.

- pre-commit is installed.
- detect-secrets is working.
- YAML validation passes.
- Secret detection prevented the commit.

Your instructor should verify that the secret commit was blocked before continuing.

---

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

---

# Task 6 – Create a Feature Branch

## Outcome

By the end of this task you will:

- Create a feature branch using GitHub Flow.
- Make a small change.
- Publish the branch.
- Open your first Pull Request.

---

## Step 1 – Create a Feature Branch

Create a new feature branch.

```bash
git checkout -b feature/repository-documentation
```

Verify your current branch.

```bash
git branch
```

Expected Output

```
* feature/repository-documentation
  main
```

---

## Step 2 – Create a README

Create a README file.

```bash
nano README.md
```

Add the following.

```markdown
# HEAPP Platform Repository

This repository contains the shared platform components used by the HEAPP engineering team.

## Repository Structure

- Infrastructure
- Azure Pipelines
- Documentation
- Ansible
```

Save the file.

---

## Step 3 – Commit Your Changes

```bash
git add README.md

git commit -m "Add initial repository documentation"
```

---

## Step 4 – Push the Feature Branch

```bash
git push --set-upstream origin feature/repository-documentation
```

---

## Step 5 – Create a Pull Request

Navigate to

```
Repos
→ Pull Requests
→ New Pull Request
```

Configure:

| Field  | Value                                |
| ------ | ------------------------------------ |
| Source | feature/repository-documentation     |
| Target | main                                 |
| Title  | Add initial repository documentation |

Click

```
Create
```

---

## Checkpoint

Verify the following.

- Feature branch exists.
- Pull Request created successfully.
- Target branch is `main`.

Do not merge the Pull Request.

---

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

---

# Task 8 – Trigger Policy Failures

## Outcome

Observe how Azure DevOps prevents changes from reaching `main` when repository policies have not been satisfied.

---

## Step 1 – Attempt to Merge

Without making any additional changes, click

```
Complete
```

Observe the result.

The merge should be blocked.

---

## Step 2 – Review Policy Status

Locate the **Policies** section.

Record the status of each policy.

| Policy             | Status |
| ------------------ | ------ |
| Build Validation   |        |
| Minimum Reviewers  |        |
| Work Item Linking  |        |
| Comment Resolution |        |

---

## Step 3 – Satisfy Minimum Reviewers

Ask two classmates to review your Pull Request.

Each reviewer should approve the Pull Request.

Observe the policy update.

---

## Step 4 – Create an Unresolved Comment

Using another account, add a review comment.

Example:

```
Please improve the repository description.
```

Attempt to merge again.

Observe the result.

The merge should remain blocked.

Resolve the comment.

Observe the policy update.

---

## Step 5 – Link a Work Item

Create a Task in Azure Boards.

Navigate to

```
Boards
→ Work Items
→ New Task
```

Title

```
Initialize Platform Repository
```

Return to the Pull Request.

Click

```
Linked Work Items
```

Associate the task.

Observe the policy update.

---

## Checkpoint

Verify every policy now displays a green checkmark.

Your Pull Request should now satisfy:

- Build Validation
- Two Reviewers
- Work Item Linking
- Comment Resolution

Do not merge yet.

---

# Task 9 – Complete the Governed Merge

## Outcome

Successfully merge a Pull Request after satisfying every repository policy.

---

## Step 1 – Review Merge Strategy

Click

```
Complete Pull Request
```

Observe the available merge options.

Only

```
Squash Commit
```

should be available.

---

## Step 2 – Complete the Merge

Click

```
Complete Merge
```

Wait for Azure DevOps to complete the operation.

---

## Step 3 – Update Your Local Repository

Switch back to `main`.

```bash
git checkout main
```

Pull the latest changes.

```bash
git pull origin main
```

Display the commit history.

```bash
git log --oneline --graph
```

Expected Output

```
* 3a9d5f2 Add initial repository documentation
* 1d4e4c0 Initialize repository structure
```

Notice that the feature branch history has been squashed into a single commit.

---

## Final Checkpoint

Verify the following.

- Pull Request merged successfully.
- `main` contains the new changes.
- All repository policies were satisfied before merging.
- Merge completed using a squash commit.
- Feature branch can be safely deleted.

Congratulations!

You have successfully implemented and used a governed Azure Repos repository using enterprise pull request workflows.