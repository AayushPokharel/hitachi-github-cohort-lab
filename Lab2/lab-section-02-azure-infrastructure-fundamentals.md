# Lab: Azure Infrastructure Fundamentals — Terraform Landing Zone & Network Watcher Troubleshooting

## Objective

Author a modular Terraform configuration that stands up a multi-tier Azure landing zone (resource group, VNet with tiered subnets, NSGs, Linux + Windows VMs, App Service with a staging slot, Storage, Key Vault, and a private endpoint), then diagnose NSG, DNS, connectivity, and routing behaviour end-to-end with Azure-native tooling.

## Prerequisites

- Azure subscription with **Contributor** rights (Owner or User Access Administrator if you extend the lab with role assignments).
- **Azure CLI** `2.60+` — verify with `az version`.
- **Terraform** `1.9+` — verify with `terraform version`.
- **Graphviz** (`dot`) installed locally for rendering the execution graph (`sudo apt install graphviz` / `brew install graphviz`).
- An SSH key pair present at `~/.ssh/id_rsa.pub` — generate with `ssh-keygen -t ed25519 -f ~/.ssh/id_rsa -N ""` if missing.
- Signed in and pointed at the target subscription (see Step 0).
- Network Watcher enabled in the deployment region (auto-enabled in most regions; Step 10 forces it if not).

> **Provider version note:** This lab pins `azurerm ~> 4.0` (currently `4.81`). AzureRM `v5.0.0` shipped 30 Jul 2026 with breaking changes — **do not** let `terraform init` pull v5 mid-class; the pin below prevents it.

---

## Step-by-Step Execution

### Step 0: Authenticate and select the subscription

Log in, list subscriptions, and export the subscription ID that AzureRM v4 requires.

```bash
az login
az account list --output table
az account set --subscription "<YOUR_SUBSCRIPTION_NAME_OR_ID>"

# AzureRM v4 requires the subscription ID to be resolvable — export it for Terraform
export ARM_SUBSCRIPTION_ID=$(az account show --query id -o tsv)
echo "Using subscription: $ARM_SUBSCRIPTION_ID"
```

Set the Windows local-admin password as an environment variable (never commit it to a `.tfvars` file).

```bash
# TF_VAR_ prefix maps directly to the Terraform variable "windows_admin_password"
export TF_VAR_windows_admin_password='ChangeMe-$(openssl rand -hex 6)!Aa1'
```

### Step 1: Scaffold the project

Create the working directory and empty configuration files.

```bash
mkdir -p azure-landing-zone/environments && cd azure-landing-zone
touch versions.tf variables.tf locals.tf network.tf compute.tf appservice.tf data.tf outputs.tf
touch environments/dev.tfvars environments/test.tfvars environments/prod.tfvars
```

### Step 2: Pin Terraform and the AzureRM provider

Write `versions.tf` — declares required versions and the provider `features {}` block.

```hcl
# versions.tf
terraform {
  required_version = ">= 1.9.0"

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 4.0"
    }
    random = {
      source  = "hashicorp/random"
      version = "~> 3.6"
    }
  }
}

provider "azurerm" {
  # subscription_id is read from ARM_SUBSCRIPTION_ID exported in Step 0
  features {
    key_vault {
      purge_soft_delete_on_destroy    = true
      recover_soft_deleted_key_vaults = true
    }
    resource_group {
      prevent_deletion_if_contains_resources = false
    }
  }
}
```

### Step 3: Declare variables

Write `variables.tf` — all environment-specific inputs, with validation and sensitivity flags.

