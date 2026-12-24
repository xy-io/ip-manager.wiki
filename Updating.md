# Updating

Use Settings → Updates to install v2.26.1. This patch needs no configuration changes.

## Moving to v2.26.0

Keep a full server backup, including the database, credentials and registrar key. The inventory JSON does not contain accounts. Run the normal updater and sign back in with your existing credentials. Verify the original administrator, an existing integration key and the bell. Add users or register a passkey only if needed.

New account keys are stored separately. An older server cannot use them after a rollback. Legacy keys keep working. Keep a matching pre-upgrade backup and verify access after reverting.

## Moving to v2.25.0

Back up your installation first. Existing destinations retain immediate alerts. To delay them, open **Notifications → Destinations** and save the delay for each provider. The server keeps stored credentials. No new monitor, schedule or trust decision is created on upgrade.

Updating to v2.25.0 keeps existing trust choices. No new alert types or scan schedules are switched on automatically. Older intervals below 15 minutes are displayed at the actual minimum.

For v2.21.5 or later, use Settings → Updates or the terminal. On v2.21.4 and earlier, use the terminal with a current backup. After the first upgrade completes, run `bash /opt/ip-manager/scripts/update.sh --check`. If the runtime, checkout or shortcut is incomplete, run `bash /opt/ip-manager/scripts/update.sh` once using the new script, then repeat the check. Wait for any existing update to finish first.

**v2.25.0** · Open [Settings](Settings) and choose Updates. The latest three releases appear alongside the update controls on wide screens. Open the full GitHub release history for older versions.

No notification migration step is required. After updating, check the selected destination and event toggles before sending a test.

IP Manager can be updated via the **in-app GUI updater** or by running the **update script** directly on the server.

---

## Moving to v2.21.5

The previous updater performs this upgrade. From v2.21.5 use Settings → Updates or the terminal command below. If the older screen stays on Updating or Restarting, reload and sign in to check the installed version. Do not launch another update while the first could still be running. A standalone legacy shortcut can bypass the current script.

### Terminal upgrade and recovery

Keep a recent backup, including the SQLite database, its companion registrar key and credentials. Use a root shell on the server. An update briefly restarts IP Manager.

1. On a standard installation run `ip-manager-update`. If you have an older standalone shortcut or are unsure, run `bash /opt/ip-manager/scripts/update.sh` directly instead.
2. After a successful update run `bash /opt/ip-manager/scripts/update.sh --check`. The script that starts an upgrade keeps running until it exits. The first run from an older release may finish without the new summary.
3. If only the shortcut fails, run `bash /opt/ip-manager/scripts/update.sh --repair-wrapper` and repeat the check. Repair saves an existing regular file alongside the shortcut and replaces it atomically. It refuses symlinks and does not restart the service. Review any custom launcher before replacing it.
4. If upgrading from v2.21.2 or earlier left the default service on Node 20 or the checkout untrimmed, review local edits and service overrides first. On a standard installation run `bash /opt/ip-manager/scripts/update.sh` from the new release once and repeat the check. Stop on a failed update and review the error before retrying.

### Reading the results

The check compares the executable of the systemd main process with the expected Node binary, verifies Node 22 or newer, checks the local authentication endpoint, compares sparse checkout rules and checks required and excluded files. It also checks the shortcut against the installer. Exit code zero means all these checks passed. It does not contact registrars.

The installation size includes Git history, dependencies, application data and any private runtime. The private runtime figure is part of the total. Older checkouts can retain cached Git objects. The Node distribution includes headers for native builds. Leave them in place. Never delete the runtime or use Git clean to reclaim space.

Updates running the new script check the runtime after restart and attempt recovery on a mismatch. A later checkout or shortcut failure leaves the responding service in place and reports a failed update. Review any retained local files individually. Do not delete user-created folders.

The application uses a sparse checkout. It keeps the app, build configuration, updater, recovery and smoke scripts, licence, changelog and recent release summaries. It excludes tests, developer documentation and workflows. New installations also use a filtered single-branch clone. Existing clones retain their original fetch configuration.

Standard installations on Node 20 get an app-specific Node 22 runtime in `/opt/ip-manager/.runtime-node22`. The updater checks the SQLite binding and activates a systemd override for IP Manager only. The system `node -v` can still report 20. Verify the running service with `systemctl status ip-manager-api` and `systemctl show ip-manager-api -p ExecStart`.

If the updater reports local edits, a custom service or a custom sparse checkout, preserve those changes and review them before proceeding. Do not force a reset. A failed restart triggers recovery of the previous code, dependencies, build and service runtime. Keep the recovery directory if the updater reports a recovery failure.

## Check the current version

Check the version in **Settings → Updates** after reloading and signing in.

The latest available version is checked automatically and shown in the Settings panel with a **Update Available** banner when a newer release exists.

---

## Method 1: Browser update from v2.21.5

