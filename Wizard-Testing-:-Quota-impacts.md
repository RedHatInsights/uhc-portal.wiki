# Quota impacts on wizard testing

What OSD and ROSA **create-cluster wizards** do when the organization is short of quota. Use this when designing tests, picking accounts, or checking a failure is expected.

Quota is **per combination**, not a single org-wide number. The same customer can have cluster quota and no node quota, AWS and not GCP, Annual and not trial, single-zone and not multi-zone.

**What “no quota” looks like**

| Where | What the tester sees |
| --- | --- |
| Most disabled options | Tooltip: *You do not have enough quota for this option. Contact sales to purchase additional quota.* |
| Customer cloud subscription | *No available quota for Customer cloud subscription in your organization.* |
| Red Hat cloud account | *No available quota for Red Hat cloud account in your organization.* |
| No compute instance types left | Error: *You do not have enough quota to create a cluster with the minimum required worker capacity.* plus Contact sales |
| ROSA hosted control plane | Tile greyed out. Info to **enable ROSA hosted control plane in the AWS console** — it does **not** say “quota” |

Steps with **no quota effect**: Networking, CIDR, cluster proxy, cluster roles, cluster updates, Review (review only repeats earlier choices).

---

## Create cluster page

| Button / row | If the org has no matching quota |
| --- | --- |
| OSD **Create cluster** | Still shown. On-Demand (Google Cloud Marketplace) does not need pre-purchased quota, so this is never hidden |
| OSD **Create trial cluster** | **Entire trial row hidden** unless the org has OSD trial cluster quota |
| ROSA **Create cluster** | Still shown. AWS service quota (`rosa verify quota` on Get Started) is separate from OCM subscription quota |
| View annual subscriptions quota | Always shown |

**Test:** an org with zero Annual OSD quota can still open the OSD wizard. Do not fail the test if Create cluster is visible.

---

## OSD wizard


### Billing model

| Option | Quota that matters | No quota | Default |
| --- | --- | --- | --- |
| Free trial (upgradeable) | OSD trial cluster | Option **not shown** | — |
| Annual: Fixed capacity | Annual OSD cluster | Option visible but **disabled** | If Annual is unavailable, **On-Demand** is selected |
| On-Demand (Google Cloud Marketplace) | None | Always enabled | Fallback when Annual is missing |
| Customer cloud subscription (CCS) | CCS cluster for the selected subscription | Disabled + CCS message | Preferred. If CCS is blocked and Red Hat account is available, Red Hat account is selected |
| Red Hat cloud account | Red Hat–infra cluster for the selected subscription | Disabled + Red Hat account message | Only when CCS has no quota |

**On-Demand exception:** CCS stays **enabled** even if marketplace CCS quota is zero.

**Opened from Google Cloud Console:** only On-Demand and CCS. Trial, Annual, Red Hat cloud account, and AWS are not offered.

