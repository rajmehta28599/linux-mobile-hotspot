# Technical details

This document describes how Linux Mobile Hotspot works and how to configure it in detail. For installation
and everyday use, see the [README](../README.md).

## Architecture

The tool runs a Wi-Fi access point (AP) and a Wi-Fi client connection concurrently on one wireless NIC and
shares the laptop's internet connection (Wi-Fi, or Ethernet or any other interface that carries the default
route) with AP clients via NAT.

```
upstream AP  <-- wlo1 (managed) --[ phy0 ]-- ap0 (AP) -->  clients
                        same channel, single radio
            ap0: 192.168.50.1/24, DHCP .10-.100, NAT -> default route (wlo1, eno1, ...)
```

The NetworkManager hotspot used by GNOME and KDE (`802-11-wireless.mode ap`) reuses the client interface and
therefore drops the upstream connection. This tool instead adds a virtual `__ap` interface on the same `phy`,
drives it with `hostapd`, serves DHCP with `dnsmasq`, and masquerades through whichever interface the laptop routes the traffic to. The Mobile
hotspot feature of Windows uses the same concept: a virtual AP adapter on the same radio.

| Component | Description |
|---|---|
| `wifi-hotspot` | CLI (bash): `check`, `start`, `stop`, `restart`, `status`, `config` |
| `wifi-hotspot-gui` | Desktop app (Python, GTK 4, libadwaita) |
| `gnome-extension/` | GNOME Shell extension `wifi-hotspot@linux-mobile-hotspot` (Quick Settings toggle) |
| `install.sh` | Dependency installation, installation to `/usr/local`, uninstallation |
| `settings.example` | Settings template |

The desktop app and the toggle run the CLI for every privileged step.

## Hardware requirements

Whether a card supports concurrent client and AP operation depends on its driver. `wifi-hotspot check`
evaluates the following without root:

| Requirement | Manual verification |
|---|---|
| AP mode supported | `iw phy <phy> info`: *Supported interface modes* contains `AP` |
| Concurrent managed + AP | *valid interface combinations* has an entry containing both `managed` and `AP` |
| Channel count | `#channels <= 1` means the AP must share the client's channel (typical; the tool always does this) |
| AP permitted on the current channel | The channel is not flagged `no IR`, `radar detection` or `disabled` in `iw phy <phy> info` |

| Driver | Typical result |
|---|---|
| `iwlwifi` (Intel AX200/201/210/211, BE200, 700-series CNVi) | managed + AP, single channel; 5 GHz AP limited to channels without `no IR` (LAR) |
| `ath9k`, `ath10k` | Generally supported |
| `mt76` (MT7921/7922) | Generally supported |
| `brcmfmac` (Raspberry Pi 3/4/5 onboard) | Generally managed + AP, single channel |
| `rtw88`, `rtw89`, `rtl8xxxu` | Varies by chip and firmware |
| `wl` (Broadcom proprietary) | No AP mode |

## Settings

`~/.config/wifi-hotspot/settings` is a shell file that the CLI sources. Quote values that contain shell
metacharacters with single quotes. Apply changes with `wifi-hotspot restart`; the desktop app does this
automatically when you save while the hotspot is running.

| Key | Default | Values |
|---|---|---|
| `SSID` | `LinuxHotspot` | 1 to 32 bytes |
| `PASSWORD` | random (set by `install.sh`) | 8 to 63 characters (WPA passphrase / SAE password) |
| `BAND` | `auto` | `auto`, `2.4`, `5` |
| `SECURITY` | `wpa2` | `wpa2`, `wpa3`, `wpa2-wpa3`, `open` |
| `WIFI_IFACE` | auto | Upstream interface; default is the first `managed` interface listed by `iw dev` |
| `AP_IFACE` | `ap0` | Name of the virtual AP interface |
| `SUBNET` | `192.168.50` | /24 prefix of the hotspot network |
| `DNS` | `8.8.8.8,1.1.1.1` | DNS servers announced to clients (DHCP option 6) |

