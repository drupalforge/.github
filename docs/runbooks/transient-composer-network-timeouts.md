# Proposed runbook: Transient Composer download timeouts

**Status:** Proposed guidance; not approved until reviewed and merged.

## Symptoms and applicability

Composer resolves a package and version, then its distribution download fails with a connection timeout (for example, `curl error 28`) and the source fallback also times out connecting to GitHub. This supports a network-availability hypothesis rather than a dependency-resolution failure, but does not prove the cause. A failure limited to one platform is a useful clue for a runner- or platform-specific issue, not proof of one.

Do not apply this diagnosis to solver conflicts, authentication failures, or other errors without first examining the earliest relevant log lines. Separate the original failure from source-fallback and cleanup errors.

## Triage and retry

1. Read the failing step and identify whether Composer resolved the package before the network failure. Note the host, protocol, and timeout; distinguish these from dependency conflicts, authentication, DNS, or TLS errors.
2. Compare matrix jobs and recent successful runs. Check the same repository revision, workflow, and platform where possible; note differences in package versions and runner images. An earlier successful run on the same commit/workflow and platform, combined with archive and source timeouts now, supports a transient network hypothesis even before comparing other platforms. Changed package or runner versions leave other causes possible. A later successful retry adds evidence but does not prove the cause.
3. If the evidence suggests a transient failure, offer to retry the failed job(s) and their dependents. Before requesting a real retry, explain that it uses the original commit SHA and may publish or deploy, then obtain the user's explicit approval. Do not retry repeatedly without new evidence. If approval is not given, leave the retry pending.
4. Inspect the retry's result by platform. If it succeeds, report that the outcome is consistent with a transient issue, not conclusive proof. If it fails again, investigate runner egress, the affected hosts, runner-image changes, and dependency-version changes. Do not bypass network controls or change package constraints to address a timeout.

## Evidence

- [Initial ARM64 failure](https://github.com/drupalforge/drupal-11-with-chrome-provider/actions/runs/50647403775/job/156281862788): Composer selected `drupal/recommended-project` 11.5.1, then timed out downloading the GitHub archive and connecting to the GitHub source over HTTPS and SSH.
- [Earlier successful ARM64 build](https://github.com/drupalforge/drupal-11-with-chrome-provider/actions/runs/49198079712/job/151349118757): same repository commit and reusable workflow, but it used a different runner image and resolved 11.5.0; it shows the operation had succeeded before, not that inputs were identical.
- [Successful retry](https://github.com/drupalforge/drupal-11-with-chrome-provider/actions/runs/50647403775/job/157313374226): the original SHA later succeeded on ARM64. The amd64 job also succeeded in the initial attempt.