```hcl
# variables.tf
variable "project" {
  description = "Short workload name used in resource naming."
  type        = string
  default     = "heapp"
}

variable "environment" {
  description = "Deployment environment."
  type        = string
  validation {
    condition     = contains(["dev", "test", "prod"], var.environment)
    error_message = "environment must be one of: dev, test, prod."
  }
}

variable "location" {
  description = "Azure region for all resources."
  type        = string
  default     = "eastus"
}

variable "location_short" {
  description = "Short region code used in naming."
  type        = string
  default     = "eus"
}

variable "vm_size" {
  description = "SKU size for both VMs."
  type        = string
  default     = "Standard_B2s"
}

variable "app_service_sku" {
  description = "App Service Plan SKU. S1+ is required for deployment slots AND regional VNet integration."
  type        = string
  default     = "S1"
}

variable "storage_replication_type" {
  description = "Storage account replication (LRS, ZRS, GRS...)."
  type        = string
  default     = "LRS"
}

variable "admin_username" {
  description = "Local admin username for both VMs."
  type        = string
  default     = "azureadmin"
}

variable "admin_ssh_public_key" {
  description = "Path to the SSH public key for the Linux VM."
  type        = string
  default     = "~/.ssh/id_rsa.pub"
}

variable "windows_admin_password" {
  description = "Local admin password for the Windows VM (set via TF_VAR_windows_admin_password)."
  type        = string
  sensitive   = true
}

variable "mgmt_source_cidr" {
  description = "Source CIDR permitted to SSH into the web tier. Tighten to <your-ip>/32."
  type        = string
  default     = "0.0.0.0/0"
}

variable "extra_tags" {
  description = "Additional tags merged onto every resource."
  type        = map(string)
  default     = {}
}
```

### Step 4: Define locals — naming standard & tagging

Write `locals.tf` — a single naming prefix and a common tag map drive the entire landing zone.

```hcl
# locals.tf
locals {
  # Consistent naming: <type>-<project>-<env>-<region>
  name_prefix = "${var.project}-${var.environment}-${var.location_short}"

  common_tags = merge(
    {
      project     = var.project
      environment = var.environment
      managed_by  = "terraform"
      cost_center = "platform-engineering"
    },
    var.extra_tags
  )
}
```

### Step 5: Resource group, VNet, subnets, and NSGs

Write `network.tf` — the RG, a `/16` VNet with four tiered subnets, and least-privilege NSGs with subnet associations. The `data.tf` reference for `random_string` is created in Step 8.

