# Settings

In v2.26.0, administrators can manage [accounts and roles](Accounts). Other users see their personal settings. Shared notification destinations are managed separately from the inbox.

Registrar settings · [Light](https://ip-manager.app/screenshots/registrar-light-250.png) · [Dark](https://ip-manager.app/screenshots/registrar-dark-250.png) · [Mobile](https://ip-manager.app/screenshots/registrar-mobile-250.png)

**Settings → Domain Registrars** keeps the Settings sidebar or mobile menu. **Domain Tracker → Registrar settings** keeps the Domains menu. Both edit the same accounts. Browser Back returns to the previous section.

Open the gear on the dashboard or choose **Tools → Settings** on mobile. Search the desktop sidebar by section or keyword. For example, search for **ntfy** to find Notifications. On narrow screens use the menu at the top. The moon or sun switches theme. Choose **Dashboard** to return to your IP cards.

[Light view](https://ip-manager.app/screenshots/settings-light-240.png) · [Dark view](https://ip-manager.app/screenshots/settings-dark-240.png) · [Phone layout](https://ip-manager.app/screenshots/settings-mobile-240.png)

## Find a control

| Group | Section | What to do |
|---|---|---|
| Network | [Network](Network-Configuration) | Edit the name, subnet, DHCP pool, static range and reservations. Review the range sizes before saving. |
| | DNS | Choose a resolver per network and check cached names. |
| | Locations & Tags | Rename or remove labels across your inventory. |
| | Discovery & Presence | Configure last-seen tracking and discovery scans. |
| Monitoring | [Network Watch](Network-Watch) | Enable discovery history and open the device ledger. |
| | [Notifications](Notifications) | Configure destinations, incident delivery rules and application events. |
| | [Activity](Activity-Log) | Review changes and sign-ins. |
| Integrations | Proxmox Sync | Connect a host and schedule updates. |
| | [Domain Registrars](Domain-Tracker) | Open registrar settings to review connections. Manual domains remain available. |
| | API Keys | Manage access for iOS and other integrations. |
| System | [Notification Centre](Notifications) | Read, search, acknowledge and snooze events. |
| | My notifications | Choose inbox categories and badge quiet hours. |
| | [Users](Accounts) | Add users and manage access. |
| | Roles and permissions | Compare the three roles. |
| | Account | Change credentials or access network removal controls. |
| | [Security](Two-Factor-Authentication) | Manage passkeys, sessions and two-factor authentication. |
| | [Backup](Backup-and-Restore) | Download, restore or schedule backups. |
| | [Updates](Updating) | Check for updates, follow restart progress and review three recent releases. |
| | Support | Review diagnostic information before sharing. |

## Save and leave

Use **Save changes** on Network. The range preview describes configured ranges, including reservations within those ranges. It does not count reachable devices. **Show free IP cards** applies immediately. Other sections have their own save controls. If you see a discard warning, cancel to keep editing or confirm to leave without saving. A failed DNS or Proxmox save keeps your draft open.

## Related pages

The Monitoring and Settings entry points share the same notification controls. Network Watch records sightings. Device monitoring checks availability and can raise incidents. The two features have separate enable switches. In Domain Tracker switch between the tracker and registrar settings using the sidebar or the phone menu.
