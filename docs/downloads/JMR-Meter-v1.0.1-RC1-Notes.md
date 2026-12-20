# JMR Meter v1.0.1-RC1 — HW3.2 release candidate
December 20, 2026. Maintainer review complete; explicitly approved for public RC testing. **Not a stable release or a physical validation claim.** Stable v1.0 remains the recommended fallback.

## What changed
- Suppress trim/cut recommendations at high best SWR (10 or above), even when a poor-match dip is near target.
- Clear invalid or out-of-range tune calibration and handle calibration load failure.
- No new measurement features, RF architecture, bootloader or planned calibration-format changes.
- Credits: Slushy90's high-SWR report (#324), romeo-echo-mike's calibration-range finding (#165), Open-source NanoVNA/DipStick contributors. All GPLv3 notices retained.

## Eligibility and evidence
Only original DeepVNA 101 4.3-inch rotary HW3.2 with the confirmed compatible original update.bin loader and matching stock recovery firmware. Exclude all other hardware, update2.bin/v2.0.1, and uncertain models. ARM build, linker, vector and image/ELF byte checks pass; full host UI, RF (6 kHz IF), OSL, cable and calibration regressions pass. Exact candidate is 179,248 bytes in a 180,224-byte application region (976 bytes reserve); the compiler differs from the previous published build. No result from physical RC1 testing has been documented here. No guarantee of compatibility, startup, accuracy or recovery.

SHA-256: `3c354fdfac50bcdfe1f6004acb022bc57e813167b7588560e8e636073e57dbe6`

## Installation and recovery — experienced volunteers only
Read the original HW3.2 v1.0 notes and manufacturer instructions first. Identify exact HW3.2 and loader, obtain and preserve the original matching Deepelec stock firmware and associated files, back up calibration/settings, and demonstrate known-good recovery before testing. Do not proceed if any item is uncertain. Use the original documented USB update drive: with device off, connect a reliable data USB cable and hold the middle/select button while powering on. Confirm the original update.bin prompt. Verify the RC1 SHA-256, rename a copy of the exact binary to update.bin and copy it to the update drive root. Wait for completion, safely eject, and follow the manufacturer's power-cycle directions. Maintain stable power; never erase the bootloader or format the drive. On restart check the RC1 version and controls, perform OPEN/SHORT/LOAD calibration and verify known standards before relying on readings. If anything is abnormal, stop, re-enter the normal loader and restore the exact matching stock firmware or the verified v1.0 fallback per its instructions. Recovery cannot be guaranteed. Manufacturer: https://www.deepelec.com/en/support/ ; project: https://robiaman.github.io/JMR-Meter/ ; report exact hardware, version, checksum and results: https://github.com/robiaman/JMR-Meter/discussions.

USE AT YOUR OWN RISK. This firmware is provided AS IS with no warranty to the extent permitted by law; see GPLv3 sections 15–17. Installation may cause device malfunction, loss of calibration/settings, inaccurate measurements or permanent damage. Do not rely on experimental firmware for safety-critical measurements or connect a VNA to energized transmitters. Liability limitations apply only as allowed by law. Contributions/donations do not purchase warranty or support.