```hcl
# network.tf
resource "azurerm_resource_group" "this" {
  name     = "rg-${local.name_prefix}"
  location = var.location
  tags     = local.common_tags
}

resource "azurerm_virtual_network" "this" {
  name                = "vnet-${local.name_prefix}"
  location            = azurerm_resource_group.this.location
  resource_group_name = azurerm_resource_group.this.name
  address_space       = ["10.20.0.0/16"]
  tags                = local.common_tags
}

resource "azurerm_subnet" "shared" {
  name                 = "snet-shared-services"
  resource_group_name  = azurerm_resource_group.this.name
  virtual_network_name = azurerm_virtual_network.this.name
  address_prefixes     = ["10.20.1.0/24"]
}

resource "azurerm_subnet" "web" {
  name                 = "snet-web-tier"
  resource_group_name  = azurerm_resource_group.this.name
  virtual_network_name = azurerm_virtual_network.this.name
  address_prefixes     = ["10.20.2.0/24"]
}

resource "azurerm_subnet" "data" {
  name                              = "snet-data-tier"
  resource_group_name               = azurerm_resource_group.this.name
  virtual_network_name              = azurerm_virtual_network.this.name
  address_prefixes                  = ["10.20.3.0/24"]
  private_endpoint_network_policies = "Disabled" # required to host the private endpoint in Step 9
}

# Dedicated, delegated subnet for App Service regional VNet integration
resource "azurerm_subnet" "appsvc" {
  name                 = "snet-appsvc-integration"
  resource_group_name  = azurerm_resource_group.this.name
  virtual_network_name = azurerm_virtual_network.this.name
  address_prefixes     = ["10.20.4.0/24"]

  delegation {
    name = "appservice-delegation"
    service_delegation {
      name    = "Microsoft.Web/serverFarms"
      actions = ["Microsoft.Network/virtualNetworks/subnets/action"]
    }
  }
}

# Web-tier NSG: HTTPS/HTTP from the internet, SSH only from the mgmt CIDR
resource "azurerm_network_security_group" "web" {
  name                = "nsg-web-${local.name_prefix}"
  location            = azurerm_resource_group.this.location
  resource_group_name = azurerm_resource_group.this.name
  tags                = local.common_tags

  security_rule {
    name                       = "allow-https-inbound"
    priority                   = 100
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "443"
    source_address_prefix      = "Internet"
    destination_address_prefix = "*"
  }

  security_rule {
    name                       = "allow-http-inbound"
    priority                   = 110
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "80"
    source_address_prefix      = "Internet"
    destination_address_prefix = "*"
  }

  security_rule {
    name                       = "allow-ssh-from-mgmt"
    priority                   = 120
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "22"
    source_address_prefix      = var.mgmt_source_cidr
    destination_address_prefix = "*"
  }
}

# Data-tier NSG: SQL (1433) and RDP (3389) only from the web subnet, everything else denied.
# NOTE: RDP-from-web is for the connectivity demo in Step 12; in production, front it with Azure Bastion.
resource "azurerm_network_security_group" "data" {
  name                = "nsg-data-${local.name_prefix}"
  location            = azurerm_resource_group.this.location
  resource_group_name = azurerm_resource_group.this.name
  tags                = local.common_tags

  security_rule {
    name                       = "allow-sql-from-web"
    priority                   = 100
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "1433"
    source_address_prefix      = "10.20.2.0/24"
    destination_address_prefix = "*"
  }

  security_rule {
    name                       = "allow-rdp-from-web"
    priority                   = 110
    direction                  = "Inbound"
    access                     = "Allow"
    protocol                   = "Tcp"
    source_port_range          = "*"
    destination_port_range     = "3389"
    source_address_prefix      = "10.20.2.0/24"
    destination_address_prefix = "*"
  }

  security_rule {
    name                       = "deny-all-inbound"
    priority                   = 4096
    direction                  = "Inbound"
    access                     = "Deny"
    protocol                   = "*"
    source_port_range          = "*"
    destination_port_range     = "*"
    source_address_prefix      = "*"
    destination_address_prefix = "*"
  }
}

resource "azurerm_subnet_network_security_group_association" "web" {
  subnet_id                 = azurerm_subnet.web.id
  network_security_group_id = azurerm_network_security_group.web.id
}

resource "azurerm_subnet_network_security_group_association" "data" {
  subnet_id                 = azurerm_subnet.data.id
  network_security_group_id = azurerm_network_security_group.data.id
}
```

> **Peering note:** This single-VNet landing zone needs no peering. If you split shared-services into its own VNet, add `azurerm_virtual_network_peering` in both directions with `allow_forwarded_traffic = true`.

### Step 6: Compute — Linux (web) + Windows (data) VMs

Write `compute.tf` — a public-facing zonal Linux VM in the web tier and a private zonal Windows VM in the data tier, both on Premium managed disks.

