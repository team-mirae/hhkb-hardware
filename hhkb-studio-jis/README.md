# HHKB Studio (JIS)

| | |
| --- | --- |
| Model | HHKB Studio, Japanese (JIS) layout |
| Model number (SKU) | PD-ID120B |
| Part number | PA03840-B013 |
| Regulatory model | PD-ID120 |
| Revision | A4 |
| Date | 2026-06 |
| Main PCB | PFU Mocha KB JP V1.4, 2023/03/03 (27-050-0773-104S) |

Details are taken from the label in the battery compartment. The serial number is redacted.

## Main PCB (bottom side)

- U4: STM32L433RCT6 (LQFP64, 256 KB flash, no data EEPROM). With USB-C at the top right, pin 1 is the chip's top-left corner, under the green paint dot.
- U5: 8-pin MSOP near the F-L connector, marked "WB / 2256-?LP / 2403". Likely the 256 Kbit I²C EEPROM that stock firmware accesses at 7-bit address `0x54` on I2C1 (PB9 SDA / PB8 SCL, shared with the four gesture pads; PB7 write-protect), per [DMK](https://github.com/aroum/dmk/blob/dev/keyboards/hhkb_studio/docs/en/hw.md) and [hhkb-studio-re](https://github.com/Larandar/hhkb-studio-re/blob/main/docs/hardware.md).
- Y1: crystal next to U4.

## Memory

- STM32 readout protection is level 1 (`OPTR` = `0xfffff8bb`). In normal mode the keyboard enumerates as `04fe:0015`, the same PID as PFU's HID bootloader; the two differ only by HID usage page (`0xFF60` app, `0xFF00` bootloader).
- An I²C scan of PB9/PB8 finds the four gesture pads (`0x08`–`0x0B`), the EEPROM at `0x54`, and a device at `0x5C` (likely the EEPROM's identification page).
- U5 reads as 32 KiB with 2-byte addressing (reads from `0x8000` wrap to `0x0000`). It holds the keymap as big-endian 16-bit HID codes from offset `0x36`.
- Dumped with [hhkb-studio-re](https://github.com/Larandar/hhkb-studio-re)'s prober, loaded through PFU's HID updater, then restored to stock JIS B2.09. Dumps are kept out of this repository.
- Blue module "PSD5E2" under a metal bracket: pointing stick sensor.
- ANT1: spring antenna contact at the top right corner; no radio module on this side.
- Unpopulated 4-hole header next to the USB-C connector.
- Six flex cables: S-R and S-L (side gesture pads), F-L and others to the front pads and daughterboards.

## Disassembly

The bottom case is held by 7 screws:

- 3 in the battery compartment.
- 4 hidden under the rubber feet. Seen from below (bottom case facing up, label text reading upright), they are under the outermost foot at each of the four corners.

With the screws out, flip the tilt feet open and use them as handles to pull the back panel back. This opens a seam along the back edge; the front (spacebar) edge stays attached.

The left and right sides each have a push tab latch. Insert a plastic pry tool (or a flat-head screwdriver) into the seam on each side and pull the bottom cover inward to release the latch.

## Images

- `images/assembled.jpg`: the assembled keyboard, bottom view, battery compartment open
- `images/snapshot-n.jpg`: wide shots of each disassembly stage, in order
- `images/closeup-n.jpg`: close-ups of the main PCB, in order (`closeup-10` onward are from RAW)

The serial number and the label's QR code are blacked out. Photo metadata is stripped.
