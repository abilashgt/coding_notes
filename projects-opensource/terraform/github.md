# Connect Terraform to GitHub

There are two common ways to connect Terraform with GitHub.

## Option 1: HCP Terraform UI

HCP Terraform can connect a workspace to a GitHub repository and automatically run plans when changes are pushed.

1. Push the Terraform files (`.tf`) to a GitHub repository.
2. Sign in to [HCP Terraform](https://app.terraform.io).
3. Create a workspace and choose **Version control workflow**.
4. Select **GitHub.com**.
5. Authorize or install the HCP Terraform GitHub App.
6. Select the GitHub account or organization, repository, and branch.
7. Set the Terraform working directory if the configuration is in a subdirectory.
8. Configure required variables, including cloud provider credentials.
9. Run the first Terraform plan.

After the initial run, commits to the selected branch can automatically trigger Terraform plans. Pull requests can also receive speculative plans for review.

See the [official GitHub App setup guide](https://developer.hashicorp.com/terraform/cloud-docs/vcs/github-app).

## Option 2: GitHub Actions

GitHub Actions can run Terraform commands from a workflow file such as `.github/workflows/terraform.yml`:

```bash
terraform init
terraform plan
terraform apply
```

This approach is useful when Terraform is part of a larger CI/CD pipeline. Authentication tokens and cloud credentials should be stored as GitHub Actions secrets, not directly in the repository.

## Basic Git workflow

```bash
git add .
git commit -m "Add Terraform configuration"
git push origin main
```

## Security notes

- Do not commit cloud passwords, API keys, or other secrets.
- Do not commit Terraform state files such as `terraform.tfstate` when they contain sensitive data.
- Use HCP Terraform variables, GitHub Actions secrets, or a dedicated secrets manager for credentials.

For beginners, HCP Terraform's built-in GitHub connection is usually the simplest option.
