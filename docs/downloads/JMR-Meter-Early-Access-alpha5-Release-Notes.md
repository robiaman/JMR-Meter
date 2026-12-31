# JMR Meter Early Access v1.1-alpha.5 — December 31, 2026
**Experimental / use at your own risk. Not physically validated by JMR.** Read the complete installation/recovery guide before attempting a trial.

## Changes since Alpha 4
- Original NanoVNA-F and HW3.2 only. The calibration check allows an offset OPEN/SHORT pair and tests the relative spacing of all three standards after LOAD. Duplicate or implausibly placed standards require a recheck. This cannot identify every error, including a simple OPEN/SHORT reversal. Always follow the displayed order. Rev.D and V3 retain their existing calibration checks.
- SWR DIP identifies the minimum SWR. X=0 at port estimates where measured reactance changes sign at the calibration plane. It requires a calibrated sweep, SWR at most 3 near the crossing, and both signs outside a 0.5 ohm noise band. Ambiguous or broad crossings may show no value. Coax and adapters can shift this frequency. It is not a feedpoint resonance claim or a cutting instruction.
- The SWR, Smith and R+jX marker adds impedance magnitude and impedance angle for finite readings that fit the header. The wheel still uses partial redraws on the SWR chart. Band labels now share the frequency axis, away from the cursor, and the 2:1 label appears once.
- Antenna Check reports dip direction. Use Antenna Trim for a two-sweep length estimate. For a simple dipole the displayed estimate is per leg. Try half the adjustment on each leg, fold back instead of cutting and rescan. Corrected the metric per-side label for higher-frequency loops.
- Added tests for shifted and duplicate calibration standards on original F, reactance crossings, chart rendering, loop units and SWR bandwidth. Corrected signed frequency subtraction across the 2.147 GHz boundary on extended ranges.

### Volunteer checks
Confirm your exact board and recovery path. After calibration try a known load, then a known reactive standard. Compare the chart angle with Tune at the same frequency. Check the marker while turning quickly and reversing. Report the hardware revision, firmware, calibration span and measurements. These builds have automated checks only.

### Engineering notes
The adapter delay, automatic narrow rescan, learned trim adjustment, comparison scoring and feedline compensation proposals remain under evaluation. There is no automatic cable correction. This update preserves the stored calibration format and reference tags. Upstream inspiration includes the original F v0.2.1 test, #70, #425, #428, #429, #430 and #452 at https://github.com/HamRadioDude/NanoVNA-DipStick/releases.

## Retained from Alpha 4
- Antenna Trim checks two consecutive sweeps for simple antennas. Live mode uses the latest pair. Expect one extra sweep on a single scan.
- A length estimate needs a single clear dip in each scan, within one sweep step and 0.15 SWR between scans. Best SWR must be at most 2 and target SWR at most 3. These limits are conservative estimates. Verify the fundamental and fold the wire back before cutting.
- Multiple dips suppress the length estimate. A dip near the target can be identified separately while the chart still shows the lowest SWR. A poor match close to the target prompts a match check.
- New saved traces record the reference impedance. Comparison requires the same known reference. Older traces remain viewable. Re-scan and save to compare when the old reference is unknown.
- Optimized UI code for size. Added tests for poor matches, multiple dips, unstable sweeps, cancellation, live scans and saved comparisons.

## Retained from Alpha 3
- Pressing Select on the Coax Test result now saves the length and step just like tapping OK.
- Back cancels unsaved length, step, cable type and velocity factor edits when leaving the tool.
- A failed USE VF save leaves the measurement available for another attempt. USE VF saves the velocity factor separately from length.
- Failed settings writes restore the previous selection in memory. Interrupting flash operations can still lose stored data.
- Changing screens clears pending delete and replacement confirmations. The layout, colours and measurement algorithms are unchanged.
- Added simulator checks for cancellation, confirmation, retry and settings rollback.

## Continuing protections and compatibility
- Suppress antenna trim recommendations if best SWR is 10 or higher or no reliable dip exists.
- Reject calibration load failure; clear correction outside calibrated ranges.
- All five published images pass linker, vector, ELF byte mapping, ARM-emulated flash/ADC operations and graphics; full host navigation/trim regression on each. Exact hardware startup and RF accuracy remain unverified.
- Original F HW2.2, HW2.3, HW3.1 F103 only; F V2 Rev.D LCD 004000 only. F V3 Rev.B MAX LCD 008000 only, known upstream stock recovery report. These are restricted volunteer trials, not general compatibility.
- Rev.C paused due to unresolved crossover and phase reports (upstream #117 / #116); prior alpha.1 is historical and should not be used on Rev.C. H4 and H Lite are withheld for further validation; no downloads for those variants.
- No change to stable DeepVNA 101 HW3.2 v1.0. GPLv3; upstream credit retained. See https://github.com/HamRadioDude/NanoVNA-DipStick/issues/324 (Slushy90 high-SWR finding); https://github.com/HamRadioDude/NanoVNA-DipStick/releases (romeo-echo-mike calibration-range finding), original NanoVNA-D and flyoob drivers.
- Corresponding source and SHA-256 manifest provided. No warranty, liability limitations apply to the extent permitted by law; recovery is never guaranteed. Do not use for safety-critical measurements or connected to an energized transmitter. Feedback: https://github.com/robiaman/JMR-Meter/discussions
