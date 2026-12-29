# AWG over NetBird for GL.iNet (Any router running 4.11 or newer firmware / OpenWrt Luci pre-installed

A custom **LuCI setup wizard** for connecting a **Home** router and a **Travel** router using **AmneziaWG (AWG) over NetBird**. NetBird supplies peer-to-peer reachability; AWG carries selected Travel LAN traffic to the Home router for internet access.

> **Project status:** Tested on GL-MG1300 routers with a custom NetBird 0.28.7 MIPS build and compatible AmneziaWG packages. This is a community/custom project, not an official GL.iNet, NetBird or AmneziaVPN product. Firmware and package compatibility must be checked before installation.

## What it does

- Guides Home and Travel setup in LuCI.
- Uses the current NetBird IP and the **other router's AWG public key** to configure peers.
- Tests a single Travel LAN client before extending routing to the entire Travel LAN.
- Provides backup, logs and production safeguards (depending on the installed build).

## Architecture

```text
Travel laptop/phone (Travel Wi-Fi)
       |
Travel LAN (br-lan) -> Travel AWG (awg0, e.g. 10.77.0.2)
                           |
                      NetBird (wt0)
                           |
Home NetBird peer -> Home AWG (awg0, e.g. 10.77.0.1)
                           |
                      Home internet
```

## Prerequisites

- Two compatible OpenWrt / GL.iNet routers, one Home and one Travel.
- Working internet access on each router before enabling AWG routing.
- Compatible NetBird client, AmneziaWG kernel module and tools, and the custom LuCI IPK.
- Local administrative access to both routers; a backup of any existing configuration.
- NetBird account/dashboard access to register both peers and configure the Home exit node.

> Do not publish NetBird setup keys, private AWG keys, router backups, or configuration files containing secrets.

## Setup: Home first

1. Install prerequisites and the LuCI package on Home.
2. Open **Services → AWG Test → Setup Wizard** (or **Apply Wizard**, depending on build). Accept the acknowledgement and select **Home**.
3. Register Home with NetBird; verify `netbird status` reports Management/Signal connected. Record its **current** NetBird IPv4.
4. In the NetBird dashboard, locate Home under **Peers** and configure it as an **exit node / routing peer** for `0.0.0.0/0`. Select the appropriate distribution groups and access policies. **Important:** the custom design uses AWG for Travel LAN routing; automatically applying NetBird's own default route on Travel can interfere with internet access, especially with NetBird 0.28.7. Review distribution groups carefully.
5. Return to the Home wizard, confirm exit-node setup if prompted, and generate the Home AWG key pair. Copy the **public** key only.
6. Prepare Travel far enough to generate its AWG public key. On Home's AWG configuration screen, enter Travel's **current NetBird IPv4** and **Travel AWG public key**, then configure Home.

## Setup: Travel

1. Install prerequisites and the LuCI package on Travel. Register Travel in NetBird and verify it can reach Home.
2. Generate the Travel AWG key pair. Copy the Travel public key into the Home setup if not already done.
3. In Travel's **Apply Wizard**, enter:
   - **Home router NetBird IPv4 address:** the Home `wt0` IP, e.g. `100.125.210.*` (example only).
   - **Home router AWG public key:** the full current Home public key, **not** Travel's own key.
   - **Travel LAN test source CIDR:** **one client device connected to Travel Wi-Fi**, written as IPv4 plus `/32`.
4. Click **Configure Travel router** once. Read the result and Logs. Do not retry blindly if `awg0` already exists.

### Important: What is “Travel LAN test source CIDR”?

**Use the laptop's/phone's IP address on the Travel router's Wi-Fi network, not any IP belonging to the router itself.**

Example: On Windows, connect to the Travel router Wi-Fi, open Command Prompt and run:

```cmd
ipconfig
```

If the **Wireless LAN adapter Wi-Fi** shows:

```text
IPv4 Address . . . : 192.168.20.174
Default Gateway . : 192.168.20.1
```

Enter **`192.168.20.174/32`** in the wizard. `/32` selects only this one test device.

