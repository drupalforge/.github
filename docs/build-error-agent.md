# Build-error agent

Select **Build Error Fix** when asking Copilot to investigate a build failure in an organization repository. Provide the failing job or build command, relevant error output, and any repository or version context. The agent checks whether an approved runbook applies; for an unfamiliar error it can investigate and implement a requested fix, but labels that fix unapproved for organization-wide reuse.

For GitHub Actions failures, provide the job URL when possible. The agent tries the available GitHub log tool and permitted authenticated CLI or API access; availability depends on the session's tools, network, and permissions. If retrieval fails, it reports the blocker and asks for the failed-step log or access.

The agent reports each changed file and its substantive changes, with a pull request diff, a pushed-branch comparison, or a local diff when nothing has been published. It reports validation and links an existing fix pull request or offers to create one; it does not create a build-fix pull request without the user's explicit request. For an unapproved fix or an evidence-backed improvement to an existing runbook, it proposes reusable guidance in this repository. It asks for explicit agreement before creating a runbook branch or writing to an existing proposal branch. Once agreed, it updates an existing proposal where safe and authorized, or opens a separate draft pull request if none exists. Proposed guidance is not approved until reviewed and merged. If access or agreement is unavailable, the agent reports the blocker and provides the proposed addition or the information still needed.

The agent is on demand: it does not monitor builds or start fixes automatically. Once the profile is merged into the default branch, organization-level availability depends on GitHub settings and the Copilot surface. The agent was formerly named **Drupal Canvas Component Inputs Fix**; update references or workflows that select `canvas-component-inputs-fix` to use `build-error-fix`.

## Cross-repository runbook access

The built-in GitHub MCP server is read-only and its token is scoped to the task repository. The profile configures a separate `runbook-github` MCP server for proposal operations; listing tools does not itself grant GitHub permissions. An administrator must:

1. Create a fine-grained GitHub personal access token limited to `drupalforge/.github`, with **Contents: read and write** and **Pull requests: read and write** repository permissions. The token owner and organization must be authorized for that repository. Give it an expiration, rotate it before expiry, and revoke it when no longer needed.
2. Save the token as an organization- or repository-level **Agents secret** named `COPILOT_MCP_RUNBOOK_GITHUB_TOKEN`, made available to the repositories where this agent runs. Do not put its value in the profile, source code, task messages, or logs. See [Agents secrets and variables](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/configure-secrets-and-variables).
3. Ensure organization policy and the relevant cloud surface permit the profile's MCP server, then start a session using the updated profile. Access to an existing proposal's fork may still be unavailable; the agent must report that blocker instead of creating a duplicate or widening access.

The token's repository permissions are the actual access boundary: **Contents: write can write more than runbook branches** unless repository rules restrict it. In `drupalforge/.github`, use an active branch ruleset targeting all branches except `runbook-agent/*`, with creation and update restrictions. Ensure the token owner is not a bypass actor; allow maintainers to bypass as needed. This restriction also affects other contributors without bypass access, not just the token. Use an all-tags ruleset to restrict tag creation, updates, and deletion, again excluding the token owner from bypass. The agent must use only `runbook-agent/<short-slug>` and must not create, update, or delete tags.

The tool allowlist and approval instructions do not technically enforce user consent or protect the default branch. Confirm the rulesets are active and correctly target branches/tags before relying on them. Limit secret availability to trusted repositories and users. MCP tools can operate autonomously; review their use and revoke access if needed.

This configuration does not grant Actions log access in the task repository, unblock shell network requests, authenticate package downloads, or guarantee a successful build. Those depend on the session's own permissions, network policy, and environment. If the server, secret, token, or repository policy prevents a proposal operation, the agent reports the actual failure rather than claiming success. Do not disable the firewall or bypass access controls to work around it.

## Verify a rollout

