# OCM UI Release Testing

Release-testing procedure for OpenShift Cluster Manager UI. Use it when a new OpenShift Container Platform (OCP) release — a **major** or a **minor** — is approaching general availability and OCM UI must be validated against that release’s release candidate (RC).

The steps apply to any major or minor. Where a version appears below, **OCP 4.23** is an example only. Use the RC build and Polarion test run for the release you are testing.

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

Confirm the latest RC with the **release workgroup** or the **release owner** immediately before test execution. Use the build they name for every install case and Playwright run in that cycle.

| Spec type | Cluster version to use |
| --- | --- |
| Manual install cases | Latest RC of the target release from the **candidate** channel. Example: a 4.23 cycle uses the newest `4.23` RC, such as `4.23.0-rc.2`. A major such as 5.0 uses the newest `5.0` RC. |
| Manual upgrade cases | A cluster already on the previous supported version, then upgrade toward the target release. For a minor, that is the previous minor. Example: a 4.23 cycle starts from **4.22**. For a major, that is the latest supported release of the previous major. |
| Playwright install and Day 1 / Day 2 specs | The same latest `<target>` RC used for the manual install cases |

Record the exact build before the first cluster is created.

Playwright selects that build through the `VERSION` environment variable. The value must match the wizard option label exactly. The label is `<raw_id> (<channel_group>)` for every channel group other than stable. Example: `4.23.0-rc.2 (candidate)`. Copy the label from the wizard rather than inventing a suffix.

## Preconditions

