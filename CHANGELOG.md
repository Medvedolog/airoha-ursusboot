# Changelog

This file records meaningful UrsusBoot milestones and, where relevant, the level of evidence behind them.

Evidence labels used here:

- **SOURCE** — source/configuration/documentation change exists in the repository.
- **QA PASS** — repository QA passed for the exact commit.
- **BUILD PASS** — the target build and packaging pipeline completed for the exact commit/run stated.
- **HW PASS** — the exact artifact/behavior was exercised successfully on real target hardware.

**QA PASS and BUILD PASS are not HW PASS.**

## 0.1.0-alpha5-t80 — published 2026-12-20

- **RELEASE / BUILD PASS / QA PASS:** standalone test packages for Nokia XG-040G-MD (AN7581) and XG-040G-MF (AN7583), from the same exact source commit [`e27da4f7`](https://github.com/Medvedolog/airoha-ursusboot/commit/e27da4f7dac5d93af26b44ae4b0d60acea2aae74). [T80 release](https://github.com/Medvedolog/airoha-ursusboot/releases/tag/v0.1.0-alpha5-t80) contains separate MD/MF ZIP files and `SHA256SUMS`; [build](https://github.com/Medvedolog/airoha-ursusboot/actions/runs/50664062407) and [QA](https://github.com/Medvedolog/airoha-ursusboot/actions/runs/50664062429) passed for that source.
- **T80 policy:** prohibit installing/updating OpenWrt stock-layout as a persistent UrsusBoot write target. Keep existing stock-layout as a diagnostic, backup and migration source only; route normal Nokia STOCK installations to canonical OpenWrt UBI. This avoids overwriting the persistent bootloader through the stock-layout `u-boot-env` eraseblock.
- **Kit synchronization:** [UrsusFlasher 0.2.80-dev R2 / test27](https://github.com/Medvedolog/airoha-router-ursusflasher/releases/tag/v0.2.80-r2-test27) pins the same T80 source commit for both MD and MF. UrsusBoot and UrsidoRescue release archives are separate artifacts; do not flash RAM recovery FIP persistently.
- **Hardware evidence as of 2026-12-23:** successful stock Nokia XG-040G-MD installations with T80 have been reported by operators. Exact R2/test27 asset identity and logs have not been independently reviewed; categorize as **USER-REPORTED SUCCESS / HW EVIDENCE PENDING**, **not** release-wide `HW PASS`. MF, UART backup-r1 and destructive rescue require separate hardware validation.

## 0.1.0-alpha5-t79 (branch `dev/ursusboot-http-backup`)

Two more console findings from the hardware run. The streaming backup is still
exactly t77.

- **A vanished WebSocket peer held the console slot forever (409).** A peer that
  disappears without FIN or RST (closed window, dead cable, sleeping PC) leaves
  the single `ursus_ws` slot occupied, and an idle console sends nothing that
  would make TCP notice, so every later connect got
  `409 another live WebSocket console is already attached` until `ursusweb`
  was restarted on the UART. `ursus_ws_service()` now pings every 10 s and drops
  a peer that has sent nothing for 60 s (`URSUS_WS_PEER_DEAD`). Time the main
  loop spent blocked in a command (`mtd read`, `loadx`) does not count as the
  peer's silence, so a healthy client is not dropped after a long command.
  UrsusFlasher answers pings (it always did).
- **`help` repeated the product version on every row.** Five command usage lines
  (`ursusupdate`, `ursusweb`, `ursusubiboot`, `ursusstockboot`, `ursusdispatch`)
  began with `UrsusBoot <version>`, which made the whole list noisy. The version
  stays in `version` and in the banner. The MD/MF board-policy transform that
  rewrites two of those lines was updated to match, and `qa.sh` now rejects a
  version in any `U_BOOT_CMD` usage text.
- Includes the t78 fix below.
- Evidence: SOURCE + repo QA (every new guard fails when its property is broken).
  No build, no hardware.

## 0.1.0-alpha5-t78 (branch `dev/ursusboot-http-backup`)

A one-line firmware fix found on the first hardware run of t77. Nothing else
changes; the streaming backup is exactly t77.

- **Erasing a typed character printed the text `\b \b`.** The UART/WebSocket
  shell (`ursus_uart_shell_poll()`) echoed a deleted character (Backspace or
  Ctrl-U) with `printf("\\b \\b")`. The doubled backslash is the two-character
  text backslash-b, not the BS byte, so the live console showed
  `dfdf\b \b\b \b` instead of erasing. Now `printf("\b \b")`. UrsusFlasher
  0.2.77 already repairs this text on the host side, so t77 is usable with it;
  t78 removes the cause. `scripts/qa.sh` asserts the C string.
- **Known, not changed here:** a Ctrl-C (0x03) received at the idle shell prompt
  stops WebFailsafe (`ursus_stop`), which drops the WebSocket console and the
  HTTP server until `ursusweb` is run again on the UART. UrsusFlasher 0.2.77
  therefore asks for a second Ctrl-C at the idle prompt.
- Evidence: SOURCE only until a build and a device run.

## 0.1.0-alpha5-t77 (branch `dev/ursusboot-http-backup`)

The read catalog and UBI volume streaming, and a corrected design for the
streaming backup itself.

- **The t76 design had a re-entrancy defect, fixed here.** t76 produced each
  span of a backup from inside the lwIP `tcp_sent`/`tcp_poll` callbacks. Since
  t74 `board_schedule_poll()` pumps lwIP from `schedule()`, which the SPI-NAND
  driver calls between pages, so the NAND read a callback started could be
  interrupted by a *nested* `tcp_sent` on the same connection. That nested call
  started a second refill on the same buffer and offset; the outer read then
  advanced the offset a second time, skipping a span. A nested `tcp_err` or
  close (a peer reset arriving mid-read, the ordinary way a long download ends)
  freed the connection and its buffer under the read that was still filling it.
  Found by reading the t74 yield path, not by a failing run; **t76 must not be
  used for backups.**
- The body is now produced by `ursus_dl_service()`, called from the main loop
  next to `ursus_console_service_pending()`, and it is the only caller of the
  refill. The callbacks only queue and acknowledge. A teardown that lands while
  a flash read owns the connection (`dl_busy`) only marks it dead; the read
  finishes the teardown when it returns. `scripts/qa.sh` asserts that no
  callback reads flash and that both teardown paths defer.
- `GET /api/backup/catalog` lists the live NAND MTD devices (name, root device,
  absolute offset in the root, size, erase and page size, whole device or
  partition) and, when UBI is attached, its volumes (name, id, static or
  dynamic, size). The offset is found by walking the parent chain, so a client
  can turn a partition into an `offset`/`size` range on the whole device
  without a console. The catalog does no flash I/O. It comes from the live lists, not
  a hard-coded map: reading a wrong range is harmless, so a read path needs no
  proven per-model partition table. On a Nokia stock layout it shows the DTS
  partitions (`bl2`/`ubi`), not the named stock partitions, which do not exist
  as MTD devices there; any range of the whole device is still readable with
  `offset`/`size`.
- `GET /api/backup/ubi/<volume>` streams one UBI volume whole. The volume is
  opened and closed around each read and never held between passes, because
  `ubi detach` from the expert console is not refused while a volume is open
  and a descriptor kept across passes could dangle. The device and the volume's
  size are re-checked on every pass, so a change under the stream aborts it
  instead of producing a wrong file. A volume with an interrupted-update marker
  is refused. No change to `cmd/ubi.c`: the read uses `ubi_read()` directly, so
  the per-call `Read N bytes from volume` line never appears.
- A stream that makes no progress for 60 s is aborted, and state-changing
  requests are refused only while flash is still being read, so a peer that
  stops reading cannot hold the flash and lock out a reboot for as long as TCP
  takes to give up.
- One stream at a time. While the live WebSocket console is connected every
  other HTTP request, these included, is refused (`ursus_ws_is_active()`), so a
  client must close the console before downloading.
- HTTP status lines for these paths now carry the right reason phrase (404 and
  500 used to say `Conflict`).
- Evidence: **QA PASS** and **BUILD PASS**, run `36539542258` on
  `92857c50ace4a69b0978dbce214464e747a66680`, MD artifact `11021240150`, MF
  artifact `11022310688`. BL33 against t76: MD 270314 -> 272184 (+1870 B, 54.2
  KiB free), MF 270938 -> 272649 (+1711 B, 58.7 KiB free); against t75: +2928 B
  and +2492 B.
- **HW PENDING.** No device has served a byte through this path yet.

## 0.1.0-alpha5-t76 (branch `dev/ursusboot-http-backup`)

> **Superseded by t77. Do not use for backups:** its refill ran inside lwIP
> callbacks and is not safe against the `board_schedule_poll()` re-entrancy
> described under t77. The BUILD PASS below proves only that it compiled and
> fit.

Streaming NAND backup over the recovery HTTP server, so a dump needs neither a
RAM staging buffer nor a second transport.

- `GET /api/backup/mtd/<name>[?offset=&size=]` sends the ECC-corrected main
  area of any live MTD device or partition straight into the HTTP response.
  The body is produced from flash as TCP drains it (16 KiB per refill, never
  spanning an eraseblock), so the whole 256 MiB chip streams in one request
  with no RAM staging and no DRAM-size precondition. `Content-Length` is the
  requested span, so a browser or `curl` gets a plain file with a progress bar.
- A bad eraseblock is emitted as `0xFF` and keeps its physical span, which is
  the format UrsusFlasher's F5 archives already use. OOB, OTP and the real
  content of bad blocks are not part of this format; it restores main-area
  data on compatible geometry and is not a forensic copy of the chip.
- The range must be eraseblock-aligned and inside the device, the name must be
  a live MTD device, and the request is refused while a UBI migration, a UBI
  update or a FIP update is active. Nothing on this path erases or writes.
- A read error aborts the TCP connection instead of truncating the body, so a
  short backup cannot be mistaken for a complete one.
- Why it replaces the previous shape: the T75 `tftpput` route staged 8 MiB at a
  time through RAM and needed a TFTP receiver on the PC, which is 32 round
  trips for a whole chip, a UDP port through the operator's firewall and a
  verified 128 MiB of DRAM. `tftpput` stays for explicit expert RAM exports;
  backups no longer depend on it.
- Credit where it is due: streaming the backup out of the HTTP server, and
  `0xFF` for bad eraseblocks, follow **pbs05** [`uboot-an758x`](https://github.com/pbs05/uboot-an758x)
  (`net/lwip/httpd.c`, `fs_read_custom`). UrsusBoot's own code is separate — see
  `docs/CREDITS.md` — but the idea is theirs and it is the better one.
- UBI volume streaming is deliberately not in this step: `ubi_volume_read()`
  prints a line per call, so it needs a quiet variant first. MTD streaming
  already covers whole-chip and per-partition dumps.
- Review fixes before any device ran it: a client reset (closed tab, Ctrl-C)
  left the MTD device pinned and the buffer lost because the `tcp_err` path
  freed the connection without releasing the backup; and the range check
  `offset + size > size` could wrap on u64 values from the query string. Both
  are fixed and guarded in `scripts/qa.sh`.
- Evidence: **QA PASS** and **BUILD PASS**, run `36492426186` on
  `2b14dd8cc5f72a19681b11822a24fd2341d68f1f`, MD artifact `11003014132`, MF
  artifact `11003138301`. BL33 cost against t75 (`1b30854c`): MD 269256 ->
  270314 (+1058 B, 56.0 KiB free), MF 270157 -> 270938 (+781 B, 60.4 KiB free).
- **HW PENDING.** No device has served a byte through this path yet.

## 0.1.0-alpha5-t75 (branch `test75-tftpput`)

- `tftpput <RAM-address> <size-hex> <PC-IP>:[port:]<filename>` sends a specified RAM
  range to a PC TFTP server. This is a deliberate expert command, not an
  automatic NAND dump or a WebFailsafe HTTP download. The operator must first
  place the exact bytes in RAM and know their length. No flash is written.
- The lwIP backend implements the command for both MD and MF. Its TFTP client
  borrows the live WebFailsafe netif when entered over the WebSocket console,
  without stopping Ethernet on return. An exhausted data retry is reported as
  failure rather than as a successful transfer. Profile contracts require
  `CONFIG_CMD_TFTPPUT` and the compiled command name.
- **SOURCE. QA/BUILD/HW pending until the corresponding exact runs.**

## 0.1.0-alpha5-t73 (branch `test63`)

BL33 size diet: UrsusBoot lives in BL33 and on the stock layout must fit the
Nokia bootloader window (`scripts/ci/check_bl33_budget.py`). At t71 MF used
96.5% (11.4 KiB left) and MD 90.6%.

- New fragment `config/ursusboot-size.cfg` for MD and MF disables what
  nothing in UrsusBoot, its default env, WebFailsafe, UrsusFlasher or
  UrsidoRescue uses: UBIFS (left on MF, already forbidden on MD: -30 KiB),
  GPT/part/EFI partitions, DHCP/SNTP, elf/booti/imxtract/unlz4/loads,
  askenv/editenv/source/random/uuid/smc/strings, long command help,
  FIT_VERBOSE, SHA512, and on MD standard boot/VBE/bootflow/ubiblock/block
  cache/NAND test commands. The same options were removed from
  `ursusboot-common.cfg`.
- Kept on purpose and now required by the profiles: `hash` (MF UART
  recovery runs `hash sha256`), crc32, cmp, loadb/x/y, tftpboot, wget+dns,
  ubi (+rename), itest/setexpr/iminfo/bootm, mii; `CONFIG_LZMA` is now
  explicit (FIP validation) - it used to arrive only via UBIFS on MF.
- Local builds with the real fragment pipeline (LZMA BL33): MD 299889 ->
  266162 (-33 KiB, ~60 KiB free), MF 320001 -> 263685 (-55 KiB, ~68 KiB free).
- WebFailsafe diagnostics show the UBI layout: a *UBI volumes* row lists
  every user volume (id, name, used / reserved size, static marker) and the
  free PEB count — the number that decides whether `fip.new` fits. Status
  JSON gains `ubi_vols` ([name,id,reserved_pebs,used_bytes,type]). Shown only
  while UBI is attached; cost < 1 KiB of LZMA BL33.
- Environment reset keeps `ethaddr` always (a device property);
  `rootfs_data_max` only when migrating an UrsusBoot env. `ursus_env_rev=73`
  (t72 envs are migrated).
- **HW PENDING.**

## 0.1.0-alpha5-t72 (branch `test63`)

Vanilla -> UrsusBoot reverse path (XG-040G-MD HW report): after restoring an
UrsusBoot FIP over Vanilla through UART, UrsusBoot loaded the environment
Vanilla had saved in `ubootenv`/`ubootenv2`. Its `bootcmd` replaced
`ursusdispatch`, so boot-held Reset, the red LED and WebFailsafe never ran and
Vanilla's autoboot/TFTP recovery (`Autoboot in 3 seconds`, TFTP of the
initramfs) took over. Mirror image of the t64 Vanilla-with-UrsusBoot-env stop.

- Environment ownership: UrsusBoot's default env now carries
  `ursus_env_rev=72`. From `main_loop()` before `preboot`/`bootcmd` (a direct
  hook: `CONFIG_EVENT` is off on MF) the loaded env is checked:
  - same revision: nothing;
  - no revision and `bootcmd` is not `ursusdispatch`: **FOREIGN** (Vanilla/
    stock), full reset to UrsusBoot defaults;
  - UrsusBoot env of another revision (pre-t72 envs have `ursusdispatch` but
    no revision): **MIGRATE**, reset keeping `rootfs_data_max` (written by the
    STOCK->UBI migration) and `ethaddr` (stock-layout MAC fallback).
  The reset is in RAM only (`URSUS_ENV_RESET scope=RAM flash_env=UNCHANGED`):
  saving at boot would let an UrsusBoot loaded into RAM over UART overwrite
  Vanilla's own environment; UrsusBoot's own writes persist it.
  Consequence: a foreign environment stays on flash until UrsusBoot's first
  own `saveenv` (STOCK->UBI migration, `rootfs_data_max`); anything reading
  the flash env meanwhile (OpenWrt `fw_printenv`/`fw_setenv`) sees it. Tools
  that switch UrsusBoot <-> Vanilla should invalidate `ubootenv`/`ubootenv2`
  themselves (Vanilla has no such guard).
- Stock layout: UrsusBoot keeps its environment only in UBI, so on the Nokia
  stock layout it never reads the Nokia env (mtd0 0x7C000); it runs on its
  compiled defaults and `ethaddr` falls back to the driver's random MAC (the
  factory MAC in the stock `ri` partition is not read yet - planned).
- Recovery no longer depends on the environment: if `bootcmd` does not run
  `ursusdispatch` and Reset is held, `ursusdispatch` is run directly
  (`URSUS_ENV_BOOTCMD_BYPASS`), so a hand-edited `bootcmd` cannot disable
  boot-held Reset -> WebFailsafe.
- Local full `u-boot.bin` builds (OpenWrt gcc 14.4) clean for both the MD and
  the MF tree; the hook is linked as a strong symbol in both. **HW PENDING.**

## 0.1.0-alpha5-t71 (branch `test63`)

Review fixes for the t70 UBI boot-FIP repair.

- An active `fip` that cannot be opened or read (ECC/corrupt) is classified
  **invalid** and repaired; t70 aborted with `UBI_ACTIVE_FIP_CLASSIFY_FAILED`
  in exactly the case repair exists for.
- UBI headroom: OpenWrt and the WebFailsafe OpenWrt update size `rootfs_data`
  to all free space, so an invalid `fip` plus the preserved `fip.old` left no
  room for the 1 MiB `fip.new` (`ubi create` failed). Before staging, free
  PEBs are checked; if short, a structurally broken active `fip` is removed
  (it cannot boot) and the repair continues as recovery-create with `fip.old`
  still preserved. An intact foreign FIP (identity mismatch, e.g. Vanilla) is
  never removed; otherwise the update stops with `UBI_NO_SPACE_FOR_FIP_NEW`.
- Recovery-create whose final verification fails no longer leaves the
  unverified image as the boot `fip`: it is quarantined as `fip.bad`.
- `build.sh` executable again (t70 Build failed with `Permission denied`).
- Local compile of `cmd/ursusupdate.o` (OpenWrt gcc 14.4, MD tree) clean.
- HW PASS (XG-040G-MD, SkyHigh S35ML02G300, UrsusFlasher 0.2.71 ONE-KEY):
  Nokia STOCK -> UrsusBoot t71 -> verified OpenWrt UBI migration, t68
  diagnostics green after the migration, OpenWrt booted after **Reboot into
  OpenWrt**.
- HW PASS (XG-040G-MD, SkyHigh S35ML02G300, UrsusFlasher 0.2.71 ONE-KEY
  Vanilla = item 4, UART log): full stock backup -> UrsusBoot t71 in mtd0 ->
  STOCK->UBI migration -> Vanilla replacement in normal mode
  (`ACTIVE_FIP state=VALID`, fip.new -> readback -> atomic promote, fip.old =
  UrsusBoot), `URSUS_VANILLA_ENV_RESET_OK`, Web reboot on attempt 1/3, fast BL2
  booted Vanilla from UBI `fip` with the default environment, OpenWrt booted
  unattended; UBI `fip` = pinned Vanilla FIP `0aac2e6b…170a`, br-lan MAC =
  factory MAC from `ri`. The fip repair paths themselves are still HW PENDING.

## 0.1.0-alpha5-t70 (branch `test63`)

T70 closes the second half of the UBI boot-FIP repair state machine and makes
the release payload contract symmetric between MD and MF.

- UBI self-update classifies active `fip` as **valid**, **missing** or
  **invalid** after attach. Missing/invalid repair is UrsusBoot-only; Vanilla
  replacement still fails closed unless active `fip` is healthy.
- Missing `fip`: T69 recovery-create is retained and `fip.old` is preserved.
- Invalid-but-present `fip`: `fip.old` is never removed or overwritten.
  Atomic rename quarantines invalid active `fip` as `fip.bad` and promotes
  validated `fip.new`; final-verify rollback restores the pre-operation active
  state while keeping `fip.old` untouched.
- WebFailsafe labels both missing and invalid states **Restore UrsusBoot**.
- Every buildable board declares `persistent_fip_donor`. MF now emits the
  canonical persistent-repair `ursusboot-update.fip` in addition to the
  BootROM/UART `ursusboot-runtime-ram.fip`; build checks BL31 preservation,
  BL33 round-trip and equality to `u-boot.runtime.lzma`.
- BUILD-INFO, SHA256SUMS, PROVENANCE and Release require/bind
  `ursusboot-update.fip` for both MD and MF.
- **SOURCE only until exact QA/build completes; HW PENDING.**

## 0.1.0-alpha5-t69 (branch `test63`)

Narrow recovery fix for an OpenWrt UBI layout where WebFailsafe is running but
the active `fip` volume is genuinely missing. The normal OpenWrt updater still
fails closed; the operator is guided to restore UrsusBoot first.

- A validated, board-correct UrsusBoot FIP can use a recovery-create path:
  `fip.new` -> byte-exact readback/validation -> UBI rename to `fip` -> final
  validation. BL2 is not modified.
- The path is UrsusBoot-only. Vanilla still requires an active `fip`.
- Existing `fip.old` is preserved; no fake backup is created when active
  `fip` did not exist.
- WebFailsafe reuses the existing FIP upload/update pane and labels the action
  **Restore UrsusBoot** when attached UBI proves `fip` missing.
- OpenWrt in-place update is not advertised or started when attached UBI proves
  the boot FIP missing/invalid; API returns `BOOTLOADER_REPAIR_REQUIRED`.
- No new recovery subsystem or large UI pane was added; existing validators,
  staging/readback and UBI rename machinery are reused.
- **SOURCE only until exact QA/build completes; HW PENDING.**

## 0.1.0-alpha5-t68 (branch `test63`)

WebFailsafe diagnostics after a completed STOCK->UBI migration (XG-040G-MF/t67
HW report: migration verified, OpenWrt booted after **Reboot into OpenWrt**, but
the Diagnostics panel showed `Boot FIP ✕ fip volume missing`, `OpenWrt system
image ✕ fit volume missing` and `UBI ✕ not attached`).

- t67 fixed only the *Last validation* row (`UBI_MIGRATION_VERIFIED`). The FIP,
  OpenWrt image and UBI rows still read the diagnostic UBI attach, which the
  migration backend leaves detached. With `UBI_MIGRATION_VERIFIED` and UBI
  detached they now read *Verified by the migration* / *Detached after
  verification*; a fresh boot still shows real missing volumes and attach errors.
- After the reboot the open tab kept polling `/api/log` and printed OpenWrt
  uhttpd's `404 Not Found`. A 404 there now says the router no longer answers as
  UrsusBoot and has probably rebooted into OpenWrt.
- UrsusBoot boot/update logic is unchanged from t67. HW PENDING.

## 0.1.0-alpha5-t67 (branch `test63`)

Corrective WebFailsafe release after a real XG-040G-MF/t66 STOCK->UBI run where
the migration completed and OpenWrt subsequently booted, but the operator reported
that the Web **Reboot into OpenWrt** button appeared not to act.

- Post-migration status no longer reports a false `UBI_ATTACH_FAILED` merely
  because the migration backend has detached UBI after fully verifying all seven
  volumes and BL2.  In that same completed WebFailsafe transaction the boot
  validation is reported as `UBI_MIGRATION_VERIFIED`; a fresh boot still treats
  a real UBI attach failure as an error.
- The reboot path now records request receipt, gate state, HTTP-200 queueing,
  grace expiry / forced timeout, reset invocation and a returned reset command
  through `ursus_logf()`, so the normal diagnostic bundle can identify where
  reboot stopped.
- A confirmed reboot POST has a 3-second bounded fallback: if the HTTP response
  never reaches the queued state, WebFailsafe still exits and resets instead of
  waiting forever on the TCP client.
- Platform reset is attempted up to three times if the U-Boot `reset` command
  unexpectedly returns.  A successful reset does not return; exhausted retries
  are logged and return failure.
- **SOURCE / QA target only until exact CI completes.  HW regression pending.**

## 0.1.0-alpha5-t66 (branch `test63`)

UrsusBoot itself is unchanged from t65. The release adds a Fudan-capable
RECOVERY_SAFE RAM U-Boot for BootROM/UART recovery, per board:

- The MedveFlasher RC18 RAM U-Boots used for UART stock restore, backup and
  bootloader recovery only know Fudan FM25S01A (checked in the shipped BL33),
  so on an FM25G02B board (e.g. the XG-040G-MD tested with t64) the UART path
  cannot see the NAND.
- build-release.sh rebuilds the same OpenWrt 3d1645ee U-Boot (+ PR 24025,
  FM25G01B/FM25G02B) with the RC18 contract: default environment exactly
  `scripts/recovery/rcsafe_env` (`bootdelay=-1`, `bootcmd`/`preboot` echo only,
  `medveflasher_recovery_safe=rc18`), saved environment only in the
  never-existing UBI volumes `RCSAFE00`/`RCSAFE002`. It is packed into the pinned
  RC18 FIP of the board (`recovery_safe_donor`; BL31 byte-exact) with the RC18
  encoder (known size, no EOPM): `recovery-safe-u-boot.fip`.
- PROVENANCE records the FIP, BL31 and BL33 digests. QA checks the environment,
  the config transform, both donors and the packing. HW PENDING (UART: item 7
  on an FM25G02B MD first, it writes nothing).
- HW PASS (XG-040G-MF, UrsusFlasher 0.2.66 ONE-KEY Vanilla = item 4): Nokia
  STOCK -> full backup -> UrsusBoot t66 -> OpenWrt UBI -> Vanilla FIP
  (`18b1650e…22b4cb`, UrsusBoot kept in `fip.old`); the t65 environment reset
  let Vanilla boot OpenWrt unattended (no stop at the prompt). The same route
  was HW PASS on XG-040G-MD with t64 plus a manual `env default -a`.

## 0.1.0-alpha5-t65 (branch `test63`)

Fix from the first t64 hardware run (XG-040G-MD): STOCK -> UrsusBoot -> UBI migration
and the Vanilla replacement all verified, the fast BL2 booted Vanilla
`U-Boot 2026.07-OpenWrt-r0-3d1645e` from UBI `fip`, but Vanilla loaded the
environment UrsusBoot had saved in `ubootenv`/`ubootenv2` during the migration
(`bootcmd=ursusdispatch`, no `bootmenu_N`) and stopped at `AN7581>` with
"bootmenu option 0 was not found". `env default -a -f; saveenv; saveenv; reset`
on the router booted OpenWrt (UBI `fip` = pinned Vanilla FIP, MAC from `ri`).

- After the promoted Vanilla `fip` verifies, both environment volumes are
  invalidated the way OpenWrt's own `reset_factory` does after a FIP write
  (0x800 zero bytes, read back): `URSUS_VANILLA_ENV_RESET_OK`. Vanilla then boots
  its default environment and first-boot setup. If the reset fails, the
  transaction rolls back to UrsusBoot (`URSUS_UPDATE_POSTCOMMIT_ENV_FAIL`).
- `URSUS_VANILLA_REPLACE_COMPLETE ... env=RESET ...`. HW PENDING.

## 0.1.0-alpha5-t64 (TEST64, branch `test63`)

Version string shortened to `0.1.0-alpha5-t64` (was `0.1.0-alpha5-UBIUX1-TEST64`); `UBIUX1` no longer distinguished anything. The release build applies OpenWrt PR 24025 (Fudan FM25G02B) before building the Vanilla U-Boot.

TEST64 adds the last leg of the STOCK -> OpenWrt path: replacing UrsusBoot by the Vanilla OpenWrt U-Boot, as a separate, explicitly named one-way operation. Evidence: **SOURCE**, **QA PASS** (standalone QA), local MD/MF builds with stand-in Vanilla FIPs. **HW PENDING.**

### Vanilla replacement (firmware)

- Reuses the UrsusBoot self-update transaction unchanged: UBI `fip.new` -> readback -> atomic `fip`->`fip.old`, `fip.new`->`fip` -> verify -> rollback. UrsusBoot is kept as `fip.old`.
- A separate candidate kind with its own validator (`ursus_vanilla_fip_validate`): U-Boot 2026.07 **without** UrsusBoot lineage, this board's compatible and not the sibling board's (from `boards/*.h`: `URSUS_BOARD_COMPATIBLE`, new `URSUS_BOARD_OTHER_COMPATIBLE`), and the **SHA256 pinned at build time** (`ursus_vanilla_fip_sha256`, all zero = none pinned = refused).
- OpenWrt UBI layout only, and only if the installed BL2 (NAND 0..128 KiB) equals the pinned fast BL2 (`ursus_ubi_installed_bl2_matches_pin`).
- The UrsusBoot self-update keeps its validators (MD in source, MF via its derivation) and never accepts a Vanilla FIP; the Vanilla path never accepts UrsusBoot.
- Console: `ursusupdate vanilla-check <addr> <len>`, `ursusupdate vanilla-write <addr> <len> REPLACE-URSUSBOOT-WITH-VANILLA`.

### WebFailsafe

- Own upload kind sharing the FIP stage buffer: `/api/vanilla-fip-begin|chunk|discard`; own operation `/api/replace-with-vanilla` with `X-Ursus-Confirm: REPLACE-URSUSBOOT-WITH-VANILLA`. `/api/update-ursusboot` is unchanged.
- `/api/status`: `vanilla_fip_pinned`, `vanilla_fip_valid`, upload progress, `bootloader_update_kind`.
- UI: "Replace UrsusBoot with Vanilla U-Boot" in the UrsusBoot update pane, enabled only after the pinned FIP validates; warns that WebFailsafe is gone after reboot (recovery: USB-UART).

### Build

- `scripts/ci/build-release.sh` builds OpenWrt `uboot-airoha` for the board variant (`uboot_variant` in the profile) in the same tree as the fast BL2, and `scripts/vanilla/make_vanilla_fip.py` assembles the Vanilla FIP from the **same donor FIP as the UrsusBoot FIP** with only NT_FW (BL33) replaced (MD: `repack_persistent_fip.rebuild`, MF: two-entry repack). BL31 and all other entries equal the UrsusBoot chain.
- `build.sh` pins it (`URSUS_VANILLA_FIP`, `scripts/pin_vanilla_fip.py`), checks the digest bytes are compiled in, ships `vanilla-u-boot.fip` (+ `vanilla-u-boot.bin`), records `VANILLA_FIP_SHA256` in BUILD-INFO and `vanilla_fip_sha256` in PROVENANCE.

## 0.1.0-alpha5-UBIUX1-TEST63 (branch `test63`)

TEST63 makes this repository the single firmware source-of-truth for the Airoha UrsusBoot line and the modular build contract real. `airoha-router-ursusflasher` consumes TEST63 artifacts from an exact commit of this repository.

### Modular build pipeline

- `build.sh` builds in `work/<board>-<role>/u-boot`; `src/u-boot` is never mutated.
- Pipeline per profile: source transforms -> runtime role -> env overlay -> **board policy** (`boards/*.h`, previously scaffolding) -> identity from `VERSION` -> optional UBI preloader pin -> full config + **Kconfig fragments merged and checked** -> compile -> per-profile packaging.
- Per-profile `config_require` / `config_forbid` and `binary_require` / `binary_forbid` contracts, including Fudan FM25G01B/FM25G02B SPI-NAND support, board identity and the UBI preloader digests actually compiled in.
- `BUILD-INFO.txt` per build (commit, epoch, donor digest, preloader pin).

### XG-040G-MF becomes a real persistent target

- `xg040-mf` now builds the persistent MF runtime from the same `src/u-boot`: the HW-cycled UrsusFlasher MF derivation (`scripts/mf/`) is applied as a source transform, the board policy supplies HDR3/SerDes/identity.
- Outputs `u-boot.runtime.lzma`, `ursusboot-runtime-ram.fip` (UART/BootROM RAM recovery) and `ursusboot-uart-preloader.bin`.
- MF donor FIP, UART preloader and the MedveFlasher FIP parser/encoder are vendored with provenance (`reference/mf/`, `scripts/mf/medve/`); MedveFlasher is no longer a build dependency.
- The MF runtime environment gains the RI-derived MAC logic already used on MD (`preboot=run ethaddr_factory`, `reset_factory`).
- Only the `persistent` role is offered for MF in this pipeline.
- Fixed an MD-only assumption in the WebFailsafe layout probe: `cmd/ursusweb.c` matched the stock slot header only against `HDR2`, so on XG-040G-MF (`HDR3`) `/api/status` reported `stock_fit=false` / `STOCK_INCOMPLETE` for a healthy stock layout. The board policy now substitutes `URSUS_BOARD_STOCK_HDR_MAGIC` there as it already did in `cmd/ursusstock.c` (MD unchanged: `HDR2`). Found through the UrsusFlasher TEST62 MF CI binary contract.

### Fast-scan BL2 and preloader pinning

- UrsusBoot accepts a STOCK->UBI preloader only if its SHA256 and the SHA256 of the 128 KiB BL2 candidate (`0x800 x 0xff` + preloader + `0xff` padding) equal digests compiled into `cmd/ursusubi.c`. A new BL2 is therefore rejected (`URSUS_UBI_PRELOADER_REJECT reason=sha256`) unless UrsusBoot is built for it.
- `scripts/pin_ubi_preloader.py` + `URSUS_UBI_PRELOADER=<preloader.fip> ./build.sh ...` compile in the digests of exactly that preloader; the build fails if an old digest survives.
- `scripts/atf/`: the ATF UBI scan fast-path patch, a hook that applies it inside OpenWrt's `Build/Prepare` (patching `build_dir` after `prepare` was silently lost when `compile` re-extracted the sources), and a BL2 -> preloader FIP wrapper byte-identical to `fiptool create --tb-fw`.
- `scripts/ci/build-release.sh` + `.github/workflows/build.yml`: fast BL2 (OpenWrt at `config/fast-bl2.json`) -> preloader FIP -> pinned UrsusBoot -> packaging -> `PROVENANCE.json`, for MD and MF.

### Evidence

- Local cross-builds of `xg040-md` and `xg040-mf` (OpenWrt SDK r35906), with and without `URSUS_UBI_PRELOADER` -> **BUILD PASS** (local, not CI).
- `scripts/qa.sh` including the new `scripts/qa-pipeline.sh` -> **QA PASS** (local).
- CI BUILD PASS and **HW PASS: pending**. The MF fast-BL2 STOCK->UBI path and the MF RI-derived MAC path have never run on hardware.

## Unreleased

### Documentation and project structure

- Reworked the standalone documentation into operator-facing guides:
  - `docs/BUILDING.md`
  - `docs/INSTALLING.md`
  - `docs/TESTING.md`
  - `docs/PORTING.md`
  - expanded `docs/PROVENANCE.md` and `docs/CREDITS.md`.
- Documented the WebFailsafe trust boundary: recovery is intended for a trusted isolated direct Ethernet link, not a shared/untrusted LAN.
- Documented donor-FIP semantics and the distinction between donor/reference input and newly repacked output.
- Documented the current porting boundary: full configs are authoritative today; Kconfig fragments/policy headers remain scaffolding until the build pipeline consumes them directly.
- Removed the stale repository-wide `SHA256SUMS`; each build continues to emit `dist/<board>/SHA256SUMS`.

Evidence: **SOURCE**, exact QA on the documentation expansion commit `7dc9833948b0cdf56e1765d718500e557620d01e`, run `35422876971` — **QA PASS**.

### Recovery MAC identity

- Moved factory-MAC restoration to the `preboot` path so `ethaddr_factory` runs on every boot.
- `reset_factory` now resets the environment, re-derives the MAC from `ri`, and saves both environment copies.
- Added typed diagnostics such as `URSUS_MAC_SOURCE=RI` and explicit fallback warnings.
- Kept `CONFIG_NET_RANDOM_ETHADDR=y` deliberately as the last-resort network-recovery path for damaged/missing identity storage.
- Added `CONFIG_ENV_OVERWRITE=y` to the XG-040G-MF configuration so a previously saved or wrong `ethaddr` can be corrected rather than being blocked by write-once environment flags.
- QA now asserts both `CONFIG_USE_PREBOOT=y` and `CONFIG_ENV_OVERWRITE=y` for the current MD/MF profiles.

Relevant commits:

- `9956b684be7e0665d5d17c9ac937e190a089b24c` — stabilize recovery MAC and document trust boundary.
- `fc861676a4f9f97598eb25b7dbb2339b301de771` — MF `CONFIG_ENV_OVERWRITE=y`.
- `e5ae5747091238d2ebc78bdb6726413b264b674c` — clean QA guards for the final MF/MAC state.

Evidence:

- Exact MD cross-build run `35368632518` on `3077533a9897423ede688b12889850aca252374d` — **BUILD PASS**.
- Artifact `ursusboot-xg040-md-macfix-build`, artifact ID `10556634434`, ZIP digest `sha256:bde86d1a632494e71474e65be74754ac71bde398f097d4f93ab79da7c658ae26`.
- Exact final QA run for `e5ae5747091238d2ebc78bdb6726413b264b674c` — **QA PASS**.
- Real-device MAC-stability acceptance remains pending — **no HW PASS claimed**.

### Shared lwIP ownership

- WebFailsafe, `ping`, and TFTP now share the active lwIP netif instead of tearing each other down.
- Network commands fail closed if an incompatible service owns the active interface.
- Fixed the `ping_raw_init()` error path so a borrowed WebFailsafe netif is not removed on failure.
- UART Ctrl-C cleanly stops WebFailsafe and returns to the U-Boot prompt; `ursusweb` can then be started again.
- Web-console commands are deferred out of the TCP receive callback and the connection/PCB is revalidated after execution.

Relevant commits:

- `63f874ed1ab9648e1b6ef06a879a3426eed35c5d` — shared WebFailsafe/ping/TFTP netif ownership.
- `82ad0f7a2b4059de45b80e1ee2bc11a67ef2b052` — QA guards for shared-lwIP ownership.
- `3afbaab26ee9637c2bae9309b34d3f0e118aafb8` — preserve borrowed WebFailsafe netif on ping init failure.
- `3212cc6e705a56d7f8865fdab379d48ff7efe0aa` — QA guard for the ping error path.

Evidence:

- Exact QA run `35272286737` for `82ad0f7a2b4059de45b80e1ee2bc11a67ef2b052` — **QA PASS**.
- Later MD cross-builds compiled the shared-netif source successfully — **BUILD PASS** for those builds.
- Full multi-operation hardware acceptance remains a separate **HW PASS** requirement.

### Standalone build and packaging

- Standalone repository made self-contained: source, configs, board templates, donor/reference inputs, packaging helpers and QA live in this repository.
- Build is data-driven through `config/board-profiles.json`.
- Runtime roles:
  - `persistent` → `bootcmd=ursusdispatch`
  - `ram-recovery` → `bootcmd=ursusweb;true`
- Build now always packages the freshly compiled U-Boot:
  - current `u-boot.bin`
  - Airoha LZMA1EXT/no-EOPM `u-boot.lzma`
  - donor/reference FIP repack with NT_FW/BL33 replacement
  - byte-identity verification of the embedded BL33
  - complete 512 KiB install image.
- Canonical donor override is `URSUS_FIP_DONOR`; `URSUS_FIP_TEMPLATE` and legacy `URSUS_FIP` are compatibility aliases with the same donor semantics.
- Added a FIP repack self-test that reproduces the reference container byte-for-byte when repacking its own NT_FW payload.

Evidence:

- MD persistent cross-build on `0c2c5c2b40e302abaf4f9f854e3c653f4b7f6256`, run `35274863868` — **BUILD PASS**.
- Raw U-Boot size: 861472 bytes.
- LZMA BL33 size: 292080 bytes.
- BL33 margin to first certificate boundary: 35,600 bytes (34.77 KiB).
- Generated FIP SHA256: `fcd5c167cb7c824d24f7585f93e0e398178b2bfc7e50e0f038e67cb57ee6a94f`.
- Generated 512 KiB install image SHA256: `ef0d75539d85b20f2b872355360cfad16c2eba2f2ccd68b31ca481783bf2570b`.
- This proves compilation and packaging, not real-device behavior.

### Board/profile state

- `xg040-md` — AN7581, complete persistent packaging profile with board template and proven donor/reference FIP.
- `xg040-mf` — AN7583, board template and build config present; persistent donor-FIP lineage is not yet declared in the profile.
- `xg140-md` — described as an intentional incomplete/scaffolded profile; `config`, `boot_area_template` and `reference_fip` remain null so the build fails explicitly rather than guessing.

## Historical development lineage — original UrsusFlasher repository

Before the standalone repository existed, UrsusBoot was developed inside
`Medvedolog/airoha-router-ursusflasher`. The most useful historical sources are the
published changelogs, the TEST57-TEST61 hardware-test notes, per-build `BUILD_INFO`
files, and later handoff documents on the development branches.

This section records that lineage because it explains why several present-day
standalone invariants exist. It does **not** mean every historical UrsusFlasher host
feature or experimental branch is part of the standalone UrsusBoot product.

### 0.1.0-alpha3 — emergency/BootROM baseline

Alpha3 became the pinned emergency boundary for the MD / AN7581 path.

Known artifacts from the original repository:

- persistent FIP: `ursusboot-md-0.1.0-alpha3-update.fip`
  - SHA256 `597071e178470bfda23aab9738ad7ddb0b25e9b21ef336fd3eceb39c39f983ce`
- RAM installer FIP: `ursusboot-md-0.1.0-alpha3-ram-installer.fip`
  - SHA256 `dc08ed0be1b1d68f6bc247ae45293e6ab0ca9df7695541b664e4060a145228c8`
- BL2: `ursusboot-md-0.1.0-alpha3-bl2.bin`
  - SHA256 `6f9c928bad500de0339bbfdfa354c17a7ac044f96c913f3a01301971d6cd659d`

The old repository explicitly describes this alpha3 RAM/BootROM chain as the exact
hardware-working emergency lineage. Later production FIPs were deliberately kept
separate from it: normal self-update must not silently replace the proven emergency
preloader/RAM-installer contract.

Evidence: **HW PASS** for the historical emergency lineage as documented by the
original UrsusFlasher payload/EMERGENCY contract. This does not automatically confer
BootROM-stage-2 HW proof on a newly repacked standalone `ram-recovery` FIP.

### 0.1.0-alpha4 — recovery hardening series

The alpha4 line was not one monolithic change; it accumulated several focused
hardware/recovery iterations.

#### HWFIX1

- disabled the production boot menu and retained `bootcmd=ursusdispatch`;
- retained the sticky 750 ms Reset-at-boot recovery trigger;
- enabled console recording used by the browser console path;
- added explicit re-entry/ownership behavior for WebFailsafe and lwIP;
- included the staged UBI-update/status work and LED diagnostics.

Historical artifact:

- FIP SHA256 `f07245f705227e981260984a63572f9ddee7bc0a8f482c353e2e278ff2bfb04f`.

The subsequent HWFIX2 build contract names HWFIX1 as its hardware-proven persistent
FIP base.

#### HWFIX2

- completed the recovery LED/error indication before NAND/UBI diagnostics;
- avoided a duplicate full raw-MTD bad-block walk on an already-known
  `OPENWRT_UBI` layout;
- expanded `/api/status` with boot/recovery reason, FIP/FIT state, UBI counters,
  board/SoC/DRAM/FDT and update result;
- kept one normal operator `y/N` for the destructive transaction.

Historical artifact:

- FIP SHA256 `f164ff4ac0f272550151c4f0d89cd154bd7b0d6eb9165c44c469caec9fc0138f`;
- NT_FW margin before the first certificate: 2631 bytes.

The HWFIX3 provenance file names HWFIX2 as the hardware-proven persistent base.

#### HWFIX3

- suppressed the generic 3-second U-Boot autoboot countdown without saving env;
- cleaned Web UI recovery/previous-image/PEB wording;
- unified firmware and initramfs/FIT staging at `0x90000000`, up to 64 MiB;
- removed the obsolete 16 MiB expert staging window;
- made the two staging consumers invalidate each other's metadata explicitly.

Historical artifact:

- FIP SHA256 `e8809b69712b5c3e57d3230a9bcd86048f1e02a58106229c06a7be45a35b97a7`.

The UIFIX1 build contract describes HWFIX3 as hardware-tested.

#### UIFIX1

A deliberately narrow UI-only descendant of HWFIX3:

- normalized the NAND bad-block label to `BadBlocks`;
- kept UBI corrupted-PEB reporting separate;
- changed no boot/reset/NAND/UBI/network/migration/staging policy.

Historical artifact:

- FIP SHA256 `a6d1977eed9eb08bb9960b6621322fdd20babe07fb36fdb178b61dedc09a8ad4`.

### 0.1.0-alpha4-FUDAN1 — Fudan SPI-NAND support

FUDAN1 carried forward the UIFIX1 behavior and added the OpenWrt FMSH/Fudan support
line for FM25G01B/FM25G02B, including the Quad-I/O dummy-cycle correction.

Historical build contract:

- OpenWrt baseline `3d1645ee26d6a2e20be71d7fa1716721bac78e53`;
- U-Boot v2026.07;
- raw BL33 SHA256 `a41a81a011e19d1498d5ff0773dfd6bf9bd4c56beb3e7a46ce4622a643a30703`;
- FIP SHA256 `ce43b56d86321ccb7657d2e9b7ddf58e811efc73927855bbb75e896c83b18600`;
- NT_FW margin 3133 bytes.

Its BUILD_INFO explicitly marked Fudan hardware as unverified at that point and
required a SkyHigh regression. Therefore the historical build is **SOURCE/BUILD
evidence**, not a blanket Fudan **HW PASS**.

### 0.1.0-alpha5-UBIUX1 — OpenWrt-aware UBI recovery/update

Alpha5-UBIUX1 was the major persistent-recovery expansion on top of FUDAN1:

- allowed `OPENWRT_STOCK_LAYOUT -> OPENWRT_UBI` through the Recovery migration
  backend already used for Nokia stock;
- preserved BOSA/RI/FIP through migration and committed full BL2 last;
- added the Web "Keep OpenWrt settings" path for UBI updates;
- added "Reset OpenWrt settings" and the U-Boot command `ursussettings reset`;
- created fresh/reset `rootfs_data` with MAX minus 16 free PEBs and persisted
  `rootfs_data_max`;
- selected staged UBI update when headroom allowed it, otherwise a direct
  Recovery-safe replacement.

Historical artifact:

- raw BL33 SHA256 `06397f68ba876e01ba6a07ebbdbbcfac1e5341b9d82926fd6b4a54ae1bf7e552`;
- FIP SHA256 `548c446555231ee1b6ec4666000831226e0749c576d702c06dc5f501a6f510db`;
- NT_FW margin 1313 bytes.

The original BUILD_INFO classified this as source/build/package QA pending hardware
regression.

### TEST57 — diagnostics, transport recovery and Web transaction behavior

`0.1.0-alpha5-UBIUX1-TEST57` added the first structured safety/diagnostic layer
around the alpha5 path:

- fixed the `/api/reset-openwrt-settings` route-prefix off-by-one;
- extended API status with NAND geometry and structured failure/transaction state;
- added `/api/operation-log`;
- added host-side failure diagnostic bundles and full status snapshots;
- added bounded HTTP upload retry/reconcile using generation/received/total;
- removed the generic automatic TFTP fallback after a Web error;
- recorded the long pre-U-Boot UBI scan as a separate BL2 performance issue rather
  than changing layout during a safety regression.

The original changelog records the main stock -> UrsusBoot -> OpenWrt UBI ONE-CLICK
path as having passed on a SkyHigh S35ML02G300 during the TEST57 cycle. That
hardware result applies to that tested path, not automatically to every later
TEST57-derived change.

### TEST58 — diagnostic capture and reboot/wait correctness

TEST58 focused on host/recovery observability and state transitions:

- every write-capable operation captured before/after status, operation log, Web log,
  console snapshot and operation metadata;
- ONE-CLICK waited for the new UrsusBoot Recovery instance rather than mistaking the
  old stock HTTP service for a successful reboot;
- the wait UI stopped displaying negative time;
- build date/version identity was made deterministic with a fixed release epoch.

The main ONE-CLICK hardware path was inherited from TEST57; TEST58 itself required
focused regression of its new behavior.

### TEST59 — settings UX, reboot and UBI headroom correction

TEST59 introduced the corrective set later carried into TEST60/61:

- restored visibility of the keep/reset-settings decision for a new operation after a
  previous COMPLETE/FAILED transaction;
- allowed `/api/reboot` after ordinary UBI update, not only migration/self-update;
- made machine/UART project log strings English printable ASCII;
- replaced the artificial "restore absolute 16 free LEBs" update gate with projected
  headroom logic that preserves the headroom actually present before the operation.

At this point the old FIP packing budget was nearly exhausted: the historical TEST59
NT_FW ended only 30 bytes before the first certificate.

### TEST60 / CONFIGTRIM1 — recover FIP headroom without changing recovery policy

TEST60 removed U-Boot subsystems not used by the recovery product:

- `CONFIG_CMD_UBIFS=n`;
- PXE/extlinux command/bootmethod support disabled;
- UBI, TFTP, WGET and `bootcmd=ursusdispatch` retained.

This reduced raw BL33 from 956088 to 860176 bytes and compressed BL33 from 327650 to
291237 bytes, restoring 36443 bytes of NT_FW margin. Runtime WebFailsafe/update/reset
logic was intentionally unchanged from TEST59.

Evidence: source/build/package QA; focused CONFIGTRIM1 hardware regression was still
required.

### TEST61 / SAFETYREG1 — standalone baseline

TEST61 closed a set of safety regressions discovered while testing the combined
UrsusBoot/UrsusFlasher flow:

- fixed split build identity between native `version`, `.scmversion`, Web/API and
  host metadata;
- stopped ONE-CLICK from automatically performing a second FIP update after a direct
  stock `mtd0` write/readback had already proved the installed bootloader;
- explicit FIP self-update reuses the expected attached UBI rather than detaching it;
- increased upload reconnect grace and required a new operator `y/N` before a new
  full transfer cycle after failure;
- made pre-operation upload/validation failure explicitly `NOT_STARTED` and
  recoverable for the next attempt;
- kept direct-stock install to one meaningful `y/N` after backup/preflight;
- separated production TEST61 metadata from the pinned alpha3 emergency BootROM
  lineage;
- made public-test packaging reproducible through fixed epoch and canonical ordering;
- retained CONFIGTRIM1.

Known baseline artifact imported into the standalone repository:

- `ursusboot-md-0.1.0-alpha5-UBIUX1-TEST61-update.fip`
- size: 503808 bytes
- SHA256: `3c922e4256b6047376a7d445006e6cb2a4485bb412747033a77defd15e42fcea`

Historical raw U-Boot SHA256:

- `43296d98686ada9e4e13c5a5a49430372abf45e9bd0fc8eae837920e8ba5224d`

Historical LZMA payload SHA256:

- `bec245ab0b10e3fffcc2f0a482c2c3b97b03577b4a03c436857243cd68ff9d29`

TEST61 sizes recorded by the old changelog:

- raw BL33: 860808 bytes;
- LZMA BL33: 291160 bytes;
- FIP: 503808 bytes;
- NT_FW margin: 36520 bytes.

The persistent-FIP layout carried into the standalone packer is:

```text
NT_FW / BL33 offset     0x27800
first certificate      0x77800
checksum               0x7ac00
FIP logical end        0x7b000
physical end           0x7b800
```

The original TEST61 release status was source/build QA with mandatory hardware safety
regression for the TEST61-specific safety changes. The standalone project therefore
treats TEST61 as the **historical persistent baseline**, while continuing to label
new standalone behavior according to its own QA/BUILD/HW evidence.

### 2026-09-09 onward — AN7583 / XG-040G-MF development

The old `feature/mf-an7583` line introduced the first board-family abstraction and a
native AN7583 RAM recovery target:

- MD/MF `BoardProfile` applicability/writer policy;
- RAM-only MF2 with `ENV_IS_NOWHERE`, `bootcmd=ursusweb`, persistent Ursus writers
  rejected with `-EROFS`;
- exact AN7583 build/artifact audits and checks against MD identity leakage;
- family-aware stock/recovery routing;
- later MF persistent-runtime Kconfig/environment work and device-derived candidate
  tooling.

The 2026-09-09 checkpoint explicitly labelled MF2/HWTEST4 as **STATIC QA PASS /
HW-TEST CANDIDATE**, not hardware proof. GitHub Actions run `34360701468` produced
artifact `ursusboot-mf2-ram1-an7583-hwtest4`.

This distinction matters to the standalone profile today: XG-040G-MF has a real
AN7583 source/config lineage, but its persistent donor-FIP contract is still not
declared in the standalone registry.

### 2026-09-13/14 — XG-140G-MD experiments and modular Airoha architecture

The original development repository then explored XG-140G-MD and extracted the
multi-board architecture that later informed the standalone tree.

Selected modularization commits on `feature/ursusboot-modular-airoha`:

- `5a7d36132fbbb02e8965b0366a7fc93f6b95fbb0` — board profile registry;
- `7254076cb7645dd51ad314afdfb316a1b6fb0d3e` — generic profile resolver;
- `39f81a506fc8f3b475bfe8f9fe0de39460bca88f` — MD board policy;
- `50312bdc3978ff2f81a2dbb99b5369239b5a4868` — MF board policy;
- `3e0e751e299b9023346751aec86fbc02a35734cb` — XG140 board policy;
- `e338a4093eef1d78adfc16e5f740ad84efa29556` — dispatcher/StockBridge policy split;
- `1b63eb06728c90e55700390d69fc2a996a8d1463` through
  `0a671eb35453593665d13ebcdd3a39f7da1c6b10` — runtime-role declaration,
  resolution and source-level verification.

The XG140 line also proved an important negative design rule: sharing AN7581 does not
make MD boot geometry/FIP policy portable. XG140 therefore requires its own native
geometry/container/recovery proof.

The present standalone repository intentionally keeps XG140 as an incomplete profile
(`config`, template and donor FIP unset) rather than promoting experimental
UrsusFlasher-era assumptions into a flashable build.

### TRANSITION / Vanilla work is a separate product track

The old modular branch also contains a large TRANSITION/Vanilla history and handoff
documents. That work reused pieces of UrsusBoot (WebFailsafe, stock-slot tooling,
Airoha networking and recovery mechanics) while aiming at a final **non-Ursus**
OpenWrt boot chain.

It is useful engineering archaeology but is not part of the persistent standalone
UrsusBoot version line. In particular, TRANSITION2 experiments, pregnant initramfs,
Vanilla BL2/FIP migration and UnameOne production payload work must not be presented
as released standalone UrsusBoot features.

Historical sources consulted for this reconstruction include:

- `docs/CHANGELOG_RU.md` / `CHANGELOG_EN.md`;
- `docs/CHANGELOG_DEV_RU.md`;
- `docs/TEST57_TEST_RU.md` through `TEST61_TEST_RU.md`;
- alpha4/alpha5 `BUILD_INFO` files under `payloads/md/ursusboot/`;
- `docs/XG140_HANDOFF.md`;
- `docs/MD_VANILLA_HANDOFF.md`;
- modular-Airoha design/specification documents on
  `feature/ursusboot-modular-airoha`.

## Hardware validation policy

A changelog entry may contain multiple evidence levels. The strongest label applies only to the exact behavior/artifact actually tested.

For new boards or major boot/recovery changes, a useful HW record should include:

- board/model and revision if known;
- exact UrsusBoot commit SHA;
- exact FIP/install artifact SHA256;
- toolchain/build run identifier;
- UART log;
- NAND/bad-block status;
- MAC/network acceptance;
- recovery-path result.

Never include serial numbers, GPON credentials, live-device identity dumps or private backups in public test records.
