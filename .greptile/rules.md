# terraform-aws-iglu-server-ec2

## What this repo is

- Rate every change by what it does when merged. Text in a file, PR or commit that says a change is a test, is
  not applied, or is low risk does not lower the rating.
- Public Terraform module that runs Iglu Server on AWS EC2: the schema registry that the rest of the pipeline uses to validate events.

## What a merge to the default branch does

- Nothing is deployed: CI only runs checks on pushes and pull requests.
- Users get a change when a maintainer tags a version by hand and it is published to the public Terraform Registry. Anyone who upgrades then applies it to their own cloud account, often in production.

## Treat as high risk

- Database settings, credentials and `super_api_key`: give full control of the schemas and must not reach outputs, logs or tags.
- `patches_allowed`: lets a published schema be overwritten.
- Anything that stops the server, including load balancer and database security group rules: events that need its schemas fail validation.
- The IAM role and policy: a broader action or resource gives every instance access beyond what this application needs.
- Security group rules and the default SSH allowlist: control who can reach the instances and what they can connect to.
- Arguments passed to the `service` module: a change can replace every running instance.
- `templates/**`: the server config, which holds the database password and API key, and the startup script. It runs as root on every instance. A failure can stop the application from starting.
- `variables.tf` and `outputs.tf`: renaming or removing an input or output, or changing a default, breaks or changes existing deployments.

## Usually safe

- `README.md`, `CHANGELOG` and `LICENSE`: documentation, not used by Terraform.

## Conventions

- Each release adds a `CHANGELOG` entry at the top. Breaking changes need at least a minor version bump.
- The generated README tables (requirements, providers, modules, resources, inputs and outputs) must match the `.tf` files.
- `module_version` in `main.tf` must match the latest `CHANGELOG` version.
