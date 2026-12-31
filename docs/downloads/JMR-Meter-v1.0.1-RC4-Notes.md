# JMR Meter v1.0.1-RC4 — HW3.2 release candidate
December 31, 2026. Available for volunteer testing. **Not a stable release or a physical validation claim.** Stable v1.0 remains the recommended fallback.

## Changes since RC3
- Original NanoVNA-F and HW3.2 only. The calibration check allows an offset OPEN/SHORT pair and tests the relative spacing of all three standards after LOAD. Duplicate or implausibly placed standards require a recheck. This cannot identify every error, including a simple OPEN/SHORT reversal. Always follow the displayed order. Rev.D and V3 retain their existing calibration checks.
- SWR DIP identifies the minimum SWR. X=0 at port estimates where measured reactance changes sign at the calibration plane. It requires a calibrated sweep, SWR at most 3 near the crossing, and both signs outside a 0.5 ohm noise band. Ambiguous or broad crossings may show no value. Coax and adapters can shift this frequency. It is not a feedpoint resonance claim or a cutting instruction.
- The SWR, Smith and R+jX marker adds impedance magnitude and impedance angle for finite readings that fit the header. The wheel still uses partial redraws on the SWR chart. Band labels now share the frequency axis, away from the cursor, and the 2:1 label appears once.
- Antenna Check reports dip direction. Use Antenna Trim for a two-sweep length estimate. For a simple dipole the displayed estimate is per leg. Try half the adjustment on each leg, fold back instead of cutting and rescan. Corrected the metric per-side label for higher-frequency loops.
- Added tests for shifted and duplicate calibration standards on original F, reactance crossings, chart rendering, loop units and SWR bandwidth. Corrected signed frequency subtraction across the 2.147 GHz boundary on extended ranges.

### Volunteer checks
Confirm your exact board and recovery path. After calibration try a known load, then a known reactive standard. Compare the chart angle with Tune at the same frequency. Check the marker while turning quickly and reversing. Report the hardware revision, firmware, calibration span and measurements. These builds have automated checks only.

### Engineering notes
The adapter delay, automatic narrow rescan, learned trim adjustment, comparison scoring and feedline compensation proposals remain under evaluation. There is no automatic cable correction. This update preserves the stored calibration format and reference tags. Upstream inspiration includes the original F v0.2.1 test, #70, #425, #428, #429, #430 and #452 at https://github.com/HamRadioDude/NanoVNA-DipStick/releases.

## Retained from RC3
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
Only original DeepVNA 101 4.3-inch rotary HW3.2 with the confirmed compatible original update.bin loader and matching stock recovery firmware. Exclude all other hardware, update2.bin/v2.0.1, and uncertain models. ARM build, linker, vector and image/ELF byte checks pass; full host UI, RF (6 kHz IF), OSL, cable and calibration regressions pass. Exact candidate is 172,116 bytes in a 180,224-byte application region (8,108 bytes reserve). No result from physical RC4 testing has been documented here. No guarantee of compatibility, startup, accuracy or recovery.

SHA-256: `436bd180ec511c039685f64269382c72f62809ac5202892eee7c3c4f32391137`

## Installation and recovery — experienced volunteers only
Read the original HW3.2 v1.0 notes and manufacturer instructions first. Identify exact HW3.2 and loader, obtain and preserve the original matching Deepelec stock firmware and associated files, back up calibration/settings, and demonstrate known-good recovery before testing. Do not proceed if any item is uncertain. Use the original documented USB update drive: with device off, connect a reliable data USB cable and hold the middle/select button while powering on. Confirm the original update.bin prompt. Verify the RC4 SHA-256, rename a copy of the exact binary to update.bin and copy it to the update drive root. Wait for completion, safely eject, and follow the manufacturer's power-cycle directions. Maintain stable power; never erase the bootloader or format the drive. On restart check the RC4 version and controls, perform OPEN/SHORT/LOAD calibration and verify known standards before relying on readings. If anything is abnormal, stop, re-enter the normal loader and restore the exact matching stock firmware or the verified v1.0 fallback per its instructions. Recovery cannot be guaranteed. Manufacturer: https://www.deepelec.com/en/support/ ; project: https://robiaman.github.io/JMR-Meter/ ; report exact hardware, version, checksum and results: https://github.com/robiaman/JMR-Meter/discussions.

USE AT YOUR OWN RISK. This firmware is provided AS IS with no warranty to the extent permitted by law; see GPLv3 sections 15–17. Installation may cause device malfunction, loss of calibration/settings, inaccurate measurements or permanent damage. Do not rely on experimental firmware for safety-critical measurements or connect a VNA to energized transmitters. Liability limitations apply only as allowed by law. Contributions/donations do not purchase warranty or support.
