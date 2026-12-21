# Sony A6000 (ILCE-6000) — Shutter Count Storage on the CXD90014 Platform

**English** | [Русский](README.ru.md)

> **TL;DR:** On ILCE-6000 firmware 3.21 the shutter counter is stored in `Backup.bin`,
> property `0x01850005`, at offset `+0x20` (`uint32`, little-endian). It counts
> **mechanical shutter-curtain events**: **+2 per frame with EFCS Off** and **+1 per frame
> with EFCS On**. The value before a capture is written to the file's Sony EXIF
> `ShutterCount` / `ShutterCount2`. A reversible hardware write test confirmed that the
> field is writable and persists across a power cycle.

Research notes on where the Sony A6000 stores its shutter actuation counter, how the
value reaches the EXIF metadata of captured files, and how to read or restore it safely
through the camera's own `Backup` interface.

> **Scope note.** This repository contains sanitized research notes only. It does **not**
> include personal camera dumps, serial numbers, photos, or a ready-to-use editing
> application. The companion GUI tool is kept separate and private. Nothing here is a
> substitute for a full NAND backup and a recovery plan.

---

## 1. Key finding

On a **Sony ILCE-6000 running firmware 3.21** (SoC **CXD90014**, "BIONZ X"), the shutter
counter is stored in the camera settings store **`Backup.bin`** (BK4 format, partition
`nflasha2`, mounted as `/setting`):

| Item | Value |
|---|---|
| Backup property ID | **`0x01850005`** |
| Property size | 256 bytes |
| Property attribute | `0x000a` (write-protection bit `0x0001` is **not** set) |
| Counter offset inside property | **`+0x20`** |
| Data type | **`uint32`, little-endian** |
| Counter semantics | **Mechanical shutter-curtain events**: +2 per frame with EFCS Off, +1 per frame with EFCS On |
| Container | `Backup.bin` (BK4), `nflasha2` → `/setting/Backup.bin` |
| Persistence | RAM copy updated by `Backup_write`; written to flash by `Backup_sync_all` |

In the same 256-byte block, `+0x24` is another `uint32` that advances by **+1** per still
capture in the observed tests. Its exact internal meaning has not been proven; `+0x20` is
the field that matches the count reported in file metadata.

### Relation to EXIF

The value recorded in a captured file's Sony MakerNotes tags **`ShutterCount`** and
`ShutterCount2` is the value of `0x01850005 + 0x20` **at the moment of capture, before the
post-capture increment**. The increment after a frame depends on the electronic front
curtain shutter setting:

| Setting | Mechanical curtains per frame | `+0x20` after a frame |
|---|---|---:|
| **EFCS Off** (`Front Curtain Shutter = Off`) | front + rear (both mechanical) | **+2** |
| **EFCS On** (`Front Curtain Shutter = On`) | rear only (front is electronic) | **+1** |

Both cases were verified on real hardware. Observed pattern with EFCS Off (values
anonymized; `N` is the value before the first frame):

| State | `0x01850005 + 0x20` | `+0x24` | EXIF `ShutterCount` of the resulting file |
|---|---:|---:|---:|
| Before frame 1 | `N` | `M` | — |
| Frame 1 (JPEG) | — | — | `N` |
| After frame 1 | `N + 2` | `M + 1` | — |
| Frame 2 (RAW) | — | — | `N + 2` |
| After frame 2 | `N + 4` | `M + 2` | — |

With EFCS On the same experiment moves `+0x20` by **+1** per frame instead of +2. This
shows that `+0x20` is not a simple frame counter: it counts mechanical curtain events.
Note that tools which interpret the EXIF `ShutterCount` tag as a number of exposures will
see larger steps when EFCS is Off; keep the EFCS setting in mind when comparing counts.

### Reversible hardware write test

A controlled test was performed on the real camera:

1. The full 256-byte property `0x01850005` was read through the firmware updater shell.
2. **Only** bytes `+0x20..+0x23` were changed to the test value `100000` (`0x000186A0`).
3. The complete 256-byte block was written back with the camera's own `Backup` write path
   and synchronized to flash.
4. After a power cycle, the value **100000** persisted on flash and was read back from the
   camera.
5. One test RAW frame was captured (EFCS Off). ExifTool (and an online shutter-count
   checker) reported **`ShutterCount = 100000`** for that file; the field then advanced to
   `100002` (+2 with EFCS Off; with EFCS On it would advance by +1).
6. The original value was written back, synchronized, power-cycled, and verified. The
   restore also persisted.

This confirms that the property is writable and that modifying only the `+0x20` field is
sufficient to change the shutter count reported for subsequent captures.

---

## 2. Background: `Backup.bin` and the Darwin block

