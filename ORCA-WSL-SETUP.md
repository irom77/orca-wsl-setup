# Orca remote runtime on WSL

Notes for the Orca Linux runtime used by the Orca client on Windows.

## Installation details

- Orca site: <https://www.onorca.dev/>
- WSL distro: Ubuntu
- Orca CLI: `~/.local/bin/orca-ide`
- Orca profile: `~/.config/orca`
- Runtime: Electron
- Windows Orca client version at last check: `1.4.320`
- WSL Orca CLI version at last check: `1.4.320`
- Tailscale address: private; use the current address shown by `tailscale status --self`.
- Runtime port: `6768`

The Windows client version above is the last version verified on this machine, not a live value. To check the installed Windows version from PowerShell:

```powershell
Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*', 'HKLM:\Software\Microsoft\Windows\CurrentVersion\Uninstall\*' |
  Where-Object { $_.DisplayName -eq 'Orca' } |
  Select-Object -ExpandProperty DisplayVersion
```

When the Windows client changes, update its version here. The WSL CLI version is separate; check it in Ubuntu with `~/.local/bin/orca-ide --version`.

The Windows client is paired to this runtime already. The pairing URL contains a device token and should be treated like a password. Do not put the URL, token, or other pairing secrets in this document, shell history, or shared logs. The service uses `--no-pairing`, so a normal restart does not create a new pairing offer.

The Orca Mobile companion is paired through Orca Relay. Mobile pairing is separate from the Windows client's runtime pairing. Do not record mobile pairing links or tokens here. Mobile successfully opened this WSL workspace after the WSL runtime was updated to match the Windows client at version `1.4.240`.

## Managed service

The runtime is run as a systemd **user** service at:

```text
~/.config/systemd/user/orca-server.service
```

The unit starts the Electron runtime in a headless display and a private D-Bus session:

```text
/usr/bin/dbus-run-session -- /usr/bin/xvfb-run -a \
  %h/.local/bin/orca-ide serve \
  --port 6768 --no-pairing --json
```

Useful controls (run as user `irom`, without `sudo`):

```bash
systemctl --user status orca-server.service --no-pager
systemctl --user restart orca-server.service
systemctl --user stop orca-server.service
systemctl --user start orca-server.service
journalctl --user -u orca-server.service -n 50 --no-pager
journalctl --user -u orca-server.service -f
```

The service is enabled and the user has lingering enabled. On this machine it starts when the WSL distro starts. After a full Windows reboot, launch Ubuntu WSL at least once if it did not start automatically.

## Health checks

Run these in Ubuntu WSL:

```bash
systemctl --user is-active orca-server.service
ss -ltnp '( sport = :6768 )'
curl -sS --max-time 3 http://localhost:6768/ -o /dev/null \
  -w 'HTTP status: %{http_code}\n'
tailscale status --self
```

Expected signs of a healthy runtime:

- `systemctl --user is-active` prints `active`.
- `ss` shows Orca listening on port `6768` on all interfaces.
- The local HTTP probe returns `200`.
- Tailscale shows this Ubuntu node at its current Tailscale address.

The service's ready event may advertise localhost even while the socket is bound on all interfaces. If the client still cannot connect while the local probe works, check Tailscale connectivity and whether the Windows client is using its saved pairing endpoint.

## Troubleshooting: “Remote runtime disconnected”

Check in this order:

