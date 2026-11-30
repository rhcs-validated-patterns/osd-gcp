# Lab cluster profile (`virt`)

OSD-on-GCP profile for **nested-GCE / BGP lab** work: default **`n2-standard-4`** workers plus a **`np-nested-lab`** pool (**2** × **`n2-standard-8`**, label `workload=nested-lab`).

**Full two-repo E2E** (clone layout, virt stack apply, verify, destroy): **[Virt stack E2E](virt-stack-e2e.md)**.

This page covers **only** the installer profile. OpenShift Virtualization, Hyperdisk, and BGP live in **[validated-pattern-openshift-virt](https://github.com/rh-mobb/validated-pattern-openshift-virt)** (`clusters/osd-gcp-virt`).

## Layout

| Path | Purpose |
|------|---------|
| [`clusters/virt/terraform.tfvars`](../../clusters/virt/terraform.tfvars) | `cluster_name = virt`, pool `np-nested-lab` |
| [`clusters/virt/AGENTS.md`](../../clusters/virt/AGENTS.md) | Agent done-when gates |
| [`scripts/enable-nested-virt.sh`](../../scripts/enable-nested-virt.sh) | Lab GCE nested virt (instance restart) |

## Deploy (installer only)

Same flow as [OSD GCP deploy](osd-gcp-deploy.md), with `virt` instead of `public`:

```bash
export OSDGOOGLE_TOKEN="$(ocm token)"
make setup
make cluster.virt.plan
make cluster.virt.apply
make cluster.virt.login
make cluster.virt.bootstrap
make cluster.virt.platform
```

Then continue with **[Virt stack E2E](virt-stack-e2e.md#phase-2-virt-stack)**.

Enable nested virtualization on the lab pool (optional, **unsupported** on OSD):

```bash
CLUSTER=virt ./scripts/enable-nested-virt.sh --label workload=nested-lab
```

## Teardown

See [Virt stack E2E — Teardown](virt-stack-e2e.md#teardown-reverse-order). Destroy the **virt stack** before `make cluster.virt.destroy`.

## Related

- [Machine pools](machine-pools.md)
- [Architecture](../architecture.md#virt-stack-sibling)