[![EventTypes](https://img.shields.io/badge/docs-1password_event_types-blue)][eventtypes]

# 1Password OOTB Detection Rules

Out-of-the-box detection rules for 1Password Events API v3 and the Unified Audit Log, written and maintained by the 1Password Security Operations team.

Turning on a new log source is the easy part. Writing detections for it from scratch is slow, and many teams never get to it. These rules give you working coverage for your 1Password account from day one, built by the team that defends 1Password itself.

## What the rules detect

- **Account takeover:** an attacker who talks a help desk into recovering an account, or takes over an admin, and then moves to pull credentials.
- **Privilege abuse:** someone quietly widening their own access or weakening security settings to keep a foothold.
- **Supply chain and automation abuse:** attackers who abuse CI pipelines, service accounts, or workloads to reach secrets.
- **Data theft and destruction:** bulk access, exports, outside sharing, or mass deletion.

## Why Sigma

Every rule is written in [Sigma](https://sigmahq.io/docs/basics/rules.html), an open, vendor-agnostic detection format. One Sigma rule converts to Splunk, Microsoft Sentinel, Elastic, Datadog, and most other SIEMs, so you can use these rules in whatever SIEM you already run.

## Using the rules

1. Send your 1Password Events API v3 data to your SIEM.
2. Install [sigma-cli](https://github.com/SigmaHQ/sigma-cli) and the backend for your SIEM.
3. Convert the rules and load them into your SIEM.

The rules use the raw Events API v3 field names, such as `action`, `category`, and `actor.email`. If your SIEM renames fields at ingest, map them with a Sigma processing pipeline when you convert.

Some rules need values only you know, such as your most sensitive vaults or your organization's email domains. Those rules use Sigma placeholders, which you fill in when you convert.

## What's in this repository

| Folder | What's in it |
| --- | --- |
| `rules/` | Detections that work as-is |
| `rules-placeholder/` | Detections that need your environment's values before they run |

Every rule is fully generic. None of them contains internal 1Password data, customer information, or anything tied to 1Password's own environment.

## Contributing

Found a gap, a false positive, or a rule that could be better? See [CONTRIBUTING.md](CONTRIBUTING.md).

#### License

<sup>
Licensed under either of <a href="LICENSE-APACHE">Apache License, Version
2.0</a> or <a href="LICENSE-MIT">MIT license</a> at your option.
</sup>

<br>

<sub>
Unless you explicitly state otherwise, any contribution intentionally submitted
for inclusion in this crate by you, as defined in the Apache-2.0 license, shall
be dual licensed as above, without any additional terms or conditions.
</sub>

[eventtypes]: https://www.1password.dev/events-api/audit-events#read-an-event-object
