# Breed Complete Mirror (breed.hackpascal.net) — English Translated (382 Unique Images)

Individually translated (in-place) English builds of **all unique bootloader binaries** hosted on `https://breed.hackpascal.net/`:

## Archive Layout
| Folder | Images | Notes |
| --- | --- | --- |
| `latest/` | `114` | Root directory images (includes all `14` `r1416 [2022-07-24]` binaries — verified 100% MD5-identical to `r1416/` — plus newer `hiwifi-hc5961`, `zte-e8820s`, and `wdr6500v2`) |
| `r1338/` | `111` | `r1338 [2021-12-16]` release (reused from verified `r1338-en/`) |
| `r1337/` | `111` | `r1337 [2021-12-15]` release |
| `EOL/` | `46` | Legacy end-of-life images (`r1163` and `r1080`) |
| **Total** | **`382`** | Each folder includes `md5sum.txt` and `sha256sum.txt` |

> Note: `r1416 [2022-07-24]/` is not duplicated because all `14` of its `.bin` files matched the `latest/` root copies byte-for-byte (verified via MD5).

## Translation & Binary Preservation Details
- **Source verification:** `latest` (113/113 listed in `md5sum.txt`; `breed-qca9561-wdr6500v2.bin` matches `EOL/breed-qca9561-wdr6500v2-r1080.bin`), `r1337` (111/111), `r1338` (111/111), and `EOL` (46/46) all verified before translation.
- **Strictly in-place:** Every C string (`214` unique strings total across all 4 releases) was NUL-padded to its exact original byte slot, and every HTML template (including `r1416` JS-driven templates with ES6 template literals, `backup.html`, overclock/DDR pages, and device-specific notes) was padded back to its exact original byte length so all hardcoded `BE32`/`LE32` template lengths and pointers remain untouched.
- **Zero code/function changes:**
  - Bootstrap stubs (before container magic `0x37540178`) kept byte-for-byte identical (zero CRC32 polynomials found in any of the 382 bootstraps).
  - Container header validation required `load_addr == entry_addr in (0x80100000, 0xa0100000)` and valid `comp_len` (handles `breed-qca9561-wdr6500v2.bin` which has `37540178` inside a MIPS instruction at `0x31c` before its real header at `0x2014`).
  - Per-file LZMA1 parameters (`lc=0` or `lc=1`, `lp=2`, `pb=2`, `dict=32MiB`) and explicit LE64 `uncomp_sz` preserved identically.
  - Per-file `load_addr`/`entry_addr` (`0xa0100000` preserved on `latest` `hiwifi-hc5961`, `hiwifi-hc5962`, `r6220`, `xiaomi-r3g`, `zte-e8820s`, and `r1337`/`r1338` `hiwifi-hc5962`, `r6220`, `xiaomi-r3g`).
  - Trailing `0xFF` partition padding preserved (`latest/breed-ar9344-wndr4300-nand.bin` kept at `135,168` B / `0x21000`; `r1337`/`r1338` `wndr4300-nand` kept at `114,688` B / `0x1c000`).
  - Serial/telnet CLI strings (already English), board/GPIO/LED/UART configs, flash offsets, `<%=...%>`/`<%@...%>` placeholders, printf specifiers (`%s`, `%u`, `%.*s`, `%llx`, `%u%c`), form attributes, and `add_flash_layout(...)` key arguments kept intact.

## Verification
- `382 / 382` images are smaller than or equal to their original size (`0` files grew).
- `382 / 382` passed `xz --format=lzma -t` and Python raw `LZMA1` round-trip verification.
- Every `<script>` block in every translated HTML template passed `node --check`.
- Zero leftover CJK/fullwidth characters in valid UTF-8 strings across `.rodata`, and zero stray byte diffs outside the translated string/HTML slots.

## Hardware Safety Warning
All `382` binaries were translated and verified. Always keep a full flash dump backup (including EEPROM/ART/calibration data) and an external SPI flash programmer (e.g., CH341A) available before overwriting a device bootloader (`mtd0`). When updating only Breed via the Web UI, select the **Bootloader** checkbox only and leave **Firmware** and **EEPROM/ART** unchecked.
