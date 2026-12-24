# Notifications

In v2.26.1, select **Daily summary** from the bell to see the full report. If only the heading appears, reload the dashboard after updating. You can also open the report from **Notification Centre**.

## Personal notifications in v2.26.0

Use the dashboard bell to see up to four recent events. Open **Notification Centre** for the searchable history. The server keeps the latest 500 events across the installation. Personal sign-ins are visible to the account involved. Failed sign-ins are visible to administrators.

Bell · [Light](https://ip-manager.app/screenshots/bell-light-260.png) · [Dark](https://ip-manager.app/screenshots/bell-dark-260.png) · [Mobile](https://ip-manager.app/screenshots/bell-mobile-260.png)

Open an event to mark it read. Acknowledge it to record your own review. Snooze for 15 minutes, an hour or a day to hide it from the badge until it returns. A snooze does not send a reminder through ntfy. To acknowledge an incident for everyone use **Monitoring → Incidents**.

History · [Light](https://ip-manager.app/screenshots/inbox-light-260.png) · [Dark](https://ip-manager.app/screenshots/inbox-dark-260.png) · [Mobile](https://ip-manager.app/screenshots/inbox-mobile-260.png)

**My notifications** filters the history for your account. Quiet hours pause the badge on the server clock. Shared delivery rules and ntfy continue independently. The inbox uses server events, so an outage can appear there even when the ntfy delay prevents delivery.

Preferences · [Light](https://ip-manager.app/screenshots/preferences-light-260.png) · [Dark](https://ip-manager.app/screenshots/preferences-dark-260.png) · [Mobile](https://ip-manager.app/screenshots/preferences-mobile-260.png)

Delivery rules · [Light](https://ip-manager.app/screenshots/alerts-light-250.png) · [Dark](https://ip-manager.app/screenshots/alerts-dark-250.png) · [Mobile](https://ip-manager.app/screenshots/alerts-mobile-250.png)

## Service alerts in v2.25.0

Under **Destinations**, choose a provider and expand **Message preview**. Try the one-minute camera example with **Immediately**, then **2 min**. Use **Save changes** to apply the rule. The preview does not contact your provider. **Send test notification** sends a real message.

- Existing destinations start with no delay. A new destination in the web editor starts at two minutes. Delay starts when the failure threshold is reached. The first failing check at or after the delay sends the alert. A recovery before then stays in history.
- Critical monitors can bypass the delay. Quiet hours have their own critical override. Reminders start after the first alert. A recovery normally goes only to a destination that accepted the outage. The **Recovery only** route deliberately sends just the recovery for incidents that reach the delay.
- **Group repeated outages** combines frequent interruptions from the third incident in ten minutes for a non-critical service. A parent outage also suppresses dependent alerts when the parent is marked down.
- Compact messages omit the address. Standard adds it when allowed. Detailed adds check type, UTC time and response time where available. Addresses are hidden by default. Names and the optional HTTPS link may still identify equipment. Use the URL of your IP Manager installation without credentials. The incident opens after sign-in.
- Choose daily report sections and a time on the server clock. Reports have their own schedule. Provider acceptance cannot confirm delivery to a phone.

[Light view](https://ip-manager.app/screenshots/messages-light-250.png) · [Dark view](https://ip-manager.app/screenshots/messages-dark-250.png) · [Phone](https://ip-manager.app/screenshots/messages-mobile-250.png)

Under **Discovery & delivery**, configure optional ntfy alerts for new identities, MAC changes, guest expiry and failed scans. These are separate from incident quiet hours. The last 100 saved-provider attempts include the time, kind, category and result. No message bodies or credentials appear in this history. Separate URLs are excluded. Provider acceptance cannot confirm phone receipt.

In **v2.25.0**, open **Settings → Notifications** or **Monitoring → Notifications**. Both lead here. Existing settings stay in place.

## Set up a destination

Choose a service from the menu beside the bell. You can save one destination per service. See [Monitoring](Monitoring) for the eight providers and incident rules. Saving enables monitoring delivery. A rule change keeps credentials. **Edit destination** replaces credentials, so re-enter the token if needed.

1. Choose **ntfy**. Enter a display name, the HTTPS server address without a topic, and a topic. Use a random topic on an open server.
2. For a private topic, use a dedicated account with write access only to this topic. Paste its access token in the optional token field. Keep phone credentials separate and give the subscriber read access. Check anonymous permissions on your [ntfy server](https://docs.ntfy.sh/config/).
3. Set incident filters, recovery alerts and reminders. Quiet hours and the daily summary use server time. Save the destination.
4. On iPhone, check **ntfy → Settings → Users** first. The [ntfy iOS app](https://github.com/binwiederhier/ntfy-ios/blob/6fe10b49bd6293db362f8b1ec66cc3b8eaf009cc/ntfy/Views/Settings/UserEditorView.swift) disables Save for a second user on the same server. Give the existing phone account read access to each subscribed topic. Keep publishing tokens separate. Open ntfy on the phone, tap **+**, select **Use another server** for self-hosting and enter the displayed server and topic. Subscribe. The QR code opens the web feed. It contains the subscription URL, never the bearer token. Keep it private.
5. Choose **Send test notification**. A successful result confirms provider acceptance. Check the phone for receipt.

## Application events

Select **Application events** and choose a saved destination or **Separate URL**. Select triggers and save. Sharing uses the saved credentials and leaves the separate URL available. Change this selection before disconnecting a shared provider. Incident quiet hours and repeats do not apply here. Avoid enabling duplicate device checks in both places.

### Separate ntfy URL

Use the full topic URL, for example `https://notify.example/my-topic`. For bearer authentication choose a saved destination instead.

### Webhook

Any endpoint that accepts a JSON `POST`:

```json
{
  "type": "device.offline",
  "message": "NAS (192.168.0.50) is offline",
  "meta": { "ip": "192.168.0.50", "consecutiveFailures": 2 },
  "timestamp": "2026-08-05T10:15:00.000Z",
  "source": "ip-manager"
}
```

Useful for Discord or Slack relays, n8n, Node-RED, or your own script.

---

## Testing before enabling

**Test saved settings** delivers a message using the saved destination regardless of whether notifications are switched on, so you can confirm delivery first. If nothing arrives:

- Check the URL is exactly right, including `https://`
- Confirm the server itself can reach it — the request comes from the LXC, not your browser: `curl -d "test" https://ntfy.sh/your-topic`
- Look at the service log: `journalctl -u ip-manager-api -f` shows `[notify]` lines for failures

---

## Events

| Event | Fires when |
|---|---|
| `device.offline` | A tracked device stops responding to ping |
| `device.online` | A device that was offline comes back |
| `health.down` | A service health check starts failing |
| `health.up` | A failing health check recovers |
| `domain.expiring` | A tracked domain is within 30 days of expiry |
| `backup.failed` | A scheduled cloud backup fails |
| `update.completed` | An app update finishes |
| `auth.login.failed` | A failed sign-in attempt |

Each can be switched on or off independently. By default, `device.offline`, `health.down`, `domain.expiring` and `backup.failed` are on — the four that mean something is wrong.

`auth.login.failed` is off by default. Turn it on if your instance is reachable from the internet and you want to know about attempts against it, but expect noise if it is publicly exposed.

---

## Flap protection

Pings run every 60 seconds and a single dropped packet is common, especially over wifi. Alerting on the first missed ping would be unusable.

So a device must fail **a number of consecutive cycles** before `device.offline` fires — two by default, which is roughly two minutes. Set it between 1 and 10 in Settings.

The alert fires **once**, not every cycle, and only sends again after the device has recovered and gone down a second time. Recovery sends a single `device.online` message.

Health checks have no such delay. A health check is a deliberate HTTP probe of a service you nominated, so a single failure is already meaningful.

After a server restart the first ping cycle is used purely to establish a baseline — otherwise everything that happened to be switched off would alert at once.

---

## Domain expiry

The domain refresh runs every 24 hours, and anything within 30 days of expiry raises `domain.expiring` on each pass. That makes it a daily reminder rather than a one-off you might miss.

---

## Privacy

Alerts contain device names, IP addresses, and domain names. That is inherent — an alert saying "something is offline" would be useless. But it means the destination should be one you control or trust:

- The message body goes to whatever URL you configure; IP Manager does not filter it
- Anyone who knows an unprotected topic may read alerts
- Use `https://` so the alert is encrypted in transit
- Only a signed-in user can change the destination — an API key cannot, whatever its scope, so a leaked key cannot be used to redirect your alerts

---

## Troubleshooting

**Nothing arrives, no errors in the log**
The event may not be enabled, or notifications may be off entirely. Check both, then use **Test saved settings**, which bypasses those toggles.

**`[notify] delivery failed: getaddrinfo ENOTFOUND`**
The server cannot resolve the hostname. Check DNS inside the container.

**`[notify] ntfy responded 403`**
The topic requires authentication, or your ntfy server has access control enabled.

**Too many alerts**
Raise the consecutive-cycle threshold, or turn off `device.online` so recoveries are silent.

**A device alerts every night**
Something is going to sleep. Either raise the threshold or take that device out of ping monitoring.

## Planned maintenance

From v2.18.0, **Under maintenance** suppresses device-offline notifications for that entry until you clear the flag or its optional timer expires. It does not disable unrelated alert types. See [Maintenance & Offline Filter](Maintenance-and-Offline-Filter). Network Watch remains observation-only and does not send its own alerts.
