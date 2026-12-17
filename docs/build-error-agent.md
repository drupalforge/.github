# Build-error agent

Select **Build Error Fix** when asking Copilot to investigate a build failure in an organization repository. Provide the failing job or build command, relevant error output, and any repository or version context. The agent checks whether an approved runbook applies; for an unfamiliar error it can investigate and implement a requested fix, but labels that fix unapproved for organization-wide reuse.

The agent is on demand: it does not monitor builds or start fixes automatically. Once the profile is merged into the default branch, organization-level availability depends on GitHub settings and the Copilot surface. The agent was formerly named **Drupal Canvas Component Inputs Fix**; update references or workflows that select `canvas-component-inputs-fix` to use `build-error-fix`.

## Maintaining approved fixes

The agent profile at [`agents/build-error-fix.agent.md`](../agents/build-error-fix.agent.md) contains the approved runbooks, so the agent does not depend on fetching a separate file from this repository during a task. GitHub limits the profile prompt to 30,000 characters.

To propose a reusable fix, open a change to the profile for review. Each entry should include:

- Distinguishing symptoms, applicability, and exclusions, including relevant versions or ownership.
- Source-access and other prerequisites, plus safe, scoped remediation.
- Checks that establish the fix works and a handoff for upstream-owned changes or remaining limitations.

Include evidence and validation in the proposed change; avoid sensitive logs, credentials, or unverified claims. A fix becomes approved guidance when reviewed and merged into the default branch of `drupalforge/.github`. Repository administrators are responsible for configuring any required review or branch protection; this document does not enforce it.

After release, test the agent in an organization repository with both a matching error and an unfamiliar one. Confirm it applies only matching guidance, labels unfamiliar fixes unapproved, and reports blocked or unavailable checks.

See GitHub's documentation on [organization custom agents](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents) and [custom agent configuration](https://docs.github.com/en/copilot/reference/custom-agents-configuration).
