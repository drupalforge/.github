# Build-error agent

Select **Build Error Fix** when asking Copilot to investigate a build failure in an organization repository. Provide the failing job or build command, relevant error output, and any repository or version context. The agent checks whether an approved runbook applies; for an unfamiliar error it can investigate and implement a requested fix, but labels that fix unapproved for organization-wide reuse.

For GitHub Actions failures, provide the job URL when possible. The agent tries the available GitHub log tool and permitted authenticated CLI or API access; availability depends on the session's tools, network, and permissions. If retrieval fails, it reports the blocker and asks for the failed-step log or access.

The agent reports each changed file and its substantive changes, with a pull request diff, a pushed-branch comparison, or a local diff when nothing has been published. It reports validation and links an existing fix pull request or offers to create one. For an unapproved fix or an evidence-backed improvement to an existing runbook, it proposes reusable guidance in this repository. It adds to an open pull request for the same runbook where safe and authorized, or attempts a separate draft pull request if none exists. Proposed guidance is not approved until reviewed and merged. Cross-repository access depends on the session's permissions; if the agent cannot update or create the proposal, it reports the blocker and provides the proposed addition or the information still needed.

The agent is on demand: it does not monitor builds or start fixes automatically. Once the profile is merged into the default branch, organization-level availability depends on GitHub settings and the Copilot surface. The agent was formerly named **Drupal Canvas Component Inputs Fix**; update references or workflows that select `canvas-component-inputs-fix` to use `build-error-fix`.

## Maintaining approved fixes

The agent profile at [`agents/build-error-fix.agent.md`](../agents/build-error-fix.agent.md) contains the approved runbooks, so the agent does not depend on fetching a separate file from this repository during a task. GitHub limits the profile prompt to 30,000 characters.

To propose a reusable fix, open a change to the profile for review. Each entry should include:

- Distinguishing symptoms, applicability, and exclusions, including relevant versions or ownership.
- Source-access and other prerequisites, plus safe, scoped remediation.
- Checks that establish the fix works and a handoff for upstream-owned changes or remaining limitations.

Include evidence and validation in the proposed change; avoid sensitive logs, credentials, or unverified claims. A fix becomes approved guidance when reviewed and merged into the default branch of `drupalforge/.github`. Repository administrators are responsible for configuring any required review or branch protection; this document does not enforce it.

After release, test the agent in an organization repository with both a matching error and an unfamiliar one. Confirm it applies only matching guidance, identifies each changed file and provides a reviewable diff, reports checks, offers or links a fix pull request, and proposes evidence-backed runbook additions or improvements. Test an existing proposal for the same runbook, including already-covered changes and an inaccessible branch. Also test local-only changes, unavailable validation, and cross-repository access: the agent should report limitations without claiming changes were published or a proposal created or updated.

See GitHub's documentation on [organization custom agents](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents) and [custom agent configuration](https://docs.github.com/en/copilot/reference/custom-agents-configuration).
