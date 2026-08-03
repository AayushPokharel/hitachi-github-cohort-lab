# Task 1 – Prerequisites, Clone & Repository Structure

## Outcome

By the end of this task you will have:

- Authenticated the Azure DevOps CLI
- Configured SSH authentication
- Cloned your (empty) repository
- Created the enterprise directory structure and baseline config
- Pushed the initial commit to `main`

> Everything in this task is pushed straight to `main` **before** any branch policy exists. After
> Task 4, `main` is locked and all changes must go through pull requests.

---

## Step 0 – CLI Prerequisites

Install the Azure DevOps extension and sign in.

```bash
az extension add --name azure-devops
az login
az devops configure --defaults \
  organization=https://dev.azure.com/startsmltrain \
  project=hitachi-training-s2
```

---

## Step 1 – Generate an SSH Key

Replace `<Your-Name>` and `<Your-Azure-Email>` throughout this lab. Press **Enter** twice when
asked for a passphrase.

```bash
ssh-keygen -t rsa -b 4096 \
  -C "<Your-Azure-Email>" \
  -f ~/.ssh/hitachi_training-<Your-Name>
```

Verify:

```bash
ls ~/.ssh
```

You should see `hitachi_training-<Your-Name>` and `hitachi_training-<Your-Name>.pub`.

---

## Step 2 – Upload the Public Key

```bash
cat ~/.ssh/hitachi_training-<Your-Name>.pub
```

Copy the whole line. In the browser:

```
Azure DevOps → User Settings → SSH Public Keys → New Key
```

Paste it and click **Add**.

---

## Step 3 – Configure SSH

```bash
nano ~/.ssh/config
```

Add:

```text
Host ssh.dev.azure.com
    IdentityFile ~/.ssh/hitachi_training-<Your-Name>
    IdentitiesOnly yes
```

Save.

---

## Step 4 – Clone the Repository

Your instructor already created `<Your-Name>-repo`. Clone it (it is empty — the warning is normal).

```bash
git clone git@ssh.dev.azure.com:v3/startsmltrain/hitachi-training-s2/<Your-Name>-repo
cd <Your-Name>-repo
```

Verify the remote:

```bash
git remote -v
```

---

## Step 5 – Create the Directory Structure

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

---

## Step 6 – Add Baseline Config Files

Create a relaxed yamllint config so the validation pipeline lints predictably.

```bash
cat > .yamllint <<'YAML'
extends: relaxed
rules:
  line-length: disable
  document-start: disable
YAML
```

Create a `.gitignore`.

```bash
cat > .gitignore <<'GI'
.venv/
__pycache__/
*.pyc
.DS_Store
.terraform/
*.tfstate
*.tfstate.*
GI
```

Create the build-validation pipeline (you will wire it up in Task 3).

```bash
mkdir -p pipelines
cat > pipelines/build-validation.yml <<'YAML'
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
    displayName: Install dependencies

  - script: |
      yamllint .
    displayName: YAML validation
YAML
```

---

## Step 7 – Publish the Initial Commit

```bash
git add .
git commit -m "Initialize repository structure and build validation"
git branch -M main
git push -u origin main
```

---

## Checkpoint

- SSH authentication works (the clone succeeded over SSH).
- `main` exists in Azure DevOps with your structure.
- `pipelines/build-validation.yml`, `.yamllint`, and `.gitignore` are in `main`.