```hcl
# compute.tf
resource "azurerm_public_ip" "linux" {
  name                = "pip-linux-${local.name_prefix}"
  location            = azurerm_resource_group.this.location
  resource_group_name = azurerm_resource_group.this.name
  allocation_method   = "Static"
  sku                 = "Standard"
  zones               = ["1"]
  tags                = local.common_tags
}

resource "azurerm_network_interface" "linux" {
  name                = "nic-linux-${local.name_prefix}"
  location            = azurerm_resource_group.this.location
  resource_group_name = azurerm_resource_group.this.name
  tags                = local.common_tags

  ip_configuration {
    name                          = "ipconfig1"
    subnet_id                     = azurerm_subnet.web.id
    private_ip_address_allocation = "Dynamic"
    public_ip_address_id          = azurerm_public_ip.linux.id
  }
}

resource "azurerm_linux_virtual_machine" "web" {
  name                  = "vm-web-linux-${var.environment}"
  computer_name         = "vmweblinux"
  resource_group_name   = azurerm_resource_group.this.name
  location              = azurerm_resource_group.this.location
  size                  = var.vm_size
  zone                  = "1"
  admin_username        = var.admin_username
  network_interface_ids = [azurerm_network_interface.linux.id]
  tags                  = local.common_tags

  admin_ssh_key {
    username   = var.admin_username
    public_key = file(pathexpand(var.admin_ssh_public_key))
  }

  os_disk {
    caching              = "ReadWrite"
    storage_account_type = "Premium_LRS"
  }

  source_image_reference {
    publisher = "Canonical"
    offer     = "ubuntu-24_04-lts"
    sku       = "server"
    version   = "latest"
  }
}

resource "azurerm_network_interface" "windows" {
  name                = "nic-win-${local.name_prefix}"
  location            = azurerm_resource_group.this.location
  resource_group_name = azurerm_resource_group.this.name
  tags                = local.common_tags

  ip_configuration {
    name                          = "ipconfig1"
    subnet_id                     = azurerm_subnet.data.id
    private_ip_address_allocation = "Dynamic"
  }
}

resource "azurerm_windows_virtual_machine" "data" {
  name                  = "vm-data-win-${var.environment}"
  computer_name         = "vmdatawin"
  resource_group_name   = azurerm_resource_group.this.name
  location              = azurerm_resource_group.this.location
  size                  = var.vm_size
  zone                  = "2"
  admin_username        = var.admin_username
  admin_password        = var.windows_admin_password
  network_interface_ids = [azurerm_network_interface.windows.id]
  tags                  = local.common_tags

  os_disk {
    caching              = "ReadWrite"
    storage_account_type = "Premium_LRS"
  }

  source_image_reference {
    publisher = "MicrosoftWindowsServer"
    offer     = "WindowsServer"
    sku       = "2022-datacenter-azure-edition"
    version   = "latest"
  }
}
```

### Step 7: App Service plan, web app, staging slot, VNet integration

Write `appservice.tf` — a Linux plan, a .NET 8 web app wired into the delegated subnet, plus a staging deployment slot.

```hcl
# appservice.tf
resource "azurerm_service_plan" "this" {
  name                = "asp-${local.name_prefix}"
  resource_group_name = azurerm_resource_group.this.name
  location            = azurerm_resource_group.this.location
  os_type             = "Linux"
  sku_name            = var.app_service_sku
  tags                = local.common_tags
}

resource "azurerm_linux_web_app" "this" {
  name                      = "app-${local.name_prefix}-${random_string.suffix.result}"
  resource_group_name       = azurerm_resource_group.this.name
  location                  = azurerm_service_plan.this.location
  service_plan_id           = azurerm_service_plan.this.id
  virtual_network_subnet_id = azurerm_subnet.appsvc.id
  https_only                = true
  tags                      = local.common_tags

  site_config {
    always_on           = true
    minimum_tls_version = "1.2"
    application_stack {
      dotnet_version = "8.0"
    }
  }

  app_settings = {
    "ENVIRONMENT" = var.environment
  }
}

resource "azurerm_linux_web_app_slot" "staging" {
  name           = "staging"
  app_service_id = azurerm_linux_web_app.this.id
  https_only     = true
  tags           = local.common_tags

  site_config {
    minimum_tls_version = "1.2"
    application_stack {
      dotnet_version = "8.0"
    }
  }
}
```

### Step 8: Storage, Key Vault, and a private endpoint (with private DNS)

Write `data.tf` — a globally-unique suffix, Storage account, RBAC-enabled Key Vault (via the `azurerm_client_config` **data source**), and a blob private endpoint with its private DNS zone. This private endpoint drives the DNS troubleshooting in Step 13.

