# Enterprise Password Manager

1Password Enterprise Password Manager (EPM) is the 1Password password manager for businesses. Teams use it to store and share passwords and other secrets in vaults, and admins use it to manage users, groups, sign-in, and security policies.

The rules in this folder use audit events from the [1Password Events API v3](https://www.1password.dev/events-api/v3/audit-events).

| Folder | What's in it |
| --- | --- |
| `detections/` | Rules for alerting. Single-event and correlation rules that work once you set any placeholders and thresholds. |
| `hunting/` | Searches that need extra first-seen or anomaly logic in your SIEM before they're suitable for alerting. |

See the [main README](../README.md) for how to configure and convert the rules.
