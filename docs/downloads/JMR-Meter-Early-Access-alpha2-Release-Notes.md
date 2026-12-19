# JMR Meter Early Access v1.1-alpha.2 — December 19, 2026
**Experimental / use at your own risk. Not physically validated by JMR.** Read the complete installation/recovery guide before attempting a trial.
- Suppress antenna trim recommendations if best SWR is 10 or higher or no reliable dip exists.
- Reject calibration load failure; clear correction outside calibrated ranges.
- All five published images pass linker, vector, ELF byte mapping, ARM-emulated flash/ADC operations and graphics; full host navigation/trim regression on each. Exact hardware startup and RF accuracy remain unverified.
- Original F HW2.2, HW2.3, HW3.1 F103 only; F V2 Rev.D LCD 004000 only. New F V3 Rev.B MAX LCD 008000 only, known upstream stock recovery report. These are restricted volunteer trials, not general compatibility.
- Rev.C paused due to unresolved crossover and phase reports (upstream #117 / #116); prior alpha.1 is historical and should not be used on Rev.C. H4 and H Lite are withheld for further validation; no downloads for those variants.
- No change to stable DeepVNA 101 HW3.2 v1.0. GPLv3; upstream credit retained. See https://github.com/HamRadioDude/NanoVNA-DipStick/issues/324 (Slushy90 high-SWR finding); https://github.com/HamRadioDude/NanoVNA-DipStick/releases (romeo-echo-mike calibration-range finding), original NanoVNA-D and flyoob drivers.
- Corresponding source and SHA-256 manifest provided. No warranty, liability limitations apply to the extent permitted by law; recovery is never guaranteed. Do not use for safety-critical measurements or connected to an energized transmitter. Feedback: https://github.com/robiaman/JMR-Meter/discussions
