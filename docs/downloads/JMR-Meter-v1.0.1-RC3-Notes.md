# JMR Meter v1.0.1-RC3 — HW3.2 release candidate
December 30, 2026. Available for volunteer testing. **Not a stable release or a physical validation claim.** Stable v1.0 remains the recommended fallback.

## Changes since RC2
- Antenna Trim checks two consecutive sweeps for simple antennas. Live mode uses the latest pair. Expect one extra sweep on a single scan.
- A length estimate needs a single clear dip in each scan, within one sweep step and 0.15 SWR between scans. Best SWR must be at most 2 and target SWR at most 3. These limits are conservative estimates. Verify the fundamental and fold the wire back before cutting.
- Multiple dips suppress the length estimate. A dip near the target can be identified separately while the chart still shows the lowest SWR. A poor match close to the target prompts a match check.
- New saved traces record the reference impedance. Comparison requires the same known reference. Older traces remain viewable. Re-scan and save to compare when the old reference is unknown.
- Optimized UI code for size. Added tests for poor matches, multiple dips, unstable sweeps, cancellation, live scans and saved comparisons.

## Retained from RC2
- Pressing Select on the Coax Test result now saves the length and step just like tapping OK.
- Back cancels unsaved length, step, cable type and velocity factor edits when leaving the tool.
- A failed USE VF save leaves the measurement available for another attempt. USE VF saves the velocity factor separately from length.
- Failed settings writes restore the previous selection in memory. Interrupting flash operations can still lose stored data.
- Changing screens clears pending delete and replacement confirmations. The layout, colours and measurement algorithms are unchanged.
- Added simulator checks for cancellation, confirmation, retry and settings rollback.
- Checked that an interrupted sweep followed by a band edge change starts a fresh trace.

## Retained from RC1
- Suppress trim/cut recommendations at high best SWR (10 or above), even when a poor-match dip is near target.
- Clear invalid or out-of-range tune calibration and handle calibration load failure.
- No new measurement features, RF architecture, bootloader or planned calibration-format changes.
- Credits: Slushy90's high-SWR report (#324), romeo-echo-mike's calibration-range finding (#165), Open-source NanoVNA/DipStick contributors. All GPLv3 notices retained.

## Eligibility and evidence
Only original DeepVNA 101 4.3-inch rotary HW3.2 with the confirmed compatible original update.bin loader and matching stock recovery firmware. Exclude all other hardware, update2.bin/v2.0.1, and uncertain models. ARM build, linker, vector and image/ELF byte checks pass; full host UI, RF (6 kHz IF), OSL, cable and calibration regressions pass. Exact candidate is 171,260 bytes in a 180,224-byte application region (8,964 bytes reserve). No result from physical RC3 testing has been documented here. No guarantee of compatibility, startup, accuracy or recovery.

SHA-256: `d72ced8c05426aba36ca36c342cbe6f8c2fed86b33fa0a2c1105348fcb71365a`

## Installation and recovery — experienced volunteers only
Read the original HW3.2 v1.0 notes and manufacturer instructions first. Identify exact HW3.2 and loader, obtain and preserve the original matching Deepelec stock firmware and associated files, back up calibration/settings, and demonstrate known-good recovery before testing. Do not proceed if any item is uncertain. Use the original documented USB update drive: with device off, connect a reliable data USB cable and hold the middle/select button while powering on. Confirm the original update.bin prompt. Verify the RC3 SHA-256, rename a copy of the exact binary to update.bin and copy it to the update drive root. Wait for completion, safely eject, and follow the manufacturer's power-cycle directions. Maintain stable power; never erase the bootloader or format the drive. On restart check the RC3 version and controls, perform OPEN/SHORT/LOAD calibration and verify known standards before relying on readings. If anything is abnormal, stop, re-enter the normal loader and restore the exact matching stock firmware or the verified v1.0 fallback per its instructions. Recovery cannot be guaranteed. Manufacturer: https://www.deepelec.com/en/support/ ; project: https://robiaman.github.io/JMR-Meter/ ; report exact hardware, version, checksum and results: https://github.com/robiaman/JMR-Meter/discussions.

USE AT YOUR OWN RISK. This firmware is provided AS IS with no warranty to the extent permitted by law; see GPLv3 sections 15–17. Installation may cause device malfunction, loss of calibration/settings, inaccurate measurements or permanent damage. Do not rely on experimental firmware for safety-critical measurements or connect a VNA to energized transmitters. Liability limitations apply only as allowed by law. Contributions/donations do not purchase warranty or support.