```hcl
# data.tf
data "azurerm_client_config" "current" {}

resource "random_string" "suffix" {
  length  = 6
  upper   = false
  special = false
  numeric = true
}

resource "azurerm_storage_account" "this" {
  name                       = "st${var.project}${var.environment}${random_string.suffix.result}"
  resource_group_name        = azurerm_resource_group.this.name
  location                   = azurerm_resource_group.this.location
  account_tier               = "Standard"
  account_replication_type   = var.storage_replication_type
  access_tier                = "Hot"
  min_tls_version            = "TLS1_2"
  https_traffic_only_enabled = true
  tags                       = local.common_tags
}

resource "azurerm_key_vault" "this" {
  name                       = "kv-${var.project}-${var.environment}-${random_string.suffix.result}"
  location                   = azurerm_resource_group.this.location
  resource_group_name        = azurerm_resource_group.this.name
  tenant_id                  = data.azurerm_client_config.current.tenant_id
  sku_name                   = "standard"
  enable_rbac_authorization  = true
  purge_protection_enabled   = false
  soft_delete_retention_days = 7
  tags                       = local.common_tags
}

resource "azurerm_private_dns_zone" "blob" {
  name                = "privatelink.blob.core.windows.net"
  resource_group_name = azurerm_resource_group.this.name
  tags                = local.common_tags
}

resource "azurerm_private_dns_zone_virtual_network_link" "blob" {
  name                  = "pdnslink-blob-${local.name_prefix}"
  resource_group_name   = azurerm_resource_group.this.name
  private_dns_zone_name  = azurerm_private_dns_zone.blob.name
  virtual_network_id    = azurerm_virtual_network.this.id
  registration_enabled  = false
  tags                  = local.common_tags
}

resource "azurerm_private_endpoint" "storage_blob" {
  name                = "pe-blob-${local.name_prefix}"
  location            = azurerm_resource_group.this.location
  resource_group_name = azurerm_resource_group.this.name
  subnet_id           = azurerm_subnet.data.id
  tags                = local.common_tags

  private_service_connection {
    name                           = "psc-blob"
    private_connection_resource_id = azurerm_storage_account.this.id
    subresource_names              = ["blob"]
    is_manual_connection           = false
  }

  private_dns_zone_group {
    name                 = "pdns-group-blob"
    private_dns_zone_ids = [azurerm_private_dns_zone.blob.id]
  }
}
```

### Step 9: Outputs

Write `outputs.tf` — surface the values needed for the troubleshooting lab and for downstream stages.

```hcl
# outputs.tf
output "resource_group_name" {
  value = azurerm_resource_group.this.name
}

output "linux_vm_public_ip" {
  description = "Public IP of the Linux web VM."
  value       = azurerm_public_ip.linux.ip_address
}

output "linux_vm_private_ip" {
  value = azurerm_network_interface.linux.private_ip_address
}

output "windows_vm_private_ip" {
  value = azurerm_network_interface.windows.private_ip_address
}

output "app_service_url" {
  description = "Production App Service URL."
  value       = "https://${azurerm_linux_web_app.this.default_hostname}"
}

output "app_service_staging_url" {
  value = "https://${azurerm_linux_web_app_slot.staging.default_hostname}"
}

output "storage_account_name" {
  value = azurerm_storage_account.this.name
}

output "key_vault_uri" {
  value = azurerm_key_vault.this.vault_uri
}

output "linux_nic_name" {
  description = "Used by Network Watcher effective-routes checks."
  value       = azurerm_network_interface.linux.name
}
```

### Step 10: Per-environment variable files

Populate the three tfvars files — this is the "variables for dev/test/prod" deliverable.

```hcl
# environments/dev.tfvars
environment              = "dev"
location                 = "eastus"
location_short           = "eus"
vm_size                  = "Standard_B2s"
app_service_sku          = "S1"
storage_replication_type = "LRS"
mgmt_source_cidr         = "0.0.0.0/0" # replace with <your-public-ip>/32
```

```hcl
# environments/test.tfvars
environment              = "test"
location                 = "eastus"
location_short           = "eus"
vm_size                  = "Standard_B2s"
app_service_sku          = "S1"
storage_replication_type = "ZRS"
mgmt_source_cidr         = "0.0.0.0/0"
```

```hcl
# environments/prod.tfvars
environment              = "prod"
location                 = "eastus2"
location_short           = "eus2"
vm_size                  = "Standard_D2s_v5"
app_service_sku          = "P1v3"
storage_replication_type = "GRS"
mgmt_source_cidr         = "0.0.0.0/0"
```

### Step 11: fmt, validate, plan, and inspect the execution graph

Format, validate, initialise, then produce a saved plan and render its dependency graph.

```bash
# Canonicalise formatting across every file, then static-validate the config
terraform fmt -recursive
terraform init
terraform validate
```