Changing CCS vs Red Hat account resets compute node defaults (see [Default node counts](#default-node-counts)).

**What to test**

- Trial visible only with trial quota; absent otherwise.
- No Annual → On-Demand selected; Annual radio disabled.
- CCS-only Annual → CCS selected, Red Hat account disabled.
- Red Hat–infra-only Annual → Red Hat account selected, CCS disabled.
- Google Cloud Console path shows only On-Demand + CCS.

### Cloud provider

Depends on **subscription + infrastructure** chosen on the previous step.

| Control | No matching cloud quota |
| --- | --- |
| Google Cloud tile | Disabled + standard no-quota tooltip |
| AWS tile | Disabled + tooltip |
| **Next** with GCP selected and no GCP quota | Next **disabled** |

**On-Demand (GCP Marketplace):** GCP is always selectable, AWS tile is **hidden**, Next is not blocked for quota.

**What to test**

- Annual CCS with only AWS cluster quota: AWS enabled, GCP disabled (or the reverse).
- On-Demand: AWS must not appear; Next works on GCP with no pre-purchased GCP quota.

### Details

| Control | Shown when | No quota |
| --- | --- | --- |
| Single zone | Always (except On-Demand treats both as available) | Disabled + tooltip |
| Multi-zone | Always | Disabled + tooltip. If **only** multi-zone has quota, multi-zone is **auto-selected** |
| Persistent storage | **Red Hat cloud account only** | Options drop to what remaining storage covers. **100 GiB** is included with the cluster. Dropdown disabled if only that base option is left |
| Load balancers | **Red Hat cloud account only** | Options drop to what remaining LB quota covers. Disabled if nothing extra can be chosen |

CCS does **not** show storage or load balancer.

**Testing note:** storage and load balancer lists do **not** change when you switch single vs multi-zone. Do not write a test that expects different dropdown values by AZ from quota.

**What to test**

- Single-zone quota only → multi-zone disabled (and the reverse).
- Multi-zone only → multi-zone selected automatically.
- CCS: storage and LB fields absent.
- Red Hat account, extra storage/LB exhausted: dropdown disabled, 100 GiB still listed for storage.
- On-Demand: both AZ options stay enabled.

### Machine pool

See [Machine pool (OSD and ROSA)](#machine-pool-osd-and-rosa). On-Demand lists **all** instance types and does **not** cap node count by quota.

---

## ROSA wizard

ROSA is always customer cloud on **AWS**. Hosted uses on-demand (Marketplace) billing. Classic uses Annual/standard billing.

### Control plane

| Tile | Quota that matters | No quota |
| --- | --- | --- |
| ROSA hosted architecture (HCP) | ROSA hosted / Marketplace cluster | Tile disabled. Enable-in-AWS-console message. Wizard stays on **Classic** |
| ROSA standalone (Classic) | Not gated here | Always selectable |

**What to test**

- Org without HCP/Marketplace cluster quota: hosted tile disabled, Classic selected, message is about AWS enablement (not “contact sales”).
- Org with that quota: hosted tile enabled (it is the default).

### Accounts and roles — AWS billing account

This is **which AWS account can be billed**, not “how many clusters remain”.

| Setup | What the tester sees |
| --- | --- |
| Billing accounts on the org | Dropdown populated; a single account (or the contracted one) may auto-select |
| No billing accounts | Empty dropdown; **Connect ROSA to a new AWS billing account** |
| Account with no billing contract | Warning + confirmation (when that feature is on). This is **not** a hard quota block |

Get Started **Verify your quotas on AWS console** / `rosa verify quota` is **AWS service quota** (vCPU, EIPs, and similar). It does not drive these OCM radios and tiles.

**What to test**

- Accounts present → selectable / auto-selected.
- None present → empty + Connect ROSA.
- Contract warning does not by itself block Next.

### Details — availability

**Hosted:** no Single/Multi radios. Banner: *The hosted control plane uses multiple availability zones.*

**Classic:**

| Control | Quota that matters | No quota |
| --- | --- | --- |
| Single zone / Multi-zone | ROSA Classic **cluster** quota for that AZ type | Radio disabled + standard no-quota tooltip |

**Testing note:** Classic AZ only looks at **cluster** quota. You can select Multi-zone with cluster quota even if **node** quota cannot cover 3 workers. The machine-pool step then shows no instance types / the capacity error. Test AZ and node shortage as **two steps**, not one.

**What to test**

- Hosted: AZ radios absent.
- Classic, no cluster quota for an AZ type: that radio disabled.
- Classic, cluster quota yes / node quota no: AZ still enabled; machine pool fails.

### Machine pool

Same rules as OSD CCS (ROSA is always CCS). Hosted node count is **per machine pool** and is multiplied by the number of pools/subnets.

---

## Machine pool (OSD and ROSA)

### Compute node instance type

A size appears only if the org has enough quota **for that size**.

| Cluster | What “enough” means |
| --- | --- |
| CCS (OSD customer cloud or ROSA) | At least **one cluster** left **and** enough **node** quota for the minimum workers: **2** (single zone) or **3** (multi-zone) |
| OSD Red Hat cloud account | At least **one cluster SKU** left for that instance size (workers are part of the cluster offering) |
| OSD On-Demand (GCP Marketplace) | All sizes listed; quota is not used to filter |

If the user changes cloud, CCS vs Red Hat account, or AZ, a previously selected size that is no longer allowed is **cleared**.

If **no** size remains: the instance-type control is replaced by the worker-capacity error.

**What to test**

- CCS with cluster quota but node quota below the minimum → error, no usable sizes, node count disabled.
- Red Hat account with quota for only some sizes (for example general purpose but not high memory) → only those sizes in the list.
- On-Demand → full list even with no node quota.
- Change AZ or infrastructure → invalid size cleared.

### Compute node count (autoscale **off**)

Max count follows **remaining node quota** for the selected size, then the **version cap** (whichever is smaller).

If there is no size or no usable max, the field is **disabled** with the standard no-quota tooltip.

**On-Demand:** no quota cap on count.

### Autoscale **on**

Min/max node fields follow **OpenShift version limits**, not remaining node quota.

| Cluster | Cap | Higher cap when |
| --- | --- | --- |
| OSD / ROSA Classic | 180 | 249 from **4.14.14** |
| ROSA hosted | 90 | 500 from **4.14.28**, **4.15.15**, or **4.16+** |

Autoscale is offered on all ROSA clusters. On OSD it appears for Marketplace / On-Demand billing, or when the org (or cluster) has the autoscale capability.

**What to test**

- To assert node-quota caps, **leave autoscale off**.
- With autoscale on, raising max above remaining node quota is **not** blocked by this wizard (version cap still applies).
- Version below the thresholds still hits 180 / 90.

---

## Default node counts

Reset when the user changes CCS vs Red Hat account or single vs multi-zone.

| Infrastructure | Single zone | Multi-zone |
| --- | --- | --- |
| CCS / ROSA | 2 workers | 1 per zone (3 total) |
| Red Hat cloud account | 4 workers | 3 per zone (9 total) |

Those are also the **minimums** for the default pool (hosted autoscale minimum can be 0).

---

## On-Demand (GCP Marketplace) — what is *not* gated

| Step | Behavior |
| --- | --- |
| Create cluster | OSD Create always visible |
| Billing model | On-Demand always listed; CCS always enabled |
| Cloud provider | GCP always on; AWS hidden; Next not blocked |
| Details | Both AZ options enabled |
| Machine pool | All instance types; node count not capped by quota |

---