| Interface / IP | Meaning | Use for test source? |
| --- | --- | --- |
| `sta1` (e.g. `192.168.8.173`) | Travel router's upstream Wi-Fi | **No** |
| `br-lan` (e.g. `192.168.20.1`) | Travel router's LAN gateway | **No** |
| `wt0` (e.g. `100.125.201.*`) | Travel NetBird IP | **No** |
| `awg0` (e.g. `10.77.0.2`) | Travel AWG tunnel IP | **No** |
| Laptop Wi-Fi (`192.168.20.174`) | Client connected to Travel LAN | **Yes: `192.168.20.174/32`** |

Never copy the example address unless it is your device's current IP.

## Verify before promoting the LAN

On **Travel router SSH**:

```sh
netbird status
ifstatus awg0
awg show awg0
ip rule show
ip route show table 2026
ip route get 100.125.210.*  # replace with CURRENT Home NetBird IP
```

Check for `awg0`, the correct Home peer, a recent handshake and transfer counters, and a `/32` policy selecting the test client into table `2026` with `default dev awg0`. A handshake alone does not prove internet routing works.

On **Windows connected to Travel Wi-Fi**:

```cmd
curl.exe -4 https://api.ipify.org
```

On **Home router SSH**:

```sh
wget -qO- https://api.ipify.org; echo
```

Confirm the laptop can browse and its public IP matches Home's. **Do not promote if it does not match.**

## Promote the Travel LAN

Once the single-client test works, use **Setup Complete → Promote the tested Travel LAN to production**. Enter the **network CIDR** for the Travel LAN, not the client's `/32`.

For Travel `br-lan = 192.168.20.1/24`, enter **`192.168.20.0/24`**. This selects all Travel LAN clients. Keep local access in case routing interrupts connectivity.

Verify `ip rule show` contains `from 192.168.20.0/24 lookup 2026`, and table `2026` has `default dev awg0`. Repeat the public-IP test.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| NetBird connected, router internet fails | `ip route get 1.1.1.1`; NetBird's `wt0` default route may be overriding `sta1`. Review dashboard exit-node distribution. Removing the route manually is temporary. |
| AWG interface missing | `/tmp/awg-netbird-configure.log`, `ifstatus awg0`, `uci -q get network.awg0.proto`, installed AWG packages. |
| `awg0` up but peer missing | Peer must use the **other router's** current public key. |
| Handshake but no ping | Check peer AllowedIPs, Home AWG firewall input policy and routing. |
| Laptop internet IP not Home | Check client `/32` policy, table `2026`, Home forwarding/NAT and DNS. |
| After factory reset | NetBird IP and AWG public key may change. Update the opposite router's peer and firewall entries. |
| GUI still shows setup | Inspect real AWG status first; do not rerun setup over a working tunnel. |

## Source and build notes

The LuCI package source lives at:

```text
sdk/openwrt-sdk-mt7981/package/luci-app-awg-test/
```

The separate NetBird source/build project is:

```text
netbird-mg1300/
```

Build the LuCI package in a **matching OpenWrt SDK**:

```sh
make package/luci-app-awg-test/clean
make package/luci-app-awg-test/compile V=s
```

Review the NetBird project's existing `README.md` and `build-ipk.sh` for its custom MIPS build procedure. Do not assume binaries built for one router/firmware are compatible with another.

## Backups and security

- Back up both routers after successful setup and before upgrades.
- Keep the Home router's production settings protected.
- Do not commit `.env` files, setup keys, private keys, router backups, credential files or generated state to GitHub.
- Review build output, archives and Git history for secrets before publishing.
- Check upstream licensing before redistributing NetBird code or binaries. Preserve applicable license and attribution files.

## References

- [NetBird exit nodes](https://docs.netbird.io/use-cases/remote-access/exit-nodes)
- [NetBird setup keys](https://docs.netbird.io/manage/peers/register-machines-using-setup-keys)
- [OpenWrt firewall configuration](https://openwrt.org/docs/guide-user/firewall/firewall_configuration)

## Project scope

This README documents the custom tested workflow; it does not claim automatic compatibility with every OpenWrt release. Replace example addresses with values from the routers being configured.