Preview a simulated future update in [light mode](https://ip-manager.app/screenshots/updates-light-215.png) or [dark mode](https://ip-manager.app/screenshots/updates-dark-215.png).

1. Back up the server. Open **Settings → Updates**, review the target and click **Update now** once. Use a standard systemd installation with the installed service permissions.
2. The server checks compatibility, prepares recovery files, downloads the release, builds and installs packages, restarts the API and verifies the installation. The bar counts completed stages. The stages can take different amounts of time.
3. Expand **View update log** for timestamped progress. Only selected events appear. The browser can close after the service accepts the request.
4. After a network interruption, the page tries to reconnect. Monitoring pauses after 20 consecutive connection errors or 15 minutes of polling. **Check status** resumes monitoring without requesting another update.
5. A service restart ends your browser session. Sign in again and reopen **Settings → Updates**. **Verified** means the requested version responded and passed the service, Node, checkout and shortcut checks. **Rolled back** confirms that the previous installation responded again. A separate error appears if recovery could not be confirmed.

The server retains the latest web job in `server/.update-job.json`. The updater uses the transient unit `ip-manager-web-update.service`. The stored summary covers browser requests. For a terminal update, use the terminal result and the read-only check. If the machine itself reboots, verify the installation before retrying.

---

## Method 2: Update script (CLI)

SSH into the LXC container and run:

```bash
ip-manager-update
```

This command is installed globally by the install script. It will:

1. Preserve the current build, dependencies and lockfiles.
2. Fast-forward the checkout from GitHub.
3. Install dependencies and rebuild the frontend.
4. Restart the service and check the local authentication status endpoint.
5. If installation, build or restart fails, attempt to restore the previous release and verify it responds.

The update takes 1–3 minutes depending on connection speed.

---

## What the update preserves

- ✅ All your IP entries, networks, tags, notes
- ✅ Domain Tracker data, registrar account links and the database’s companion `.registrar-key` file
- ✅ Your credentials — `credentials.env` is gitignored, and the update script snapshots it before pulling and restores it if git removes it
- ✅ App settings and Proxmox configuration
- ✅ The SQLite database (`server/ip-manager.db` is never tracked by git)

---

## Before updating

It's good practice to [create a backup](Backup-and-Restore) before updating, especially for major version bumps.

---

## Verifying an update

From v2.0.2 the repo includes a read-only smoke test that checks authentication, every API route, the status caches, and the Home Assistant API in one run:

```bash
cd /opt/ip-manager
SMOKE_USER=yourname SMOKE_PASS='yourpassword' node scripts/smoke-test.cjs
```

Run it **before and after** an update and compare. Anything that passed before and fails afterwards is a regression worth reporting. See [Testing](Testing) for details.

---

## Never use `git pull` directly

Always update with `ip-manager-update`. Running `git pull`, `git reset --hard` or `git checkout` by hand in `/opt/ip-manager` can delete `credentials.env`, locking you out of the app — the update script exists precisely to protect against that.

If a manual git command has already left you locked out, the server generates fresh credentials on its next restart and logs them:

```bash
systemctl restart ip-manager-api
journalctl -u ip-manager-api | grep -A5 "initial credentials"
```

---

## If an update fails

The updater saves the previous build and dependencies before pulling. If an install, build or restart fails, it attempts recovery and checks that the service responds. If recovery fails, the error identifies the directory containing the saved files.

To see what happened:

```bash
journalctl -u ip-manager-api -n 100 --no-pager
cat /opt/ip-manager/server/.update-result.json
```

---

## Migrating from older versions

### Upgrading from pre-v1.29 (before secure-by-default)

If your install was set up before v1.29, your `credentials.env` file may be empty or tracked by git. The update script handles this automatically:

- If `credentials.env` is tracked by git, it is un-tracked before pulling (so git doesn't conflict with it)
- If no usable file or environment credentials exist, the server generates fresh credentials and logs them. Legacy `admin`/`admin` credentials, when present, trigger the mandatory password change.

### Nginx timeout (pre-v1.28)

Older installs had Nginx configured with a 30-second proxy timeout, which could cause the GUI updater to appear to hang. The update script patches this to 300 seconds automatically.

---

## Troubleshooting updates

**Update appears to hang in the GUI**
- The update may still be running in the background — check via CLI: `journalctl -u ip-manager-api -f`
- For a job started on v2.21.5 or later check `systemctl status ip-manager-web-update.service` and `journalctl -u ip-manager-web-update.service -n 50 --no-pager`. A completed transient unit may already have disappeared. Check the running installation before retrying. Never start a second updater just because the tab disconnected.

**Service won't start after update**
```bash
journalctl -u ip-manager-api -n 50 --no-pager
```
This shows the last 50 lines of service logs. Common causes: missing dependency, port conflict, syntax error in a config file.

**Need to return to an older release?**

Use a known-good container backup or investigate the updater’s automatic rollback first. Do not use a bare `git checkout` as a recovery procedure: it can leave dependencies, database state and credentials inconsistent. See [Backup & Restore](Backup-and-Restore).

## See what changed

From v2.14.0, an established installation can show release summaries after an update. Use **Settings → Updates → Show what's new** to revisit them. Summaries can be disabled and enabled again there. See [What's New](Whats-New).