`Backup.bin` is a BK4 settings database stored on `nflasha2`. Its header contains the
destination address, `BK4` cookie, subsystem/property counts, data offset/size and a byte-sum
checksum. The property table maps 32-bit IDs (`subsystem << 16 | index`) to attributes and
data offsets. Property `0x01850005` belongs to subsystem `0x0185`.

According to the reverse-engineering notes in
[`nicolvus/a6000-fw-decomp`](https://github.com/nicolvus/a6000-fw-decomp), `0x01850005` is a
256-byte image of Darwin RAM `0x20000600` — a ring of 24 entries plus counters — which the
BIONZ side keeps synchronized with the NVRAM property. Do not confuse it with the Darwin
timing/calibration properties `0x01850000` / `0x01850001`; those are separate blocks and
must not be edited for a shutter-count task.

The same repository documents that `Backup_write` changes the RAM copy immediately, while
the on-flash file is written only by `backupfile_save()` (sleep/power-off) or
`Backup_sync_all()` (the camera's Backup sync helper). In firmware 3.35,
`/tmp/usbsync.sh` polls a USB-power property and invokes that helper whenever it changes — a
useful illustration of why an explicit sync step is required for changes to survive a cold
power cycle. The hardware test above used the updater shell's equivalent Backup
synchronization operation on firmware 3.21.

---

## 3. How the counter was located

1. **Read-only baseline dump.** The whole `/dev/nflasha` device was pulled over USB through
   Sony-PMCA-RE's `updatershell` (`pull /dev/nflasha` only; no raw partition writes).
   The dump was kept local and never published.
2. **Extract and parse `Backup.bin`.** The two identical copies of `Backup.bin` were located
   in the `nflasha2` partition and parsed as BK4 property tables.
3. **Controlled capture snapshots.** A read-only dump of `nflasha2` was taken before and
   after single still captures (first JPEG, then RAW), with known settings. Every changed
   property was compared byte-for-byte.
4. **Ruling out earlier candidates.** Older community reports pointed at `0x003c032d` and
   `0x003c0339`. In this experiment those two properties did **not** follow shutter
   actuations as such: they changed only when an image was saved to the memory card and
   behaved as media/content counters. They are not the shutter counter.
5. **Finding the real counter.** Property `0x01850005` changed on every capture. With
   EFCS Off its `+0x20` field moved by +2 per frame while `+0x24` moved by +1; a follow-up
   test with EFCS On showed `+0x20` moving by **+1** per frame. The values at rest matched,
   in order, the Sony `ShutterCount` and `ShutterCount2` tags read by ExifTool from the
   resulting JPEG and ARW files.
6. **Independent EXIF confirmation.** ExifTool was used on the copied files:

   ```bash
   exiftool -a -G1 -s photo.ARW | grep -Ei 'ShutterCount|Quality|ReleaseMode'
   ```

   Both files contained `[Sony] ShutterCount` and `[Sony] ShutterCount2` with the expected
   pre-increment values. JPEG also contained the tags; an online checker simply did not
   parse/update a JPEG reliably, while ExifTool did.
7. **Reversible write test.** See §1 above: test value `100000` → persisted → appeared in
   the next RAW's EXIF as `100000` → restored and verified.

---

## 4. Safe reading and writing protocol

The safest approach is to use the camera's own `Backup` read/write API through
Sony-PMCA-RE's `updatershell`, not to overwrite `Backup.bin` or `nflasha2` blindly from the
host.

### 4.1 Preparation

- Use a **charged battery** (the Sony updater refuses to start with `Low battery`), a
  reliable USB data cable, and MTP mode (`USB Connection = MTP`).
- Have a recovery path planned before writing anything. Keep a full read-only NAND dump
  and/or at least a complete copy of `Backup.bin` on another device; record SHA-256 hashes.
- Do not publish dumps or `Backup.bin` from your own camera: they contain serial numbers,
  calibration data and other personal information.
- When switching from MTP to the updater mode, the camera screen may ask for confirmation.
  Press **OK** on the camera when prompted. If the operation times out before confirmation,
  no write command has run yet.

### 4.2 Reading the current counter

1. Take a fresh read-only backup of `nflasha2` (or the whole `/dev/nflasha`) and extract
   `Backup.bin`; keep its SHA-256.
2. Via the updater shell, read the whole property: `bk r 0x01850005`.
   Alternatively read `Backup.bin` offline with a BK4 parser.
3. Read 4 bytes at offset `+0x20` as little-endian `uint32`.
4. To cross-check, capture a RAW frame and run ExifTool on the file: `[Sony] ShutterCount`
   and `ShutterCount2` should equal the property value before that capture's increment.

### 4.3 Writing a value (safety requirements, not a how-to)

This repository deliberately does **not** provide a copy-paste write recipe or a turnkey
editing tool. A write should only be considered by someone who accepts the risks in §7 and
has a verified recovery path. The minimum safety requirements are:

- Keep a verified full NAND backup and/or a complete copy of `Backup.bin` with its SHA-256
  on another device before changing anything.
- Read the **entire current 256-byte block** first. Never construct the block from stale
  data: the camera itself updates other bytes in this block over time.
- Change **only** bytes `+0x20..+0x23` (little-endian `uint32`). Keep all other 252 bytes
  byte-for-byte identical.
- Perform the update through the camera's own `Backup` property write mechanism, then read
  the property back to confirm the RAM copy changed.
- Explicitly synchronize the Backup store to flash through `Backup_sync_all`; without this
  step a change can disappear on a cold power cycle.
- Power-cycle the camera, read the property again, and confirm the value survived.
- Capture one test RAW frame and check ExifTool's `ShutterCount`. If the edited value `X`
  was stored, the next frame will report `X` and the stored field will afterward advance to
  `X + 2` (EFCS Off) or `X + 1` (EFCS On).
- To roll back, restore the saved original block/value with the same sequence and verify
  after a power cycle.

Never touch unrelated IDs, calibration blocks, `nflasha1`, the loaders, WBI, Darwin
firmware, or partition tables for this task. Do not choose arbitrary values without
understanding the field: this research is intended for diagnostics, repair synchronization
and education, not for misrepresenting a camera's wear.

---

## 5. Compatibility with other CXD90014 cameras

The CXD90014 platform is shared by many Sony models (66 device entries in `fwtool.py`'s
`devices.yml`), including selected examples such as the ILCE-5000, ILCE-5100, ILCE-6300,
ILCE-6500, ILCE-7 / 7R / 7S, ILCE-7 II / 7R II / 7S II, DSC-RX100 III / IV / V,
DSC-RX10 II / III, RX1R II and RX0.

**No compatibility beyond ILCE-6000 firmware 3.21 has been verified in this work.** The
`Backup.bin` property ID, block size, offset, attribute and even the exact mapping to EXIF
may differ by model, firmware version, region or sensor/board variant. Treat these notes as
a method to verify on another model, not as a universal ID table. Test read-only first on
any other camera and compare snapshots before and after one known capture.

---

## 6. Unverified points and limitations

- The exact internal meaning of `+0x24` (advances by +1 per frame in the observed tests)
  is not confirmed.
- EFCS On and Off were both tested for `+0x20`; bursts, movie recording, bracketing and
  electronic-shutter variants were not characterized.
- `usbsync.sh` is documented in the 3.35 community firmware; on 3.21 the same persistence
  was achieved with the updater shell's Backup sync operation. Do not assume
  `/tmp/usbsync.sh` exists on 3.21.
- The write test was performed on one ILCE-6000 body on firmware 3.21. A bug, wrong block
  data or a failed write can still corrupt the settings store and leave the camera unable
  to boot normally; the existence of a working test does not remove that risk.

---

## 7. Disclaimer

1. **Technical risk.** Any manipulation of `Backup.bin`, NVRAM properties, NAND partitions
   or system settings is done entirely at your own risk. Writing incorrect data or
   corrupting the BK4 structure can cause a boot loop or a non-booting camera and require
   low-level recovery (for example SWD/BootMode recovery). Always keep a verified full
   NAND/NVRAM backup and know how to restore it.
2. **Ethical purpose.** This research is published solely for diagnostics, reverse
   engineering, repair and synchronization of the real camera wear after servicing (for
   example after shutter or mainboard replacement), and for interoperability research.
   Do not use it to deceive buyers about a camera's usage, and follow the laws and
   marketplace rules applicable to you.

---

## 8. References

- [`RafalB82/sony-a6000-re`](https://github.com/RafalB82/sony-a6000-re) — A6000 hardware,
  `Backup.bin` (BK4), `dfe.bin`, recovery and platform documentation.
- [`nicolvus/a6000-fw-decomp`](https://github.com/nicolvus/a6000-fw-decomp) — firmware
  reverse engineering, BackupMgr/Darwin blocks, `usbsync.sh`, `e26-r66` note on Darwin
  blocks in NVRAM.
- [`ma1co/Sony-PMCA-RE`](https://github.com/ma1co/Sony-PMCA-RE) — USB communication with
  Sony cameras, updater shell and the `Backup` read/write interface.
- [`ma1co/fwtool.py`](https://github.com/ma1co/fwtool.py) — firmware unpack/repack tool.
- ExifTool (`exiftool.org`) — verification of Sony MakerNotes `ShutterCount` /
  `ShutterCount2`.

See also [`PR_FOR_RAFALB82.md`](PR_FOR_RAFALB82.md) for a ready-to-use upstream issue/PR
draft, and [`README.ru.md`](README.ru.md) for the Russian version.

## License

MIT — see [`LICENSE`](LICENSE).
