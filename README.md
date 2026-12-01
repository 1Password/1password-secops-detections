<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/1password-wordmark-cloud.svg">
    <img src=".github/assets/1password-wordmark-iron-ore.svg" alt="1Password" width="300">
  </picture>
</p>

[![1PasswordAuditEvents](https://img.shields.io/badge/docs-1password_audit_events-blue)][eventtypes]&nbsp;&nbsp;&nbsp;[![DeviceTrustAuditEvents](https://img.shields.io/badge/docs-device_trust_audit_events-blue)][devicetrustauditlog]

# 1Password SecOps Detections

Out-of-the-box detection rules for 1Password Events API v3 and the Unified Audit Log, written and maintained by the 1Password Security Operations team.

Turning on a new log source is the easy part. Writing detections for it from scratch is slow, and many teams never get to it. These rules give you working coverage for your 1Password account from day one, built by the team that defends 1Password itself.

## What the rules detect

- **Account takeover:** an attacker who talks a help desk into recovering an account, or takes over an admin, and then moves to pull credentials.
- **Privilege abuse:** someone quietly widening their own access or weakening security settings to keep a foothold.
- **Supply chain and automation abuse:** attackers who abuse CI pipelines, service accounts, or workloads to reach secrets.
- **Data theft and destruction:** bulk access, exports, outside sharing, or mass deletion.

## Why Sigma

Every rule is written in [Sigma](https://sigmahq.io/docs/basics/rules.html), an open, vendor-agnostic detection format. One Sigma rule converts to Splunk, Microsoft Sentinel, Elastic, and most other SIEMs, so you can use these rules in whatever SIEM you already run.

## Using the rules

1. Send your 1Password Events API v3 data to your SIEM.
2. Install [sigma-cli](https://github.com/SigmaHQ/sigma-cli) and the backend for your SIEM.
3. Copy [`pipelines/1password_events_v3_example.yml`](pipelines/1password_events_v3_example.yml) and edit it for your environment (see [Configuring the rules](#configuring-the-rules)).
4. Convert the rules and load them into your SIEM. Start with `epm/detections/` for alerting. Add `epm/hunting/` when you're ready to build the extra logic those searches need.

```bash
sigma convert -t <your-backend> -p pipelines/1password_events_v3_example.yml epm/detections/
```

The rules use the raw Events API v3 field names, such as `action`, `category`, `actor.email`, and `targets.vault.id`. If your SIEM renames fields at ingest, map them with a Sigma processing pipeline when you convert. `targets` is an array in v3 events, so make sure a field like `targets.vault.id` matches any element of that array in your SIEM. Some SIEMs do this automatically. Others need a mapping, for example:

- **Splunk** extracts JSON array fields with `{}` in the name, so `targets.vault.id` becomes `targets{}.vault.id`. Uncomment the Splunk block in the [example pipeline](pipelines/1password_events_v3_example.yml) to rename every `targets.*` field when you convert. See [spath](https://help.splunk.com/en/splunk-cloud-platform/spl-search-reference/10.6/search-commands/spath) for how Splunk names array fields.
- **Microsoft Sentinel** (KQL) needs `targets` expanded before the rule conditions can match. Expand it with [`mv-expand`](https://learn.microsoft.com/en-us/kusto/query/mv-expand-operator), or in a parser function, before the converted query runs.

For other SIEMs, map `targets.*` to however your SIEM flattens JSON arrays.

### Placeholders

Some rules need values only you know, such as your most sensitive vaults or your organization's email domains. Those rules use Sigma placeholders with the `|expand` modifier, for example `%sensitive_vault_ids%`. Each rule's description says what to fill in. Supply the values in a processing pipeline when you convert, with the `value_placeholders` transformation. The [example pipeline](pipelines/1password_events_v3_example.yml) has a dummy value for every placeholder.

| Placeholder | Fill with |
| --- | --- |
| `%sensitive_vault_ids%` | IDs of the vaults that hold your most sensitive secrets |
| `%break_glass_item_ids%` | IDs of the items that hold break-glass credentials |
| `%privileged_user_emails%` | Email addresses of your owners and administrators |
| `%admin_group_ids%` | The ID of the Administrators group in each of your accounts |
| `%owner_group_ids%` | The ID of the Owners group in each of your accounts |
| `%org_email_domains%` | Your email domains as wildcards, for example `*@example.com` |
| `%github_orgs%` | Your GitHub organization names |
| `%pinned_service_account_ids%` | Actor IDs of service accounts that should only run from known hosts |
| `%pinned_service_account_ips%` | IP addresses of those hosts |

### Rule types

- **Single-event rules** match one event, such as an SSO configuration change.
- **Correlation rules** use [Sigma correlations](https://sigmahq.io/docs/meta/correlations.html) to match a count or a combination of events within a time window, such as a burst of failed sign-ins followed by a success. Each correlation file holds the correlation and the base rules it uses. Some SIEM backends can't convert Sigma correlation rules, so check your backend's correlation support before you deploy them. Account Takeover Sequence After Recovery or Email Change also uses correlation field aliases, which fewer backends support.
- **Hunting rules** live in `epm/hunting/`, are tagged `detection.threat-hunting`, and are set to a low level. Some detections need first-seen or anomaly logic that Sigma can't express, such as "alert when this user does something for the first time in 28 days". The hunting version matches the underlying events, and its description explains the missing logic so you can add it with your SIEM's baseline, new-value, or anomaly features.

## Data availability

Check what data your account has before you rely on a rule or backtest it. See [Events API v3 data availability](https://www.1password.dev/events-api/v3/data-availability) for details.

- **Retention:** the Events API v3 keeps 120 days of events.
- **History start dates:** sign-in attempt events start on October 28, 2026. Item usage events start on July 9, 2026 for shared vaults and August 28, 2026 for Employee vaults. Early backtests of rules built on those events cover a shorter period.
- **Newer features:** rules for credential broker, managed credentials, machine identities, MSP integrations, OAuth applications and grants, and agentic autofill only produce events in accounts that use those features.
- **Counts can differ from v2:** for some actions, v3 records one event for each affected object where v1 and v2 recorded one event, such as removing devices or purging items. If you bring thresholds over from v2 rules, check them against your v3 data.

## Configuring the rules

These rules are a starting point. You decide how sensitive they are, what counts as known-good activity, and how urgent each alert is.

### Example pipeline

[`pipelines/1password_events_v3_example.yml`](pipelines/1password_events_v3_example.yml) is a pySigma processing pipeline to copy and edit. It:

- Scopes every rule to where your 1Password events live, by adding a condition such as `index=1password`. Change the field and value to match your SIEM.
- Fills every placeholder with dummy values such as `*@example.com`. Replace them with your own.
- Includes a commented field mapping, for SIEMs that rename Events API v3 fields at ingest.

### Thresholds and time windows

You must set the threshold and time window for every correlation rule. Each one ships with a default value so it validates and converts, and its description states that default. The defaults aren't based on your environment. They live in the `correlation` block of the rule file:

```yaml
correlation:
  type: event_count
  rules:
    - epm_vault_item_usage_item_shared
  group-by:
    - actor.email
  timespan: 1h      # time window
  condition:
    gt: 10          # threshold
```

Set `condition` and `timespan` from your own baseline before you deploy. Every rule with a `correlation` section has a threshold.

### Exclusions

To suppress known-good activity without editing a rule, write a [Sigma filter](https://sigmahq.io/docs/meta/filters.html) and pass it when you convert. A filter names the rule it applies to, by `id` or `name`. For a correlation rule, name the base rule. This example stops a known automation account from counting toward Excessive Item Sharing by User:

```yaml
title: Exclude sharing automation from Excessive Item Sharing by User
logsource:
  product: 1password
  service: audit
filter:
  rules:
    - epm_vault_item_usage_item_shared
  selection:
    actor.email: sharing-bot@example.com
  condition: not selection
```

```bash
sigma convert -t <your-backend> -p pipelines/1password_events_v3_example.yml \
  --filter filters/exclude_sharing_automation.yml epm/detections/
```

### Levels

Each rule's `level` reflects how serious the behavior usually is. Change it to fit your own triage process, for example raising a rule for an account you consider critical or lowering one that's routine for your team.

## What's in this repository

Rules are organized by 1Password product, and each product folder has a README that describes the product. `epm` is the 1Password Enterprise Password Manager. `device_trust` is a placeholder for rules that are coming soon.

| Folder | What's in it |
| --- | --- |
| `epm/detections/<service>/` | Rules for alerting. Single-event and correlation rules that work once you set any placeholders and thresholds. |
| `epm/hunting/<service>/` | Searches that need extra first-seen or anomaly logic in your SIEM before they're suitable for alerting. Use them for threat hunting, or as the base for a baseline or anomaly detection. |

Each `<service>` folder matches a section of the [Events API v3 audit events catalog](https://www.1password.dev/events-api/v3/audit-events), such as `vaults`, `sign_in_attempts`, or `sso_settings`. A rule that matches actions from several sections lives in the folder of its main action.

Every rule is fully generic. None of them contains internal 1Password data, customer information, or anything tied to 1Password's own environment.

## Contributing

Found a gap, a false positive, or a rule that could be better? See [CONTRIBUTING.md](CONTRIBUTING.md).

#### License

<sup>
Licensed under either of <a href="LICENSE-APACHE">Apache License, Version
2.0</a> or <a href="LICENSE">MIT license</a> at your option.
</sup>

<br>

<sub>
Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion in this crate by you, as defined in the Apache-2.0 license, shall
be dual licensed as above, without any additional terms or conditions.
</sub>

[eventtypes]: https://www.1password.dev/events-api/v3/audit-events
[devicetrustauditlog]: https://support.1password.com/device-trust-audit-log/
