# ClawBox on JetPack 7.2 (Jetson Orin Nano Super)

Status: **unofficial, single-board report.** Everything below was done and
checked on one board on 2026-12-19, on branch `jetpack-7.2-orin` (seven commits on
top of `main` at `957a837`). This file describes the same work rebased onto
upstream `beta` (`ed86ee817`, PR #1750) as `jetpack-7.2-orin-beta`; the commit
hashes below are that branch's. `jetpack-7.2-orin` is kept unchanged because the
board's installer tracks it (its hashes: `f92249f7e`, `2a76d9341`, `304d384c5`,
`eff62a02b`, `1b9c8ff74`, `18d6ce63d`, `471e8912a`). ClawBox ships on JetPack 6.2; the installer itself
says JetPack 7.2.x is not a supported platform. Nothing here claims it is.

Each claim below is marked by how it was established: **observed** (seen on the
board or in the install logs), **read** (from source or config, not run), or
**inferred** (reasoned from the two, not directly seen).

## 1. Hardware and versions (observed)

| Item | Value |
|---|---|
| Board | NVIDIA Jetson Orin Nano Engineering Reference Developer Kit Super (`/proc/device-tree/model`) |
| JetPack | `nvidia-jetpack 7.2.2-b56` (dpkg, observed); NVIDIA pairs Jetson Linux 39.2.2 with JetPack 7.2.2 (section 7) |
| Jetson Linux | R39, REVISION 2.2 (`/etc/nv_tegra_release`; `nvidia-l4t-core 39.2.2-20261112230500`) |
| OS | Ubuntu 24.04.5 LTS |
| Kernel | `6.8.12-1029-tegra` |
| CUDA | 13.2: `cuda-toolkit-13-2 13.2.2-1`, nvcc 13.2.86 (dpkg). NVIDIA lists CUDA 13.2.2 for JetPack 7.2.2 (section 7) |
| iptables / nftables / ufw | 1.8.10 (nf_tables backend) / 1.0.9 / 0.36.2 |
| polkit | `polkitd 124-2ubuntu1.24.04.4` |

**Correction to the brief for this write-up.** It said "JetPack 7.2.1 / L4T R39.2.2".
NVIDIA's pairing is 39.2.1 with 7.2.1 and 39.2.2 with 7.2.2, and the board reports
**7.2.2 / R39.2.2** — so that combination is contradicted (section 7). NVIDIA's
7.2.2 page also says to *install the 7.2.1 ISO and apt-update to 7.2.2*, which may
be why a board is described as "7.2.1"; which ISO this board started from is
unknown. JetPack 7.2.1 as a release was not tested.

## 2. Problems, causes and fixes, by commit

### `9e1439a58` — installer fixes for JetPack 7 (jtop, polkit, Chromium)

Files: `install.sh`, `config/49-clawbox-updates.rules`. Read from the diff; this
commit predates the rest of the work.

