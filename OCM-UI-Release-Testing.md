# OCM UI Release Testing

Release-testing procedure for OpenShift Cluster Manager UI. Use it when a new OpenShift Container Platform (OCP) release — a **major** or a **minor** — is approaching general availability and OCM UI must be validated against that release’s release candidate (RC).

The worked example below is **OCP 4.23**, a minor release. For a later major or minor, keep the same steps and replace the version numbers, the Polarion test run, and the recorded RC build.

## When to use

Run this procedure once per target release, whether that release is a major or a minor, against the **latest RC available when execution starts**.

Do not repeat the full cycle for every later RC of the same release. If a newer RC appears after the cycle has started, finish the cycle on the RC you recorded at the start, unless the workgroup asks for a delta run on the newer build.

## Scope

Release testing covers installation and the OCM UI feature set for every managed cluster type that the target release supports:

| Cluster type | Cloud | What to cover |
| --- | --- | --- |
| ROSA Hosted (HCP) | AWS | Install on the target RC, then Day 1 and Day 2 behavior in OCM UI |
| ROSA Classic | AWS | Install on the target RC, then Day 1 and Day 2 behavior in OCM UI |
| OSD | AWS | Install on the target RC, then Day 1 and Day 2 behavior in OCM UI |
| OSD | GCP | Install on the target RC, then Day 1 and Day 2 behavior in OCM UI |

Manual Polarion cases and Playwright specs use the **same selection criteria**:

- Same supported cluster types
- Same version rules (RC for install, previous supported version for upgrade)
- Same OCM UI features that depend on the target release

A feature that is in scope for the release is covered either by a Polarion case, a Playwright spec, or both. It is not left uncovered because the other track already ran.

## Version rules

Confirm the latest RC **immediately before** test execution. Check both of these on staging (`console.dev.redhat.com`):

- The cluster install wizard version list, under the **Candidate** group
- The OpenShift releases page: `https://console.dev.redhat.com/openshift/releases`

| Spec type | Cluster version to use |
| --- | --- |
| Manual install cases | Latest RC of the target release from the **candidate** channel. For 4.23, that is the newest `4.23` RC, for example `4.23.0-rc.2`. For a major such as 5.0, that is the newest `5.0` RC. |
| Manual upgrade cases | A cluster already on the previous supported version, then upgrade toward the target release. For a minor, that is the previous minor (a 4.23 cycle starts from **4.22**). For a major, that is the latest supported release of the previous major. |
| Playwright install and Day 1 / Day 2 specs | The same latest `<target>` RC used for the manual install cases |

Record the exact build in the results log before the first cluster is created. Example: `4.23.0-rc.2 (candidate)`.

Playwright selects that build through the `VERSION` environment variable. The value must match the wizard option label exactly. Candidate and other non-stable builds include the channel in parentheses:

```text
4.23.0-rc.2 (candidate)
```

The label is built as `<raw_id> (<channel_group>)` for every channel group other than stable. Copy it from the wizard rather than inventing a suffix.

## Preconditions