```bash
# Produce a saved, reviewable plan for the dev environment
terraform plan -var-file=environments/dev.tfvars -out=dev.tfplan
```

```bash
# Render the execution graph to SVG (requires graphviz 'dot')
terraform graph -type=plan | dot -Tsvg > dev-graph.svg
# No graphviz? Inspect the raw DOT relationships instead:
terraform graph -type=plan | head -n 40
```

### Step 12: Apply

Deploy the dev landing zone from the saved plan (≈ 5–8 minutes; VMs and the private endpoint dominate the time).

```bash
terraform apply "dev.tfplan"
```

Capture the outputs you'll need for troubleshooting.

```bash
# Export key values into shell variables for the Network Watcher commands
export RG=$(terraform output -raw resource_group_name)
export WIN_IP=$(terraform output -raw windows_vm_private_ip)
export LINUX_IP=$(terraform output -raw linux_vm_private_ip)
export NIC=$(terraform output -raw linux_nic_name)
export STG=$(terraform output -raw storage_account_name)
echo "RG=$RG  WIN_IP=$WIN_IP  LINUX_IP=$LINUX_IP  STG=$STG"
```

### Step 13: (Reference) targeting, import, and replace

Demonstrate surgical state operations — run these ad hoc, they are not part of the standard flow.

```bash
# Target a single resource (e.g. re-plan just the web app)
terraform plan -var-file=environments/dev.tfvars -target=azurerm_linux_web_app.this

# Import an existing resource into state (example: an RG created out-of-band)
# terraform import azurerm_resource_group.this /subscriptions/<sub-id>/resourceGroups/<name>

# Force-recreate a resource on the next apply (modern replacement for 'taint')
terraform plan -var-file=environments/dev.tfvars -replace=azurerm_linux_virtual_machine.web
```

### Step 14: Troubleshooting — NSG rule evaluation with IP flow verify

Ensure Network Watcher is enabled in the region (usually automatic).

```bash
az network watcher configure --resource-group NetworkWatcherRG --locations eastus --enabled true
```

Verify that inbound SQL (1433) from the web subnet is **allowed** on the data VM.

```bash
az network watcher test-ip-flow \
  --resource-group "$RG" \
  --vm vm-data-win-dev \
  --direction Inbound \
  --protocol TCP \
  --local "$WIN_IP:1433" \
  --remote "$LINUX_IP:52000" \
  --out table
```

Now prove that an unlisted port (e.g. 8080) is **denied** by the catch-all rule.

```bash
az network watcher test-ip-flow \
  --resource-group "$RG" \
  --vm vm-data-win-dev \
  --direction Inbound \
  --protocol TCP \
  --local "$WIN_IP:8080" \
  --remote "$LINUX_IP:52000" \
  --out table
```

### Step 15: Troubleshooting — VM-to-VM connection troubleshoot

Install the Network Watcher agent on the **source** VM (required by `test-connectivity`).

```bash
az vm extension set \
  --resource-group "$RG" \
  --vm-name vm-web-linux-dev \
  --name NetworkWatcherAgentLinux \
  --publisher Microsoft.Azure.NetworkWatcher \
  --version 1.4
```

Run a **passing** VM-to-VM test (web → data on RDP/3389, which the NSG allows and Windows listens on).

```bash
az network watcher test-connectivity \
  --resource-group "$RG" \
  --source-resource vm-web-linux-dev \
  --dest-resource vm-data-win-dev \
  --dest-port 3389 \
  --protocol Tcp \
  --out table
```

Run a **failing** test (web → data on SSH/22, which the data NSG denies) and read the hop analysis.

```bash
az network watcher test-connectivity \
  --resource-group "$RG" \
  --source-resource vm-web-linux-dev \
  --dest-resource vm-data-win-dev \
  --dest-port 22 \
  --protocol Tcp
```

### Step 16: Troubleshooting — DNS resolution for the private endpoint

From your workstation, list the private-endpoint IP that the storage blob should resolve to inside the VNet.