1. Read the target release’s scope and the OCM UI features that depend on it (new wizard fields, version gates, channel behavior, and cluster-type limits). A major and a minor are both in scope.
2. List the OCM UI behaviors that depend on the target release and map each one to a Polarion case, a Playwright spec, or both. Example: a 4.23 cycle lists the 4.23-dependent behaviors.
3. Confirm the four cluster types in the scope table are still supported for this release. Drop a type only when the release no longer supports it, and record that decision.
4. Open the Polarion test run for this cycle and confirm the manual cases match the criteria above.
5. Local Playwright setup is in place: `playwright.env.json`, cloud credentials, and browsers. See the [Playwright README](https://github.com/RedHatInsights/uhc-portal/blob/main/playwright/README.md).

Example Polarion test run, from an OCP 4.23 cycle. Open the run for the release you are testing, not this one, unless 4.23 is the release under test:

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
  E --> F["Track report and status on the release testing story or epic"]
```

## Step 1 — Manual install and upgrade

Execute the Polarion test run for the release under test.

**Install cases.** Create ROSA Hosted, ROSA Classic, and OSD clusters on AWS and GCP, using the flavors called for by the cases (public and private, CCS and other supported account types). Install each one from OCM UI on the latest target RC and confirm the install completes and the key OCM UI flows in those cases behave correctly.

**Upgrade cases.** Use clusters that are already on the previous supported version. For a minor, start from the previous minor. Example: a 4.23 cycle starts from **4.22**. For a major release, use the latest supported release of the previous major. Do not install those clusters on the target RC and then treat them as upgrade sources.

While executing:

- Confirm the RC build with the release workgroup or the release owner, and write it down before the first install.
- Use that same build for every install case in the cycle.
- Mark each Polarion case with the build you actually used.
- File product defects from the Polarion case. Do not close a failed case as an environment problem until the team has reviewed it.

## Step 2 — Playwright against the pre-GA RC

Run the existing Playwright specs. Do not write a separate release suite. Point creation specs at the same RC recorded in Step 1.

Setup and tag meanings:

- [Playwright README](https://github.com/RedHatInsights/uhc-portal/blob/main/playwright/README.md)
- [Playwright E2E test automation guidelines](https://github.com/RedHatInsights/uhc-portal/blob/main/docs/Playwright-e2e-test-automation-guidelines.md)

`@day2` specs use clusters created by `@day1`. Run `@smoke` first. Then run `@day1` and `@day2` as smaller product chunks, and wait for each command to finish before starting the next. For each product, finish `@day1` before `@day2`.

1. `@smoke` — critical Day 0 and Day 1 paths
2. `@day1`, then `@day2`, for `@rosa` (ROSA Classic)
3. `@day1`, then `@day2`, for `@osd`
4. `@day1`, then `@day2`, for `@rosa-hosted`

`@rosa` is also present on many `@rosa-hosted` specs. The ROSA Classic chunk excludes `@rosa-hosted` so those specs run only in the hosted chunk. Specs tagged both `@smoke` and `@day1` run in smoke and again in the product chunk. That overlap is expected.

From the repository root, against staging:

```bash
# Set VERSION to the wizard label for the RC under test.
# Example for a 4.23 cycle: VERSION='4.23.0-rc.2 (candidate)'

# Confirm which specs will run
VERSION='<rc-label>' npm run playwright-headless -- --list --grep @smoke

# Day 1 and Day 2, one product at a time
VERSION='<rc-label>' npm run playwright-headless -- --list --grep '(?=.*@day1)(?=.*@rosa)' --grep-invert @rosa-hosted
VERSION='<rc-label>' npm run playwright-headless -- --list --grep '(?=.*@day2)(?=.*@rosa)' --grep-invert @rosa-hosted
VERSION='<rc-label>' npm run playwright-headless -- --list --grep '(?=.*@day1)(?=.*@osd)'
VERSION='<rc-label>' npm run playwright-headless -- --list --grep '(?=.*@day2)(?=.*@osd)'
VERSION='<rc-label>' npm run playwright-headless -- --list --grep '(?=.*@day1)(?=.*@rosa-hosted)'
VERSION='<rc-label>' npm run playwright-headless -- --list --grep '(?=.*@day2)(?=.*@rosa-hosted)'

# 1. Smoke
VERSION='<rc-label>' npm run playwright-headless -- --grep @smoke

# 2. ROSA Classic — Day 1, then Day 2
VERSION='<rc-label>' npm run playwright-headless -- --grep '(?=.*@day1)(?=.*@rosa)' --grep-invert @rosa-hosted
VERSION='<rc-label>' npm run playwright-headless -- --grep '(?=.*@day2)(?=.*@rosa)' --grep-invert @rosa-hosted

# 3. OSD — Day 1, then Day 2
VERSION='<rc-label>' npm run playwright-headless -- --grep '(?=.*@day1)(?=.*@osd)'
VERSION='<rc-label>' npm run playwright-headless -- --grep '(?=.*@day2)(?=.*@osd)'

# 4. ROSA Hosted — Day 1, then Day 2
VERSION='<rc-label>' npm run playwright-headless -- --grep '(?=.*@day1)(?=.*@rosa-hosted)'
VERSION='<rc-label>' npm run playwright-headless -- --grep '(?=.*@day2)(?=.*@rosa-hosted)'

# Open the HTML report
npm run playwright-report
```

Replace `<rc-label>` with the label copied from the wizard. For a 4.23 cycle that label might be `4.23.0-rc.2 (candidate)`.

`BASE_URL` in `playwright.env.json` should be staging unless the workgroup names a different environment:

```text
https://console.dev.redhat.com/openshift/
```

If a behavior that depends on the target release has no Playwright spec, cover it in the Polarion run and note the gap in the local record. Example: in a 4.23 cycle, that is any 4.23-dependent behavior with no spec. If a spec exists but is not tagged `@smoke`, `@day1`, or `@day2`, include it when it is the automated cover for an in-scope feature, and say so in that record.

The same tags can be passed to the **E2E Smoke Playwright** GitHub workflow (`workflow_dispatch`) through `grep_tags` and `ocp_version`. Local execution is enough for this procedure. Keep the report either way.

## Record, review, and report

Keep a local record of every cycle so a later RC or the next major or minor can be compared with it. Store the Playwright HTML report with that record.

Review every failure with the OCM UI team before calling it a product defect. Environment, quota, credential, and known-flake failures stay in the local record and are not tracked as product defects.

Track the report and status in the concerned release testing story or epic.

## Related docs

- [Playwright E2E guidelines](https://github.com/RedHatInsights/uhc-portal/blob/main/docs/Playwright-e2e-test-automation-guidelines.md) — `@smoke`, `@day1`, and `@day2` definitions and the Day 1 → Day 2 dependency
- [Playwright README](https://github.com/RedHatInsights/uhc-portal/blob/main/playwright/README.md) — local setup and `--grep`
- [Pre-merge testing workflow](https://github.com/RedHatInsights/uhc-portal/blob/main/docs/pre-merge-testing-workflow.md) — pull-request testing, which is separate from this release cycle
