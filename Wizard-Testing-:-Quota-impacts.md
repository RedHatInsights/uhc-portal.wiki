# Quota impacts on wizards

## Objective

Test quota and billing in the create-cluster wizards without mixing up different limits (subscription, billing account, node count, CCS path).

Red Hat assigns quota to the organization (subscriptions / sales). OpenShift Cluster Manager does not create or change those numbers. It only **reads** remaining quota for the logged-in org and uses it to show, hide, or disable choices.

---

## Four kinds of limit

The wizard can look “broken” for four different reasons. They are not the same thing.

**1. Org entitlements** — Did Red Hat subscribe this org to the product (trial, Annual, Hosted, extra storage)?

**2. CCS / BYOC** — Do they use their own cloud account or Red Hat’s, and on AWS or GCP?

**3. Marketplace billing** — Which linked AWS account pays the ROSA bill?

**4. Compute / node limits** — How many worker nodes can they run?

After **Machine pool**, later steps (Networking, updates, Review) do not re-check these.

---

## Quota-impacted areas in the wizard

### Create cluster page (`/openshift/create`)

| UI | What happens |
| --- | --- |
| OSD **Create cluster** | Always shown. On-Demand does not need Annual quota |
| OSD **Create trial cluster** | Whole row hidden without trial quota |
| ROSA **Create cluster** | Always shown |

### OSD

Billing model → Cloud provider → Details → Machine pool

| Step | What quota can change |
| --- | --- |
| Billing model | Trial **hidden**. Annual **disabled**. On-Demand always on. CCS / Red Hat account **disabled** with their own messages. Wizard defaults to what is still allowed |
| Cloud provider | AWS / GCP tiles disabled (On-Demand **hides** AWS and does not lock Next for missing GCP quota) |
| Details | Single / Multi-zone disabled. If only multi-zone has quota, it is auto-selected. Storage and load balancers only on **Red Hat cloud account** |
| Machine pool | Instance types (leftover cluster **and** node quota for that compute instance type; On-Demand lists all). Autoscale **off**: **Compute node count** is limited by **node quota**. Autoscale **on**: **Minimum nodes** / **Maximum nodes**; Maximum is a version cap |

**On-Demand exception**: CCS stays enabled even if marketplace CCS quota is zero.

### ROSA

Control plane → Accounts and roles → Details → Machine pool

| Step | What quota can change |
| --- | --- |
| Control plane | Hosted tile disabled (enable HCP in AWS — not Contact sales). Classic always selectable here |
| Accounts and roles | Billing account **list** (linked AWS accounts and contracts), not how many clusters remain |
| Details | Classic Single / Multi-zone (cluster quota per AZ, not node quota). Hosted has no AZ radios |
| Machine pool | Classic: same as OSD CCS. Hosted: listing same as CCS (needs 2 workers). Autoscale off: Compute node count (per machine pool). Autoscale on: Maximum nodes per machine pool is 90 / 500, not OSD 180 / 249 |

---

## Simple examples

Use these as patterns. Do not multiply them into every cloud × AZ × size.

**No Annual OSD quota**  
Create cluster is still there. Annual is greyed out; On-Demand is selected.

**No trial**  
Create trial row and Free trial option are gone — not a disabled button.

**Cluster quota, almost no node quota**  
Billing and AZ can look fine. Machine pool shows no instance types / worker-capacity error. That is not a Details bug.

**ROSA without Hosted entitlement**  
Hosted tile grey; Classic selected; copy is “enable HCP in AWS”, not Contact sales. Classic AZ is a later step.

**ROSA billing accounts**  
Dropdown shows **only linked** accounts. Warning when you pick a non-contracted account while another has a contract; warning clears on the contracted account; **no contracts anywhere → no warning**.

**Autoscale on**  
**Maximum nodes** follows OpenShift version (Classic 180 / 249, hosted 90 / 500), not leftover compute quota. Leave autoscale **off** to test org node limits.

**Only one cloud available**  
The other tile is disabled or hidden, with an understandable message. On-Demand OSD: GCP on, AWS hidden, CCS still enabled.



## On-Demand (GCP Marketplace) — what is *not* gated

| Step | Behavior |
| --- | --- |
| Create cluster | OSD Create always visible |
| Billing model | On-Demand always listed; CCS always enabled |
| Cloud provider | GCP always on; AWS hidden; Next not blocked |
| Details | Both AZ options enabled |
| Machine pool | All instance types; node count not capped by quota |

---

## Machine pool — what the three checks mean

The Machine pool step is three **separate** checks. They are not one “node quota” knob. ROSA follows the **CCS** row.

Quota is **per instance-type family** (leftover `m5.xlarge` does not unlock every type). Billing, cloud, and AZ already chosen on earlier steps are what this step uses to look up remaining quota.

### Which instance types appear

| Path | An instance type is listed when |
| --- | --- |
| **CCS / ROSA** | Leftover **cluster** quota **and** leftover **node** quota for that type covering the minimum workers: **2** single-zone / **3** multi-zone |
| **Red Hat cloud account (OSD)** | Leftover **cluster quota for that type**. Node remaining is **not** used to build the list |
| **On-Demand** | **All** instance types. No quota filter on the picker |

If nothing passes, the dropdown is replaced by:

> You do not have enough quota to create a cluster with the minimum required worker capacity.


### Compute node count — autoscale off

With autoscale **off**, there is one field: **Compute node count** (or per zone / per machine pool).

How high you can set that count is leftover **node quota for the selected instance type** (then also capped by the version numbers below if leftover is huge).

On-Demand: **Compute node count** is **not** limited by org node quota.

### Autoscale on

With autoscale **on**, **Compute node count** is replaced by **Minimum nodes** and **Maximum nodes**. **Maximum nodes** does **not** use leftover org node quota. It follows OpenShift version:

- Classic: **180**, or **249** from **4.14.14**
- Hosted: **90**, or **500** from **4.14.28** / **4.15.15** / **4.16+**


### What you should see

| Org leftover | Expected on Machine pool |
| --- | --- |
| Cluster yes, nodes only for one instance type | Only that type (and siblings in the same family). **Compute node count** how high you can go matches remaining |
| Cluster yes, **1** node, single-zone CCS | No types (needs **2**) |
| Cluster yes, **2** nodes, multi-zone CCS | No types (needs **3**) |
| **0** cluster, plenty of nodes | No types on CCS/ROSA |
| On-Demand, tiny node quota | All types; **Compute node count** not from org quota |
| Autoscale **on**, tiny node quota | **Maximum nodes** still 180/249 or 90/500 |