```bash
# The private endpoint NIC IP — this is what nslookup from inside the VNet must return
az network private-endpoint show -g "$RG" -n "pe-blob-heapp-dev-eus" \
  --query "customDnsConfigs[].ipAddresses" -o tsv
```

From an **RDP session on the Windows data VM**, run these PowerShell diagnostics. A private `10.20.3.x` answer = healthy; a public IP = the private DNS zone link is missing/broken.

```powershell
# Resolve the blob endpoint — expect the private endpoint IP, not a public one
nslookup $env:STG.blob.core.windows.net

# Inspect the resolver cache to confirm the record and its source zone
Get-DnsClientCache | Where-Object { $_.Entry -like "*blob.core.windows.net*" } | Format-Table -AutoSize

# If stale/incorrect, clear and re-query
Clear-DnsClientCache
Resolve-DnsName "$($env:STG).blob.core.windows.net"
```

### Step 17: Troubleshooting — effective routes / asymmetric routing

Dump the effective route table on the web NIC to confirm the next hop for each destination.

```bash
az network nic show-effective-route-table \
  --resource-group "$RG" \
  --name "$NIC" \
  --out table
```

Cross-check the effective NSG rules actually applied to that NIC (subnet + NIC intersection).

```bash
az network nic list-effective-nsg \
  --resource-group "$RG" \
  --name "$NIC" \
  --query "value[].{Rule:name, Access:access, Direction:direction, Dest:destinationPortRange}" \
  --out table
```

---

## Verification Check

Run these to confirm the lab succeeded. Expected outputs are shown beneath each command.

**1. All Terraform outputs are populated**

```bash
terraform output
```
Expected — non-empty values, e.g.:
```
app_service_url          = "https://app-heapp-dev-eus-a1b2c3.azurewebsites.net"
key_vault_uri            = "https://kv-heapp-dev-a1b2c3.vault.azure.net/"
linux_vm_public_ip       = "20.x.x.x"
resource_group_name      = "rg-heapp-dev-eus"
storage_account_name     = "stheappdeva1b2c3"
windows_vm_private_ip    = "10.20.3.4"
```

**2. The full landing zone exists (Azure Resource Graph)**

```bash
az extension add --name resource-graph 2>/dev/null; \
az graph query -q "Resources | where resourceGroup =~ '$RG' | summarize count() by type | order by type asc" --out table
```
Expected — a table including `microsoft.compute/virtualmachines` (2), `microsoft.network/networksecuritygroups` (2), `microsoft.network/privateendpoints` (1), `microsoft.web/sites` (1), `microsoft.keyvault/vaults` (1), `microsoft.storage/storageaccounts` (1).

**3. NSG behaves as designed (IP flow verify)**

Re-run the two Step 14 commands. Expected:
```
# Port 1433
Access    RuleName
--------  ---------------------------------
Allow     allow-sql-from-web

# Port 8080
Access    RuleName
--------  ---------------------------------
Deny      deny-all-inbound
```

**4. VM-to-VM connectivity matches the NSG (connection troubleshoot)**
- Port **3389** → `ConnectionStatus: Reachable`, `ProbesFailed: 0`.
- Port **22** → `ConnectionStatus: Unreachable`, with an `Issues` entry of type `NetworkSecurityRule` naming the data-tier NSG.

**5. Private DNS resolves internally**

From the Windows VM, `nslookup <storage>.blob.core.windows.net`. Expected — the answer is a **private** address in `10.20.3.0/24` (the private endpoint), confirming the private DNS zone link is working:
```
Name:    <storage>.privatelink.blob.core.windows.net
Address: 10.20.3.4
```

**6. Effective routes are clean**

`az network nic show-effective-route-table ... --out table` returns the system defaults with no unexpected `UserDefined`/`Invalid` next hops:
```
Source    State    Address Prefix    Next Hop Type
--------  -------  ----------------  ----------------
Default   Active   10.20.0.0/16      VnetLocal
Default   Active   0.0.0.0/0         Internet
```

---

## Teardown

Destroy everything when the module is complete to stop billing.

```bash
terraform destroy -var-file=environments/dev.tfvars -auto-approve
```