Credentials are stored in plain text in the settings file and in the generated
`/run/wifi-hotspot/hostapd.conf`, both with mode 600 (the settings file inside a mode 700 directory, the
configuration owned by root). `.gitignore`
excludes both, so a settings file inside a clone is not committed by accident.

## Channel and band selection

With `#channels <= 1`, the AP must operate on the client's channel:

| Upstream state | AP channel |
|---|---|
| Associated, 2.4 GHz | Same channel (`hw_mode=g`, 802.11n) |
| Associated, 5 GHz, channel permits initiating radiation | Same channel (`hw_mode=a`, 802.11n/ac), same width as the client up to 80 MHz (see below) |
| Associated, 5 GHz, `no IR` or DFS channel | Wi-Fi Direct group owner on another channel (see below); otherwise refuses to start |
| Not associated | `BAND=2.4` or `auto`: channel 6. `BAND=5`: first permitted of 149, 153, 157, 161, 36, 40, 44, 48 |

`BAND` is ignored while the client is associated; a warning is printed if it conflicts with the upstream band.

### Channel width

A single radio can serve the client and the AP only if one channel contains the other. On 5 GHz, `start`
therefore reads the client's width and center frequency from `iw dev <wifi> info` and gives the AP the same
block: 40 MHz (`ht_capab=[HT40+]` or `[HT40-]`, on the side of the client's secondary channel) or 80 MHz
(`vht_oper_chwidth=1`, `vht_oper_centr_freq_seg0_idx` = the client's center channel). A 160 MHz client gets
the 80 MHz half that contains the primary channel. Every 20 MHz part of the block must permit initiating
radiation; otherwise the AP drops to 40 MHz, then 20 MHz. Short guard intervals are added where `iw phy`
reports them. If hostapd rejects the wider configuration or does not start beaconing, `start` retries at 20 MHz.
2.4 GHz and an unassociated client always use 20 MHz. The Wi-Fi Direct group owner uses `ht40 vht` and
falls back to 20 MHz the same way.

The set of channels that permit initiating radiation is not static. On `iwlwifi`, Location Aware Regulatory
(LAR) updates it at runtime, so a 5 GHz channel that allowed an AP earlier can later be flagged `no IR`. When
the client interface moves to another channel, the kernel stops the AP; `ap0` stays in AP mode without
beaconing, which the tools report as *interrupted*. Pinning the upstream connection to one band avoids this:

```sh
nmcli connection modify "<connection name>" 802-11-wireless.band bg   # bg = 2.4 GHz, a = 5 GHz
nmcli connection up "<connection name>"
```

### Wi-Fi Direct fallback

Plain AP interfaces are limited to the client's channel (`#channels <= 1`), and hostapd refuses channels flagged
`no IR`. Many cards, including `iwlwifi`, also offer a combination with a P2P group owner and
`#channels <= 2`. When the client channel forbids an AP and such a combination exists, `start` asks the system
wpa_supplicant (the instance NetworkManager runs, over `/run/wpa_supplicant/p2p-dev-<wifi>`) for a persistent
P2P group with the configured SSID and the WPA2 PSK derived from the password (PBKDF2, computed with Python
so the password stays off command lines), on the first permitted channel of
149, 153, 157, 161, 6, 1, 11 (`BAND=2.4`: 6, 1, 11). The group interface (`p2p-<wifi>-N`) then gets the
same address, DHCP and NAT setup as `ap0`. Legacy clients join it as a normal WPA2 network; the SSID needs no
`DIRECT-` prefix. NetworkManager removes P2P groups it did not create, so `start` writes
`/run/NetworkManager/conf.d/90-wifi-hotspot.conf` (`unmanaged-devices=interface-name:p2p-<wifi>-*`) and
`stop` deletes it again (being under `/run`, it also disappears on reboot). The radio time-shares the two channels, which reduces throughput. In this mode,
`wpa3` and `wpa2-wpa3` fall back to WPA2.

## Security modes

| `SECURITY` | hostapd configuration |
|---|---|
| `wpa2` | `wpa=2`, `wpa_key_mgmt=WPA-PSK`, `rsn_pairwise=CCMP` |
| `wpa3` | `wpa=2`, `wpa_key_mgmt=SAE`, `rsn_pairwise=CCMP`, `ieee80211w=2`, `sae_pwe=2` |
| `wpa2-wpa3` | `wpa_key_mgmt=WPA-PSK SAE`, `ieee80211w=1`, `sae_pwe=2` (transition mode) |
| `open` | No RSN |

`wpa3` requires SAE support in hostapd (2.7 or later) and in every client. Use `wpa2-wpa3` for mixed sets of
clients.

## What `start` does

`wifi-hotspot start` performs the equivalent of:

```sh
# Keep NetworkManager away from ap0. Otherwise wpa_supplicant switches it to managed mode,
# which violates the "#{ managed } <= 1" interface combination and fails with EBUSY.
echo 'ACTION=="add", SUBSYSTEM=="net", KERNEL=="ap0", ENV{NM_UNMANAGED}="1"' \
  | sudo tee /etc/udev/rules.d/90-wifi-hotspot-unmanaged.rules
sudo udevadm control --reload

# Virtual AP interface. Its MAC address is the upstream MAC with the locally administered bit set.
# start then polls (every 0.1 s, at most 1 s) until NetworkManager lists ap0 as unmanaged.
sudo iw dev wlo1 interface add ap0 type __ap addr <laa-mac>

sudo ip addr add 192.168.50.1/24 dev ap0
# channel = upstream channel, width as described above; start polls (at most 5 s) until ap0 has an ssid
sudo hostapd -B -P /run/wifi-hotspot/hostapd.pid /run/wifi-hotspot/hostapd.conf

sudo dnsmasq --conf-file=/dev/null --interface=ap0 --bind-interfaces --except-interface=lo \
  --listen-address=192.168.50.1 --dhcp-range=192.168.50.10,192.168.50.100,12h \
  --dhcp-option=6,8.8.8.8,1.1.1.1 --pid-file=/run/wifi-hotspot/dnsmasq.pid

sudo sysctl -w net.ipv4.ip_forward=1
# The rules name only ap0, so traffic follows the laptop's routing (Wi-Fi, Ethernet, a VPN, ...),
# also when the uplink changes while the hotspot runs.
sudo iptables -t nat -I POSTROUTING -s 192.168.50.0/24 ! -o ap0 -j MASQUERADE
sudo iptables -I FORWARD -i ap0 -j ACCEPT
sudo iptables -I FORWARD -o ap0 -m state --state RELATED,ESTABLISHED -j ACCEPT
sudo iptables -I INPUT -i ap0 -j ACCEPT
```

Firewall rules are inserted idempotently (`-C` before `-I`) and removed again by `stop`. When firewalld is
active, `ap0` is added to the `trusted` zone and masquerading is enabled on the zones of the Wi-Fi interface and of the interface with the default route at
start. Because forwarding from `ap0` is not limited to one uplink, hotspot clients can also reach the other
networks the laptop is connected to (for example the Ethernet LAN); `stop` also removes the rules of versions
up to 1.2.0, which named the Wi-Fi interface.
`net.ipv4.ip_forward` stays enabled after `stop`.

hostapd and dnsmasq are started from the user's session. They therefore normally end when the user logs
out; `ap0` remains, and the next `start` cleans it up.

## What `stop` does

`stop` signals hostapd and dnsmasq through their pid files and also matches the process name
(`pkill -F <pidfile> -x <name>`): dnsmasq drops its privileges to `nobody` and cannot delete its pid file from
the root-owned run directory, so the recorded PID may meanwhile belong to an unrelated process. It then removes
the firewall rules, deletes `ap0` and removes the runtime state.

## Privileges and running without a terminal

`start` and `stop` re-run the installed script as root: `sudo /usr/local/bin/wifi-hotspot _priv start|stop`.
The unprivileged part sources the settings file, validates the values and writes them to the root part's
standard input as `KEY=value` lines. The root part never reads files the user can edit; it parses those lines
literally and validates them again (SSID without control characters, printable ASCII password, interface
names, IPv4 subnet and DNS), so the values cannot inject lines into the generated configurations or extra
command arguments. Runtime files live in the root-owned `/run/wifi-hotspot` (`hostapd.conf` mode 600, `state`
and the lease file world-readable for the app and the toggle).

`install.sh` installs `/etc/sudoers.d/wifi-hotspot`, which allows exactly these two commands for the installing
user without a password (checked with `visudo -c` first). `--ask-password` skips or removes the rule. Without
the rule, the CLI authenticates once with `sudo -v` (or `sudo -A -v` without a terminal when `SUDO_ASKPASS`
is set; the desktop app and the toggle set it to `wifi-hotspot-gui`, which shows a password dialog), so
cancelling the dialog does not trigger further prompts.

## Desktop app

The app polls the system every 2 seconds. Expanding a connected device shows:

| Field | Source |
|---|---|
| IP address, hostname, lease expiry | dnsmasq lease file |
| MAC address | `iw dev ap0 station dump` |
| Vendor | IEEE OUI registry (`ieee-data` / `hwdata`); locally administered MACs are shown as randomized |
| Signal (dBm, quality) | station dump `signal` |
| Link speed to / from the device | `tx bitrate` / `rx bitrate` |
| Downloaded / uploaded by the device | `tx bytes` / `rx bytes` (from the AP's perspective) |
| Packets, TX retries / failures | station dump counters |
| Connected for, last activity | `connected time`, `inactive time` |

The station list comes from the kernel, not from DHCP leases, so it only contains currently associated
devices. `wifi-hotspot-gui --json` prints the collected state and exits, which is useful for scripts and bug
reports.

## GNOME Quick Settings toggle

The extension adds a `QuickMenuToggle` through the public `addExternalIndicator()` API and then moves it
after the network toggles (this step uses a private field of the panel and falls back to the default
position if that fails).

- While the hotspot is off, it only checks for `/sys/class/net/<AP_IFACE>` every 3 seconds and starts no
  process. While it is on, it runs `wifi-hotspot-gui --json` every 9 seconds, or every 3 seconds while the menu
  is open.
- Start, stop and restart run the CLI with `SUDO_ASKPASS` set, after closing the Quick Settings menu so that
  the password dialog is not hidden behind it.
- It refuses to start while `PASSWORD` is still the `settings.example` placeholder and opens the desktop app
  instead.
- Extensions are disabled while the screen is locked and enabled again afterwards; the toggle is rebuilt each
  time.

## Files

| Path | Purpose |
|---|---|
| `/usr/local/bin/wifi-hotspot`, `/usr/local/bin/wifi-hotspot-gui` | Programs |
| `/usr/local/share/applications/wifi-hotspot-gui.desktop` | Application menu entry |
| `~/.local/share/gnome-shell/extensions/wifi-hotspot@linux-mobile-hotspot/` | Quick Settings toggle |
| `~/.config/wifi-hotspot/settings` | Settings |
| `/run/wifi-hotspot/` | Runtime files: `hostapd.conf`, pid files, DHCP leases, state |
| `/etc/udev/rules.d/90-wifi-hotspot-unmanaged.rules` | Keeps NetworkManager away from `ap0` |
| `/etc/sudoers.d/wifi-hotspot` | Start / stop without a password (unless installed with `--ask-password`) |
| `/run/NetworkManager/conf.d/90-wifi-hotspot.conf` | Only while a Wi-Fi Direct hotspot runs |

## Tested configurations

| Distribution | Kernel | NIC / driver | Userspace |
|---|---|---|---|
| Ubuntu 26.04.1 LTS | 7.0.0-34 | Intel 700 Series CNVi / `iwlwifi` | hostapd 2.11, dnsmasq 2.92, iptables 1.8.11 (nf_tables), NetworkManager 1.54.3, ufw, sudo-rs 0.2.13, GNOME Shell 50.1 |

Verified on this configuration:

- An earlier version of the same procedure (identical hostapd, dnsmasq and iptables steps): hotspot with
  connected clients, 2.4 GHz, WPA2.
- This release: `./install.sh --gnome`; `wifi-hotspot start` without a terminal through the password dialog
  (5 GHz channel 157, WPA2), with hostapd, dnsmasq and NAT coming up while the laptop stayed online; `stop`
  from the toggle, which ended both processes and removed `ap0` and all firewall rules. No client device was
  connected during these runs.
- The toggle in the Ubuntu session of GNOME Shell 50.1: loading and placement after the Wi-Fi toggle. Its
  menu, password check, start / stop / restart, interrupted state and lock / unlock handling were also
  exercised against simulated hotspot state.
- Version 1.1.0, kernel 7.0.0-44: laptop Wi-Fi on 5 GHz channel 36 (`no IR`), hotspot started without a
  terminal and without a password as Wi-Fi Direct group owner on channel 149 (80 MHz, WPA2); a phone joined,
  received a DHCP lease and had internet access while the laptop stayed connected; `stop` removed the group
  interface, the NetworkManager drop-in, the firewall rules and the wpa_supplicant network entries. A killed
  dnsmasq is reported as interrupted, and `stop` works with an invalid settings file.
- Version 1.2.0, kernel 7.0.0-48, regular hostapd path: laptop Wi-Fi on 5 GHz channel 36 at 80 MHz, hotspot on
  the same 80 MHz block (WPA2). 15 cycles of start / restart / stop / stop without a failure: start 0.84 s on
  average (1.1.0: 4.0 s), restart 0.97 s, stop 0.24 s (1.1.0: 0.7 s); every start reached 80 MHz, and no
  interface, hostapd or dnsmasq process was left behind. The laptop stayed online throughout. During
  development, a build whose wide configuration hostapd rejected fell back to 20 MHz as intended. The desktop
  app and the toggle showed the running hotspot. No client device was connected during these runs.
- Version 1.2.0 with a client: a phone joined the 80 MHz hotspot, received a DHCP lease and transferred data
  through it while the laptop stayed online. Link rate to the phone 780 Mbit/s (VHT-MCS 8, 80 MHz, 2 spatial
  streams, short GI) at -50 dBm, where 20 MHz allows at most 173 Mbit/s. The desktop app listed the phone with
  its address and link rate.
- Version 1.3.0, kernel 7.0.0-56, Wi-Fi on 5 GHz channel 40 at 80 MHz: 15 start / restart / stop cycles without
  a failure (start 0.69 s, restart 0.83 s, stop 0.20 s on average). While on, `iptables-save` showed exactly the
  four rules above, one copy each after a restart; after the cycles no hotspot rule was left. A phone received a
  lease and used the internet through the Wi-Fi uplink, at a link rate of 780 / 867 Mbit/s (80 MHz).

Not yet verified:

- Connected devices listed in the toggle with real clients
- Version 1.2.0 throughput (only the link rate was observed), a client at 40 MHz, and 2.4 GHz
- The 1.2.0 fallback note, and the case where hostapd starts but never beacons
- Version 1.2.0 on the Wi-Fi Direct path (its polling interval changed); firewall rule removal after the 1.2.0
  runs (inspecting iptables needs root)
- Version 1.3.0 with Ethernet as the uplink (the Ethernet port of the test laptop had no stable link)
- `wpa3` and `wpa2-wpa3`, firewalld, SELinux, distributions other than Ubuntu, GNOME Shell 45 to 49
- Dependency installation through dnf, pacman and zypper
