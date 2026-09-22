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
| Machine pool | **Both.** Instance types are filtered by quota (not only node count). **CCS:** a size appears only if **cluster quota** is left **and** **node quota** for that size covers the minimum workers (2 single-zone / 3 multi-zone). **Red Hat cloud account:** a size appears if **cluster quota for that size** is left (node quota is not used to list types). **On-Demand:** all sizes. Node count max (autoscale **off**) uses **node quota** for the selected size. Autoscale **on** is a version cap, not node quota. |

**On-Demand exception**: CCS stays enabled even if marketplace CCS quota is zero.

### ROSA

Control plane → Accounts and roles → Details → Machine pool

| Step | What quota can change |
| --- | --- |
| Control plane | Hosted tile disabled (enable HCP in AWS — not Contact sales). Classic always selectable here |
| Accounts and roles | Billing account **list** (linked AWS accounts and contracts), not how many clusters remain |
| Details | Classic Single / Multi-zone (cluster quota per AZ, not node quota). Hosted has no AZ radios |
| Machine pool | Instance types and node count (same idea as OSD CCS) |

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
Dropdown shows **only linked** accounts. Warning when you pick a non-contracted account while another has a contract; warning clears on the contracted account; **no contracts anywhere → no warning**. Confirm for the ticket whether the warning **blocks submit** (create vs edit billing can differ). Staging often has no real contracts — mock only that API, then remove it.

**Autoscale on**  
Max nodes follow OpenShift version (Classic 180 / 249, hosted 90 / 500), not leftover compute quota. Leave autoscale **off** to test org node limits.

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
