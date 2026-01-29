# azure-custom-image-packer

This repository contains a Packer configuration to build a custom Ubuntu image for Azure.

Prerequisites
- Install Packer: https://www.packer.io/downloads
- Install and authenticate the Azure CLI (if building for Azure): `az login`
- Ensure any required service principal or environment variables for Azure are configured when running `packer build`.

Important files
- `ubuntu.pkr.hcl` — the Packer HCL template that defines the image build.
- `values.pkrvars.hcl` — variable values used during validation and build.

Quick usage
1. Initialize the working directory (downloads required plugins):

```bash
packer init ./ubuntu.pkr.hcl
```

2. Format Packer files (optional, enforces HCL style):

```bash
packer fmt .
```

3. Validate the template using the variables file:

```bash
packer validate -var-file="values.pkrvars.hcl" .
```

4. Build the image (uses variables from `values.pkrvars.hcl`):

```bash
packer build -var-file="values.pkrvars.hcl" .
```

Notes and tips
- Run `packer init` any time you add or change plugin/source blocks in the HCL template.
- `packer fmt` is helpful to keep the HCL readable and consistent across contributors.
- `packer validate` checks the template and interpolated variables without performing a build — fix errors reported here before running `packer build`.
- `packer build` performs the actual image creation and may take several minutes. Monitor output for provisioning errors.
- If building for Azure, ensure the identity used (interactive `az login` or service principal) has sufficient permissions to create resources in the target subscription and resource group.

Troubleshooting
- If `packer init` fails, check network access and that the Packer version supports HCL templates.
- If `packer validate` reports missing variables, open `values.pkrvars.hcl` and ensure required variables are present or pass them via `-var` flags.
- For Azure authentication issues, verify `az account show` and that required environment variables (if using a SP) are set.

License
See the repository `LICENSE` file for license details.
