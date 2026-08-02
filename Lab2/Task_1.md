### Step 0: Authenticate and select the subscription

Log in, list subscriptions, and export the subscription ID that AzureRM v4 requires.

```bash
az login
az account list --output table
az account set --subscription "89d4fdd2-c376-4dc8-a461-fd467b017bcc"

# AzureRM v4 requires the subscription ID to be resolvable — export it for Terraform
export ARM_SUBSCRIPTION_ID=$(az account show --query id -o tsv)
echo "Using subscription: $ARM_SUBSCRIPTION_ID"
```

Set the Windows local-admin password as an environment variable (never commit it to a `.tfvars` file).

```bash
# TF_VAR_ prefix maps directly to the Terraform variable "windows_admin_password"
export TF_VAR_windows_admin_password='ChangeMe-$(openssl rand -hex 6)'
```

### Step 1: Scaffold the project

Create the working directory and empty configuration files.

```bash
mkdir section_2_lab
cd section_2_lab

git clone https://github.com/AayushPokharel/Section2_repo.git
```

### Step 2: fmt, validate the terraform code

Format, validate, initialise, then produce a saved plan and render its dependency graph.

```bash
# Initialize the Terraform Providers
terraform init
```

```bash
# Validate the IaC
terraform validate
```

### Step 3: Find and Replace

In the file `data.tf` find and replace to fix the deprication warning.

```bash
# Find
enable_rbac_authorization = true
```

```bash
# Replace
rbac_authorization_enabled = true
```

```bash
# Validate
terraform validate
```

### Step 3: Plan and inspect the execution graph

```bash
# Produce a saved, reviewable plan for the dev environment
terraform plan -var-file=environments/dev.tfvars -out=dev.tfplan
```

```bash
terraform graph -type=plan | head -n 40
```
