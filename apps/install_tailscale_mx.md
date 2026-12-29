This script automates the entire Tailscale setup—repository install, SysVinit daemon creation, subnet route acceptance, non-root operator permissions, and KDE Plasma system tray autostart—so you can drop it into a USB drive or a GitHub post-install workflow whenever you reimage MX Linux 25.4 or future releases.

## Automated Setup Script (`install_tailscale_mx.sh`)

Save the following script as `install_tailscale_mx.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

# ==============================================================================
# Automated Tailscale Installer for MX Linux (SysVinit & systemd compatible)
#
# Run as your normal desktop user (NOT with sudo):
#   bash install_tailscale_mx.sh
#
# Optional hands-free login with a Tailscale auth key:
#   bash install_tailscale_mx.sh tskey-auth-xxxxxxxxxxxx
# ==============================================================================

AUTH_KEY="${1:-${TS_AUTHKEY:-}}"

if [[ "$(id -u)" -eq 0 ]]; then
    echo "Error: Run this script as your normal user, not with sudo."
    echo "It will prompt for your sudo password when needed."
    exit 1
fi

TARGET_USER="$(id -un)"

echo "==> Requesting sudo privileges..."
sudo -v

# Keep sudo session alive until the script exits
while true; do sudo -n true; sleep 60; kill -0 "$$" || exit; done 2>/dev/null &

echo "==> Installing prerequisites (curl + Wayland/X11 clipboard tools)..."
sudo apt-get update -qq
sudo apt-get install -y curl wl-clipboard xclip

echo "==> Installing Tailscale from official repository..."
curl -fsSL https://tailscale.com/install.sh | sh

echo "==> Configuring tailscaled background service..."
if [[ -d /run/systemd/system ]]; then
    echo "    Detected systemd — enabling tailscaled.service..."
    sudo systemctl enable --now tailscaled
else
    echo "    Detected SysVinit — creating /etc/init.d/tailscaled..."
    sudo tee /etc/init.d/tailscaled > /dev/null << 'EOF'
#!/bin/sh
### BEGIN INIT INFO
# Provides:          tailscaled
# Required-Start:    $network $remote_fs $syslog
# Required-Stop:     $network $remote_fs $syslog
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: Tailscale node agent
# Description:       Starts and stops the Tailscale background daemon.
### END INIT INFO

PATH=/sbin:/usr/sbin:/bin:/usr/bin
NAME=tailscaled
DAEMON=/usr/sbin/tailscaled
PIDFILE=/run/tailscaled.pid

[ -x "$DAEMON" ] || exit 0
[ -r /etc/default/tailscaled ] && . /etc/default/tailscaled

PORT="${PORT:-41641}"
DAEMON_ARGS="--state=/var/lib/tailscale/tailscaled.state --socket=/run/tailscale/tailscaled.sock --port=${PORT} ${FLAGS}"

. /lib/lsb/init-functions

do_start() {
    if start-stop-daemon --status --pidfile "$PIDFILE" --exec "$DAEMON" >/dev/null 2>&1; then
        return 0
    fi
    mkdir -p /var/lib/tailscale /run/tailscale
    "$DAEMON" --cleanup >/dev/null 2>&1 || true
    start-stop-daemon --start --quiet --oknodo --background --make-pidfile \
        --pidfile "$PIDFILE" --exec "$DAEMON" -- $DAEMON_ARGS
}

do_stop() {
    start-stop-daemon --stop --quiet --retry=TERM/30/KILL/5 \
        --pidfile "$PIDFILE" --exec "$DAEMON"
    rm -f "$PIDFILE"
    "$DAEMON" --cleanup >/dev/null 2>&1 || true
}

case "$1" in
    start)
        log_daemon_msg "Starting Tailscale daemon" "$NAME"
        do_start
        log_end_msg $?
        ;;
    stop)
        log_daemon_msg "Stopping Tailscale daemon" "$NAME"
        do_stop
        log_end_msg $?
        ;;
    restart|force-reload)
        log_daemon_msg "Restarting Tailscale daemon" "$NAME"
        do_stop
        do_start
        log_end_msg $?
        ;;
    status)
        status_of_proc -p "$PIDFILE" "$DAEMON" "$NAME" && exit 0 || exit $?
        ;;
    *)
        echo "Usage: $0 {start|stop|restart|force-reload|status}" >&2
        exit 3
        ;;
esac
EOF

    sudo chmod +x /etc/init.d/tailscaled
    sudo sh -n /etc/init.d/tailscaled
    sudo update-rc.d tailscaled defaults
    sudo service tailscaled restart
fi

echo "==> Waiting for tailscaled socket..."
for _ in $(seq 1 15); do
    [[ -S /run/tailscale/tailscaled.sock ]] && break
    sleep 1
done

if [[ ! -S /run/tailscale/tailscaled.sock ]]; then
    echo "Error: tailscaled socket did not appear. Check 'sudo service tailscaled status'."
    exit 1
fi

echo "==> Connecting Tailscale (--accept-routes & --operator=$TARGET_USER)..."
UP_ARGS=(--accept-routes --operator="$TARGET_USER")
if [[ -n "$AUTH_KEY" ]]; then
    UP_ARGS+=(--authkey="$AUTH_KEY")
fi
sudo tailscale up "${UP_ARGS[@]}"

echo "==> Enabling Tailscale system tray auto-start..."
tailscale configure systray --enable-startup=freedesktop

# Launch systray immediately if running in a GUI desktop session
if [[ -n "${DISPLAY:-}" || -n "${WAYLAND_DISPLAY:-}" ]]; then
    pkill -u "$TARGET_USER" -f "(^|/)tailscale systray" 2>/dev/null || true
    nohup tailscale systray >/dev/null 2>&1 &
    disown
fi

echo ""
echo "=========================================="
echo " Tailscale setup complete!"
echo " Tailscale IP  : $(tailscale ip -4 2>/dev/null || echo 'pending')"
echo " Operator      : $TARGET_USER"
echo " Subnet Routes : Enabled (--accept-routes)"
echo " Systray       : Enabled on login"
echo "=========================================="
ip route show table 52 || true

```

