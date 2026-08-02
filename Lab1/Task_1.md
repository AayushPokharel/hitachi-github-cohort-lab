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
