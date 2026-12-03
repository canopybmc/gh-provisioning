# Settings not managed by Tofu

This project can't manage some settings, because the GitHub provider or the
GitHub API doesn't support them. An organisation admin has to set them in the
web UI or through the API. `tofu plan` doesn't detect drift on them.

## Private vulnerability reporting

Repository: `canopybmc`

In the repository settings, open Advanced Security and click "Settings" next
to Private vulnerability reporting. Set:

- Private vulnerability reporting: enabled
- Require a CWE assignment: enabled
- Daily report limit: 10, which is the GitHub default

Tofu can't manage this for two reasons:

- The GitHub API can only enable or disable private vulnerability reporting,
  using `/repos/{owner}/{repo}/private-vulnerability-reporting`. GitHub added
  the CWE requirement and the daily limit on 2026-10-01 without API endpoints,
  so only the web UI can change them.
- The `integrations/github` provider doesn't support private vulnerability
  reporting at all, not even the on/off switch. The provider maintainers
  closed the feature request
  [#2399](https://github.com/integrations/terraform-provider-github/issues/2399)
  as stale. The latest provider release, 6.13.0, also predates the new
  settings.

Once the API and the provider support these settings, move them into the
module and remove this section.

## Actions policy for `pull_request_target`

Repository: `canopybmc`

Since 2026-12-02, GitHub blocks `pull_request_target` workflows in public
repositories, unless an Actions event policy allows the event. See
[Default policy for `pull_request_target`](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target#default-policy-for-pull_request_target).

`.github/workflows/pr-triage.yml` needs `pull_request_target` to label pull
requests from forks. It only checks out the base branch and reads the pull
request through the API, so it never runs code from the pull request.

The policy only covers the triage workflow. Every other workflow keeps the
default policy, so `pull_request_target` stays blocked for them:

| Setting     | Value                                        |
| ----------- | -------------------------------------------- |
| Name        | `allow-pr-triage-pull-request-target`        |
| Enforcement | Active                                       |
| Workflow    | `.github/workflows/pr-triage.yml`            |
| Rule        | Restrict events, allow `pull_request_target` |

Create the policy in the repository settings under Actions, Policies, or use
the API:

```sh
gh api -X POST repos/canopybmc/canopybmc/actions/policies \
  -H "X-GitHub-Api-Version: 2026-03-10" \
  --input - <<'EOF'
{
  "name": "allow-pr-triage-pull-request-target",
  "enforcement": "active",
  "conditions": {
    "workflow_path": {
      "include": [".github/workflows/pr-triage.yml"],
      "exclude": []
    }
  },
  "rules": [
    {
      "type": "restrict_action_events",
      "parameters": {
        "allowed_events": ["pull_request_target"]
      }
    }
  ]
}
EOF
```

The event rule is an allowlist, so the policy blocks every other event for
`pr-triage.yml`. If the workflow gets another trigger, add that event to
`allowed_events`. If you rename the workflow, update `workflow_path`. After a
change, check the policy insights. They list the runs that the policy blocked.

Before you allow `pull_request_target` for another workflow, make sure that
workflow never checks out or runs code from the pull request.

GitHub has a REST API for Actions policies
(`/repos/{owner}/{repo}/actions/policies`), but the `integrations/github`
provider doesn't support it yet. The feature request is
[#3683](https://github.com/integrations/terraform-provider-github/issues/3683).
Once the provider supports it, move the policy into the module and remove this
section.
