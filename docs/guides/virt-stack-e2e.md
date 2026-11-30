# Virt stack E2E (OSD GCP + OpenShift Virtualization)

End-to-end lab path: this repo provisions **OpenShift Dedicated on GCP** with a **`np-nested-lab`** worker pool; the sibling **[validated-pattern-openshift-virt](https://github.com/rh-mobb/validated-pattern-openshift-virt)** attaches **Hyperdisk**, **CNV**, and optional **BGP / CUDN** (NCC hub, Cloud Router, `bgp-cloud-connector`).

Profile-only notes (pool sizing, nested virt helper): [Virt example cluster](virt-cluster.md). Agent done-when: [`clusters/virt/AGENTS.md`](../../clusters/virt/AGENTS.md) and the virt repo [`clusters/osd-gcp-virt/AGENTS.md`](https://github.com/rh-mobb/validated-pattern-openshift-virt/blob/main/clusters/osd-gcp-virt/AGENTS.md).

## Two checkouts (required layout)

The virt profile **`platform_json`** path in the sibling repo is written for **sibling directories** (same parent folder). Both checkouts must stay peers — **do not** only clone the virt repo under this repo’s gitignored `references/` unless you edit `platform_json` (see [Alternate layout](#alternate-layout-under-references) below).

**Canonical layout** (matches committed `clusters/osd-gcp-virt/terraform.tfvars`):

```text
$WORK/
├── validated-pattern-osd-gcp/          # this installer (you are here)
└── validated-pattern-openshift-virt/   # virt stack (Hyperdisk + CNV + BGP)
```

```bash
export WORK="${WORK:-$HOME/work}"    # any parent path you prefer
mkdir -p "$WORK"
cd "$WORK"

git clone https://github.com/rhcs-validated-patterns/osd-gcp.git validated-pattern-osd-gcp
git clone https://github.com/rh-mobb/validated-pattern-openshift-virt.git

export OSD_GCP_ROOT="$WORK/validated-pattern-osd-gcp"
export VIRT_ROOT="$WORK/validated-pattern-openshift-virt"
```

From the virt repo’s `terraform/` directory, the default `platform_json` resolves as:

```text
../../validated-pattern-osd-gcp/clusters/virt/platform.json
```

That is: up to `$WORK`, then into the installer’s `clusters/virt/platform.json` (created by `make cluster.virt.platform`).

| Variable | Meaning |
|----------|---------|
| `OSD_GCP_ROOT` | Absolute path to **this** installer checkout |
| `OSD_GCP_PROFILE` | `virt` (kubeconfig: `$OSD_GCP_ROOT/.kube/config-virt`) |
| `VIRT_ROOT` | Absolute path to **validated-pattern-openshift-virt** |
| Virt Make profile | `osd-gcp-virt` (`make cluster.osd-gcp-virt.*`) |

```mermaid
flowchart LR
  subgraph workdir["$WORK (parent directory)"]
    I["validated-pattern-osd-gcp<br/>WIF + VPC + OSD + GitOps"]
    V["validated-pattern-openshift-virt<br/>Hyperdisk + CNV + BGP"]
  end
  I -->|platform.json| V
  V -->|OSD_GCP_ROOT / kubeconfig| I
```

## Prerequisites

Same as [OSD GCP deploy](osd-gcp-deploy.md) and [Account](prerequisites/account.md):

- GCP project (billing on), `gcloud` ADC, project aligned with tfvars
- OCM and GCP authentication per [OSD GCP deploy](osd-gcp-deploy.md#1-authenticate)
- OperatorHub credentials file in tfvars when required — same as [deploy guide §2](osd-gcp-deploy.md#2-plan-and-apply)
- Long applies: tmux or `make cluster.virt.longrun.apply` ([README](../../README.md#development))

Edit **`$OSD_GCP_ROOT/clusters/virt/terraform.tfvars`**: set `gcp_project_id` (not `replace-me`) and region.

## Phase 1 — Installer (this repo)

Run from **`$OSD_GCP_ROOT`**:

```bash
cd "$OSD_GCP_ROOT"
# OCM + gcloud: see osd-gcp-deploy.md §0–1
unset TF_VAR_*                          # avoid stray vars; tfvars wins on apply

make setup
make cluster.virt.plan
make cluster.virt.apply          # 45–90+ min; prefer longrun/tmux
make cluster.virt.login
make cluster.virt.bootstrap
make cluster.virt.platform
```

**After apply**, confirm the lab pool and enable nested KVM on GCE workers (unsupported lab step; instances **restart**):

```bash
export KUBECONFIG="$OSD_GCP_ROOT/.kube/config-virt"
oc get machineset -n openshift-machine-api | rg nested-lab
oc get nodes -l workload=nested-lab
CLUSTER=virt ./scripts/enable-nested-virt.sh --label workload=nested-lab
# Optional: --dry-run first
```

**Installer done when**

- OCM cluster **Ready**; `np-nested-lab` machines joined; nested-lab nodes **Ready**
- `clusters/virt/platform.json` exists and `jq -e '.installer == "osd-gcp"' clusters/virt/platform.json`
- `jq '.machine_pools["np-nested-lab"]' clusters/virt/platform.json` shows `n2-standard-8` and `workload=nested-lab`

<a id="phase-2-virt-stack"></a>

## Phase 2 — Virt stack (sibling repo)

Run from **`$VIRT_ROOT`**. Kubeconfig is the **installer’s** (set automatically when `OSD_GCP_ROOT` is set on `make cluster.osd-gcp-virt.*`).

```bash
cd "$VIRT_ROOT"
export OSD_GCP_ROOT OSD_GCP_PROFILE=virt
unset TF_VAR_*

# Optional: confirm platform_json path (relative to virt/terraform/)
grep platform_json clusters/osd-gcp-virt/terraform.tfvars

OSD_GCP_ROOT="$OSD_GCP_ROOT" OSD_GCP_PROFILE=virt make cluster.osd-gcp-virt.plan
OSD_GCP_ROOT="$OSD_GCP_ROOT" OSD_GCP_PROFILE=virt make cluster.osd-gcp-virt.apply
GITOPS_SYNC_LOCAL=1 OSD_GCP_ROOT="$OSD_GCP_ROOT" make cluster.osd-gcp-virt.bootstrap
```

`cluster.osd-gcp-virt.apply` refreshes platform metadata via the installer (`make cluster.virt.platform` when `OSD_GCP_ROOT` is set). Use **`GITOPS_SYNC_LOCAL=1`** on bootstrap so Hyperdisk storage classes and the `virt-stack` Argo CD Application are applied from your checkout (not only a remote Git tag).

**Virt stack done when**

- GCP Hyperdisk **storage pool** and NCC/Cloud Router resources exist (Terraform state in virt repo)
- `StorageClass` **`sp-balanced-storage`**; CNV **`HyperConverged`** **Available**
- Optional BGP: `BGPCloudConfiguration` **cluster** **Ready** (see virt repo AGENTS)

### `virt-operator` Pending on OSD

If CNV’s `virt-operator` stays Pending (nodeSelector `worker` vs control-plane affinity on OSD):

```bash
oc patch deployment virt-operator -n openshift-cnv --type=json \
  -p='[{"op":"remove","path":"/spec/template/spec/nodeSelector"}]'
```

## Verification (smoke)

```bash
export KUBECONFIG="$OSD_GCP_ROOT/.kube/config-virt"

oc get hyperconverged -n openshift-cnv
oc get storageclass sp-balanced-storage
oc get bgpcloudconfiguration cluster 2>/dev/null || true
oc get bgprouting -A 2>/dev/null || true
```

Nested-lab BGP speakers should run on nodes with `workload=nested-lab`. CUDN samples live in the virt repo under `gitops/samples/cudn/` (not applied by default).

<a id="teardown-reverse-order"></a>

## Teardown (reverse order)

**Virt stack first**, then the OSD cluster:

```bash
export OSD_GCP_ROOT OSD_GCP_PROFILE=virt

cd "$VIRT_ROOT"
OSD_GCP_ROOT="$OSD_GCP_ROOT" OSD_GCP_PROFILE=virt make cluster.osd-gcp-virt.destroy

cd "$OSD_GCP_ROOT"
DESTROY_CONFIRM=yes make cluster.virt.destroy
# Or: make cluster.virt.longrun.destroy
```

If Hyperdisk pool destroy fails with disks still in use, re-run virt destroy after cleanup drains CNV PVCs (see virt repo AGENTS). Reusing the same `cluster_name` in one GCP project may require [`make cluster.virt.wif-undelete-roles`](wif-iam-after-destroy.md).

## Alternate layout under `references/`

Agents often keep optional checkouts under **`$OSD_GCP_ROOT/references/`** (gitignored). That layout **does not** match the default `platform_json` in the virt repo.

Example clone:

```bash
cd "$OSD_GCP_ROOT"
git clone https://github.com/rh-mobb/validated-pattern-openshift-virt.git references/validated-pattern-openshift-virt
export VIRT_ROOT="$OSD_GCP_ROOT/references/validated-pattern-openshift-virt"
```

From `references/validated-pattern-openshift-virt/terraform/`, the installer’s platform file is:

```hcl
platform_json = "../../../clusters/virt/platform.json"
```

Edit **`clusters/osd-gcp-virt/terraform.tfvars`** in the virt checkout accordingly. **`OSD_GCP_ROOT`** should still point at the installer root (not `references/`).

## Related

- [Virt example cluster](virt-cluster.md) — profile tfvars and nested virt script
- [Architecture](../architecture.md#virt-stack-sibling) — what each repo owns
- [Machine pools](machine-pools.md) — `np-nested-lab` shape
- BGP/CUDN reference material (optional, not a deploy dependency): local `references/osd-gcp-cudn-routing/` when present