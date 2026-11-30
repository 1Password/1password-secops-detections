# Contributing to 1Password OOTB Detection Rules

Thanks for your interest in improving these rules. The most useful contributions are reports of false positives or gaps in coverage, and new or improved rules for 1Password Events API v3 data.

All submissions are reviewed by the 1Password Security Operations team. We may decline a rule that's too noisy, duplicates an existing rule, or depends on a single environment.

## Reporting a false positive or a gap

Open an issue and describe:

- The rule, by title or file name
- What triggered it, or what it missed
- The relevant event fields, with any sensitive data removed

## Adding or changing a rule

### 1. Start from an existing rule

Copy a rule from `epm/detections/` or `epm/hunting/` that's close to what you want. [RULES.md](RULES.md) lists every rule by service.

Put your rule in `epm/detections/<service>/<rule>.yml` or `epm/hunting/<service>/<rule>.yml`, where `<service>` is the section of the [Events API v3 audit events catalog](https://www.1password.dev/events-api/v3/audit-events) that your rule's main action belongs to, in snake_case (for example `vault_item_usage` or `sso_settings`). Name the file after the behavior it detects.

To choose the tree: if the rule can alert as written, once someone sets its placeholders and thresholds, it goes in `detections/`. If it needs first-seen or anomaly logic that Sigma can't express, it's a hunting rule and goes in `hunting/`.

### 2. Write the rule

Every rule follows the [Sigma specification](https://sigmahq.io/docs/basics/rules.html) and uses this logsource:

```yaml
logsource:
  product: 1password
  service: audit
```

- **Use the raw Events API v3 field names**, such as `action`, `category`, `actor.email`, and `context.location.ip_address`, not names your SIEM adds at ingest.
- **Generate a new UUID** for the `id` of a new rule. Keep the existing `id` when you change a rule.
- **Tag with current MITRE ATT&CK IDs**, using the `attack.` prefix SigmaHQ uses.
- **Fill in `falsepositives`** with the benign activity you expect the rule to match.
- **Use a placeholder** (for example `%sensitive_vault_ids%` with the `|expand` modifier) for any value that's specific to one organization, and say in the `description` what to fill in. Reuse an existing placeholder from the README when one fits.
- **Use a correlation** for thresholds and sequences, with the base rules in the same file. Use `temporal`, not `temporal_ordered`, for broad backend support. End the description with the default threshold and time window, for example "Default threshold: more than 10 events in 1 hour. Set the threshold (`condition`) and time window (`timespan`) for your environment before deploying."
- **Mark hunting rules.** If your detection needs logic Sigma can't express, such as first-seen or anomaly logic, write the closest single-event version, put it in `epm/hunting/`, tag it `detection.threat-hunting`, set `level: low` or `informational`, and describe the missing logic in the `description`.

### 3. Validate the rule

```bash
sigma check epm/
sigma convert -t <your-backend> -p pipelines/1password_events_v3_example.yml epm/<tree>/<service>/<your-rule>.yml
```

If you can, test the converted query against real Events API v3 data in your own SIEM before you open a pull request.

### 4. Open a pull request

Keep each pull request to one rule, or one closely related set of rules. Say what the rule detects, why it matters, and how you tested it. Add or update the rule's row in [RULES.md](RULES.md).

## What makes a good rule

### Do

- **Detect one behavior well.** A rule with a clear purpose is easier to tune and to trust.
- **Explain the threat** in the `description`, in a sentence or two.
- **Think about volume.** A rule that fires on routine admin work will get turned off.

### Don't

- **Don't include real data.** No real email addresses, IP addresses, vault IDs, item IDs, or account details, even in comments or examples.
- **Don't depend on one environment.** If a rule needs your organization's values, use a placeholder.
- **Don't change a rule's `id`** when you edit it.

## Sign your commits

To get your PR merged, we require you to sign your commits. There are three options you can choose from.

### Sign commits with 1Password

You can sign commits using 1Password, which lets you sign commits with biometrics without the signing key leaving the local 1Password process.

Learn how to use [1Password to sign your commits](https://developer.1password.com/docs/ssh/git-commit-signing/).

### Sign commits with ssh-agent

Follow the steps below to set up commit signing with `ssh-agent`:

1. [Generate an SSH key and add it to ssh-agent](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
2. [Add the SSH key to your GitHub account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)
3. [Configure git to use your SSH key for commits signing](https://docs.github.com/en/authentication/managing-commit-signature-verification/telling-git-about-your-signing-key#telling-git-about-your-ssh-key)

### Sign commits with gpg

Follow the steps below to set up commit signing with `gpg`:

1. [Generate a GPG key](https://docs.github.com/en/authentication/managing-commit-signature-verification/generating-a-new-gpg-key)
2. [Add the GPG key to your GitHub account](https://docs.github.com/en/authentication/managing-commit-signature-verification/adding-a-gpg-key-to-your-github-account)
3. [Configure git to use your GPG key for commits signing](https://docs.github.com/en/authentication/managing-commit-signature-verification/telling-git-about-your-signing-key#telling-git-about-your-gpg-key)

## Code of Conduct

All submissions and interactions are subject to 1Password's [Code of Conduct](https://developer.1password.com/code-of-conduct/).

## Questions?

Open an issue if you're unsure whether a rule fits or how to write it. We'd rather help you shape a good rule than have you not contribute at all.
