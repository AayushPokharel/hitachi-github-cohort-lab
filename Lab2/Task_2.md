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
