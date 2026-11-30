<!-- Read CONTRIBUTING.md before you open a pull request. Keep each pull request to one rule, or one closely related set of rules. -->

## What this detects

<!-- The behavior the rule catches, and why it matters. -->

## How you tested it

<!-- The SIEM backend you converted to, and whether you ran the query against real Events API v3 data. Say what you couldn't test. -->

## Expected false positives

<!-- Benign activity you expect the rule to match, and roughly how often. -->

## Checklist

- [ ] `sigma check` passes
- [ ] New rules have a new UUID; changed rules keep their `id`
- [ ] Fields use the raw Events API v3 names
- [ ] No real email addresses, IP addresses, vault IDs, item IDs, or account details
- [ ] Organization-specific values use a placeholder, and the description says what to fill in
- [ ] The rule is in `epm/detections/<service>/` (alerting) or `epm/hunting/<service>/` (needs first-seen or anomaly logic), and has a row in `RULES.md`
- [ ] Commits are signed
