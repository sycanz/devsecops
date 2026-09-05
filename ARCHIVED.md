# Archived

This repo has been superseded by the homelab ecosystem platform. Its
reusable parts (Kyverno policies, ArgoCD App-of-Apps pattern, CI pipeline
shape, the Employee API app itself) have been harvested into:

- [`homelab-infra`](../homelab-infra) — cluster provisioning (OCI Terraform + Ansible)
- [`homelab-gitops`](../homelab-gitops) — ArgoCD App-of-Apps, Kyverno policies, monitoring
- [`ci-templates`](../ci-templates) — reusable GitHub Actions workflows
- [`employee-api`](../employee-api) — the app, AWS-specific bits stripped
- [`backstage-app`](../backstage-app) — developer portal (Session 3)

See `ECOSYSTEM-PLAN.md` in the projects root for the full plan. This repo
is kept for history — the AWS/EKS-specific Terraform, SSM tunnel scripts,
and `eks-toggle.sh` have no equivalent in the new topology and were not
carried forward.