| Problem | Root cause (from the commit's own comments) | Fix | Status on this board |
|---|---|---|---|
| jtop install aborts the whole install | Ubuntu 24.04 marks system Python externally managed (PEP 668), so `pip3 install jetson-stats` exits 1 and `set -e` ends the run | `--break-system-packages -U`, used only where the `EXTERNALLY-MANAGED` marker exists; failure downgraded to a warning | **Observed:** run 3 installed `jetson-stats 7.3.0`; `jtop --version` prints 7.3.0. The pre-fix abort was not reproduced here. |
| `clawbox` user loses Wi-Fi scan / setup hotspot / network changes | polkitd 124 reads only `rules.d`; the `.pkla` grant is in the separate `polkitd-pkla` package, which is only suggested | The same NetworkManager action list as a `rules.d` JavaScript rule (inert on polkit 0.105 / JetPack 6.2) | **Observed:** rule file installed; as the `clawbox` user `nmcli device wifi list` returns SSIDs. That is a list of scan results, **not** a test that a rescan or hotspot change is authorised for that user. |
| `snap install chromium` aborts when `snap` is absent | Ubuntu ships Chromium for arm64 only as a snap; some images have no snapd | Install and enable snapd first if `snap` is missing | **Not exercised:** `snap` was already present, so that branch never ran. The snap Chromium install itself succeeded (159.0.8154.107). |
| (informational) | — | `report_jetson_platform` prints the Jetson Linux / Ubuntu release and a "not a supported platform" note for R39 | Observed in the log header |

### `1f8e690d6` — roll back a failed `ufw enable`

**Symptom (observed).** Twice the installer cut the board's network around the
firewall step (step 15). Both logs show the same sequence: `ERROR: problem
running ufw-init`, `RULE_APPEND failed (No such file or directory)` on
`before.rules` / `user.rules` / `user6.rules`, "firewall step failed
(non-fatal)", and from then on every network call fails with `Temporary failure
in name resolution` (jtop, Ollama). After the second drop the wired icon showed
no internet and the desktop hung at the NVIDIA splash; power was pulled each
time.

**Cause (read + inferred).** In `/usr/lib/ufw/ufw-init-functions`, `ufw_start`
sets the final `INPUT` policy last, and it does so even when loading
`before.rules` failed (the failure only sets `error="yes"`). `before.rules` holds
the loopback and established/related accepts. With those missing, an `INPUT`
policy of DROP blocks DNS replies, DHCP and the `127.0.0.53` resolver stub. The
DROP policy itself was **not captured**: a reboot cleared it before anyone
looked, and the drop-window journals were lost to the power pulls. This is an
inference from the code and the log sequence.

**Fix.** After `ufw --force enable`, if it failed or ufw is not active:
`ufw --force disable`, `iptables/ip6tables -P INPUT ACCEPT`, a warning, and a
non-zero return (the installer step stays non-fatal).

**Verified (observed).** Run 3, with the rollback in place: ufw failed to load
again, the log shows the rollback line, `iptables -S` showed `-P INPUT ACCEPT`,
and `getent hosts ollama.com` resolved. The installer then ran to the end.

Caveat: this commit also added `modprobe xt_limit xt_LOG nf_log_syslog`. That
line was wrong: extra arguments to `modprobe` are module *parameters*
(`xt_limit: unknown parameter 'xt_LOG' ignored` in dmesg), and it did not fix
anything. It is removed in the next commit.

### `ebc65ed46` — iptables fallback where ufw's rules cannot load

**Cause (observed).** The shipped Tegra kernel's nf_tables is trimmed. The
running kernel's own config (`/proc/config.gz`) has `# CONFIG_NFT_LIMIT is not
set`, `# CONFIG_NFT_CT is not set`, `# CONFIG_NFT_LOG is not set` and
`# CONFIG_NFT_REJECT is not set`, while `CONFIG_NF_TABLES=m`, `NFT_COMPAT=m`,
`NFT_NAT=m`, `NFT_MASQ=m` and the xt matches (`NETFILTER_XT_MATCH_LIMIT`,
`..._CONNTRACK`, `..._ADDRTYPE`, `..._MULTIPORT`, `NETFILTER_XT_TARGET_LOG`) are
`=m`. The only `nft_*` modules present are `nft_compat`, `nft_nat`, `nft_masq` and
`nft_chain_nat`; no `nft_limit`/`nft_ct`/`nft_log` symbols exist in the kernel
at all. NVIDIA does not document any of this (section 7). iptables-nft turns
`-m limit` into a native `limit` expression, so every ufw rule that rate-limits
its log line (five in the stock files: `ufw-not-local`, the LOGGING section,
`ufw-user-limit`) is refused with the generic `RULE_APPEND failed (No such file
or directory)`. `xt_limit` is present and was loaded, and the failure persisted,
so "modprobe xt_limit" is not the answer.

Isolated in a throwaway network namespace (host rules untouched):

| Rule | iptables-nft | iptables-legacy | native `nft` |
|---|---|---|---|
| `-m limit` | **fails** | ok | `limit rate` **fails** |
| `-j LOG` | ok | ok | `log` + `limit` **fails** |
| `-m addrtype`, `-m conntrack`, `-m recent`, `-j REJECT`, `multiport` | ok | ok (addrtype tested) | `ct state` **fails** |

**Corroboration (secondary, NVIDIA forum).** A user reported the same
`ERROR: problem running ufw-init` / `RULE_APPEND failed (No such file or
directory)` on JetPack 7.2 on a **Jetson AGX Orin** ("JetPack 7.2 Firewall Missing
/ UFW init Error", 2026-06-25), so this is not specific to the Orin Nano Super.
NVIDIA's reply in that thread points to JetPack 6.2.2 and Jetson Platform
Services; it gives no kernel fix. Another user there posts an iptables +
`-m conntrack` ruleset said to mirror Platform Services' `jetson-firewall.sh`
(not verified by me) — the same approach as this fallback.

So native nft cannot match connection state on this kernel, and the legacy
backend was rejected because Docker and NetworkManager's shared-AP rules already
live in the nft backend (switching would split them; not tried).

**Fix.** `scripts/clawbox-firewall.sh` probes `-m limit` in a scratch chain before
touching ufw. Only the exact `No such file or directory` signature selects the
fallback; no `iptables`, no root, or no netfilter leaves ufw in charge, so every
other board keeps the ufw path and the existing tests' stubbed environment never
reaches the fallback. The fallback is one `CLAWBOX-IN` chain jumped to from the
top of `INPUT` and ending in DROP. **The `INPUT` policy is never changed**, so a
load failure leaves the box unfiltered, never cut off. Allowlist is the same as
the ufw path: loopback, established/related (INVALID dropped), ICMP, mDNS, DHCP
client replies, hotspot DHCP on the AP interface and DNS from the two AP
subnets, and `22 80 443 18789 8090` from RFC1918, link-local and CGNAT (which
covers Tailscale). Rules are written to root-owned
`/etc/clawbox/firewall/rules.v{4,6}` and restored at boot by
`clawbox-firewall.service` (ordered `Before=network-pre.target`, as `ufw.service`
is); nothing root runs is read from the checkout. A note was added to
`docs/agents/update-and-install.md`.

### `1db40d421` — scope the fallback's IPv6 service ports

The fallback originally accepted the five service ports from any IPv6 source
(mirroring the ufw path). It now accepts them only from `fe80::/10`, `fc00::/7`
and `fd7a:115c:a1e0::/48` (the last is inside `fc00::/7`; listed for the
reader). ICMPv6, DHCPv6 replies and mDNS are unchanged.

**Trade-off, and an owner decision rather than a technical fix.** The script's
header explains why the ufw path leaves v6 unscoped: on a dual-stack LAN,
clients may reach the box over its *global* address (the AAAA avahi publishes),
and a "link-local + ULA only" rule set refuses SSH and the web UI over that
address. That is now true of the fallback path. This board's LAN uses ULA
addresses, so it is not affected here. The two paths now differ on purpose.

### `d00971384` — mask unused dnsmasq, disable unused isc-dhcp-server units

**Symptom (observed).** `systemctl is-system-running` = `degraded`, with
`dnsmasq.service`, `isc-dhcp-server.service`, `isc-dhcp-server6.service` failed
at every boot (they fail ~27 s in; `systemctl status` shows a 1969 date because
the clock has not synced yet).

**Causes (observed from journals and configs).**
- `dnsmasq.service`: `failed to create listening socket for port 53: Address
  already in use`. It binds the wildcard `:53`; `systemd-resolved` holds
  `127.0.0.53` and the hotspot's NetworkManager-spawned dnsmasq holds
  `10.42.0.1:53`. ClawBox's hotspot uses only that NM instance (the installer
  writes only `/etc/NetworkManager/dnsmasq-shared.d/`).
- `isc-dhcp-server{,6}.service`: `INTERFACESv4=""` / `INTERFACESv6=""` and a stock
  `dhcpd.conf` with no subnets, so dhcpd exits 1. NVIDIA's USB device mode
  (`/opt/nvidia/l4t-usb-device-mode/nv-l4t-usb-device-mode-runtime-start.sh`)
  starts `/usr/sbin/dhcpd` itself with its own config, so the *package* is
  needed but these two *units* are not. The dependency is **undeclared**: `dpkg -s
  nvidia-l4t-usb-service` (39.2.2) lists only `Recommends: libnotify-bin,
  libglib2.0-bin`, and `/usr/sbin/dhcpd` belongs to `isc-dhcp-server`. Removing that
  package would silently break USB-mode DHCP, which is why the step keeps it.
- Provenance: `isc-dhcp-server` is in the image's 2025-07-02 `apt-get install`;
  `dnsmasq` is pre-installed and was upgraded 2.90 → 2.91. Both units are
  enabled although the preset is `disabled`.

**Fix.** `disable_unused_network_daemons` in `scripts/clawbox-firewall.sh`, beside
`disable_unused_rpcbind`: mask `dnsmasq.service`; disable the two isc units.
Only a unit that is **not running** is touched, and an isc unit is left alone when
its `INTERFACES` variable names an interface. Packages stay installed.

**Verified (observed).** After applying: dnsmasq masked (`-> /dev/null`), isc
units disabled, `reset-failed`, `is-system-running` = `running`, nothing else
failed. The hotspot's dnsmasq (same pid) still held `10.42.0.1:53` and
`0.0.0.0:67`; a checksum over NVIDIA's USB-mode scripts,
`/etc/default/isc-dhcp-server` and `dhcpd.conf` was identical before and after.

## 3. What was tested, and how

- **Full installer, three runs** (`CLAWBOX_BRANCH=jetpack-7.2-orin`). Runs 1 and 2
  ended in network loss at the firewall step (power pulled). Run 3, with
  `1f8e690d6`, completed all steps: "All 27 checks healthy", llama.cpp built with
  CUDA (31 min), Ollama and jtop installed.
- **Kernel capability** per-rule in a throwaway netns (table above); `modinfo`,
  `lsmod`, `/lib/modules/$(uname -r)` listing.
- **Fallback ruleset in two namespaces joined by a veth pair**: private source
  reaches 22/80/18789; 631, 3006 and a non-private source are filtered; ping and
  established replies work; loopback open. Script run twice: one hook, same rules
  (idempotent). v6 repeated with ULA / link-local / `fd7a:…` / global sources.
- **Live host, probed from a temporary veth peer** (interface removed after):
  same results against the real listeners. For v6, `22` answers; `80` and
  `18789` answer "refused" for allowed sources (ClawBox binds them on IPv4 only,
  so the packet passed the firewall and found no listener); global sources are
  filtered.
- **Boot unit**: `restart`, `stop`/`start`, and a simulated boot (stop, delete
  the v6 chain, start) restored the rules from disk with one hook per family.
- **Safety net on every live change**: a 5-minute `systemd-run` revert timer was
  armed before applying and cancelled only after DNS, default route,
  `nmcli networking connectivity check` = `full`, and the ClawBox services
  (`clawbox-ap`, `-setup`, `-gateway`, `-vault`) checked out.
- **Unused-daemon step**: stubbed `systemctl`, three scenarios (all inactive;
  one interface configured; all active), then applied on the board.

## 4. What was NOT tested

- **No reboot** since the firewall unit and the masks were applied. Persistence
  is verified only as an enabled unit plus the stop/start/simulated-boot cycle.
- **No real LAN, hotspot, DHCPv6 or router-advertisement client.** The veth peers
  stand in for LAN hosts. Hotspot DHCP/DNS and Tailscale are covered by the rules
  and the namespace tests only. This LAN has no IPv6 default route, so IPv6
  internet was not exercised.
- **vitest was not run** (not installed on the board) and **no tests were added**
  for the fallback or the daemon step. The existing
  `clawbox-firewall-policy.test.ts` stubs `ufw` and `systemctl` and should be
  unaffected (the probe needs a real `iptables` in `PATH`, and the daemon step
  sees every stubbed unit as active), but that is reasoned, not run. `bun run
  lint` and `bun run build` were not run either.
- **The snapd branch** of `9e1439a58` (see above), the pre-fix jtop failure, and
  polkit actions beyond listing scan results.
- **USB device mode** was not started, so NVIDIA's `dhcpd` path is shown
  unchanged, not shown working.
- **Other JetPack 7.x versions and other boards.** One Orin Nano Super only.
- **NVIDIA documentation, partly.** Section 7 lists what was checked (the R39.2,
  39.2.1 and 39.2.2 release notes and the R39.2 developer-guide pages named
  there). Not opened: the sample rootfs "Package Manifest" page, Jetson Platform
  Services' own documentation, and the kernel source tree. NVIDIA documents
  nothing about the missing nf_tables options; those facts come from the running
  board's kernel config.
- **Rebuilding the kernel** with `CONFIG_NFT_LIMIT`/`NFT_CT`/`NFT_LOG`/`NFT_REJECT`
  (the generic route NVIDIA documents, section 7) was not tried.

## 5. Open items (not investigated)

- **The desktop hang at the NVIDIA splash after the second power pull** is
  unexplained. The ufw failure does not obviously cause it: ufw is disabled at
  boot.
- Run 1's log shows `clawbox-nvme-boot-order` rewriting the UEFI `BootOrder`.
  Not looked at beyond reading that log line.
- The failed ufw runs leave empty `ufw-*` chains hooked in `INPUT` until the next
  reboot. They sit behind `CLAWBOX-IN`, which ends in DROP, so they are not
  reached; this was seen, not cleaned up.
- `ufw` stays installed and its service stays enabled with `ENABLED=no`.
- The fallback has no logging (the stock ufw log rules are exactly what cannot
  load) and no `RULE_VERSION`-style retire of older generations.
- `disable_unused_network_daemons` lives in `clawbox-firewall.sh` only because
  `disable_unused_rpcbind` does; the file name no longer describes it.

## 6. JetPack-7-gated vs behaviour changes to discuss separately

**Inert unless the condition holds (low-risk, gated by what they detect):**
- `9e1439a58`: jtop skipped with a warning when `EXTERNALLY-MANAGED` exists (see section 9), snapd install
  (only if `snap` is missing), polkit `rules.d` rule (ignored by polkit 0.105),
  platform report (informational).
- `ebc65ed46` fallback: selected by a capability probe (`-m limit` → ENOENT), not
  by JetPack version. On a kernel that loads ufw's rules nothing changes.

**Behaviour changes upstream may want to decide on their own merits:**
- `1f8e690d6` rollback guard: applies on **every** board. It only acts after a
  failed enable, but it does change the failure path.
- `1db40d421` IPv6 scoping: a *policy* choice. It makes the fallback stricter than
  the ufw path and can refuse SSH/web UI over a global v6 address (section 2).
  Upstream may prefer unscoped v6, or scoping on both paths.
- `d00971384` masking: applies wherever those units exist and are not running,
  **not only JetPack 7** (the same image packages are probably on JetPack 6.2, not
  checked). Masking `dnsmasq.service` in particular is an opinion about what a
  ClawBox owner may run on their own box. The step does leave a running unit and
  a configured isc unit alone.

## 7. Claims checked against NVIDIA documentation (2026-12-19)

Pages were downloaded and searched as text: R39.2.0 / 39.2.1 / 39.2.2 release
notes (PDF), the R39.2 developer-guide pages *Kernel Customization*, *Bring Your
Own Kernel*, *Root File System* and the Orin *Platform Power and Performance*
page, the JetPack 7.2.1 / 7.2.2 download pages, and the Orin Nano developer-kit
user-guide pages. NVIDIA forum threads are secondary and marked as such.
"Confirmed" = a primary NVIDIA page says it; "not documented" = I searched and found
nothing, which is weaker than "NVIDIA says it is absent".

| Claim | Verdict | Evidence |
|---|---|---|
| JetPack 7.2.x is Jetson Linux R39.2.x | **Confirmed** | 39.2.2 notes: "latest Jetson Linux release that supports NVIDIA JetPack 7.2.2"; 7.2.1 page pairs it with 39.2.1 — [39.2.2 notes][rn2202], [7.2.2][jp722], [7.2.1][jp721] |
| "JetPack 7.2.1 / L4T R39.2.2" | **Contradicted** | 39.2.2 is JetPack 7.2.2. NVIDIA's 7.2.2 page says to download the 7.2.1 ISO and apt-update — [7.2.2][jp722]. Board reports 7.2.2 (observed). |
| Ubuntu 24.04 base, kernel 6.8, Orin supported | **Confirmed** | 39.2.2 notes §1: "Linux Kernel 6.8 … Ubuntu 24.04-based root file system … supports the NVIDIA Jetson Thor and Jetson Orin platforms"; platform table "Sample rootfs … Ubuntu 24.04", "Supported Linux kernel version 6.8" — [39.2.2 notes][rn2202] |
| Exact kernel build `6.8.12-1029-tegra`; Ubuntu *24.04.5* | **Not documented** | NVIDIA says "6.8" / "24.04"; the point release and build string are from the board. |
| CUDA 13.2 | **Confirmed** | 7.2.2 page lists CUDA 13.2.2; board has `cuda-toolkit-13-2 13.2.2-1`. NVIDIA does not map that to nvcc's "13.2.86" component build. |
| `nvidia-jetpack` is installed with apt | **Confirmed** | Orin Nano user guide, *JetPack SDK Setup*: `sudo apt update` / `sudo apt install nvidia-jetpack`; check with `cat /etc/nv_tegra_release` — [setup][jpsetup], [CUDA setup][jpcuda]. Board's apt sources: `repo.download.nvidia.com/jetson/{common,som,ffmpeg} r39.2` (observed). |
| (not used) | — | `docs.nvidia.com/jetson/jetpack/install-setup/` is the **JetPack 6.x** guide (r36.4, CUDA 12.2 package list); it does not describe 7.2 and was not relied on. |
| `CONFIG_NFT_LIMIT` / `CONFIG_NFT_CT` are off in the shipped kernel | **Not documented by NVIDIA; confirmed on the board** | No hit for nftables / nf_tables / netfilter / iptables / ufw in the release notes or the developer-guide pages above (the only "firewall" hit is an unrelated Tegra CBB patch title). `/proc/config.gz` on the board: both `is not set` (section 2). |
| NVIDIA documents enabling them | **Not documented (generic route only)** | *Kernel Customization* covers rebuilding the kernel and out-of-tree modules; *Bring Your Own Kernel* says to enable options with `./scripts/config --file arch/arm64/configs/defconfig --enable <config>` (its example is `CONFIG_ARM64_PMEM`) — [Kernel Customization][kc], [BYOK][byok]. Nothing about nf_tables. Untried here. |
| A known ufw issue on JetPack 7.2 | **Not in NVIDIA docs; reported on the forum (secondary)** | [Forum thread][ufwthread]: same `ufw-init` / `RULE_APPEND` output on JetPack 7.2, AGX Orin; NVIDIA staff suggest JetPack 6.2.2 / Platform Services; no fix given. |
| USB device mode: virtual Ethernet at 192.168.55.1 and an L4T-README mass-storage drive | **Confirmed** | Orin Nano developer-kit guide, *Hardware Layout*, "USB Device Mode exposes … USB Mass Storage device for the L4T-README drive … USB Ethernet (RNDIS) device … Jetson at 192.168.55.1" — [hardware layout][hw] |
| USB device mode uses `dhcpd` | **Not documented by NVIDIA; confirmed on the board; forum agrees (secondary)** | Board: `nv-l4t-usb-device-mode-runtime-start.sh` writes `dhcpd.conf` and runs `/usr/sbin/dhcpd` (read). Forum, Orin NX / JetPack 5.1.2: `dhcpd` with `/opt/nvidia/l4t-usb-device-mode/dhcpd.conf` on `l4tbr0` — [thread][l4tbr0]. Dependency is undeclared (section 2). |
| `dnsmasq` / `isc-dhcp-server` are on NVIDIA's rootfs | **Not documented** | *Root File System* (R39.2.1) describes `samplefs` flavours (the prebuilt sample rootfs is the *desktop* flavour, plus *minimal* and *basic*) and names neither package. It mentions a separate "Package Manifest" page, not opened — [Root File System][rootfs]. Both packages are on this board (apt log), which does not show NVIDIA put them there. |
| Power: MAXN_SUPER on Orin Nano | **Confirmed, with a qualifier** | Dev guide: available "only when flashing with jetson-orin-nano-devkit-super or jetson-orin-nano-devkit-super-maxn", and it calls MAXN and MAXN_SUPER "experimental" — [power guide][power]. Notes: 39.2.0 known issue 6279443 (units updated to 7.2 by ISO keep their old profile, no automatic Super); 39.2.1 (ISO flashes the Orin Nano dev kit with the Super configuration by default) — [39.2.0][rn2200], [39.2.1][rn2201]. Board: the installer logged `nvpmodel mode 2 (MAXN_SUPER)` and `jetson_clocks: applied` (observed). |
| `jetson_clocks` pins static maximum CPU/GPU/EMC clocks, limited by the nvpmodel mode | **Confirmed** | Power guide, "Maximizing Jetson Orin Series Performance" — [power guide][power] |
| Reboot risk with a reduced EMC power mode | **Confirmed (known issue 6236259, still listed in 39.2.2)** | Setting EMC below Fmax through `nvpmodel.service` at systemd init "can cause system crashes upon reboot", especially with a display; the table lists Orin Nano 8GB **7W** (2133 MHz). MAXN_SUPER is not in that table. Untested here, and no reboot was done — [39.2.2 notes][rn2202] |

Two things this check changed in the write-up: the version correction in section
1, and the USB-mode finding that `isc-dhcp-server` is an undeclared dependency.

## 8. References actually used

- Ubuntu security docs, *Firewall*: iptables-nft is the default backend since
  Ubuntu 20.10, `iptables` is a compatibility wrapper
  (`update-alternatives --display iptables`), and ufw should not be mixed with
  native nftables rules —
  <https://documentation.ubuntu.com/security/security-features/network/firewall/>,
  <https://documentation.ubuntu.com/security/security-features/network/firewall/nftables/>
- Ubuntu Server docs, *Firewall* (ufw is disabled by default) —
  <https://ubuntu.com/server/docs/how-to/security/firewalls/>
- ufw's own init script, read locally: `/usr/lib/ufw/ufw-init-functions`
  (policy set last; failures only set `error`).
- jetson-stats' README instruction for Ubuntu 24.04 (`--break-system-packages`),
  as quoted in the `9e1439a58` comments; not re-read.
- NVIDIA's `nv-l4t-usb-device-mode-runtime-start.sh`, read locally from
  `/opt/nvidia/l4t-usb-device-mode/`.

NVIDIA (primary unless marked):

- [Jetson Linux R39.2.2 release notes][rn2202] ·
  [R39.2.1][rn2201] · [R39.2.0][rn2200]
- [JetPack 7.2.2][jp722] · [JetPack 7.2.1][jp721] download/notes pages
- [Orin Nano developer-kit guide: JetPack SDK Setup][jpsetup],
  [CUDA Setup][jpcuda], [Hardware Layout][hw]
- R39.2 developer guide: [Kernel Customization][kc], [Bring Your Own Kernel][byok],
  [Platform Power and Performance (Orin)][power]; R39.2.1 [Root File System][rootfs]
- Secondary (forum): [JetPack 7.2 Firewall Missing / UFW init Error][ufwthread],
  [DHCPD floods DHCPREQUEST via l4tbr0][l4tbr0]

A web search for the `-m limit` ENOENT turned up only generic explanations
(an unsupported extension or missing module); the cause here rests on the
shipped kernel config and the namespace tests above.

[rn2202]: https://docs.nvidia.com/jetson/archives/r39.2.2/ReleaseNotes/Jetson_Linux_Release_Notes_r39.2.2.pdf
[rn2201]: https://docs.nvidia.com/jetson/archives/r39.2.1/ReleaseNotes/Jetson_Linux_Release_Notes_r39.2.1.pdf
[rn2200]: https://docs.nvidia.com/jetson/archives/r39.2/ReleaseNotes/Jetson_Linux_Release_Notes_r39.2.pdf
[jp722]: https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.2.2
[jp721]: https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.2.1
[jpsetup]: https://docs.nvidia.com/jetson/orin-nano-devkit/user-guide/latest/setup_jetpack.html
[jpcuda]: https://docs.nvidia.com/jetson/orin-nano-devkit/user-guide/latest/setup_cuda.html
[hw]: https://docs.nvidia.com/jetson/orin-nano-devkit/user-guide/latest/hardware_layout.html
[kc]: https://docs.nvidia.com/jetson/archives/r39.2/DeveloperGuide/SD/Kernel/KernelCustomization.html
[byok]: https://docs.nvidia.com/jetson/archives/r39.2/DeveloperGuide/SD/Kernel/BringYourOwnKernel.html
[power]: https://docs.nvidia.com/jetson/archives/r39.2/DeveloperGuide/SD/PlatformPowerAndPerformance/JetsonOrinNanoSeriesJetsonOrinNxSeriesAndJetsonAgxOrinSeries.html
[rootfs]: https://docs.nvidia.com/jetson/archives/r39.2.1/DeveloperGuide/SD/RootFileSystem.html
[ufwthread]: https://forums.developer.nvidia.com/t/jetpack-7-2-firewall-missing-ufw-init-error/374550
[l4tbr0]: https://forums.developer.nvidia.com/t/dhcpd-floods-dhcprequest-via-l4tbr0/291455

## 9. Rebase onto upstream `beta`

- **Trimmed for beta (`install.sh` only).** Beta's `install-clawkeep-pep668.test.ts`
  forbids `--break-system-packages` anywhere in `install.sh`, and
  `install-step-counter.test.ts` counts every `log "` call. So on this branch the
  jtop step does **not** install with `--break-system-packages` on a PEP 668 host:
  it prints a warning and skips jtop (the install continues, only the jtop monitor
  is missing), and the platform report uses `echo`, not `log`. This differs from
  the on-device run, where jtop was installed with the flag (observed on the old
  hashes); on this branch jtop is **not installed** on JetPack 7 unless the
  maintainers choose an approach (e.g. a root-owned venv).
- Rebased with `git rebase --onto upstream/beta 957a837`: no conflicts. Beta has
  no commits touching `scripts/clawbox-firewall.sh`, `config/49-clawbox-updates.rules`
  or `docs/agents/update-and-install.md`. `step_jtop_install` and
  `step_chromium_install` in `install.sh` are byte-identical to `main`'s on beta,
  and beta has no PEP 668 handling for jtop, no polkit `rules.d` rule and no snapd
  step, so nothing was dropped or trimmed.
- Beta's `README.md` still says JetPack 7.x is not supported and that the
  installer fails on PEP 668 there. The jtop fix addresses that one failure only;
  the README is not changed by this branch.
- **Not re-run on beta:** the on-device validation above was done on the `main`
  base. The beta branch was built/tested only as noted in the PR draft.
