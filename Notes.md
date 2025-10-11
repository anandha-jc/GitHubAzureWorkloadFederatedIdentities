
You want to:

* Use **Terraform Cloud** for remote state storage (and possibly policy checks)
* Use **local execution mode** → Terraform runs *on the GitHub runner*
* Authenticate to **Azure** using **OIDC (Federated Identity)** (no secrets)
* Provision Azure resources with **Terraform AzureRM provider**

---

## 🧩 1. Prerequisites

Before this workflow works, you must:

### ✅ In Azure

* Create an **App Registration** (Service Principal) for GitHub Actions.
* Configure **Federated Credentials** in Azure AD (Microsoft Entra) for your GitHub repo:

  * Issuer: `https://token.actions.githubusercontent.com`
  * Subject: `repo:<org>/<repo>:ref:refs/heads/main`
  * Audience: `api://AzureADTokenExchange`
* Assign appropriate **role** (e.g., Contributor) to that SPN on your subscription or resource group.

You’ll end up with:

* `ARM_TENANT_ID`
* `ARM_SUBSCRIPTION_ID`
* `ARM_CLIENT_ID`

Those will go into your GitHub repository’s **secrets**.

---

## 🧩 2. GitHub Secrets to configure

| Secret Name           | Description                                           |
| --------------------- | ----------------------------------------------------- |
| `ARM_TENANT_ID`       | Tenant (Directory) ID                                 |
| `ARM_SUBSCRIPTION_ID` | Azure Subscription ID                                 |
| `ARM_CLIENT_ID`       | Client ID of the federated identity app               |
| `TF_API_TOKEN`        | Terraform Cloud API Token (for remote backend access) |

---

## 🧱 3. Example GitHub Actions Workflow

Create a file `.github/workflows/terraform-azure.yml`:

```yaml
name: Terraform Azure Provision (Local Execution)

on:
  push:
    branches:
      - main
  pull_request:

permissions:
  id-token: write   # Required for OIDC federation
  contents: read

jobs:
  terraform:
    name: Terraform Apply (Local Execution)
    runs-on: ubuntu-latest

    env:
      # Terraform Cloud variables
      TF_CLOUD_ORGANIZATION: your-tfc-org-name
      TF_WORKSPACE: your-tfc-workspace-name
      TF_API_TOKEN: ${{ secrets.TF_API_TOKEN }}

      # Azure federated identity environment variables
      ARM_USE_OIDC: true
      ARM_CLIENT_ID: ${{ secrets.ARM_CLIENT_ID }}
      ARM_TENANT_ID: ${{ secrets.ARM_TENANT_ID }}
      ARM_SUBSCRIPTION_ID: ${{ secrets.ARM_SUBSCRIPTION_ID }}

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Setup Terraform
        uses: hashicorp/setup-terraform@v3
        with:
          terraform_version: 1.7.3

      - name: Terraform Init (Terraform Cloud Remote Backend)
        run: terraform init -input=false

      - name: Terraform Plan
        run: terraform plan -input=false -out=tfplan

      - name: Terraform Apply
        if: github.ref == 'refs/heads/main'
        run: terraform apply -input=false -auto-approve tfplan
```

---

## 🧩 4. Terraform configuration example

Inside your repo, your Terraform code should have a backend pointing to Terraform Cloud, but **execution mode set to local**:

```hcl
terraform {
  cloud {
    organization = "your-tfc-org-name"

    workspaces {
      name = "your-tfc-workspace-name"
    }
  }

  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.107"
    }
  }
}

provider "azurerm" {
  features {}
}
```

👉 This uses Terraform Cloud for **state storage**, but since your GitHub Action is running Terraform itself, it’s **local execution mode** (as opposed to Terraform Cloud “remote execution mode”).

---

## ⚙️ 5. What happens during the run

1. GitHub Action runner requests an **OIDC token** from GitHub’s identity provider.
2. Azure AD validates it and issues an **access token** for the service principal.
3. Terraform (using the AzureRM provider) uses that token to authenticate to Azure — **no secrets needed**.
4. Terraform runs **locally** on the GitHub runner but **stores state remotely** in Terraform Cloud.
5. Resources are provisioned in Azure.

---

## ✅ 6. Key Notes

* The magic for OIDC authentication is this line:

  ```yaml
  permissions:
    id-token: write
  ```

  and this environment variable:

  ```yaml
  ARM_USE_OIDC: true
  ```
* Terraform Cloud execution mode must be set to **local** in your workspace:

  * Go to **Terraform Cloud → Your Workspace → Settings → General**
  * Under **Execution Mode**, choose **Local**.
* `TF_API_TOKEN` must be a **User or Team API token** that has access to that workspace.

---

## 🧠 7. TL;DR Summary

| Step           | Where             | Purpose                                           |
| -------------- | ----------------- | ------------------------------------------------- |
| Configure OIDC | Azure AD + GitHub | Enable passwordless federation                    |
| Save Secrets   | GitHub repo       | Tenant, Sub, Client ID, TFC token                 |
| Define Backend | Terraform code    | Remote state in Terraform Cloud                   |
| Run Workflow   | GitHub Actions    | Local Terraform execution authenticating via OIDC |

---

Would you like me to show the same workflow but **with remote execution (Terraform runs in Terraform Cloud)** — just to compare what changes (it’s only 2–3 lines difference)?
