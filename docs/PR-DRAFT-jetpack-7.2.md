<!--
DRAFT. Not opened. Nothing has been filed on ID-Robots/clawbox (no PR, no issue).
Written for the maintainers to adapt: the branch has five commits that could be
one PR or three (see "Suggested split"). Details and evidence: docs/JETPACK-7.2.md
-->

# Title

Run on JetPack 7.2 (L4T R39 / Ubuntu 24.04) on Orin: installer fixes, and a firewall fallback for kernels that cannot load ufw's rules

## Summary

ClawBox ships on JetPack 6.2. On one Jetson Orin Nano Super running JetPack 7.2
(`nvidia-jetpack 7.2.2-b56`, Jetson Linux R39 rev 2.2, Ubuntu 24.04.5, kernel
`6.8.12-1029-tegra`) the installer cut the network twice at the firewall step and
had to be power-cycled. This branch makes the install complete there. It does not
claim JetPack 7.2 is supported; the installer still says it is not.

What changed, by commit:

- `f92249f7e` — jtop under PEP 668, a polkit `rules.d` rule for polkitd 124,
  snapd before the Chromium snap, and a platform report. Each is gated on what it
  detects (the `EXTERNALLY-MANAGED` marker, a missing `snap`, polkit version).
- `2a76d9341` — if `ufw --force enable` fails or ufw is not active afterwards, run
  `ufw --force disable`, set the `INPUT` policy back to ACCEPT, warn, and return
  non-zero. `ufw-init` sets its final DROP policy even when its rules failed to
  load, which on this board left no loopback/established accepts (DNS and DHCP
  stopped). That mechanism is read from `ufw-init-functions` and inferred from the
  logs; the DROP policy itself was not captured.
- `304d384c5` — the Tegra kernel's nf_tables has no `nft_limit`, `nft_ct` or
  `nft_log`, so iptables-nft refuses every `-m limit` rule ufw ships (generic
  `RULE_APPEND failed (No such file or directory)`; loading `xt_limit` does not
  help). `clawbox-firewall.sh` now probes `-m limit` first and, only on that exact
  error, loads one `CLAWBOX-IN` chain with the same allowlist, never changes the
  `INPUT` policy, and restores it at boot from root-owned files via
  `clawbox-firewall.service`. Boards where ufw loads are unchanged.
- `eff62a02b` — in the fallback only, IPv6 service ports are accepted from
  link-local, ULA and the Tailscale ULA prefix instead of any source (**policy
  change, see below**).
- `1b9c8ff74` — mask `dnsmasq.service` and disable `isc-dhcp-server{,6}.service`
  when they are not running (and, for isc, have no interfaces configured). They
  fail on every boot of this image and leave the system `degraded`. The hotspot
  uses NetworkManager's own dnsmasq and NVIDIA's USB device mode starts `dhcpd`
  itself; packages stay installed. (**behaviour change, see below**)

## Type of change

- [x] Bug fix (non-breaking)
- [ ] New feature (non-breaking)
- [ ] Breaking change
- [x] Documentation / tooling
- [x] Other: platform bring-up (JetPack 7.2); two items are policy choices for maintainers

## Harness native mechanism

- OpenClaw: not touched.
- Hermes: not touched.
- none exists: this PR does not change what either harness does.

## Pinned harness versions changed?

- [x] No
- [ ] Yes

## For discussion (separate from the fixes)

1. **IPv6 scoping in the fallback (`eff62a02b`).** The ufw path leaves v6 unscoped
   on purpose (its header: on a dual-stack LAN clients reach the box over its
   global address, which avahi advertises). The fallback is now stricter, so on
   such a LAN SSH and the web UI are refused over the global v6 address and
   clients must use v4 or the ULA/link-local address. Options: keep it, make the
   fallback unscoped to match, or scope both paths.
2. **Masking `dnsmasq.service` (`1b9c8ff74`).** Not JetPack-7-specific: it acts
   wherever the unit exists and is not running. The same image packages are
   probably on JetPack 6.2 (not checked). Is that an acceptable thing for the
   installer to do on an owner's box? The step leaves a running unit, and an isc
   unit with interfaces configured, alone.
3. **The rollback guard (`2a76d9341`) runs on every board.** It only acts after a
   failed enable.

## Suggested split

1. `f92249f7e` (installer fixes, individually gated).
2. `2a76d9341` + `304d384c5` (firewall safety: rollback and the capability-gated
   fallback), plus the docs.
3. `eff62a02b` and `1b9c8ff74` only if maintainers agree on the two questions above.

## How was this tested?

Hardware: Jetson Orin Nano Super, JetPack 7.2.2 / R39.2.2. Full evidence and the
exact checks are in `docs/JETPACK-7.2.md`.

- Full installer run end to end with the rollback in place: all steps completed,
  "All 27 checks healthy".
- Each firewall match tested in a throwaway network namespace (iptables-nft,
  iptables-legacy, native nft) to find what the kernel refuses.
- The fallback ruleset exercised with veth peers, both in isolated namespaces and
  against the live host's real listeners, for IPv4 and IPv6 (private, ULA,
  link-local, Tailscale-prefix and public sources). Script run twice: idempotent.
- Boot unit: restart, stop/start and a simulated boot restored the rules.
- Every live change was made under a 5-minute auto-revert timer, cancelled only
  after DNS, routing, NetworkManager connectivity and the ClawBox services passed.

**Not done:**

- [ ] `bun run lint` passes — **not run**
- [ ] `bun run test` passes — **not run** (vitest is not installed on the board);
      the existing `clawbox-firewall-policy.test.ts` is expected to be unaffected
      (its stubbed `PATH` has no `iptables`; its stubbed units read as active) but
      that is reasoned, not run
- [ ] `bun run build` succeeds — **not run**
- [x] Manually verified on device (one board)
- [ ] **No new tests** were added for the fallback or the daemon step
- [ ] **No reboot** since the firewall unit and masks were applied
- [ ] **No real LAN, hotspot, DHCPv6 or router-advertisement client**; veth peers
      stand in
- [ ] The snapd branch of `f92249f7e` was not exercised (`snap` was present)
- [ ] Other JetPack 7.x versions and other boards untested

## Open items

- Unexplained: the desktop hung at the NVIDIA splash after the second power pull.
- The installer's `clawbox-nvme-boot-order` rewrote the UEFI `BootOrder` in the
  first run; not investigated.
