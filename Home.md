# Weekly APT maintenance

Runbook for [edslberns/apt-maintenance](https://github.com/edslberns/apt-maintenance). Values below are **examples**. Edit the script and systemd unit for your LAN before enabling the timer.

**Status:** Example configuration (timer host + remotes you define)

## Purpose

Once a week, update packages on the timer host and one or more remotes, reboot them in a safe order, and email an HTML report.

If a remote may be asleep, the script can send a Wake-on-LAN magic packet to its **wired** NIC and wait for SSH before running apt-get. Hosts with no WoL MAC are assumed to stay on.

Example hosts:

| Label in report | How it is reached | Wake-on-LAN | Role |
| --- | --- | --- | --- |
| `maint@laptop` | SSH, trying `192.168.1.10` (wired) then `192.168.1.11` (Wi-Fi) | Magic packet to `02:00:00:00:00:01` (wired NIC only) | Example remote that sleeps |
| `maint@pi` | SSH as `maint` | none | Example always-on remote |
| `local` | Timer host | n/a | Last to reboot |

Replace those hosts, addresses, and the MAC with your own.

## Weekly behavior

**systemd timer** `apt-maintenance.timer` fires **Sunday ~03:15** local time, plus up to **15 minutes** random delay (`RandomizedDelaySec=15min`, `Persistent=true` so a missed run is caught after boot).

It starts **oneshot** service `apt-maintenance.service`, which runs `/usr/local/bin/apt-maintenance.sh` as **`maint`** (not root) so SSH keys in that user's `~/.ssh` work.

On each run the script:

- **Remotes first**, one after another, so a local reboot cannot abort the rest
- For each remote: try every address in `SSH_TARGETS`. If none answer and a WoL MAC is configured, **send a magic packet** and **wait up to 5 minutes** for SSH, probing all addresses
- On each reachable remote: `sudo apt-get update`, list upgradable packages (`apt-get -s upgrade`), `sudo apt-get upgrade -y`, `sudo apt-get autoremove -y`
- **Reboots that remote** and **waits until it is actually back** (new kernel `boot_id`, systemd `running` or `degraded`)
- Then **local** apt-get update / upgrade / autoremove
- **Emails the HTML report**
- **Reboots this machine last** (after a 2 second pause so sendmail can hand off)

Uses `apt-get` (stable CLI), not `apt`. `DEBIAN_FRONTEND=noninteractive` is set on those calls.

A failure on one host does **not** stop the others (the remote loop uses `|| true`). After a remote reboot, SSH addresses are rediscovered (Ethernet vs Wi-Fi may have changed).

`Persistent=true` means a missed Sunday run fires shortly after the next boot, which may not be Sunday.

## Wake-on-LAN (optional sleeping remote)

The script is the **sender**. The sleeping host must already be armed (for example `ethtool` `Wake-on: g` on the wired NIC, NetworkManager `wake-on-lan=magic`, and/or a small systemd/udev helper).

- Tool: `wakeonlan` on the timer host; python3 UDP fallback if the binary is missing
- Target MAC: the **wired** NIC, not Wi-Fi (`WOL_MAC` in the script)
- Destination: UDP port **9** to `WOL_BROADCAST` (three packets per burst; re-send every 30s while waiting)
- Wait: poll SSH every **5s** for up to **300s** (`WOL_TIMEOUT`)
- If SSH is already up, WoL is skipped (`already-up`)

**Limits**

- Sleep (**S3**) on **AC power** with the Ethernet cable connected is what this is for.
- Full power-off (**S5**) also needs BIOS **Wake on LAN**. That is not set from the OS.
- `--wol-test` only proves SSH (and packet send if the host is down). It does not apt-get or reboot.
- A host that is only on Wi-Fi will not wake.

Wake column in the email:

| Value | Meaning |
| --- | --- |
| `already-up` | SSH answered; no magic packet needed |
| `woke` | Host was down, magic packet sent, SSH came back |
| `wol-timeout` | Magic packet sent; SSH did not return within 5 minutes |
| `skipped (no mac)` | Host was down and has no WoL MAC |
| `n/a` | Local host |

## Reboot wait

For each remote that was reachable for apt:

- Records `/proc/sys/kernel/random/boot_id`
- Issues `sudo shutdown -r now` over SSH (connection drop / exit 255 is expected)
- Waits up to **90s** for SSH to drop (or a new `boot_id` if the down window was missed)
- Polls SSH every **5s** for up to **10 minutes** (`REBOOT_TIMEOUT=600`)
- Treats the host as back only when `boot_id` changed **and** `systemctl is-system-running` is `running`, `degraded`, or SSH answers

Reboot column in the email:

| Value | Meaning |
| --- | --- |
| `rebooted` | Remote came back on a new boot |
| `scheduled` | Local reboot queued after the email |
| `reboot-timeout` | SSH did not return within 10 minutes |
| `skipped (unreachable)` | Could not reach the host (including after WoL), so no reboot was attempted |

If a remote never comes back, the script continues with the remaining hosts. Remotes and the local host reboot even when no packages were upgraded.

## Email

Always sent **before** the local reboot so the report is not lost.

| Field | Value |
| --- | --- |
| To / From | `EMAIL_TO` / `EMAIL_FROM` in the script |
| Subject | `APT Maintenance Report – YYYY-MM-DD HH:MM` |
| Body | HTML table: Host, Status, Wake, Reboot, Packages Upgraded |
| Transport | `sendmail -t` (Postfix), fallback `mail` |

Status is green for `SUCCESS*`, red otherwise. Wake is green for `already-up` / `woke`. Reboot is green for `rebooted` / `scheduled`.

Failure details from apt-get/SSH are in the journal, not in the email.

## systemd setup

Two unit files, **not** a cron job.

### Timer unit

```
[Unit]
Description=Run apt-maintenance once a week

[Timer]
OnCalendar=Sun *-*-* 03:15:00
Persistent=true
RandomizedDelaySec=15min

[Install]
WantedBy=timers.target
```

- `OnCalendar` — every Sunday at 03:15
- `Persistent=true` — if the machine was off at 03:15, run shortly after the next boot
- `RandomizedDelaySec=15min` — actual start is 03:15–03:30

### Service unit

```
[Unit]
Description=Weekly APT update / upgrade / autoremove + email report
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/apt-maintenance.sh
User=maint
Group=maint
Environment=HOME=/home/maint
WorkingDirectory=/home/maint
Nice=10
```

Replace `maint` with the account that owns the SSH keys.

- `Type=oneshot` — systemd waits until the script exits. `shutdown -r now` returns after scheduling the reboot; the kernel then reboots.
- **User=maint** — required so SSH to remotes uses `/home/maint/.ssh`. A root run has no keys unless the script falls back to `sudo -u maint`.
- `After=network-online.target` — wait for the network before SSH
- apt-get and reboot still work: that user needs passwordless sudo for `apt-get` and `shutdown`

The script also has a fallback: if it **does** run as root, SSH is executed via `sudo -u "$REMOTE_SSH_USER" -H ssh …`.

Enable / start:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now apt-maintenance.timer
```

## Files and units

| Path / unit | Role |
| --- | --- |
| `/usr/local/bin/apt-maintenance.sh` | Script (mode 755) |
| `/usr/bin/wakeonlan` | Sends the magic packet (Debian package `wakeonlan`) |
| `/etc/systemd/system/apt-maintenance.timer` | Weekly schedule |
| `/etc/systemd/system/apt-maintenance.service` | Oneshot runner (`User=maint`) |
| sudoers drop-in for the service user | Passwordless `apt-get` and `shutdown` |
| `~/.ssh/` of the service user | Keys used to reach the remotes |

Script knobs (edit the script; no separate env file):

| Variable | Example | Meaning |
| --- | --- | --- |
| `REMOTE_SERVERS` | `maint@laptop`, `maint@pi` | SSH targets (report labels) |
| `SSH_TARGETS` | `192.168.1.10` `192.168.1.11` | Addresses to try, in order, per host |
| `REMOTE_SSH_USER` | `maint` | User whose keys to use if started as root |
| `WOL_MAC` | `02:00:00:00:00:01` | Host → MAC map (wired NIC only) |
| `WOL_BROADCAST` | `192.168.1.255` | Directed broadcast for the magic packet |
| `WOL_TIMEOUT` | 300 | Seconds to wait for SSH after WoL |
| `WOL_POLL` | 5 | Seconds between SSH probes after WoL |
| `WOL_RESEND` | 30 | Re-send magic packets this often while waiting |
| `EMAIL_TO` / `EMAIL_FROM` | `ops@example.com` | Report address |
| `REBOOT_TIMEOUT` | 600 | Seconds to wait for a remote to come back |
| `REBOOT_POLL` | 5 | Seconds between SSH probes |
| `REBOOT_DOWN_TIMEOUT` | 90 | Seconds to wait for SSH to drop after reboot |
| `SKIP_LOCAL_REBOOT` | unset / `0` | Set to `1` to skip the local reboot (tests) |

## Commands

```bash
# Timer status / next run
systemctl status apt-maintenance.timer
systemctl list-timers apt-maintenance.timer

# Last service result
systemctl status apt-maintenance.service
journalctl -u apt-maintenance.service -n 80 --no-pager

# Wake-on-LAN only (no apt, no reboot)
/usr/local/bin/apt-maintenance.sh --wol-test
/usr/local/bin/apt-maintenance.sh --wol-test maint@laptop

# Manual run (will reboot remotes, then this machine)
/usr/local/bin/apt-maintenance.sh

# Manual run without rebooting this host
SKIP_LOCAL_REBOOT=1 /usr/local/bin/apt-maintenance.sh

# After editing unit files
sudo systemctl daemon-reload
sudo systemctl restart apt-maintenance.timer
```

Do **not** `systemctl start apt-maintenance.service` unless you intend the full reboot sequence.

## See also

- Repository: https://github.com/edslberns/apt-maintenance
- [README](https://github.com/edslberns/apt-maintenance/blob/main/README.md)