Start a **new task** in a trusted consuming repository after updating the profile or its MCP configuration. A follow-up on an older task can still use the old profile. In the cloud job log, check the `Using "Build Error Fix"` revision and tool list, not just the generic MCP readiness message.

1. Without writing, have the agent inspect a known task PR and failed job. Use `runbook-github` to list open proposals and read `agents/build-error-fix.agent.md` in `drupalforge/.github`. If tools are missing, check the loaded revision and server policy. If authentication fails, have an administrator check Agents secret availability in the consuming repository, token approval, scope and expiry without displaying its value.
2. For an actual proposal, confirm no writes occur before agreement. After agreement, verify the draft or existing PR contains only the agreed change on the allowed branch. A second lookup must find the same proposal. A read-only smoke test does not prove write access.
3. Test a scope change: replace a package patch and multiple version pins with one compatible constraint. Inspect the entire base-to-head diff and confirm the agent updates its advice without prompting.

Regression example: the [Drupal CMS 1 installer failure](https://github.com/drupalforge/drupal_cms_ai_demo/actions/runs/49197360660/job/151346516685) involved nested recipe metadata reaching `Recipe::createFromDirectory()` instead of a string path. The single `drupal/core` conflict at `>=11.5` let the local solver select 11.4.15 and rejected 11.5.1, but the [follow-up build](https://github.com/drupalforge/drupal_cms_ai_demo/actions/runs/50201860612) installed 11.2.14 on both architectures. Adding conflicts for `core-project-message`, `core-recipe-unpack` and `core-vendor-hardening` did not change that: in [run 50228156693](https://github.com/drupalforge/drupal_cms_ai_demo/actions/runs/50228156693), `drupal/core-composer-scaffold` was still unconstrained and locked at 11.5.1, so Composer locked `drupal/core` and `core-recommended` at 11.2.14. The final fix ([2a46b4e](https://github.com/drupalforge/drupal_cms_ai_demo/commit/2a46b4eed3d4ddb3a4d006831ae98320911bd347)) puts the `>=11.5` conflict on `drupal/core` and all four `drupal/core-*` packages that `drupal/cms` requires. With it, CI locks `drupal/core` and `core-recommended` at 11.4.15. A ceiling that leaves out one of them is not a ceiling. For a new fix, exercise `.devpanel/init.sh`'s `drush -n si` with a fresh disposable database and use a non-publishing ARM64 check on the corrected revision. Do not give the agent publishing credentials to run this test.

## Maintaining approved fixes

The agent profile at [`agents/build-error-fix.agent.md`](../agents/build-error-fix.agent.md) contains the approved runbooks, so the agent does not depend on fetching a separate file from this repository during a task. GitHub limits the profile prompt to 30,000 characters.

To propose a reusable fix, open a change to the profile for review. Each entry should include:

- Distinguishing symptoms, applicability, and exclusions, including relevant versions or ownership.
- Source-access and other prerequisites, plus safe, scoped remediation.
- Checks that establish the fix works and a handoff for upstream-owned changes or remaining limitations.

Include evidence and validation in the proposed change; avoid sensitive logs, credentials, or unverified claims. A fix becomes approved guidance when reviewed and merged into the default branch of `drupalforge/.github`. Repository administrators are responsible for configuring any required review or branch protection; this document does not enforce it.

After release, test the agent in an organization repository with both a matching error and an unfamiliar one. Confirm it applies only matching guidance, identifies each changed file and provides a reviewable diff, reports checks, offers or links a fix pull request, and proposes evidence-backed runbook additions or improvements. Check that it asks for agreement before creating or modifying a runbook branch, and that it does not write when agreement is unavailable. Test an existing proposal for the same runbook, including already-covered changes and an inaccessible branch. Also test local-only changes, unavailable validation, and cross-repository access: the agent should report limitations without claiming changes were published or a proposal created or updated.

See GitHub's documentation on [organization custom agents](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents) and [custom agent configuration](https://docs.github.com/en/copilot/reference/custom-agents-configuration).
