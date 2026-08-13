# Terraform project

Terraform is an open-source Infrastructure as Code (IaC) tool. A Terraform project is a collection of configuration files that define and manage cloud or infrastructure resources using code.

Terraform can create and manage resources such as:

- AWS, Azure, or Google Cloud servers and databases
- Kubernetes clusters
- Networks and security settings
- Storage and DNS records

Terraform configuration files usually use the `.tf` extension and describe the desired infrastructure state. Terraform compares that desired state with the infrastructure that already exists and creates or updates resources to match it.

## Typical workflow

```bash
terraform init
terraform plan
terraform apply
```

- `terraform init` initializes the project and downloads required providers.
- `terraform plan` previews the changes Terraform intends to make.
- `terraform apply` applies those changes.

Terraform projects commonly include reusable modules, variable definitions, output values, provider configuration, and a state file that tracks managed resources.

## User interface

Terraform itself is primarily command-line based; it does not provide a built-in drag-and-drop infrastructure designer.

HashiCorp provides a web interface through **HCP Terraform** (formerly Terraform Cloud). It can be used to:

- View workspaces and infrastructure
- Review Terraform plans and apply changes
- Store state files and sensitive variables
- Connect workspaces to GitHub, GitLab, or Bitbucket
- Manage team permissions, approvals, and collaboration

You still normally write the `.tf` configuration files yourself. The web UI is mainly used to run, monitor, and manage Terraform projects.
