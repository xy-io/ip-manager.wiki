# Monitoring

Check settings · [Light](https://ip-manager.app/screenshots/profile-light-250.png) · [Dark](https://ip-manager.app/screenshots/profile-dark-250.png) · [Mobile](https://ip-manager.app/screenshots/profile-mobile-250.png)

## Check profiles and maintenance

In **Service editor**, choose Sensitive (30 seconds, two failures), Standard (60 seconds, three) or Tolerant (120 seconds, five). Adjust values before saving. A successful check above the optional response threshold counts as available. Repeated slow results can open an incident. Heartbeats have no latency threshold.

Expand **Maintenance windows**, enter local start and end times, choose weekly repetition if needed, then **Add window** and **Save monitor**. Weekly windows repeat every seven days in UTC. Local times may shift when the clocks change. During maintenance the server keeps checking and recording results but pauses incident notifications. Remove a window and save to cancel it.

Review **Service history** for availability and mean response over the selected period. Incident duration starts at the failure threshold. See [notification settings](Notifications) for delivery rules.

Service history · [Light](https://ip-manager.app/screenshots/health-light-250.png) · [Dark](https://ip-manager.app/screenshots/health-dark-250.png) · [Mobile](https://ip-manager.app/screenshots/health-mobile-250.png)

Choose **Device trust** for the [review queue](Discovery) and **Dependencies** to simulate an outage. Only changing a service parent in the editor changes live grouping.

**v2.25.0** · The sidebar and mobile menu follow the [Settings](Settings) layout. Use Dashboard to exit. Notifications uses the same destinations and controls from either entry point.

Use the destination selector for incident rules and **Application events** for independent alerts such as backup failures. Choose a saved provider there to share its credentials.

From v2.22.0 open **Monitoring** above the IP cards on a server installation. Nothing runs until you choose a device profile or enable a service. Browser storage mode has no background scheduler. Closing the browser does not stop checks.

## Start with one device

1. Select **Network Watch** inside Monitoring. Search your inventory by name or IP. Use **Tools → Network Watch** to discover and add devices first.
2. Open **Manage**. Choose **Always on** for servers, **Intermittent** for devices that sleep or **Ignore** to skip device checks. Choose the interval and number of failures. Save your preferences. Trust is an independent review flag. It does not grant network access.
3. Add a service monitor. A NAS can respond to ping while its media service returns an error. Give each service its own name, interval and failure threshold. Select a parent to suppress duplicate alerts during a shared outage. Run a check before enabling it.
4. Choose **Notifications** inside Monitoring and configure a destination. Use **Send test notification** to send a real message. Confirm receipt before relying on alerts.
5. Open **Service history** to review observations and follow an outage into **Incidents**. Acknowledgement stops reminders. Silence lasts one hour in the web app. Resuming does not clear an acknowledgement. A successful check closes the incident. Maintenance keeps recording results and suppresses alerts.

Policies follow the network, address and recorded MAC. Recheck associations after changing an IP, network or MAC. A missing inventory match produces an unknown result. Existing Settings → Notifications continues to handle the original application events. Review both configurations to avoid overlapping alerts.

## Check types

- HTTP and HTTPS accept 2xx responses without following redirects. Use a URL without credentials, fragments or query parameters. Keyword checks look for exact text. JSON checks use a dotted path and value such as `data.status=ready`. The response body limit for matching is 512 KiB.
- Ping uses fping. TCP checks a port on the linked address. DNS asks the linked DNS server for an A record. TLS checks a trusted certificate on port 443 and the minimum days remaining.
- Heartbeat shows a one-time bearer token when created. Send an HTTPS POST to the displayed path with the Authorization header before each interval expires. Recreate the check if you lose the token.
- Docker checks are disabled unless the operator sets `IP_MANAGER_DOCKER_CHECKS=1` for the service and provides a working local Docker CLI with appropriate access. Only use this on an installation already authorised to inspect containers.

Choose 30 seconds to 24 hours and 1–20 consecutive failures. The server schedules batches of up to 24 due monitors with four concurrent checks. Long checks or large inventories may delay a cycle. History keeps individual checks for seven days and hourly totals for up to a year. Uptime counts successful observations divided by successful and failed observations. Unknown observations are excluded. No data means the service has no measured uptime.

## Connect ntfy

1. Under **Monitoring → Notifications**, choose **ntfy** and either **Self-hosted** or **ntfy.sh**.
2. For self-hosting, enter an HTTPS server address without the topic. Enter a private topic and its publish token where required. Subscribe to the same topic in your ntfy client. A public topic can expose alert contents.
3. Choose all incidents, critical checks or recoveries. Set reminder minutes, recovery messages, quiet hours and critical exceptions. The daily report defaults to 08:00. Report time and quiet hours follow the server clock.
4. Save and send a test. An accepted test means the provider accepted the request. Check the receiving device as well. Native IP Manager push is separate.

One destination per provider is supported. Other options are Gotify, Pushover, Telegram, Discord, webhook, SMTP with TLS on port 465 and Home Assistant notify. Each destination has its own rules. The webhook posts JSON with message and urgent fields. Delivery is best effort. Check the last result when troubleshooting.

## Share selected services

Status pages are private until published. Choose individual services, give each a public alias, review the title and maintenance notice and confirm publication. Visitors see the aliases and states, title and notice. Never put private data in those fields. A link only works where the installation is reachable. Unpublishing invalidates the link.

## Import from Uptime Kuma

Use a JSON export with a monitorList or monitors array, up to 200 monitors and 2 MB. Review HTTP(S), keyword, TCP port and ping checks with a unique inventory IP match. Hostnames, unsupported checks, authentication and custom requests may need manual setup. Do not import sensitive URLs. Review duplicates, select matches and commit within ten minutes. Monitors start paused. Re-enter settings, test alerts and compare both systems before retiring another monitor. No Kuma database, notification accounts or history are migrated.

## Backups and access

Back up the full SQLite database and its matching .registrar-key securely. The normal inventory JSON export excludes these settings and history. Browser sessions administer destinations, pages, service checks and imports. Read keys can inspect the monitoring snapshot and history. Write keys can update device policies and acknowledge or silence incidents using a revision. See [API](API) and [Updating](Updating).
