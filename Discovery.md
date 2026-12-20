# Discovery and device trust

Suggested matches · [Light](https://ip-manager.app/screenshots/matches-light-250.png) · [Dark](https://ip-manager.app/screenshots/matches-dark-250.png) · [Mobile](https://ip-manager.app/screenshots/matches-mobile-250.png)

## Reviewing devices in v2.25.0

Expand **Discovery setup** to check Network Watch, review alerts, record a baseline and choose a schedule. The countdown uses the next scan time reported by the server. Existing schedules are unchanged.

In **Device trust → Known**, choose **Suggested** for unique matches between a recorded MAC and a recent scan. Check the names and addresses before confirming. Private addresses and conflicting identities are excluded from suggestions. **Stale** shows entries last seen over 30 days ago and excludes unknown dates. **Private** can include phones, VMs and other devices using locally administered addresses. No device is automatically approved or removed.

[Setup](https://ip-manager.app/screenshots/setup-light-250.png) · [Review](https://ip-manager.app/screenshots/matches-dark-250.png)

Open **Tools → Discovery & device trust** or click the scan status above the dashboard. Try the [light](https://ip-manager.app/screenshots/discovery-light-240.png), [dark](https://ip-manager.app/screenshots/discovery-dark-240.png) or [mobile](https://ip-manager.app/screenshots/discovery-mobile-240.png) view.

## Start with a quiet baseline

1. Check the configured subnets and interface. Only run discovery on networks you administer.
2. Enable **Settings → Network Watch** for a history of identities. Existing managed devices can be reviewed even when the ledger is disabled.
3. In **Notifications → Discovery & delivery**, keep **Quiet first scan** and **Exclude private MACs** on. Alert switches start off. A baseline records existing observations without approving devices.
4. In **Discovery**, choose **Scan now**. The first successful, non-empty sweep with Network Watch enabled establishes the baseline. Look at **Scan history** before turning on new device alerts.
5. Under **Settings → Discovery & Presence**, optionally enable background scans and save. A /24 defaults to 15 minutes and 1,000 Kbps. A /16 defaults to 60 minutes and 200 Kbps. The minimum is 15 minutes. A shared schedule covers the configured networks. A one-off scan leaves the schedule unchanged.

Discovery looks for devices on configured subnets using ARP. It is independent of the regular ping checks and service monitors. **Schedule off** does not stop those checks. Routed segments, sleeping clients and private MACs can affect what you see.

## Review identities

| State | Meaning |
|---|---|
| Known | Managed inventory entry with no explicit trust decision |
| Trusted | Approved by a user |
| Unrecognised | Observed identity outside the matched inventory |
| Suspicious | Duplicate reply or unexpected MAC at a managed address. Check for a replacement or a DHCP change before acting. |
| Ignored | Excluded from the active review queue, including temporary guests |

Search by name, IP or MAC. Select a page or individual entries. Confirm the names before choosing **Trust**, **Ignore**, **Guest** or **Reset**. Review unexpected changes individually. Resolve duplicates before trusting them. A changed identity during review requires a refresh. Guest periods last four hours, one day or seven days. Expired guests return to review.

Trust does not grant network access, change your firewall, replace the recorded MAC or enable availability monitoring. The Tools dot excludes ordinary private addresses. The review queue still shows them. A locally administered MAC alone cannot identify a specific device.

## Alerts and retention

Connect [ntfy](Notifications) and choose the discovery events to send. New and changed identities are grouped per sweep. Repeated failures produce one alert until a successful scan. A private address can belong to a VM or a phone. Review the exclusion setting if you need these alerts.

**Scan history** keeps 100 attempts. Failed sweeps preserve the last complete snapshot. Check the interface, permissions and subnet before retrying. Clearing the Network Watch ledger resets the baseline and unmanaged decisions. Managed preferences and scan summary history are separate. Use a full installation backup to preserve the database and encryption key.

**Monitoring → Dependencies** shows service parent relationships. Select an outage to see potential downstream impact. The preview never pauses a check or sends a notification. Edit a monitor to change its live parent.
