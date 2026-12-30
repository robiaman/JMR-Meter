# JMR Meter Early Access v1.1-alpha.3 — December 29, 2026
**Experimental / use at your own risk. Not physically validated by JMR.** Read the complete installation/recovery guide before attempting a trial.

## Changes since Alpha 2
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
