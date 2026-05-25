# Public PowerShell Script Templates

This repository contains sanitized PowerShell script templates prepared for public GitHub sharing.

## Public Release Status

These files were reviewed and sanitized to remove organization-specific identifiers, internal server names, internal domains, user/admin account names, hard-coded passwords, customer UUIDs, private network paths, and application-specific deployment values.

## Important Before Use

These scripts are templates. Review and edit every placeholder before running in production.

Common placeholders include:

| Placeholder | Replace With |
|---|---|
| `<ORG_PREFIX>` | Your organization's naming prefix |
| `<FILE_SERVER_NAME>` | Your internal file server name |
| `<SHARE_NAME>` | Your network share |
| `<FOLDER_PATH>` | Your deployment folder path |
| `<SERVER_NAME>` | Your internal server name |
| `<ADMIN_OR_USER_ACCOUNT>` | Your local/domain admin or user account, if required |
| `SampleKiosk` | Local kiosk account |
| `ChangeMe-KioskP@ssw0rd!` | Local kiosk password or secure retrieval method |
| `<WIFI_SSID>` | Wireless SSID |
| `<KIOSK_WEB_APP_URL>` | Web application URL for kiosk mode |
| `<CUSTOMER_UUID>` | Vendor/customer registration UUID |
| `<AGENT_REGISTRATION_DNS>` | Vendor registration endpoint |
| `<SECURITY_AGENT_INSTALLER>.msi` | Vendor MSI installer filename |
| `<ENTRA_GROUP_NAME>` | Microsoft Entra ID group name |

## Recommended Repository Structure

```text
scripts/
  Public-safe PowerShell scripts

reference_text_copies/
  Sanitized text copies, notes, or backup versions

docs/
  Sanitization and review notes
```

## Recommended Deployment Guidance

1. Review each script in a test environment first.
2. Replace placeholders with your environment-specific values.
3. Avoid committing production secrets directly into scripts.
4. Use secure storage for passwords, API keys, tokens, customer UUIDs, and tenant-specific values.
5. Confirm execution context before deployment, such as Administrator, SYSTEM/LocalSystem, Endpoint Central, Intune, or another RMM tool.
6. Review transcript and log paths before production use.
7. Version scripts using a clear naming pattern, such as `script-name-v1.ps1`, `script-name-v2.ps1`, or Git release tags.

## Script Categories Included

- `adselfservice-client-install`: 2 file(s)
- `bulk-script-renaming`: 4 file(s)
- `mfa-reporting`: 2 file(s)
- `powershell-utility`: 8 file(s)
- `security-agent-install`: 1 file(s)
- `temp-cleanup`: 28 file(s)
- `user-profile-cleanup`: 1 file(s)
- `windows-kiosk-configuration`: 52 file(s)
- `windows-policy-remediation`: 3 file(s)

## Public Safety Notes

Do not publish:
- Passwords
- API keys or bearer tokens
- Customer UUIDs
- Tenant IDs
- Internal server paths
- Internal domains
- Admin usernames
- Private application URLs
- Organization-specific endpoint names

## Disclaimer

These scripts are provided as examples/templates. Test thoroughly before using in production.
## Public Sanitization Notes

This repository uses generic sample values for kiosk accounts and passwords. Before production use, replace `SampleKiosk`, `sample.admin`, `sample.user01`, and `ChangeMe-KioskP@ssw0rd!` with values approved by your organization. Do not publish real staff usernames, passwords, domains, server paths, or tenant-specific identifiers.

