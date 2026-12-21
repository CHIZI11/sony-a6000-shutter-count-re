# Upstream issue / PR draft for `RafalB82/sony-a6000-re`

**Title:** `[HW] ILCE-6000 3.21 — shutter count is Backup property 0x01850005 (+0x20, uint32 LE)`

---

Hi Rafal,

I found and verified on real hardware where the ILCE-6000 (firmware 3.21) stores the shutter
actuation counter, and I would like to contribute the finding to the repository docs.

### Summary

- **Backup property ID:** `0x01850005` (subsystem `0x0185`, 256 bytes, `attr = 0x000a`)
- **Counter location:** byte offset **`+0x20`** inside the property
- **Format:** `uint32`, **little-endian**
- **Container:** `Backup.bin` (BK4), `nflasha2` → `/setting/Backup.bin`
- **Verified relation to EXIF:** the captured file's Sony MakerNotes `ShutterCount` and
  `ShutterCount2` equal the value of `0x01850005 + 0x20` before the post-capture increment.
  `+0x20` counts **mechanical shutter-curtain events**: it advances by **+2 per frame with
  EFCS Off** (both curtains mechanical) and by **+1 per frame with EFCS On** (electronic
  front curtain + mechanical rear curtain). Both cases were verified on hardware.
  `+0x24` (another `uint32` in the same block) advances by **+1 per frame** in the observed
  tests; its exact internal meaning is still unconfirmed.
- Earlier candidates `0x003c032d` / `0x003c0339` were also checked: in this experiment they
  only changed when an image was saved to the memory card and behaved as media/content
  counters, not as the shutter counter.

### Evidence — `[HW] verified` on ILCE-6000, firmware 3.21

1. Took a read-only full `/dev/nflasha` dump through Sony-PMCA-RE `updatershell` (`pull` only).
2. Extracted both `Backup.bin` copies from `nflasha2`, parsed BK4 properties and compared
   snapshots before/after single still captures (JPEG and RAW).
3. `0x01850005` changed on every capture; `+0x20` matched the values read by ExifTool from
   the resulting files:

   ```text
   EFCS Off:
     ExifTool: [Sony] ShutterCount = N, ShutterCount2 = N    # file from frame 1
     Backup 0x01850005+0x20 before frame 1 = N
     Backup 0x01850005+0x20 after frame 1  = N + 2
     ExifTool: [Sony] ShutterCount = N + 2                    # file from frame 2
   EFCS On:
     Backup 0x01850005+0x20 after a single frame = N + 1
   ```

4. **Reversible write test [HW]:** read the full 256-byte block through the updater shell,
   changed only bytes `+0x20..+0x23` to test value `100000` (`0x000186A0`), wrote the complete
   block back through the camera's own `Backup` write interface, verified readback, and
   synchronized with `Backup_sync_all`.
   After a power cycle the value `100000` persisted. A test RAW capture then reported
   `ShutterCount = 100000` in ExifTool/online checker; the field became `100002`.
   Restored the original value with the same sequence and verified it persisted after a
   power cycle.

### Suggested docs changes

- `docs/en/04-settings-store.md` (and the PL counterpart): add `0x01850005` to the Known IDs
  table as the **shutter-curtain counter block** (256 B, `attr=0x0a`, `+0x20` `u32 LE`;
  +2 per frame with EFCS Off, +1 per frame with EFCS On), with a note that `+0x24` is a
  related counter (+1 per frame in observed tests) and that `0x3c032d/0x3c0339` are not the
  shutter counter.
- `docs/en/10-open-questions.md`: close/update the open item about the exact shutter-counter
  ID with the `[HW]` result above.
- Optionally update the report in `nicolvus/a6000-fw-decomp` (`e26-r66` mentions
  `0x1850005` as the Darwin `0x20000600` image); this finding identifies `+0x20` inside that
  block as the shutter counter that reaches EXIF.

A sanitized write-up with the full safety protocol (no personal dumps, serials or photos)
is available at: `https://github.com/CHIZI11/sony-a6000-shutter-count-re`

### Safety note

All writes were done property-level through the camera's own `Backup` interface with a full
NAND dump saved beforehand and were fully reverted. I have not touched loaders, WBI, Darwin
firmware, calibration blocks or protected properties. Happy to adjust the wording or split
this into a PR if useful.