## How to Run It After a Fresh Reimage

1. **Make it executable and run it as your regular user** (not `sudo`, since `tailscale systray` fails if run as root):
```bash
chmod +x install_tailscale_mx.sh
./install_tailscale_mx.sh

```


2. **If you host it on GitHub**, download and execute it as a local file rather than piping directly to `bash` so the `sudo` password prompt reads cleanly from your terminal:
```bash
curl -fsSL https://raw.githubusercontent.com/<user>/<repo>/main/install_tailscale_mx.sh -o install_tailscale_mx.sh && bash install_tailscale_mx.sh

```



## What the Script Automates

* **Future-proof installs:** Uses Tailscale's official installer, which auto-detects the underlying Debian release on MX 25.4 and newer versions.
* **Init-system detection:** Automatically writes, syntax-checks, enables, and starts `/etc/init.d/tailscaled` on SysVinit—or falls back to `systemctl enable --now tailscaled` if you ever boot an MX image with systemd.
* **Clipboard support for the tray icon:** Installs both `wl-clipboard` (Wayland) and `xclip` (X11) so clicking peer IPs in the system tray copies cleanly on either display server.
* **No-sudo GUI control & autostart:** Sets `--operator` to your logged-in user, registers `tailscale systray` via `--enable-startup=freedesktop`, and launches the tray icon immediately.

## Tip for Frequent Reimaging: Zero-Browser Login

Because you reimage test installs back and forth, you can skip the browser login URL and stop old wiped installs from piling up as expired machines in your Tailscale Admin Console:

1. In the Tailscale Admin Console, go to **Settings → Keys → Generate auth key**.
2. Toggle on **Reusable** and **Ephemeral** (ephemeral nodes are automatically deleted from your Machines list once the wiped OS stays offline).
3. Pass that key to the script on fresh installs for non-interactive authentication:
```bash
./install_tailscale_mx.sh tskey-auth-yourkeyhere

```



Keep that key out of any public GitHub repository—store it locally on a Ventoy/setup USB stick or pass it manually when running the script.
