# UrsusBoot

[Русская версия / Russian version](README.ru.md) · [中文版 / Chinese version](README.zh-CN.md)

**Compact OpenWrt-aware recovery and installation U-Boot for Airoha router platforms.**

UrsusBoot grew out of the OpenWrt U-Boot bootloader ecosystem and targets Airoha devices where a small persistent recovery environment is especially valuable. It combines WebFailsafe, OpenWrt image awareness, UBI migration and recovery primitives while staying small enough for constrained boot areas.

## Current public test — T80 (20 December 2026)

**[UrsusBoot 0.1.0-alpha5-t80 — MD / AN7581 and MF / AN7583](https://github.com/Medvedolog/airoha-ursusboot/releases/tag/v0.1.0-alpha5-t80)** is the latest published test build; the matching installer is **[UrsusFlasher 0.2.80-dev R2 / test27](https://github.com/Medvedolog/airoha-router-ursusflasher/releases/tag/v0.2.80-r2-test27)**. The source-of-truth T80 commit is [`e27da4f7`](https://github.com/Medvedolog/airoha-ursusboot/commit/e27da4f7dac5d93af26b44ae4b0d60acea2aae74); both boards use builds from that exact commit.

**T80 storage policy:** stock-layout OpenWrt is no longer an installation/update *target* alongside persistent UrsusBoot: the raw environment can overlap the bootloader eraseblock. Existing stock-layout OpenWrt remains a read-only detection/recovery/migration **source**, and the normal stock-Nokia installation goes to **OpenWrt UBI**.

**Hardware evidence:** operators have reported successful **factory Nokia XG-040G-MD → T80/ OpenWrt** installations. The precise ZIP revisions, NAND variants and complete UART/install logs have not yet been reviewed here, so these are **field reports**, not an independently verified `HW PASS` for the published R2/test27 archive. MF, BootROM, TFTP backup-r1 and destructive recovery paths still need separate hardware acceptance.

[Release and SHA256](https://github.com/Medvedolog/airoha-ursusboot/releases/tag/v0.1.0-alpha5-t80) · [English changelog](CHANGELOG.md) · [Русская история изменений](CHANGELOG.ru.md)

## Why UrsusBoot

The main advantage is simple: **it provides much of the functionality normally associated with a much larger recovery environment while fitting into an approximately 512 KiB boot-area contract.** No Linux kernel or userspace is required just to validate, migrate and install OpenWrt images.

Typical capabilities include:

- WebFailsafe recovery UI;
- OpenWrt `sysupgrade` / FIT awareness;
- stock / stock-layout / canonical UBI detection;
- UBI creation and migration;
- FIP and bootloader update paths;
- readback verification and fail-closed validation;
- recovery over network and Airoha BootROM/UART paths.

## What UrsusBoot actually is

UrsusBoot is **not a rewrite and not a custom bootloader**. It is the ordinary U-Boot that OpenWrt builds for Airoha — upstream U-Boot 2026.07 with the OpenWrt and Airoha platform patches — configured down to what a router actually needs, with a recovery layer added on top. Anyone who knows U-Boot will recognize everything inside it.

**Nothing Airoha-relevant was removed.** The build keeps 65 stock U-Boot commands, including the whole `mtd`/`ubi` stack, the full environment set, networking (`ping`, `tftpboot`, `wget`, `dhcp`, `dns`, `sntp`, `mii`, `mdio`), booting (`bootm`, `booti`, `bootflow`, `bootd`, `go`, `elf`), partitions (`part`, `gpt`), hashing and CRC, LZMA/LZ4/gzip decompression, and `gpio`/`pinmux`/`led`/`button`/`smc`. On top of those sit seven UrsusBoot commands, so the running bootloader offers 72 commands in total and a completely unlocked console.

**What was turned off is what a NAND router never reaches for.** 95 command groups and their subsystems are disabled: every filesystem (ext4, FAT, btrfs, squashfs, erofs, UBIFS, exFAT, cramfs, ZFS), every storage bus the board does not have (USB, MMC/SD, SATA, SCSI, NVMe, PCI, IDE, parallel SPI flash, OneNAND), the EFI loader, video, the bootmenu/bootstd/bootmeth machinery, TPM, i2c, ADC, DFU, fuse, pstore and a long tail of demos and benchmarks. Signature verification (`FIT_SIGNATURE`/RSA) is also off — FIT **hashes** are verified, FIT signatures are not.

That is the whole trick behind the size: no functionality was reinvented to fit the ~512 KiB boot-area contract, it was simply not compiled in.

What UrsusBoot genuinely adds on top of stock U-Boot:

- a **WebFailsafe web UI with a real U-Boot console in the browser** — the console tab runs the actual command line, not a curated subset;
- an **OpenWrt-aware image pipeline** — staging, classification and fail-closed validation of sysupgrade/FIT images before anything is written;
- **UBI creation, update and migration** with readback verification and typed refusal reasons;
- a **boot dispatcher** that picks a boot path from what is really on NAND and falls back to recovery instead of to a dead prompt;
- **FIP/bootloader self-update** and Airoha BootROM/UART recovery paths.

## Repository policy: self-contained

This repository is intended to be **self-contained**. A normal build must not clone or download code, templates or binary donors from any other projects.

The only external target build dependency permitted by policy is an **official OpenWrt SDK/toolchain** appropriate for the target AArch64 target. The host also needs a C compiler and liblzma development headers for the proven BL33 LZMA1EXT/no-EOPM packer. Board templates, boot-area templates, FIP lineage inputs, patches, configuration and build scripts belong in this repository.

The Nokia XG-040G-MD and XG-040G-MF board templates included here are 512 KiB stock boot-area templates. Device identity is not sourced from these templates; model-specific identity such as MAC/serial/GPON data belongs to the RI/BOSA/device-identity path and must be handled separately.

## No donor dump required

For supported boards the build/install flow does not require a user to dump `mtd0` first.

```text
board stock template + UrsusBoot FIP
                 |
                 v
      ready 512 KiB install mtd0
```

Example:

```bash
OPENWRT_SDK=/path/to/openwrt-sdk ./build.sh xg040-md persistent
```

This emits `u-boot.bin`, `u-boot.lzma`, a newly repacked `ursusboot-update.fip`, and `ursusboot-install-mtd0.bin` under `dist/xg040-md/`. The reference FIP supplies the proven platform lineage; its BL33 is replaced with the U-Boot produced by the same build and verified byte-for-byte before the install image is emitted.

For a completely bricked unit the same board template can be used by the Airoha BootROM/UART recovery flow. For a running Nokia stock firmware, a host installer can write the board-correct image through the rooted stock environment and verify readback. Device MAC/identity can be restored or configured separately from the sticker/device identity source when required.

## Repository layout

```text
build.sh                  single build entry point
scripts/                  host-side build and QA helpers
config/                   Kconfig fragments, full configs, board profiles
boards/                   board policy headers + 512 KiB stock boot-area templates
reference/                proven donor/reference FIP lineage used for BL33 repacking
src/u-boot/               complete U-Boot 2026.07 source tree with UrsusBoot on top
dist/                     build output (git-ignored)
```

The UrsusBoot delta inside `src/u-boot/` is deliberately small and localized:

```text
cmd/ursusdispatch.c       boot dispatcher
cmd/ursusweb.c            WebFailsafe HTTP server, validation and staging
cmd/ursusubi.c            UBI update/migration engine
cmd/ursusupdate.c         FIP (bootloader) validation and update
cmd/ursusstock.c          stock bridge boot
cmd/ursusled.c            LAN/status LED policy
include/ursusweb_ui.inc   embedded web UI (HTML/CSS/JS as a C string)
include/ursus_*.h         shared headers
include/ursus_logo.inc    embedded logo/favicon
drivers/gpio/ursus_an7581_safe_gpio.c
defenvs/                  per-board default environments
```

## Relationship to UrsusFlasher and Vanilla U-Boot

- **airoha-ursusboot** (this repository): firmware source-of-truth — UrsusBoot versions (TEST63+), MD/MF board profiles, fast BL2 / preloader provenance, UrsusBoot artifacts.
- **airoha-router-ursusflasher**: host/orchestrator — backup, transports, readback, diagnostics, OpenWrt payloads and the ONECLICK/EXPERT kit. It pins an exact commit of this repository; MD and MF artifacts must come from that same commit, otherwise the kit build fails closed.
- **Vanilla U-Boot**: a separate product line (plain OpenWrt U-Boot for the final UBI layout), not built from this framework.

## Everything in BL33

UrsusBoot lives entirely in BL33 (U-Boot proper) — no recovery kernel, initramfs or extra partition. On the Nokia stock layout it fits the stock bootloader window of mtd0 (`0x800..0x7BFFF`): the ROM prefix before it and the Nokia environment at `0x7C000` are untouched and the native BL2 stays. That window (~300 KiB of compressed BL33) holds:

- lwIP networking and the WebFailsafe HTTP server with multi-megabyte RAM uploads;
- a self-contained RU/EN page with no external assets and a real U-Boot console in the browser;
- FIT (hashes, board, image class) and FIP validation before any write, with explicit reason codes;
- the Nokia STOCK -> OpenWrt UBI migration carrying `bosa`/`ri`, with readback and BL2 committed last;
- transactional bootloader updates (`fip.new` -> verify -> atomic promote, rollback) and repair of a missing/invalid `fip`;
- an operation log, NAND diagnostics, the Reset latch and LED patterns.

Recovery therefore depends on no kernel, rootfs or UBI content and comes up in seconds. The remaining window is checked by CI on every build (`scripts/ci/check_bl33_budget.py`); at t71 about 91% (MD) and 97% (MF) is used, so every new feature counts.

## Where it sits among WebFailsafe bootloaders

Web recovery in the bootloader is a community idea: **hanwckf** (`bl-mt798x`) and **Yuzhii0718** (its continuation, including TF-A for Airoha), and for Airoha AN7581/AN7583 there is the independent **pbs05** [`uboot-an758x`](https://github.com/pbs05/uboot-an758x) with browser-based recovery, Nokia XG-040G-MD/MF included (its TF-A comes from Ansuel, mkshevetskiy and Yuzhii0718). They cover dozens of boards and have been exercised by a very large user base — UrsusBoot does not claim that.

What UrsusBoot adds is different: it works inside the Nokia stock boot chain without replacing BL2, migrates the flash layout itself while preserving factory data, writes transactionally with rollback, keeps a recovery path no environment can disable, builds reproducibly with `PROVENANCE.json`, and comes with tools — UrsusFlasher and UrsidoRescue — that take a router from stock firmware to OpenWrt and back with a full backup before the first write. The honest price: two supported models and alpha status.

## Documentation

The short README is the architecture/overview entry point. Operational detail lives in `docs/`:

- [BUILDING.md](docs/BUILDING.md) — toolchain requirements, profiles, donor-FIP packaging and outputs.
- [INSTALLING.md](docs/INSTALLING.md) — UrsusFlasher, stock-root, UART and BootROM recovery/install procedures.
- [TESTING.md](docs/TESTING.md) — QA/build/HW acceptance criteria, including MAC and shared-netif checks.
- [PORTING.md](docs/PORTING.md) — current porting contract, profile schema and the boundary between proven full configs and scaffolding.
- [PROVENANCE.md](docs/PROVENANCE.md) — standalone origin and binary/container lineage.
- [CREDITS.md](docs/CREDITS.md) — upstream/community credits.
- [CHANGELOG.md](CHANGELOG.md) — source/build/HW-proven milestones and evidence levels.

## Host-side scripts

| Script | Purpose |
|---|---|
| `build.sh` | Build U-Boot for a board, repack the current BL33 into a proven donor/reference FIP, and emit a ready `mtd0` install image. |
| `src/u-boot/repack_persistent_fip.py` | Preserve the proven reference FIP lineage while replacing its BL33 payload with the U-Boot produced by the current build. |
| `src/u-boot/lzma1ext_noeopm.c` | Proven host-side LZMA1EXT/no-EOPM packer for the Airoha BL33 contract. |
| `scripts/make-install-mtd0.py` | Merge the board 512 KiB boot-area template with the newly repacked FIP into a flashable `mtd0` image. |
| `scripts/ci/build-release.sh` | Release build: fast-scan BL2 from official OpenWrt -> preloader FIP -> UrsusBoot pinned to it -> packaging -> `PROVENANCE.json`. Used by CI and by UrsusFlasher at an exact commit. |
| `scripts/pin_ubi_preloader.py` | Compile the SHA256 of a given UBI preloader (and its 128 KiB BL2 candidate) into UrsusBoot (`URSUS_UBI_PRELOADER`). |
| `scripts/atf/` | ATF UBI scan fast-path patch, OpenWrt `Build/Prepare` hook, BL2 -> preloader FIP wrapper. |
| `scripts/mf/` | XG-040G-MF runtime derivation (source transforms, MedveFlasher-lineage FIP repack). |
| `scripts/qa.sh` | Offline QA: byte-checks the board templates and the reference FIP, validates `board-profiles.json`, compiles the Python helpers, asserts the source tree is complete and self-contained. Run by CI. |
| `scripts/resolve_board_profile.py` | Read one field of one profile out of `config/board-profiles.json`. |
| `scripts/apply_kconfig_fragment.py` | Apply a `.cfg` Kconfig fragment onto a `.config`. |
| `scripts/apply_board_policy.py` | Apply a board policy header/anchors to the source tree. |
| `scripts/apply_runtime_role.py` | Switch the default environment between the `persistent` and `ram-recovery` runtime roles. |

Building:

```bash
OPENWRT_SDK=/path/to/openwrt-sdk ./build.sh xg040-md
URSUS_FIP_DONOR=reference/md/ursusboot-test61-update.fip \
  OPENWRT_SDK=/path/to/openwrt-sdk ./build.sh xg040-md
```

```bash
OPENWRT_SDK=/path/to/openwrt-sdk ./build.sh xg040-md ram-recovery
```

`OPENWRT_SDK` (or the third positional argument) may point at an extracted OpenWrt SDK or standalone OpenWrt AArch64 toolchain; the cross compiler is located inside it automatically. Outputs land in `dist/<board>/`.

Boards, configs, templates and roles all come from `config/board-profiles.json` — `build.sh` hardcodes nothing and refuses unknown boards, unknown roles and roles a board does not allow. A board that is described but not yet buildable (no `config` declared) fails with an explicit message rather than a confusing build error.

### Donor FIP semantics

The FIP input to `build.sh` is **not a ready-made FIP that will be copied unchanged into the output**. It is a **donor/reference container** that supplies the proven Airoha platform lineage: BL31 and the other FIP entries, entry ordering/layout, certificate/checksum structure and the board-specific container budget. The build always compresses the freshly built `u-boot.bin` to Airoha LZMA1EXT/no-EOPM form and replaces only the donor's NT_FW/BL33 payload.

In other words:

```text
donor/reference FIP
        +
fresh current-source u-boot.bin
        |
        v
LZMA1EXT/no-EOPM BL33
        |
        v
repack donor container, replacing NT_FW/BL33 only
        |
        v
dist/<board>/ursusboot-update.fip
```

The canonical override is:

```bash
URSUS_FIP_DONOR=/path/to/proven-donor.fip \
  OPENWRT_SDK=/path/to/openwrt-sdk ./build.sh xg040-md persistent
```

Variable semantics:

| Variable | Meaning |
|---|---|
| `URSUS_FIP_DONOR` | **Canonical name.** Use this to override the board profile's `reference_fip` donor container. |
| `URSUS_FIP_TEMPLATE` | Compatibility alias for `URSUS_FIP_DONOR`; same donor semantics. |
| `URSUS_FIP` | Legacy compatibility alias; despite the old name, it is also treated as a **donor**, never flashed/copied as-is. |

If none of these variables is set, the board profile's `reference_fip` is used. The resulting `ursusboot-update.fip` is then checked to ensure that its NT_FW/BL33 entry is byte-for-byte the `u-boot.lzma` produced by the same build before the 512 KiB install image is emitted.

Each build also writes `dist/<board>/SHA256SUMS` for the artifacts produced by that build. There is intentionally no repository-wide root `SHA256SUMS`: Git already identifies source blobs, while a hand-maintained whole-tree checksum manifest becomes stale as soon as the tree changes.

The runtime role is applied **at source level** before the build (`ram-recovery` rewrites `bootcmd` in the default environment), but only in the build's own work copy `work/<board>-<role>/u-boot`: `build.sh` never modifies `src/u-boot`, so roles and boards can be built one after another from the same checkout. The full pipeline (source transforms, board policy, identity, UBI preloader pin, fragments) is described in [docs/BUILDING.md](docs/BUILDING.md).

### Runtime roles

| Role | `bootcmd` | Purpose |
|---|---|---|
| `persistent` | `ursusdispatch` | Normal persistent supervisor boot from flash. |
| `ram-recovery` | `ursusweb;true` | RAM-only WebFailsafe recovery: go straight to the web UI and never touch the boot path. |

## Installing or updating UrsusBoot

The **recommended way to flash a freshly built `ursusboot-update.fip` is UrsusFlasher**. It is the operator-side installer/orchestrator for Windows and Linux and already knows the safe transports and verification sequence.

For supported hardware it can use whichever path is available:

- **UrsusBoot WebFailsafe** — upload the freshly built FIP through the bootloader web interface and let the normal update path validate, write and read back the bootloader;
- **stock Nokia Linux/root access** — transfer the image through the stock system, verify it, select the appropriate MTD writer and verify a full readback before reboot;
- **UART / Airoha Brick Mode** — use the serial recovery path when the web interface or stock Linux is unavailable, including BootROM/XMODEM recovery on a bricked unit.

For a custom locally built port, UrsusFlasher can also be used as the transport/orchestrator even before that board becomes a first-class built-in profile. In other words: **build the FIP here; let UrsusFlasher do the tedious and dangerous part whenever possible.**

The manual procedures below are the fallback/expert paths.

### Route A — stock Linux over root shell

All preconditions must hold before a write:

```sh
cat /proc/mtd
# mtd0 must be the bootloader partition: size 00080000, erase 00020000

cat /sys/class/mtd/mtd0/bad_blocks
# must report 0

command -v dd sha256sum
```

Back up the whole 512 KiB boot area and move that backup off the router:

```sh
dd if=/dev/mtd0 bs=131072 count=4 of=/tmp/mtd0-backup.bin
sha256sum /tmp/mtd0-backup.bin
```

A backup that exists only in `/tmp` is not a backup. Copy it to the PC and verify the same SHA256 there.

After transferring `ursusboot-install-mtd0.bin` back to the router, verify its SHA256 before writing. Use **one** writer only; do not try another writer after the first one has started because erase may already have happened:

```sh
mtd write /tmp/ursusboot-mtd0.bin bootloader

# or
flash_erase /dev/mtd0 0 0 && nandwrite -p /dev/mtd0 /tmp/ursusboot-mtd0.bin

# or
flash_eraseall /dev/mtd0 && nandwrite -p /dev/mtd0 /tmp/ursusboot-mtd0.bin

# or
mtd_debug erase /dev/mtd0 0 0x80000 && \
mtd_debug write /dev/mtd0 0 0x80000 /tmp/ursusboot-mtd0.bin

sync
```

Before rebooting, read the entire boot block back and compare it with the image SHA256:

```sh
dd if=/dev/mtd0 bs=131072 count=4 2>/dev/null | sha256sum
```

If readback differs, **do not power-cycle**. Keep the running system alive and fix the write while recovery is still possible.

On OpenWrt, the boot MTD may be marked read-only. UrsusFlasher has dedicated support for that case, including its pinned `mtd-rw` path and the narrow `ursus-mtd-raw` writer.

### Route B — UART / XMODEM

Use a **3.3 V** UART adapter on TX/RX/GND, `115200 8N1`, no flow control.

If a U-Boot prompt is reachable:

```text
mtd list
loadx 0x8e000000
# send ursusboot-install-mtd0.bin with XMODEM

mtd erase bl2 0x0 0x80000
mtd write bl2 0x8e000000 0x0 0x80000
```

The partition name is layout-dependent. On factory layouts it is typically `bl2`; on canonical UrsusBoot/OpenWrt UBI layouts it may be `ursus-ubi-bl2`. **`mtd list` is authoritative; do not guess.**

For a unit with no prompt, Airoha BootROM recovery is two-stage:

1. Power off.
2. Hold Reset before applying power.
3. Send the proven preloader/BL2 over XMODEM.
4. Send the RAM-installer FIP over XMODEM.
5. Continue from the RAM-resident U-Boot without having touched NAND yet.

The currently hardware-proven MD BootROM stage-2 payload is the pinned alpha3 RAM-installer FIP used by UrsusFlasher. The `ram-recovery` role in this repository changes BL33 runtime policy to `bootcmd=ursusweb;true`, but **that alone is not yet a hardware proof that an arbitrary freshly repacked FIP is BootROM-stage-2 compatible**. Until that container/entry contract is validated on hardware, use UrsusFlasher's proven RAM-installer for brick recovery.

Once UrsusBoot is running, a freshly built persistent FIP can then be installed through WebFailsafe/UrsusFlasher with normal validation and readback.

## Built-in commands

UrsusBoot adds seven U-Boot commands. All of them are ordinary console commands and can be composed from the environment or typed by hand over UART.

| Command | Arguments | What it does |
|---|---|---|
| `ursusdispatch` | — | The boot policy. Samples the Reset button at boot; if held past the debounce window it latches recovery and enters WebFailsafe. Otherwise it picks a boot path from what is actually on NAND: UBI present → `ursusubiboot`; stock factory kernel present → direct `mtd read` + `bootm`; otherwise → `ursusstockboot`. **Every path that returns falls back to WebFailsafe rather than to a dead prompt.** |
| `ursusweb` | — | Runs WebFailsafe: brings up Ethernet and lwIP, serves the UI and HTTP API on `192.168.1.1:80`, and polls a live UART shell in the same loop. Re-entry is a no-op (`URSUS_WEB_ALREADY_RUNNING`). |
| `ursusubiboot` | — | Boot OpenWrt from the UBI `fit` volume. |
| `ursusstockboot` | `[master\|slave]` | StockBridge boot with Nokia `tcboot` board-argument parity. |
| `ursusupdate` | `check\|write <addr> <len>` | Validate, and optionally write, an UrsusBoot FIP staged in RAM. |
| `ursussettings` | `reset` | Erase and recreate only `rootfs_data` on an OpenWrt UBI or factory layout. Firmware and bootloader are untouched. |
| `ursuslanled` | `status\|enable` | Nokia LAN2-LAN4 hardware PHY LED routing. |

### Environment scripts

`defenvs/<soc>_<board>_env` holds the default environment. The useful entry points:

| Variable | Role |
|---|---|
| `bootcmd` | `ursusdispatch` — the dispatcher above. |
| `boot_tftp`, `boot_tftp_forever` | Netboot a recovery image, optionally in a retry loop. |
| `boot_tftp_write_fip`, `boot_tftp_write_bl2` | Fetch and write the bootloader over TFTP. |
| `ubi_write_production`, `ubi_read_production` | Write/read the OpenWrt `fit` volume. |
| `ubi_write_fip`, `ubi_create_env`, `ubi_format` | UBI volume management for the boot area. |
| `ethaddr_factory` | Refresh `ethaddr` from the `ri` volume on every boot, log the source explicitly, and fall back to the persisted MAC or finally a random recovery MAC if RI is unavailable/invalid. |
| `reset_factory` | Recreate both environment copies from compiled defaults, refresh the RI MAC, then save both redundant env copies so a factory reset does not lose deterministic Ethernet identity. |

> `ping` and `tftpboot` are shared-netif aware. While WebFailsafe owns Ethernet they borrow its live lwIP netif instead of tearing it down. Other network commands fail closed while that netif is active. From UART, `Ctrl-C` stops WebFailsafe; run `ursusweb` to start it again.

## Recovery threat model

UrsusBoot WebFailsafe is a **physical-recovery interface, not a general-purpose management plane**. Its security boundary is the recovery setup itself:

- the HTTP service has no user authentication or TLS;
- it listens on all IPv4 interfaces while WebFailsafe is active;
- `/api/console` exposes the real unlocked U-Boot command line rather than an allowlisted shell;
- nearby API endpoints can stage and commit firmware, UBI and bootloader writes after their normal confirmation checks.

Use WebFailsafe on a **trusted, isolated direct Ethernet link** between the recovery workstation and the router. Do not leave the recovery interface attached to a shared LAN, switch fabric, Wi-Fi bridge, ISP/uplink network or any other untrusted L2 segment. Anyone who can reach WebFailsafe over the network should be treated as having recovery-level access comparable to someone with physical UART access.

This is an intentional recovery tradeoff: physical access already exposes UART/BootROM recovery, so UrsusBoot prioritizes deterministic de-bricking and a fully capable console over an account/authentication layer inside the ~512 KiB bootloader budget.

## Recovery MAC identity

The recovery MAC is derived from the board's `ri` volume by `ethaddr_factory`, which `preboot` runs on **every** boot, not once per lifetime. `reset_factory` re-derives and saves it after wiping the environment, so a FIP write no longer leaves the device without a stable identity.

Two ordering facts matter when reading a boot log, because U-Boot brings the Ethernet device up **before** `preboot` runs:

```text
board_r.c  INITCALL(initr_net)      -> eth probe -> eth_post_probe()
board_r.c  INITCALL(run_main_loop)  -> main_loop() -> preboot -> ethaddr_factory
```

- If the environment already holds an `ethaddr` — the normal case once the MAC has been saved — the probe simply adopts it and nothing random happens.
- If the environment holds none (a fresh unit, or the first boot after `reset_factory` wiped it), `eth_post_probe()` generates a random MAC, **writes it into the environment and programs it into the controller**, printing `Warning: <dev> (ethN) using random MAC address - <mac>`. Only afterwards does `ethaddr_factory` run and correct the environment from `ri`.

So on a boot log, `Warning: ... using random MAC address` means the environment had no MAC at that moment; it does not by itself mean the fix failed. What must follow it is `URSUS_MAC_SOURCE=RI ethaddr=…`. A generated address is always locally administered (the `0x02` bit of the first octet is set — `x2:`, `x6:`, `xa:` or `xe:`), so it is trivially distinguishable from a factory Nokia address.

The random fallback is deliberately kept rather than removed: a unit whose `ri` volume is damaged still has to reach WebFailsafe over the network, and that is exactly the de-bricking case. A missing MAC would make `eth_post_probe()` fail with `Error: No valid MAC address found` and take recovery-over-network away when it is needed most. `WARN:` lines from `ethaddr_factory` name which fallback was taken.

Both board configurations set `CONFIG_ENV_OVERWRITE=y`. Without it the `ethaddr` environment flag is `mo` (write-once, see `include/env_flags.h`), every rewrite after the first `saveenv` is refused, and `ethaddr_factory` would report a spurious `URSUS_MAC_RI_READ_FAIL` on every boot while being unable to correct a wrong address. QA asserts this for both boards.

## Web UI

WebFailsafe serves one self-contained page from flash — no external assets, no CDN, RU/EN switchable.

![UrsusBoot WebFailsafe on Nokia XG-040G-MD after a completed STOCK->UBI migration](docs/images/webfailsafe-xg040g-md-t71.webp)

*UrsusBoot 0.1.0-alpha5-t71 on a Nokia XG-040G-MD (AN7581, SkyHigh SPI-NAND) right after a verified Nokia STOCK -> OpenWrt UBI migration (UrsusFlasher ONE-KEY): every migration step OK, diagnostics report the volumes as verified by the migration, and after **Reboot into OpenWrt** the open tab notices the router has left UrsusBoot.*

Layout:

```text
+-----------------------------------------------------------+
| UrsusBoot   <bear>                              [RU] [EN]  |
+-----------------------------------------------------------+
| tile: model/SoC | tile: layout | tile: flash | tile: state |
+---------------------------------+-------------------------+
| Install OpenWrt                 | UrsusBoot status        |
|   [ drop / pick firmware file ] |   version, build        |
|   [x] keep settings             |   layout, FIP, FIT      |
|   [Check firmware]              |   NAND geometry         |
|   [Install OpenWrt]/[Update]    |   UBI PEB/LEB counters  |
|   [OpenWrt UBI migration]       |   bad blocks            |
|   [Reset OpenWrt settings]      |   network state         |
|   validation result + reasons   |   [Reboot into OpenWrt] |
+---------------------------------+-------------------------+
| Tabs: Validation log | U-Boot console | Initramfs/FIT |    |
|       Update UrsusBoot                                     |
+-----------------------------------------------------------+
| Diagnostics (operation log, progress, stage, transaction)  |
+-----------------------------------------------------------+
```

The left column is the main firmware channel, the right column is read-only state plus the reboot control, and the tab strip holds the expert tools. Status is polled from `GET /api/status`; the log from `GET /api/log` and `GET /api/operation-log`.

### What each button does

Every button that can write requires an explicit confirmation header, and **no write happens inside the HTTP handler**: the endpoint validates, arms a pending operation, answers, and the NAND work then runs in the `ursusweb` main loop where progress is reported. Reboot is always manual.

| Button | Endpoint | Confirmation | Preconditions | Effect |
|---|---|---|---|---|
| **Check firmware** | `POST /api/firmware-begin` + `…/firmware-chunk` | — | — | Stages the file into RAM and classifies it. Read-only. |
| **Remove file** | `POST /api/discard` | — | — | Drops the staged image and its metadata. |
| **Install OpenWrt** | `POST /api/install-openwrt-stock-layout` | `INSTALL-OPENWRT-STOCK-LAYOUT` | Validated non-UBI sysupgrade; layout `STOCK` or `OPENWRT_STOCK_LAYOUT` | Arms the stock-layout install. |
| **Update OpenWrt** | `POST /api/install-ubi` | `INSTALL-UBI` + `X-Ursus-Keep-Settings: 1\|0` | Validated UBI sysupgrade; layout `OPENWRT_UBI`; no other operation active | Starts the UBI update. Answers `reboot: MANUAL`. |
| **OpenWrt UBI migration** | `POST /api/install-ubi` | `INSTALL-UBI` + `X-Ursus-Keep-Settings: 0` | Validated UBI sysupgrade; layout `STOCK`/`OPENWRT_STOCK_LAYOUT`; validated UBI preloader **and** a valid 128 KiB BL2 candidate | Reformats NAND to the canonical UBI layout. BL2 is committed last. |
| **Reset OpenWrt settings** | `POST /api/reset-openwrt-settings` | `RESET-OPENWRT-SETTINGS` | An OpenWrt layout; no operation active | Erases and recreates only `rootfs_data`. |
| **Check initramfs** | `POST /api/initramfs-begin` + `…/initramfs-chunk` | — | — | Stages and validates a standalone FIT. Read-only. |
| **Boot once** | `POST /api/expert/boot-once` | — | A validated bootable FIT | Boots the staged FIT from RAM. Writes nothing; `automatic_sysupgrade: false`. |
| **Validate UrsusBoot FIP** | `POST /api/ursus-fip-begin` + `…/ursus-fip-chunk` | — | — | Stages and validates a FIP. Read-only. |
| **Update UrsusBoot** | `POST /api/update-ursusboot` | `UPDATE-URSUSBOOT` | Fully received, validated FIP; no migration or FIP update active | Writes the bootloader FIP with readback verification. |
| **Reboot into OpenWrt** | `POST /api/reboot` | `REBOOT` | **A flash operation must have completed** | Reboots. Refused with 409 at any other time. |
| **Run** (console tab) | `POST /api/console` | `X-Ursus-Command` | — | Runs the command on the real U-Boot command line and returns the captured output. No allowlist. |

### Preparation and flashing pipeline

```text
pick file
  -> POST /api/<kind>-begin      declare size, generation, filename
  -> POST /api/<kind>-chunk ...  stream into the RAM staging window
  -> classify + validate         container, FIT, hashes, fwtool metadata,
                                 supported_devices, layout applicability
  -> status/log show a class     OK or a specific refusal reason
  -> operator confirms           explicit button + confirmation header
  -> operation armed             endpoint answers, then the main loop works
  -> write + readback verify     progress, stage and transaction state
  -> manual reboot               only after a completed operation
```

Recognized image classes: OpenWrt non-UBI sysupgrade (tar), OpenWrt UBI sysupgrade (FIT with fwtool metadata), standalone FIT (Expert channel only), factory kernel and factory rootfs (recognized, never accepted by the main channel).

Refusals are typed rather than generic — `OK`, `UPLOAD_INCOMPLETE`, `BAD_CONTAINER`, `BAD_FIT`, `HASH_MISMATCH`, `METADATA_MISSING`, `DEVICE_MISMATCH`, `UNSUPPORTED_IMAGE_CLASS`, `IMAGE_TOO_LARGE`, `LAYOUT_UNSUPPORTED`, `OPERATION_LOCKED` — so the UI and any host orchestrator can explain exactly why an image was rejected.

### HTTP API

```text
GET  /                              UI
GET  /logo.svg  /favicon.svg        embedded assets
GET  /api/status                    full machine-readable state
GET  /api/log                       validation log
GET  /api/operation-log             flash operation log
POST /api/console                   run a U-Boot command (X-Ursus-Command)
POST /api/firmware-begin|-chunk     main firmware channel
POST /api/initramfs-begin|-chunk    expert FIT channel
POST /api/ubi-preloader-begin|-chunk  migration preloader
POST /api/ursus-fip-begin|-chunk    bootloader FIP
POST /api/discard                        drop staged firmware
POST /api/expert/discard                 drop staged initramfs
POST /api/ubi-preloader-discard          drop staged preloader
POST /api/ursus-fip-discard              drop staged FIP
POST /api/install-openwrt-stock-layout   install (confirmation required)
POST /api/install-ubi                    update or migrate (confirmation required)
POST /api/reset-openwrt-settings         rootfs_data reset (confirmation required)
POST /api/update-ursusboot               bootloader update (confirmation required)
POST /api/expert/boot-once               RAM boot of a validated FIT
POST /api/reboot                         reboot (confirmation + completed operation)
```

Upload headers: `X-Ursus-Total`, `X-Ursus-Generation` and `X-Ursus-Filename` on `begin`; `X-Ursus-Offset`, `X-Ursus-Total` and `X-Ursus-Generation` on each `chunk`. A generation mismatch invalidates the session rather than silently mixing two uploads.

## UrsusFlasher: the recommended host orchestrator

[UrsusFlasher](https://github.com/Medvedolog/airoha-router-ursusflasher) is the companion **Windows and Linux installer/orchestrator/backup tool**. UrsusBoot is deliberately usable on its own, but UrsusFlasher provides the convenient operator layer around it:

- detects known Airoha/Nokia models and current boot/storage state;
- performs backups and validates them;
- installs or updates UrsusBoot from Nokia stock Linux, OpenWrt or UrsusBoot Recovery;
- accepts a **freshly built local UrsusBoot FIP** and chooses the convenient supported path — WebFailsafe, stock-root flashing or UART/Brick Mode — instead of making the operator reproduce the low-level write sequence by hand;
- performs readback verification and recovery workflows;
- handles Airoha BootROM/XMODEM/UART recovery for bricked devices;
- can be used as a transport/orchestrator for a **custom locally built UrsusBoot**, including Airoha hardware not yet represented by a first-class UrsusFlasher board profile, through the explicit Airoha UART/Brick-mode recovery path.

In other words, **UrsusBoot is the bootloader/recovery framework; UrsusFlasher is the operator-friendly installer, backup and recovery workstation around it.**

## Baseline

The initial public standalone baseline is the TEST61 lineage used by the Nokia XG-040G-MD work, with subsequent board modularization for XG-040G-MF / AN7583 and other Airoha targets. Historical TEST57-TEST60 iteration scripts are intentionally not part of the public build surface; TEST61 is treated as the clean baseline.

## Porting model

Porting should be board-policy driven rather than fork driven:

```text
UrsusBoot core
  +-- common WebFailsafe / image / UBI logic
  +-- Airoha SoC support
  +-- board policy
  |     +-- NAND geometry
  |     +-- boot/FIP layout
  |     +-- Ethernet/reset quirks
  |     +-- identity locations
  |     +-- supported image classes
  +-- storage policy
```

See `docs/PORTING.md`.

## Credits and lineage

UrsusBoot exists because a substantial amount of bootloader and OpenWrt work came before it. Particular thanks and respect go to:

- **Daniel Golle (dangowrt)** — for the OpenWrt U-Boot/UBI installation model, recovery-oriented bootloader work and the broader idea that the bootloader can understand OpenWrt rather than merely chainload it: https://github.com/dangowrt
- **hanwckf** — for the MediaTek `bl-mt798x` work, failsafe Web UI, multi-layout and direct firmware installation ideas that became a reference point for the wider router community: https://github.com/hanwckf/bl-mt798x
- **Yuzhii0718** — for continuing and extending that ecosystem, including modern WebFailsafe, DHCP/recovery and Airoha/MediaTek bootloader work used as a practical reference: https://github.com/Yuzhii0718
- **OpenWrt developers** — for the platform, image formats, U-Boot integration and the SDK/toolchain this project builds against: https://github.com/openwrt/openwrt
- **U-Boot and Trusted Firmware-A developers** — for the upstream boot stack on which all of this ultimately rests.

UrsusBoot is not presented as an isolated invention. It is a compact Airoha-focused continuation of ideas developed across that community, with its own board-policy, recovery, validation and transactional safety work layered on top.

## Safety

A successful software build or CI run is **not** hardware validation. New board ports must be treated as unproven until tested on real hardware with a documented recovery path.