1. Read the target release’s scope and the OCM UI features that depend on it (new wizard fields, version gates, channel behavior, and cluster-type limits). A major and a minor are both in scope.
2. List the 4.23-dependent OCM UI behaviors and map each one to a Polarion case, a Playwright spec, or both.
3. Confirm the four cluster types in the scope table are still supported for this release. Drop a type only when the release no longer supports it, and record that decision.
4. Open the Polarion test run for this cycle and confirm the manual cases match the criteria above.
5. Local Playwright setup is in place: `playwright.env.json`, cloud credentials, and browsers. See the [Playwright README](https://github.com/RedHatInsights/uhc-portal/blob/main/playwright/README.md).

Current manual test run for the 4.23 cycle:

[OCP 4.23 OCM UI release test run (20261221-0925)](https://polarion.engineering.redhat.com/polarion/#/project/OSE/testrun?id=20261221-0925)

OCM UI Polarion cases live in the OSE project under the `hacinfraocm` component. Inactive cases are excluded:

[OCM Polarion test cases](https://polarion.engineering.redhat.com/polarion/#/project/OSE/workitems?query=casecomponent.KEY%3Ahacinfraocm%20AND%20NOT%20status%3Ainactive)

## Workflow

```mermaid
flowchart TD
  A["Preconditions<br/>Scope, features, cluster types, latest RC"] --> B["Step 1 — Manual Polarion"]
  B --> B1["Install specs on latest target RC"]
  B --> B2["Upgrade specs from previous supported version"]
  A --> C["Step 2 — Playwright on the same RC"]
  C --> C1["@smoke"]
  C1 --> C2["@day1"]
  C2 --> C3["@day2"]
  B1 --> D["Record results"]
  B2 --> D
  C3 --> D
  D --> E["Review failures with the team"]
  E --> F["Report product issues to the workgroup channel"]
```

## Step 1 — Manual install and upgrade

Execute the Polarion run linked above.

**Install cases.** Create ROSA Hosted, ROSA Classic, and OSD clusters on AWS and GCP, using the flavors called for by the cases (public and private, CCS and other supported account types). Install each one from OCM UI on the latest target RC and confirm the install completes and the key OCM UI flows in those cases behave correctly.

**Upgrade cases.** Use clusters that are already on the previous supported version. For this 4.23 cycle, that is **4.22**. For a major release, use the latest supported release of the previous major. Do not install those clusters on the target RC and then treat them as upgrade sources.

While executing:

- Re-check the candidate channel and write down the RC build before the first install.
- Use that same build for every install case in the cycle.
- Mark each Polarion case with the build you actually used.
- File product defects from the Polarion case. Do not close a failed case as an environment problem until the team has reviewed it.

## Step 2 — Playwright against the pre-GA RC

Run the existing Playwright specs. Do not write a separate release suite. Point creation specs at the same RC recorded in Step 1.

Setup and tag meanings:

- [Playwright README](https://github.com/RedHatInsights/uhc-portal/blob/main/playwright/README.md)
- [Playwright E2E test automation guidelines](https://github.com/RedHatInsights/uhc-portal/blob/main/docs/Playwright-e2e-test-automation-guidelines.md)

`@day2` specs use clusters created by `@day1`. Run the tiers in this order, and wait for each command to finish before starting the next:

1. `@smoke` — critical Day 0 and Day 1 paths
2. `@day1` — cluster creation and initial setup
3. `@day2` — post-creation management (machine pools, networking, identity providers, upgrades, and related flows)

Specs tagged both `@smoke` and `@day1` run in both of the first two passes. That overlap is expected.

From the repository root, against staging:

```bash
# Confirm which specs will run, and that ROSA Hosted, ROSA Classic, and OSD (AWS and GCP) are present
VERSION='4.23.0-rc.2 (candidate)' npm run playwright-headless -- --list --grep @smoke
VERSION='4.23.0-rc.2 (candidate)' npm run playwright-headless -- --list --grep @day1
VERSION='4.23.0-rc.2 (candidate)' npm run playwright-headless -- --list --grep @day2

# 1. Smoke
VERSION='4.23.0-rc.2 (candidate)' npm run playwright-headless -- --grep @smoke

# 2. Day 1, then Day 2
VERSION='4.23.0-rc.2 (candidate)' npm run playwright-headless -- --grep @day1
VERSION='4.23.0-rc.2 (candidate)' npm run playwright-headless -- --grep @day2

# Open the HTML report
npm run playwright-report
```

Replace `4.23.0-rc.2 (candidate)` with the label copied from the wizard for this cycle.

`BASE_URL` in `playwright.env.json` should be staging unless the workgroup names a different environment:

```text
https://console.dev.redhat.com/openshift/
```

If a 4.23-dependent behavior has no Playwright spec, cover it in the Polarion run and note the gap in the results log. If a spec exists but is not tagged `@smoke`, `@day1`, or `@day2`, include it when it is the automated cover for an in-scope feature, and say so in the log.

The same tags can be passed to the **E2E Smoke Playwright** GitHub workflow (`workflow_dispatch`) through `grep_tags` and `ocp_version`. Local execution is enough for this procedure. Keep the report either way.

## Record, review, and report

Keep a local record of every cycle so a later RC or the next major or minor can be compared with it. Store the Playwright HTML report with that record.

Review every failure with the OCM UI team before calling it a product defect. Environment, quota, credential, and known-flake failures stay in the results log and are not posted as product issues.

Post product issues to the OCM UI workgroup channel (`#ocm-osd-ui`), with:

- Target release (major or minor) and the exact RC build
- Cluster type and cloud
- Manual case or Playwright spec name
- What the UI did versus what the case expected
- Link to the Polarion run or the local report

## Results log

Copy this block for each cycle and fill it in as you go.

```markdown
## OCM UI release testing — OCP <version> — <YYYY-MM-DD>

RC build: <raw_id (channel)>
Confirmed in: install wizard candidate list, releases page
Environment: staging
Polarion run: <url>
Playwright report: <path or link>

### Coverage

| Cluster type | Manual install | Manual upgrade | @smoke | @day1 | @day2 | Release-dependent features |
| --- | --- | --- | --- | --- | --- | --- |
| ROSA Hosted | | | | | | |
| ROSA Classic | | | | | | |
| OSD AWS | | | | | | |
| OSD GCP | | | | | | |

### Failures

| Source | Spec or case | Cluster type | Classification | Bug / note |
| --- | --- | --- | --- | --- |
| Polarion or Playwright | | | product / environment / flake | |

### Workgroup report

- Posted: <date and channel>
- Product issues: <links>
```

## Related docs

- [Playwright E2E guidelines](https://github.com/RedHatInsights/uhc-portal/blob/main/docs/Playwright-e2e-test-automation-guidelines.md) — `@smoke`, `@day1`, and `@day2` definitions and the Day 1 → Day 2 dependency
- [Playwright README](https://github.com/RedHatInsights/uhc-portal/blob/main/playwright/README.md) — local setup and `--grep`
- [Pre-merge testing workflow](https://github.com/RedHatInsights/uhc-portal/blob/main/docs/pre-merge-testing-workflow.md) — pull-request testing, which is separate from this release cycle
