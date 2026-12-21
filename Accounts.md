# Accounts and permissions

On a server installation, the existing login is the original administrator. Its password, two-factor settings and recovery codes stay in place. If you are the only user, no setup is required. Browser-only storage does not support multiple accounts.

## Add a user

Open **Settings → Users → Add user**. Enter a display name and a unique username using letters, numbers, dots, hyphens or underscores. Choose a role and set a password of at least 12 characters and at most 72 bytes. Share the password privately. Ask the user to change it under **Account** and set up their own authenticator.

Users · [Light](https://ip-manager.app/screenshots/users-light-260.png) · [Dark](https://ip-manager.app/screenshots/users-dark-260.png) · [Mobile](https://ip-manager.app/screenshots/users-mobile-260.png)

| Role | Access |
| --- | --- |
| Read-only | View inventory, monitoring and domains. Manage personal sign-in options and inbox. |
| Editor | Also edit devices and monitors and acknowledge shared incidents. |
| Administrator | Also manage networks, integrations, accounts, API keys, backups and updates. |

Roles · [Light](https://ip-manager.app/screenshots/roles-light-260.png) · [Dark](https://ip-manager.app/screenshots/roles-dark-260.png) · [Mobile](https://ip-manager.app/screenshots/roles-mobile-260.png)

**Settings → Roles and permissions** shows who has each role. All users share the inventory. Keep secrets out of device notes, hostnames and other shared fields.

## Change or remove access

Open the pencil beside a name. Disabling an account ends its sessions and blocks its keys until re-enabled. Resetting its password revokes its API keys and passkeys as well as its sessions. Two-factor authentication remains separate. Removing a user deletes their personal settings and access. The original administrator cannot be removed or demoted. You cannot edit your own role.

Edit user · [Light](https://ip-manager.app/screenshots/edit-light-260.png) · [Dark](https://ip-manager.app/screenshots/edit-dark-260.png) · [Mobile](https://ip-manager.app/screenshots/edit-mobile-260.png)

## Passkeys and sessions

Open **Settings → Security → Add passkey** on the HTTPS address you normally use. Name the device, confirm your current password and follow the browser prompt. Test the passkey in a second browser session before signing out of the first. Password sign-in remains available. When two-factor authentication is enabled, follow the code prompt and confirm the passkey again.

If your reverse proxy changes the Host header, preserve the original host and port or set IP_MANAGER_ORIGIN to the exact public HTTPS origin without a trailing slash. The passkey is tied to the site. A plain HTTP LAN address will still offer password sign-in.

Review active sessions under **Security** and sign out any you no longer recognise. A restart clears all browser sessions. To remove a passkey, remove it from IP Manager and separately from your device if desired.

Security · [Light](https://ip-manager.app/screenshots/security-light-260.png) · [Dark](https://ip-manager.app/screenshots/security-dark-260.png) · [Mobile](https://ip-manager.app/screenshots/security-mobile-260.png)

## Integration keys

Administrators can create a key for an enabled user under **Settings → API Keys**. Choose All, Inventory, Monitoring or Domains. Set read or read/write scope and an expiry of 30, 90, 365 days or never. Permissions cannot exceed the owner’s role. Copy the value immediately. Use **Rotate** if you lose it, then update the client.

Existing keys belong to the original administrator and retain their previous scope without expiry. For the existing iOS client use All and choose the scope appropriate for the client. For [Home Assistant](Home-Assistant-API) use All and Read for the combined summary.

API keys · [Light](https://ip-manager.app/screenshots/api-light-260.png) · [Dark](https://ip-manager.app/screenshots/api-dark-260.png) · [Mobile](https://ip-manager.app/screenshots/api-mobile-260.png)

See [Notification Centre](Notifications), [two-factor recovery](Two-Factor-Authentication) and [backups](Backup-and-Restore).

[Passkey sign-in screen](https://ip-manager.app/screenshots/login-light-260.png)
