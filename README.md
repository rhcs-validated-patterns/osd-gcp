# OSD on GCP reference deployment

Terraform and scripts for **OpenShift Dedicated (OSD) on Google Cloud** with Workload Identity Federation (WIF), a module-managed BYO VPC, **osdgoogle** machine pools (no Helm MachineSets), GitOps bootstrap, and a `platform.json` contract for future downstream automation.

Provisioning uses modules from [terraform-provider-osd-google](https://github.com/rh-mobb/terraform-provider-osd-google) (`v0.1.5`). This is **not** ARO, ROSA, or the Azure virt stack.

## Quick path

```bash
export OSDGOOGLE_TOKEN="$(ocm token)"   # or console.redhat.com/openshift/token
make setup
# Edit clusters/public/terraform.tfvars (gcp_project_id, region, version)
make cluster.public.plan
make cluster.public.apply
make cluster.public.login
make cluster.public.bootstrap
make cluster.public.platform
```

Operator guide: [OSD GCP deploy](docs/guides/osd-gcp-deploy.md). **Virt + CNV E2E (two checkouts):** [Virt stack E2E](docs/guides/virt-stack-e2e.md). Profile notes: [Virt example cluster](docs/guides/virt-cluster.md) (`make cluster.virt.*`). Agents: [`AGENTS.md`](AGENTS.md), [`clusters/public/AGENTS.md`](clusters/public/AGENTS.md), [`clusters/virt/AGENTS.md`](clusters/virt/AGENTS.md).

OpenShift Virtualization/GCP storage lives in sibling **[validated-pattern-openshift-virt](https://github.com/rh-mobb/validated-pattern-openshift-virt)** — clone it **next to** this repo (see E2E guide).

## Development

```bash
make fmt lint test
make docs-build
```

Published docs: [rhcs-validated-patterns.github.io/osd-gcp/](https://rhcs-validated-patterns.github.io/osd-gcp/) (built on push to `main` by [`.github/workflows/docs.yml`](.github/workflows/docs.yml)). **Org admins:** enable **Settings → Pages → Build and deployment: GitHub Actions** once per repo, then re-run the workflow if the first deploy failed with `deploy-pages` HTTP 404.

## Prior art [validated-pattern-aro-classic](https://github.com/rh-mobb/validated-pattern-aro-classic) (Make + docs shape), [terraform-provider-osd-google](https://github.com/rh-mobb/terraform-provider-osd-google) (WIF, VPC, cluster, machine pools).
