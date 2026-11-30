# Rules index

Every rule in this repository, in two parts. [Detections](#detections) (`epm/detections/`) are for alerting. [Hunting](#hunting) (`epm/hunting/`) are searches that need extra first-seen or anomaly logic in your SIEM before they're suitable for alerting. Within each part, rules are grouped by service folder, and each folder matches a section of the [Events API v3 audit events catalog](https://www.1password.dev/events-api/v3/audit-events).

- **Requires feature:** the rule only produces events in accounts that use this feature. Blank means any account. See [Data availability](README.md#data-availability).
- **Type:** *single-event* rules match one event. *Correlation* rules match a count or a combination of events within a time window. *Hunting* rules are a starting point for investigation rather than alerting; their descriptions explain the logic to add in your SIEM.
- **Placeholders:** *Yes* means the rule needs values from your environment, such as vault IDs or email domains, before it can run. See [Placeholders](README.md#placeholders).
- **Customer must set:** what you need to decide before you deploy the rule. *Threshold and time window* means the correlation's `condition` and `timespan` (see [Thresholds and time windows](README.md#thresholds-and-time-windows)), and *Time window* means only the `timespan`. *Placeholders* means your environment's values. *Hunting logic* means the first-seen or anomaly logic described in the rule, added with your SIEM's own features. *None* means the rule runs as-is, though you can still add exclusions or change its level.

## Detections

### Access tokens (`epm/detections/access_tokens/`)

| Rule | What it detects | Level | Type | Placeholders | Customer must set | Requires feature |
| --- | --- | --- | --- | --- | --- | --- |
| [1Password Workload Token Minted from Outside GitHub Organization](epm/detections/access_tokens/workload_token_minted_from_outside_github_organization.yml) | Detects a workload identity minting an API access token for a GitHub Actions run in a repository outside your GitHub organizations. | high | single-event | Yes | Placeholders | Machine identities |

### Accounts (`epm/detections/accounts/`)

| Rule | What it detects | Level | Type | Placeholders | Customer must set | Requires feature |
| --- | --- | --- | --- | --- | --- | --- |
| [1Password Account Firewall Rules Changed](epm/detections/accounts/account_firewall_rules_changed.yml) | Detects the account's firewall rules being changed. | medium | single-event | No | None |  |
| [1Password Verified Domain Modified](epm/detections/accounts/verified_domain_modified.yml) | Detects a verified domain being added, updated or removed. | high | single-event | No | None |  |

### Credential broker (`epm/detections/credential_broker/`)

| Rule | What it detects | Level | Type | Placeholders | Customer must set | Requires feature |
| --- | --- | --- | --- | --- | --- | --- |
| [1Password Credential Broker Access Request Denied Burst](epm/detections/credential_broker/credential_broker_access_request_denied_burst.yml) | Detects a workload whose credential broker access requests are denied 3 or more times within an hour, which can mean a compromised agent or workload is probing for credentials it is not allowed to have. | low | correlation | No | Threshold and time window | Credential broker |

### Devices (`epm/detections/devices/`)

| Rule | What it detects | Level | Type | Placeholders | Customer must set | Requires feature |
| --- | --- | --- | --- | --- | --- | --- |
| [1Password Device Authorization for Privileged User](epm/detections/devices/privileged_user_device_authorization.yml) | Detects a device being added, updated or reauthorized for a member of the Owners or Administrators group. | medium | single-event | Yes | Placeholders |  |

### Groups (`epm/detections/groups/`)

| Rule | What it detects | Level | Type | Placeholders | Customer must set | Requires feature |
| --- | --- | --- | --- | --- | --- | --- |
| [1Password User Added to Administrators Group](epm/detections/groups/user_added_to_administrators_group.yml) | Detects a user being added to the Administrators group, which grants control over users, groups and account settings. | high | single-event | Yes | Placeholders |  |
| [1Password User Added to Owners Group](epm/detections/groups/user_added_to_owners_group.yml) | Detects a user being added to the Owners group, which grants full control of the 1Password account. | critical | single-event | Yes | Placeholders |  |
| [1Password User Removed from Administrators or Owners Group](epm/detections/groups/user_removed_from_administrators_or_owners_group.yml) | Detects a user being removed from the Administrators or Owners group. | high | single-event | Yes | Placeholders |  |

### Integrations (`epm/detections/integrations/`)

| Rule | What it detects | Level | Type | Placeholders | Customer must set | Requires feature |
| --- | --- | --- | --- | --- | --- | --- |
| [1Password Automated Provisioning Disabled or Invite Secret Granted](epm/detections/integrations/automated_provisioning_disabled_or_invite_secret_granted.yml) | Detects automated provisioning being disabled or deleted, or access to the provisioning invites secret being granted. | high | single-event | No | None |  |

### Invitations (`epm/detections/invitations/`)

| Rule | What it detects | Level | Type | Placeholders | Customer must set | Requires feature |
| --- | --- | --- | --- | --- | --- | --- |
| [1Password Invitation to External Email Address](epm/detections/invitations/invitation_to_external_email_address.yml) | Detects an invitation to join the 1Password account sent to an email address outside your organization's domains. | high | single-event | Yes | Placeholders |  |

### Machine identities (`epm/detections/machine_identities/`)

| Rule | What it detects | Level | Type | Placeholders | Customer must set | Requires feature |
| --- | --- | --- | --- | --- | --- | --- |
| [1Password Workload Identity Provider or OIDC Issuer Changed](epm/detections/machine_identities/workload_identity_provider_or_oidc_issuer_changed.yml) | Detects a workload identity provider or OIDC issuer being registered, modified or deleted. | high | single-event | No | None | Machine identities |

### Managed accounts (`epm/detections/managed_accounts/`)

| Rule | What it detects | Level | Type | Placeholders | Customer must set | Requires feature |
| --- | --- | --- | --- | --- | --- | --- |
| [1Password MSP Link or Federated Session into Account](epm/detections/managed_accounts/msp_link_or_federated_session_into_account.yml) | Detects a managed service provider (MSP) link or integration being set up, a federated session being launched, or managed account permissions being changed. | high | single-event | No | None | MSP integrations |

### Managed credentials (`epm/detections/managed_credentials/`)

| Rule | What it detects | Level | Type | Placeholders | Customer must set | Requires feature |
| --- | --- | --- | --- | --- | --- | --- |
| [1Password Managed Credential Exported or Shared](epm/detections/managed_credentials/managed_credential_exported_or_shared.yml) | Detects a managed credential being exported or shared, which puts a credential meant to be filled, not seen, outside 1Password. | high | single-event | No | None | Managed credentials |
| [1Password Managed Credential Policy Weakened](epm/detections/managed_credentials/managed_credential_policy_weakened.yml) | Detects a managed credential policy being unenforced, disabled or deleted, an accessor being deleted, or someone being given manage rights over a managed credential. | medium | single-event | No | None | Managed credentials |
| [1Password Managed Credential Revealed or Copied](epm/detections/managed_credentials/managed_credential_revealed_or_copied.yml) | Detects a managed credential being revealed or copied instead of filled. | medium | single-event | No | None | Managed credentials |

### Multi-factor authentication (`epm/detections/multi_factor_authentication/`)

| Rule | What it detects | Level | Type | Placeholders | Customer must set | Requires feature |
| --- | --- | --- | --- | --- | --- | --- |
| [1Password Account MFA Disabled](epm/detections/multi_factor_authentication/account_mfa_disabled.yml) | Detects two-factor authentication being disabled for the whole 1Password account, through the account MFA setting, the Duo integration, or the MFA enforcement policy. | high | single-event | No | None |  |
| [1Password User MFA or Passkey Removed](epm/detections/multi_factor_authentication/user_mfa_or_passkey_removed.yml) | Detects a user's two-factor authentication being disabled or a passkey being deleted. | medium | single-event | No | None |  |

### OAuth applications (`epm/detections/oauth_applications/`)

| Rule | What it detects | Level | Type | Placeholders | Customer must set | Requires feature |
| --- | --- | --- | --- | --- | --- | --- |
| [1Password OAuth Application Created or Changed](epm/detections/oauth_applications/oauth_application_created_or_changed.yml) | Detects an OAuth application connected to the account being created or updated, or its client credentials being changed. | medium | single-event | No | None | OAuth applications |

### Policies (`epm/detections/policies/`)

| Rule | What it detects | Level | Type | Placeholders | Customer must set | Requires feature |
| --- | --- | --- | --- | --- | --- | --- |
| [1Password Account Security Policy Weakened](epm/detections/policies/account_security_policy_weakened.yml) | Detects an account policy being weakened: failed sign-in restrictions turned off, the account password policy lowered to minimum, phishing detection turned off, item sharing opened to anyone, enforced vault default permissions turned off, or a security settings preset turned off. | medium | single-event | No | None |  |

### Policy templates (`epm/detections/policy_templates/`)

| Rule | What it detects | Level | Type | Placeholders | Customer must set | Requires feature |
| --- | --- | --- | --- | --- | --- | --- |
| [1Password Policy Template Weakened or Removed](epm/detections/policy_templates/policy_template_weakened_or_removed.yml) | Detects a policy template being made overridable, a policy being removed from a template, a template being removed from a child account, or a template being deleted. | medium | single-event | No | None | Policy templates |

### Service accounts (`epm/detections/service_accounts/`)

| Rule | What it detects | Level | Type | Placeholders | Customer must set | Requires feature |
| --- | --- | --- | --- | --- | --- | --- |
| [1Password Service Account Created or Updated](epm/detections/service_accounts/service_account_created_or_updated.yml) | Detects a service account being created or updated. | medium | single-event | No | None |  |
| [1Password Pinned Service Account Failed Sign-In from Unexpected IP Address](epm/detections/service_accounts/service_account_failed_sign_in_from_unexpected_ip.yml) | Detects a failed action by a service account that should only run from known hosts, such as a Connect server, from any other IP address. | high | single-event | Yes | Placeholders |  |
| [1Password Service Account Token Created](epm/detections/service_accounts/service_account_token_created.yml) | Detects a new token being created for a service account. | medium | single-event | No | None |  |
| [1Password Pinned Service Account Used from Unexpected IP Address](epm/detections/service_accounts/service_account_used_from_unexpected_ip.yml) | Detects a service account that should only run from known hosts, such as a Connect server, being used successfully from any other IP address. | critical | single-event | Yes | Placeholders |  |

### Settings (`epm/detections/settings/`)

| Rule | What it detects | Level | Type | Placeholders | Customer must set | Requires feature |
| --- | --- | --- | --- | --- | --- | --- |
| [1Password Email Notification Recipient Removed](epm/detections/settings/email_notification_recipient_removed.yml) | Detects a recipient being removed from the account's email notification settings. | high | single-event | No | None |  |

### Sign-in attempts (`epm/detections/sign_in_attempts/`)

| Rule | What it detects | Level | Type | Placeholders | Customer must set | Requires feature |
| --- | --- | --- | --- | --- | --- | --- |
| [1Password Service Account Failed Sign-In Burst](epm/detections/sign_in_attempts/service_account_failed_sign_in_burst.yml) | Detects more than 5 failed service account sign-ins across the account within 10 minutes, which can mean someone is trying stolen or guessed service account tokens. | high | correlation | No | Threshold and time window |  |
| [1Password Sign-In Firewall Block Burst](epm/detections/sign_in_attempts/sign_in_firewall_block_burst.yml) | Detects 5 or more sign-ins for the same user blocked or reported by a firewall rule within an hour, which can mean someone with the user's credentials is signing in from a location you do not allow. | medium | correlation | No | Threshold and time window |  |
| [1Password Sign-In MFA Rejection Burst](epm/detections/sign_in_attempts/sign_in_mfa_rejection_burst.yml) | Detects 3 or more MFA rejections or timeouts on sign-ins for the same user within an hour, which can mean an attacker with the password is pushing MFA prompts hoping the user accepts one. | medium | correlation | No | Threshold and time window |  |
| [1Password Successful Sign-In After Credential Failure Burst](epm/detections/sign_in_attempts/successful_sign_in_after_credential_failure_burst.yml) | Detects a successful sign-in close to a burst of 5 or more failed password attempts for the same user within 30 minutes, which can mean a password was guessed. | high | correlation | No | Threshold and time window |  |

### SSO settings (`epm/detections/sso_settings/`)

| Rule | What it detects | Level | Type | Placeholders | Customer must set | Requires feature |
| --- | --- | --- | --- | --- | --- | --- |
| [1Password SSO Configuration Changed](epm/detections/sso_settings/sso_configuration_changed.yml) | Detects Unlock with SSO being enabled, disabled or updated. | high | single-event | No | None |  |
| [1Password SSO Group Added or Removed](epm/detections/sso_settings/sso_group_changed.yml) | Detects a group being added to or removed from Unlock with SSO, which changes who signs in through the identity provider and who falls back to a password. | medium | single-event | No | None |  |

### Users (`epm/detections/users/`)

| Rule | What it detects | Level | Type | Placeholders | Customer must set | Requires feature |
| --- | --- | --- | --- | --- | --- | --- |
| [1Password Account Takeover Sequence After Recovery or Email Change](epm/detections/users/account_takeover_sequence_after_recovery_or_email_change.yml) | Detects an account recovery, email change or Secret Key change, a new device, and an export, all for the same user within 4 hours. | high | correlation | No | Time window |  |
| [1Password Bulk User Suspension or Deletion](epm/detections/users/bulk_user_suspension_or_deletion.yml) | Detects one actor suspending or deleting 10 or more users within an hour. | medium | correlation | No | Threshold and time window |  |
| [1Password Account Recovery for Privileged User](epm/detections/users/privileged_user_account_recovery.yml) | Detects account recovery being started or completed for a member of the Owners or Administrators group. | high | single-event | Yes | Placeholders |  |
| [1Password Suspended User Reactivated](epm/detections/users/suspended_user_reactivated.yml) | Detects a suspended user being reactivated. | low | single-event | No | None |  |

### Vault item usage (`epm/detections/vault_item_usage/`)

| Rule | What it detects | Level | Type | Placeholders | Customer must set | Requires feature |
| --- | --- | --- | --- | --- | --- | --- |
| [1Password Agentic Autofill Grant from Sensitive Vault](epm/detections/vault_item_usage/agentic_autofill_grant_from_sensitive_vault.yml) | Detects an item from a vault that holds your most sensitive secrets being granted to an AI agent through agentic autofill. | high | single-event | Yes | Placeholders | Agentic autofill |
| [1Password Break-Glass Item Accessed or Modified](epm/detections/vault_item_usage/break_glass_item_accessed_or_modified.yml) | Detects a break-glass credential being revealed, copied, filled, edited, updated, deleted or purged. | high | single-event | Yes | Placeholders |  |
| [1Password Break-Glass Item Exported or Shared](epm/detections/vault_item_usage/break_glass_item_exported_or_shared.yml) | Detects export or sharing of an item that holds a break-glass credential, meaning the credential may now exist outside 1Password. | critical | single-event | Yes | Placeholders |  |
| [1Password Excessive Item Sharing by User](epm/detections/vault_item_usage/excessive_item_sharing_by_user.yml) | Detects one user sharing more than 10 items within an hour. | high | correlation | No | Threshold and time window |  |
| [1Password Item Shared or Exported from Sensitive Vault](epm/detections/vault_item_usage/sensitive_vault_item_shared_or_exported.yml) | Detects an item being shared or exported, or a whole vault exported, from a vault that holds your most sensitive secrets. | high | single-event | Yes | Placeholders |  |
| [1Password Secret Revealed, Copied or Filled from Sensitive Vault](epm/detections/vault_item_usage/sensitive_vault_secret_revealed_copied_or_filled.yml) | Detects a concealed field being revealed or copied, or an item being filled, from a vault that holds your most sensitive secrets, such as cloud root credentials. | low | single-event | Yes | Placeholders |  |

### Vaults (`epm/detections/vaults/`)

| Rule | What it detects | Level | Type | Placeholders | Customer must set | Requires feature |
| --- | --- | --- | --- | --- | --- | --- |
| [1Password Bulk Destructive Vault Activity](epm/detections/vaults/bulk_destructive_vault_activity.yml) | Detects one actor performing 10 or more destructive actions on vaults, items or groups within an hour. | medium | correlation | No | Threshold and time window |  |
| [1Password Access Granted or Changed on Sensitive Vault](epm/detections/vaults/sensitive_vault_access_granted_or_changed.yml) | Detects a user or group being granted access, or having its access changed, on a vault that holds your most sensitive secrets. | medium | single-event | Yes | Placeholders |  |
| [1Password Elevated Permission Granted on Sensitive Vault](epm/detections/vaults/sensitive_vault_elevated_permission_granted.yml) | Detects a user or group gaining the manage, export or reveal-password permission on a vault that holds your most sensitive secrets. | high | single-event | Yes | Placeholders |  |
| [1Password Vault or Group Purged](epm/detections/vaults/vault_or_group_purged.yml) | Detects an irreversible purge of a vault or a group. | high | single-event | No | None |  |

## Hunting

### Credential broker (`epm/hunting/credential_broker/`)

| Rule | What it detects | Level | Type | Placeholders | Customer must set | Requires feature |
| --- | --- | --- | --- | --- | --- | --- |
| [1Password Credential Broker Grant or Configuration Created](epm/hunting/credential_broker/credential_broker_access_set_up.yml) | Detects a Credential Broker grant or configuration, a machine identity workload, or a machine identity delegation being created. | low | hunting | No | Hunting logic | Credential broker, Machine identities |
| [1Password Credential Broker Issued Credentials to Workload](epm/hunting/credential_broker/credential_broker_issued_credentials_to_workload.yml) | Detects the credential broker issuing credentials to an authenticated workload. | low | hunting | No | Hunting logic | Credential broker |

### OAuth grants (`epm/hunting/oauth_grants/`)

| Rule | What it detects | Level | Type | Placeholders | Customer must set | Requires feature |
| --- | --- | --- | --- | --- | --- | --- |
| [1Password OAuth Integration Authorized](epm/hunting/oauth_grants/oauth_integration_authorized.yml) | Detects a user authorizing an OAuth integration. | low | hunting | No | Hunting logic | OAuth grants |

### Reports (`epm/hunting/reports/`)

| Rule | What it detects | Level | Type | Placeholders | Customer must set | Requires feature |
| --- | --- | --- | --- | --- | --- | --- |
| [1Password Account Report Exported](epm/hunting/reports/account_report_exported.yml) | Detects an account report being exported. | low | hunting | No | Hunting logic |  |

### Vault item usage (`epm/hunting/vault_item_usage/`)

| Rule | What it detects | Level | Type | Placeholders | Customer must set | Requires feature |
| --- | --- | --- | --- | --- | --- | --- |
| [1Password Excessive Reveals or Exports from One IP Address](epm/hunting/vault_item_usage/excessive_reveals_or_exports_from_one_ip.yml) | Detects one IP address revealing or exporting 50 or more distinct items within 30 minutes, which can mean someone is harvesting credentials. | low | correlation (hunting) | No | Threshold and time window, hunting logic |  |
| [1Password Item Created, Updated or Shared by Service Account](epm/hunting/vault_item_usage/service_account_item_created_updated_or_shared.yml) | Detects a service account creating, updating or sharing an item, which can mean a stolen service account token is being used to plant or move credentials. | low | hunting | No | Hunting logic |  |

### Vault items (`epm/hunting/vault_items/`)

| Rule | What it detects | Level | Type | Placeholders | Customer must set | Requires feature |
| --- | --- | --- | --- | --- | --- | --- |
| [1Password Item Shared to Recipient Outside the Organization](epm/hunting/vault_items/item_shared_to_outside_recipient.yml) | Detects an item share link created for an email recipient outside your organization's domains. | low | hunting | Yes | Placeholders, hunting logic |  |
