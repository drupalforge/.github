# Approved runbook: Drupal CMS 1.2 recipe installer on Core 11.5+

Apply only when a generated Drupal CMS 1.2 project selects Core 11.5+ and `drush -n si` fails because nested recipe metadata reaches `Recipe::createFromDirectory()` as an array instead of a string path. Verify the versions and trace; this is not a blanket Core pin or a fix for Canvas errors.

Before the first Composer transaction that resolves Core, use `jq` in the manifest generator (`.devpanel/composer_extra.sh` in FlowDrop) to add `"package": ">=11.5"` under `conflict` for each of `drupal/core`, `drupal/core-composer-scaffold`, `drupal/core-project-message`, `drupal/core-recipe-unpack` and `drupal/core-vendor-hardening`. Preserve other entries; write to a temporary file and replace `composer.json` only if `jq` succeeds. Verify `jq` is available; do not substitute PHP. This is a ceiling, not a pin to 11.4. Do not patch installed packages.

Validate the generated manifest, verify all locked Core versions and conflict rejection, then exercise `drush -n si` on a fresh disposable database and check the fixed revision in non-publishing CI, including ARM64 if affected. Report blocked checks separately. Remove the ceiling only after verifying upstream installer compatibility.

Evidence: [FlowDrop failure](https://github.com/drupalforge/drupal_cms_ai_demo_flowdrop/actions/runs/49197784727/job/151348332684) on CMS 1.2.8, Core 11.5.0 and Recipe Installer Kit 1.0.4; [merged jq fix](https://github.com/drupalforge/drupal_cms_ai_demo_flowdrop/commit/e3ee6c45fe0c0289e57cb1cd578040c7a08757f4). The task verified the jq output locally; it did not complete the installer check.