1. **Is the WSL distro running?** Open Ubuntu from Windows. WSL does not always start the distro automatically after a full Windows reboot.
2. **Is the service active?** Run `systemctl --user status orca-server.service --no-pager -l`.
3. **Is port 6768 listening?** Run `ss -ltnp '( sport = :6768 )'`.
4. **Does Orca answer locally?** Run the `curl` health check above.
5. **Is Tailscale connected?** Check `tailscale status --self`; from Ubuntu, `tailscale ping zenbook` has reached the Windows peer on this machine. If it reports `peer's node key has expired`, see [Tailscale node key expired](#tailscale-node-key-expired).
6. **Inspect recent logs:** `journalctl --user -u orca-server.service -n 50 --no-pager`.

### Tailscale node key expired

On Nov 1, 2026, the Windows client could not reconnect even though the WSL runtime was healthy (service active, port `6768` listening, HTTP `200` locally and on the Tailscale address). The cause was an expired Tailscale node key on the Windows peer; the iPad and `irom-SEi` keys expired the same day. The WSL node's own key was still valid.

Symptoms from Ubuntu:

```bash
tailscale ping zenbook          # "peer's node key has expired"
tailscale status --json | python3 -c 'import json,sys;d=json.load(sys.stdin);[print(p["HostName"],p.get("KeyExpiry"),p.get("Expired")) for p in d["Peer"].values()]'
```

On Windows, `tailscale status` printed `Logged out.` The tray app (`tailscale-ipn.exe`) was already running but appeared not to open; its icon can be hidden in the system-tray overflow. If the app will not open, start the login from the CLI instead (from Ubuntu via WSL interop or from PowerShell):

```bash
powershell.exe -NoProfile -Command '& "C:\Program Files\Tailscale\tailscale.exe" login'
```

Open the printed `login.tailscale.com` URL and sign in with the usual account. Treat the URL as short-lived and private; do not record it here. Then verify:

```bash
tailscale ping zenbook
powershell.exe -NoProfile -Command "(Test-NetConnection -ComputerName $(tailscale ip -4) -Port 6768 -WarningAction SilentlyContinue).TcpTestSucceeded"
ss -tn '( sport = :6768 )'      # established connections mean the client reconnected
```

The Windows client reconnected without pairing again. Re-authenticate other expired devices (such as the iPad for Orca Mobile) the same way in their Tailscale apps. To prevent recurrence, disable key expiry for these machines in the Tailscale admin console (Machines → ⋯ → Disable key expiry).

### Orca Mobile says to update Orca on Ubuntu WSL

The mobile app and Orca host use a versioned protocol. If the host is too old, Mobile blocks access and asks you to update Orca on the computer. Check the WSL install with `~/.local/bin/orca-ide --version`; do not rely on the Windows client version as a proxy. After updating and restarting the service, refresh the host in Orca Mobile. If the warning remains, Orca's [mobile troubleshooting guidance](https://www.onorca.dev/docs/mobile) says to remove the host and pair it again.

On Oct 25, 2026, the WSL runtime was updated from `1.4.227` to `1.4.240`, matching the Windows client. The existing mobile Relay pairing and Orca profile were preserved.

Confirmed: after that update, Orca Mobile opened the WSL workspace successfully. Keep the Windows client and WSL runtime on the same Orca version; verify the installed Windows version before updating WSL.

### Orca Mobile shows the host as disconnected or “Zenbook is offline”

The iPhone connects to `Zenbook` through Orca Relay. The Windows client can still open WSL workspaces over Tailscale after losing its Orca Cloud session. The iPhone does not use Tailscale in this setup.

**Check the Windows sign-in before removing the mobile pairing.**

1. Open Orca on Windows and go to **Settings → Account**. Sign in with the same Orca account used on the iPhone. If Windows already shows that account as signed in, sign out and back in.
2. Reopen Orca Mobile, refresh `Zenbook`, and open a WSL workspace to verify recovery.
3. If the host stays offline, run the [WSL health checks](#health-checks) and compare the installed Windows and WSL versions.
4. If those checks pass and the host remains offline, remove the host in Orca Mobile and pair it again from Windows.

On Dec 17, 2026, restarting Windows Orca left `Zenbook` offline on the iPhone. The Windows profile was still linked to the account, but its saved session file (`%APPDATA%\orca\profiles\local-default\account-session.json.enc`) was missing. Signing back in on Windows restored mobile access. The reason the session disappeared is unknown.

On Nov 27, 2026, a similar outage cleared after a few minutes without intervention. The cause of that incident remains unknown.

To see when each paired device last connected without printing tokens:

```bash
python3 -c 'import json,datetime;[print(d["scope"],d.get("name"),datetime.datetime.fromtimestamp(d["lastSeenAt"]/1000)) for d in json.load(open("/home/irom/.config/orca/orca-devices.json"))]'
```

`orca-devices.json` holds device tokens and phone keys; never copy its raw contents into this repository or logs. On Nov 27, 2026, two `mobile`-scope devices were registered: one was active that day, and the other had not been seen since Oct 25, 2026 (possibly an unused pairing).

### Orca Mobile says “Tabs are taking longer than expected”

The phone connects, but the tab list never arrives. One cause is a low MTU on the WSL `eth0` interface: small messages get through, while full-size Tailscale packets between WSL and Windows are dropped. The service, port, and local HTTP checks all still look healthy.

Check from Ubuntu:

```bash
cat /sys/class/net/eth0/mtu                                   # 1280 is too small; 1500 works
ping -M do -c 4 -s 1000 "$(tailscale ip -4 zenbook)"          # small packets
ping -M do -c 4 -s 1252 "$(tailscale ip -4 zenbook)"          # full-size packets
ss -tno state established '( sport = :6768 )'                 # stuck Send-Q and growing backoff timers
```

If the small ping works and the full-size ping loses everything, raise the MTU from PowerShell on Windows. This does not restart WSL or Orca:

```powershell
wsl.exe -u root ip link set dev eth0 mtu 1500
```

Repeat the full-size ping, then tap **Retry** in Orca Mobile. The setting does not survive a WSL restart.

To apply it at every WSL start, install the system service from this repository (run from the repository root):

```bash
sudo install -m 644 systemd/wsl-eth0-mtu.service /etc/systemd/system/ && sudo systemctl daemon-reload && sudo systemctl enable --now wsl-eth0-mtu.service
```

Check it with `systemctl status wsl-eth0-mtu.service --no-pager`. It runs once per start, so it does not correct a change made while WSL is running; `sudo systemctl restart wsl-eth0-mtu.service` reapplies it.

Tailscale's tunnel MTU is 1280, and encryption adds about 60 bytes, so `eth0` must be larger than 1280. What set it to 1280 is not confirmed. NordVPN on Windows is a suspect: its services were running, and Tailscale briefly used what appeared to be its address on Dec 28, 2026.

### Orca shows Claude “Needs sign-in” for Ubuntu WSL

**Settings → AI Provider Accounts** shows “The Claude login for Ubuntu WSL needs a fresh sign-in.” The **System default** entry uses the Claude Code login inside WSL, so sign in there. The **+** button is only for adding extra accounts.

1. In an Ubuntu terminal, check the login, sign in, and check again:

   ```bash
   claude auth status    # "loggedIn": false means the login is missing or expired
   claude auth login
   claude auth status    # should now show "loggedIn": true
   ```

   Treat the sign-in URL and code as private; do not record them here.
2. In Orca, select **Ubuntu WSL** at the top right of the accounts page and click the refresh icon next to the search box. The badge can stay after a successful login.
3. If the badge remains, quit and reopen Orca on Windows.
4. As a last resort, save your work and run `systemctl --user restart orca-server.service` from an Ubuntu terminal outside Orca. This may interrupt running Orca terminals and agents.

If an already open Claude session reports an authentication error, run `/login` in it or restart it.

On Dec 23, 2026, the badge remained immediately after a successful `claude auth login`, then cleared without restarting the WSL runtime.

### Orca cannot import Chrome cookies on Windows

Orca's built-in browser keeps its own sessions, so a site that is signed in in Chrome can still ask for sign-in in Orca. Importing cookies directly from Chrome can fail in two stages:

1. **“Could not copy Google Chrome cookies database. Try closing Google Chrome first.”** Chrome is still running and has the cookie database locked. Close every Chrome window, then check for leftover processes in PowerShell:

   ```powershell
   Get-Process chrome -ErrorAction SilentlyContinue
   ```

   If any remain, save your work and run `taskkill /F /IM chrome.exe /T`, which force-closes all Chrome windows. Then select **Retry** in Orca.

2. **“N cookies couldn't be decrypted.”** Retrying or closing Chrome again is unlikely to help. Current Chrome versions on Windows protect cookies with app-bound encryption, which Orca detects but cannot decrypt. See [Orca issue #13192](https://github.com/stablyai/orca/issues/13192).

Use one of these instead:

- **Sign in inside Orca (preferred).** If the site emails a sign-in link, request it from the Orca tab, copy the link address from the email, and paste it into that tab. Clicking the link opens it in the default browser instead.
- **Import one site's cookies from a file.** This works only for sites that keep their session in cookies, and some sites may still require a new sign-in.
  1. In Chrome, open the signed-in site and export its cookies as JSON with an extension such as Cookie-Editor.
  2. Save the JSON to a file outside this repository.
  3. In Orca's cookie import menu, choose **From File…**, select the file, and reload the site.
  4. Delete the file and clear the clipboard. Treat exported cookies as credentials: anyone who has them can use the session until it expires. Never commit or share them.

On Dec 24, 2026, with Windows Orca `1.4.320` and Chrome `159`, the first error occurred while Chrome was running. The next attempt read the database but reported 3389 cookies that could not be decrypted. The file import had not been tested when this was written.

### WSL crashes or restarts repeatedly

On Nov 28, 2026, the Ubuntu WSL VM restarted seven times between about 08:00 and 08:52 (see `journalctl --list-boots`), and the laptop was rebooted too. Orca was the suspect. At the time the Windows client had just been updated to `1.4.281` while the WSL runtime was still on `1.4.240`. The WSL runtime was then updated to `1.4.281` (see [Update the manually extracted Linux AppImage](#update-the-manually-extracted-linux-appimage)).

The WSL memory limit in `%USERPROFILE%\.wslconfig` at that time:

```ini
[wsl2]
memory=8GB
swap=4GB

[experimental]
autoMemoryReclaim=gradual
```

Facts recorded after the restarts: WSL `2.1.5.0`, kernel `5.15.146.1-2`. The current boot's kernel log had no OOM-killer entries. After the update, `orca-server.service` used about 600 MB. Total VM use was about 3.5 GB, mostly from several Claude Code and Codex sessions, each running its own Playwright and Context7 MCP processes. The root cause of the restarts was not confirmed.

If it happens again, gather evidence before changing settings:

```bash
journalctl --list-boots --no-pager | tail
journalctl -b -1 -k --no-pager | tail -40                 # end of the previous boot's kernel log
journalctl -b -1 --no-pager | grep -iE 'oom|killed process'
systemctl --user show orca-server.service -p MemoryCurrent
free -m
```

Also check the Windows side: Event Viewer for Hyper-V or WSL errors, and `wsl --version`. WSL `2.1.5.0` is old; `wsl --update` is worth trying if restarts continue.

### If `systemctl --user` says “Failed to connect to bus”

This happened on Oct 24, 2026. The user manager `user@1000.service` had been killed, leaving the user D-Bus socket behind but refusing connections. The Orca service unit itself was intact. From the Ubuntu shell, restore the user manager, then start Orca:

```bash
sudo systemctl reset-failed user@1000.service
sudo systemctl start user@1000.service

systemctl --user enable --now orca-server.service
systemctl --user status orca-server.service --no-pager -l
```

The `sudo` commands prompt for the Ubuntu password. Then allow a few seconds for the Electron runtime to initialize before checking the port:

```bash
ss -ltnp '( sport = :6768 )'
curl -sS --max-time 3 http://localhost:6768/ -o /dev/null \
  -w 'HTTP status: %{http_code}\n'
```

If starting the user manager fails again, inspect `systemctl status user@1000.service --no-pager -l` and `journalctl -u user@1000.service -n 50 --no-pager`.

### If the service is active but port 6768 is not listening

An `active (running)` status captured immediately after starting can precede Orca's listener initialization. Wait a few seconds, then recheck the service, listener, and log:

```bash
sleep 3
systemctl --user status orca-server.service --no-pager -l
ss -ltnp '( sport = :6768 )'
journalctl --user -u orca-server.service -n 50 --no-pager
```

Look for the JSON `orca_server_ready` event. If it does not appear, check for errors in the service log and restart the service once.

### Tailscale connmark warning

The WSL Tailscale status once reported that iptables did not support `CONNMARK` options (`--nfmask` / `--ctmask`). At that time the node still had its expected Tailscale address, and later a ping to the Windows peer succeeded. Treat this warning as a separate networking issue if Orca listens locally but Windows cannot reach it; confirm current status before changing firewall or kernel settings.

## Manual runtime commands

The systemd service is preferred for normal operation. For a foreground pairing offer or temporary diagnosis, the previously used command was:

```bash
ORCA_SERVE_RUNTIME=electron ~/.local/bin/orca-ide serve \
  --port 6768 --pairing-address "$(tailscale ip -4)" --json
```

This can print a pairing URL with a device token. Handle its output as a secret. Avoid starting a manual server while the service is running, since both need port 6768. Do not disable `--no-pairing` on the managed service just to restart it; use the manual command only when a new pairing offer is actually needed.

## Update the manually extracted Linux AppImage

This WSL install runs the AppImage extracted into `~/.local/opt/orca-app/squashfs-root`; `~/.local/bin/orca-ide` points into that directory. Updating only the downloaded AppImage file does not update the running service. Download the current `orca-linux.AppImage` from the [official Orca GitHub release](https://github.com/stablyai/orca/releases), verify it against the release's `latest-linux.yml` SHA-512 metadata, and extract it in a temporary directory:

```bash
chmod +x ./orca-linux.AppImage
mkdir -p /tmp/orca-app-update
cd /tmp/orca-app-update
/path/to/orca-linux.AppImage --appimage-extract
```

After confirming the extracted CLI reports the intended version, stop the service, preserve the old extracted tree, move the new `squashfs-root` into place, and restart:

```bash
systemctl --user stop orca-server.service
backup="$HOME/.local/opt/orca-app/squashfs-root.$(date +%Y%m%d-%H%M%S)"
mv -T ~/.local/opt/orca-app/squashfs-root "$backup"
mv /tmp/orca-app-update/squashfs-root ~/.local/opt/orca-app/squashfs-root
systemctl --user start orca-server.service
~/.local/bin/orca-ide --version
```

Verify the listener and local HTTP probe using the health checks above. Keep the previous tree until the Windows and mobile clients reconnect; to roll back, stop the service, move the new tree aside, restore `squashfs-root.previous` to `squashfs-root`, and start the service.

## Start coding assistants from Orca

Run these commands in an Orca terminal opened in the desired WSL project or worktree. Authenticate Claude Code first if it has not been authenticated in this WSL environment.

### Claude Code

```bash
claude auth login
claude --dangerously-skip-permissions --remote-control
```

### Codex CLI

```bash
codex --yolo --sandbox danger-full-access
```

### Gemini CLI

```bash
gemini --model gemini-3.8-flash
```

## Last recovery record

On Dec 29, 2026, Orca Mobile connected but showed “Tabs are taking longer than expected.” WSL `eth0` had an MTU of 1280, so full-size Tailscale packets were lost in both directions. Setting it to 1500 restored them without restarting WSL or Orca, and the user confirmed that tabs loaded. Windows and WSL were both on `1.4.320`. See [Orca Mobile says “Tabs are taking longer than expected”](#orca-mobile-says-tabs-are-taking-longer-than-expected).

On Dec 23, 2026, Orca showed Claude as “Needs sign-in” for Ubuntu WSL because the WSL Claude Code login had expired. Running `claude auth login` in WSL restored it, and the badge cleared without restarting the runtime. See [Orca shows Claude “Needs sign-in”](#orca-shows-claude-needs-sign-in-for-ubuntu-wsl).

On Dec 23, 2026, the WSL runtime was updated from `1.4.314` to match Windows Orca `1.4.320`. The AppImage passed the release SHA-512 check. After restart, both versions were verified, the service was active, port `6768` was listening on all interfaces, local HTTP returned `200`, and Windows Orca had established connections to port `6768`. The rollback copy is `~/.local/opt/orca-app/squashfs-root.1.4.314`.

On Dec 18, 2026, the WSL runtime was updated from `1.4.281` to match Windows Orca `1.4.314`. The AppImage passed the release SHA-512 check. After restart, the service was active, port `6768` was listening, local HTTP returned `200`, and Windows Orca reconnected. The user confirmed that Orca Mobile also connected successfully. The rollback copy is `~/.local/opt/orca-app/squashfs-root.1.4.281`.

On Dec 17, 2026, signing back into Orca on Windows restored iPhone access to `Zenbook` without restarting WSL or pairing again. The Windows client and WSL runtime were both on `1.4.281`, and the WSL runtime returned HTTP `200`. See [Orca Mobile shows the host as disconnected](#orca-mobile-shows-the-host-as-disconnected-or-zenbook-is-offline).

On Nov 28, 2026, after repeated WSL restarts, the WSL runtime was updated from `1.4.240` to `1.4.281` to match the newly updated Windows client. The SHA-512 of the AppImage matched `latest-linux.yml`. The old tree was kept as `squashfs-root.previous`. After the update the service was active, port `6768` was listening, and local HTTP returned `200`. See [WSL crashes or restarts repeatedly](#wsl-crashes-or-restarts-repeatedly).

On Nov 27, 2026, Orca Mobile on the iPhone briefly showed `Zenbook` as offline and then recovered by itself. The WSL runtime was healthy throughout and needed no changes. See [Orca Mobile shows the host as disconnected](#orca-mobile-shows-the-host-as-disconnected-or-zenbook-is-offline).

On Nov 1, 2026, the Windows client could not reconnect because the Windows Tailscale node key had expired and the node was logged out. Logging in again with `tailscale.exe login` restored connectivity; the WSL runtime needed no changes. See [Tailscale node key expired](#tailscale-node-key-expired).

On Oct 25, 2026, the Windows client showed “Remote runtime disconnected.” The Orca service had stopped listening after the systemd user manager was killed on Oct 24. Starting `user@1000.service` restored the user D-Bus; enabling and starting `orca-server.service` brought Orca back. Verification succeeded with an active service, a listener on all interfaces at port `6768`, HTTP `200` on localhost, and a successful Tailscale ping to the Windows peer. The Windows client then reconnected without pairing again.

Update this record when the service setup, address, Orca version, or recovery steps change. Never add the pairing URL or token.
